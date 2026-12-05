# K⁻ beam normalization

## Formula

For run r:

    N_K(r)     = S_K(r) · ε_DAQ(r) · f_K(r)
    N_K^trk(r) = N_K(r) · ε_BLC(r)

| symbol | meaning | source |
|---|---|---|
| S_K | K-Beam scaler (= TRIG-D before prescale) | `scaler_%05d.txt`, `K-Beam` |
| ε_DAQ | DAQ live fraction | `scaler_%05d.txt`, `DAQ-Eff` |
| S_K·ε_DAQ | live K-beam triggers | `kbeam_statistics.txt` (K-Beam × DAQ-Eff) |
| f_K | true-K fraction of K-beam triggers | [`kbeam/kbeam-norm-factors.cc`](https://github.com/haeing/e72-calibration/blob/main/kbeam/kbeam-norm-factors.cc) |
| ε_BLC | BLC beam-track selection efficiency for a true K | [`kbeam/kbeam-norm-factors.cc`](https://github.com/haeing/e72-calibration/blob/main/kbeam/kbeam-norm-factors.cc) |

- N_K: K⁻ that passed BHT and BH2 during live time. Use it when the yield
  efficiency already contains the BLC beam-track efficiency.
- N_K^trk: K⁻ with a selected BLC beam track. Use it when the yield is counted
  only from events with this beam-track selection. In that case do **not**
  correct the yield again for the BLC tracking efficiency (double counting).
- Target hit fraction (f_tgt) is a separate factor, to be added later.

## Definitions (offline, from K-beam-trigger events)

- K-beam trigger sample: TriggerFlag seg 19 (TRIG-D-PS) from run 2454;
  seg 16 (TRIG-A-PS) in run 2448, where the DAQ took only the K-beam trigger
  (PS 10). Prescale cancels in the ratios.
- True K: at least one BHT × BH2 combination with
  - btof = BHT CMeanTime − BH2 CTime0 (`btofAll`) within 4σ of the K peak
    fitted in that run (σ ≈ 0.235 ns; peak −5.47 ns in 2448, −5.74 ns in 2454);
  - BH2 MeanTime in `T0_Time` (|t| < 5 ns).

  Not `beam_flag` (raw TDC, any channel) and not `btof0` (keeps only the
  |btof|-smallest combination, so an accidental pion hit next to a kaon wins).
- BLC beam-track selection (ε_BLC): at least one BLC track (BLC1 and BLC2
  joined through D5) whose position at BH2 (RK through the SHS field) is within
  |dx| < 12 mm of the center of a BH2 segment that made a K-timed combination,
  and |y| < 50 mm. No requirement on the number of BLC tracks or BH2 hits, so
  ε_BLC depends less on the beam rate. If the physics analysis uses a different
  beam selection, recompute ε_BLC with that selection.

  The window 12 mm: BH2 segments are 14 mm wide, so dx is flat within ±7 mm
  plus the track resolution; ±8 mm keeps 95.0%, ±12 mm 97.3% of the true-K
  single tracks.

  An earlier, tighter selection (exactly 1 BLC track, matched within ±8 mm to
  the nearest good BH2 hit, exactly 1 good BH2 hit) gave ε_BLC = 0.88. It lost
  4.9% in the ±8 mm window, 1.9% to a second good BH2 hit and 1.5% to a second
  BLC track; the last two grow with the beam rate.

## Values

| | run 2448 (TRIG-A) | run 2454 (TRIG-D) |
|---|---|---|
| K-beam triggers in data | 208 415 | 11 997 |
| f_K | 0.8913 ± 0.0007 | 0.8892 ± 0.0029 |
| ε_BLC | 0.9346 ± 0.0006 | 0.9313 ± 0.0024 |
| f_K · ε_BLC | 0.8331 ± 0.0008 | 0.8281 ± 0.0034 |
| ε_BLC, tight selection (comparison) | 0.8805 ± 0.0008 | 0.8778 ± 0.0032 |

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
