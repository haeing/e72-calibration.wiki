# TPC hit resolution

Measured hit resolution of the HypTPC in E72 (JPARC 2025 Nov), compared with
the E42 parameters that the analyzer uses now (TPCPRM resolution lines).
Two samples:

- **B = 1 T**: helix tracks, run 2451 (I5, 735 MeV/c, LH2), 1M events.
- **B = 0**: straight-line tracks, HS-off runs: FTOF 2585 2587 2589 and HTOF
  calibration 2594.

## Resolution function

The analyzer (`TPCLocalTrackHelix::CalcResolution`, `TPCLocalTrack`) uses

```math
\sigma_\mathrm{row}^2 = p_0^2 + \frac{p_2^2\, L}{p_3\, e^{-p_1 L}} + \frac{(p_4 \tan\alpha)^2}{12\, p_5}
```

```math
\sigma_y^2 = p_6^2 + \frac{p_7^2\, L}{p_8\, e^{-p_1 L}}
```

In physical symbols the same functions read

```math
\sigma_\mathrm{row}^2 = \sigma_{0}^2 + \frac{D_T^2\, L}{N_\mathrm{eff}\, e^{-A L}} + \frac{h^2 \tan^2\alpha}{12\, N_\mathrm{eff}'}
```

```math
\sigma_y^2 = \sigma_{y0}^2 + \frac{D_L^2\, L}{N_\mathrm{eff}^{y}\, e^{-A L}}
```

- $L = y + 300$ mm: drift length.
- α: angle between the track and the pad, in the x-z plane. α = 0
  means the track crosses the pad radially (perpendicular to the pad row).
- $\sigma_\mathrm{row}$: resolution along the pad row. $\sigma_y$: resolution in y (drift
  direction).

| parameter | symbol | term | meaning | in this fit |
|---|---|---|---|---|
| $p_0$ | $\sigma_0$ | constant | intrinsic row resolution (electronics, pad response, cluster centre) at $L = 0$, $\alpha = 0$ | fitted ($\sigma_\mathrm{row}$ vs drift, \|tan α\| < 0.1) |
| $p_1$ | $A$ | $e^{-A L}$ | electron attachment coefficient along the drift | fixed 0 |
| $p_2$ | $D_T$ | $\sqrt{L}$ term | transverse diffusion coefficient | fitted |
| $p_3$ | $N_\mathrm{eff}$ | denominator of the diffusion term | effective number of signal electrons | fixed 100 |
| $p_4$ | $h$ | tan α term | pad length (track spread $h \tan\alpha/\sqrt{12}$ along the row) | fixed 9 mm (inner) / 12.5 mm (outer) |
| $p_5$ | $N_\mathrm{eff}'$ | denominator of the angular term | effective number of primary electron clusters along the pad | fitted ($\sigma_\mathrm{row}$ vs tan α, drift < 300 mm) |
| $p_6$ | $\sigma_{y0}$ | constant | intrinsic y resolution (time sampling, clock) | fitted ($\sigma_y$ vs drift) |
| $p_7$ | $D_L$ | $\sqrt{L}$ term | longitudinal diffusion coefficient | fitted |
| $p_8$ | $N_\mathrm{eff}^{y}$ | denominator of the y diffusion term | effective number of signal electrons (y) | fixed 100 |

- Only $p_2^2/p_3 = D_T^2/N_\mathrm{eff}$ is determined. With $p_3 = 100$ fixed, $p_2 = D_T\sqrt{100/N_\mathrm{eff}}$
  (an effective $D_T$). The same holds for $p_7^2/p_8 = D_L^2/N_\mathrm{eff}^{y}$. Example: $p_2 = 0.43$ gives a diffusion part of
  $\sqrt{0.43^2 \times 300/100} = 0.74$ mm at $L = 300$ mm.
- Only $p_4^2/p_5 = h^2/N_\mathrm{eff}'$ is determined. With $p_4 = h$ fixed, **a smaller $p_5$ means a
  stronger angular dependence**. Example: outer $p_5 = 1.74$ gives
  $12.5/\sqrt{12 \times 1.74} = 2.7$ mm at $\tan\alpha = 1$.
- Inner = layers 0-9, outer = layers 10-31.

## Method

Per hit, two residuals along the pad row and in y:

