# TPC hit resolution

Hit resolution of the HypTPC in E72 (JPARC 2025 Nov). The values below are the type-4 lines in all 14
run-range TPCPRM files (`TPCParam_e72_run0<range>`), used by the TPC tracking (hit weights, pull windows)
and by GenFit (hit errors).

## Data

| | runs | events |
|---|---|---|
| B = 1 | 2447 2449 2450 2451 2452 2453 2454 2456 2457 2458 2459 2460 2462 2463 2465 2466 2468 (all E72Physics runs of 2447-2468; 735 MeV/c K⁻, LH2) | 8.03M |
| B = 0 (HS off) | FTOF 2581 2585 2587 2589 2590 2592, HTOF calib 2594 2595 2596 | 4.35M |

- B = 1: `DstTPCHelixCalibration`, conf `analyzer_e72_calib_2447_2468.conf` (TPCPOS `e72_1`, TPCPRM y offsets), TPCHit v3.
  Tracks with the exclusive fit done, not beam, ≥ 15 hits, |p| ≥ 0.2 GeV/c.
- B = 0: `DstTPCTracking` (`Exclusive 1`), conf `analyzer_e72_calib_2580_2596.conf` with `HSFLDHALL 0`. Tracks with ≥ 15 hits.

## Resolution function

As in the analyzer (`TPCLocalTrackHelix::CalcResolution`, `TPCLocalTrack`):

```math
\sigma_{r\phi}^2 = p_0^2 + \frac{p_2^2\, L}{p_3\, e^{-p_1 L}} + \frac{(p_4 \tan\alpha)^2}{12\, p_5},
\qquad
\sigma_y^2 = p_6^2 + \frac{p_7^2\, L}{p_8\, e^{-p_1 L}}
```

- $L = y + 300$ mm: drift length. α: angle between the track and the pad in the x-z plane (α = 0: the track crosses the pad row perpendicularly).
- $p_0$, $p_6$: constant terms; $p_2$, $p_7$: diffusion; $p_5$: angular term ($p_4$ = pad length 9 / 12.5 mm fixed, a smaller $p_5$ means a stronger angular dependence).
- Fixed: $p_1 = 0$ (no attachment, see below), $p_3 = p_8 = 100$.
- Inner = layers 0-9, outer = layers 10-31.

## Method

- Per hit, residuals along the pad row and in y: inclusive (track fitted with the hit) and exclusive (refitted without it).
  The resolution is $\sigma = \sqrt{\sigma_\mathrm{in}\,\sigma_\mathrm{ex}}$; $\sigma_\mathrm{in}$, $\sigma_\mathrm{ex}$ are core Gaussian widths (mean ± 2σ) per bin.
- Row residual: the hit shift along the pad row.
  - B = 1: `residual_phi` × (1 + tan² α). `residual_phi` is the projection of the distance to the closest helix point, which equals shift × cos² α.
  - B = 0: `residual_horizontal` is already the shift along the row (`TPCLocalTrack`, `ResidualVectRow`: track crossing on the line through the hit along the row).
- Fits:
  1. $\sigma_{r\phi}$ vs drift (|tan α| < 0.1) → $p_0$, $p_2$.
  2. $\sigma^2_{r\phi}$ vs tan α (drift < 300 mm, |tan α| < 1, 2 % relative error floor) → $p_5$.
  3. $\sigma_y$ vs drift → $p_6$, $p_7$.

## Parameters

`B InOrOut ATY p0 p1 p2 p3 p4 p5 p6 p7 p8`

    1  0  4  0.5031 0  0.0000 100  9.0  3.2828  0.6729 0.0000 100
    1  1  4  0.4233 0  0.0000 100 12.5  3.7283  0.5651 0.0975 100
    0  0  4  1.2550 0  0.4951 100  9.0  0.4900  1.0738 0.1696 100
    0  1  4  0.9507 0  0.4365 100 12.5  1.6911  0.9348 0.0000 100

| | $p_0$ [mm] | $p_2$ | $p_5$ | $p_6$ [mm] | $p_7$ |
|---|---|---|---|---|---|
| B = 1 inner | 0.503 | 0 | 3.28 | 0.673 | 0 |
| B = 1 outer | 0.423 | 0 | 3.73 | 0.565 | 0.098 |
| B = 0 inner | 1.255 | 0.495 | 0.50 | 1.074 | 0.170 |
| B = 0 outer | 0.951 | 0.437 | 1.70 | 0.935 | 0 |

