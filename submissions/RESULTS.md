# ButterflAI development results

[Executed Week 8a](weeks/week_08/08a_train.ipynb) · [Course report](weeks/week_08/scoreboard2_report_zohare11.json) · [Frozen candidates](weeks/week_08/candidates.json) · [Separate history audit](weeks/week_08/history_audit.json) · [Methods and sources](METHODS.md) · [Voice review](VOICE_REVIEW.md)

## Decision

**Keep the three frozen course candidates.** The classical model has the lowest course NLL, **−38.5817**. The strongest neural fit is 0.3021 higher, below the course's 1.0019 resolution floor. The published classical reference is −38.5666, and the local replay is −38.5869. The differences from those benchmarks are too small to claim a win. No prediction on cycles 16, 20 or 22 has been scored in this work.

The larger exploratory improvement from lag bands is **mostly re-sightings of returning groups, with about +0.6 nats per hemicycle-year beyond a return term**. The separate return study links the effect to catalogue identity across far-side passages. No return term, custom spline or lag-band variant was added to the class report or candidate file.

## Course comparison

All rows use cycles 14, 19 and 21, both hemispheres. NLL is in nats per hemicycle-year and lower is better. Gain is reference NLL minus model NLL. Each standard error is calculated on paired changes. The cycle SE groups north and south together. KS is the median time-rescaling discrepancy from Exp(1).

| Course model | NLL | Gain | Wing SE | Cycle SE | KS |
|---|---:|---:|---:|---:|---:|
| Neural reference | −35.6957 | 0 | — | — | 0.0334 |
| **Classical candidate** | **−38.5817** | +2.8860 | 0.4591 | 0.6896 | 0.0284 |
| **Neural candidate, stronger starting history** | **−38.2796** | +2.5839 | 0.4273 | 0.5838 | 0.0241 |
| **Hybrid candidate** | **−36.0572** | +0.3615 | 0.2264 | 0.2455 | 0.0427 |
| Neural without history | −35.7332 | +0.0375 | 0.1152 | 0.0409 | 0.0409 |
| Match initial total only | −35.7272 | +0.0315 | 0.0044 | 0.0069 | 0.0329 |
| Discount crowded parents | −35.6860 | −0.0097 | 0.0248 | 0.0339 | 0.0348 |

The classical candidate led the neural candidate in five of six wings. Their paired gap has cycle SE 0.1141, but the larger seed floor applies. Two changes clear that floor against the neural reference. Starting the neural model with the training fold's 60-day history strength also beats a count-matched start by 2.5524 ± 0.4288 (wing SE). The mass barely moves during 150 steps. This tests the starting strength at a limited budget. It does not show that unconstrained training would converge to the same result.

**Timing calibration.** All seven models have their worst KS in 14S. The neural reference reaches 0.1272 there, compared with its median of 0.0334. Its integrated rate along the observed history totals 497 detections against 639 recorded. The classical, stronger-history neural and hybrid candidates give 611, 564 and 581 with KS distances of 0.0658, 0.0758 and 0.0906, respectively. The hybrid also reaches 0.0482 in 19N. Fitting the overall count more closely can still leave poorly calibrated gaps. The [per-wing report](weeks/week_08/scoreboard2_report_zohare11.json) preserves the individual values.

Longitude is a separate conditional mark. The aperture alone gains 1.23910 nats per event over uniform longitude. The nest mixture adds **0.03448**, with wing SE 0.00988 and cycle SE 0.01425. All rows use the same mark. It never enters the ground ranking.

## Checks on generated data

