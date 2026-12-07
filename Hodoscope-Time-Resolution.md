# BHT / BH2 / HTOF time resolution

Time resolution of the beam timing counters BHT and BH2 and of one HTOF segment.
It is measured with the HS-off pion beam by the three-counter method.

Code: [`hodo-btof/`](https://github.com/haeing/e72-calibration/tree/main/hodo-btof)
(`htof-three.cc`, `UserBtofHtof.cc`). Numbers:
[`result/resolution/hsoff/summary.txt`](https://github.com/haeing/e72-calibration/blob/main/hodo-btof/result/resolution/hsoff/summary.txt).

## Result

| counter | σ [ns] | condition |
|---|---|---|
| BH2 (mean time) | 0.063 – 0.077 | pions, BH2 dE ≈ 1 MIP; the same in the three runs |
| HTOF (one segment) | 0.19 – 0.20 | beam segment 19 or 20; the same in the three runs |
| BHT | 0.18 (run 2570), 0.24 – 0.26 (runs 2581, 2589) | depends on the run, see below |

![](images/hodo-time-resolution/summary.png)

## Why HS off

- With HS on, the beam bends in the TPC. The HTOF segment it reaches and the BH2 → HTOF
  path then depend on the momentum.
- With HS off, the beam goes straight and hits one HTOF segment (19, and 20 next to it).
  The path is the same for every event.
- Beam pions are used. At β ≈ 1 the beam momentum spread hardly enters the time of
  flight (≈ 0.01 ns per 1 % at 0.7 GeV/c).

## Data and calibration

- **Runs, HS off:**
  - 2570
  - 2581: −735 MeV/c, pbar trigger, with pions
  - 2589: −715 MeV/c, pbar trigger
- **Analyzer:** `bin/BtofHtof` (`usr/UserBtofHtof.cc`: BtofCheck + HTOF hits).
  - HDPRM `HodoParam_tpchit_test`.
  - HDPHC `HodoPHCParam_bh2walk`: BH2 walk refit on the mean time, with U and D
    sharing the walk shape.
- **Events:**
  - one BHT entry in the pion btof peak;
  - one BH2 entry on time (|MeanTime| < 1.5 ns);
  - one HTOF hit in the beam segment, within 2.5 ns of its peak.
- **HTOF:** the analysis HDPRM has no HTOF calibration, so it is done in
  `htof-three.cc`.
  - TDC offsets and ADC pedestal/MIP are taken from `HodoParam_0`.
  - The walk of the beam segment is fitted on the mean time (t_U + t_D)/2 against BH2
    CTime0: Type 1 with p0, p1 shared by U and D, as for BH2.

The beam pions hit HTOF segment 19 (and 20):

| HTOF hits of the beam-pion events | HTOF walk of segment 19 (after) |
|---|---|
| ![](images/hodo-time-resolution/hsoff-htof-occupancy.png) | ![](images/hodo-time-resolution/hsoff-htof-walk.png) |

## Three-counter method

For each event, the three pair time differences are formed:

    BH2  − BHT  :  t_BH2  − t_BHT
    HTOF − BH2  :  t_HTOF − t_BH2
    HTOF − BHT  :  t_HTOF − t_BHT

The mean of each difference per pair of segments is removed. The width of each pair is
the sum of the two resolutions:

    σ²(BH2 − BHT)  = σ_BH2² + σ_BHT²
    σ²(HTOF − BH2) = σ_HTOF² + σ_BH2²
    σ²(HTOF − BHT) = σ_HTOF² + σ_BHT²

Solving the three equations:

    σ_BH2²  = [σ²(BH2 − BHT) + σ²(HTOF − BH2) − σ²(HTOF − BHT)] / 2
    σ_BHT²  = [σ²(BH2 − BHT) + σ²(HTOF − BHT) − σ²(HTOF − BH2)] / 2
    σ_HTOF² = [σ²(HTOF − BH2) + σ²(HTOF − BHT) − σ²(BH2 − BHT)] / 2

- All three widths are taken on the same events, from the Gaussian cores: cut at 3σ in
  BH2 − BHT and HTOF − BH2, iterated, and corrected for the cut (× 1/0.9733).
- HTOF − BHT is the sum of the other two. So σ_BH2² equals −cov(BH2 − BHT, HTOF − BH2),
  which is how `htof-three.cc` computes it.
- The 2D plot shows this correlation. t_BH2 enters the two differences with opposite
  sign, which tilts the distribution.

| BH2 − BHT (run 2570, HTOF seg 19) | HTOF − BH2 |
|---|---|
| ![](images/hodo-time-resolution/hsoff-bh2-bht.png) | ![](images/hodo-time-resolution/hsoff-htof-bh2.png) |

| HTOF − BHT | BH2 − BHT vs HTOF − BH2 |
|---|---|
| ![](images/hodo-time-resolution/hsoff-htof-bht.png) | ![](images/hodo-time-resolution/hsoff-bh2bht-vs-htofbh2.png) |

| run | HTOF seg | Counts | σ(BH2 − BHT) | σ(HTOF − BH2) | σ(HTOF − BHT) | σ_BH2 | σ_BHT | σ_HTOF [ns] |
|---|---|---|---|---|---|---|---|---|
| 2570 | 19 | 48660 | 0.192 | 0.204 | 0.262 | 0.071 | 0.178 | 0.191 |
| 2570 | 20 | 20701 | 0.199 | 0.201 | 0.261 | 0.077 | 0.184 | 0.185 |
| 2581 | 19 | 31495 | 0.245 | 0.206 | 0.306 | 0.067 | 0.236 | 0.195 |
| 2581 | 20 | 27994 | 0.254 | 0.203 | 0.309 | 0.071 | 0.244 | 0.190 |
| 2589 | 19 | 75659 | 0.257 | 0.208 | 0.318 | 0.063 | 0.249 | 0.198 |
| 2589 | 20 | 69428 | 0.265 | 0.203 | 0.318 | 0.072 | 0.256 | 0.190 |

## Notes

- **BHT depends on the run.** BH2 − BHT of the pbar-trigger runs 2581 and 2589 is wider as
  a whole (0.25–0.27 vs 0.19–0.20 ns in 2570).
  - It does not depend on the BHT multiplicity (≤ 2, 3–4, ≥ 5 hits give the same width)
    or on the BHT dE.
  - The cause is not known yet (BHT running condition?).
- **e and μ in the pion beam** arrive 0.5 and 0.2 ns earlier than pions over the 8.4 m
  from BHT to BH2.
  - Like a momentum spread, they widen BH2 − BHT and HTOF − BHT more than the counters
    do, and make σ_BH2 come out low.
  - No second peak is seen in the BH2 − BHT of run 2570.
