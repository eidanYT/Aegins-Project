# Section 4 — Design Definition and Justification: M1 Robotic Arm and Motion

*AEGINS · FORGE-UG · Preliminary Design Review (PDR) · Working Copy for Integration (28 November 2026)*  
*Base text aligned with `AEGINS_PDR_M1_Updated.md` (Codex) and updated with SOLIDWORKS 2026 R07 verification evidence (Gemini).*

---

## 4.X M1 — 6R Robotic Arm and Motion Subsystem

### 4.X.1 Architecture Rationale and Orientation Justification

The M1 subsystem is a six-revolute-joint (`6R`) robotic manipulator that positions and orients the extrusion printhead relative to the fixed reference specimen (nominal 50 mm square bipyramid). For faces 1 and 5 of the bipyramid, the required surface normals differ by **70.53°**. With a stationary part and a single fixed nozzle direction, the optimal fixed orientation still leaves a minimum angular deviation of **35.26°** across those two faces, directly motivating variable 6-DOF orientation (`MIS-SRR-02`). Comparative validation against fixed-orientation deposition will use equivalent reachable paths with matched resin, flow rate, feed speed, UV dose, and metrology. Measured geometric improvement, repeatability, and uncertainty remain to be established experimentally.

The mechanical architecture separates the six modular joint drives (`maxon EC 32 flat 267121` + `Harmonic Drive CSG-14-50-2UH-LW` 50:1 reduction + `Renishaw RESOLUTE BiSS-C` optical encoders + `maxon EPOS4 Module 50/5` drives), the wrist-to-tool interface (`ICD-002`), and the fixed pedestal structure. Off-arm placement of the resin reservoir, drive electronics, and thermal sink minimizes wrist inertia and gravitational loading. A power-loss retention or brake mechanism will be sized and verified with M4 and M5 once physical link and head centres of gravity are frozen.

---

### 4.X.2 CAD, Kinematic, and Motion-Study Verification (R05, R06, and R07)

Verification evidence is tracked strictly by CAD revision to prevent cross-revision extrapolation:

- **Revision R05 (static volumetric clearance baseline):** Returned **zero volumetric interferences across 127 static sampled poses** in the R05 geometric configuration.
- **Revision R06 (kinematic path verification on face C1):** Resolved **463 sampled poses over 28.46 s** covering approach, one reference edge, six planned deposition passes on horizontal face C1, inter-pass transfers, and final withdrawal. Maximum tool centre point (TCP) deviation from the planned trajectory was **0.0169 mm during planned deposition** and **2.571 mm during non-depositing transfers** (provisional head and fixture envelopes). Joints `J1` and `J4` remained locked at `0.00°` throughout C1, while `J2`, `J3`, `J5`, and `J6` swept `23.71°`, `26.26°`, `3.69°`, and `45.66°`, respectively (`Figure M1-1`, `Table M1-1`).
- **Revision R07 — commanded joint profiles (`checkpoint ef364ca`):** Provides four headerless `rad-0` CSV command files (`J2`, `J3`, `J5`, `J6`) containing **254 time–position pairs per axis** in seconds and relative radians from starting pose `P01` over **28.4667 s** (`Δt` from `2.35 ms` to `1.162 s`). Subtracting the R06 initial offsets (`P01`) and interpolating R07 commands at the R06 sample times matches R06 to within **`1 × 10⁻⁸ deg`**, confirming a shared C1 reference trajectory. Peak commanded velocity occurs on `J6` at **0.42872 rad/s** (**204.7 rpm** motor-side at 50:1 reduction, `Table M1-2`). Finite-difference acceleration peaks reflect unsmoothed piecewise-linear corners (`2.35 ms` step for `J5`; `~20 ms` steps for `J2`, `J3`, `J6`); a smooth time-parameterised motion law (e.g., S-curve) is required prior to CDR drive acceptance.
- **Revision R07 — SOLIDWORKS 2026 execution and independent mate audit (new PDR evidence):**
  1. **Mate-driven `rad-0` CSV verification on `FORGE_UG_Revision07.SLDASM` (`Predeterminado`, SOLIDWORKS `34.4.1`, working copy):** Driving angle mates `Ángulo2`, `Ángulo3`, `Ángulo5`, and `Ángulo6` directly with the exact `rad-0` CSV displacements across **10 key C1 poses** spanning `t = 0.000 s` to `28.467 s` (`k = 0, 44, 48, 53, 100, 140, 180, 208, 240, 253`, covering deposition passes, transfers, and full `45.66°` `J6` roll) returned **zero volumetric interferences (`0/10`)** via native `InterferenceDetectionMgr`. Measured minimum clearances (`ClosestDistance`) were **2.000 mm** (`Cabezal ↔ Bipiramide` at planned deposition standoff, `Z = 156.00 mm`), **8.000 mm** during approach/transfer/withdrawal (`Z = 162.00 mm`), **45.20 mm** (`Cabezal ↔ Apoyo_probeta`), **150.30 mm** (`Adaptador_lateral ↔ Bipiramide`), and **140.45 mm** (`Cabezal ↔ Pedestal`), reproducing R06 TCP endpoints (`P01` and final pose) to **`0.0000 mm`**.
  2. **Motion Study `R07 - acotado-completo-rad-0` audit on `FORGE_R07_acotado-completo-rad-0.SLDASM` (working copy):** The study executed to completion (`calculate_ok = true`, Animation mode, `30 fps`, `28.4667 s`, `67` solved frames exported). However, forensic extraction of solved joint angles from component transforms (`R07_MotionStudy_Solved_Trace.csv`) uncovered a **motor-profile assignment defect inside the R07 Motion Study file**: while `J5` and `J6` track their CSVs to `0.000°`, **Motor `J2` was linked to `rad-0-J6.csv`** (`max error 54.862°`) and **Motor `J3` was linked to `rad-0-J5.csv`** (`max error 18.097°`). This broke the `Δq2 + Δq3 + Δq5 = 0` verticality constraint, pitching the wrist `47.61°` off vertical and causing severe collisions from `t = 8.0 s` onward (`up to 55,650 mm³` head-to-bipyramid interference and pedestal contact at `t = 28.47 s`). Consequently, the R07 Motion Study itself is **not** claimed as collision-free; correction of the two motor CSV links is logged as an immediate pre-CDR action (`R08`), alongside discrete and swept verification of face **C2** once the two candidate IK vectors are released.

