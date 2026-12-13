# TPC dE/dx: restricted Bethe-Bloch

The track dE/dx of the HypTPC is an 80 % truncated mean of the cluster dE/dx. With the full (mean) Bethe-Bloch times one
conversion factor, the pion and proton bands cannot be described together: with the analyzer factor 7388.11 the pion band is at
1.13 × BB and the proton band at 1.36-1.40 × BB (JPARC 2025 Nov, runs 2451-2454). The restricted Bethe-Bloch, which counts only
the collisions with an energy transfer below $T_\mathrm{cut}$, describes both bands with one factor much better.

## Restricted Bethe-Bloch

The mean energy loss (PDG, *Passage of particles through matter*) includes all collisions up to the maximum energy transfer
$T_\mathrm{max}$ to one electron:

```math
-\left\langle\frac{dE}{dx}\right\rangle = K\frac{Z}{A}\rho\frac{z^2}{\beta^2}
\left[\frac{1}{2}\ln\frac{2m_ec^2\beta^2\gamma^2\,T_\mathrm{max}}{I^2} - \beta^2 - \frac{\delta(\beta\gamma)}{2}\right]
```

The restricted energy loss counts only the collisions with $T \lt T_\mathrm{cut}$ (equal to the above for $T_\mathrm{cut} \ge T_\mathrm{max}$):

```math
-\left.\frac{dE}{dx}\right|_{T\lt T_\mathrm{cut}} = K\frac{Z}{A}\rho\frac{z^2}{\beta^2}
\left[\frac{1}{2}\ln\frac{2m_ec^2\beta^2\gamma^2\,T_\mathrm{cut}}{I^2} - \frac{\beta^2}{2}\left(1+\frac{T_\mathrm{cut}}{T_\mathrm{max}}\right) - \frac{\delta(\beta\gamma)}{2}\right]
```

- Most collisions transfer tens of eV and make the bulk of the loss. Rare hard collisions (δ electrons, up to $T_\mathrm{max}$) make
  the long Landau tail and raise the **mean**.
- The truncated mean drops the largest 20 % of the cluster dE/dx, i.e. mostly the δ-electron tail, so it follows the restricted
  loss rather than the mean. $T_\mathrm{cut}$ is an effective parameter of the truncation, fitted to the data.
- $T_\mathrm{max}$ depends strongly on the velocity: 6.3 MeV for a 0.35 GeV/c pion, 0.26 MeV for a 0.475 GeV/c proton. The tail is a large
  part of the pion mean and a small part of the proton mean, so the truncation lowers the pion relative to the proton:
  with the full Bethe-Bloch the proton / pion ratio of the data is too large by ~20 %.
- P10 constants as in the analyzer (`Kinematics::HypTPCdEdx(0, ...)`, Geant4 `TPCdEdx::dEdx`): ρ = 1.562 mg/cm³, Z/A = 0.457,
  I = 173.4 eV, Sternheimer δ (Ar:CH₄ = 9:1 weighted).

![](images/tpc-dedx-bb/restricted-over-full.png)

## Data and method

- Runs 2451 2452 2453 2454 (735 MeV/c K⁻, LH2), `DstTPCK18HelixTracking` (production-r0, conf `analyzer_e72_calib_2447_2468.conf`).
  Tracks not beam / accidental, ≥ 16 hits, χ² < 10: 1.27M.
- Track dE/dx: 80 % truncated mean of cluster dE / ($L/|\cos\alpha| \cdot \sqrt{1+dz^2}$), clusters with $|\alpha| \gt 40^\circ$
  dropped (as in the analyzer, see below). Recomputed from the DST branches `track_cluster_de`, `pathhit`, `theta_diff`, `helix_dz`.
- Band points: per 0.02 GeV/c bin, core Gaussian mean (iterative, mean ± 1.5σ) of the dE/dx around the band.
  - π⁻, π⁺: 0.22-0.50 GeV/c (electrons cross the pion band below 0.2 GeV/c; beam-like K⁻/π⁻ overlap π⁻ above 0.6 GeV/c).
  - p: 0.30-0.85 GeV/c.
  - 55 points, error = fit error ⊕ 1 % of the mean.
- Models (C in units of the analyzer factor 7388.11):
  - A: $C \cdot \mathrm{BB}(p)$ (current analyzer form)
  - B: $C \cdot \mathrm{BB}_{T\lt T_\mathrm{cut}}(p)$
  - C: $C \cdot \mathrm{BB}(s\,p)$, momentum scale $s$
  - D: $C \cdot \mathrm{BB}_{T\lt T_\mathrm{cut}}(s\,p)$

