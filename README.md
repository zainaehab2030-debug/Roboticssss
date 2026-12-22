# ECE5603 Intelligent Robotics — Semester Project

**Student:** Zeina
**Variant:** A — Planar RRR (3-DOF), 2D planar workspace, single fixed target (x, y, φ)
**Instructor:** Dr. Amr Khamis — 1st Semester 2026/2027

## Variant A parameters

| Item | Value |
|---|---|
| Link lengths | L1 = 2.0, L2 = 1.5, L3 = 0.8 |
| Joint limits | θ1, θ2, θ3 ∈ [−170°, 170°] |
| Target (x, y, φ) | (2.5, 2.5, 45°) |
| Start configuration | (−30°, 30°, 30°) |

MDH table (L3 is the tool offset Tx(L3)):

| i | αᵢ₋₁ | aᵢ₋₁ | dᵢ | θᵢ |
|---|---|---|---|---|
| 1 | 0 | 0 | 0 | θ1 |
| 2 | 0 | L1 | 0 | θ2 |
| 3 | 0 | L2 | 0 | θ3 |

## Setup
1. Open `ECE5603_VariantA_Pipeline.ipynb` in Google Colab.
2. The first cell installs `roboticstoolbox-python` if it is missing (NumPy, Matplotlib already in Colab).
3. `Runtime → Restart session and run all`. Takes under a minute.

## Pipeline (one notebook block per phase)
0 Setup/parameters → 1 DH model → 2 FK (checked against `fkine()`) → 3 Reachability check → 4 IK (analytical + `ikine_LM`) → 5 Quintic trajectory (`jtraj`) → 6 Per-joint PID → 7 Evaluation → 8 Animation → 9 Live tasks

## How to reproduce every result
All results are produced by Run All and saved in `outputs/`:

| Result | Notebook phase | File |
|---|---|---|
| Robot at zero and non-zero configuration | 1 | `fig1_dh_plots.png` |
| FK vs `fkine()` table | 2 | printed output |
| Reachability band, reachable + unreachable tests | 3 | `fig2_reachability.png` + printed output |
| IK branches and selected branch | 4 | `fig3_ik_branches.png` + printed output |
| Position / velocity / acceleration | 5 | `fig4_trajectory.png` |
| Gain-set comparison | 6 | `fig5_gain_comparison.png`, `fig6_final_controller.png` |
| RMS, overshoot, settling time | 7 | `fig7_rms_comparison.png` + printed table |
| Animation of the controlled trajectory | 8 | `variantA_controlled.gif` |

To change a parameter live: edit Phase 0 and Run All. Examiner target: Phase 9a. Gain change with prediction: Phase 9b.

## Key results (final controller: Kp = 12, Ki = 1.0, Kd = 0.5 + velocity feedforward)
- IK target solution (Branch A, θ2 > 0): (12.5453°, 78.1398°, −45.6851°); Branch B (77.4547°, −78.1398°, 45.6851°) is rejected for longer joint travel
- RMS tracking error: 0.028°, 0.032°, 0.050° (joints 1–3); end-effector RMS 0.0024
- Overshoot: 0.06 %; settling time (2 %): 1.74 s from the start of the 2 s move

## Final report
`report/ECE5603_VariantA_Final_Report.pdf`
