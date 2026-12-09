# TPC hit resolution

Measured hit resolution of the HypTPC in E72 (JPARC 2025 Nov), compared with
the E42 parameters used before. The E72 values are now in all 14 run-range
TPCPRM files (`TPCParam_e72_run0<range>`, type-4 lines), so both the TPC
tracking (hit weights, pull windows) and GenFit (hit errors) use them.
Runs used (all JPARC 2025 Nov):

| measurement | B | runs | events |
|---|---|---|---|
| **B = 1 final (TPCPRM values)** | 1 T | I5 set B: **2451 2460 2462 2465 2466** (100 x 5000 events each) | 2.5M |
| B = 1 dip-angle cuts, per drift bin | 1 T | same set B | 2.5M |
| B = 1 self-consistency rerun | 1 T | same set B | 2.5M |
| B = 1 first measurement (map `e72_0`) | 1 T | 2451 | 1M |
| TPCPOS `e72_p2a` (used for the B = 1 sample) | 1 T | iteration 1 on set A (2447 2449 2450 2452 2453 2454 2456 2457 2458 2459), iteration 2 on set B; validated on set A | 2.5M per set |
| TPCPRM y offsets (used for the B = 1 sample) | 1 T | derived on set A, validated on set B | 2.5M |
| **B = 0 final (TPCPRM values)** | 0 | FTOF **2581 2585 2587 2589 2590 2592** + HTOF calib **2594 2595 2596** | 4.35M |
| B = 0 slope cuts, per drift bin | 0 | same 9 runs | 4.35M |
| GenFit tests | 1 T | 2447 | 1.0M |

- I5: 735 MeV/c, LH2. Set A and set B are disjoint. The B = 1 resolution is
  measured on set B, which also entered the second iteration of the TPCPOS map
  (the y offsets come from set A only).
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

- Conf `analyzer_e72_calib_2447_2468_p2ay1.conf` (TPCPOS `e72_p2a`, TPCPRM
  with the y offsets), TPCHit v3.
- I5 set B: runs 2451 2460 2462 2465 2466, 100 chunks x 5000 events per run =
  2.5M events, 17.4M hits.
- Track cuts: `is_fitted_ex == 1` (exclusive fit done: >= 10 hits, fitted,
  calculated), `is_beam != 1`, `nhtrack >= 15`, `|mom0| >= 0.2 GeV/c`.
  No cut on `chisqr` or `is_accidental`.
- α: pad theta of the cluster centre row
  (`tpc::GetTheta(layer, center_row)`) against the helix radius vector from
  $(c_x, c_y)$ to the hit, in the local frame $(-x,\ z - z_\mathrm{target})$. Same definition
  as `CalcResolution`. Signed.
- Row residual: residual vector projected on $(\cos\theta, 0, -\sin\theta)$,
  $\theta$ = hit angle.
