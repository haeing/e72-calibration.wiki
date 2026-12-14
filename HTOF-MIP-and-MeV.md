# HTOF energy scale: MIP and MeV

## Runs

Physics runs of the three beam times (Nov 2025, Apr 2026, Nov 2026). The analyzer outputs
`bin/Hodoscope` and `bin/DstTPCHelixHTOF` of each run are in `JPARC2025Nov_root/htof-calib/`.

One parameter set is made for each **tag**. A tag covers a run range of the parameter table (param-e72).

| tag | parameter run range | runs used | beam [MeV/c], target |
|---|---|---|---|
| `nov2025` | 1916–3044 | 2284 2290 2382 2383 2408 2421 2432 | 735, LH2 |
| | | 2447 2449 2450 2451 2452 2453 2454 2456 2458 2459 2460 2462 2463 2465 2468 | 735, LH2 |
| | | 2485 2486 2487 | 735, LH2 |
| | | 2611 2612 2615 2616 2618 2619 2622 2623 2626 2629 2632 | 715, LH2 |
| | | 2648 2650 2651 2652 2655 | 715, LH2 |
| | | 2682 2683 2684 2686 2687 2689 2690 2691 2692 2693 2697 2700 | 715, LH2 |
| | | 2708 2709 2710 2711 2713 | 755, LH2 |
| `apr2026` | 3642–4112 | 3772 3775 3776 3777 | 735, LH2 |
| `nov2026-04292_04540` | 4292–4540 | 4328 4360 4361 4362 | 735, empty target |
| | | 4336 4338 4342 4349 4351 | taken between E72 runs, not in the E72 run table; used in Step 1, excluded from Step 2 |
| | | 4393 4399 4400 | 715, empty target |
| | | 4408 4409 4410 | 755, empty target |
| | | 4413 4414 4415 4417 4419 4420 4421 4422 4424 4426 4427 4428 4429 | 735, empty target |
| | | 4458 4460 4461 4462 | 735, LH2 |
| `nov2026-04541_05000` | 4541–5000 | 4579 4580 4581 4584 4586 4587 | 735, LH2 |

The run list is `hodo-htof/htof-runlist.txt`.

**Why Nov 2026 is split at run 4541.** From run 4541 (start of N26_735_5):
- the MIP of most channels is about 7 % higher;
- the pedestals are about 6 ch lower (28U and 29U: about 37 ch).

The figure shows the HTOF hit peak of each run divided by the median of the segment, with the old parameters.
Vertical lines are the boundaries of the tags; the step at 4541 is clear.

![](images/htof-mip-mev/hit-peak-per-run.png)

### Parameter files

Input (reference, failed fits and TDC convention): `/gpfs/group/had/sks/Users/haein/work/e72/ana/e72/submodule/param/HDPRM/HodoParam_0`

Output per tag:
- HDPRM (pedestal, MIP, TDC offset): `/gpfs/group/had/sks/Users/haein/work/git/e72-calibration/hodo-htof/result/param/HodoParam_htof_<tag>`
- HDPHC (time walk): `/gpfs/group/had/sks/Users/haein/work/git/e72-calibration/hodo-htof/result/param/HodoPHCParam_htof_<tag>`
- MeV per MIP (Step 2; not read by the analyzer): `/gpfs/group/had/sks/Users/haein/data/JPARC2025Nov_root/param-e72/files/HTOFMEV/HtofMeV_e72_run<first>_<last>`