**Figure M1-1.** R06 kinematic verification of face C1 (463 solved poses, TCP error profile, and joint excursions) and R07 `rad-0` profile comparison. *(Visual: `Fig1_M1_R06_Kinematic_Verification.png`)*

**Table M1-1. R06 sampled joint motion (463 solved CAD poses on C1, 28.46 s).**

| Joint | Range endpoints (deg) | Excursion (deg) | Max. sampled speed (deg/s) | Max. sampled acceleration (deg/s²) |
|---|---:|---:|---:|---:|
| J1 | 0.00 to 0.00 | 0.00 | 0.00 | 0.00 |
| J2 | -10.11 to 13.60 | 23.71 | 12.15 | 195.21 |
| J3 | -17.26 to 9.00 | 26.26 | 13.50 | 317.91 |
| J4 | 0.00 to 0.00 | 0.00 | 0.00 | 0.00 |
| J5 | 0.10 to 3.78 | 3.69 | 6.45 | 122.70 |
| J6 | 12.45 to 58.12 | 45.66 | 24.56 | 389.20 |

**Table M1-2. R07 commanded joint profiles (`rad-0` CSVs, 254 samples/axis, 28.4667 s).**

| Joint | Relative range (rad) | Excursion (deg) | Max. command speed (rad/s) | Equiv. motor speed (rpm @ 50:1) | Max. finite-diff. accel. (rad/s²) |
|---|---:|---:|---:|---:|---:|
| J2 | -0.160542 to 0.253647 | 23.731 | 0.21207 | 101.3 | 10.75 |
| J3 | -0.284747 to 0.176736 | 26.441 | 0.23561 | 112.5 | 17.51 |
| J5 | -0.033476 to 0.031100 | 3.700 | 0.11259 | 53.8 | 9.89 |
| J6 | 0.000000 to 0.796988 | 45.664 | 0.42872 | 204.7 | 21.44 |

---

### 4.X.3 Drive Sizing, `1 g` Gravity Offloading, and `0 g` Screening

The reference drive train (`maxon EC 32 flat 267121` + `Harmonic Drive CSG-14-50-2UH-LW` 50:1 at 65–70% assumed gearbox efficiency) provides an estimated **0.83–0.89 N·m continuous output torque** per axis.

