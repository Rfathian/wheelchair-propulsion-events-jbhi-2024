# Feasibility and validity of wearable sensors for monitoring temporal parameters in manual wheelchair propulsion

<p align="center"><img src="figures/banner.png" width="900" alt="Wavelet scalogram above a hand-acceleration trace with hand-contact (blue) and hand-release (orange) markers"></p>
<p align="center"><sub><i>Picture drawn from one participant's recordings (de-identified).</i></sub></p>

[![DOI](https://img.shields.io/badge/DOI-10.1109%2FJBHI.2024.3407525-blue)](https://doi.org/10.1109/JBHI.2024.3407525)
![Journal](https://img.shields.io/badge/IEEE%20JBHI-28(9)%3A5239%E2%80%935246-2a78d6)
![Method](https://img.shields.io/badge/method-continuous%20wavelet%20transform-1baf7a)
![Sensor](https://img.shields.io/badge/sensor-1%20hand%20IMU-eb6834)
![License](https://img.shields.io/badge/page%20content-CC%20BY%204.0-green)

**Fathian R, Khandan A, Rahmanifar N, Ho C, Rouhani H.** *Feasibility and Validity of Wearable Sensors for Monitoring Temporal Parameters in Manual Wheelchair Propulsion.* IEEE Journal of Biomedical and Health Informatics 2024;28(9):5239–5246. [doi:10.1109/JBHI.2024.3407525](https://doi.org/10.1109/JBHI.2024.3407525)

**Website:** [rfathian.github.io/wheelchair-propulsion-events-jbhi-2024](https://rfathian.github.io/wheelchair-propulsion-events-jbhi-2024/) · **All project pages:** [rfathian.github.io](https://rfathian.github.io/)

This repository is the project page for the paper. It explains how the method works, with new diagrams and an implementation guide. **It contains no code and no data files.**

Where the figures come from:
- **Real recordings:** the banner, Figures 1–4 and the animation show **real hand-IMU recordings from one study participant** (de-identified), with contact and release taken from the instrumented wheel.
- **Synthetic:** Figure 5 uses a synthetic signal to illustrate the two-stage logic.
- **Published results:** Figure 6 plots the paper's aggregate results.

---

## Contents

1. [The problem](#the-problem)
2. [How the detector works](#how-the-detector-works)
3. [Step 1: from acceleration to scale energy](#step-1-from-acceleration-to-scale-energy)
4. [Step 2: the speed-adaptive part (cadence adaptation)](#step-2-the-speed-adaptive-part-cadence-adaptation)
5. [Step 3: finding the exact instants](#step-3-finding-the-exact-instants)
6. [How it was validated](#how-it-was-validated)
7. [Results reported in the paper](#results-reported-in-the-paper)
8. [How an implementation should work](#how-an-implementation-should-work)
9. [Limitations](#limitations)
10. [Earlier versions](#earlier-versions)
11. [Citation](#citation)

---

## The problem

Manual wheelchair users push their wheels thousands of times a day, and the cumulative load on the shoulder is linked to pain and injury. Pushing frequency, push duration and recovery duration describe that exposure. Measuring them normally needs an instrumented wheel or a motion-capture lab, and neither can follow someone through daily life.

The question in the paper is whether **one inertial measurement unit (IMU) on the back of the hand** can find the two events that structure every stroke:

- **Hand contact:** the hand lands on the push-rim and the push starts.
- **Hand release:** the hand leaves the rim and the recovery starts.

<p align="center"><img src="figures/fig1_phases.png" width="860" alt="Three propulsion cycles of real hand acceleration, with hand-contact lines in blue and hand-release lines in orange from the instrumented wheel, push phases shaded, and brackets for push, recovery and cycle time"></p>
<p align="center"><sub><i>Picture drawn from one participant's recordings (de-identified).</i></sub></p>

The sharpest acceleration peak in each cycle comes just before the wheel registers contact, as the hand closes on the rim. The push phase covers about 45 % of the cycle here.

Once those two instants are known, every temporal parameter follows: push time, recovery time, cycle time, cadence and the push/recovery ratio.

## How the detector works

<p align="center"><img src="figures/fig2_pipeline.png" width="900" alt="Eight-step pipeline: hand IMU, filter and windows, Morlet CWT, scale energy, cadence adaptation, Stage 1 event regions, Stage 2 exact instants, contacts and releases. A validation-only strip shows the reference path from the instrumented wheel"></p>
<p align="center"><sub><i>The small previews inside the boxes are pictures drawn from one participant's recordings (de-identified).</i></sub></p>

The method needs only the hand IMU at run time. It works in three steps:

1. **Time-frequency analysis.** The resultant hand acceleration is decomposed with a continuous wavelet transform (CWT), window by window.
2. **Cadence adaptation.** In each window the method finds two characteristic scales, one for the *events* and one for the *cycles*, and tracks them as the user speeds up or slows down. This is what makes the detector speed-adaptive.
3. **Event localisation.** The wavelet signal at the event scale marks a region around each event (Stage 1). The exact instant is the acceleration peak inside that region (Stage 2).

## Step 1: from acceleration to scale energy

**Resultant acceleration.** Take the Euclidean norm of the three accelerometer axes. This makes the signal independent of how the sensor is oriented on the hand. Low-pass it with a 6th-order Butterworth filter (zero-phase) and split it into overlapping sliding windows.

**Wavelet transform.** Within each window, compute the CWT with a Morlet mother wavelet over scales $s = 1 \ldots S_{\max}$:

$$\mathrm{CWT}(s,n) = \frac{1}{\sqrt{s}} \int_{-\infty}^{+\infty} x(t)\, \psi^{*}\!\left(\frac{t-n}{s}\right) dt$$

Small scales capture short, sharp features (the impacts at contact and release). Large scales capture the slow rhythm of the whole stroke. For a real Morlet wavelet, scale and frequency are inversely related: $f \approx 0.81\, f_s / s$.

**Scale energy.** Sum the squared coefficients over time to get one energy value per scale:

$$E_s = \sum_{n} \left|\mathrm{CWT}(s,n)\right|^2$$

<p align="center"><img src="figures/fig3_cwt_energy.png" width="900" alt="(a) real hand acceleration with one analysis window highlighted and the wheel-reference events dotted; (b) the scalogram with the event and cycle scales marked; (c) the scale-energy curve with two peaks labelled mu-e for events and mu-c for cycles"></p>
<p align="center"><sub><i>Picture drawn from one participant's recordings (de-identified).</i></sub></p>

Because propulsion is periodic, $E_s$ has **two peaks**: one at the **cycle scale** $\mu_c$ and one at the **event scale** $\mu_e$, with $\mu_e < \mu_c$. Each stroke contains *two* events (contact and release), so the event rhythm is about twice the cycle rhythm and

$$\mu_e \approx \tfrac{1}{2}\,\mu_c .$$

That factor of two is the physical fact the speed adaptation relies on.

## Step 2: the speed-adaptive part (cadence adaptation)

People do not push at a constant rate. They start slowly, accelerate, cruise, ease off, and change posture or technique. As cadence changes, both energy peaks **slide along the scale axis**: faster pushing moves them to smaller scales and slower pushing to larger ones. A detector with a fixed scale would lose the events as soon as the user changed speed.

The paper's cadence-adaptation mechanism tracks the peaks from window to window, much as a tuner follows a sliding note:

<p align="center"><img src="figures/anim_cadence_adaptation.gif" width="860" alt="Animation: the analysis window slides along one participant's real slow, medium and fast trials joined end to end; the current scale-energy curve is overlaid on the prior from the previous window, and the tracked event and cycle scales step down as cadence rises"></p>
<p align="center"><sub><i>Picture drawn from one participant's recordings (de-identified).</i></sub></p>

For each new window $i$:

1. **Predict.** The previous window's result is the prior estimate $E_s^{-}$. It is described by the two-Gaussian shape fitted around the last $\mu_e^{-}$ and $\mu_c^{-}$.
2. **Measure the shift.** Cross-correlate the prior with the current energy curve. The lag that maximises the correlation is the **scale shift** $t$, which says how far the cadence moved since the last window:
   $$t = \arg\max \left( E_s \star E_s^{-} \right), \quad s \in [1, S_{\max}]$$
3. **Split the curve.** Shift the old peak positions by $t$ and find the energy minimum between them. This valley $s_t$ separates the event region from the cycle region:
   $$s_t = \arg\min_{\mu \,\in\, [\mu_e^{-}+t,\ \mu_c^{-}+t]} E_s(\mu)$$
4. **Update.** The new cycle scale $\hat\mu_c$ is the energy peak above the valley, and the new event scale $\hat\mu_e$ is the peak below it. Together they form the posterior estimate, which becomes the prior for the next window.
5. **Check for abrupt changes.** If the shifted range falls outside the scale range ($\mu_e^{-}+t \le 1$ or $\mu_c^{-}+t \ge S_{\max}$), or the two scales break the factor-of-two relation ($|\hat\mu_c/\hat\mu_e - 2| \ge 0.2$), the change was too fast to track by shifting. In that case a two-term Gaussian mixture is fitted to the energy curves to re-initialise the estimate.

<p align="center"><img src="figures/fig4_cadence_adaptation.png" width="900" alt="(a) cycle time per stroke measured by the instrumented wheel and the cycle time implied by the tracked cycle scale from the IMU alone, agreeing across slow, medium and fast trials; (b) scalogram with the tracked event and cycle scales overlaid; (c) scale-energy curves for the slow, medium and fast trials, with both peaks moving to smaller scales as cadence increases"></p>
<p align="center"><sub><i>Picture drawn from one participant's recordings (de-identified).</i></sub></p>

The figure uses real data: one participant's slow, medium and fast trials (45 s of each), joined end to end. The dashed lines mark the joins.

- **Panel (a)** shows the result. The cycle time implied by the tracked scale, computed from the hand IMU alone, follows the cycle time measured by the wheel from about 1.3 s down to about 0.85 s per stroke. It re-locks within a window or two of each change.
- **Panel (c)** shows why. As the person speeds up, both energy peaks move left together, and the event scale stays at almost exactly half the cycle scale (126/251, 97/196, 85/170).

The paper credits this mechanism for avoiding the false detections that purely shape-based (peak-picking) methods suffer when push style or speed changes.

## Step 3: finding the exact instants

*This figure uses a synthetic signal to show the logic.*

<p align="center"><img src="figures/fig5_detection.png" width="900" alt="(a) the wavelet signal at the event scale, with one peak per hand contact (blue) and hand release (orange); (b) the raw acceleration with shaded search regions and detected instants as triangles, aligned with dotted reference lines from the instrumented wheel"></p>
<p align="center"><sub><i>Synthetic signal, generated for illustration. Not participant data.</i></sub></p>

- **Stage 1: regions.** Read the CWT along the tracked event scale to get $\hat{x}_e = [\mathrm{CWT}(\hat\mu_e,1), \ldots, \mathrm{CWT}(\hat\mu_e,M)]$. This is a smooth oscillation at the event rhythm, and each of its peaks marks the neighbourhood of one event. The cycle-scale signal $\hat{x}_c$ is built the same way and gives the stroke rhythm.
- **Stage 2: instants.** Inside each region, the sample with the **largest unfiltered resultant acceleration** is taken as the event instant. This uses the sharp impact the hand makes when it lands on or leaves the rim.
- **Labelling.** Events alternate contact, release, contact, release, and each push runs from a contact to the release that follows it.

## How it was validated

| | |
|---|---|
| Participants | 23 (14 male, 9 female), including 9 experienced manual wheelchair users |
| Setup | Instrumented wheelchair on a roller platform |
| Hand sensor | One IMU on the dorsal hand over the 3rd metacarpal; triaxial acceleration (±160 m/s²) at 100 Hz |
| Reference | SMARTWheel force- and moment-sensing push-rims, 240 Hz |
| Trials | Self-selected slow (0.4 ± 0.2 m/s), medium (0.6 ± 0.2 m/s) and fast (0.8 ± 0.2 m/s) propulsion for 1 min each, plus one trial of more than 5 min. Participants were encouraged to vary posture and push pattern. |
| Synchronisation | Three taps on the push-rim at the start and end of every trial |
| Ethics | University of Alberta Research Ethics Board, Pro00115722 |

**Reference events.** The reference events come from the SMARTWheel moment about the lateral axis. First the offset is removed (the median over a 10 s no-contact period). Then a threshold of 5 standard deviations of that period is applied, and contact and release are the crossings. The IMU events were then matched to the reference events to compute accuracy, F1, precision, sensitivity and timing error.

## Results reported in the paper

<p align="center"><img src="figures/fig6_reported_results.png" width="860" alt="Left: accuracy 96%, F1 98%, precision 96% and sensitivity 99% for both hand contact and hand release, with standard deviations. Right: timing errors of 10 ± 20 ms (contact), 20 ± 30 ms (release), 10 ± 60 ms (push duration) and −20 ± 80 ms (recovery duration)"></p>
<p align="center"><sub><i>Aggregate values as reported in the paper (23 participants). Not recomputed here.</i></sub></p>

| Metric, mean (SD) | Hand contact | Hand release |
|---|---|---|
| Accuracy | 96 % (7) | 96 % (7) |
| F1-score | 98 % (4) | 98 % (4) |
| Precision | 96 % (6) | 96 % (6) |
| Sensitivity | 99 % (3) | 99 % (3) |
| Absolute timing error | 10 ± 20 ms | 20 ± 30 ms |

- **Durations.** Push-duration error was 10 ± 60 ms and recovery-duration error −20 ± 80 ms, which is 0.4 ± 2.0 % and −0.6 ± 3.0 % of the cycle.
- **Precision of the instants.** The mean event-timing error was about one IMU sample (10 ms).
- **Subgroups.** Differences between subgroups (sex, experience, speed) were statistically significant in places, but small: within 2–3 samples.

## How an implementation should work

A step-by-step specification is in [**docs/IMPLEMENTATION_GUIDE.md**](docs/IMPLEMENTATION_GUIDE.md). It covers inputs and outputs, every parameter and its role, the tracking loop, how to label and pair events, how to evaluate against a reference, and the pitfalls that matter in practice. In summary:

```mermaid
flowchart LR
    A[3-axis hand<br/>acceleration] --> B[resultant + low-pass]
    B --> C[overlapping windows]
    C --> D[Morlet CWT<br/>per window]
    D --> E[scale energy E_s]
    E --> F{cadence adaptation}
    F -->|shift t, valley s_t| G[event scale μe<br/>cycle scale μc]
    G -->|prior for next window| F
    G --> H["Stage 1: x̂e peaks<br/>= event regions"]
    H --> I["Stage 2: max raw #124;a#124;<br/>in each region"]
    I --> J[alternate labels:<br/>contact / release]
    J --> K[push, recovery,<br/>cycle time, cadence]
```

## Limitations

These limitations are stated in the paper:

- **Lab setting.** The method was validated on a roller platform. In daily life, chair acceleration, turns and slopes also affect the accelerometer. The CWT on the resultant acceleration is expected to be less sensitive to these than peak-picking methods, but the exact instants may need adjustment in the field.
- **Sensor placement.** Only the hand placement was validated. Other placements, such as the wrist, still need to be tested.
- **Untuned adaptation.** How to tune the cadence adaptation to further reduce false positives and false negatives was not studied.
- **Sudden changes.** How the mechanism reacts to very sudden changes in the signal, such as an abrupt speed change or an unexpected hand movement, was not studied.

## Earlier versions

- Fathian R, Noamani A, Ho C, Rouhani H. Manual wheelchair stroke time estimation using hand-mounted sensor. CSME International Congress, Charlottetown, 2021. *Progress in Canadian Mechanical Engineering*, vol. 4.
- Fathian R, Khandan A, Ho C, Rouhani H. Estimating push phase duration of wheelchair propulsion using hand mounted IMU. *Topics in Spinal Cord Injury Rehabilitation* 29(Suppl):233, 2023. 10th National Spinal Cord Injury Conference, Toronto. Student Competition (Technology Innovation), 2nd Place Award.

## Citation

```bibtex
@article{Fathian2024WheelchairIMU,
  author  = {Fathian, Ramin and Khandan, Aminreza and Rahmanifar, Nasim and Ho, Chester and Rouhani, Hossein},
  title   = {Feasibility and Validity of Wearable Sensors for Monitoring Temporal Parameters in Manual Wheelchair Propulsion},
  journal = {IEEE Journal of Biomedical and Health Informatics},
  year    = {2024},
  volume  = {28},
  number  = {9},
  pages   = {5239--5246},
  doi     = {10.1109/JBHI.2024.3407525}
}
```

The wavelet-energy approach builds on time-frequency gait-event detection by Khandelwal and Wickström (IEEE TNSRE 2016; Gait & Posture 2018).

## License

The text, figures and animation on this page are licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit: Ramin Fathian, with a link to this page. They are original illustrations, made from synthetic signals or from de-identified study recordings, and are not reproductions of the paper's figures. The article itself is © 2024 IEEE. Read it at the [DOI link](https://doi.org/10.1109/JBHI.2024.3407525).
