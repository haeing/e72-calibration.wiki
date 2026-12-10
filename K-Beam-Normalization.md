# K⁻ beam normalization

## Formula

For run r:

    N_K(r)     = S_K(r) · ε_DAQ(r) · f_K(r)
    N_K^sel(r) = S_K(r) · ε_DAQ(r) · f_sel(r),   f_sel = f_K · ε_BLC · ε_inBac · ε_BAC0

| symbol | meaning | source |
|---|---|---|
| S_K | K-Beam scaler (= TRIG-D before prescale) | `scaler_%05d.txt`, `K-Beam` |
| ε_DAQ | DAQ live fraction | `scaler_%05d.txt`, `DAQ-Eff` |
| S_K·ε_DAQ | live K-beam triggers | `param-e72/tables/scaler.tsv` (K-Beam × DAQ-Eff); per run in [[K-Beam-Run-Table]] |
| f_K | true-K fraction of K-beam triggers | [`kbeam/kbeam-norm-factors.cc`](https://github.com/haeing/e72-calibration/blob/main/kbeam/kbeam-norm-factors.cc) |
| ε_BLC | BLC beam-track selection efficiency for a true K | [`kbeam/kbeam-norm-factors.cc`](https://github.com/haeing/e72-calibration/blob/main/kbeam/kbeam-norm-factors.cc) |
| f_sel | fraction of K-beam triggers with `kbeamSel == 1` (K, BLC track, BAC) | [`kbeam/kbeam-run-table.py`](https://github.com/haeing/e72-calibration/blob/main/kbeam/kbeam-run-table.py) |

- N_K: K⁻ that passed BHT and BH2 during live time. Use it when the yield
  efficiency already contains the BLC beam-track efficiency.
- N_K^sel: K⁻ selected with `kbeamSel == 1` (BLC beam track, track through the BAC, no in-time BAC hit).
  Use it when the yield is counted only from events with this beam-K⁻ selection. In that case do **not**
  correct the yield again for the BLC tracking efficiency (double counting). The BAC factors are ≈ 1,
  so N_K^sel ≈ N_K · ε_BLC (< 0.1%).
- 2026: the scaler files are missing for most runs, so S_K · ε_DAQ is replaced by TRIG-D-PS events × 600
  (prescale); where both exist they agree within 0.5% ([[K⁻ beam count per run|K-Beam-Run-Table]]).

Per-run values and the sums per beam time: [[K⁻ beam count per run|K-Beam-Run-Table]].

## Definitions (offline, from K-beam-trigger events)

- K-beam trigger sample: TriggerFlag seg 19 (TRIG-D-PS) from run 2454;
  seg 16 (TRIG-A-PS) in run 2448, where the DAQ took only the K-beam trigger
  (PS 10). Prescale cancels in the ratios.
- True K: at least one BHT × BH2 combination with
  - btof = BHT CMeanTime − BH2 CTime0 (`btofAll`) within 4σ of the K peak
    fitted in that run (σ ≈ 0.235 ns; peak −5.47 ns in 2448, −5.74 ns in 2454);
  - BH2 MeanTime in `T0_Time` (|t| < 5 ns).


- BLC beam-track selection (ε_BLC): at least one BLC track (BLC1 and BLC2
  joined through D5) whose position at BH2 (RK through the SHS field) is within
  |dx| < 12 mm of the center of a BH2 segment that made a K-timed combination,
  and |y| < 50 mm. No requirement on the number of BLC tracks or BH2 hits, so
  ε_BLC depends less on the beam rate. If the physics analysis uses a different
  beam selection, recompute ε_BLC with that selection.

  The window 12 mm: BH2 segments are 14 mm wide, so dx is flat within ±7 mm
  plus the track resolution; ±8 mm keeps 95.0%, ±12 mm 97.3% of the true-K
  single tracks.

## Selected K⁻ in K18Tracking (which branches to use)

`bin/K18Tracking` (`usr/UserK18Tracking.cc`) applies the selection above to every event and
stores the result. Analyses that use only selected beam K⁻ should take these branches and not
rebuild the selection. All events are kept, so f_K and ε_BLC can be counted from the same file.

| branch | type | meaning |
|---|---|---|
| `kbeamK` | int | 1: true K. At least one BHT × BH2 pair (`btofAll`) with BH2 MeanTime in USER `T0_Time` (\|t\| < 5 ns) and btof in USER `KBEAM_BtofK`. 0: no such pair. −1: the USER file has no `KBEAM_BtofK`, not judged |
| `kbeamBtof` | double | btof of the K-timed pair nearest to the window center [ns]; NaN if `kbeamK` ≠ 1 |
| `kbeamKSeg` | vector<int> | BH2 segments of the K-timed pairs (each once) |
| `kbeamTrack` | int | index of the selected BLC (K18) track, in the order of the per-track branches (`pk18`, `xin`, …, `xBh2`): the track nearest to a `kbeamKSeg` segment center at BH2 among tracks with `rkStatusBeam` = 1 and \|`yBh2`\| < 50 mm, if \|dx\| < 12 mm; −1 if none |
| `kbeamDx` | double | `xBh2` − `BH2SegCenter` of that nearest track [mm], also when it is outside 12 mm; NaN if there is no such track or `kbeamK` ≠ 1 |
| `kbeamNTrack` | int | number of tracks within the 12 mm window (> 1: more than one candidate; `kbeamTrack` is the nearest) |
| `kbeamInBac` | int | 1: the `kbeamTrack` track, extrapolated by RK to the BAC z, is inside the BAC radiator face (115 × 115 mm, `DetSize_E72_0` BacRadiator) around the DCGEO BAC center (x = −14.2 mm, y = 0, z = −648.4 mm); 0: outside or no `kbeamTrack` |
| `kbeamBacHit` | int | number of BAC TDC hits in USER `BAC_TDC` (700066–718849 ch), the in-time window of the BAC signal of a beam pion; later BAC peaks are not counted |
| `kbeamSel` | int | 1: selected beam K⁻ = `kbeamK == 1 && kbeamTrack >= 0 && kbeamInBac == 1 && kbeamBacHit == 0`; 0 otherwise; −1 if `kbeamK` = −1 |

The K window `KBEAM_BtofK` is the K peak of the beam momentum ± 4σ (σ = 0.23 ns). With the per-run
BHT offsets ([Hodoscope-Time-Resolution](Hodoscope-Time-Resolution), `hodo-btof`) the pion is at 0 and
the K peak does not move between runs, so one window per momentum is used:

| momentum | USER file | `KBEAM_BtofK` [ns] |
|---|---|---|
| 715 MeV/c | `UserParam_e72_kbeam_715` | −6.370 … −4.530 |
| 735 MeV/c | `UserParam_e72_kbeam_735` | −6.055 … −4.215 |
| 755 MeV/c | `UserParam_e72_kbeam_755` | −5.840 … −4.000 |

The per-run confs `param/conf/analyzer_e72_btof_run0NNNN.conf` set this USER file, the per-run BHT
offsets, the BH2 walk (`HodoPHCParam_bh2walk`) and the channel map of the beam time. Use them.

How to use:

- beam K⁻ with a BLC beam track: `kbeamK == 1 && kbeamTrack >= 0`; take the beam
  track as element `kbeamTrack` of the per-track branches.
- beam K⁻ without the BLC requirement (N_K normalization): `kbeamK == 1`.
- selected beam K⁻ with the offline BAC veto (track through the BAC radiator, no in-time BAC hit):
  `kbeamSel == 1`; normalize with N_K^sel = base × f_sel, f_sel = N(`kbeamSel == 1`) / N(trigger).
- f_K = N(`kbeamK == 1`) / N(trigger) and ε_BLC = N(`kbeamTrack >= 0`) / N(`kbeamK == 1`), both in
  K-beam-trigger events: trig_pat 19 (TRIG-D-PS); trig_pat 16 in runs 2448, 4323 and 4325, where the
  DAQ took only the K-beam trigger.
- The flags do not check the trigger. Physics-trigger events (TRIG-A/B) can also have `kbeamK == 1`.

Check (run 2454, 701 628 events): the flags agree event by event with the selection recomputed from
`btofAll`, `btofBh2MeanTime`, `btofBh2Seg`, `rkStatusBeam`, `xBh2`, `yBh2` (0 differences). In the
11 997 TRIG-D-PS events, f_K = 10 668 / 11 997 = 0.8892 and ε_BLC = 9 937 / 10 668 = 0.9315; with the
window fitted in this run (`kbeam-norm-factors.cc`, −5.151 ± 0.888 ns) 0.8891 and 0.9317. 22 true K
have more than one track in the 12 mm window.

### BAC (offline veto)

The hardware K-beam trigger already vetoes the BAC, so the offline BAC requirement removes little from true K
with a BLC track, but it makes the selection the same for every run and for physics-trigger events:

- `BAC_TDC` window: it contains the in-time BAC peak of beam pions in every run. Checked per run with TRIG-C events
  (no BAC veto in the trigger) with a pion-timed BHT × BH2 pair: peak 710.3k–713.5k ch, σ ≈ 1.4k–1.6k ch in Nov 2025,
  Apr 2026 and Nov 2026 (259 of 306 runs fitted; `kbeam/bac-intime-peak.py`, `kbeam/result/bac_intime_peak.pdf`).
- BAC position: DCGEO BAC center x = −14.2 mm (`DCGeomParam_e72_*`), radiator 115 × 115 mm.
- In K-beam-trigger events (median over runs, [[K⁻ beam count per run|K-Beam-Run-Table]]):
  ε_inBac = N(`kbeamInBac == 1`) / N(`kbeamTrack >= 0`) = 0.999 and
  ε_BAC0 = N(`kbeamSel == 1`) / N(`kbeamInBac == 1`) = 1.000 in all beam times.

## Values

| | run 2448 (TRIG-A) | run 2454 (TRIG-D) |
|---|---|---|
| K-beam triggers in data | 208 415 | 11 997 |
| f_K | 0.8913 ± 0.0007 | 0.8892 ± 0.0029 |
| ε_BLC | 0.9346 ± 0.0006 | 0.9313 ± 0.0024 |
| f_K · ε_BLC | 0.8331 ± 0.0008 | 0.8281 ± 0.0034 |

Errors are binomial (statistical). The remaining loss of ε_BLC is mostly no BLC
track at all (3.6%: no BcIn track 2.4%, no BcOut track 1.2%).

## Systematics

- K window 3σ → 6σ: f_K changes by −0.004 / +0.002, ε_BLC by +0.001 / −0.001.
- BH2 dx window 8 / 20 mm instead of 12 mm: ε_BLC changes by −0.022 / +0.010.
  This is a choice of selection, not an error, as long as the physics analysis
  uses the same window.
- Events with both a K-timed and a pion-timed combination (1.4% of the
  single-track sample) are counted as K. Checked with BLC1: the BHT segment predicted from the
  BcIn track (seg = 43.19 + 0.0945·xin − 492.1·uin − 152.3·δ, σ ≈ 2 segments;
  D4 lies between BHT and BLC1, so δ is needed) matches only the pion hit in 2.1%
  of them → ≤ 0.0003 on f_K.
- Run dependence: 2448 and 2454 agree within statistics. From run 2454 on,
  f_K and ε_BLC can be measured per run from TRIG-D-PS (~12k events/run,
  ±0.003). Runs before 2454 have no K-beam-trigger sample; use the nearby
  value and take the run-to-run spread as a systematic.
- ε_DAQ is assumed to apply equally to the K-beam trigger and physics triggers.

## Why S_K is not the K count

About 11% of K-beam triggers have no K-timed BHT hit. In run 2448 (22 845
such events):

- 6 767 have a BAC hit just after the hardware veto window (720k–770k ch,
  peak ≈ 755k; the window 700k–719k is empty in all K-beam-trigger events),
  i.e. a late BAC signal from a pion escapes the veto;
- 3 357 have no BAC hit and a track through the BAC (BAC inefficiency,
  ≈ 0.3% of pions);
- 3 139 have no BAC hit and a track outside the BAC (beam halo);
- 5 211 have no BAC hit and no BLC track.