- **Quasi-static `1 g` head-only screening (C1 vs. earlier R2):** Placing the **0.75 kg** candidate head at the provisional R07 CAD head centre of gravity yields head-only `1 g` gravity moments of **1.43 N·m at `P01`** and up to **1.80 N·m on `J2`** and **1.86 N·m on `J3`** across the C1 path (`0.61 N·m` on `J4`, `0.53 N·m` on `J5`, `0.00 N·m` on vertical `J1`/`J6`). The earlier R2 / M3 v3 screening value of **2.61 N·m** corresponds to a separate worst-case 0.355 m horizontal lever assumption. In both cases, even the head alone exceeds the **0.83–0.89 N·m** continuous drive allowance on `J2` and `J3` by more than `2×`, **establishing that passive `1 g` gravity offloading (or drive resizing for ground axes) is mandatory for Earth bench testing**.
- **Provisional CAD inertia export & `0 g` RNEA proxy screening:** Per-body mass properties and joint axes (`J1–J6`) were exported from `FORGE_UG_Revision07.SLDASM` (`P01`) and verified against the global SOLIDWORKS assembly inertia tensor to **`< 3 × 10⁻¹³ kg·m²`** across all six tensor components (`3.9093 kg` moving + `3.7248 kg` fixed). However, because the R07 CAD assembly uses generic default density (`1,000 kg/m³`) without final physical materials, hollowing, fasteners, or harness mass, **physical link masses and the full physical dynamic torque envelope remain TBD**. As a provisional bounding check, an exact 6-DOF Recursive Newton–Euler (RNEA) evaluation over the 254 R07 command samples using the CAD proxy (`3.909 kg` moving) yields `0 g` RMS dynamic torques of **0.008–0.131 N·m** across `J1–J6` (at least `6.3×` below continuous output; the single `0.959 N·m` spike on `J2` is an unsmoothed 20 ms step corner), supporting `0 g` orbital drive feasibility subject to smooth trajectory generation and CDR mass-property updates (`Figure M1-3`).

**Figure M1-2.** ICD-002 wrist-to-printhead mechanical, fluidic, thermal, and electrical interface boundary (`Fig2_M1_ICD002_Wrist_Head_Interface.png`).  
*Cross-module audit note:* Under the audited M3 UV configuration (`4 × Nichia NVSU233B`), delivered irradiance (`0.114 W/cm²`) reaches **45.6% of the 0.250 W/cm² target (54.4% deficit)**; ring radius, 60° optics, and LED count remain to be confirmed with M3 before freezing the wrist envelope.

**Figure M1-3.** R07 6-DOF RNEA torque screening comparing `0 g` orbital proxy, `1 g` head-only (`0.75 kg`), and `1 g` CAD proxy loads against the `0.83–0.89 N·m` continuous drive envelope (`Fig3_M1_R07_Torques_0g_vs_1g.png`).

---

### 4.X.4 Requirement Traceability, Budgets, and Open Closure Path

**Table M1-3. M1 Requirement Traceability Matrix.**

| ID | Requirement Summary | Verification (A/T/I/D) | PDR Status & Evidence | Remaining Closure |
|---|---|---|---|---|
| `MIS-SRR-02` | Evaluate 6R variable orientation vs. fixed nozzle on equivalent reachable tasks | A / I | **Partially supported (A):** 70.53° normal angle → ≥35.26° fixed-nozzle penalty | Bench comparison with matched resin/UV/metrology |
| `SYS-SRR-04` (`MOT-001`) | Reach specified tool pose & axial roll within joint and clearance limits | A / D / T (prop.) | **Partially supported (A/D):** R06 463 poses (≤0.0169 mm dep.); R05 127 static (0 int.); R07 10 CSV mate poses (0 int., 2.00 mm min standoff) | Repair R07→R08 Motion Study motors; verify 2× C2 IK candidates & C1→C2 swept transfer; bench test |
| `SYS-SRR-05` (`MOT-002`) | Keep mechanism and host loads within agreed allocations | A / T | **Open (A in progress):** C1 0.75 kg head-only = 1.80 N·m (J2) / 1.86 N·m (J3) at 1 g; tensor consistency verified (`<3e-13 kg·m²`) | Freeze physical Al-6061/CF link & harness masses; complete full dynamic torque, FEA, and 1 g offloading |

- **Mass budget (M1 scope):** Known COTS drive hardware subtotal is **2.472 kg** (`6 × EC 32 flat`: 0.342 kg; `6 × CSG-14-50-2UH-LW`: 1.920 kg; `6 × RESOLUTE readers`: 0.108 kg; `6 × EPOS4 50/5`: 0.102 kg), or **2.9664 kg** with a proposed 20% planning margin. Arm structure, pedestal/mount, encoder rings, brackets, and harness remain **TBD** (R07 CAD generic-density proxy is `3.9093 kg` moving + `3.7248 kg` fixed, including the provisional head envelope).
- **Power budget (M1 scope):** Continuous rated scenario **S2** requires **91.50 W** before converter losses (**109.80 W** with 20% margin; **84.00 W** on 24 V rail + **7.50 W** on dedicated 5 V / 1.5 A encoder rail), compared to **62.70 W** in modelled use **S1** (75.24 W with margin). The SRR six-motor stall bound (**250.56 W** at 24 V) is a motor-only screening upper bound; **actual transient electrical peak power remains TBD** pending EPOS4 current limits, conversion losses, and real dynamic duty. Direct BiSS-C data compatibility with EPOS4 and the independent 5 V encoder supply (exceeding the drive port's 100 mA limit) remain open pre-CDR checks.
