# KVC position

x position of the KVC (8 segments, 26 mm pitch) for each KVC setting.
It is measured with the K beam: the K18 track is propagated to the KVC and compared with the hit KVC segment.
The KVC X of DCGEO in param-e72 is this beam value.

Code: [`tpc-calib/kvc-check`](https://github.com/haeing/tpc-calib/tree/main/kvc-check)
(`kvc_rk.cc`, `kvc_check.cc`). Result and pictures:
[`kvc-position/`](https://github.com/haeing/e72-calibration/tree/main/kvc-position)
(`result/kvc_beam.pdf`, `result/kvc_beam.txt`, `result/kvc_position.pdf`).

## Result

| runs | beam run | KVC x, beam [mm] | picture [mm] | beam − picture [mm] |
|---|---|---|---|---|
| 1916–2278 | 2153 | 242.5 | 250.0 | −7.5 |
| 2279–2608 | 2448 | 209.3 | 216.5 | −7.2 |
| 2609–2707 | 2609 | 212.6 | 219.6 | −7.0 |
| 2708–2773 | 2708 | 198.1 | 205.1 | −7.0 |
| 2774–3771 | 2781 | 212.5 | 219.7 | −7.2 |
| 3772–4322 | 3773 | 204.1 | 206.4 | −2.3 |
| 4323–4359 | 4325 | 207.0 | 209.0 | −2.0 |
| 4360–4386 | 4360 | 206.0 | 208.6 | −2.6 |
| 4387–4405 | 4388 | 217.5 | 220.0 | −2.5 |
| 4406–4412 | 4406 | 201.0 | 202.7 | −1.7 |
| 4413–4455 | 4413 | 206.5 | 208.4 | −1.9 |
| 4456–4577 | 4456 | 205.7 | 207.9 | −2.2 |
| 4578–5000 | 4586 | 206.7 | 208.5 | −1.8 |

- Statistical error: 0.07 – 0.16 mm.
- The simulated RK bias (below) is common to all ranges, so its model error (~1 mm) moves all values together.
- Beam − picture is constant within a beam time: −7.2 ± 0.2 mm in 2025 Nov, −2.1 ± 0.3 mm in 2026.
  The pictures give the relative positions; the tape reference differs between the beam times.

![](images/kvc-position/summary.png)

## Method

1. **Track at the KVC.** The K18 state on the VO plane (xout, yout, uout, vout, pk18) is propagated by RK
   (`RK::PropagateOnce`, HS field map, as HSTrack) to the KVC plane (z = 610.58 mm in the HypTPC frame).
2. **Events.**
   - K beam: kbeamK = 1.
   - Trigger: TRIG-A-PS in the beam runs; TRIG-D-PS (prescaled beam, no KVC veto) in the physics runs 2708, 2781, 4586.
   - Exactly one KVC segment with an in-time hit (|cmt − 2| < 15 ns).
3. **Boundaries.**
   - For the neighbouring segments s and s+1, per 2 mm bin of the RK x: A = (n_s − n_s+1)/(n_s + n_s+1).
     Here n_s is the number of events where only segment s is hit.
   - A goes from +1 to −1 across the boundary; the boundary x₀ is from the fit A = −erf((x − x₀)/w).
   - The beam profile cancels in A.
   - A straight line through the boundaries 1|2 … 5|6 gives the center C (boundary 3|4).
     Segments 0 and 7 are not used (noise hits); a boundary more than 4 mm off the line is dropped.
4. **RK bias.**
   - RK has no energy loss and no scattering.
   - G4HypTPC is run with the K-beam tracks of the same run as beam and the KVC at x = 216.78 mm.
   - The same fit on the simulated RK x gives C_RK,sim; the bias C_RK,sim − 216.78 is −1.6 … −2.7 mm.
   - KVC x = 216.78 + C_data − C_RK,sim.

![](images/kvc-position/run2448-segments.png)
![](images/kvc-position/run2448-boundaries.png)

## Checks

- **Simulation beam.** All K18 tracks instead of K only as the simulation beam: KVC x changes by < 0.2 mm.
- **Run 2153.** 2153 (KBeam run of the 250 mm range) has no D5 reading.
  - Without D5 the K18 momentum is 0.85 GeV/c and the result is wrong.
  - With the 735 MeV/c D5 field (−1.187025 T, run 2270): 0.7415 GeV/c, as the other 735 MeV/c runs.
- **Runs without D5.** 2213, 2264, 2266 and 2267 (analysis runs) also have no D5 reading.
  - They are now in the param-e72 D5 table with the same 735 MeV/c value.
  - Their K18 (K-beam table) was rerun with it.
- **Second run, 2279–2608.** The KBeam run 2294 (after the KVC move in run 2277, "trigger rate study by moving
  KVC") gives 209.6 mm. 2448 gives 209.3 mm.
- **Range 1916–2278.** 2153 (Nov 13, the same tape reading of 250 mm as the pictures of 2213–2276) is used.
  The physics runs 2263–2278 have no recorded TRIG-D-PS event, only triggers with the KVC veto.