**Week 7 longitude.** At fixed event times and latitudes the fitted mixture underpredicts close pairs 20–34 days apart. In each of the six scored wings the observed co-location ratio exceeded all 200 simulated ratios. The 14S value was 1.358 against a simulated 95th percentile of 1.191. Two of six observed median absolute distances from the central meridian and three of six east fractions fell inside their pointwise 90% ranges. The [simulation plot in Week 7](weeks/week_07/07_longitude.ipynb) shows each wing. Even [widening the counting window](METHODS.md#longitude-grid-sensitivity) by 0.5° for the simulated pairs alone left all six observations above the simulated 95th percentile. In 19N the margin was only 0.0011, small enough for simulation noise to matter. The mixture improves average log score while missing this pattern.

**Week 8a classical model.** Each row compares the observations with 200 simulations of both hemispheres from that cycle's training fit. The ranges are the 5th–95th percentiles. Bold observations fall outside. The gap is the absolute difference between the two 95th-percentile detection times measured from the respective 15° crossings, in years. Integrated rates in the course report above use observed history. These simulations generate their own histories, so the counts can differ.

| Cycle | North count | Simulated north | South count | Simulated south | Gap (yr) | Simulated gap (yr) |
|---|---:|---:|---:|---:|---:|---:|
| 14 | **614** | 639–810 | 639 | 527–678 | **0.0048** | 0.0544–1.1204 |
| 19 | **1,590** | 1,282–1,501 | 1,121 | 1,098–1,312 | 0.3150 | 0.0274–0.8146 |
| 21 | 1,025 | 915–1,101 | 1,049 | 918–1,123 | 0.4149 | 0.0186–0.7586 |

The generator overpredicts the northern count in cycle 14 and underpredicts it in cycle 19. It rarely matches the close alignment of the two endings in cycle 14. The time-rescaling check above identifies 14S despite its count falling inside the simulated range. Each simulation uses the held-out cycle's own area-based amplitude, which would not be known in advance. Re-aligning each simulated wing on its own events, as the observed wings are, leaves the cycle-14 end-gap flag in place (0.0048 against a simulated 5th percentile of 0.0528). Three cycles and correlated diagnostics limit generalization. [Reproduction code](METHODS.md#checking-the-classical-generator)

## Timing and area

The supplied clock uses the held-out wing's observations to locate its 15° crossing. The area maximum uses its full record. These are retrospective inputs. For the sensitivity checks below, replace either input or both with estimates from training cycles alone. In each row the same classical field shape is used in the two history arms and each arm refits its scale and weights on training data. Results cover all nine development cycles. The change in the cycle set explains why the absolute scores differ from those above.

| Input setting | Exponential NLL | Bands NLL | Paired gain ± cycle SE | Excluded |
|---|---:|---:|---:|---:|
| Course crossing and area | −31.2656 | −32.5944 | +1.3288 ± 0.0724 | 0 |
| Training mean area | −30.2318 | −31.6930 | +1.4611 ± 0.0897 | 0 |
| Training estimate of crossing | −28.9697 | −30.5911 | +1.6214 ± 0.1383 | 3 |
| Replace both | −28.0411 | −29.7786 | +1.7374 ± 0.1655 | 3 |

**Compare within rows first.** Moving the 17-year window excludes three detections in 23N. The median absolute crossing error was 0.819 years. On the separate common-calendar check all settings use the same 16,608 events, an average overlap of 16.079 years per wing, and the same integration limits within each wing. A training-only crossing costs the exponential control 2.5234 ± 0.8875 nats per hemicycle-year. Training mean area costs 1.0826 ± 0.4130. Neither shift can be read off the course's +0.0028 ± 0.0163 wing-SE control for using a globally fitted drift. That control still estimates each scored wing's own crossing.

| Common dates and events | Exponential NLL | Bands NLL | Gain ± cycle SE |
|---|---:|---:|---:|
| Course crossing and area | −32.8159 | −34.2271 | +1.4111 ± 0.0714 |
| Training mean area | −31.7333 | −33.2855 | +1.5522 ± 0.0894 |
| Training estimate of crossing | −30.2925 | −32.0181 | +1.7256 ± 0.1548 |
| Replace both | −29.3192 | −31.1681 | +1.8490 ± 0.1849 |

These are sensitivity tests. LOCO can use later cycles in training. A rolling forecast has a different information set. [Methods and reproducible overlap check](METHODS.md#common-calendar-check)

## Exploratory evidence and limitations

**What the history model learns.** In the [return investigation](RETURN_AUDIT.md), large groups disappear near one limb and can reappear about 14–16 days after their last sighting under a fresh identifier. The estimated return probability sums to 2,493 of 16,611 development detections, about 15%. Events with fitted return probability above one half contribute +1.165 of +1.335, roughly 87% of the broad bands gain. With the return term already present, switching history models improves NLL by +0.598 ± 0.049 (cycle SE). These are separate calculations. The residual could include missed returns. This evidence does not establish new emergence dynamics.

**How sensitive is the attribution?** The 87% fraction ranges from 84% to 90% when one cycle's contributions are omitted at a time. In a separate follow-up, smooth area weighting reassigned about 60% of the exponential history term's expected count to possible returns. Its paired gain over a fixed area threshold with a fitted lag offset was +0.687 ± 0.085, positive in 17 of 18 wings. A planned second term near 31 days added essentially nothing. A revised lag near 42 days yielded +0.072 ± 0.026 (both uncertainties are cycle SEs). These joint research fits share a development-wide initialization. See the [return audit](RETURN_AUDIT.md) for the different denominators, the change of lag and the limits of the identity inference.

**What changed the score.** With the classical shape fixed on all nine development folds, changing exponential time responses to intervals at the original two latitude widths gains 1.1328 ± 0.0849. Adding a 1° channel gains another 0.1959 ± 0.0590. The full change helps all 18 wings. The paired cycle bootstrap interval for the gain is 1.20–1.47. Refitting the field with the spline changes the banded NLL by only 0.0475 ± 0.0659. Overlapping training samples and development inspection limit these uncertainty estimates.

**Rotation follow-up.** On the six course wings the matched spline history comparison goes from −38.6838 to −39.9710. After inspecting the broad peak, splitting the interval around one synodic rotation gave −40.4485. This extra gain was 0.4776 ± 0.1866. Across all nine development cycles the extra gain was 0.4887 ± 0.0807, dropping to 0.325–0.345 under one-day timestamp perturbations. All these intervals are exploratory. The separate 87% attribution was measured for the broad bands, not the refined partition.

**Separate spline simulation.** In 48 draws from the broad-band spline fit, the northern count in cycle 14 was 614, below the simulated 5th percentile of 641 (median 728.5). The south count of 639 was within the simulated range. The observed gap between the wings' 95th-percentile detection times was 0.0048 yr. Simulated gaps had 5th percentile 0.092 and median 0.495 yr. The independent generator overpredicts northern counts and rarely matches such synchronized endings. This example cannot establish a population-wide effect.

## Notebook status

| Week | Evidence |
|---|---|
| [1 · Counting process](weeks/week_01/01_counting_process_development.ipynb) | Fresh development replay resolves the earlier saved execution-order error in a copy. SHA-256, event identity, ties, synthetic counts and CSV readback passed. |
| [2 · Time rate](weeks/week_02/02_rate_1d.ipynb) | Existing submission inspected, all 52 code cells executed without a saved error. No rerun. The separate edit under `weeks/` remains untouched. |
| [3 · Latent belt](weeks/week_03/03_latent_belt.ipynb) | Fresh run. Largest synthetic shared-parameter error 1.46%. Amplitude errors averaged 2.3%. Amplitude-dependent width improved 15/18 wings by a mean 0.6507 ± 0.2879 (cycle SE). The drift was 8.027 years versus the release's 8.024. |
| [4 · First scoreboard](weeks/week_04/04_scoreboard1.ipynb) | Existing submission inspected, all 63 code cells executed without a saved error. No rerun. |
| [5 · Neural fields](weeks/week_05/05_neural_fields.ipynb) | The local verification run executed the same 62 code cells plus one cache check. The submission contains the source. The separate executed copy and experiment notes remain local. |
| [6 · Memory](weeks/week_06/06_memory.ipynb) | Fresh run with cached fits. Classical gain +2.5674 ± 0.3878, neural gain −0.1979 ± 0.2298 (cycle SE). No clear time-direction signal. Equality in the parent rule creates an invalid apparent +82.8983 gain. |
| [7 · Longitude](weeks/week_07/07_longitude.ipynb) | Fresh run. Masking likely return lags left +0.00338 ± 0.00433 nats per event (cycle SE). At 20–34 days the future scored better than the past. The sign runs against simple forward triggering. |
| [8a · Second scoreboard](weeks/week_08/08a_train.ipynb) | Earlier fresh run with three candidates frozen. This revision changes the narrative only. Mesh, validation guards, analytic mass, timestamp and synthetic boundary checks passed. The physical discrepancies above remain. |
| 8b · Reveal | No evaluator in the fetched history. Compatibility and performance on the three reserved cycles remain unverified. |

## Reproduction and custody

Run the executed copies in Jupyter from this clone with its existing `.venv`, full profile, seed 42 and student ID `zohare11`. Use a fresh kernel and Run All. The training runs used macOS MPS, Python 3.13.6, NumPy 2.5.4, pandas 3.0.6, SciPy 1.18.1, PyTorch 2.14.1, Lightning 2.6.6 and nbclient 0.11.0. Each new copy includes its own definitions. No submission imports private analysis scripts. Checkpoints under `data/derived/` are local. The class report and candidate file are byte copies of the original exports. Leave the freeze in place.

The eight new files from [course revision b19e4f1](https://github.com/SwRI-IDEA-Lab/butterflai2/tree/b19e4f1) were restored to the working tree and checked byte for byte. Local HEAD and origin/main remain at 05ed8ce. The Week 3 and Week 6 copies adapt published solution code. Week 7 reuses released Week 8a components where identified. Personal explanations and the voice handoff remain open.

Two identical Week 8a processes overlapped and shared the checkpoint directory before one was stopped. Individual checkpoint authorship and training timings are therefore uncertain. A separate fresh-kernel check verified all 21 fold checksums against the seven stored model results. It recomputed all 42 held-out NLLs, KS values, counts and shifts with zero numerical discrepancy and checked that each candidate is the minimum-NLL row in its family. Refining the background mesh fourfold changed each course mean by at most 0.0006. These tests verify the saved fits and reported scores. They do not establish that restarting training on a different device would recover identical weights.
