# Helix tracking CPU

Speed-up of `DstTPCK18HelixTracking` (TPC helix track search and fit).
The changes are in a study build so far, not yet in the analyzer.

## Result

Run 2682, events 1000–1039. CPU time per event, without the ~3 s startup:

| step | change | s / event | output |
|---|---|---|---|
| 0 | current analyzer | 0.44 | — |
| 1 | `EvalTheta`: Newton instead of grid scan + Brent | 0.36 | ~5 % of tracks shift by 1–3 % |
| 2 | Hough line: vote into an array | 0.31 | identical |
| 3 | Hough circle: cheaper angle wrap, no per-vote check | 0.27 | identical |
| 4 | Analytic χ² gradient for MIGRAD + Gauss-Newton start steps | **0.06** | equivalent or better χ² |

Overall about **7×** faster.

## Where the time went

Profile of the current analyzer (callgrind, 40 events):

- `EvalTheta`: 68 %.
- Hough transforms: ~10 %.
- Most of the rest: MIGRAD numerical derivatives.

`EvalTheta` finds the closest point on the helix to each hit. The fit calls it
for every hit, every time MIGRAD evaluates χ².

## Changes

### 1. `EvalTheta` (`TPCLocalTrackHelix.cc`)

Before: each call scanned 64 grid points and then ran a Brent minimization.
Each grid point used `TMath::Power(x, 2.)` (slow `pow`).

The search window is narrow (±5 mm of arc), so the distance² is nearly a
parabola in θ. Now:

- `x*x` replaces `TMath::Power(x, 2.)`.
- Newton's method starts at the window center, using the analytic first and
  second derivatives in θ.
- The window edges bracket the steps. If the minimum lies outside the window,
  the edge is returned (as before).
- The old method is still used if the window is ≥ 0.5 rad, if convexity is
  not guaranteed, or if Newton does not converge.

### 2. Hough line XZ / YZ / YX (`HoughTransform.cc`)

`TH2D::Fill`, `Reset` and `GetMaximumBin` touched the whole 362×722 histogram
on every call. Now votes go straight into the array and only touched bins are
cleared. The maximum is tracked while voting, with the same tie rule as
`GetMaximumBin`. cos and sin of the θ bins are precomputed.

The circle and Y Hough already worked this way.

### 3. Hough circle (`HoughTransform.cc`)

- The center angle is wrapped with `std::remainder` instead of
  `atan2(sin, cos)`.
- The per-vote radius check is removed. It holds by construction and never
  fired in 400 events.

### 4. Analytic gradient (`TPCLocalTrackHelix.cc`, `HelixFit` and `HelixFitInvertCharge`)

Without a gradient, MIGRAD estimates it numerically: 2×5 extra χ² calls per
derivative step.

**χ² gradient.** For each hit, the residual is r = hit − helix(θ\*), where θ\*
is the closest point. θ\* moves with the helix parameters. Since ∂(distance²)/∂θ
= 0 at θ\*, the implicit function theorem gives dθ\*/dp. Then dχ²/dp follows in
closed form. If θ\* sits on a window edge, it follows the edge.

Check against finite differences: median relative difference 7×10⁻⁵. Large
differences appear only where χ² is not smooth: hits at window edges, 3-hit
tracks, r ≈ 1.5 mm.

**Start steps.** With a user gradient, TMinuit does not estimate second
derivatives. Its starting metric then comes from the fixed `FitStep`, and
MIGRAD stops too early. For the same tracks in 400 events, χ² went up for 1265
tracks and down for 191. `SET STRategy 1` fixes this but is slower than the
numerical gradient.

Fix:

- Use the same per-hit derivatives to form the Gauss-Newton diagonal H_kk.
- Start each parameter with step √(2·UP/H_kk), the expected parameter error.
- MIGRAD tolerance 0.1 → 0.01.

`TestInvertCharge` is kept. `HelixFitwVertex` uses a different χ² and is
unchanged.

## Validation

**Steps 1–3, full run 2682 (1 M events)**, against the current binary with
the same conf:

| | current | steps 1–3 |
|---|---|---|
| Λ signal (\|M − 1115.7\| < 10 MeV, sideband-subtracted) | 1020 ± 35 | 1035 ± 35 |
| Λ σ_core | 3.49 MeV | 3.48 MeV |
| residual 68 % y / x, p | 0.536 / 0.359 mm | 0.541 / 0.360 mm |
| tracks / event | 5.0644 | 5.0648 |
| hits / track | 12.594 | 12.593 |
| mean χ² | 1.2017 | 1.2015 |

Steps 2 and 3 give bit-identical tracks (1975 tracks in 400 events).

**Step 4, 400 events**, compared track by track with the numerical gradient:

- χ² lower for 301 tracks and higher for 160.
- tracks / event: 4.9425 vs 4.9375.
- hits / track: 12.566 vs 12.574.

Full run 2682 with step 4: running.

## Files

- Study build: `/gpfs/group/had/sks/Users/haein/data/fast-helix/build`
  (copy of the analyzer sources).
- Frozen binary and sources of step 4:
  `JPARC2025Nov_root/fast-helix/bin-gn/`.
- Full-run test: `tpc-calib/fast-helix/fast-helix-2682.sh`. Output in
  `JPARC2025Nov_root/fast-helix/{fast,grad}`.
