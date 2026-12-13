# TPC hit resolution

Measured hit resolution of the HypTPC in E72 (JPARC 2025 Nov), compared with
the E42 parameters used before. The E72 values are now in all 14 run-range
TPCPRM files (`TPCParam_e72_run0<range>`, type-4 lines), so both the TPC
tracking (hit weights, pull windows) and GenFit (hit errors) use them.

The B = 1 figures and numbers below are the final measurement on 17 runs (2447-2468, 735 MeV/c, LH2), with the
$r\phi$ residual taken as the **hit shift along the pad row**
(see [Row residual](#row-residual-along-the-pad-row)). These values are the B = 1 type-4 lines in all 14 TPCPRM files.
They replace the earlier values of runs 2451 2460 2462 2465 2466 with the old residual definition
(inner 0.5392 / 8.3613 / 0.7049, outer 0.4319 / 7.1064 / 0.5911 / 0.1039).
Runs used (all JPARC 2025 Nov):

| measurement | B | runs | events |
|---|---|---|---|
| **B = 1 final** | 1 T | **2447 2449 2450 2451 2452 2453 2454 2456 2457 2458 2459 2460 2462 2463 2465 2466 2468** (all E72Physics runs of 2447-2468; 2448 is a KBeam run) | 8.03M |
| B = 1 earlier values (in TPCPRM before the final values) | 1 T | 2451 2460 2462 2465 2466 (100 x 5000 events each), old row residual | 2.5M |
| B = 1 dip-angle cuts, per drift bin (old row residual) | 1 T | 2451 2460 2462 2465 2466 | 2.5M |
| B = 1 self-consistency rerun | 1 T | 2451 2460 2462 2465 2466 | 2.5M |
| B = 1 first measurement (map `e72_0`) | 1 T | 2451 | 1M |
| TPCPOS `e72_1` (study name `e72_p2a`; used for the B = 1 sample) | 1 T | iteration 1 on 2447 2449 2450 2452 2453 2454 2456 2457 2458 2459, iteration 2 on 2451 2460 2462 2465 2466; validated on 2447 2449 2450 2452 2453 2454 2456 2457 2458 2459 | 2.5M per run set |
| TPCPRM y offsets (used for the B = 1 sample) | 1 T | derived on 2447 2449 2450 2452 2453 2454 2456 2457 2458 2459, validated on 2451 2460 2462 2465 2466 | 2.5M |
| **B = 0 final (TPCPRM values)** | 0 | FTOF **2581 2585 2587 2589 2590 2592** + HTOF calib **2594 2595 2596** | 4.35M |
| B = 0 slope cuts, per drift bin | 0 | same 9 runs | 4.35M |
| GenFit tests | 1 T | 2447 | 1.0M |

- All B = 1 runs: 735 MeV/c K-, LH2 target, one TPC initialization (runs 2447-2468).
- The TPCPOS map and the y offsets were derived on runs of the final B = 1 sample, so the
  sample is not independent of the position calibration.
- B = 0: HS off; FTOF runs 1.88M events, HTOF calib 2.47M.
- Position calibration: `tpc-pos/result/tpc-position-calibration.pdf` in the repository.

## Resolution function

The analyzer (`TPCLocalTrackHelix::CalcResolution`, `TPCLocalTrack`) uses

```math
\sigma_{r\phi}^2 = p_0^2 + \frac{p_2^2\, L}{p_3\, e^{-p_1 L}} + \frac{(p_4 \tan\alpha)^2}{12\, p_5}
```

```math
\sigma_y^2 = p_6^2 + \frac{p_7^2\, L}{p_8\, e^{-p_1 L}}
```

In physical symbols the same functions read

```math
\sigma_{r\phi}^2 = \sigma_{0}^2 + \frac{D_T^2\, L}{N_\mathrm{eff}\, e^{-A L}} + \frac{h^2 \tan^2\alpha}{12\, N_\mathrm{eff}'}
```

```math
\sigma_y^2 = \sigma_{y0}^2 + \frac{D_L^2\, L}{N_\mathrm{eff}^{y}\, e^{-A L}}
```

- $L = y + 300$ mm: drift length.
- α: angle between the track and the pad, in the x-z plane. α = 0
  means the track crosses the pad radially (perpendicular to the pad row).
- $\sigma_{r\phi}$: resolution along the pad row ($r\phi$ direction). $\sigma_y$: resolution in y (drift
  direction).

| parameter | symbol | term | meaning | in this fit |
|---|---|---|---|---|
| $p_0$ | $\sigma_0$ | constant | intrinsic row resolution (electronics, pad response, cluster centre) at $L = 0$, $\alpha = 0$ | fitted ($\sigma_{r\phi}$ vs drift, \|tan α\| < 0.1) |
| $p_1$ | $A$ | $e^{-A L}$ | electron attachment coefficient along the drift | fixed 0 |
| $p_2$ | $D_T$ | $\sqrt{L}$ term | transverse diffusion coefficient | fitted |
| $p_3$ | $N_\mathrm{eff}$ | denominator of the diffusion term | effective number of signal electrons | fixed 100 |
| $p_4$ | $h$ | tan α term | pad length (track spread $h \tan\alpha/\sqrt{12}$ along the row) | fixed 9 mm (inner) / 12.5 mm (outer) |
| $p_5$ | $N_\mathrm{eff}'$ | denominator of the angular term | effective number of primary electron clusters along the pad | fitted ($\sigma_{r\phi}$ vs tan α, drift < 300 mm) |
| $p_6$ | $\sigma_{y0}$ | constant | intrinsic y resolution (time sampling, clock) | fitted ($\sigma_y$ vs drift) |
| $p_7$ | $D_L$ | $\sqrt{L}$ term | longitudinal diffusion coefficient | fitted |
| $p_8$ | $N_\mathrm{eff}^{y}$ | denominator of the y diffusion term | effective number of signal electrons (y) | fixed 100 |

- Only $p_2^2/p_3 = D_T^2/N_\mathrm{eff}$ is determined. With $p_3 = 100$ fixed, $p_2 = D_T\sqrt{100/N_\mathrm{eff}}$
  (an effective $D_T$). The same holds for $p_7^2/p_8 = D_L^2/N_\mathrm{eff}^{y}$. Example: $p_2 = 0.43$ gives a diffusion part of
  $\sqrt{0.43^2 \times 300/100} = 0.74$ mm at $L = 300$ mm.
- Only $p_4^2/p_5 = h^2/N_\mathrm{eff}'$ is determined. With $p_4 = h$ fixed, **a smaller $p_5$ means a
  stronger angular dependence**. Example: outer $p_5 = 1.69$ gives
  $12.5/\sqrt{12 \times 1.69} = 2.8$ mm at $\tan\alpha = 1$.
- Inner = layers 0-9, outer = layers 10-31.

### Why $p_1$ (attachment) is fixed to 0

$p_1 = A$ is the electron attachment coefficient. If electrons are lost
during the drift, the signal falls as $e^{-AL}$.

**From the resolution data.** With $p_1$ free, the B = 0 outer fit gives
$p_1 = (-3.3 \pm 0.6)\times10^{-4}$ /mm.

- The value is negative, which is unphysical.
- It is 97% correlated with $p_2$.
- χ² improves only from 638/9 to 613/8.
- At B = 1, $p_2 = 0$, so $p_1$ has no effect.

So $p_1$ cannot be determined from the resolution.

**Direct check with the signal size.** Cluster charge per track length in the
pad vs drift, for π⁻ at B = 1 (run 2451, 500k events):

- charge < 0, 0.4 < p < 1.0 GeV/c, not beam, not accidental, ≥ 15 hits;
- 51k tracks.

The track length in the pad is pad length / |cos α| × $\sqrt{1+\tan^2\lambda}$
(`pathhit_cor`). Each point is the Landau MPV per 50 mm of drift.

| cluster dE / track length in pad | the same divided by the track dE/dx |
|---|---|
| ![](images/tpc-resolution/b1-attachment-de-drift.png) | ![](images/tpc-resolution/b1-attachment-ratio-drift.png) |

- **Left:** no decrease with drift. The values are highest at 275-375 mm
  (17.6-18.0) and lower at both ends (14.3 at 75 mm, 16.0-16.4 at
  425-575 mm). This is not the exponential shape of attachment.
- **Right:** each hit is divided by the truncated-mean dE/dx of its own
  track, so the particle type and the track-to-track variation cancel. Only
  tracks spanning ≥ 150 mm in drift are used (2935 tracks).
  - The ratio is flat (0.88-0.91) in 125-425 mm.
  - It drops only at the edges of the drift volume (0.74 at 75 mm, 0.84 at
    475-525 mm, 0.69 at 575 mm).
- **Bound:** flat within ~3% over 125-425 mm, i.e. $A \lesssim 1\times10^{-4}$
  /mm (≤ 5% signal loss over 450 mm). This changes the diffusion part of σ by
  at most a few % at $L$ = 600 mm, so $p_1 = 0$ is justified at the present
  precision.

Macro: `tpc-calib/resolution/attachment.cc`. Result:
`result/attachment-2451.{pdf,root,txt}`.

## Method

Per hit, two residuals along the pad row and in y:

- inclusive: the track fitted with all its hits;
- exclusive: the track refitted without this hit.

The inclusive residual is narrower than the true resolution, the exclusive one
wider. The resolution is taken as $\sigma = \sqrt{\sigma_\mathrm{in}\,\sigma_\mathrm{ex}}$.

In each bin, $\sigma_\mathrm{in}$ and $\sigma_\mathrm{ex}$ are core Gaussian widths:

- iterative Gaussian fit in mean ± 2σ, 4 iterations;
- at least 200 entries per bin;
- single-bin spikes (content > 2.5 × median of the ±6 neighbouring bins)
  are replaced by that median before the fit.

Model fits, in this order:

1. $\sigma_{r\phi}$ vs drift (|tan α| < 0.1) gives $p_0$ and $p_2$.
2. $\sigma_{r\phi}$ vs tan α (drift < 300 mm), with $p_0$ and $p_2$ fixed, gives $p_5$.
   Evaluated at $L = 150$ mm.
3. $\sigma_y$ vs drift gives $p_6$ and $p_7$.

Binning:

- Signed tan α -2..2, 40 bins (B = 1 and B = 0). The fits use |tan α| < 1.
- Drift 0-600 mm, 12 bins.
- Cluster size 1-6.
- |p| (B = 1) or |tan λ| (dip angle, B = 0).

### B = 1 (helix): DstTPCHelixCalibration

- Conf `analyzer_e72_calib_2447_2468.conf` (TPCPOS `e72_1`, TPCPRM
  with the y offsets and the E72 resolution of runs 2451 2460 2462 2465 2466), TPCHit v3.
- 17 runs (2447-2468, see the run table), 100 chunks x 5000 events per run (2463 and 2468 are shorter):
  8.03M events, 51.3M hits.
- Track cuts: `is_fitted_ex == 1` (exclusive fit done: >= 10 hits, fitted,
  calculated), `is_beam != 1`, `nhtrack >= 15`, `|mom0| >= 0.2 GeV/c`.
  No cut on `chisqr` or `is_accidental`.
- α: pad theta of the cluster centre row
  (`tpc::GetTheta(layer, center_row)`) against the helix radius vector from
  $(c_x, c_y)$ to the hit, in the local frame $(-x,\ z - z_\mathrm{target})$. Same definition
  as `CalcResolution`. Signed.
- Row residual: see [Row residual](#row-residual-along-the-pad-row).
- The helix track finding and fit of this sample used the **E72 TPCPRM (5 runs)
  resolution** (the earlier B = 1 values, `residual_phi`):
  - hit weights from that resolution;
  - pull window 6;
  - veto of hits with $\sqrt{\mathrm{pull}_t^2 + \mathrm{pull}_y^2} > 3$;
  - x-z residual windows 5 mm (under the target) and 10 mm.

  The tracking resolution changes the measured one (pull window); see
  [Self-consistency](#self-consistency-e72-values-in-the-tracking).

#### Row residual along the pad row

`DstTPCHelixCalibration` stores `residual_phi` = (hit - closest helix point) projected on the
pad-row direction $(\cos\theta, 0, -\sin\theta)$, $\theta$ = hit angle. The vector to the closest
point is perpendicular to the track, so for a hit shifted by $d_\mathrm{row}$ along the row

```math
d_\perp = d_\mathrm{row}\cos\alpha, \qquad \texttt{residual\_phi} = d_\perp \cos\alpha = d_\mathrm{row}\cos^2\alpha .
```

The resolution model describes the error of the hit position along the row, so the row residual
used here is $d_\mathrm{row}$ = `residual_phi` $/\cos^2\alpha$ = `residual_phi` $\times (1 + \tan^2\alpha)$
(`resolution-fill.cc` argument `ROW = 1`).

- This was found with GenFit: the unbiased GenFit residual perpendicular to the track is
  `residual_phi` / cos α for the same hits (ratio 1.00 / 1.14 / 1.52 at tan α = 0 / 0.55 / 1.15).
- With `residual_phi` the angular term comes out too small: $p_5$ 10.2 / 8.3 (inner / outer)
  instead of 3.3 / 3.7. $p_0$ and $p_6$ do not change (cos α ~ 1 at α ~ 0).
- B = 0 (`resolution-fill-b0.cc`) uses the same projection; its numbers below are still with
  `residual_phi`.
- Cluster cuts (`UserParam_e72_tpctracking_0`): MinCDeTPC 50,
  MinClusterDeTPC 50, MinClusterSizeTPC 1, MaxYDifClusterTPC 10;
  cluster |y| <= 300 mm.

### B = 0 (straight lines): DstTPCTracking

- `DstTPCTracking` with `Exclusive 1` (`TPCLocalTrack`).
- Branches: `residual_horizontal`, `residual_vertical`,
  `exresidual_horizontal`, `exresidual_vertical`, `theta_diff` (= α).
- Conf `analyzer_e72_calib_2580_2596.conf` with **`HSFLDHALL 0`**:
  - `hs_field::IsOn()` is then false;
  - the fit weights use the TPCPRM B = 0 lines.
  - Note: the r0 conf has `HSFLDHALL 0.90` for these HS-off runs, so the
    standard production treats them as field-on.
- TPCHit: v2 for the FTOF runs (no v3 exists) and for 2594 (its v3 did not
  stage); v3 for 2595 and 2596.
- Runs and statistics:
  - FTOF 2581 2585 2587 2589 2590 2592: 1.88M events, 180k tracks, 3.20M hits;
  - HTOF calib 2594 2595 2596: 2.47M events, 656k tracks, 12.27M hits.
- Track cut: `nhtrack >= 15`.
- α = `TPCLocalTrack::GetAlpha`: pad θ against atan(u0).
- Residual histograms ±15 mm.
- The tan α fit uses only |tan α| < 1.0. Above that, the residuals
  become broad and flat; the straight-track residual window is 10 mm.

## Results

### Parameters (TPCPRM format)

`B InOrOut ATY p0 p1 p2 p3 p4 p5 p6 p7 p8`

    # E72 B = 1 final (17 runs, along-row hit shift, signed tan alpha fit); in all 14 TPCPRM files
    1  0  4  0.5031 0  0.0000 100  9.0  3.2828  0.6729 0.0000 100
    1  1  4  0.4233 0  0.0000 100 12.5  3.7283  0.5651 0.0975 100
    # E72 B = 0 (in all 14 TPCPRM files) and earlier B = 1 (runs 2451 2460 2462 2465 2466, residual_phi; replaced)
    0  0  4  1.2550 0  0.4951 100  9.0  0.4900  1.0738 0.1696 100
    0  1  4  0.9507 0  0.4365 100 12.5  1.6911  0.9348 0.0000 100
    1  0  4  0.5392 0  0.0000 100  9.0  8.3613  0.7049 0.0000 100
    1  1  4  0.4319 0  0.0000 100 12.5  7.1064  0.5911 0.1039 100
    # E42 (before; kept in tpcprm-pre-y1-backup/)
    0  0  4  0.7503 0  0.3556 100  9.0  1.6908  1.0 0  1
    0  1  4  0.3871 0  0.3556 100 12.5  3.6502  1.0 0  1
    1  0  4  0.7503 0  0.0953 100  9.0  1.6908  1.0 0  1
    1  1  4  0.3871 0  0.0953 100 12.5  3.6502  1.0 0  1

- B = 1 final: 17 runs (2447-2468), along-row hit shift, $p_5$ from the signed tan α fit in |tan α| < 1
  (the |tan α| fit gives 3.25 / 3.78 (inner / outer); $p_0$, $p_6$, $p_7$ the same).
- The tan α fit adds a 2 % relative error in quadrature to every point. With 51M hits the statistical
  errors are far below the systematic structure, and without it the few bins next to α = 0 decide $p_5$
  (4.8 instead of 3.7 for outer, with the curve well below the points at |tan α| > 0.5). 2 % and 5 % give the same $p_5$.
- $\sigma^2$ is not linear in tan² α: the local slope gives $p_5$ inner 4.6 / 2.4 / 1.4 / 1.8 and outer
  (α > 0) 5.3 / 3.5 / 2.1 / 1.7 in |tan α| 0-0.5 / 0.5-1 / 1-1.5 / 1.5-2. A fit in |tan α| < 2 gives 2.44 / 3.01.
  The fit range is kept at |tan α| < 1, where most hits are; above it the model underestimates the error.
- B = 1 earlier (in TPCPRM before the final values): runs 2451 2460 2462 2465 2466 with TPCPOS `e72_1` + y offsets, `residual_phi`, $p_5$ from the |tan α| fit.
- B = 0: FTOF (6 runs) + HTOF calib 2594-2596.

| | $p_0$ | $p_2$ | $p_5$ | $p_6$ | $p_7$ |
|---|---|---|---|---|---|
| E42 B = 0, inner / outer | 0.750 / 0.387 | 0.356 | 1.69 / 3.65 | 1 | 0 |
| E42 B = 1, inner / outer | 0.750 / 0.387 | 0.095 | 1.69 / 3.65 | 1 | 0 |
| **E72 B = 1 final (17 runs, along row), inner** | **0.503** | ~0 | **3.28** | **0.673** | 0 |
| **E72 B = 1 final (17 runs, along row), outer** | **0.423** | ~0 | **3.73** | **0.565** | **0.098** |
| E72 B = 1 17 runs, `residual_phi`, inner | 0.501 | ~0 | 10.17 | 0.673 | 0 |
| E72 B = 1 17 runs, `residual_phi`, outer | 0.422 | ~0 | 8.28 | 0.565 | 0.098 |
| E72 B = 1 (2451 2460 2462 2465 2466, earlier TPCPRM), inner | 0.539 | ~0 | 8.36 | 0.705 | 0 |
| E72 B = 1 (2451 2460 2462 2465 2466, earlier TPCPRM), outer | 0.432 | ~0 | 7.11 | 0.591 | 0.104 |
| E72 B = 1 (2451, e72_0, 1M ev), inner | 0.538 | ~0 | 16.3 | 0.693 | 0.025 |
| E72 B = 1 (2451, e72_0, 1M ev), outer | 0.426 | ~0 | 8.62 | 0.593 | 0.108 |
| E72 B = 0 FTOF, inner | 1.096 | 0.330 | 0.57 | 0.864 | 0 |
| E72 B = 0 FTOF, outer | 0.901 | 0.363 | 1.41 | 0.706 | 0.101 |
| E72 B = 0 HTOF calib, inner | 1.285 | 0.538 | 0.50 | 1.126 | 0.226 |
| E72 B = 0 HTOF calib, outer | 0.961 | 0.457 | 1.82 | 1.026 | 0 |
| **E72 B = 0 all, inner** | **1.255** | **0.495** | **0.49** | **1.074** | **0.170** |
| **E72 B = 0 all, outer** | **0.951** | **0.437** | **1.69** | **0.935** | 0 |

- 17 runs vs the 5 runs 2451 2460 2462 2465 2466 (same definition): $p_0$ 0.501 / 0.422 vs 0.539 / 0.432 and $p_6$ 0.673 / 0.565 vs
  0.705 / 0.591. The 17-run sample was tracked with the E72 resolution of the 5 runs, the 5-run sample
  with E42: the tighter pull window removes tail hits ([Self-consistency](#self-consistency-e72-values-in-the-tracking)
  gives the same 0.499 / 0.422 on the 5 runs). Statistics are not the limit: 13 runs and 17 runs agree within 0.1 %.
- The first B = 1 measurement (run 2451 only, position map `e72_0`, |tan α|) gave
  the same $p_0$ and $p_6$. Its inner $p_5$ (16.3) came from the |tan α| binning and one
  run; with 5 runs and signed bins it is 8.4.
- The position maps change $p_0$ by less than 0.01 mm (all maps tested: inner
  0.534-0.543, outer 0.427-0.434). Without any position correction $p_0$ is
  0.592 / 0.482; the gain comes from `e72_0`.

B = 0 tan α fit range scan (all runs, $p_5$ inner / outer):

| fit range | < 0.5 | < 0.8 | < 1.0 (used) | < 1.2 | no limit |
|---|---|---|---|---|---|
| $p_5$ | 0.41 / 1.50 | 0.48 / 1.69 | 0.49 / 1.69 | 0.51 / 1.66 | 0.56 / 1.58 |

### B = 1 (17 runs 2447-2468, helix, along-row hit shift)

Figures (`tpc-calib/resolution/resolution-paper.cc`, drawn from the fit outputs):

- points: resolution $\sigma = \sqrt{\sigma_\mathrm{in}\,\sigma_\mathrm{ex}}$ per bin; red circles inner layers (0-9),
  blue squares outer layers (10-31);
- lines: the fitted model, solid inside the fit range and dashed outside;
- points with a relative error > 30% are not drawn.

$r\phi$ vs angle is shown as $\sigma^2_{r\phi}$, against tan α and against
sgn(α) tan² α (the model is a straight V in the second variable), drawn in |tan α| < 1.5
(fit in |tan α| < 1).

| | |
|---|---|
| ![](images/tpc-resolution/b1-row-tan.png) | ![](images/tpc-resolution/b1-row-t2.png) |
| ![](images/tpc-resolution/b1-row-drift.png) | ![](images/tpc-resolution/b1-y-drift.png) |
| ![](images/tpc-resolution/b1-y-tan.png) | ![](images/tpc-resolution/b1-row-size.png) |
| ![](images/tpc-resolution/b1-row-mom.png) | ![](images/tpc-resolution/b1-example-bin.png) |

- **$r\phi$ resolution at α = 0** is 0.42 mm (outer) and 0.50 mm (inner).
- **Angle:** $p_5$ 3.28 (inner) / 3.73 (outer) in |tan α| < 1. Above |tan α| ~ 1 the
  points rise above the fit.
  - Inner: symmetric; $\sqrt{\sigma_\mathrm{in}\sigma_\mathrm{ex}}$ = 1.6 mm at |tan α| = 0.95 (0.53 mm at 0).
  - Outer: asymmetric, 2.3 mm at tan α = -0.95 and 1.9 mm at +0.95. $\sigma_y$ is also larger
    for α < 0 (0.77 mm at tan α = -0.95, 0.55 mm at +0.95).
  - $\sigma^2_{r\phi}$ grows faster than linearly in tan² α above tan² α ~ 0.5: the fit
    (|tan α| < 1) lies below the points there, most for the outer layers at α < 0.
  - The model has no sign of α, so the asymmetry cannot go into TPCPRM. It was
    reproduced between the independent run sets 2447-2459 (10 runs) and 2451 2460 2462 2465 2466 (old definition), so it is
    systematic (mixture of track populations, cluster-size transitions).
- **Drift:** no diffusion trend ($p_2$ ~ 0). Outer $r\phi$: 0.55 mm at 75-125 mm,
  0.39 mm at 325-475 mm, 0.53 mm at 575 mm. Inner: 0.63 mm at 125-175 mm, 0.47 mm at 275-375 mm,
  0.60 mm at 575 mm.
- **y resolution:** 0.57-0.69 mm at |tan α| < 0.1; about 1 mm at
  drift < 100 mm.
- **Cluster size:** size 2 is best ($r\phi$ ~0.3 mm), size 1 gives 0.65-0.7 mm,
  size 3 0.3 (outer) / 0.7 (inner) mm, size ≥ 4 1.5-3 mm.
- **Momentum:** best resolution at |p| 0.4-0.5 GeV/c (0.35 mm outer).

The last figure is one bin (outer layers, 0 < tan α < 0.1, drift < 300 mm): inclusive and exclusive residuals with
their core Gaussian fits (dashed). The per-bin fits of all bins are in the slice pages of the `resolution-fit.cc` PDF.

### B = 1 dip-angle cut (runs 2451 2460 2462 2465 2466, `residual_phi`)

Small dip angle $|\tan\lambda| = |p_y|/p_T$ (from `mom0`) gives a better $r\phi$
resolution: with a large dip, the y error leaks into the $r\phi$ residual.

| cut | inner $p_0$ | outer $p_0$ | inner $p_6$ | outer $p_6$ | inner / outer $p_5$ |
|---|---|---|---|---|---|
| none (earlier TPCPRM) | 0.539 | 0.432 | 0.705 | 0.591 | 8.36 / 7.11 |
| \|tan λ\| < 0.1 | 0.529 | 0.445 | 0.599 | 0.505 | 7.56 / 5.78 |
| \|tan λ\| < 0.05 | 0.430 | 0.344 | 0.402 | 0.384 | 9.41 / 9.31 |

With |tan λ| < 0.05 the outer $r\phi$ resolution (0.344 mm) is below E42 (0.387).
TPCPRM uses the values without a cut, which describe the average hit.

### B = 0 (FTOF runs 2581 2585 2587 2589 2590 2592 + HTOF calib runs 2594 2595 2596, straight lines)

| | |
|---|---|
| ![](images/tpc-resolution/b0-row-tan.png) | ![](images/tpc-resolution/b0-row-t2.png) |
| ![](images/tpc-resolution/b0-row-drift.png) | ![](images/tpc-resolution/b0-y-drift.png) |
| ![](images/tpc-resolution/b0-y-tan.png) | ![](images/tpc-resolution/b0-row-size.png) |
| ![](images/tpc-resolution/b0-row-dip.png) | |

Same convention as B = 1. The B = 0 numbers are still with `residual_phi` (not the along-row shift).

| fit | inner | outer |
|---|---|---|
| $p_0$ ($\sigma_0$) [mm] | 1.255 | 0.951 |
| $p_2$ ($D_T$, $p_3$ = 100) | 0.495 | 0.437 |
| $p_5$ ($N_\mathrm{eff}'$, \|tan α\| < 1) | 0.49 | 1.69 |
| $p_6$ ($\sigma_{y0}$) [mm] | 1.074 | 0.935 |
| $p_7$ ($D_L$, $p_8$ = 100) | 0.170 | 0 |

- In sgn(α) tan² α both sides rise faster than the V above |x| ~ 0.6; at the
  outer α < 0 end (x ≈ -0.9) the data are at ~14 mm², the fit at ~8 mm². The
  model underestimates σ at large α (the fit uses |tan α| < 1).

**Track-slope cuts.** Tight cuts on the straight-track slopes
($u = dx/dz$, $v = dy/dz$) make $r\phi$ worse, not better:

| cut | inner $p_0$ | outer $p_0$ | outer $p_6$ |
|---|---|---|---|
| none (TPCPRM) | 1.255 | 0.951 | 0.935 |
| \|v\| < 0.05 | 1.401 | 1.145 | 0.847 |
| \|u\| < 0.1, \|v\| < 0.05 | 1.358 | 1.145 | 0.900 |
| \|v\| < 0.05, \|u\| > 0.2 | 1.855 | 1.166 | 0.553 |

Tracks with small |v| run at the beam height (drift 200-400 mm), where the
B = 0 $r\phi$ resolution is worst (inner $s_0$ 1.58-1.60 mm, see Drift
dependence). $\sigma_y$ improves with small dip.

## Drift dependence

The model removes the explicit y (drift) dependence:

- the constant term $\sigma_0$ and the diffusion term $D_T^2 L/N_\mathrm{eff}$ carry all of it;
- the angular term $h^2\tan^2\alpha/(12 N_\mathrm{eff}')$ is assumed to be the
  same at every drift length.

To check this, $\sigma$ vs tan α is measured separately in six drift bins
(0-100, ..., 500-600 mm, all drift lengths; the summary figures above use only
drift < 300 mm for the angle). In each drift bin the row direction is fitted
with

```math
\sigma_{r\phi}^2 = s_0^2 + \frac{h^2 \tan^2\alpha}{12\, p_5}
```

in |tan α| < 1, with $h$ = pad length fixed.

- $s_0$ is the resolution at α = 0 in that drift bin, i.e. the model's
  $\sqrt{\sigma_0^2 + D_T^2 L/N_\mathrm{eff}}$.
- If the model holds, $s_0$ follows that curve and $p_5$ does not depend on
  the drift length.

Macro: `tpc-calib/resolution/resolution-drift.cc`. Results:

- `result/resolution-drift-b0-all.{pdf,root,txt}` (B = 0, 9 runs);
- `result/iter-ab/resolution-drift-I5-final17-row-sys2.{pdf,root,txt}` (B = 1, 17 runs 2447-2468, along-row hit shift, 2 % error floor);
- `result/iter-ab/resolution-drift-I5-p2ay1-B.{pdf,root,txt}` (B = 1, runs 2451 2460 2462 2465 2466, `residual_phi`, earlier);
- all slice fits in `-slices.pdf`.

### $s_0$ and $p_5$ per drift bin

| drift [mm] | 0-100 | 100-200 | 200-300 | 300-400 | 400-500 | 500-600 |
|---|---|---|---|---|---|---|
| B = 0 outer $s_0$ [mm] | 1.04 | 1.11 | 1.16 | 1.24 | 1.34 | 1.37 |
| B = 0 outer $p_5$ | 1.55 | 2.09 | 1.98 | 2.31 | 2.25 | 2.18 |
| B = 0 inner $s_0$ [mm] | 1.00 | 1.16 | 1.58 | 1.60 | 1.52 | 1.47 |
| B = 0 inner $p_5$ | 0.60 | 0.80 | 0.51 | 0.55 | 0.67 | 0.65 |
| B = 1 outer $s_0$ [mm] | 0.45 | 0.43 | 0.38 | 0.36 | 0.36 | 0.38 |
| B = 1 outer $p_5$ | 2.96 | 3.55 | 3.89 | 4.35 | 3.99 | 3.22 |
| B = 1 inner $s_0$ [mm] | 0.52 | 0.57 | 0.46 | 0.44 | 0.52 | 0.56 |
| B = 1 inner $p_5$ | 4.02 | 2.53 | 3.42 | 3.69 | 2.78 | 2.85 |

Model curve from the global fit, for comparison:

- B = 0 outer ($p_0$ 0.951, $p_2$ 0.437): 1.00 mm at $L$ = 50 mm, 1.40 mm at
  $L$ = 550 mm. This agrees with $s_0$ (1.04 and 1.37).
- B = 0 inner ($p_0$ 1.255, $p_2$ 0.495): 1.30 mm at $L$ = 50 mm, 1.71 mm at
  $L$ = 550 mm. $s_0$ is not monotonic.

### B = 0 (FTOF runs 2581 2585 2587 2589 2590 2592 + HTOF calib runs 2594 2595 2596)

| inner | outer |
|---|---|
| ![](images/tpc-resolution/b0-drift-row-tan-inner.png) | ![](images/tpc-resolution/b0-drift-row-tan-outer.png) |
| ![](images/tpc-resolution/b0-drift-s0.png) | ![](images/tpc-resolution/b0-drift-p5.png) |

Dashed: the global model $\sqrt{p_0^2 + p_2^2 L/100}$ ($s_0$) and the global $p_5$.

### B = 1 (17 runs 2447-2468, helix, along-row hit shift)

| inner | outer |
|---|---|
| ![](images/tpc-resolution/b1-drift-row-tan-inner.png) | ![](images/tpc-resolution/b1-drift-row-tan-outer.png) |
| ![](images/tpc-resolution/b1-drift-s0.png) | ![](images/tpc-resolution/b1-drift-p5.png) |

Dashed: the global $p_0$ and $p_5$. The per-bin fits use the same 2 % relative error floor as the global tan α fit.

- **$s_0$:** the outer value improves with drift (0.45 -> 0.36 mm up to
  500 mm), the opposite of diffusion. A constant $p_0$ with $p_2 = 0$ is only an
  average.
- **$p_5$** (|tan α| < 1): outer 3.0-4.4, largest at 300-400 mm and smallest at both ends;
  inner 2.5-4.0 without a trend. The global values (3.73 / 3.28) are within these ranges.

## Self-consistency: E72 values in the tracking

The 5-run sample (2451 2460 2462 2465 2466, `residual_phi`; the earlier TPCPRM values) was tracked with the E42 resolution (weights, pull
window 6). The same 5 runs were rerun with the E72 lines in TPCPRM
(conf `analyzer_e72_calib_2447_2468_p2ares.conf`, 500 jobs) and refitted:

| | E42 res. in tracking | E72 res. in tracking |
|---|---|---|
| hits after cuts | 17.39M | 16.33M (-6.1%) |
| core $\sigma_{r\phi}$, inner / outer [mm] | 0.600 / 0.522 | 0.577 / 0.504 |
| core $\sigma_y$, inner / outer [mm] | 0.762 / 0.662 | 0.734 / 0.633 |
| pad-mean rms $r\phi$, inner / outer [mm] | 0.172 / 0.101 | 0.168 / 0.098 |
| refit $p_0$ inner / outer | 0.539 / 0.432 | 0.499 / 0.422 |
| refit $p_5$ inner / outer | 8.36 / 7.11 | 9.87 / 7.88 |
| refit $p_6$ inner / outer | 0.705 / 0.591 | 0.672 / 0.564 |

With smaller errors the 6σ pull window removes 6% of the hits (the tails),
and the remaining hits give a smaller σ again. The measurement is pulled
by the input, so iterating would keep shrinking it. The earlier TPCPRM values were measured with the E42 tracking
(first column); the final 17-run values with the E72 (5-run) tracking, i.e. the second column ($p_0$, $p_6$ the same).

Figures: `tpc-calib/pad-offset/iter-xy/result/residual-compare-I5-B-res.pdf`,
`tpc-calib/resolution/result/iter-ab/resolution-I5-p2ares-B.pdf`.

## GenFit with the measured B = 1 parameters (run 2447)

Run 2447, KalmanFitterRefTrack 5-20 iterations, helix DST with the old
parameters (production-r0, TPCPOS `e72_0`, E42 TPCPRM). Hit errors:

- flat 1 mm;
- the E42 resolution function;
- the first E72 B = 1 parameters (run 2451, `GENFIT_HITRES_PARAM`).

| | flat 1 mm | E42 | E72 (2451) |
|---|---|---|---|
| fit ok (all tracks) | 84.4% | 83.4% | 83.0% |
| χ²/ndf mean | 1.89 | 2.17 | **3.48** |
| Lambda mass, σ [MeV] | 1115.41, 5.42 | 1115.17, 5.52 | 1115.18, 5.46 |
| Lambda pairs | 61976 | 58749 | 59480 |

The smaller E72 B = 1 errors make χ²/ndf worse (peak ~1.8, long tail), and
the Lambda mass resolution does not improve. Possible reasons:

1. The hit covariance is diagonal in x and z: $(\sigma_{r\phi}|\cos\theta_\mathrm{pad}|,\ \sigma_y,\ \sigma_{r\phi}|\sin\theta_\mathrm{pad}|)$, as in the analyzer.
   - The variance along the row becomes $\sigma_{r\phi}^2(\cos^4\theta + \sin^4\theta)$, up to
     a factor 2 too small at 45°.
   - The radial error is ~0 near $\theta_\mathrm{pad}$ = 0° or 90° (no pad-length term).
2. The core ±2 σ Gaussian width ignores the tails.
3. The B = 1 values are pulled by the track finding (see Self-consistency).

**Rerun with the new parameters.** Run 2447 helix DST remade with
`analyzer_e72_calib_2447_2468.conf` (TPCPOS `e72_1`, TPCPRM y offsets
and E72 resolution lines), then GenFit with the hit errors from that TPCPRM (5 runs, 0.539 / 0.432)
and with the 17-run `residual_phi` values (0.502 / 0.422):

| | old par, E42 | new par, TPCPRM (5 runs) | new par, 17 runs |
|---|---|---|---|
| fit ok | 0.834 | 0.858 | 0.858 |
| χ²/ndf mean | 2.17 | 3.04 | 3.26 |
| Lambda mass, σ [MeV] | 1115.17, 5.52 | 1115.21, 5.28 | 1115.24, 5.23 |
| Lambda pairs | 58749 | 70743 | 70863 |

**GenFit pulls.** Per-hit unbiased residuals and pulls (`GENFIT_PULL = 1`) on run 2447: the pull width is
1.3-1.5 at α ~ 0 and grows with |tan α| (outer 1.4 -> 2.7 at tan α = 1.15), flat in drift, |p|, charge and
position along the track. For the same hits the GenFit residual is `residual_phi` / cos α
(see [Row residual](#row-residual-along-the-pad-row)): the angular term of the `residual_phi` fit is too small
for GenFit. A rotated hit covariance alone (pad-row frame, `GENFIT_HITCOV = 1`) does not help.
The along-row parameters in GenFit are the next test.
Scripts `tpc-calib/genfit/{newpar,newres,pull}-2447.sh`, macros `gf-pull.cc`, `hit-compare.cc`, `hit-compare-split.cc`;
results `genfit/result/{newres-2447,gf-pull-2447-*,hit-compare-2447-tprm,hit-compare-split-2447-tprm}.pdf`.

## Open issues

- **B = 1 vs B = 0 angular term:** most of the large B = 1 $p_5$ (7-10) was the row-residual definition;
  along the row it is 3.3 / 3.7. B = 0 still uses `residual_phi` and has to be refilled with the
  along-row shift before the two can be compared.
- **α sign:** the outer B = 1 resolution depends on the sign of α; the model
  cannot describe it.
- **Large α:** both B = 0 and B = 1 outer rise faster than tan² α above
  |tan α| ~ 0.8 for α < 0.
- **B = 1 cuts:** add `chisqr < 10` and `is_accidental == 0`, as in the
  analyzer calibration histograms.
- **B = 1 α range:** the $\sigma_{r\phi}$ vs α figures use only drift < 300 mm
  (y < 0).
- **GenFit hit covariance:** the rotated form alone (tested on 2447) does not remove the α dependence of the pulls.

## Files

Macros (tpc-calib, not in this repository):

- `tpc-calib/resolution/run-calib.sh`: B = 1, DstTPCHelixCalibration chunks
  (first measurement, run 2451).
- `tpc-calib/pad-offset/iter-ab.sh`, `iter-loop.sh`, `y-iter.sh`: DSTs of 2447-2459 (10 runs) and
  2451 2460 2462 2465 2466 with the position maps.
- `tpc-calib/resolution/res-b1-more.sh`: the 17-run B = 1 DSTs (final conf, `resolution-final`) and fits;
  `res-b1-row.sh`: the along-row refill (`resolution-fill.cc` `ROW = 1`) and fits ->
  `result/iter-ab/resolution-I5-final17-row-{e42,signed-e42}`, `resolution-drift-I5-final17-row`.
- `tpc-calib/resolution/run-calib-b0.sh`: B = 0, DstTPCTracking, conf with
  `HSFLDHALL 0`.
- `tpc-calib/resolution/resolution-fill.cc`
  (`files, out, NHMIN, PMIN, SIGNED, DIPMAX`) and `resolution-fill-b0.cc`
  (`files, out, NHMIN, CHIMAX, SIGNED, RMAX, UMAX, VMAX, UMIN`): residual
  histograms.
- `tpc-calib/resolution/resolution-fit.cc`:
  - arguments `in, out, label, B, TANMAX, REF0, XR, T2`;
  - core Gaussian per bin and model fits;
  - REF0: E42 line at B = 0; XR: tan α range drawn; T2: sgn(α) tan² α page;
  - summary pages plus all slice fits;
  - TPCPRM lines in `.txt`.
- `tpc-calib/resolution/resolution-drift.cc`: fits per drift bin (argument SYS: relative error floor).
- `tpc-calib/resolution/resolution-paper.cc`: the figures of this page, drawn from the fit and drift outputs
  (no refit) -> `result/paper/resolution-b{1,0}.pdf` (all figures) and `resolution-b{1,0}-<name>.pdf` (one per figure).

Results (`tpc-calib/resolution/result/`, each `.pdf`, `.root`, `.txt`):

- `iter-ab/resolution-I5-final17-row-signed-e42`: B = 1, final (17 runs, along-row), with all slice fits;
- `paper/resolution-b1`: B = 1 figures (= `tpc-res/result/tpc-resolution-b1.pdf` in the repository);
- `paper/resolution-b0`: B = 0 figures (= `tpc-res/result/tpc-resolution-b0.pdf`);
- `iter-ab/resolution-I5-p2ay1-B-signed-e42`: B = 1, 5 runs, `residual_phi`;
- `iter-ab/resolution-I5-p2ay1-B-all-e42`: B = 1, 5 runs, |tan α| fit (earlier TPCPRM values);
- `iter-ab/resolution-I5-p2ay1-B-dip{10,05}-e42`: B = 1 dip cuts;
- `iter-ab/resolution-drift-I5-p2ay1-B`: B = 1 per drift bin;
- `resolution-b0-all-signed-e42`: B = 0, final fit;
- `resolution-b0-all-{v05,uv,nb}-signed-e42`: B = 0 slope cuts;
- `resolution-2451`: first B = 1 measurement (run 2451, `e72_0`);
- `resolution-b0-{ftof,htof,all}-signed`: B = 0 per sample.

GenFit: `tpc-calib/genfit/result/e72res-2447` and `vertex-2447-e72res`.
