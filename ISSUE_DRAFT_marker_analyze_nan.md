**Title:** MARKER_ANALYZE on a wall gives NaN for SURFACE_MOM_DISTORTION and SURFACE_SECOND_OVER_UNIFORM, which also makes the totals NaN

---

**Describe the bug**

If a no-slip wall is listed in `MARKER_ANALYZE`, the per-surface `Momentum_Distortion(<wall>)` and `Secondary_Over_Uniformity(<wall>)` come out as `-nan`. The totals `Momentum_Distortion` and `Secondary_Over_Uniformity` become `-nan` too, even when the other analyzed markers (e.g. an outlet) have finite values.

The cause is in `CFlowOutput::SetAnalyzeSurface` (`SU2_CFD/src/output/CFlowOutput.cpp`). On a no-slip wall Vn = 0 everywhere, so the uniformity and the average normal velocity are both 0, and:

```cpp
// ~L425
Surface_MomentumDistortion_Total[iMarker_Analyze] = Surface_StreamVelocity2_Total[iMarker_Analyze]/(Surface_NormalVelocity_Total[iMarker_Analyze]*Surface_NormalVelocity_Total[iMarker_Analyze]*Area) - 1.0;   // 0/0
...
// ~L490
su2double SecondOverUniform = SecondaryStrength/Uniformity;   // 0/0
```

Both quantities are summed into `Tot_Momentum_Distortion` / `Tot_SecondOverUniformity`, so a single wall marker turns the totals into NaN. Applying `MARKER_ANALYZE` to a wall is a real use case: it gives the area-averaged wall temperature/pressure. `TestCases/coupled_cht/disc_adj_unsteadyCHT_cylinder/fluid.cfg` does exactly this with `MARKER_ANALYZE= ( cylinder_fluid )`.

The same thing happens wherever the average normal velocity or the uniformity is zero, not only on walls.

**Expected behavior:** these ratios should be guarded the same way the `Weight == 0` and `Area == 0` cases already are a few lines above (e.g. reported as 0), so the totals stay finite.

**To reproduce**

`lam_flatplate.cfg` (from `TestCases/navierstokes/flatplate`) with these changes, 20 iterations on a small 40x20 structured flat-plate mesh:

```
MARKER_ANALYZE= (outlet, wall)
MARKER_ANALYZE_AVERAGE= AREA      % same result with the default MASSFLUX
HISTORY_OUTPUT= (ITER, RMS_RES, FLOW_COEFF, FLOW_COEFF_SURF)
```

Last row of `history.csv` (AREA averaging):

| column | value |
|---|---|
| Avg_Temp(wall) | 299.33 |
| Avg_Press(wall) | 97249.8 |
| Avg_NormalVel(wall) | 0 |
| Uniformity(wall) | 0 |
| Secondary_Strength(wall) | 0 |
| **Momentum_Distortion(wall)** | **-nan** |
| **Secondary_Over_Uniformity(wall)** | **-nan** |
| Momentum_Distortion(outlet) | -0.0083 |
| Secondary_Over_Uniformity(outlet) | 0.0037 |
| **Momentum_Distortion** (total) | **-nan** |
| **Secondary_Over_Uniformity** (total) | **-nan** |

Side note: with the default `MARKER_ANALYZE_AVERAGE= MASSFLUX`, all the averaged quantities on the wall (`Avg_Temp`, `Avg_Press`, `Avg_Density`, ...) are reported as exactly 0, because the mass-flux weight is zero and the code falls back to 0. That is arguably expected (mass-flux averages aren't defined there), but it can be confusing.

**Bug report checklist**

- [x] Consulting the build instructions
- [x] Looking for similar problems on GitHub or CFD-Online (closest is #978, which is about the definition, not this)
- [x] Updating to the newest version of SU2 (reproduced on `develop` @ 5477d0875)

**Desktop:**
 - OS: Ubuntu 24.04
 - C++ compiler and version: g++ 13.3.0
 - MPI implementation and version: serial build (no MPI)
 - SU2 Version: develop (5477d0875)
