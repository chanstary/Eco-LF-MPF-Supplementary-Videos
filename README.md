# Supplementary Videos: Eco-LF-MPF for Lane-Free Heterogeneous Mixed Traffic

This repository hosts the supplementary simulation and empirical validation videos accompanying the manuscript:

> **Eco-LF-MPF: Hierarchical Motion Planning and Signal-Aware Eco-Driving for Heterogeneous Lane-Free Mixed Traffic at Signalized Intersection Approaches**

All videos are encoded in standard H.264 MP4 format (`yuv420p`) for direct playback in web browsers and standard media players.

---

## 1. Manuscript Supplementary Videos

### 1.1 Five-Scheme Traffic Evolution (`Video S1`)

![Overview of Five Control Schemes](previews/Fig_Vid_01_Overview_S1.png)

| Video | Description | Duration | File |
| :--- | :--- | :---: | :--- |
| **Video S1** | Full five-scheme comparison across the 1200-s evaluation period (`LB-M`, `LB-Eco`, `LB-5L`, `Eco-LF-MPF`, `LF-MPF`; 6x speed, 2K resolution) | 200 s | [Video_S1_Five_Schemes_Comparison.mp4](manuscript_videos/Video_S1_Five_Schemes_Comparison.mp4) |

---

### 1.2 Lane-Based Motorcycle Behavior Verification (`Videos S2–S4`)

![Lane-Based Motorcycle Verification](previews/Fig_Vid_02_Moto_Realism_S2_S3_S4.png)

| Video | Scheme | Description | Duration | File |
| :--- | :---: | :--- | :---: | :--- |
| **Video S2** | LB-5L | Complete motorcycle left-turn process in dense traffic (sequential lane changes from L2 to L5, queue following, solid-line compliance, zero reversals) | 21 s | [Video_S2_Moto_LeftTurn_FullProcess.mp4](manuscript_videos/Video_S2_Moto_LeftTurn_FullProcess.mp4) |
| **Video S3** | LB-M | Inter-vehicle motorcycle filtering in four-lane traffic (3.75-m lanes provide sufficient lateral aperture for safe filtering and stable lane return) | 18 s | [Video_S3_4Lane_Moto_Filtering.mp4](manuscript_videos/Video_S3_4Lane_Moto_Filtering.mp4) |
| **Video S4** | LB-5L | Constrained in-lane motorcycle following in narrow five-lane traffic (3.00-m lanes yield insufficient lateral aperture, preventing unsafe overtaking) | 16 s | [Video_S4_5Lane_Moto_Constrained.mp4](manuscript_videos/Video_S4_5Lane_Moto_Constrained.mp4) |

---

### 1.3 Five-Lane Car Lane Changing and Congestion Mechanics (`Videos S5–S6`)

![LB-5L Car Lane Changing and Weaving](previews/Fig_Vid_03_LB5L_MOBIL_S5_S6.png)

| Video | Scheme | Description | Duration | File |
| :--- | :---: | :--- | :---: | :--- |
| **Video S5** | LB-5L | Cross-corridor weaving friction and queue build-up when a left-turning car is blocked by dense adjacent traffic prior to the solid-line boundary | 20 s | [Video_S5_LB5L_Weaving_Congestion.mp4](manuscript_videos/Video_S5_LB5L_Weaving_Congestion.mp4) |
| **Video S6** | LB-5L | Passenger-car MOBIL discretionary lane change around a slow motorcycle once a safe adjacent gap opens | 20 s | [Video_S6_LB5L_Car_MOBIL_LC.mp4](manuscript_videos/Video_S6_LB5L_Car_MOBIL_LC.mp4) |

---

### 1.4 Lane-Free Staggered Self-Organization (`Video S7`)

![Lane-Free Staggered Self-Organization](previews/Fig_Vid_04_SelfOrg_S7.png)

| Video | Schemes | Description | Duration | File |
| :--- | :---: | :--- | :---: | :--- |
| **Video S7** | LB-5L vs. Eco-LF-MPF | Synchronized intersection-entrance comparison (`x in [740, 865] m`, 1x real-time) contrasting fixed five-lane alignment against continuous staggered self-organization | 20 s | [Video_S7_LF_SelfOrganization.mp4](manuscript_videos/Video_S7_LF_SelfOrganization.mp4) |

---

### 1.5 Empirical Trajectory Replays — Athens pNEUMA Dataset (`Videos M1–M2`, Section 4.3)

![pNEUMA Empirical Motorcycle Replays](previews/Fig_Vid_05a_pNEUMA_M1_M2.png)

| Video | Dataset | Description | Duration | File |
| :--- | :---: | :--- | :---: | :--- |
| **Video M1** | pNEUMA (25 Hz) | Observed vs. calibrated IAM replay of Motorcycle #189 (Fig. 10 case; urban filtering and overtaking, `RMSE_x = 0.68 m`) | 23 s | [Video_M1_pNEUMA_Moto189.mp4](manuscript_videos/Video_M1_pNEUMA_Moto189.mp4) |
| **Video M2** | pNEUMA (25 Hz) | Observed vs. calibrated IAM replay of Motorcycle #2126 (queue approach, restart, and lateral adjustment, `RMSE_x = 0.20 m`) | 25 s | [Video_M2_pNEUMA_Moto2126.mp4](manuscript_videos/Video_M2_pNEUMA_Moto2126.mp4) |

---

## 2. Additional Empirical Validation for Peer Review (`Videos R1–R3`, Reviewer-Only)

The videos below provide supplementary empirical validation on the Chennai mixed-traffic corridor dataset (Kanagaraj et al., 2015; 573 motorcycles) prepared exclusively for the peer-review response.

![Chennai Mixed-Traffic Empirical Validation](previews/Fig_Vid_05b_Chennai_ReviewerOnly_R1_R2_R3.png)

| Video | Dataset | Description | Duration | File |
| :--- | :---: | :--- | :---: | :--- |
| **Video R1** | Chennai | Synchronized 215-m corridor replay comparing observed mixed traffic with the calibrated 2D IAM (`median lateral RMSE = 0.18 m`) | 25 s | [Video_R1_Chennai_Corridor_Real_vs_Sim.mp4](reviewer_only_videos/Video_R1_Chennai_Corridor_Real_vs_Sim.mp4) |
| **Video R2** | Chennai | Focal Motorcycle #630 executing tight inter-vehicle gap filtering (`RMSE_y = 0.29 m`) | 15 s | [Video_R2_Chennai_Moto630_Filtering.mp4](reviewer_only_videos/Video_R2_Chennai_Moto630_Filtering.mp4) |
| **Video R3** | Chennai | Focal Motorcycle #789 executing continuous cross-corridor lateral weaving (`2D RMSE = 0.74 m`) | 14 s | [Video_R3_Chennai_Moto789_Weaving.mp4](reviewer_only_videos/Video_R3_Chennai_Moto789_Weaving.mp4) |