B = 0 refit with the same tan α fit as B = 1 (signed, 2 % error floor): $p_5$ 0.501 / 1.696, TPCPRM has 0.490 / 1.691 (fit without the floor); the other parameters are the same.

## Figures

Points: inclusive σ (blue open circles), exclusive σ (green open squares), $\sqrt{\sigma_\mathrm{in}\sigma_\mathrm{ex}}$ (black).
Red line: the model, solid in the fit range, dashed outside. Points with a relative error > 30 % are not drawn.
All figures as PDF: `tpc-res/result/tpc-resolution-b{1,0}.pdf` in the repository.

### B = 1

| inner layers (0-9) | outer layers (10-31) |
|---|---|
| ![](images/tpc-resolution/b1-inner-row-tan.png) | ![](images/tpc-resolution/b1-outer-row-tan.png) |
| ![](images/tpc-resolution/b1-inner-row-t2.png) | ![](images/tpc-resolution/b1-outer-row-t2.png) |
| ![](images/tpc-resolution/b1-inner-y-tan.png) | ![](images/tpc-resolution/b1-outer-y-tan.png) |
| ![](images/tpc-resolution/b1-inner-row-drift.png) | ![](images/tpc-resolution/b1-outer-row-drift.png) |
| ![](images/tpc-resolution/b1-inner-y-drift.png) | ![](images/tpc-resolution/b1-outer-y-drift.png) |
| ![](images/tpc-resolution/b1-inner-row-size.png) | ![](images/tpc-resolution/b1-outer-row-size.png) |
| ![](images/tpc-resolution/b1-inner-y-size.png) | ![](images/tpc-resolution/b1-outer-y-size.png) |
| ![](images/tpc-resolution/b1-inner-row-mom.png) | ![](images/tpc-resolution/b1-outer-row-mom.png) |

Example bin (outer, 0 < tan α < 0.1, drift < 300 mm), core Gaussian fits dashed:

![](images/tpc-resolution/b1-example-bin.png)

- $r\phi$ at α = 0: 0.50 mm (inner), 0.42 mm (outer). No diffusion trend ($p_2$ = 0).
- Above |tan α| ~ 1 the points rise above the model. The outer layers are larger at α < 0 than at α > 0; the model has no sign of α.
- $\sigma_y$: 0.57-0.69 mm at α ~ 0, about 1 mm at drift < 100 mm.
- Cluster size 2 is best; size ≥ 4 is 1.5-3 mm.

### B = 0

| inner layers (0-9) | outer layers (10-31) |
|---|---|
| ![](images/tpc-resolution/b0-inner-row-tan.png) | ![](images/tpc-resolution/b0-outer-row-tan.png) |
| ![](images/tpc-resolution/b0-inner-row-t2.png) | ![](images/tpc-resolution/b0-outer-row-t2.png) |
| ![](images/tpc-resolution/b0-inner-y-tan.png) | ![](images/tpc-resolution/b0-outer-y-tan.png) |
| ![](images/tpc-resolution/b0-inner-row-drift.png) | ![](images/tpc-resolution/b0-outer-row-drift.png) |
| ![](images/tpc-resolution/b0-inner-y-drift.png) | ![](images/tpc-resolution/b0-outer-y-drift.png) |
| ![](images/tpc-resolution/b0-inner-row-size.png) | ![](images/tpc-resolution/b0-outer-row-size.png) |
| ![](images/tpc-resolution/b0-inner-y-size.png) | ![](images/tpc-resolution/b0-outer-y-size.png) |
| ![](images/tpc-resolution/b0-inner-row-dip.png) | ![](images/tpc-resolution/b0-outer-row-dip.png) |
| ![](images/tpc-resolution/b0-inner-y-dip.png) | ![](images/tpc-resolution/b0-outer-y-dip.png) |

## Drift dependence

The model assumes the angular term is the same at every drift length. Check: $\sigma^2_{r\phi} = s_0^2 + h^2\tan^2\alpha/(12 p_5)$
fitted in six drift intervals (|tan α| < 1, 2 % error floor).

