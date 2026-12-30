# Eco-LF-MPF: Supplementary Videos and Paired-Run Data

Supplementary materials for *"Eco-LF-MPF: Hierarchical eco-driving motion planning for heterogeneous lane-free traffic at signalized intersection approaches"*.

## Contents

| Category | Item | Description | File |
| --- | --- | --- | --- |
| **Manuscript videos** | Video S1 | Synchronized comparison of all five control schemes (LB-M, LB-Eco, LB-5L, Eco-LF-MPF, LF-MPF) | [Video_S1_Five_Schemes_Comparison.mp4](manuscript_videos/Video_S1_Five_Schemes_Comparison.mp4) |
| | Video S2 | Motorcycle left-turn route preparation across lanes in LB-5L | [Video_S2_Moto_LeftTurn_FullProcess.mp4](manuscript_videos/Video_S2_Moto_LeftTurn_FullProcess.mp4) |
| | Video S3 | Motorcycle filtering between queues with sufficient lateral clearance in LB-M | [Video_S3_4Lane_Moto_Filtering.mp4](manuscript_videos/Video_S3_4Lane_Moto_Filtering.mp4) |
| | Video S4 | Motorcycle remaining in lane when openings are narrower than required clearance in LB-5L | [Video_S4_5Lane_Moto_Constrained.mp4](manuscript_videos/Video_S4_5Lane_Moto_Constrained.mp4) |
| | Video S5 | Passenger-car route preparation and missed turn lane due to longitudinal overlap in LB-5L | [Video_S5_LB5L_Weaving_Congestion.mp4](manuscript_videos/Video_S5_LB5L_Weaving_Congestion.mp4) |
| | Video S6 | Passenger-car discretionary lane change near a motorcycle and subsequent return in LB-5L | [Video_S6_LB5L_Car_MOBIL_LC.mp4](manuscript_videos/Video_S6_LB5L_Car_MOBIL_LC.mp4) |
| | Video S7 | Synchronized comparison of queue formation in LB-5L and Eco-LF-MPF | [Video_S7_LF_SelfOrganization.mp4](manuscript_videos/Video_S7_LF_SelfOrganization.mp4) |
| | Video M1 | Observed vs. simulated longitudinal speed for pNEUMA Motorcycle 189 (Athens) | [Video_M1_pNEUMA_Moto189.mp4](manuscript_videos/Video_M1_pNEUMA_Moto189.mp4) |
| | Video M2 | Observed vs. simulated longitudinal speed for pNEUMA Motorcycle 2126 (Athens) | [Video_M2_pNEUMA_Moto2126.mp4](manuscript_videos/Video_M2_pNEUMA_Moto2126.mp4) |
| **Peer-review videos** | Video R1 | Observed vs. simulated mixed-traffic corridor (Chennai, 100 m moving window) | [Video_R1_Chennai_Corridor_Real_vs_Sim.mp4](reviewer_only_videos/Video_R1_Chennai_Corridor_Real_vs_Sim.mp4) |
| | Video R2 | Individual filtering trajectory comparison for Chennai Motorcycle 630 | [Video_R2_Chennai_Moto630_Filtering.mp4](reviewer_only_videos/Video_R2_Chennai_Moto630_Filtering.mp4) |
| | Video R3 | Continuous lateral adjustments during filtering for Chennai Motorcycle 789 | [Video_R3_Chennai_Moto789_Weaving.mp4](reviewer_only_videos/Video_R3_Chennai_Moto789_Weaving.mp4) |
| **Paired-run data** | Table S1 | Run-level metrics for all ten paired runs behind Appendix D Table D2 | [Table_S1.csv](Table_S1.csv) |

> **Tip:** GitHub does not always stream large `.mp4` files inline; click **View raw** or the download icon on any video page to play locally.

## Display Notes

All times beside individual frames are playback times unless marked as simulation time. Distances are in meters, and longitudinal and lateral axes use separate scales. Vehicle headings are estimated from smoothed trajectory directions for display rather than measured steering angles.

In S2–S6, $a_x$ and $a_y$ denote recorded longitudinal and lateral accelerations, and lane numbers increase from right to left. In S6, $\Delta a$ is the predicted acceleration gain at the indicated decision instant. Front and rear labels give projected longitudinal clearances in the indicated lane; *overlap* means longitudinal projections overlap while vehicles remain laterally separated. A line ending in an arrow extends beyond the cropped view.

In S5, the cross appears at simulation time 1493.2 s (18.00 s of playback), when car 964 enters the solid-line section in L4 instead of L5. R1 shows a 100 m window moving from 15–115 m to 130–230 m.

---

## Five Control Schemes (Video S1)

![S1](previews/Fig_Vid_01_Overview_S1.png)