- The helix track finding and fit of this sample used the **E42 TPCPRM
  resolution**:
  - hit weights from the E42 resolution;
  - pull window 6;
  - veto of hits with $\sqrt{\mathrm{pull}_t^2 + \mathrm{pull}_y^2} > 3$;
  - x-z residual windows 5 mm (under the target) and 10 mm.

  A rerun with the E72 values in the tracking is described in
  [Self-consistency](#self-consistency-e72-values-in-the-tracking).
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

    # E72, now in all 14 TPCPRM files
    0  0  4  1.2550 0  0.4951 100  9.0  0.4900  1.0738 0.1696 100
    0  1  4  0.9507 0  0.4365 100 12.5  1.6911  0.9348 0.0000 100
    1  0  4  0.5392 0  0.0000 100  9.0  8.3613  0.7049 0.0000 100
    1  1  4  0.4319 0  0.0000 100 12.5  7.1064  0.5911 0.1039 100
    # E42 (before; kept in tpcprm-pre-y1-backup/)
    0  0  4  0.7503 0  0.3556 100  9.0  1.6908  1.0 0  1
    0  1  4  0.3871 0  0.3556 100 12.5  3.6502  1.0 0  1
    1  0  4  0.7503 0  0.0953 100  9.0  1.6908  1.0 0  1
    1  1  4  0.3871 0  0.0953 100 12.5  3.6502  1.0 0  1

- B = 1: I5 set B with TPCPOS `e72_p2a` + y offsets, $p_5$ from the |tan α| fit.
  A fit on signed tan α gives $p_5$ = 8.57 / 7.44 (inner / outer); $p_0$, $p_6$, $p_7$
  are the same.
- B = 0: FTOF (6 runs) + HTOF calib 2594-2596.

| | $p_0$ | $p_2$ | $p_5$ | $p_6$ | $p_7$ |
|---|---|---|---|---|---|
| E42 B = 0, inner / outer | 0.750 / 0.387 | 0.356 | 1.69 / 3.65 | 1 | 0 |
| E42 B = 1, inner / outer | 0.750 / 0.387 | 0.095 | 1.69 / 3.65 | 1 | 0 |
| **E72 B = 1 (I5 set B), inner** | **0.539** | ~0 | **8.36** | **0.705** | 0 |
| **E72 B = 1 (I5 set B), outer** | **0.432** | ~0 | **7.11** | **0.591** | **0.104** |
| E72 B = 1 (2451, e72_0, 1M ev), inner | 0.538 | ~0 | 16.3 | 0.693 | 0.025 |
| E72 B = 1 (2451, e72_0, 1M ev), outer | 0.426 | ~0 | 8.62 | 0.593 | 0.108 |
| E72 B = 0 FTOF, inner | 1.096 | 0.330 | 0.57 | 0.864 | 0 |
| E72 B = 0 FTOF, outer | 0.901 | 0.363 | 1.41 | 0.706 | 0.101 |
| E72 B = 0 HTOF calib, inner | 1.285 | 0.538 | 0.50 | 1.126 | 0.226 |
| E72 B = 0 HTOF calib, outer | 0.961 | 0.457 | 1.82 | 1.026 | 0 |
| **E72 B = 0 all, inner** | **1.255** | **0.495** | **0.49** | **1.074** | **0.170** |
| **E72 B = 0 all, outer** | **0.951** | **0.437** | **1.69** | **0.935** | 0 |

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

### B = 1 (I5 set B: runs 2451 2460 2462 2465 2466, helix)

Points in all figures:

- blue: inclusive σ;
- green: exclusive σ;
- black: $\sqrt{\sigma_\mathrm{in}\,\sigma_\mathrm{ex}}$;
- red line: E72 fit;
- grey dashed line: E42.

$r\phi$ vs angle is shown as $\sigma^2_{r\phi}$, against tan α and against
sgn(α) tan² α (the model is a straight V in the second variable). Points with a
relative error > 30% are not drawn.

| inner | outer |
|---|---|
| ![](images/tpc-resolution/b1-inner-row-tan.png) | ![](images/tpc-resolution/b1-outer-row-tan.png) |
| ![](images/tpc-resolution/b1-inner-row-t2.png) | ![](images/tpc-resolution/b1-outer-row-t2.png) |
| ![](images/tpc-resolution/b1-inner-y-tan.png) | ![](images/tpc-resolution/b1-outer-y-tan.png) |
| ![](images/tpc-resolution/b1-inner-row-drift.png) | ![](images/tpc-resolution/b1-outer-row-drift.png) |
| ![](images/tpc-resolution/b1-inner-y-drift.png) | ![](images/tpc-resolution/b1-outer-y-drift.png) |
| ![](images/tpc-resolution/b1-inner-row-size.png) | ![](images/tpc-resolution/b1-outer-row-size.png) |
| ![](images/tpc-resolution/b1-inner-row-mom.png) | ![](images/tpc-resolution/b1-outer-row-mom.png) |

- **$r\phi$ resolution at α = 0** is 0.43 mm (outer) and 0.54 mm (inner).
  E42: 0.387 / 0.750.
- **Angle:** much weaker angular dependence than E42.
  - Inner: symmetric in α and close to the straight V in sgn(α) tan² α.
  - Outer: asymmetric. For α < 0, $\sigma^2_{r\phi}$ lies above the V and bends upward
    (1.9 mm² at tan α = -1); for α > 0 it falls below the V above
    tan² α ~ 0.5 (1.0 mm² at +1). $\sigma_y$ is also larger for α < 0
    (0.95 mm at tan α = -1, 0.6 mm for α > 0).
  - The model has no sign of α, so the asymmetry cannot go into TPCPRM. The
    structure at large α is reproduced between the two independent run sets
    (A and B; 0.1-0.2 mm², 5-8 times the statistical error), so it is
    systematic (mixture of track populations, cluster-size transitions) and
    more statistics will not remove it.
- **Drift:** no diffusion trend ($p_2$ ~ 0). There is a wavy structure with a
  minimum at 275-375 mm; the resolution degrades above 420 mm (y > +120 mm).
  Outer $r\phi$: 0.55 mm at 75 mm, 0.40 mm at 300-500 mm.
- **y resolution:** 0.6-0.7 mm at |tan α| < 0.1 (E42 1 mm); about 1 mm at
  drift < 100 mm.
- **Cluster size:** size 2 is best ($r\phi$ ~0.3 mm), size 1 gives 0.65-0.7 mm,
  size 3 0.3 (outer) / 0.7 (inner) mm, size ≥ 4 1.5-3 mm.
- **Momentum:** best resolution at |p| 0.4-0.5 GeV/c (0.35 mm outer).

Example of the per-bin core Gaussian fits (inclusive blue with red fit,
exclusive green with magenta dashed fit). All bins are in the PDF.

![](images/tpc-resolution/b1-slices-example.png)

### B = 1 dip-angle cut (I5 set B: runs 2451 2460 2462 2465 2466)

Small dip angle $|\tan\lambda| = |p_y|/p_T$ (from `mom0`) gives a better $r\phi$
resolution: with a large dip, the y error leaks into the $r\phi$ residual.

| cut | inner $p_0$ | outer $p_0$ | inner $p_6$ | outer $p_6$ | inner / outer $p_5$ |
|---|---|---|---|---|---|
| none (TPCPRM) | 0.539 | 0.432 | 0.705 | 0.591 | 8.36 / 7.11 |
| \|tan λ\| < 0.1 | 0.529 | 0.445 | 0.599 | 0.505 | 7.56 / 5.78 |
| \|tan λ\| < 0.05 | 0.430 | 0.344 | 0.402 | 0.384 | 9.41 / 9.31 |

With |tan λ| < 0.05 the outer $r\phi$ resolution (0.344 mm) is below E42 (0.387).
The TPCPRM keeps the values without a cut, which describe the average hit.

### B = 0 (FTOF runs 2581 2585 2587 2589 2590 2592 + HTOF calib runs 2594 2595 2596, straight lines)

| inner | outer |
|---|---|
| ![](images/tpc-resolution/b0-inner-row-tan.png) | ![](images/tpc-resolution/b0-outer-row-tan.png) |
| ![](images/tpc-resolution/b0-inner-row-t2.png) | ![](images/tpc-resolution/b0-outer-row-t2.png) |
| ![](images/tpc-resolution/b0-inner-y-tan.png) | ![](images/tpc-resolution/b0-outer-y-tan.png) |
| ![](images/tpc-resolution/b0-inner-row-drift.png) | ![](images/tpc-resolution/b0-outer-row-drift.png) |
| ![](images/tpc-resolution/b0-inner-y-drift.png) | ![](images/tpc-resolution/b0-outer-y-drift.png) |
| ![](images/tpc-resolution/b0-inner-row-size.png) | ![](images/tpc-resolution/b0-outer-row-size.png) |
| ![](images/tpc-resolution/b0-inner-y-dip.png) | ![](images/tpc-resolution/b0-outer-y-dip.png) |

Same point and line convention as B = 1 (E42 B = 0 line in grey).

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

Outer layers, residuals per bin at large α (|tan α| 0.8-1.7); the fit uses
|tan α| < 1.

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
\sigma_{r\phi}^2 = s_0^2 + \frac{h^2 \tan^2\alpha}{12\, p_5}
```

in |tan α| < 1, with $h$ = pad length fixed.

- $s_0$ is the resolution at α = 0 in that drift bin, i.e. the model's
  $\sqrt{\sigma_0^2 + D_T^2 L/N_\mathrm{eff}}$.
- If the model holds, $s_0$ follows that curve and $p_5$ does not depend on
  the drift length.

Macro: `tpc-calib/resolution/resolution-drift.cc`. Results:

- `result/resolution-drift-b0-all.{pdf,root,txt}` (B = 0, 9 runs);
- `result/iter-ab/resolution-drift-I5-p2ay1-B.{pdf,root,txt}` (B = 1, I5 set B: runs 2451 2460 2462 2465 2466);
- all slice fits in `-slices.pdf`.

### $s_0$ and $p_5$ per drift bin

| drift [mm] | 0-100 | 100-200 | 200-300 | 300-400 | 400-500 | 500-600 |
|---|---|---|---|---|---|---|
| B = 0 outer $s_0$ [mm] | 1.04 | 1.11 | 1.16 | 1.24 | 1.34 | 1.37 |
| B = 0 outer $p_5$ | 1.55 | 2.09 | 1.98 | 2.31 | 2.25 | 2.18 |
| B = 0 inner $s_0$ [mm] | 1.00 | 1.16 | 1.58 | 1.60 | 1.52 | 1.47 |
| B = 0 inner $p_5$ | 0.60 | 0.80 | 0.51 | 0.55 | 0.67 | 0.65 |
| B = 1 outer $s_0$ [mm] | 0.51 | 0.48 | 0.43 | 0.40 | 0.40 | 0.44 |
| B = 1 outer $p_5$ | 6.3 | 8.0 | 7.9 | 8.4 | 7.7 | 6.2 |
| B = 1 inner $s_0$ [mm] | 0.54 | 0.63 | 0.53 | 0.52 | 0.58 | 0.63 |
| B = 1 inner $p_5$ | 9.3 | 7.8 | 9.7 | 10.5 | 8.3 | 9.6 |

Model curve from the global fit, for comparison:

- B = 0 outer ($p_0$ 0.951, $p_2$ 0.437): 1.00 mm at $L$ = 50 mm, 1.40 mm at
  $L$ = 550 mm. This agrees with $s_0$ (1.04 and 1.37).
- B = 0 inner ($p_0$ 1.255, $p_2$ 0.495): 1.30 mm at $L$ = 50 mm, 1.71 mm at
  $L$ = 550 mm. $s_0$ is not monotonic.

### B = 0 (FTOF runs 2581 2585 2587 2589 2590 2592 + HTOF calib runs 2594 2595 2596)

| inner | outer |
|---|---|
| ![](images/tpc-resolution/b0-drift-inner-row-tan.png) | ![](images/tpc-resolution/b0-drift-outer-row-tan.png) |
| ![](images/tpc-resolution/b0-drift-inner-y-tan.png) | ![](images/tpc-resolution/b0-drift-outer-y-tan.png) |

| $s_0$ vs drift | $p_5$ vs drift |
|---|---|
| ![](images/tpc-resolution/b0-drift-s0.png) | ![](images/tpc-resolution/b0-drift-p5.png) |

### B = 1 (I5 set B: runs 2451 2460 2462 2465 2466, helix)

| inner | outer |
|---|---|
| ![](images/tpc-resolution/b1-drift-inner-row-tan.png) | ![](images/tpc-resolution/b1-drift-outer-row-tan.png) |
| ![](images/tpc-resolution/b1-drift-inner-y-tan.png) | ![](images/tpc-resolution/b1-drift-outer-y-tan.png) |

| $s_0$ vs drift | $p_5$ vs drift |
|---|---|
| ![](images/tpc-resolution/b1-drift-s0.png) | ![](images/tpc-resolution/b1-drift-p5.png) |

- **$s_0$:** the outer value improves with drift (0.51 -> 0.40 mm up to
  500 mm), the opposite of diffusion. A constant $p_0$ with $p_2 = 0$ is only an
  average.
- **$p_5$** (|tan α| < 1) varies between 6.2 and 10.5 with drift; it is lowest
  at both ends of the drift volume. The angular term is not drift-independent
  at B = 1.
- **$\sigma_y$ (outer):** largest at drift 0-100 mm and rising with α; best
  (~0.6 mm) at drift 300-400 mm.

## Self-consistency: E72 values in the tracking

The B = 1 sample above (I5 set B: runs 2451 2460 2462 2465 2466) was tracked with the E42 resolution (weights, pull
window 6). The same set B was rerun with the E72 lines in TPCPRM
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
by the input, so iterating would keep shrinking it. The TPCPRM keeps the
values measured with the E42 tracking (first column).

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

![](images/tpc-resolution/genfit-chi2ndf-2447.png)

The smaller E72 B = 1 errors make χ²/ndf worse (peak ~1.8, long tail), and
the Lambda mass resolution does not improve. Possible reasons:

1. The hit covariance is diagonal in x and z: $(\sigma_{r\phi}|\cos\theta_\mathrm{pad}|,\ \sigma_y,\ \sigma_{r\phi}|\sin\theta_\mathrm{pad}|)$, as in the analyzer.
   - The variance along the row becomes $\sigma_{r\phi}^2(\cos^4\theta + \sin^4\theta)$, up to
     a factor 2 too small at 45°.
   - The radial error is ~0 near $\theta_\mathrm{pad}$ = 0° or 90° (no pad-length term).
2. The core ±2 σ Gaussian width ignores the tails.
3. The B = 1 values are pulled by the track finding (see Self-consistency).

**Rerun with the new parameters (running).** Run 2447 helix DST remade with
`analyzer_e72_calib_2447_2468_p2ay1.conf` (TPCPOS `e72_p2a`, TPCPRM y offsets
and E72 resolution lines), then GenFit with the hit errors from that TPCPRM.
Script `tpc-calib/genfit/newpar-2447.sh`, result `genfit/result/newpar-2447`.

## Open issues

- **B = 1 vs B = 0 angular term:** $p_5$ = 7-8 at B = 1 means 4-17 times more
  effective clusters than at B = 0, although the pad length and the ionization
  statistics do not depend on the field. Part of it is the track finding
  (pull windows, see Self-consistency); the drift dependence of $p_5$ points
  also to the cluster width.
- **α sign:** the outer B = 1 resolution depends on the sign of α; the model
  cannot describe it.
- **Large α:** both B = 0 and B = 1 outer rise faster than tan² α above
  |tan α| ~ 0.8 for α < 0.
- **B = 1 cuts:** add `chisqr < 10` and `is_accidental == 0`, as in the
  analyzer calibration histograms.
- **B = 1 α range:** the $\sigma_{r\phi}$ vs α figures use only drift < 300 mm
  (y < 0).
- **GenFit hit covariance:** use the rotated 2×2 form ($\sigma_{r\phi}$ along the
  row, pad length$/\sqrt{12}$ radially).

## Files

Macros (tpc-calib, not in this repository):

- `tpc-calib/resolution/run-calib.sh`: B = 1, DstTPCHelixCalibration chunks
  (first measurement, run 2451).
- `tpc-calib/pad-offset/iter-ab.sh`, `iter-loop.sh`, `y-iter.sh`: I5 set A/B
  DSTs with the position maps (B = 1 sample).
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
- `tpc-calib/resolution/resolution-drift.cc`: fits per drift bin.

Results (`tpc-calib/resolution/result/`, each `.pdf`, `.root`, `.txt`):

- `iter-ab/resolution-I5-p2ay1-B-signed-e42`: B = 1, final
  (= `tpc-res/result/tpc-resolution-b1.pdf` in the repository);
- `iter-ab/resolution-I5-p2ay1-B-all-e42`: B = 1, |tan α| fit (TPCPRM values);
- `iter-ab/resolution-I5-p2ay1-B-dip{10,05}-e42`: B = 1 dip cuts;
- `iter-ab/resolution-drift-I5-p2ay1-B`: B = 1 per drift bin;
- `resolution-b0-all-signed-e42`: B = 0, final
  (= `tpc-res/result/tpc-resolution-b0.pdf`);
- `resolution-b0-all-{v05,uv,nb}-signed-e42`: B = 0 slope cuts;
- `resolution-2451`: first B = 1 measurement (run 2451, `e72_0`);
- `resolution-b0-{ftof,htof,all}-signed`: B = 0 per sample.

GenFit: `tpc-calib/genfit/result/e72res-2447` and `vertex-2447-e72res`.
