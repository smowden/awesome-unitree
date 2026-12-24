# Awesome Unitree [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated, code-first list of SDKs, non-EDU WebRTC drivers, ROS 2 stacks, MCP servers, AI agents, whole-body RL controllers, simulation tools, and Hugging Face checkpoints for [Unitree Robotics](https://www.unitree.com/) platforms — including **G1**, **R1**, **H1 / H2**, **Go2 / Go2W**, **B2**, and **As2**.

Unlike paper-only indexes, this list focuses strictly on runnable code, deployable stacks, hardware tools, and downloadable model weights.

## Contents

- [Official SDKs, Simulation & RL](#official-sdks-simulation--rl)
- [Non-EDU WebRTC Control & Browser GUIs](#non-edu-webrtc-control--browser-guis)
- [AI Agents, Voice, LLMs & MCP Servers](#ai-agents-voice-llms--mcp-servers)
- [Unitree G1 Humanoid (WBC, RL, Teleop & SLAM)](#unitree-g1-humanoid-wbc-rl-teleop--slam)
- [Unitree R1 Humanoid](#unitree-r1-humanoid)
- [Unitree Go2 & Go2W Quadrupeds (ROS 2 & SLAM)](#unitree-go2--go2w-quadrupeds-ros-2--slam)
- [Pretrained Models & Datasets (Hugging Face)](#pretrained-models--datasets-hugging-face)
- [Official Docs & Communities](#official-docs--communities)

## Official SDKs, Simulation & RL

- [unitreerobotics/unitree_sdk2](https://github.com/unitreerobotics/unitree_sdk2) - Official C++ SDK2 built on CycloneDDS for G1, Go2, B2, H1, and newer platforms.
- [unitreerobotics/unitree_sdk2_python](https://github.com/unitreerobotics/unitree_sdk2_python) - Official Python interface for Unitree SDK2.
- [unitreerobotics/unitree_ros2](https://github.com/unitreerobotics/unitree_ros2) - Official ROS 2 interface and message definitions for SDK2 robots.
- [unitreerobotics/unitree_mujoco](https://github.com/unitreerobotics/unitree_mujoco) - Official MuJoCo physics simulator compatible with SDK2 communication protocols.
- [unitreerobotics/unitree_rl_lab](https://github.com/unitreerobotics/unitree_rl_lab) - Official reinforcement learning framework for Unitree robots built on NVIDIA Isaac Lab.
- [unitreerobotics/unitree_rl_mjlab](https://github.com/unitreerobotics/unitree_rl_mjlab) - Official MuJoCo-based (`mjlab`) reinforcement learning pipeline for Unitree robots.
- [unitreerobotics/unitree_rl_gym](https://github.com/unitreerobotics/unitree_rl_gym) - Official Isaac Gym / MuJoCo reinforcement learning locomotion suite.
- [unitreerobotics/unitree_sim_isaaclab](https://github.com/unitreerobotics/unitree_sim_isaaclab) - Official NVIDIA Isaac Lab simulation environments for Unitree platforms.
- [unitreerobotics/unitree_lerobot](https://github.com/unitreerobotics/unitree_lerobot) - Official LeRobot adaptation for collecting data and training imitation-learning policies on Unitree G1 with dexterous hands.
- [unitreerobotics/xr_teleoperate](https://github.com/unitreerobotics/xr_teleoperate) - Official XR-headset whole-body and manipulation teleoperation for Unitree humanoids.
- [unitreerobotics/unitree_robotskills](https://github.com/unitreerobotics/unitree_robotskills) - Official zero-training skill framework enabling G1-D, R1-D, and R1-7A robots to execute open-world physical tasks with frontier AI models.
- [unitreerobotics/unifolm-world-model-action](https://github.com/unitreerobotics/unifolm-world-model-action) - Official UnifoLM World-Model-Action repository.
- [unitreerobotics/unifolm-vla](https://github.com/unitreerobotics/unifolm-vla) - Official UnifoLM Vision-Language-Action repository.
- [unitreerobotics/unitree_model](https://github.com/unitreerobotics/unitree_model) - Official URDF, MJCF, and mesh robot models.
- [unitreerobotics/point_lio_unilidar](https://github.com/unitreerobotics/point_lio_unilidar) - Official Point-LIO LiDAR-inertial odometry implementation for Unitree L1/L2 LiDARs.
- [unitreerobotics/unilidar_sdk](https://github.com/unitreerobotics/unilidar_sdk) - Official SDK for Unitree 4D LiDAR sensors.

## Non-EDU WebRTC Control & Browser GUIs

Tools for controlling Air / Basic / Pro units over Wi-Fi WebRTC (or visualizing/controlling SDK2 robots in a browser) without requiring EDU firmware.

- [legion1581/unitree_webrtc_connect](https://github.com/legion1581/unitree_webrtc_connect) - Python WebRTC driver supporting Go2, As2, R1, G1, and H2 over local Wi-Fi or remote relay.
- [legion1581/unitree_webrtc_sdk](https://github.com/legion1581/unitree_webrtc_sdk) - High-level Python WebRTC SDK built for Go2, As2, R1, G1, and H2.
- [legion1581/unitree_ui](https://github.com/legion1581/unitree_ui) - Browser-based control dashboard for Unitree Go2, As2, G1, R1, and H2.
- [legion1581/unitree-mujoco-web](https://github.com/legion1581/unitree-mujoco-web) - Run Unitree RL policies directly in the browser via MuJoCo WASM, `onnxruntime-web`, and Three.js (Go2, G1, R1, As2, H2).
- [ershui2500/UniRoboGui](https://github.com/ershui2500/UniRoboGui) - Open-source Web GUI and SDK2 dashboard for G1, R1, Go2, and A2 covering telemetry, SLAM/Nav, Mid-360 point clouds, D435i, 29-DoF joint debugging, and ASR/TTS/LLM integration.
- [tfoldi/go2-webrtc](https://github.com/tfoldi/go2-webrtc) - WebRTC control API for Unitree Go2 robots.
- [weidaodeyinghuaji/Go2-Pro-Windows-Controller](https://github.com/weidaodeyinghuaji/Go2-Pro-Windows-Controller) - Windows desktop controller for Go2 Pro with WebRTC, live video, person detection, and automated workflows.
- [z4ziggy/z4rtc](https://github.com/z4ziggy/z4rtc) - Command-line WebRTC controller for Unitree G1 and Go2.
- [a-bissell/UnLeash-Lite](https://github.com/a-bissell/UnLeash-Lite) - WebRTC utility for Go2 firmware 1.1.7–1.1.15.

## AI Agents, Voice, LLMs & MCP Servers

- [dimensionalOS/dimos](https://github.com/dimensionalOS/dimos) - Agentic robotics OS for controlling humanoids and quadrupeds in natural language with multimodal camera/LiDAR input.
- [lpigeon/unitree-go2-mcp-server](https://github.com/lpigeon/unitree-go2-mcp-server) - Model Context Protocol (MCP) server for commanding Unitree Go2 via LLMs.
- [drtikov/microbrainsforagents](https://github.com/drtikov/microbrainsforagents) - Deterministic sub-2ms safety gate and MCP/A2A runtime proxy for ROS 2, Unitree, and NVIDIA Isaac agents.
- [Black-AI-Inc/robotune](https://github.com/Black-AI-Inc/robotune) - AI-agent MCP server and real-time SDK for tuning robot arm control parameters with versioned rollback (defaults to Unitree R1-7A + DEX1-1).
- [ros-claw/unitree-sdk2-mcp](https://github.com/ros-claw/unitree-sdk2-mcp) - MCP server bridging LLM agents to Unitree robots over DDS/SDK2 (G1, Go2, H1, B2, A2, R1).
- [ros-claw/unitree-mujoco-mcp](https://github.com/ros-claw/unitree-mujoco-mcp) - MuJoCo simulation MCP server for Unitree robots (G1, Go2, H1, B2, A2, R1).
- [Proptonomy/unitree-r1-ai](https://github.com/Proptonomy/unitree-r1-ai) - Control a Unitree R1 humanoid from a laptop, Claude Code/Codex via MCP, or webcam pose mimicking.
- [wso2-incubator/unitree-go2-realtime-agent](https://github.com/wso2-incubator/unitree-go2-realtime-agent) - Real-time voice AI agent for Unitree Go2 EDU combining OpenAI Realtime API and SDK2.
- [grasp-lyrl/unitree_go2w_agent_sdk](https://github.com/grasp-lyrl/unitree_go2w_agent_sdk) - Agent-friendly unified perception, planning, and control SDK for the wheeled Unitree Go2W.
- [maxhawksby/go2-fusion](https://github.com/maxhawksby/go2-fusion) - Go2 ROS 2 stack fusing `go2_ros2_sdk` with LLM-guided ROS 2 navigation.
- [Orboh/Fleetseek](https://github.com/Orboh/Fleetseek) - Self-hosted skill and debug experience sharing platform for Unitree G1 agents with `pgvector` search and LeRobot / Hugging Face Hub sync.

## Unitree G1 Humanoid (WBC, RL, Teleop & SLAM)

- [abizovnuralem/go2_omniverse](https://github.com/abizovnuralem/go2_omniverse) - NVIDIA Isaac Sim / Isaac Lab integration for Unitree G1 and Go2.
- [deepglint/FAST_LIO_LOCALIZATION_HUMANOID](https://github.com/deepglint/FAST_LIO_LOCALIZATION_HUMANOID) - LiDAR localization stack tailored for humanoids such as Unitree G1.
- [linden713/humanoid_amp](https://github.com/linden713/humanoid_amp) - Adversarial Motion Priors (AMP) training in Isaac Lab for Unitree G1.
- [fuyichen0725/blinkmimic](https://github.com/fuyichen0725/blinkmimic) - Whole-body motion tracking trainer for Unitree G1 running in ~3 minutes on a single GPU.
- [nico-bohlinger/xmimic](https://github.com/nico-bohlinger/xmimic) - JAX world-model rebuild of BlinkMimic for sub-minute Unitree G1 whole-body motion tracking.
- [Huy-Quang-Dao/instantTrack](https://github.com/Huy-Quang-Dao/instantTrack) - Fast `mjlab` whole-body motion tracking for Unitree G1 on a single GPU.
- [NPCLEI/KungFuAthleteBot](https://github.com/NPCLEI/KungFuAthleteBot) - Martial arts motion dataset (848 clips), retargeting, PPO/FastSAC RL pipeline, fall recovery, and sim-to-real deployment for Unitree G1.
- [hucebot/g1pilot](https://github.com/hucebot/g1pilot) - ROS 2 package for controlling and integrating Unitree G1.
- [mujocolab/g1_spinkick_example](https://github.com/mujocolab/g1_spinkick_example) - Example `mjlab` pipeline training a Unitree G1 double spin kick.
- [jiachengliu3/OpenWBC](https://github.com/jiachengliu3/OpenWBC) - VR-based whole-body teleoperation and VLA data collection system for Unitree G1.
- [AgentExams/OlympicBench](https://github.com/AgentExams/OlympicBench) - 19-event MuJoCo benchmark suite for evaluating Unitree G1 humanoid agents against human world records.
- [kobakaku/humanoid-hack-tokyo-3-sorting](https://github.com/kobakaku/humanoid-hack-tokyo-3-sorting) - Physical Unitree G1 + Dex1-1 bin-sorting pipeline (Claude VLM, SAM3, GraspGenX, cuRobo, browser `viser` teleop) with Orin NX, Jetson Thor, `rt/arm_sdk`, and WCH `ch343` gripper setup runbooks.
- [KAENZAN/g1-box-label-check](https://github.com/KAENZAN/g1-box-label-check) - Simulation-trained X-VLA-0.9B fingertip box-rotation policy, TensorRT Jetson Orin deployment (83 ms/step, 250 Hz DDS), RapidOCR pipeline, and exact-mesh G1 torso self-collision auditor.
- [team-WAZA/g1-teleop-console](https://github.com/team-WAZA/g1-teleop-console) - Browser launcher, state-watchdog safety patches, loopback mock G1, `AGENTS.md`, and multi-ID (`0-14`) RS-485 hand server for Quest 3 + `xr_teleoperate` on Unitree G1 with Dex1-1 grippers.
- [Orboh/TWIST2-G1](https://github.com/Orboh/TWIST2-G1) - Onboard Jetson Orin NX teleoperation stack for Unitree G1 pairing Amazing Hand control, Kondo B3M neck servos, and ZED Mini to Pico Ultra video streaming.
- [GAI-313/humanoid_hackathon_env](https://github.com/GAI-313/humanoid_hackathon_env) - Cross-platform (`linux-64`, `osx-arm64`, `osx-64`, `win-64`) one-command `pixi` environment for `unitree_sdk2_python` pinning prebuilt `cyclonedds==0.10.2` on Python 3.10 for G1 and R1 hardware.

## Unitree R1 Humanoid

- [cooplabs/spur](https://github.com/cooplabs/spur) - Open-source C++ real-time controller, ~10ms hot-standby safety guard, and system-identified MuJoCo simulator for Unitree R1 with dual Dex3-1 hands.
- [Syszhao/Unitree_R1_WALK](https://github.com/Syszhao/Unitree_R1_WALK) - R1 walking policy trained with `unitree_rl_lab`.
- [lizuju/unitree-r1-a7-linker-o6](https://github.com/lizuju/unitree-r1-a7-linker-o6) - Unofficial Unitree R1-A7 and Linker Hand O6 integration for Isaac Lab and XR teleoperation.
- *Also see cross-model R1 tools above:* `unitreerobotics/unitree_robotskills`, `legion1581/unitree_webrtc_connect`, `legion1581/unitree_ui`, `Black-AI-Inc/robotune`, `Proptonomy/unitree-r1-ai`, and `GAI-313/humanoid_hackathon_env`.

## Unitree Go2 & Go2W Quadrupeds (ROS 2 & SLAM)

- [abizovnuralem/go2_ros2_sdk](https://github.com/abizovnuralem/go2_ros2_sdk) - Unofficial ROS 2 SDK supporting Go2 Air, Pro, and EDU over WebRTC and CycloneDDS.
- [Sayantani-Bhattacharya/unitree_go2_nav](https://github.com/Sayantani-Bhattacharya/unitree_go2_nav) - SLAM and autonomous navigation package for Go2 over ROS 2.
- [YasiruDEX/Go2-Dynamic-Inspection](https://github.com/YasiruDEX/Go2-Dynamic-Inspection) - Unofficial ROS 2 SDK with 3D LiDAR inspection support for Go2 Air/Pro/EDU.
- [darshmenon/quadruped-robotics-stack](https://github.com/darshmenon/quadruped-robotics-stack) - Complete Go2 stack with PPO locomotion (MuJoCo/Gazebo Harmonic), ROS 2 CHAMP/NMPC walkers, stair climbing, and 3D LiDAR SLAM.
- [ditoec/go2-ros2-sdk](https://github.com/ditoec/go2-ros2-sdk) - ROS 2 SDK for Go2 Air/Pro/EDU bundling WebRTC/CycloneDDS, Nav2, SLAM, LiDAR, camera, YOLO detection, and multi-robot support.
- [lez666/Unitree-Go2-GestureDetection](https://github.com/lez666/Unitree-Go2-GestureDetection) - MediaPipe hand-gesture control using the Go2 Python SDK.
- [hyuns-git/Go2_OrinNano_Setup](https://github.com/hyuns-git/Go2_OrinNano_Setup) - Step-by-step Unitree Go2 SDK and ROS 2 setup guide for NVIDIA Jetson Orin Nano.

## Pretrained Models & Datasets (Hugging Face)

- [unitreerobotics on Hugging Face](https://huggingface.co/unitreerobotics) - Official Unitree organization hosting G1 manipulation datasets, USD sim assets, and UnifoLM checkpoints.
- [unitreerobotics/UnifoLM-WMA-0-Base](https://huggingface.co/unitreerobotics/UnifoLM-WMA-0-Base) - Official UnifoLM World-Model-Action base checkpoint.
- [unitreerobotics/UnifoLM-VLA-Base](https://huggingface.co/unitreerobotics/UnifoLM-VLA-Base) - Official UnifoLM Vision-Language-Action base checkpoint.
- [unitreerobotics/UnifoLM-WLA-1.0-Base](https://huggingface.co/unitreerobotics/UnifoLM-WLA-1.0-Base) - Official UnifoLM WLA 1.0 base checkpoint.
- [lerobot/unitree-g1-mujoco](https://huggingface.co/lerobot/unitree-g1-mujoco) - LeRobot Unitree G1 MuJoCo model checkpoint.
- [nvidia/agile_wbc_unitree_h2](https://huggingface.co/nvidia/agile_wbc_unitree_h2) - NVIDIA agile whole-body control checkpoint for Unitree H2.
- [unitreerobotics/unitree_sim_isaaclab_usds](https://huggingface.co/datasets/unitreerobotics/unitree_sim_isaaclab_usds) - Official USD scene and robot assets for `unitree_sim_isaaclab`.
- [unitreerobotics/G1_Dex3_ToastedBread_Dataset](https://huggingface.co/datasets/unitreerobotics/G1_Dex3_ToastedBread_Dataset) - Official G1 + Dex3-1 bimanual manipulation dataset.
- [borisww/g1-box-turn-sim](https://huggingface.co/datasets/borisww/g1-box-turn-sim) - Isaac Lab simulation episodes and fine-tuned X-VLA-0.9B checkpoints for Unitree G1 four-sided box rotation (`KAENZAN/g1-box-label-check`).

## Official Docs & Communities

- [Unitree Documentation Center](https://support.unitree.com/) - Official SDK2, hardware, network, and firmware manuals.
- [Unitree WebRTC vs. Jailbreak vs. EDU Guide (HumanoidHacker)](https://humanoidhacker.dev/unitree/non-edu-webrtc-guide/) - Compatibility matrix across Go2, G1, and R1 tiers with a Python WebRTC smoke test and [Go2 ROS 2 SLAM guide](https://humanoidhacker.dev/use-cases/unitree-go2-ros2-mapping/).
- [Unitree Robotics GitHub](https://github.com/unitreerobotics) - Official open-source organization.
- [Orboh/g1-handbook-jp](https://github.com/Orboh/g1-handbook-jp) - Japanese Obsidian Vault translation of the Unitree G1 SDK Development Guide.
- [r/unitree](https://www.reddit.com/r/unitree/) - Unofficial community subreddit for Go2, G1, R1, H1, and Unitree hardware mods.
- [r/UnitreeG1](https://www.reddit.com/r/UnitreeG1/) - Dedicated community subreddit for Unitree G1 developers and owners.

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc0.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related or neighboring rights to this work. See [LICENSE](LICENSE) for details.