- inclusive: the track fitted with all its hits;
- exclusive: the track refitted without this hit.

The inclusive residual is narrower than the true resolution, the exclusive one
wider. The resolution is taken as $\sigma = \sqrt{\sigma_\mathrm{in}\,\sigma_\mathrm{ex}}$.

In each bin, $\sigma_\mathrm{in}$ and $\sigma_\mathrm{ex}$ are core Gaussian widths:

- iterative Gaussian fit in mean ± 2σ, 4 iterations;
- at least 200 entries per bin.

Model fits, in this order:

1. $\sigma_\mathrm{row}$ vs drift (|tan α| < 0.1) gives $p_0$ and $p_2$.
2. $\sigma_\mathrm{row}$ vs tan α (drift < 300 mm), with $p_0$ and $p_2$ fixed, gives $p_5$.
   Evaluated at $L = 150$ mm.
3. $\sigma_y$ vs drift gives $p_6$ and $p_7$.

Binning:

- |tan α| 0-2, 20 bins (B = 1). Signed tan α -2..2, 40 bins (B = 0).
- Drift 0-600 mm, 12 bins.
- Cluster size 1-6.
- |p| (B = 1) or |tan λ| (dip angle, B = 0).

### B = 1 (helix): DstTPCHelixCalibration

- Conf `analyzer_e72_calib_2447_2468_r0.conf`, TPCHit v3.
- Run 2451: 200 chunks x 5000 events = 1M events, 6.70M hits.
- Track cuts: `is_fitted_ex == 1` (exclusive fit done: >= 10 hits, fitted,
  calculated), `is_beam != 1`, `nhtrack >= 15`, `|mom0| >= 0.2 GeV/c`.
  No cut on `chisqr` or `is_accidental`.
- α: pad theta of the cluster centre row
  (`tpc::GetTheta(layer, center_row)`) against the helix radius vector from
  $(c_x, c_y)$ to the hit, in the local frame $(-x,\ z - z_\mathrm{target})$. Same definition
  as `CalcResolution`.
- Row residual: residual vector projected on $(\cos\theta, 0, -\sin\theta)$,
  $\theta$ = hit angle.
- The helix track finding and fit use the **current E42 TPCPRM resolution**:
  - hit weights from the E42 resolution;
  - pull window 6;
  - veto of hits with $\sqrt{\mathrm{pull}_t^2 + \mathrm{pull}_y^2} > 3$;
  - x-z residual windows 5 mm (under the target) and 10 mm.

  The measured resolution is therefore biased towards the E42 values (see
  open issues).
- Cluster cuts (`UserParam_e72_tpctracking_0`): MinCDeTPC 50,
  MinClusterDeTPC 50, MinClusterSizeTPC 1, MaxYDifClusterTPC 10;
  cluster |y| <= 300 mm.

### B = 0 (straight lines): DstTPCTracking

- `DstTPCTracking` with `Exclusive 1` (`TPCLocalTrack`).
- Branches: `residual_horizontal`, `residual_vertical`,
  `exresidual_horizontal`, `exresidual_vertical`, `theta_diff` (= α).
- Conf `analyzer_e72_calib_2580_2596_r0.conf` with **`HSFLDHALL 0`**:
  - `hs_field::IsOn()` is then false;
  - the fit weights use the TPCPRM B = 0 lines.
  - Note: the r0 conf has `HSFLDHALL 0.90` for these HS-off runs, so the
    standard production treats them as field-on.
- TPCHit v2 (FTOF runs have no v3; 2594 v3 did not stage, v2 used).
- Runs and statistics:
  - FTOF 2585 2587 2589: 1.19M events, 64.5k tracks, 1.16M hits;
  - HTOF calib 2594: 1.01M events, 268k tracks, 5.01M hits.
  - Not included: 2581 2590 2592 2595 2596 (still on tape).
- Track cut: `nhtrack >= 15`.
- α = `TPCLocalTrack::GetAlpha`: pad θ against atan(u0).
- Residual histograms ±15 mm.
- The tan α fit uses only |tan α| < 1.0. Above that, the residuals
  become broad and flat; the straight-track residual window is 10 mm.

## Results

### Parameters (TPCPRM format)

