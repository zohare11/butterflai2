# When a returning group gets a new identifier

[Development results](RESULTS.md) · [Data and methods](METHODS.md) · [Week 7 longitude check](weeks/week_07/07_longitude.ipynb) · [Week 8a analysis](weeks/week_08/08a_train.ipynb)

**Exploratory evidence from development cycles only.** The broad lag bands mainly predict re-sightings of returning groups. Allowing explicitly for returns still leaves a gain of about **+0.6 nats per hemicycle-year**. No return term entered the course report, candidates or model ranking.

## Why two different time gaps appear

An event is the first sighting of a catalogue ID. A long-lived sunspot group can cross the far side and acquire a new ID when it reappears. The gap from its **last** sighting to another ID's first sighting at a similar latitude peaks at 14–16 days in both survey eras. Measuring from the **first** sighting of each ID instead includes the original visible passage and can put the peak near a full rotation.

The descriptive check counted first sightings within 3° of each earlier group's last absolute latitude, within the same hemisphere and cycle. For groups above 300 millionths of a solar hemisphere (MSH) at their last sighting, the peak daily rate was 3.17 times the 40–80 day background in the early era and 3.16 times in the late era. The corresponding ratios below 50 MSH were 1.14 and 1.11. This area dependence is consistent with survival. The composite provides no verified cross-rotation identities. [Henwood, Chapman and Willis (2010)](https://doi.org/10.1007/s11207-009-9419-5) address the difficulty of linking recurrent groups.

## Three quantities with different denominators

- **About 15% of development detections.** Divide fitted return intensity by total intensity at each detection. These fractions sum to 2,493.36 out of 16,611. A stricter classification, fraction above 0.5, flags 1,890 events (11.4%). Both are model estimates.
- **About 87% of the broad bands' net score gain.** Sum the difference in log intensity on the flagged events. Those terms contribute +1.16535. Other events contribute +0.23533 and the difference in integrated intensity costs 0.06565. Together they give +1.33503. Omitting one cycle at a time from the nine paired contributions puts the ratio between 84.1% and 90.0%. This is an influence check with fixed fits. It does not quantify uncertainty in the return labels.
- **About 60% of the exponential history contribution.** In a separate follow-up, exponential history accounts for 48.0% of the expected training count in the original fit. Its share falls to 30.0% after accounting for returns with a fitted lag offset, 20.3% with smooth area weighting, and 17.9% with an exploratory second return. Relative to 48.0%, the last two estimates imply a reduction of 58–63%. Nearby groups and returns can explain the same events, so this reassignment cannot identify a physical cause for the remainder.

## What remains after refitting

All gains below are in nats per hemicycle-year. Each fit uses both hemispheres of eight development cycles for training and scores the ninth. Repeat across cycles 12, 13, 14, 15, 17, 18, 19, 21 and 23. The paired cycle SE is the sample standard deviation of the nine north–south mean differences divided by three. The training sets overlap.

**First comparison.** A return becomes possible after more than one day without another sighting. Use the latest observed area and latitude, stop using that sighting when a new one arrives, and require area above 150 MSH. The return density is centered at a latitude-dependent half rotation, with Gaussian widths of 3 days and 1.5°. Integrate its mass over the available time and latitude window. The baseline exponential history and the broad lag bands each get this same return term and their own refit. The bands gain **+0.598 ± 0.049** across 18 wings, positive in all 18. This comparison allows the background and history weights to adapt. It answers a different question from assigning the original gain to events.

**Follow-up.** Fit the lag offset inside each training fold, then replace the hard threshold with an area weight proportional to area divided by area plus a fitted scale. The smooth weight improves the paired score by **+0.687 ± 0.085** in 17 of 18 wings. The original second-return formula targeted about 31 days and gave essentially zero gain. A revised lag near 42 days, one rotation after the first return, added **+0.072 ± 0.026** in 16 of 18 wings. This revised lag departs from the original plan. At 1,000 MSH the fitted contribution can exceed one expected detection per disappearance. A literal one-to-one return probability cannot do that. Fragmentation and distinct nearby groups are plausible alternatives.

## How much to trust the comparison

The follow-up uses daily observations beyond the first-sighting table. It keeps longitude out of the return intensity. The scored wing supplies its own track and whole-record area, and lifetime peak area determines event inclusion. The shared drift is estimated inside the training fold. These joint two-sweep research fits also inherit a starting fit from all 18 development wings. That initialization can transmit information from the scored cycle even when both arms share it. The audit is retrospective. Neither the 87% attribution nor the +0.598 gain directly estimates the effect in the later, refined spline comparison.

**Provenance.** The December 13 R1 and R2 studies used the [same composite and selection](METHODS.md#from-a-daily-catalogue-to-one-event-per-group) as the notebooks. A separate calculation rebuilt 144 wing scores across eight research fits from saved event intensities and integrated rates, within 2.2 × 10⁻¹⁴ of the stored values. It also checked event times, the shared control and the paired cycle differences. This summary includes the key figures and arithmetic. The local exploratory fit archives are outside the submission, so independent refitting requires those research scripts. No reserved-cycle scores were calculated.