| tag | HDPRM | HDPHC | MeV per MIP |
|---|---|---|---|
| `nov2025` | `/gpfs/group/had/sks/Users/haein/work/git/e72-calibration/hodo-htof/result/param/HodoParam_htof_nov2025` | `/gpfs/group/had/sks/Users/haein/work/git/e72-calibration/hodo-htof/result/param/HodoPHCParam_htof_nov2025` | `/gpfs/group/had/sks/Users/haein/data/JPARC2025Nov_root/param-e72/files/HTOFMEV/HtofMeV_e72_run01916_03044` |
| `apr2026` | `/gpfs/group/had/sks/Users/haein/work/git/e72-calibration/hodo-htof/result/param/HodoParam_htof_apr2026` | `/gpfs/group/had/sks/Users/haein/work/git/e72-calibration/hodo-htof/result/param/HodoPHCParam_htof_apr2026` | `/gpfs/group/had/sks/Users/haein/data/JPARC2025Nov_root/param-e72/files/HTOFMEV/HtofMeV_e72_run03642_04112` |
| `nov2026-04292_04540` | `/gpfs/group/had/sks/Users/haein/work/git/e72-calibration/hodo-htof/result/param/HodoParam_htof_nov2026-04292_04540` | `/gpfs/group/had/sks/Users/haein/work/git/e72-calibration/hodo-htof/result/param/HodoPHCParam_htof_nov2026-04292_04540` | `/gpfs/group/had/sks/Users/haein/data/JPARC2025Nov_root/param-e72/files/HTOFMEV/HtofMeV_e72_run04292_04540` |
| `nov2026-04541_05000` | `/gpfs/group/had/sks/Users/haein/work/git/e72-calibration/hodo-htof/result/param/HodoParam_htof_nov2026-04541_05000` | `/gpfs/group/had/sks/Users/haein/work/git/e72-calibration/hodo-htof/result/param/HodoPHCParam_htof_nov2026-04541_05000` | `/gpfs/group/had/sks/Users/haein/data/JPARC2025Nov_root/param-e72/files/HTOFMEV/HtofMeV_e72_run04541_05000` |

For the analysis, the HTOF rows are merged into the per-run HDPRM and HDPHC of param-e72
(`hodo-param/make-hodo-run-params.py`):
- `/gpfs/group/had/sks/Users/haein/data/JPARC2025Nov_root/param-e72/files/HDPRM/HodoParam_e72_run0NNNN` (one per run)
- `/gpfs/group/had/sks/Users/haein/data/JPARC2025Nov_root/param-e72/files/HDPHC/HodoPHCParam_e72_run<first>_<last>` (one per run range)

## Step 1: MIP from TPC pions