`B InOrOut ATY p0 p1 p2 p3 p4 p5 p6 p7 p8`

    # E42 (current TPCPRM)
    0  0  4  0.7503 0  0.3556 100  9.0  1.6908  1.0 0  1
    0  1  4  0.3871 0  0.3556 100 12.5  3.6502  1.0 0  1
    1  0  4  0.7503 0  0.0953 100  9.0  1.6908  1.0 0  1
    1  1  4  0.3871 0  0.0953 100 12.5  3.6502  1.0 0  1
    # E72 B = 1, run 2451 (helix)
    1  0  4  0.5383 0  0.0000 100  9.0 16.3231  0.6932 0.0250 100
    1  1  4  0.4262 0  0.0000 100 12.5  8.6197  0.5929 0.1078 100
    # E72 B = 0, FTOF 2585 2587 2589 + HTOF calib 2594 (straight lines)
    0  0  4  1.2653 0  0.4639 100  9.0  0.5080  1.0925 0.0275 100
    0  1  4  0.9557 0  0.4302 100 12.5  1.7394  0.9333 0.0000 100

| | $p_0$ | $p_2$ | $p_5$ | $p_6$ | $p_7$ |
|---|---|---|---|---|---|
| E42 B = 0, inner / outer | 0.750 / 0.387 | 0.356 | 1.69 / 3.65 | 1 | 0 |
| E42 B = 1, inner / outer | 0.750 / 0.387 | 0.095 | 1.69 / 3.65 | 1 | 0 |
| E72 B = 1 (2451), inner | 0.538 | ~0 | 16.3 | 0.693 | 0.025 |
| E72 B = 1 (2451), outer | 0.426 | ~0 | 8.62 | 0.593 | 0.108 |
| E72 B = 0 FTOF, inner | 0.759 | 0.558 | 0.53 | 0.839 | 0 |
| E72 B = 0 FTOF, outer | 0.892 | 0.356 | 1.54 | 0.729 | 0 |
| E72 B = 0 HTOF calib 2594, inner | 1.360 | 0.451 | 0.53 | 1.160 | 0.159 |
| E72 B = 0 HTOF calib 2594, outer | 0.972 | 0.452 | 1.89 | 1.031 | 0 |
| E72 B = 0 all, inner | 1.265 | 0.464 | 0.51 | 1.093 | 0.028 |
| E72 B = 0 all, outer | 0.956 | 0.430 | 1.74 | 0.933 | 0 |

B = 1 with 100k events instead of 1M: inner $p_5$ 13.4, $p_7$ 0.098; outer unchanged.

B = 0 tan α fit range scan (all runs, $p_5$ inner / outer):

| fit range | < 0.5 | < 0.8 | < 1.0 (used) | < 1.2 | no limit |
|---|---|---|---|---|---|
| $p_5$ | 0.42 / 1.54 | 0.49 / 1.75 | 0.51 / 1.74 | 0.53 / 1.71 | 0.58 / 1.66 |

### B = 1 (run 2451, helix)

Points in all figures:

- blue: inclusive σ;
- green: exclusive σ;
- black: $\sqrt{\sigma_\mathrm{in}\,\sigma_\mathrm{ex}}$;
- red line: E72 fit;
- grey dashed line: E42.

| inner | outer |
|---|---|
| ![](images/tpc-resolution/b1-inner-row-tan.png) | ![](images/tpc-resolution/b1-outer-row-tan.png) |
| ![](images/tpc-resolution/b1-inner-row-drift.png) | ![](images/tpc-resolution/b1-outer-row-drift.png) |
| ![](images/tpc-resolution/b1-inner-y-drift.png) | ![](images/tpc-resolution/b1-outer-y-drift.png) |
| ![](images/tpc-resolution/b1-inner-row-size.png) | ![](images/tpc-resolution/b1-outer-row-size.png) |

- **Row resolution at α = 0** is 0.43-0.54 mm.
- **Drift:** no diffusion trend in drift 100-420 mm ($p_2$ ~ 0). There is a
  wavy structure with a minimum at 275-325 mm, and the resolution degrades
  above 420 mm (y > +120 mm).
- **Angle:** much weaker angular dependence than E42. $\sigma_\mathrm{row}$ saturates
  above |tan α| ~ 1.2, at ~1.0 mm (inner) and ~1.5 mm (outer). The
  tan² model overshoots there.
