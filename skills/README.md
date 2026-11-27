# Skill Library

A collection of reusable engineering and software workflows distilled from projects in this GitHub portfolio. Each skill is an operational playbook: it describes when to use the workflow, required inputs, execution steps, deliverables, validation, and safety boundaries.

## How to use

- Open a skill's `SKILL.md` and provide it to an AI coding agent or engineering teammate as task guidance.
- Treat every workflow as a starting point; adapt it to the target hardware, software versions, data, and operating environment.
- Check the linked source repositories for implementation details. A skill describes a repeatable method; it does not claim that every example project is production-ready.

## Catalogue

| Skill | Domain | Source projects |
|---|---|---|
| [Embedded & IoT Prototyping](embedded-iot-prototyping/SKILL.md) | Embedded / IoT | Tools: Arduino, ESP32, ATmega, Raspberry Pi, Python, serial communication. Source projects: Semi-Autonomous-Weeding-Robot, CupCake, Super-car, web_based_terminal, cosmos. |
| [ESP32 Control & Web Interfaces](esp32-control-and-web-interfaces/SKILL.md) | Embedded Web Control | Tools: ESP32, Arduino/C++, HTML/CSS/JavaScript, WebSocket/HTTP, PWM, motor drivers. Source projects: cosmos, Super-car, Semi-Autonomous-Weeding-Robot, CupCake. |
| [Autonomous Agriculture Rover Engineering](autonomous-agriculture-rover/SKILL.md) | Robotics / Autonomy | Tools: Raspberry Pi, ESP32, Python, IMU, wheel encoders, RGB-D/ToF, FastAPI, WebSocket, Android. Source project: Semi-Autonomous-Weeding-Robot. |
| [Robot Perception, Localization & SLAM](robot-perception-and-slam/SKILL.md) | Robotics / Perception | Tools: Python, OpenCV, IMU, encoders, RGB-D/ToF cameras, SLAM concepts. Source projects: Semi-Autonomous-Weeding-Robot, OpenCV-Deaf. |
| [ROS 2 Robotics Workflows](ros2-robotics-workflows/SKILL.md) | Robotics / Middleware | Tools: ROS 2 Humble, Python, Docker, colcon, RViz2, Gazebo concepts. Source project: ROS_Learning; related robotics work: Semi-Autonomous-Weeding-Robot. |
| [CNC Math Plotting & Motion Workflow](cnc-math-plotter/SKILL.md) | Mechatronics / CNC | Tools: Python, geometry, CNC motion concepts, Telegram integration, microcontroller control. Source projects: CNC-Math-Plotter, CNC_math_plotter. |
| [AI Agent CLI & MCP Workflows](ai-agent-cli-mcp/SKILL.md) | AI / Developer Tools | Tools: Node.js, Python, OpenAI-compatible APIs, MCP, RAG, shell automation. Source projects: Sword-CLI, Terminallm, Agentic_AI_BayazidxMarin. |
| [Local LLM & RAG Systems](local-llm-rag-systems/SKILL.md) | AI / Knowledge Systems | Tools: Ollama, LangChain, LangGraph, ChromaDB, FAISS, embeddings, FastAPI. Source projects: Marin_OS, Learning-Langchain, Agentic_AI_BayazidxMarin, Terminallm. |
| [Multi-Agent Research & Debate Systems](multi-agent-research-debate/SKILL.md) | AI / Research Automation | Tools: FastAPI, LangChain, FAISS, JSONL, document parsing, multi-agent orchestration. Source projects: AI_Debate, Agentic_AI_BayazidxMarin, freellmapi-x-debate-x-agentic-AI. |
| [Compliant Web Data Extraction](compliant-web-data-extraction/SKILL.md) | Automation / Data Engineering | Tools: Python, httpx, Playwright, Scrapling, Parsel, SQLite, Redis. Source project: Web-Scrapper. |
| [Linux System Automation & Remote Operations](linux-system-automation/SKILL.md) | Systems / Linux | Tools: Arch/Debian, Bash, Python, systemd, FastAPI, WebSocket, Docker, Tailscale. Source projects: Marin_OS, Web-Cockpit, CyberPaper, Marin_OS-Uncensored. |
| [Native Desktop Apps & Research Browser Tools](native-desktop-browser-tools/SKILL.md) | Desktop / Product Engineering | Tools: C++, Qt6, QtWebEngine, PySide6, Python, CMake, Linux packaging. Source projects: SwordFish, SwordFish-android, CyberPaper. |
| [Computer Vision & Sign-Language Interfaces](computer-vision-sign-language/SKILL.md) | AI / Computer Vision | Tools: OpenCV, PyTorch, MediaPipe, ONNX, FastAPI, ToF depth cameras, TTS. Source project: OpenCV-Deaf. |
| [Engineering Lab Report Generation & Verification](engineering-lab-report-automation/SKILL.md) | Engineering / Documentation | Tools: Python, FastAPI, LangGraph, ngspice, schemdraw, LaTeX, Tesseract, FreeCAD. Source project: LAB_Expert. |
| [ESP32-CAM FPV RC Vehicle Design](fpv-rc-vehicle-design/SKILL.md) | Mechatronics / Product Design | Tools: ESP32-CAM, FreeCAD, KiCad, Arduino firmware, WebSocket, MJPEG, Li-ion battery/BMS. Source project: Super-car. |
| [On-Device AI & Connected Companion Devices](on-device-ai-iot-companions/SKILL.md) | Mobile AI / IoT | Tools: Kotlin, Jetpack Compose, llama.cpp/JNI, GGUF, Android TTS, BLE, WebSocket, ESP32-S3. Source project: CupCake. |
| [Bootloader & Operating-System Foundations](operating-system-bootloader-foundations/SKILL.md) | Systems / Low-Level | Tools: NASM, x86 real mode, BIOS interrupts, Make, QEMU, disk images. Source project: BHS-OS. |
| [Linux Desktop HUD & Workspace Automation](desktop-hud-workspace-automation/SKILL.md) | Linux Desktop / UI | Tools: Python, PySide6, i3, X11, picom, Graphviz, glava, shell scripts. Source project: CyberPaper. |
| [Engineering Project Documentation & Release](engineering-project-documentation/SKILL.md) | Engineering / Technical Writing | Tools: Markdown, diagrams, GitHub, Python/Node build workflows, test logs. Source projects: across the user's engineering and software repositories. |
| [Engineering Simulation & Control Systems](engineering-simulation-and-control/SKILL.md) | Mechatronics / Control | Tools: MATLAB/Simulink, Python, Octave, PID, DC motor models, circuit simulation. Source context: Lab_Reports, LAB_Expert, CNC-Math-Plotter and mechatronics project work. |
| [Cross-Platform Product Prototyping](multiplatform-product-prototyping/SKILL.md) | Product Engineering / Integration | Tools: Kotlin, Flutter, C++, Qt, React, FastAPI, ESP32, WebSocket, Docker. Source projects: CupCake, SwordFish, SwordFish-android, Super-car, Semi-Autonomous-Weeding-Robot. |

## Commercial and licensing note

These files are portfolio playbooks and may be offered as consulting, implementation, customization, or documentation packages. No price, service availability, warranty, or commercial license is implied by this repository. Review each source project's license and all third-party dependencies before redistributing code or derivative materials. A skill document is not a substitute for testing, certification, or professional sign-off.
