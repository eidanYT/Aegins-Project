# PDR Slide Speaker Notes — M1 Robotic Arm and Motion

**Slide visual:** `Slide_M1_PDR_Evidence.png` (1920 × 1080, 16:9 widescreen)  
**Target time:** ~2.0–2.5 minutes within the 15-minute team PDR pitch (SGAC ACHIEVED Orbital 2026)

## Talking Points (English — ready to read)

1. **Why a 6R manipulator (`MIS-SRR-02`):**  
   "For faces 1 and 5 of our nominal 50 mm square bipyramid, the required surface normals differ by **70.53 degrees**. Holding the nozzle in a single fixed orientation forces at least a **35.26-degree** angular penalty across those faces. That geometric constraint drives our six-revolute-joint architecture."

2. **Progress since SRR — strict revision traceability (R05 → R06 → R07):**  
   "Since SRR, we moved from single-pose reachability to full sampled trajectory verification on face C1. In **R06**, SOLIDWORKS resolved **463 poses over 28.46 seconds** covering an edge, six deposition passes, and transfers, with a maximum TCP error of **0.0169 mm during deposition** and **2.571 mm during transfers**. Volumetric interference-free status was baselined in **R05 across 127 static poses**, and we just extended verification to **R07** in SOLIDWORKS 2026: driving the R07 assembly directly with the exact `rad-0` CSV command profiles across **10 key C1 poses** returned **zero volumetric interferences**, preserving the exact **2.00 mm** deposition standoff and **8.00 mm** transfer clearance."

3. **Engineering honesty — R07 Motion Study audit catch:**  
   "Our independent SOLIDWORKS 2026 audit also caught a real setup defect inside the R07 Motion Study file itself: while `J5` and `J6` tracked their CSVs to zero degrees, Motor `J2` had been linked to `rad-0-J6.csv` and Motor `J3` to `rad-0-J5.csv`, causing wrist tilt and collisions after `t = 8 s`. Catching that pre-PDR keeps our verification rigorous: we claim C1 verification on R06 and on the mate-driven R07 poses, and log the R08 motor fix plus the two face-C2 IK candidates as our top pre-CDR closure actions."

4. **Drive sizing — `0 g` orbital feasibility vs. `1 g` Earth testbench (`SYS-SRR-05`):**  
   "With our baseline `maxon EC 32 flat` and `CSG-14-50-2UH-LW` 50:1 harmonic drives, estimated continuous torque is **0.83 to 0.89 N·m**. Placing the **0.75 kg** candidate printhead at the provisional R07 CAD centre of gravity already generates **1.43 N·m** at `P01`, rising to **1.80 N·m on J2** and **1.86 N·m on J3** across C1—more than double the continuous limit, even before adding link masses (earlier R2 0.355 m lever screening gave **2.61 N·m**). That proves **passive `1 g` gravity offloading is mandatory for ground testing on J2 and J3**. By contrast, our provisional `0 g` RNEA proxy shows RMS dynamic torques of **0.008 to 0.131 N·m**, supporting orbital feasibility once we replace generic CAD density with real Al-6061/CF link masses and S-curve smoothing."

5. **ICD-002 & closing path to CDR/TRR:**  
   "On ICD-002, keeping the resin reservoir, EPOS4 drives, and thermal sink fixed off-arm limits moving wrist mass to roughly 761.5 g plus TBD mounting and umbilical hardware. We also track M3's audited UV irradiance (**45.6% achieved / 54.4% deficit**) since optics or LED changes affect the wrist envelope. Before CDR we will fix R08 motors, verify C2 access, freeze ICD-002, and close the physical dynamic torque and FEA models."

## Anticipated Q&A Pocket Facts
- **Power:** `S2` continuous rated = **91.50 W** (`109.80 W` w/ 20% margin; `84.00 W` on 24 V + `7.50 W` on dedicated 5 V / 1.5 A RESOLUTE rail). `S1` modelled use = `62.70 W`. SRR 6-motor stall bound = `250.56 W` (motor-only); real transient electrical peak remains TBD.
- **Mass:** Known COTS drive subtotal = **2.472 kg** (`2.9664 kg` w/ 20% margin). Structural links & pedestal remain TBD (R07 generic 1,000 kg/m³ proxy = `3.909 kg` moving + `3.725 kg` fixed).
- **Motor supply risk (`M1-R02`):** Reference maxon `267121` carries an NRND note in the SRR baseline; alternative selection is scheduled prior to CDR.