- **y resolution:** 0.6-0.7 mm (E42 1 mm).
- **Cluster size:** size 2 is best (row ~0.3 mm), size 1 gives 0.65-0.7 mm.
- **Momentum:** best resolution at |p| 0.4-0.5 GeV/c.

Example of the per-bin core Gaussian fits (inclusive blue with red fit,
exclusive green with magenta dashed fit). All bins are in the PDF.

![](images/tpc-resolution/b1-slices-example.png)

### B = 0 (FTOF + HTOF calibration, straight lines)

| inner | outer |
|---|---|
| ![](images/tpc-resolution/b0-inner-row-tan.png) | ![](images/tpc-resolution/b0-outer-row-tan.png) |
| ![](images/tpc-resolution/b0-inner-y-tan.png) | ![](images/tpc-resolution/b0-outer-y-tan.png) |
| ![](images/tpc-resolution/b0-inner-row-drift.png) | ![](images/tpc-resolution/b0-outer-row-drift.png) |
| ![](images/tpc-resolution/b0-inner-y-drift.png) | ![](images/tpc-resolution/b0-outer-y-drift.png) |
| ![](images/tpc-resolution/b0-inner-row-size.png) | ![](images/tpc-resolution/b0-outer-row-size.png) |
| ![](images/tpc-resolution/b0-inner-y-dip.png) | ![](images/tpc-resolution/b0-outer-y-dip.png) |

- **Row resolution at α = 0:** ~0.95 mm (outer), more than twice the
  B = 1 value.
- **Drift:** diffusion is clearly visible. $\sigma_\mathrm{row}$ rises with drift
  ($p_2$ ~ 0.43-0.46, E42 0.356). The field suppresses this at B = 1.
- **Angle:** strong angular dependence, stronger than E42 ($p_5$ 0.5 inner,
  1.7 outer).
  - $\sigma_\mathrm{row}$ vs signed tan α is nearly symmetric, with its minimum at
    tan α ~ 0.
  - At |tan α| > 0.7 the negative side is 10-15% larger.
  - In the outer layers $\sigma_\mathrm{row}$ rises faster than the tan² model above
    |tan α| ~ 0.85.
- **Cluster size:** size 3-4 is best (wider clusters from diffusion).
- **y resolution:**
  - nearly flat in tan α (1.0-1.3 mm);
  - strongly dependent on the dip angle (0.7 -> 1.7 mm with |tan λ|).
  - $\sigma_y$ vs drift is minimal at the beam height (y = 0, beam tracks with
    dip ~ 0), so the drift dependence is mixed with the dip angle.
- **Inner $p_0$ depends on the run type:** FTOF 0.76-0.86, HTOF calib 1.36.
  Inner $\sigma_\mathrm{row}$ is worst at drift ~300 mm (beam height), which points to
  occupancy or beam tracks. The outer layers agree between the run types.

Outer layers, large α: residuals per bin. Above |tan α| ~ 1.1 the
distributions are broad and flat, so these bins are excluded from the fit.