| drift [mm] | 0-100 | 100-200 | 200-300 | 300-400 | 400-500 | 500-600 |
|---|---|---|---|---|---|---|
| B = 1 inner $s_0$ [mm] | 0.51 | 0.57 | 0.46 | 0.45 | 0.52 | 0.56 |
| B = 1 inner $p_5$ | 4.24 | 2.59 | 3.46 | 3.74 | 2.86 | 3.12 |
| B = 1 outer $s_0$ [mm] | 0.45 | 0.42 | 0.38 | 0.36 | 0.35 | 0.38 |
| B = 1 outer $p_5$ | 3.29 | 3.52 | 3.81 | 4.21 | 3.94 | 3.24 |
| B = 0 inner $s_0$ [mm] | 0.97 | 1.10 | 1.59 | 1.61 | 1.49 | 1.40 |
| B = 0 inner $p_5$ | 0.56 | 0.79 | 0.51 | 0.53 | 0.67 | 0.66 |
| B = 0 outer $s_0$ [mm] | 1.02 | 1.14 | 1.14 | 1.22 | 1.37 | 1.37 |
| B = 0 outer $p_5$ | 1.52 | 2.13 | 1.75 | 2.08 | 2.38 | 1.98 |

- B = 1: $p_5$ varies by about ±20 % without a clear trend; the global values (3.28 / 3.73) are inside this range.
  Outer $s_0$ improves with drift (0.45 → 0.35 mm), so the constant $p_0$ is an average.
- B = 0: outer $s_0$ follows the diffusion model; inner $s_0$ is not monotonic.

### B = 1

| inner layers (0-9) | outer layers (10-31) |
|---|---|
| ![](images/tpc-resolution/b1-drift-inner-row-tan.png) | ![](images/tpc-resolution/b1-drift-outer-row-tan.png) |
| ![](images/tpc-resolution/b1-drift-inner-y-tan.png) | ![](images/tpc-resolution/b1-drift-outer-y-tan.png) |
| ![](images/tpc-resolution/b1-drift-s0.png) | ![](images/tpc-resolution/b1-drift-p5.png) |

### B = 0

| inner layers (0-9) | outer layers (10-31) |
|---|---|
| ![](images/tpc-resolution/b0-drift-inner-row-tan.png) | ![](images/tpc-resolution/b0-drift-outer-row-tan.png) |
| ![](images/tpc-resolution/b0-drift-inner-y-tan.png) | ![](images/tpc-resolution/b0-drift-outer-y-tan.png) |
| ![](images/tpc-resolution/b0-drift-s0.png) | ![](images/tpc-resolution/b0-drift-p5.png) |

## Attachment ($p_1 = 0$)

Cluster charge per track length in the pad vs drift, π⁻ at B = 1 (run 2451, Landau MPV per 50 mm);
right: divided by the truncated-mean dE/dx of the same track.

| cluster dE / track length | divided by the track dE/dx |
|---|---|
| ![](images/tpc-resolution/b1-attachment-de-drift.png) | ![](images/tpc-resolution/b1-attachment-ratio-drift.png) |

The ratio is flat within ~3 % in 125-425 mm and drops only at the edges of the drift volume:
$A \lesssim 1\times10^{-4}$ /mm, negligible for the resolution. A free $p_1$ in the B = 0 fit is negative and 97 % correlated with $p_2$.

## Open issues

- B = 0 $p_5$ (0.5 / 1.7) is much smaller than B = 1 (3.3 / 3.7): a stronger angular term without field.
- The outer B = 1 resolution depends on the sign of α; the model cannot describe it.
- Above |tan α| ~ 1 the model underestimates the error.

## Files

`tpc-calib/resolution/` (not in this repository):

- `resolution-fill.cc` (B = 1, `ROW = 1`: along-row shift), `resolution-fill-b0.cc`: residual histograms.
- `resolution-fit.cc`: core Gaussian per bin, model fits, TPCPRM lines (`.txt`), all slice fits.
- `resolution-drift.cc`: fits per drift interval.
- `resolution-paper.cc`: the figures of this page.
- `attachment.cc`: attachment check.

Results in `result/`:

- B = 1: `iter-ab/resolution-I5-final17-row-signed-e42`, `iter-ab/resolution-drift-I5-final17-row-signed-sys2`;
- B = 0: `resolution-b0-all-signed-sys2`, `resolution-drift-b0-all-sys2`;
- figures: `paper/resolution-b{1,0}`;
- attachment: `attachment-2451`.

Earlier studies (first measurement, `residual_phi` values, dip and slope cuts, self-consistency, GenFit tests) are in the git history of this page.
