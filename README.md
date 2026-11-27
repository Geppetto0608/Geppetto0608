<div align="center">

# Hyeongjun Park · Geppetto0608

### AI · Robotics · Control Systems · Autonomous Intelligence

**Integrated M.S.-Ph.D. Student in Artificial Intelligence at Hanyang University**
**[UNICON Lab](https://unicon.hanyang.ac.kr/) (Unmanned & Intelligent Systems Control Laboratory, Advisor: Prof. Changmook Kang)**

I build learning-based robotic systems that connect
**simulation, optimization, control, and real-world deployment.**

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-Geppetto0608-111111?style=for-the-badge\&logo=github)](https://github.com/Geppetto0608)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0005--5072--2807-111111?style=for-the-badge\&logo=orcid)](https://orcid.org/0009-0005-5072-2807)
[![Lab](https://img.shields.io/badge/UNICON_Lab-Hanyang-111111?style=for-the-badge)](https://unicon.hanyang.ac.kr/members)
[![Email](https://img.shields.io/badge/Email-phj990608%40hanyang.ac.kr-111111?style=for-the-badge\&logo=gmail)](mailto:phj990608@hanyang.ac.kr)
[![Profile Views](https://komarev.com/ghpvc/?username=Geppetto0608\&style=for-the-badge\&color=111111)](https://github.com/Geppetto0608)

</div>

---

## About Me

I am an Integrated M.S.-Ph.D. student (since Sep. 2025) in the Department of Artificial Intelligence at Hanyang University, Seoul, working in the **UNICON Lab**.

My research focuses on robotics, sensors, VLA, reinforcement learning, and autonomous driving — motion/behavior prediction, learning-based planning and control, and simulation. I care about systems that move beyond isolated algorithms: from **simulation and optimization** to **ROS2-based deployment**, **edge AI**, and **real-world robot experiments**.

```text
Robotics AI · Control · VLA/VLM · RL · ROS2 · UAVs · Sensor Optimization · Autonomous Driving · Edge Systems
```

---

## Research & Engineering Interests

| Area                                    | Focus                                                                 |
| --------------------------------------- | --------------------------------------------------------------------- |
| **Robotics & Autonomous Systems**       | ROS2, robot software architecture, real-world deployment              |
| **AI Control & Reinforcement Learning** | learning-based control, policy learning, adaptive systems             |
| **Vision-Language-Action Models**       | robot manipulation, imitation learning, VLA/VLM-based control         |
| **Autonomous Driving**                  | motion/behavior prediction, learning-based planning & control, VLM context priors |
| **UAV Dynamics Learning**               | few-shot adaptation, residual learning, simulation-to-target transfer |
| **Sensor Placement Optimization**       | LiDAR deployment, MILP, Greedy, IQL/MAPPO, infrastructure sensing     |
| **Edge AI Systems**                     | Jetson, Android interfaces, real-time monitoring, Wi-Fi streaming     |

---

## Publications

### Journals

1. **H. Park** and C. Kang, "Excitation-Aware Source Selection for Recursive Rollout Prediction of Reduced-Order PX4 SITL UAV Responses under Maneuver Shift," *International Journal of Control, Automation and Systems (IJCAS)*, 2026. **[SCIE, 1st author]** [[DOI]](https://doi.org/10.1007/s12555-026-00231-2)
2. G. Song, **H. Park**, G. Kim, M. Kim, and C. Kang, "Risk-Conditioned Longitudinal–Lateral Authority Allocation with Offline Vision-Language Context Priors for Autonomous Driving," *Engineering Applications of Artificial Intelligence (EAAI)*, 2026. **[SCIE, under review]**
3. J. Kim, M. Kim, **H. Park**, D. Kim, H. Jang, T. Kim, and C. Kang, "A Study on Efficient Optimization Methods for Low-cost 3D LiDAR-based Object Detection," *Journal of Institute of Control, Robotics and Systems*, vol. 32, no. 1, pp. 22–28, 2026. **[KCI]** [[DOI]](https://doi.org/10.5302/J.ICROS.2026.25.0210)

### Conferences

4. **H. Park** and C. Kang, "Information-Aware Source Selection for Open-Loop Drone Response Prediction," *ICCAS 2026*, Oct. 2026. **[International, 1st author]**
5. **H. Park** and C. Kang, "Cooperative Multi-LiDAR Deployment using Decentralized Multi-Agent Reinforcement Learning," *ICAIIC 2026*, Feb. 2026. **[International, 1st author, Oral]**
6. **박형준**, 강창묵, "도로 환경 다중 3D LiDAR 배치를 위한 후보 기반 최적화," *CICS 2026 추계*, Nov. 2026. **[Domestic, 1st author, Oral]**
7. **박형준**, 강창묵, "분산 다중 에이전트 강화학습을 통한 최적 다중 LiDAR 배치," *CICS 2025*, pp. 238–239, Oct. 2025. **[Domestic, 1st author]**
8. 전혜림, **박형준**, 송기훈, 강창묵, "A Feasibility Study on Spherical Attention-Based Camera–LiDAR Sensor Fusion Model for Autonomous Driving," *대한전기학회 하계학술대회*, Jul. 2026. **[Domestic]**
9. 이준혁, 송기훈, 송현욱, 안양진, **박형준**, 강창묵, "LoRA 파인튜닝과 양자화를 활용한 경량 Vision–Language Model의 객체 선택 성능 평가," *CICS 2026 춘계*, Apr. 2026. **[Domestic]**

### Patents

- **박형준**, 강창묵, "교통사고 과실비율 산출 장치 및 방법," KR Patent Application 10-2026-0052790, Mar. 2026.

---

## Awards

| Date | Award |
| ---- | ----- |
| 2026.11 | **AP Systems Claude Code Mini Hackathon** — Category Award |
| 2026.10 | **PAC 2026 (Physical AI Challenge)** — HD Hyundai Robotics Award (Team UNIX, teaching-less painting path generation) |
| 2026 | **POSCO WX 2026 Hackathon** — Team Winner & Mentoring Excellence Award |

---

## Research & Projects

### Few-shot UAV Dynamics Learning under Maneuver Shift
Data-efficient drone response prediction using source selection, residual learning, and few-shot target adaptation. *(IJCAS 2026, ICCAS 2026)*

* PX4 SITL + Gazebo / MATLAB simulation data — flight-log pipeline of ~19k transitions
* Reduced-order UAV dynamics modeling
* Excitation-aware source selection for transfer learning (5,303 selected transitions)
* Ridge-based open-loop recursive rollout prediction over 25–800 steps
* Residual adaptation with limited target data

### [3D LiDAR Optimal Deployment](https://github.com/Geppetto0608/3D-LiDAR-optimal-deployment)
Optimization-based multi-LiDAR placement for road environments and autonomous infrastructure sensing. *(ICAIIC 2026, CICS 2025/2026)*

* Open3D ray-casting visibility analysis (30 m, 360° × 26.9° FoV)
* Coverage-based deployment evaluation
* Comparison between mathematical optimization (**MILP**, **Greedy**, candidate-based) and learning-based approaches
* Decentralized MARL: IQL reaches 89.4% mean coverage; constrained MAPPO reaches **99.64 ± 0.28%** at K=5 with all constraints satisfied (5/5)

### VLM-Prior Authority Allocation for Level-3 Driving
Offline VLM context weights for risk estimation, allocating control between longitudinal (CTG + MPC) and lateral (DLQR + RL residual) controllers.

### Motion Prediction for Autonomous Driving
PyTorch Transformer encoder for multi-agent future trajectory prediction using agent history and HD-map context.

### Multi-LiDAR Mobile Robot Localization
3× RoboSense 3D LiDAR + IMU on ROS: extrinsic calibration, FAST-LIO, PTP time synchronization, and timestamp error diagnosis.

### ROS2 Autonomous Wheelchair
ROS2/Nav2-based autonomous navigation with LiDAR sensor integration, connected to the Edge Mobility Monitor for remote supervision.

### [Edge Mobility Monitor](https://github.com/Geppetto0608/edge-mobility-monitor)
Real-time **Jetson–Android monitoring system** for mobility platforms.

* ROS2-based status monitoring
* Android UI for edge device visualization
* Wi-Fi communication and real-time video streaming pipeline
* Jetson-based edge AI integration

### VLA / LeRobot Robot Arm Manipulation
Robot manipulation experiments using **uFactory Lite6**, **Isaac Sim**, and real-world demonstrations.

* ROS2-based Lite6 control
* Camera-based pick-and-place demonstrations collected as LeRobot datasets
* Imitation learning and Vision-Language-Action policy training
* Simulation-to-real manipulation pipeline

### [YOLO Example](https://github.com/Geppetto0608/YOLO-example)
Computer-vision learning examples covering YOLO detection, segmentation, Google Colab webcam inference, YouTube video inference, and VLM analysis.

* KITTI-format label conversion and YOLO training workflow
* Real-time Colab webcam inference examples
* VLM-based image understanding workflow

### Other Public Repositories
- [GLIM Mapping for ROS2](https://github.com/Geppetto0608/glim_with_mapping_ros_2_ros2) — RoboSense ROS1 bag conversion, dual-LiDAR TF merging, GLIM mapping, PCD/PGM export
- [Open-CV Class](https://github.com/Geppetto0608/Open-CV_Class) — OpenCV and ROS computer vision class materials

> Public repositories and reproducible artifacts for the UAV, VLA, and autonomous-driving work are to be added.

**Industry & lab projects:** nano-mobility field demonstration, snow-removal robot (Seoul Facilities Corporation), smart glasses, and more.

---

## Teaching & Mentoring

- **Technical Tutor, TeamSparta (Sparta AX) / Corporate Instructor, Elice**
  - HL Mando · HL Klemove IVS (5th cohort): YOLO, computer vision, Gazebo autonomous driving
  - Hyundai Group AX Leaders; Hyundai Capital & Hyundai Motor corporate courses (TA); Hyosung Copilot Leaders & PBL; Shinsegae DF AI Bootcamp; Nexen Tire AI training
- ROS hands-on training at Incheon National University; VLA mentoring at Zero-Base
- Freelance development: PyTorch training/inference, OpenCV/YOLO, LLM/VLM features, ROS1/ROS2 navigation debugging, Jetson edge AI, web/Android–robot integration

---

## Tech Stack

<div align="center">

### Languages

![Python](https://img.shields.io/badge/Python-111111?style=for-the-badge\&logo=python)
![C++](https://img.shields.io/badge/C++-111111?style=for-the-badge\&logo=cplusplus)
![MATLAB](https://img.shields.io/badge/MATLAB-111111?style=for-the-badge)
![Java](https://img.shields.io/badge/Java-111111?style=for-the-badge\&logo=openjdk)
![Kotlin](https://img.shields.io/badge/Kotlin-111111?style=for-the-badge\&logo=kotlin)

### AI / ML

![PyTorch](https://img.shields.io/badge/PyTorch-111111?style=for-the-badge\&logo=pytorch)
![OpenCV](https://img.shields.io/badge/OpenCV-111111?style=for-the-badge\&logo=opencv)
![YOLO](https://img.shields.io/badge/YOLO-111111?style=for-the-badge)
![LeRobot](https://img.shields.io/badge/LeRobot-111111?style=for-the-badge\&logo=huggingface)

### Robotics / Simulation

![ROS2](https://img.shields.io/badge/ROS1%2FROS2-111111?style=for-the-badge\&logo=ros)
![PX4](https://img.shields.io/badge/PX4_SITL-111111?style=for-the-badge)
![Gazebo](https://img.shields.io/badge/Gazebo-111111?style=for-the-badge)
![Isaac Sim](https://img.shields.io/badge/Isaac_Sim-111111?style=for-the-badge\&logo=nvidia)
![Open3D](https://img.shields.io/badge/Open3D-111111?style=for-the-badge)

### Systems / Hardware

![NVIDIA Jetson](https://img.shields.io/badge/NVIDIA_Jetson-111111?style=for-the-badge\&logo=nvidia)
![CUDA](https://img.shields.io/badge/CUDA-111111?style=for-the-badge\&logo=nvidia)
![Docker](https://img.shields.io/badge/Docker-111111?style=for-the-badge\&logo=docker)
![Android](https://img.shields.io/badge/Android-111111?style=for-the-badge\&logo=android)
![Ubuntu](https://img.shields.io/badge/Ubuntu-111111?style=for-the-badge\&logo=ubuntu)
![Linux](https://img.shields.io/badge/Linux-111111?style=for-the-badge\&logo=linux)
![Git](https://img.shields.io/badge/Git-111111?style=for-the-badge\&logo=git)

</div>

**Also:** LLM/VLM, LoRA fine-tuning & quantization, RL (IQL, DQN, MAPPO), Nav2, SLAM/Localization, FAST-LIO, TF2, point cloud processing, sensor calibration, PTP sync, RoboSense LiDAR, IMU, uFactory Lite6

---

## Currently Working On

```text
> Data-efficient UAV response prediction under maneuver shift
> VLA-based robot arm manipulation (LeRobot, Lite6)
> Multi-LiDAR / multi-sensor deployment optimization with MARL
> VLM-informed control authority allocation for autonomous driving
> ROS2-based autonomous mobility systems
> Jetson-based real-time robot monitoring
```

---

## Repository Focus

<div align="center">

| Project Type           | Keywords                                           |
| ---------------------- | -------------------------------------------------- |
| **Robotics Software**  | ROS2, Jetson, Android, real-time monitoring        |
| **Autonomous Systems** | LiDAR placement, UAV dynamics, sensor optimization, motion prediction |
| **Learning Systems**   | RL, VLA/VLM, residual learning, imitation learning |
| **Simulation**         | Isaac Sim, PX4, Gazebo, MATLAB, vehicle simulation |

</div>

---

## GitHub Stats

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=Geppetto0608&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117&cache_seconds=86400" height="165"/>

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Geppetto0608&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117&cache_seconds=86400" height="165"/>

<br/><br/>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=Geppetto0608&theme=tokyonight&hide_border=true&background=0D1117" height="165"/>

</div>

---

## Contact

* GitHub: [@Geppetto0608](https://github.com/Geppetto0608)
* ORCID: [0009-0005-5072-2807](https://orcid.org/0009-0005-5072-2807)
* Lab: [UNICON Lab, Hanyang University](https://unicon.hanyang.ac.kr/)
* Email: [phj990608@hanyang.ac.kr](mailto:phj990608@hanyang.ac.kr)

---

<div align="center">

### Building robotic intelligence from simulation to real-world systems.

</div>