Code: [`hodo-htof/htof-param.py`, `htof-pion-sel.py`](https://github.com/haeing/e72-calibration/tree/main/hodo-htof).
Results: [`hodo-htof/result/param/`](https://github.com/haeing/e72-calibration/tree/main/hodo-htof/result/param)
(`HodoParam_htof_<tag>`), figures in `result/adc/` and `result/pion-sel/`.
The parameters are merged into the per-run HDPRM of param-e72 by `hodo-param/make-hodo-run-params.py`.

### 1a. Pedestal

- ADC of events with **no TDC hit** in the channel.
- Gaussian fit of the core (±1.5 σ).
- In Nov 2026 the pedestal moves during the beam time, by up to about 50 ch from HodoParam_0. For the MIP fit
  below, each run uses its own pedestal, from its first 30000 events.

### 1b. Pion sample

A track is used if all of the following hold:

1. it is extrapolated to an HTOF segment with a hit (HTOF match);
2. it is **not** a beam track and **not** an accidental (pile-up beam) track;
3. 0.3 < p < 0.8 GeV/c: pions here are near minimum ionization;
4. its TPC dE/dx is within −2 σ to +1.5 σ of the **pion band**.
   - The band (mean and σ per momentum slice) is fitted in the data of each beam time:
     `result/pion-sel/dedx_pion_band_<tag>.json`.
   - The window is asymmetric, to stay away from the kaons and protons above the band.

| TPC dE/dx vs q p, with the pion band and the window (Nov 2025) | HTOF dE of the selected pions vs p (Nov 2025) |
|---|---|
| ![](images/htof-mip-mev/pion-band.png) | ![](images/htof-mip-mev/pion-de-vs-p.png) |

The right figure uses the final parameters. The most probable dE (black points) is 1 MIP from 0.3 GeV/c up. It
follows the pion Bethe-Bloch curve (red), so pions of 0.3–0.8 GeV/c are a clean 1 MIP sample.

### 1c. MIP fit

- Path-length correction: (ADC − pedestal of the run) × |cos incidence|. This is the signal of a track crossing
  the 1 cm slab at normal incidence.
- MIP = maximum of a Landau fit of this spectrum, for each channel.
- Pions per channel (U and D): median 27k (Nov 2025), 1.4k (Apr 2026), 12k and 2k (Nov 2026).
- A failed fit takes the reference parameter scaled by the median MIP ratio of all channels:
  - reference HodoParam_0 for Nov 2025; Nov 2025 for Apr 2026 and Nov 2026 4292–4540;
  - Nov 2026 4292–4540 for 4541–5000.
  - This was needed only for 3D and 4U in Nov 2026 4541–5000 (fit off by more than 25 %).

| Fits of one segment (left: pedestal, right: MIP; Nov 2025, segment 20) | MIP − pedestal, this calibration vs HodoParam_0 (Nov 2025) |
|---|---|
| ![](images/htof-mip-mev/mip-fit-seg20.png) | ![](images/htof-mip-mev/mip-vs-ref.png) |

**Stability:** the MIP of each run divided by the MIP of the tag (median over channels) is within 0.97–1.06 in
Nov 2025 (`result/adc/htof_param_<tag>_runs.tsv`).

## Step 2: MIP to MeV from TPC protons

Code: `tpc-calib/htof-trigb` (`mip-mev.py`, `mipscale.py`).
Results: param-e72 `files/HTOFMEV/HtofMeV_e72_run<first>_<last>`.

**Idea.** A proton of known momentum p (from the TPC) crossing the 1 cm slab deposits a calculable energy. Compare
it with the measured HTOF signal in MIP. The ratio is the MeV per MIP.

### 2a. Proton sample

1. positive track, matched to HTOF, not beam and not accidental;
2. |cos incidence| > 0.8;
3. TPC dE/dx within ±1.5 σ of the **proton band**. The band is a Gaussian fit in each momentum slice;
4. HTOF ADC U and D below 3700. The ADC saturates at about 3800.

Signal: x = sqrt(dE_U · dE_D) [MIP], with the Step 1 parameters, **not** path corrected (the path is in the
prediction).

![](images/htof-mip-mev/proton-band.png)

### 2b. Predicted signal for each p and cos

1. **Energy loss before HTOF.** Material from the `hyptpc` Geant4 geometry (`DetSize_E72_0`), each crossed with
   path 1/|cos|:
   - 30 cm of P10;
   - field cage: G10, 1 mm (ρ 1.70 g/cm³);
   - gas vessel window: Mylar, 2 × 50 µm.
2. **Deposit in the slab:** polystyrene, 1 cm / |cos|.
   - Bethe-Bloch (PDG; I = 68.7 eV, with the density effect), stepped through the slab.
   - A proton that stops in the slab deposits its kinetic energy.
3. **Light (Birks' law):** L = Σ dE / (1 + kB dE/dx), kB = 0.17 mm/MeV (determined from the data, see 2d).
   - L is given in **pion-equivalent MeV**: the light divided by the light per MeV of a minimum-ionizing pion.
   - Reference pion: p = 0.5 GeV/c, most probable deposit 1.70 MeV in 1 cm.

### 2c. MeV per MIP

- In each bin of p and cos, take the peak of x (Gaussian core around the maximum).
- MeV per MIP = predicted light / peak.

| without Birks (Nov 2025) | with Birks (Nov 2025) |
|---|---|
| ![](images/htof-mip-mev/mev-per-mip-nobirks.png) | ![](images/htof-mip-mev/mev-per-mip-birks.png) |

- **Without Birks** the value rises for slower protons (larger dE/dx).
- **With Birks** it is flat in p. This is the check that the prediction is right.
- The pion points are near 1.70, as they must be: Step 1 defined 1 MIP with these pions.

| p [GeV/c] | Nov 2025, no Birks | Nov 2025, Birks | Nov 2026 4292–4540, no Birks | Nov 2026 4292–4540, Birks |
|---|---|---|---|---|
| 0.30–0.45 | 2.00 | 1.74 | 1.99 | 1.74 |
| 0.45–0.60 | 1.87 | 1.75 | 1.89 | 1.76 |
| 0.60–0.80 | 1.81 | 1.74 | 1.85 | 1.77 |

**Average over all segments, per tag** (protons 0.3 < p < 0.8 GeV/c, Birks):

| tag | MeV per MIP |
|---|---|
| `nov2025` | 1.745 |
| `apr2026` | 1.698 |
| `nov2026-04292_04540` | 1.754 |
| `nov2026-04541_05000` | 1.813 |

These are 0–7 % above the 1.70 MeV of the reference pion.

Peak of the HTOF signal vs TPC momentum, protons (red) and pions (blue). Curves on the right: proton deposit /
1.70 MeV (no Birks), and proton light / pion light (Birks).

| data (Nov 2025) | data with the prediction (Nov 2025) |
|---|---|
| ![](images/htof-mip-mev/peak-vs-p.png) | ![](images/htof-mip-mev/peak-vs-p-curves.png) |

Protons that stop in the slab (p < 0.3 GeV/c) are **not used**:
- The maximum signal of the data is at p ≈ 0.27–0.28 GeV/c; the prediction gives 0.264.
- The maximum signal is below the prediction (stronger quenching at the stopping point, or non-linearity of
  MPPC (finite number of pixels) / ADC at large signals).

### 2d. Birks constant kB from the data

kB is not taken from the literature (0.126 mm/MeV for polystyrene) but fixed with the same protons (`kb-fit.py`):

1. For a trial kB, compute MeV per MIP of each segment in p slices of 0.05 GeV/c (0.30–0.80 GeV/c).
2. Divide by the segment mean and fit a straight line in p: the slope.
3. Median of the slopes over the segments (error from the MAD). With the right kB the value is flat in p, so
   the median slope is zero.

| slope vs kB (Nov 2025) | kB per segment, all tags |
|---|---|
| ![](images/htof-mip-mev/kb-slope-nov2025.png) | ![](images/htof-mip-mev/kb-per-seg.png) |

| tag | kB [mm/MeV] | segments |
|---|---|---|
| `nov2025` | 0.20 ± 0.03 | 18 |
| `apr2026` | 0.18 ± 0.01 | 11 |
| `nov2026-04292_04540` | 0.16 ± 0.01 | 17 |
| `nov2026-04541_05000` | 0.13 ± 0.03 | 13 |

**Used: kB = 0.17 mm/MeV** for all tags.
- This is an effective value: it also takes the non-linearity of the MPPC (pixel saturation) and the ADC between 1 and 6 MIP.
- Segments 22 and 23 give kB ≈ 0 in all tags.
- A 1 % error of the TPC momentum scale moves kB by about 0.007 mm/MeV.

### 2e. Per segment

MeV per MIP of each segment, from its protons with 0.3 < p < 0.8 GeV/c. One value per segment and tag (not per
run).

| Flag | when | value |
|---|---|---|
| 0 (black) | ≥ 2000 protons, fit error < 5 %, pion peak 1 ± 0.1 MIP, at least half of the 0.1 GeV/c p slices within 10 % | measured in this tag |
| 2 (blue) | no flag 0 here, but flag 0 in another tag | value of the nearest tag with flag 0 × (tag average here / there), error 4 % |
| 1 (grey) | flag 0 in no tag | tag average |

- The pattern over the segments is the same in all tags. Segments measured in two tags: the transferred value
  agrees with the measured one within 3–5 % rms; the tag average would be off by 13–15 % rms.
- Flag 1 is left for segments 0–9, 26, 28–33. Segment 26 has its pion peak at 1.2 MIP; segments 28 and 29 have
  enough protons, but the p slices do not agree (no clean proton peak).

| Nov 2025 | Apr 2026 |
|---|---|
| ![](images/htof-mip-mev/mev-seg-nov2025.png) | ![](images/htof-mip-mev/mev-seg-apr2026.png) |

| Nov 2026, 4292–4540 | Nov 2026, 4541–5000 |
|---|---|
| ![](images/htof-mip-mev/mev-seg-nov2026-04292_04540.png) | ![](images/htof-mip-mev/mev-seg-nov2026-04541_05000.png) |

### 2f. Parameter file and how to use it

`param-e72/files/HTOFMEV/HtofMeV_e72_run<first>_<last>`, one file per tag, with the run ranges above.
Columns: `Seg  MeVPerMIP  Err  NProton  Flag` (34 rows). The analyzer does not read it.

- **Unit:** pion-equivalent MeV, i.e. light. Valid for signals of 2.5–6 MIP.
- **Proton deposit without quenching** (for a simulation without Birks):
  E_p = E · (1 + kB dE_p/dx) / (1 + kB · 2.05 MeV/cm). This is 2–3 % above E at 3–4 MeV.
- **Below 1 MIP**, use the tag average. The per-segment values describe large signals. The TRIG-A threshold
  (below 1 MIP) is converted with the tag average.
- **Not included:** the uncertainty of the TPC momentum scale. A 1 % change of p changes the values by 1.5–2 %.

## Use in the simulation (hyptpc)

The HTOF trigger of the simulation (`g4-hyptpc`, branch `e72`; not committed yet) now follows the data.

**Before**
- Each HTOF hit kept only the energy deposit of its **first Geant4 step**. Slow protons got 15–60 % of their deposit.
- Fixed thresholds for all segments: Fwd (TRIG-B) 3 MeV, Mp (TRIG-A) 0.2 MeV.

**Now**
1. **Deposit summed** over all steps of a particle (and its secondaries) in the segment.
2. **Birks light** per segment, same kB as above (0.17 mm/MeV), in pion-equivalent MeV.
3. **Measured turn-on per segment**: trigger probability = plateau · (1 + erf((L − x₀) / (√2 w))) / 2, with x₀, w,
   plateau of TRIG-B (Fwd) and TRIG-A (Mp) per segment and period from the data. Segments that are not in Mp in
   the data (segment 5; segment 0 from run 2349) are off.

Table: `param/HTOFTRIG/HtofTrig_<period>` (from `tpc-calib/htof-trigb/make-sim-trig.py`), set in the conf with
`TrigHtofParam: param/HTOFTRIG/HtofTrig_<period>`. Without this key the simulation uses the summed deposit with
the fixed thresholds.

| TRIG-B: data and simulation, two segments | thresholds per segment (TRIG-B) |
|---|---|
| ![](images/htof-mip-mev/sim-trigb-curve.png) | ![](images/htof-mip-mev/sim-thr-trigb.png) |

The TRIG-B threshold is 2–4.7 MeV depending on the segment, not 3 MeV everywhere. The TRIG-A threshold is
0.2–1.0 MeV.

**Effect on the acceptance** (Nov 2026, runs 4292–4540 thresholds):

| | TRIG-A | TRIG-B | TRIG-A or B |
|---|---|---|---|
| Λη, before | 0.448 | 0.597 | 0.627 |
| Λη, now | 0.467 | 0.624 | 0.642 |
| Λπ⁺π⁻, before | 0.702 | 0.563 | 0.741 |
| Λπ⁺π⁻, now | 0.718 | 0.637 | 0.768 |

| Λπ⁺π⁻, TRIG-B | Λη, TRIG-A or B |
|---|---|
| ![](images/htof-mip-mev/sim-acc-lpipi-b.png) | ![](images/htof-mip-mev/sim-acc-leta-aorb.png) |

The largest change is TRIG-B for backward Λ in Λπ⁺π⁻ (slow protons, whose deposit was cut most by the first-step
edep).

## Cross-check that did not work

The proton momentum was also checked with the time of flight vertex → HTOF (`tof-mom.py`):
- The proton 1/β came out 0.2–0.35 below the value from the TPC momentum.
- In time this is a nearly constant 0.35–0.5 ns, largest for large signals. This is what a walk correction that
  is not right above 4 MIP gives: the walk was fitted on 0.3–4 MIP. A momentum-scale error would grow for slow
  protons instead.
- So, with the present HTOF timing, TOF cannot check the TPC momentum scale.
