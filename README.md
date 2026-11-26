<div align="center">

# ⬡ Ahmed Bahgat (`@Ahmed-codes1`)

### **AI Systems Architect · Full-Stack & Desktop Engineer · Computer Science @ AIU**

[![Architecture](https://img.shields.io/badge/FLAGSHIP_OS-J.A.R.V.I.S._GENESIS_V4.1-1F8FFF?style=for-the-badge&logo=probot&logoColor=white)](https://github.com/Ahmed-codes1)
[![University](https://img.shields.io/badge/CS_&_ENGINEERING-ALAMEIN_INTERNATIONAL_UNIVERSITY-00B8FF?style=for-the-badge)](https://github.com/Ahmed-codes1)
[![Scouter BP](https://img.shields.io/badge/SCOUTER_TELEMETRY-OVER_9,000_BP-00E5FF?style=for-the-badge)](https://github.com/Ahmed-codes1)

<p align="center">
  <i>"Building software-first autonomous systems—from low-latency desktop AI operating systems and custom holographic HUDs to offline-first web platforms and digital logic hardware simulations."</i>
</p>

</div>

---

## ◈ About Me

I'm a **Computer Science student at Alamein International University (AIU)** focused on designing and shipping real-world, high-performance software systems. My work spans **autonomous agentic AI architectures**, **custom 60 FPS desktop HUDs**, **Windows system internals**, **full-stack offline-first web applications**, and **digital logic / Verilog hardware simulation**.

- **⬡ Flagship Focus:** Architecting **J.A.R.V.I.S. GENESIS V4.1** — a multi-model autonomous desktop AI assistant, engineering copilot, and 24/7 workstation/mobile command center built from scratch in Python and PyQt6.
- **◈ Full-Stack & Offline-First Systems:** Designing resilient offline-first **Point-of-Sale (POS)** platforms, local-first databases, and interactive web directories.
- **❖ Hardware & Interdisciplinary Exploration:** Diving deep into **Digital Logic Design, Verilog HDL, and FPGA hardware simulation**, alongside exploring computational approaches to biology (such as computational stem cell modeling).
- **◉ Fun Fact:** I relate way too many software engineering concepts to *Dragon Ball*—so I built a live **Scouter Battle Power (`BP`) & Academic Quota Telemetry Engine** directly into my AI assistant's Arc Reactor HUD.

---

## ⬡ Flagship Project: **J.A.R.V.I.S. GENESIS V4.1**
> **Autonomous Personal AI Operating System · Multi-Brain LLM Cluster · 60 FPS PyQt6 Stark Holographic HUD · 24/7 Mobile Command Bridge**

**J.A.R.V.I.S. GENESIS V4.1** is a production-grade, locally grounded AI workstation copilot engineered to control hardware, automate browsers, manage university coursework, synthesize new Python skills autonomously, and bridge seamlessly between a dual-monitor desktop setup and a smartphone over 4G/5G or Wi-Fi.

```mermaid
flowchart LR
    subgraph Inputs["⬡ Multimodal Inputs"]
        V["Full-Duplex Voice\n(Local FFT VAD + Whisper/Google STT)"]
        H["60 FPS PyQt6 Stark HUD\n(Command Chat + Per-Course Study Chats)"]
        T["24/7 Telegram & Mobile Web Cockpit\n(4G/5G Remote + Live MJPEG Stream)"]
    end

    subgraph Core["◈ JARVIS GENESIS V4.1 Core"]
        IG["3-Mode Intent Gate\n(PURE_CHAT · LIVE_QUERY · SYSTEM_ACTION)"]
        CL["5-Key Gemini 3.5 Cluster\n+ Groq LPU + Offline Ollama (Hermes 3)"]
        ZT["Zero-Trust AST Gateway\n& Self-Healing Meta-Agent"]
    end

    subgraph Subsystems["❖ Autonomous Subsystems"]
        VA["The Vault\n(256-Dim Vector Memory & SQLite WAL)"]
        SC["The Scout\n(Playwright Chrome & Vision Grounding)"]
        SE["The Sentry\n(NVML GPU/CPU Thermals & RAM Purifier)"]
        ST["Study Tutor & Scouter BP\n(1-Q Micro-Quizzer · 3-Step Solver · Course RAG)"]
    end

    Inputs --> IG --> CL --> ZT --> Subsystems
```

### 1. Multi-Brain Hybrid LLM Cluster & Deterministic Intent Architecture
- **5-Key High-Availability Gemini Cluster:** Pools 5 parallel Google Gemini API links (`gemini-3.5-flash-lite` -> `gemini-3.5-flash`) with sub-second rate-limit failover, real-time token telemetry (`5,000,000 TPD` / `7,500 RPD`), and daily 10:00 AM Cairo quota cycle tracking.
- **Tri-Engine Failover (Cloud -> LPU -> 100% Offline):** Seamlessly hot-swaps between **Google Gemini**, **Groq LPU**, and local **Ollama (`Hermes 3` / `Qwen 2.5 Coder`)** so the system never goes offline even without internet.
- **3-Mode Intent Gate & Anti-Hallucination Firewall:** Classifies every turn into `PURE_CHAT`, `LIVE_QUERY`, or `SYSTEM_ACTION`, preventing tool-schema leaks and verifying that every claimed workstation action is backed by an executed tool result.

### 2. Custom 60 FPS PyQt6 Holographic HUD & Multi-Monitor Engine
- **Vector-Painted Arc Reactor 2.0 Core:** Built with custom `QPainter` linear/radial shaders, counter-rotating degree compasses, an 18-segment live Gemini token gauge, voice-reactive fluid wave rings, and an amber/gold milestone pulse when daily Battle Power quotas are crossed.
- **Win32 Multi-Monitor & DWM Occlusion Awareness:** Uses native `ctypes` Win32 Z-order and `HMONITOR` inspection to detect whether the primary HUD is covered on Display 1 or Display 2—automatically deploying a floating translucent **External Focus HUD** or **Siri-Style Voice Orb** only when the main HUD is in the background.
- **Genesis 4.1 Live Artifact Canvas Drawer:** Automatically extracts generated code, Verilog modules, study blueprints, and system sitreps into a dedicated interactive deck with 1-click clipboard copy and mobile handoff.

### 3. Full-Duplex Voice Pipeline & Zero-Network Wi-Fi Shield
- **Local Spectral Voice Activity Gate (`<0.3ms` on CPU):** Uses `NumPy` Fast Fourier Transform (FFT) spectral band analysis (`90 Hz – 3500 Hz` human vocal formant ratio + transient click rejection) to filter out keyboard clacks, fan hum, and desk thuds locally—producing **zero background Wi-Fi traffic** until real human speech is detected.
- **Real-Time Sentence Streaming & Natural Voice Barge-In:** Streams LLM tokens directly into `edge-tts` neural voice synthesis while monitoring dynamic RMS thresholds so speaking *"Hey Jarvis"* interrupts playback mid-sentence with zero echo.

### 4. The 6 Genesis Autonomous Subsystems
| Subsystem | Engineering Capability |
| :--- | :--- |
| **⬡ The Vault** | Persistent 256-dimensional semantic vector database & SQLite WAL episodic memory with an automated corrupt-turn firewall. |
| **◈ The Scout** | Persistent visible **Playwright Chrome** & Win32 desktop browser controller with injected neon HUD badges and Gemini Vision screen grounding. |
| **❖ The Sentry** | Zero-popup in-process GPU (`nvml.dll`) & CPU thermal monitor with 60-second sustained-spike filtering, EMA thermal inertia smoothing, background hog throttling, and Win32 `EmptyWorkingSet` RAM purification. |
| **◉ The Ubiquity Bridge** | 24/7 self-healing **Telegram Remote Cockpit** (30s low-interference long-polling, offline outbox queue, 2-way file/clipboard AirDrop, synthesized phone calls) + **Mobile Web Cockpit (`:8777/cockpit`)** with live MJPEG screen streaming. |
| **▣ Vision Overwatch** | Real-time multi-display screen capture and proactive syntax/traceback error synthesis via Gemini Vision. |
| **▹ Meta-Agent & AST Guard** | Autonomous skill generator that writes new Python tools on the fly, verifies them in a **Zero-Trust Abstract Syntax Tree (AST) Sandbox**, and self-heals broken skills. |

### 5. Academic RAG, Multi-Channel Study Tutor & "Scouter" Battle Power Engine
- **Isolated Per-Course Study Chats:** Dedicated **`◈ STUDY CHAT`** workspace with separate persistent SQLite conversation threads per university course (`CSE261`, `CSE352`, `MAT231`, `AIE121`, `CSE111`, `MGT121`), keeping academic tutoring separate from general workstation commands.
- **1-Question Active-Recall Micro-Quizzer (`+50 BP` Auto-Reward):** Single-shot active-recall engine that fuses live Study Chat context, loaded PDFs, screen slides, and local Course RAG to ask **one bite-sized intuition question at a time**, grading conceptual understanding and awarding **`+50 BP`** directly to the Scouter database.
- **3-Step Problem Walkthrough Solver:** Breaks complex engineering, math, and coding problems into **Step 1 (Spot the Pattern & Rule + Why)**, **Step 2 (Clean Line-by-Line Execution)**, and **Step 3 (Common Exam Trap & 10-Second Sanity Check)**—supporting both text/clipboard problems and 1-click **Screen Problem Capture**.
- **Scouter Battle Power (`BP`) Telemetry (`<1ms` SQLite WAL):** Dynamic course weight multipliers (`1.2x` STEM / `1.0x` baseline), `500 BP` daily focus quota, `1.2x` post-quota surplus overdrive, 3/7/14-day `+250 BP` streak bonuses, live daily focus clocks on both internal and external HUDs, and a dedicated **Neon Blue Scouter Telemetry Page**.

---

## ◈ What I've Learned & What I Can Do

Building **J.A.R.V.I.S. GENESIS V4.1** alongside full-stack web and hardware design projects has given me hands-on experience across the entire software stack:

- **Agentic AI & LLM Systems Engineering:**
  - Designing multi-provider LLM clusters with deterministic routing, streaming token pipelines, local RAG document indexing (`pdfplumber` + PPTX XML parsing), vector similarity search, and strict anti-hallucination guardrails.
  - Preventing prompt injection and arbitrary code execution using Python `ast` static analysis sandboxes.
- **Asynchronous Concurrency & Low-Latency Desktop Architecture:**
  - Coordinating Python `asyncio` event loops with multi-threaded `PyQt6` GUI rendering (`pyqtSignal` thread bridges, re-entrant `RLock` state machines, and thread-local SQLite WAL connections executing in `<0.4ms`).
  - Writing custom 60 FPS GPU-smooth hardware-accelerated 2D vector interfaces (`QPainter`, custom easing curves, and spring physics).
- **Windows OS Internals, Hardware Telemetry & Network Optimization:**
  - Interfacing directly with Win32 APIs (`user32.dll`, `kernel32.dll`, `psapi.dll`, `dwmapi.dll`, `nvml.dll`) for multi-monitor window management, DWM acrylic blur, process working-set trimming, and zero-subprocess GPU/CPU thermal telemetry.
  - Implementing digital signal processing (DSP) in `NumPy` (DC-offset removal, pre-emphasis filtering, soft-knee dynamic gain, and FFT spectral voice gating) and tuning HTTP keep-alive socket pools to eliminate Wi-Fi router NAT interference.
- **Full-Stack Web & Digital Logic Hardware Design:**
  - Building offline-first POS web applications, RESTful Node.js backends, and responsive frontend interfaces.
  - Designing and simulating digital logic circuits and hardware modules using **Verilog HDL**.

---

## ❖ Tech Stack & Engineering Arsenal

### **Languages & Hardware Description**
![Python](https://img.shields.io/badge/Python_3.13-1F8FFF?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript_(ES6+)-0A2540?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![HTML5](https://img.shields.io/badge/HTML5-0A2540?style=for-the-badge&logo=html5&logoColor=E34F26)
![CSS3](https://img.shields.io/badge/CSS3-0A2540?style=for-the-badge&logo=css3&logoColor=1572B6)
![SQL](https://img.shields.io/badge/SQL_/_SQLite_WAL-1F8FFF?style=for-the-badge&logo=sqlite&logoColor=white)
![Verilog](https://img.shields.io/badge/Verilog_HDL_&_Digital_Logic-00B8FF?style=for-the-badge&logo=intel&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell_&_Win32-0A2540?style=for-the-badge&logo=powershell&logoColor=5391FE)

### **AI, LLM Orchestration & Voice DSP**
![Google Gemini](https://img.shields.io/badge/Google_Gemini_3.5_Cluster-1F8FFF?style=for-the-badge&logo=googlegemini&logoColor=white)
![Groq LPU](https://img.shields.io/badge/Groq_LPU_(Whisper_&_LLM)-00E5FF?style=for-the-badge&logo=lightning&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama_(Hermes_3_/_Qwen_2.5)-0A2540?style=for-the-badge&logo=ollama&logoColor=white)
![NumPy DSP](https://img.shields.io/badge/NumPy_(FFT_Spectral_VAD)-0A2540?style=for-the-badge&logo=numpy&logoColor=013243)
![RAG & Vectors](https://img.shields.io/badge/Semantic_Vault_&_Course_RAG-1F8FFF?style=for-the-badge)

### **Desktop HUD, Web & Autonomous Control**
![PyQt6](https://img.shields.io/badge/PyQt6_(60_FPS_Custom_QPainter_HUD)-1F8FFF?style=for-the-badge&logo=qt&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-0A2540?style=for-the-badge&logo=nodedotjs&logoColor=339933)
![Playwright](https://img.shields.io/badge/Playwright_(Autonomous_Chrome_Scout)-00B8FF?style=for-the-badge&logo=playwright&logoColor=white)
![Telegram API](https://img.shields.io/badge/Telegram_Remote_Cockpit_API-0A2540?style=for-the-badge&logo=telegram&logoColor=26A5E4)
![Git](https://img.shields.io/badge/Git_&_GitHub-0A2540?style=for-the-badge&logo=git&logoColor=F05032)

---

## ◉ GitHub Telemetry

<div align="center">
  <img height="165em" src="https://github-readme-stats.vercel.app/api?username=Ahmed-codes1&show_icons=true&theme=tokyonight&hide_border=true&bg_color=070C14&title_color=1F8FFF&icon_color=00E5FF&text_color=C8E6FF" alt="Ahmed's GitHub Stats" />
  <img height="165em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Ahmed-codes1&layout=compact&theme=tokyonight&hide_border=true&bg_color=070C14&title_color=1F8FFF&text_color=C8E6FF" alt="Top Languages" />
</div>

