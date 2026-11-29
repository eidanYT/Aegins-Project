# M1 R07 Verification Evidence (SOLIDWORKS 2026 Audit & RNEA Screening)

- **Heavy CAD Archive (External Drive Link):** [FORGE-UG-R07-SOLIDWORKS-2026.zip (checkpoint `ef364ca`, 28 Nov 2026)](https://drive.google.com/file/d/1TvYe2rm31yz3IlnpgoQGJBFFHhD-vWgo/view)
- **Software & Configuration:** SOLIDWORKS 2026 SP4.1 (`34.4.1.1011`), Configuration `Predeterminado`, Frame `Origen_Base_FORGE_UG_Revision07` (posture `P01`), SI units (`m`, `rad`, `s`).
- **Revision Separation:**
  - **R05:** 127 static poses, `0` volumetric interferences.
  - **R06:** 463 solved C1 poses (`0.0169 mm` deposition / `2.571 mm` transfer max TCP error).
  - **R07:** 254 commanded samples/axis (`rad-0-J2/J3/J5/J6.csv`, `28.4667 s`) + the SOLIDWORKS 2026 verification outputs recorded below.

## Contents

| File | Scope & Verified Finding |
|---|---|
| [R07_Tabla1_Masas_Inercias.csv](R07_Tabla1_Masas_Inercias.csv) | 12-body mass/CG/inertia export in assembly frame (`P01`, SW `L` off-diagonal convention). Verified against SW global CoM tensor to `< 3e-13 kg·m²` (`3.9093 kg` moving + `3.7248 kg` fixed, generic `1,000 kg/m³` density; physical link masses TBD). |
| [R07_Tabla2_Ejes_J1_J6.csv](R07_Tabla2_Ejes_J1_J6.csv) | Joint origins, positive unit axes, and `q0` at `P01` extracted from all 20 mates (`J2/J3/J5/J6` positive senses FK-verified to `0.000°`). |
| [R07_CSV_MateVerification_Summary.csv](R07_CSV_MateVerification_Summary.csv) | **10 key C1 poses** driven directly by `rad-0-*.csv` via `Ángulo2/3/5/6` mates on `FORGE_UG_Revision07.SLDASM`: **`0/10` interferences**, `2.000 mm` min deposition standoff (`Z=156 mm`), `8.000 mm` transfer clearance (`Z=162 mm`), `45.20 mm` min support clearance, `0.0000 mm` TCP endpoint match vs R06. |
| [R07_MotionStudy_Solved_Trace.csv](R07_MotionStudy_Solved_Trace.csv) | **67 solved frames** exported from `FORGE_R07_acotado-completo-rad-0.SLDASM` (`R07 - acotado-completo-rad-0`, Animation, 30 fps, `28.4667 s`). Proves forensic root cause of Motion Study collisions: Motor `J2` read `rad-0-J6.csv` (`54.862°` max error) and Motor `J3` read `rad-0-J5.csv` (`18.097°` max error), while `J5`/`J6` matched to `0.000°`. |
| [R07_Motion_And_Interference_Report.json](R07_Motion_And_Interference_Report.json) | 18-timestamp SOLIDWORKS `InterferenceDetectionMgr` + `ClosestDistance` log on `FORGE_R07_acotado-completo-rad-0.SLDASM` (`0` collisions `t=0–5.6 s`; severe collisions `t=8.0–28.47 s` caused by the J2/J3 motor CSV swap → tracked for R08 fix). |
| [R07_Audit_FullSummary.json](R07_Audit_FullSummary.json) | Consolidated Phase 1 (Motion Study) & Phase 2 (CSV mate) verification metrics. |
| [R07_RNEA_Torques_Summary.json](R07_RNEA_Torques_Summary.json) | Exact 6-DOF RNEA torque screening (`0 g` and `1 g`, verified to `4.44e-16 N·m` static / `8.69e-7` power balance): confirms `0.75 kg` C1 head-only `1.43 N·m` (`P01`), `1.80 N·m` (`J2`), `1.86 N·m` (`J3`) vs `0.83–0.89 N·m` continuous drive limit; physical link masses & full dynamic torque remain TBD. |
| [R07_WorkCopy_CSVMates_k253.png](R07_WorkCopy_CSVMates_k253.png) | SOLIDWORKS 2026 capture at `t = 28.467 s` (`J6 = +45.66°`) driven with exact `rad-0` CSVs (`0` interferences, `8.00 mm` clearance). |
| [R07_WorkCopy_Motion_k253.png](R07_WorkCopy_Motion_k253.png) | SOLIDWORKS 2026 capture at `t = 28.467 s` from `R07 - acotado-completo-rad-0` showing the `47.61°` wrist tilt caused by the J2/J3 motor CSV swap (action item for R08). |
