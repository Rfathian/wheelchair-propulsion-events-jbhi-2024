# Implementation guide

This guide is a specification for implementing the hand-contact / hand-release detector of [Fathian et al., IEEE JBHI 2024](https://doi.org/10.1109/JBHI.2024.3407525) in any language. It describes what each step must do and why, without giving code.

Where the paper fixes a choice, this guide follows it. Where the paper leaves a choice open, the guide marks it **implementation choice** and gives values from the original analysis code as a starting point.

---

## 1. Inputs and outputs

**Input**
- Triaxial acceleration from one IMU on the dorsal hand. Units can be g or m/s², but they must be known.
- Its sampling rate $f_s$. The paper used 100 Hz. The method is defined in seconds and hertz, so any rate works once the sample-based parameters are rescaled (see §3).
- *(Validation only)* a synchronised reference from an instrumented wheel: the moment about the wheel's lateral axis.

**Output**
- Hand-contact times and hand-release times, in seconds.
- For each cycle: push time (contact → release), recovery time (release → next contact) and cycle time (contact → next contact). Cadence and the push/recovery ratio follow from these.
- *(Recommended)* the tracked event scale and cycle scale for every window. They are a built-in cadence trace and the first thing to check when results look wrong.

The detector **must not** use the instrumented wheel at run time. The wheel is a reference for evaluation only.

## 2. Pipeline

### 2.1 Preprocess
1. Take the resultant acceleration $|a| = \sqrt{a_x^2 + a_y^2 + a_z^2}$. This removes the dependence on sensor orientation.
2. Apply a 6th-order Butterworth low-pass filter, forward–backward (zero phase), so that event timing is not shifted. The paper's cut-off is 10 Hz.
3. Keep an **unfiltered** copy of $|a|$ as well. Stage 2 needs it.

### 2.2 Window and transform
4. Split the filtered signal into overlapping sliding windows. **Implementation choice:** 50 % overlap, with each window long enough to hold about two full cycles at the slowest expected cadence.
5. Compute the continuous wavelet transform with a Morlet mother wavelet over integer scales $1 \ldots S_{\max}$. Choose $S_{\max}$ so that the slowest expected cycle frequency is still inside the scale range. For a real Morlet wavelet, $f \approx 0.81 f_s / s$, so $S_{\max} \ge 0.81 \, f_s \, T_{\text{cycle,max}}$.
6. For each window $i$, compute the scale energy $E_s(i) = \sum_n |\mathrm{CWT}(s,n)|^2$.

### 2.3 Cadence adaptation (track the two scales)
7. **Initialise** with $\mu_c = S_{\max}/2$ and $\mu_e = \mu_c/2$, or better, from the two highest local maxima of $E_s$ in the first clean window.
8. **For each window:**
   1. Build the prior $E_s^{-}$: two Gaussians centred on the previous $\mu_e^{-}$ and $\mu_c^{-}$, scaled to the previous peak energies. **Implementation choice:** width $\sigma \approx 9$ scales at $f_s = 240$ Hz, scaled in proportion to $f_s$.
   2. Cross-correlate $E_s^{-}$ with the current $E_s$. The lag of the maximum is the scale shift $t$.
   3. Find the valley $s_t = \arg\min E_s$ on $[\mu_e^{-} + t,\ \mu_c^{-} + t]$.
   4. Set $\hat\mu_c$ to the largest local maximum of $E_s$ on $[s_t, S_{\max}]$ and $\hat\mu_e$ to the largest local maximum on $[1, s_t]$.
   5. Accept the update only if $\mu_e^{-} + t > 1$, $\mu_c^{-} + t < S_{\max}$ and $|\hat\mu_c / \hat\mu_e - 2| < 0.2$. Otherwise re-estimate both scales by fitting a two-term Gaussian mixture to $E_s$.
   6. Store $\hat\mu_e$ and $\hat\mu_c$ for this window. They become the prior for the next one.

> **Sign convention trap.** The shift $t$ is applied in the same direction in the valley search and in the validity check. Cross-correlation routines differ on which argument is lagged. Test the convention on a curve that you shift by a known amount. If the check and the search use opposite signs, the scales freeze at their initial values whenever the cadence moves in one direction.

### 2.4 Stage 1: event regions
9. For each window, take the CWT row at $\hat\mu_e$. That row is $\hat{x}_e$. **Implementation choice:** smooth it lightly with a moving average of about 0.15 s.
10. Find the peaks of $\hat{x}_e$, enforcing a minimum spacing of about 0.15 s. Each peak marks the region of one event.
11. Convert every peak to a time in the *whole recording* by adding the start of the window it was found in. Off-by-a-window errors are easy to make here.
12. Because windows overlap, the same event is found more than once. Merge detections that lie closer than the minimum spacing. Drop peaks at the very edge of a window, where the CWT is unreliable.

### 2.5 Stage 2: exact instants
13. Around each region centre, search the **unfiltered** $|a|$ and take the sample with the largest value as the event instant. **Implementation choice:** a search half-width of about 0.1 s, less than half of the shortest expected push.

### 2.6 Labelling and pairing
14. Events alternate between contact and release, but **do not label them by global alternation** ("first event is a contact, then alternate"). One missed or extra event flips every label after it. On real roller-platform recordings this alone can halve the F1, even when every event is found. Decide each event's label locally, for example from features in a short window around it, and re-synchronise after any gap.
15. Simple global rules are unreliable. "The push is shorter than the recovery" fails often, because in lab propulsion the push phase was 45–59 % of the cycle. "The larger impact peak is the contact" holds for some people and not for others. Validate any labelling rule per participant against a reference.
16. Pair each contact with the next release. A contact without a release before the next contact means a missed event. Report it; do not silently pair across it.

## 3. Parameters at a glance

| Parameter | Role | Paper | Reference value (240 Hz analysis) | Scales with $f_s$? |
|---|---|---|---|---|
| Low-pass cut-off | remove high-frequency noise | 10 Hz, 6th-order Butterworth | — | no (Hz) |
| Mother wavelet | time-frequency basis | Morlet | real Morlet | — |
| $S_{\max}$ | largest scale; must cover the slowest cycle | — | 200 (≈ 1.0 s cycles) | yes |
| Window length | span for one energy estimate | overlapping sliding window | 610 samples (≈ 2.5 s), 50 % overlap | yes |
| Prior width $\sigma$ | Gaussian width around each tracked peak | Gaussian approximation | 9 scales | yes |
| Ratio tolerance | flag abrupt cadence change | $\lvert\mu_c/\mu_e - 2\rvert < 0.2$ | 0.2 | no |
| $\hat{x}_e$ smoothing, min peak spacing | suppress ripples and double peaks | — | 35 samples (≈ 0.15 s) | yes |
| Stage 2 search half-width | where to look for the true instant | "suggested region" | ≈ 0.1 s | no (s) |

**Slow pushing.** With the reference values above, cycles longer than about 1 s put the cycle-energy peak outside the scale range, and detection collapses. Self-selected "slow" trials on a roller reached 2 s per cycle. Scale $S_{\max}$ and the window length up together, for example by $T_{\text{cycle,max}} / 1\,\text{s}$.

If you estimate the cycle length from the data first (for example by autocorrelation), beware that the strongest periodicity is often the *event* rhythm. That is half the cycle, because each cycle has two events.

**Units.** Know whether your accelerometer export is in g or in m/s². Amplitude thresholds such as the minimum peak height on $\hat{x}_e$ depend on it.

## 4. Evaluating against a reference

1. **Reference events.** Take the wheel moment about the lateral axis, remove the offset (the median over a 10 s no-contact period), and threshold it at 5 SD of that period. Contact is an upward crossing and release a downward one. Watch the sign: the propulsive moment can be negative depending on the wheel side and its axis convention.
2. **Synchronisation.** Align the IMU with the wheel using the tap protocol (three taps at the start and end of each trial). Then confirm the alignment by cross-correlation and **store the lag for every trial**. Checking by eye is not enough.
3. **Matching.** For each reference event, pair the nearest detected event within a tolerance window. **Implementation choice:** 50 samples at 240 Hz (≈ 0.21 s). Unpaired reference events are false negatives and unpaired detections are false positives. Report precision, sensitivity, F1 and accuracy $= TP/(TP+FP+FN)$.
4. **Timing.** On matched pairs, report the mean ± SD of signed and absolute timing error for contact, release, push duration and recovery duration. Also report them as a percentage of cycle time.
5. **Splitting the data.** Report results per participant and per trial type (speed). If any parameter is tuned, choose it on participants other than the one being evaluated (leave-one-subject-out).

## 5. Sanity checks to build in

- Push durations outside roughly 0.2–0.6 s are suspicious. Flag them.
- The tracked cycle scale converted to a period ($\mu_c / (0.81 f_s)$) should match the observed contact-to-contact interval.
- $\mu_e / \mu_c$ should stay close to 0.5. Sustained departures mean the tracker has locked onto the wrong peak.
- The number of contacts and releases should differ by at most one.
- Test on a synthetic signal whose events you placed yourself before trusting results on real data. Include a speed ramp, because that is the case the adaptation exists for.