Queues on the same 15 m approach at simulation time 1344 s (02:04 in S1). Blue, red, and green denote through, left-turn, and right-turn traffic; the vertical red line marks the stop line.

- [Video S1](manuscript_videos/Video_S1_Five_Schemes_Comparison.mp4)

## Motorcycle Maneuvers (Videos S2–S4)

![S2 S3 S4](previews/Fig_Vid_02_Moto_Realism_S2_S3_S4.png)

Available lateral width exceeded the required clearance in S3 (1.89 vs. 1.08 m) and fell short in S4 (1.00 vs. 1.21 m). Acceleration components are longitudinal and lateral; times refer to playback.

- [Video S2](manuscript_videos/Video_S2_Moto_LeftTurn_FullProcess.mp4)
- [Video S3](manuscript_videos/Video_S3_4Lane_Moto_Filtering.mp4)
- [Video S4](manuscript_videos/Video_S4_5Lane_Moto_Constrained.mp4)

## Passenger-Car Lane Changes (Videos S5–S6)

![S5 S6](previews/Fig_Vid_03_LB5L_MOBIL_S5_S6.png)

Lane changes in LB-5L. The red cross marks car 964 entering the solid-line section in L4. Car 923 changes lanes near motorcycle 947 (purple outline). Values below each frame show longitudinal acceleration; times refer to playback.

- [Video S5](manuscript_videos/Video_S5_LB5L_Weaving_Congestion.mp4)
- [Video S6](manuscript_videos/Video_S6_LB5L_Car_MOBIL_LC.mp4)

## Queue Formation and Lateral Self-Organization (Video S7)

![S7](previews/Fig_Vid_04_SelfOrg_S7.png)

Queues at simulation time 1346.4 s (00:02.40 in S7) on the same 15 m approach width. Through vehicles (blue) align to marked lane centers in LB-5L and form staggered rows on the unmarked approach in Eco-LF-MPF.

- [Video S7](manuscript_videos/Video_S7_LF_SelfOrganization.mp4)

## Empirical Validation — Athens pNEUMA (Videos M1–M2)

![M1 M2](previews/Fig_Vid_05a_pNEUMA_M1_M2.png)

Observed (blue) and simulated (dashed orange) speeds for held-out pNEUMA motorcycles using the observed lateral coordinate to isolate longitudinal dynamics.

- [Video M1](manuscript_videos/Video_M1_pNEUMA_Moto189.mp4)
- [Video M2](manuscript_videos/Video_M2_pNEUMA_Moto2126.mp4)

## Empirical Filtering Examples — Chennai (Videos R1–R3, Peer Review Only)

![R1 R2 R3](previews/Fig_Vid_05b_Chennai_ReviewerOnly_R1_R2_R3.png)

Mixed-traffic corridor and two individual motorcycles from Chennai (Kanagaraj et al., 2015). Blue paths show observed trajectories and orange brackets show simulated positions.

- [Video R1](reviewer_only_videos/Video_R1_Chennai_Corridor_Real_vs_Sim.mp4)
- [Video R2](reviewer_only_videos/Video_R2_Chennai_Moto630_Filtering.mp4)
- [Video R3](reviewer_only_videos/Video_R3_Chennai_Moto789_Weaving.mp4)

## Ten-Run Summary Data (Table S1)

[Table_S1.csv](Table_S1.csv) provides the individual paired-run metrics across all ten runs summarized as mean ± SD in Appendix D Table D2:

| Scheme | Throughput (PCU/green) | Matched delay (s) | Fuel (mL/km) | CO₂ (g/km) | NOₓ (mg/km) | Car mismatch (%) |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| LB-M | 50.52 ± 1.58 | 127.5 ± 12.0 | 168.7 ± 9.4 | 377.5 ± 16.2 | 162.2 ± 4.0 | 11.88 ± 2.96 |
| LB-Eco | 50.42 ± 1.36 | 127.5 ± 12.2 | 165.0 ± 9.4 | 372.4 ± 17.5 | 158.8 ± 4.8 | 11.32 ± 2.84 |
| LB-5L | 55.70 ± 1.33 | 110.6 ± 8.4 | 143.5 ± 5.7 | 331.9 ± 10.0 | 147.6 ± 2.6 | 1.38 ± 0.92 |
| LF-MPF | 62.67 ± 1.76 | 80.1 ± 7.3 | 112.9 ± 4.8 | 288.4 ± 9.5 | 140.9 ± 2.5 | 0.03 ± 0.06 |
| **Eco-LF-MPF** | **65.47 ± 1.66** | **63.4 ± 6.4** | **103.9 ± 2.9** | **262.4 ± 7.6** | **129.4 ± 2.1** | **0.01 ± 0.04** |