![](images/tpc-resolution/b0-slices-outer-large-alpha.png)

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
\sigma_\mathrm{row}^2 = s_0^2 + \frac{h^2 \tan^2\alpha}{12\, p_5}
```

in |tan α| < 1, with $h$ = pad length fixed.

- $s_0$ is the resolution at α = 0 in that drift bin, i.e. the model's
  $\sqrt{\sigma_0^2 + D_T^2 L/N_\mathrm{eff}}$.
- If the model holds, $s_0$ follows that curve and $p_5$ does not depend on
  the drift length.

Macro: `tpc-calib/resolution/resolution-drift.cc`. Results:

- `result/resolution-drift-b0-all.{pdf,root,txt}`;
- `result/resolution-drift-2451.{pdf,root,txt}`;
- all slice fits in `-slices.pdf`.

### $s_0$ and $p_5$ per drift bin

| drift [mm] | 0-100 | 100-200 | 200-300 | 300-400 | 400-500 | 500-600 |
|---|---|---|---|---|---|---|
| B = 0 outer $s_0$ [mm] | 1.05 | 1.12 | 1.16 | 1.24 | 1.34 | 1.36 |
| B = 0 outer $p_5$ | 1.88 | 2.26 | 2.05 | 2.34 | 2.46 | 2.28 |
| B = 0 inner $s_0$ [mm] | 0.98 | 1.17 | 1.57 | 1.60 | 1.48 | 1.37 |
| B = 0 inner $p_5$ | 0.29 | 0.90 | 0.54 | 0.56 | 0.65 | 0.54 |
| B = 1 outer $s_0$ [mm] | 0.52 | 0.48 | 0.42 | 0.40 | 0.39 | 0.44 |
| B = 1 outer $p_5$ | 6.8 | 8.3 | 8.0 | 8.6 | 7.8 | 6.5 |
| B = 1 inner $s_0$ [mm] | 0.54 | 0.67 | 0.52 | 0.51 | 0.58 | 0.61 |
| B = 1 inner $p_5$ | 7.0 | 9.5 | 9.5 | 10.4 | 8.9 | 10.0 |

Model curve from the global fit, for comparison:

- B = 0 outer ($p_0$ 0.956, $p_2$ 0.430): 1.00 mm at $L$ = 50 mm, 1.39 mm at
  $L$ = 550 mm. This agrees with $s_0$ (1.05 and 1.36).
- B = 0 inner ($p_0$ 1.265, $p_2$ 0.464): 1.29 mm at $L$ = 50 mm, 1.57 mm at
  $L$ = 550 mm. $s_0$ is not monotonic.

### B = 0 (FTOF + HTOF calibration 2594)

| inner | outer |
|---|---|
| ![](images/tpc-resolution/b0-drift-inner-row-tan.png) | ![](images/tpc-resolution/b0-drift-outer-row-tan.png) |
| ![](images/tpc-resolution/b0-drift-inner-y-tan.png) | ![](images/tpc-resolution/b0-drift-outer-y-tan.png) |

| $s_0$ vs drift | $p_5$ vs drift |
|---|---|
| ![](images/tpc-resolution/b0-drift-s0.png) | ![](images/tpc-resolution/b0-drift-p5.png) |

- **Outer:** the model holds.
  - $s_0$ rises smoothly with drift (diffusion) and agrees with
    $\sqrt{p_0^2 + p_2^2 L/100}$.
  - $p_5$ is flat within ~±10% (1.9-2.5).
  - Removing the y dependence through the diffusion term is justified here.
- **Inner:** $s_0$ jumps at drift 200-400 mm (1.57-1.60 mm), the beam height
  ($y \approx 0$).
  - This is not diffusion; it points to occupancy or beam tracks near the beam.
  - $p_5$ is ~0.55, except in the first two bins (few points).
- **$\sigma_y$ vs tan α:** flat (1-1.3 mm) in drift 100-500 mm, and larger at
  drift 0-100 and 500-600 mm.

### B = 1 (run 2451, helix)

| inner | outer |
|---|---|
| ![](images/tpc-resolution/b1-drift-inner-row-tan.png) | ![](images/tpc-resolution/b1-drift-outer-row-tan.png) |
| ![](images/tpc-resolution/b1-drift-inner-y-tan.png) | ![](images/tpc-resolution/b1-drift-outer-y-tan.png) |

| $s_0$ vs drift | $p_5$ vs drift |
|---|---|
| ![](images/tpc-resolution/b1-drift-s0.png) | ![](images/tpc-resolution/b1-drift-p5.png) |

- **$s_0$:** the outer value improves with drift (0.52 -> 0.39 mm), the
  opposite of diffusion. A constant $p_0$ with $p_2 = 0$ is only an average.
- **Saturation:** $\sigma_\mathrm{row}$ saturates above |tan α| ~ 1 (at
  1.0-1.5 mm) only in drift 100-500 mm.
  - In drift 0-100 mm it keeps rising, as at B = 0: ~4 mm in the outer
    layers, 3.6 mm at tan α = 0.85 in the inner layers.
  - In drift 500-600 mm it rises to ~2.3 mm.
  - The helix pull windows are the same for all drift lengths, so the
    saturation is not only a track-finding effect. It may be related to the
    cluster width (electron spread), which changes with drift.
- **$p_5$** (|tan α| < 1) varies between 6.5 and 10.4 with drift. The angular
  term is not drift-independent at B = 1.
- **$\sigma_y$ (outer):** 1.0-1.8 mm at drift 0-100 mm, rising with α;
  best (0.6 mm) at drift 300-400 mm.

## GenFit with the measured B = 1 parameters

Run 2447, KalmanFitterRefTrack 5-20 iterations. Hit errors:

- flat 1 mm;
- the E42 resolution function;
- the E72 B = 1 parameters above (`GENFIT_HITRES_PARAM`).

| | flat 1 mm | E42 | E72 (2451) |
|---|---|---|---|
| fit ok (all tracks) | 84.4% | 83.4% | 83.0% |
| χ²/ndf mean | 1.89 | 2.17 | **3.48** |
| Lambda mass, σ [MeV] | 1115.41, 5.42 | 1115.17, 5.52 | 1115.18, 5.46 |
| Lambda pairs | 61976 | 58749 | 59480 |

![](images/tpc-resolution/genfit-chi2ndf-2447.png)

The smaller E72 B = 1 errors make χ²/ndf worse (peak ~1.8, long tail), and
the Lambda mass resolution does not improve. Possible reasons:

1. The hit covariance is diagonal in x and z: $(\sigma_\mathrm{row}|\cos\theta_\mathrm{pad}|,\ \sigma_y,\ \sigma_\mathrm{row}|\sin\theta_\mathrm{pad}|)$, as in the analyzer.
   - The variance along the row becomes $\sigma_\mathrm{row}^2(\cos^4\theta + \sin^4\theta)$, up to
     a factor 2 too small at 45°.
   - The radial error is ~0 near $\theta_\mathrm{pad}$ = 0° or 90° (no pad-length term).
2. The core ±2 σ Gaussian width ignores the tails.
3. The B = 1 values are biased by the E42-based track finding (below).

## Open issues

- **B = 1 angular term ($p_5$ = 8-16)** would mean 5-30 times more effective
  clusters than at B = 0. The pad length and the ionization statistics do not
  depend on the field. Suspected: the helix track finding, which uses E42
  weights and pull windows 3 and 6. But the saturation at large α is absent
  at drift 0-100 mm (see Drift dependence), so a drift-dependent effect such as
  the cluster width may also contribute. Next checks:
  - cluster size per drift bin;
  - wider pull windows;
  - iterating E72 parameters -> TPCPRM -> tracking.
- **B = 0 inner $p_0$** differs between FTOF and HTOF calibration runs; beam-like
  tracks to be separated (|u0|, |v0| small).
- **$\sigma_y$ vs drift at B = 0** should be done in dip-angle bins.
- **Outer, |tan α| > 0.85:** the tan² model does not describe the steep
  rise.
- **B = 1 cuts:** add `chisqr < 10` and `is_accidental == 0`, as in the
  analyzer calibration histograms.
- **B = 1 α range:** the $\sigma_\mathrm{row}$ vs α figure uses only drift < 300 mm
  (y < 0).
- **GenFit hit covariance:** use the rotated 2×2 form ($\sigma_\mathrm{row}$ along the
  row, pad length$/\sqrt{12}$ radially).
- **Missing HS-off runs** (FTOF 2581 2590 2592, HTOF calibration 2595 2596):
  still on tape. Only 2594 (TPCHit v2) of the HTOF calibration runs is
  included.

## Files

Macros (tpc-calib, not in this repository):

- `tpc-calib/resolution/run-calib.sh`: B = 1, DstTPCHelixCalibration chunks.
- `tpc-calib/resolution/run-calib-b0.sh`: B = 0, DstTPCTracking, conf with
  `HSFLDHALL 0`.
- `tpc-calib/resolution/resolution-fill.cc` and `resolution-fill-b0.cc`:
  residual histograms.
- `tpc-calib/resolution/resolution-fit.cc`:
  - arguments `in, out, label, B, TANMAX`;
  - core Gaussian per bin and model fits;
  - summary pages plus all slice fits;
  - TPCPRM lines in `.txt`.

Results (`tpc-calib/resolution/result/`, each `.pdf`, `.root`, `.txt`):

- `resolution-2451`: B = 1;
- `resolution-b0-{ftof,htof,all}-signed`: B = 0, signed tan α;
- `resolution-b0-{ftof,htof,all}`: B = 0, |tan α|; superseded, since the
  residual range of ±5 mm biased σ > 2 mm.

GenFit: `tpc-calib/genfit/result/e72res-2447` and `vertex-2447-e72res`.