## Results

| model | χ²/ndf | C | C × 7388.11 | $T_\mathrm{cut}$ | s |
|---|---|---|---|---|---|
| A: full BB | 3614 / 54 | 1.224 | 9043 | – | – |
| **B: restricted BB** | **601 / 53** | **1.396** | **10311** | **111 keV** | – |
| C: full BB, momentum scale | 618 / 53 | 1.121 | 8279 | – | 0.873 |
| D: restricted BB, momentum scale | 410 / 52 | 1.366 | 10096 | 104 keV | 0.967 |

- The restricted Bethe-Bloch reduces χ² by a factor of 6 with one more parameter: $T_\mathrm{cut} \approx 110$ keV, $C \approx 1.40 \times 7388$.
- A momentum scale alone (C) needs a 13 % momentum error: not realistic. D prefers a 3 % larger measured momentum; this is not
  separated from the remaining detector effects below and has to be checked independently (e.g. Λ mass).
- Without the $|\alpha|$ cut (all clusters) the result is the same: B gives $C = 1.357$, $T_\mathrm{cut} \approx 100$ keV.

Remaining deviations from B (a few %):
- Proton: data / model falls with momentum, +7 % at 0.3 GeV/c to −2 % at 0.8 GeV/c (large dE/dx relatively high).
  Candidates: charge non-linearity (pad threshold losses are larger for small charge), momentum scale.
- π⁺ is 2-5 % above π⁻ above 0.35 GeV/c: the charges bend to opposite sides of the TPC; the track-azimuth dependence of the
  pion dE/dx (±8 %) points to a region (gain) effect.
- Pions at 0.22-0.30 GeV/c are 3-6 % below the model.

| A: full Bethe-Bloch | B: restricted Bethe-Bloch |
|---|---|
| ![](images/tpc-dedx-bb/ratio-full.png) | ![](images/tpc-dedx-bb/ratio-restricted.png) |
| D: restricted, momentum scale | bands with A (dashed) and D (solid) |
| ![](images/tpc-dedx-bb/ratio-restricted-pscale.png) | ![](images/tpc-dedx-bb/bands.png) |

## Large-α clusters (|α| > 40° not used)

At a large pad-track angle α the charge of a track in one layer is shared by many pads (pad 2.9 × 12.5 mm in the outer layers):
~70 per pad at α = 60° for a pion (250 at α = 0), close to the pad threshold `MinCDeTPC` 50. Pads below the threshold are lost and
the track splits into several clusters per layer (20 % of the layers at 40-50°, 73 % at 60-70°), each divided by the full path
$L/\cos\alpha$. These clusters pull the truncated mean down: a low tail, and down to 0.4 × BB for tracks at large azimuth (large mean α).

- `TPCLocalTrackHelix::GetdEdx`: clusters with |α| > 40° are not used (fixed in the code, no user parameter; the same for data
  and simulation). `GetPadTrackAngleHelix()` is α or π − α depending on the helix direction (positive tracks): folded to [0, 90°].
  If fewer than two clusters are left, all clusters are used.
- Only the dE/dx changes: the track finding, the fit, the hits of the track and the vertex are unchanged. The dE/dx PID flags change
  through the new dE/dx (run 2451: π⁻ flag lost 1.6 %, gained 1.6 %; proton flag lost 0.9 %, gained 3.7 %, mostly tracks of the old low tail).
- Run 2451 (π⁻ 0.2-0.5 GeV/c): σ/mean 19.3 % → 18.0 %, mean 1.105 → 1.128 × BB, the low tail and the azimuth dependence at large
  azimuth disappear; 15 % of the clusters are dropped. Merging the clusters of a layer before the cut gives no further gain.
- Check (run 2451, 20k events): tracking unchanged (same tracks and hits), the analyzer dE/dx agrees with the offline recomputation for 99.6 % of the tracks.

## Macros

In `tpc-calib/simul/dedx-cmp`:
- `dedx-method.C`: dE/dx definitions (current, merge per layer, α cuts) from the DST, histograms per definition.
- `dedx-bbfit.C`: band points and the fits A-D. `dedx-bbcurve.C`: restricted / full figure.
- `dedx-rawhit.C`, `dedx-azimuth.C`, `dedx-explain.C`: large-α study (raw hits, cluster splitting, event displays).
- `dedx-check.C`, `dedx-fixcheck.C`: analyzer dE/dx vs offline recomputation. `dedx-pidchk.C`: PID flag changes.
- `dedx-evdisp.C`: event displays of the change, `dedx-nmin.C`: tracks with few clusters left.
