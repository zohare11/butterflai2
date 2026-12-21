# How to read the ButterflAI development runs

[Results and run instructions](RESULTS.md) · [Questions to discuss](VOICE_REVIEW.md)

## From a daily catalogue to one event per group

The input is a **composite of daily sunspot group measurements**. It combines ground-based observing programmes and their catalogue conventions. There is no single detector calibration for this product. The [project data dictionary](https://github.com/SwRI-IDEA-Lab/butterflai2/blob/b19e4f1/data/README.md) traces it to [ButterflAI 1.0 at 1ccad8a](https://github.com/SwRI-IDEA-Lab/butterflai/tree/1ccad8a/data). The runs use the local CSV, without downloading replacement surveys.

| File property | Value |
|---|---|
| Input | `data/composite_sunspot_groups_daily_measurements_10_23.csv` |
| SHA-256 | `be5b107506ab82fcf9658b961f798dbca338854924af22d04b0756d277061dcf` |
| Rows | 314,648 total, 249,752 identified, 46,110 distinct groups |
| After cuts | 22,122 groups across cycles 12–23, both hemispheres |
| Development | 16,611 groups in 18 hemispheric cycles, 522–1,590 groups per wing |
| Reserved | Both hemispheres of 16, 20 and 22. No evaluation on these cycles in the new work. |

The early source is the Royal Greenwich Observatory photographic record. [NASA Marshall's archive](https://solarscience.msfc.nasa.gov/greenwch.shtml) explains its dates, quantities and subsequent data sources. The project's later source is the [Debrecen Photoheliographic Data archive](https://www.ngdc.noaa.gov/stp/space-weather/solar-data/solar-features/sunspot-regions/Debrecen/Debrecen_Photoheliographic_Data/). Its [catalogue specification](https://www.ngdc.noaa.gov/stp/space-weather/denig-files/IncomingData_11aug13/debrecen/dpd_list/documentation/format_debrecen-sunspot-catalog.pdf#page=3) describes group positions formed from individual spots with corrected-area weights. Substituting the continuation distributed by NASA would change the product. Original images, full survey code mapping and the composite's cross-catalogue matching history are absent.

1. **Clock.** Use the project's UTC convention. Convert the calendar timestamp to decimal year using 365 or 366 days as appropriate. All identified rows have full timestamp fields, so the code's missing-time fallback is unused. The historic fields do not establish a modern clock precision. The model uses 365.25 days per year for lag conversion.
2. **Position.** Use the first observed heliographic latitude and longitude in degrees after sorting by time. Latitude is positive north. The fit models absolute latitude within a hemisphere. Group labels and the first non-null cycle are inherited. The development table includes one group with conflicting cycle labels. Thirty-seven groups have multiple latitudes at their earliest timestamp. Keeping file order in ties shifts the shared drift estimate by about 0.00061 yr. This test measures the drift sensitivity only.
3. **Selection.** Require peak foreshortening-corrected area above 30 millionths of a solar hemisphere (MSH). First observed position and peak selection use different records. The median reported area uncertainty at the selected peaks is 7.7052 MSH. A reduction by one reported uncertainty crosses the cut for 515 groups (3.10%). This is a threshold sensitivity count. The error distribution, correlations, time and positional uncertainties are unspecified. A probability of inclusion would require additional assumptions. [Week 1 check](weeks/week_01/01_counting_process_development.ipynb)
4. **Conditioning.** For each group take one peak row with a cycle label and peak area above 50 MSH. Sum by day and hemisphere, fill empty days with zero, smooth with a centered 365-day mean and divide the within-cycle maximum by 1,000 MSH. Twenty-three selected events lack a cycle on their peak row and cannot enter the peak-row table. Remove reserved cycles before smoothing. Week 8a checks that independently computing the maximum for each development hemisphere gives the same values to numerical precision.
5. **Observation window.** The composite lacks observing-day flags. The project reports mean coverage near 0.99 from external logs. We assume complete exposure for this span. A missing day, a spotless day and a limb selection effect cannot be distinguished from event counts alone. First detection can trail physical emergence by several days. The median absolute central meridian distance here is about 64°. These limitations are most consequential for the short-lag and rotation results.

The early and late eras are approximate. First detections in cycle 12 include 9 rows with survey code 2 alongside the usual 1004. Cycle 21 includes 5 rows with 1004 and cycle 23 includes 5 with 1002 alongside the usual 1003. Only two development cycles are in the later era. A contrast between eras cannot isolate an instrument effect.

## What the score measures

The observed data are points in time and latitude. A conditional intensity assigns a rate to each location and time, in events per degree per year. A high value at every observation is insufficient because the integral charges for all the predicted events, including in empty regions. For one held-out wing the lower-is-better score is

$$
\mathrm{NLL}/\mathrm{yr} =
\frac{\int_{-6}^{11}\int_0^{60}\Lambda(x,s\mid\mathcal H_s)\,dx\,ds -
\sum_i \log \Lambda(x_i,s_i\mid\mathcal H_{s_i})}{17}.
$$

All logs are natural. The unit is nats per hemicycle-year. Each wing contributes equally to a mean. Only compare scores on the same events, domain, units and information set. A 1D time likelihood and a 2D time–latitude likelihood have different density units.

**Time coordinate.** The equatorward trend motivates a shared exponential drift with a separate crossing date per wing, following the measurements discussed by [Hathaway (2011)](https://doi.org/10.1007/s11207-011-9837-z). The shared drift is estimated on the training wings in each leave-one-cycle-out fold. Subtract the fitted 15° crossing from decimal year to obtain $s$. Durations do not change. Both hemispheres of the scored cycle leave training together.

**Information available.** The course permits estimating the held-out shift from that wing's full track with the training drift fixed. Its whole-cycle area maximum is also available. These are retrospective inputs, sometimes called oracle covariates. Removing the held-out wing from training does not turn this into a real-time forecast. The separate sensitivity calculation substitutes training-only area and crossing estimates. Compare the two history arms within each setting because a shifted calendar window can change which events are included.

**Scale.** The reference field is a deterministic equatorward belt with a time-dependent amplitude and width. Its emission is $c\,\mathrm{softplus}(B-1)$ with exponent and threshold fixed at one. There is one global $c$ per fit. When $B$ is large the rate is approximately $cB$. Thus a change in field amplitude, neural output bias or hybrid multiplier can offset a change in $c$. Report the product, inspect the conditional profile, and avoid interpreting absolute field strength as a magnetic measurement. Slow history can also absorb background variation.

**Parameterizations.** [Pérez et al. (2018)](https://doi.org/10.1609/aaai.v32i1.11671) motivate feature-wise affine modulation (FiLM). Conditioning a common network on log area and hemisphere lets the field vary between wings without fitting a separate network for each. The hybrid multiplies the classical field by a neural correction initialized to one. [Eilers and Marx (1996)](https://doi.org/10.1214/ss/1038425655) motivate coefficient-difference penalties on B-splines. The exploratory spline smooths log field in both coordinates. It estimates the reference drift, width, time distribution and amplitude scaling within the fold. Its knots, ridge penalties, amplitude trend and initial fixed $c$ are design choices. They have no independent physical calibration. Development inspection preceded the final implementation.

**History.** [Hawkes (1971)](https://doi.org/10.1093/biomet/58.1.83) motivates using earlier events to model conditional rate and cautions against inferring mechanisms from second-order structure alone. The reference uses exponential lags of 2, 5, 15 and 60 days crossed with Gaussian widths of 3° and 10°. Positive lags only, in the same wing. The history compensator integrates over the remaining time and clips latitude at 0° and 60°. The mesh is used for the background alone.

The separate audit tests piecewise-constant lag responses, a flexible alternative related to [Reynaud-Bouret and Schbath (2010)](https://doi.org/10.1214/10-AOS806). The intervals start at 0, 2, 5, 15, 20, 34, 60, 120 and 240 days and end at 480 days. They allow a delayed peak near a rotation. First retain the two reference latitude widths, then add 1°. For each training fold freeze the estimated field shape, refit one global scale and the nonnegative kernel masses for **both** alternatives, and bound total full-space mass by 0.95. The original eight-channel fit remains a separate benchmark. Neither this interval choice nor a causal interpretation is supplied by the paper.

**Timing and simulation.** [Brown et al. (2002)](https://doi.org/10.1162/08997660252741149) give the time-rescaling rationale for comparing successive integrated rates with independent unit exponentials. The KS statistic measures marginal discrepancy. It cannot establish independence, and fitted models, ties and jitter affect its null distribution. The course uses a one-day uniform jitter for KS, applied to parents too. The primary likelihood keeps original timestamps. The audit moves held-out event times under three seeds to test sensitivity. Generation uses [Ogata (1981)](https://doi.org/10.1109/TIT.1981.1056305) thinning for decaying history and the branching construction of [Hawkes and Oakes (1974)](https://doi.org/10.2307/3212693) for additive lag intervals. The finite-domain simulation discards children outside the window. The background interpolation and independent hemispheres are approximations.

## Longitude is a separate mark

Only the explicitly assigned Week 7 and 8a mark calculations enter this comparison. Longitude stays out of the ground intensity and ranking. Treat catalogue longitude as Carrington, convert decimal years to Julian dates, approximate the central meridian with a 27.2753-day synodic rotation from JD 2398167.4, and wrap longitude minus central meridian into $[-180°,180°)$. East is negative. The period is an approximation to the observer geometry. The [SunPy rotation documentation](https://docs.sunpy.org/en/latest/generated/api/sunpy.sun.models.differential_rotation.html) distinguishes the sidereal rate from an Earth-view rate. The group-track check uses this same frame, so it cannot independently verify the ephemeris.

The baseline is a circular density for *where a group is seen* given the rotating view. A concentration near the east limb can make an uncorrected uniform null very easy to beat. Estimate its bandwidth, density, rotation profile where used, and mixture weight on the training wings. Normalize the product of visibility and the longitude model around the full circle. Compare with the visibility model in **nats per event**. Scanning frames and selecting the best on the same wings can create apparent organization, as illustrated by [Pelt, Tuominen and Brooke (2005)](https://doi.org/10.1051/0004-6361:20041357).

[Henwood, Chapman and Willis (2010)](https://doi.org/10.1007/s11207-009-9419-5) establish why joining recurrent sunspot group records is a real measurement problem. A mask near one to three rotations and within 3° latitude removes plausible repeat appearances and may remove genuine neighbours too. It is a sensitivity check. Without cross-rotation identity or magnetic tracking, the residual cannot identify a triggering mechanism.

**A check of the fitted longitudes.** In [Week 7](weeks/week_07/07_longitude.ipynb), generate 200 sequences per scored wing using that fold's own fitted mixture weight, angular density and rotation law. Keep times, absolute latitudes and central meridians fixed. Every sequence uses its own earlier generated parents. Check median absolute central meridian distance, the percentage east of centre, and the fraction of 20–34 day pairs within 20° of each other divided by the wing's Section 3 moving-aperture null. This last denominator is a common plotting scale and never enters the sampler. Compare each observation to the inclusive 5th–95th percentile range. These 18 ranges are pointwise, conditional on the fitted parameters and correlated.

The conditional probability integral transform uses the observed parents. At each observation the randomized rank is the mass below the nearest mesh node plus a uniform fraction of its probability mass. Under the discrete model these sequential ranks should be independent and uniform, so the one-sample KS p-value is valid. A wing is flagged at p < 0.05. Four of six wings are flagged (14N, 14S, 19N, 19S). A toy case with a flat aperture, three grid positions and tied times checks the exact result. The transform depends on the angular origin and gridding. Its KS distance measures a different discrepancy from the ground model's time-rescaling KS.

## What the bands are predicting

The gain is **mostly re-sightings of returning groups, with about +0.6 nats per hemicycle-year beyond a return term**. A surviving group can cross the far side and receive a different identifier on reappearance. In the [separate return study](RETURN_AUDIT.md), the prominent interval from the **last** sighting to a new ID was 14–16 days. The time from **first** sighting to first sighting can be closer to a complete rotation. The event definition counts each new ID.

The [per-event decomposition](RETURN_AUDIT.md#three-quantities-with-different-denominators) gives two distinct estimates of how often this happens. Summing fitted return probabilities yields 2,493 expected re-sightings among 16,611 development events (15.0%). Applying a threshold of probability above 0.5 flags 1,890 events (11.4%). The flagged events contributed +1.165 out of the +1.335 net gain, about 87%. In a different comparison that includes a return term in both arms, fitting bands improves the score by +0.598 ± 0.049 (cycle SE). Subtracting the attribution from the original gain would answer a different question. Missed returns, detection delays and slow background variation could contribute to the residual. The composite lacks confirmed links between returning IDs.

The [follow-up](RETURN_AUDIT.md#what-remains-after-refitting) replaces a fixed size cutoff with a smooth dependence on the last observed area. In the training fits, the fraction of expected detections attributed to exponential history drops from 0.480 to 0.203, or 0.179 after adding a possible second return. This reallocates about 60% of the original history contribution. Those fractions measure expected counts. The 87% calculation above measures contributions to a paired score difference.

The return investigation used its own joint fits, initialized from the full development sample. This shared starting point can affect both arms after only two optimizer sweeps. Its attribution is evidence about the broad lag pattern. It does not give the exact return fraction of the separate optimized spline or its later lag refinement. No return term is in the class report, ranking or candidate freeze.

## Fitting and reproducibility cautions

In a separate exploratory continuation test, continuing the fold 12 history fit reduced training log likelihood by roughly 1,180 nats on one extra sweep and 290 more on the next, even though the original fixed-sweep control reproduced to four decimals. The official fitter, sweep counts and results are unchanged. Extra iterations warrant tracking the best training state.

The narrowest claim supported by the comparison is for this composite, split and model budget. Development inspection influenced model design. The independent stopping pilot fits cycles 12, 15, 17, 18 and 23, then selects on 13 every 15 epochs. It reached its minimum at 150 of 900. This same budget transfers from ten pilot training wings to sixteen per scoring fold and to a differently initialized hybrid. A neural seed spread of 1.0019 is borrowed from Week 5. Jitter seeds probe timestamp sensitivity and cannot measure training variation.

The [sensitivity results](RESULTS.md#timing-and-area) use two sets of windows. The notebook uses the full 17 years on each chosen clock. The supplemental check takes the intersection of the two calendar windows separately for each wing, starts both histories empty at the common left endpoint, keeps identical detections, and integrates up to the common right endpoint. It uses 801 temporal and 241 latitude nodes for the background plus the analytic truncated history mass. Divide the loss by the actual overlap in years per wing, then average wings. Group both hemispheres by cycle before computing the standard error. All four rows use the same events and exposure within each wing.

The [results](RESULTS.md) identify the executed copies and limits of the cache verification. The original replay uses shared data checkpoints. Keep code, software versions, input checksum, seed and fold membership with those results. The Week 3 cache key includes a digest of the event arrays, selection thresholds, amplitude search bounds, software versions, the fixed mesh and the functions that fit and score the model. Each of the three files must contain all 18 development hemispheres, the correct event counts, complete finite scores, valid KS distances and no events outside the window. The notebook writes a temporary file and checks that it reproduces the scores before replacing the cache. A failed write leaves the last complete file intact. Rebuilding all three fits reproduced the original score files byte for byte. Some inherited Week 8a checkpoint keys omit helper code dependencies, including the crowding and spline basis functions. Use an isolated fresh derived-data directory when the model code changes.

## Common-calendar check

This optional diagnostic uses the variables present after running Week 8a. It reads the existing fold fits, resets history at the common start, and leaves the course outputs unchanged. The numbers in the [timing table](RESULTS.md#timing-and-area) were checked in a fresh kernel.

```python
def matched_window(h, full_course=False):
    cycle=int(h[:-1])
    f=AUDIT_FIELDS["parametric"]["fold_params"][str(cycle)]
    assert set(f["train"]) == set(fold_split(cycle)[0]) and h not in f["train"]
    train=[k for k in f["train"] if k[-1]==h[-1]]
    a=np.exp(np.mean(np.log([AREA_AMPLITUDE[k] for k in train])))
    x,t=RAW_EVENTS[h]
    start=t[0]-held_arrays(h,f["mu_b_clock"])[1][0]
    predicted=start-CONDITIONAL.loc[CONDITIONAL.wing==h,"shift_error"].iloc[0]
    lo,hi=max(start,predicted)+S_A,min(start,predicted)+S_B
    if full_course:
        lo,hi=start+S_A,start+S_B
    use=(lo<t)&(t<hi)
    x,t=x[use],t[use]
    u=t-lo
    length=hi-lo
    assert length>0 and np.all(np.diff(t)>=0)
    banks=[(history_bank(x,u),history_compensator(x,u,length)),
           (band_history(x,u)["H"],band_cumulative)]
    results=[]
    for name,center,area in [("course",start,None),("mean area",start,a),
                             ("predicted crossing",predicted,None),("both",predicted,a)]:
        if full_course and name != 'course':
            continue
        fn=param_fn(f["fit"],h,area=area)
        times=S_2D if full_course else np.linspace(lo-center,hi-center,801)
        mass=integrate_2d(fn(LAM_2D[:,None],times[None,:]),(times,LAM_2D))
        scores=[]
        for j,arm in enumerate(["exponential","bands_1deg"]):
            p=AUDIT_RUNS["parametric"]["fits"][f"{cycle}_{arm}"]
            nu=np.array(p["nu"])
            coef=nu if j else beta_of(nu)
            H,integral=banks[j]
            hist=integral(x,u,coef,np.array([length]))[0] if j else integral@coef
            value=p["scale"]*fn(x,t-center)+H@coef
            scores.append((p["scale"]*mass+hist-np.log(value).sum())/length)
        results.append(dict(setting=name,wing=h,cycle=cycle,years=length,excluded=int((~use).sum()),
                            exp=scores[0],bands=scores[1],gain=scores[0]-scores[1]))
    return results

# On the original calendar interval and mesh, the same integral must recover the saved NLL.
archive = {(r["wing"], r["arm"]): r["nll"] for r in AUDIT_RUNS["parametric"]["rows"]}
for h in FIT_WINGS:
    check, = matched_window(h, full_course=True)
    assert check["excluded"] == 0
    np.testing.assert_allclose([check["exp"], check["bands"]],
                               [archive[h,"exponential"], archive[h,"bands_1deg"]],
                               atol=1e-8, rtol=0)
print("Original windows reproduce both history scores for all",len(FIT_WINGS),"development wings.")
matched=pd.DataFrame([r for h in FIT_WINGS for r in matched_window(h)])
print(matched[(matched.setting=="course")&(matched.excluded>0)])
print(matched.groupby("setting",sort=False)[["exp","bands","gain","years"]].mean())
print("SE by cycle",matched.groupby(["setting","cycle"]).gain.mean().groupby("setting").sem())
assert matched.groupby("wing")[["excluded","years"]].nunique().eq(1).all().all()
_w=matched.pivot(index="wing",columns="setting",values="exp")
_d=_w.sub(_w.course,axis=0).drop(columns="course").groupby(_w.index.str[:-1]).mean()
print("Change in exposure-matched control NLL vs course inputs")
print(pd.DataFrame({"mean change":_d.mean(), "cycle SE":_d.sem()}))
```

## Checking the classical generator

The 24 draws in Week 8a illustrate how to generate a cycle. For a matched diagnostic, run the following after the [Week 8a notebook](weeks/week_08/08a_train.ipynb). Each scored cycle uses its own training fit with unrounded sampled latitudes. Compare north and south counts and the absolute difference between the two 95th percentiles of detection time $s$. Each wing has its own fitted 15° crossing, so the difference is in aligned years. A value outside the simulated 5th–95th percentiles is a diagnostic flag. The 200 simulations per cycle reflect sampling variability at a fixed fit. They omit fitting uncertainty and give nine dependent pointwise checks.

The simulated amplitude comes from the observed hemisphere's full area record. This retrospective input limits the comparison to a physical check. The first calculation keeps the generator's clock. The second re-estimates each simulated crossing using its own events and the same training drift used to align the observations. Both use the same simulated groups. This leaves the counts unchanged and moves the simulated fifth percentile of the cycle 14 end gap from 0.0544 to 0.0528 years. The observed gap remains below both at 0.0048 years.

```python
def _realign(events, mu_b):
    lat, s = np.asarray(events[0]), np.asarray(events[1])
    return lat, s - align_one(s, lat, 0.0, mu_b)

def compare_wings_both(result, cycle, draws=200):
    f = fold_b_of(result, cycle)
    wings = [f"{cycle}N", f"{cycle}S"]
    assert set(wings) == set(FIT_UNITS[cycle])
    assert set(result["fold_params"][str(cycle)]["train"]) == set(fold_split(cycle)[0])
    grid = {h: sample_base_grid(f["base_for"](h)) for h in wings}
    real = {h: held_arrays(h, f["mu_b"])[:2] for h in wings}
    def metrics(events, realign):
        ev = {h: (_realign(events[h], f["mu_b"]) if realign else events[h]) for h in wings}
        north, south = (ev[h] for h in wings)
        return len(north[1]), len(south[1]), abs(wing_end(north)-wing_end(south))
    rng = np.random.default_rng([SEED, 813, cycle])
    raw = [generate_cycle(result, cycle, rng, grids=grid) for _ in range(draws)]
    rows = {}
    for tag, realign in (("as_submitted", False), ("sim_realigned", True)):
        sims = [metrics(e, realign) for e in raw]
        lo, mid, hi = np.quantile(sims, [.05, .5, .95], axis=0)
        values = np.asarray(metrics(real, False))
        rows[tag] = pd.DataFrame(dict(observed=values, p05=lo, median=mid, p95=hi,
                                      inside=(lo<=values)&(values<=hi)), index=wings+[f"{cycle} gap (yr)"])
    return rows

_both = {c: compare_wings_both(RESULTS["base-parametric"], c) for c in (14, 19, 21)}
for tag in ("as_submitted", "sim_realigned"):
    print(f"== {tag}")
    print(pd.concat([_both[c][tag] for c in (14, 19, 21)]).to_string(float_format=lambda x: f"{x:.5f}"))
```

## Checking the saved executions

The Week 3 and Week 7 copies were staged with cleared outputs and execution counts, run in fresh kernels, and saved only after every code cell completed in order. Their metadata contains a SHA-256 digest covering code, execution counts and outputs. The following optional check runs from the repository root. It also compares Week 8a to the archived execution before the text updates. Markdown changes leave these digests unchanged. Running cells again can legitimately change them, so use this check on the delivered copies.

```python
import hashlib, json
from pathlib import Path
import nbformat

for week in (3, 7, 8):
    file, = Path(f"submissions/weeks/week_{week:02}").glob("*.ipynb")
    book = nbformat.read(file, as_version=4)
    nbformat.validate(book)
    rows = [(c.source, c.execution_count, c.outputs) for c in book.cells if c.cell_type == "code"]
    assert [n for src, n, _ in rows if src.strip()] == list(range(1, 1+sum(bool(src.strip()) for src, _, _ in rows)))
    assert all(o.output_type != "error" for _, _, outputs in rows for o in outputs)
    digest = hashlib.sha256(json.dumps(rows, sort_keys=True, ensure_ascii=False).encode()).hexdigest()
    frozen = "fe0c281d562c18261e441aa99a755fc137e16416040bfc9ea40aaa9f72ca93b1"
    assert digest == (frozen if week == 8 else book.metadata["butterflai_fresh_run"])
    print(week, "saved execution matches")
```

## Longitude grid sensitivity

After the [Week 7 notebook](weeks/week_07/07_longitude.ipynb), draw the same sequences again. Allow simulated pair separations up to and including 20.5° while keeping the measured cutoff at strictly less than 20°. This deliberately favors the simulations by a full grid step. It tests the edge of the counting window only. The grid can also affect the evolution of simulated histories.

```python
# Rerun the same sequences with a generous boundary for the simulated pairs only.
# Each longitude lies on a 0.5° grid, so rounding both endpoints can move a separation by 0.5°.
def boundary_check(label, weight):
    wing = MARKS[label]
    c = wing["cycle"]
    (i, j, k), _ = lag_pairs(wing)
    i, j = i[k == POWER_BIN], j[k == POWER_BIN]
    def fraction(lon, upper):
        return np.mean(np.abs(wrap180(lon[i]-lon[j])) < upper)
    real = fraction(wing["lon"], CO_LON_DEG)
    draws = []
    for rep in range(N_MARK_DRAWS):
        rng = np.random.default_rng([SEED, 712, c, int(label.endswith("S")), rep])
        lon = sample_longitudes(wing, APERTURES[c]["log_g"], MARK_SPEC, weight, rng,
                                fold_profile(MARK_SPEC["frame"], c))
        draws.append([fraction(lon, CO_LON_DEG), fraction(lon, CO_LON_DEG+np.degrees(DPHI)+1e-9)])
    ratio = np.array(draws)/NULL_REF[label][POWER_BIN]
    return [real/NULL_REF[label][POWER_BIN], *np.quantile(ratio, .95, axis=0)]

bounds = {h: boundary_check(h, row["w"]) for row in REFERENCE["rows"]
          for h in fold_split(row["cycle"])[1]}
boundary_table = pd.DataFrame.from_dict(bounds, orient="index", columns=["observed", "p95", "wider_p95"])
print(boundary_table.round(4))
```
