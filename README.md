# €_m4tt_h4ck_3
> **M4tth4ck333** · *he/him*

```text
  ┌────────────────────────────────────────────────────────────────────────┐
  │  BARE-METAL EMBEDDED // LOCAL AI INFERENCE // QUANTEN-MCP // EDGE-MESH │
  └────────────────────────────────────────────────────────────────────────┘
```

Welcome to my personal computing matrix. I build local-first, low-latency, zero-dependency software stacks spanning from raw ARM Cortex-M hardware peripherals up to spatial AR rendering engines and serverless quantum circuit orchestration.

---

## 🛠️ The System Stack & Repositories

### 1. Bare-Metal, Board Support & Provisioning
* **[Cortex_DFP](https://github.com/M4tth4ck333/Cortex_DFP):** CMSIS Device Family Packs for ARM Cortex-M microcontrollers.
* **[MDK-Middleware](https://github.com/M4tth4ck333/MDK-Middleware):** Low-level driver stacks, USB, TCP/IP & peripheral abstraction.
* **[cobbler](https://github.com/M4tth4ck333/cobbler):** Containerized bare-metal PXE/iPXE provisioning engine.

### 2. Execution Runtimes & Operating Layers
* **[metakernel](https://github.com/M4tth4ck333/metakernel):** CFFI-driven multi-language Jupyter/IPython kernel execution engine.
* **[chromebrew](https://github.com/M4tth4ck333/chromebrew):** Native Linux package manager & development environment for ChromeOS.
* **[PyWebServer_qemuj](https://github.com/M4tth4ck333/PyWebServer_qemuj):** WebGPU/Shader-accelerated AR-XAI OpenWorld framework & Flask host.

### 3. Edge AI Inferenz & Training
* **[cortex.llamacpp](https://github.com/M4tth4ck333/cortex.llamacpp):** High-performance local LLM engine integration for Jan.ai.
* **[llama-cpp-python](https://github.com/M4tth4ck333/llama-cpp-python):** Python bindings for C++ GGUF inference on edge accelerators.
* **[LLaMA-Factory](https://github.com/M4tth4ck333/LLaMA-Factory):** LoRA/QLoRA fine-tuning pipeline tailored for custom domain models.

### 4. Quantum Computing & Model Context Protocol (MCP)
* **[QISKIT.mcp-servers](https://github.com/M4tth4ck333/QISKIT.mcp-servers):** Model Context Protocol bridge connecting LLMs to quantum primitives.
* **[qiskit-rs](https://github.com/M4tth4ck333/qiskit-rs):** High-speed Rust-accelerated quantum circuit transpilation and simulation.
* **[qiskit-serverless](https://github.com/M4tth4ck333/qiskit-serverless):** Distributed asynchronous quantum-classical pattern orchestrator.
* **[qiskit-addon-slc](https://github.com/M4tth4ck333/qiskit-addon-slc):** Sample-based low-cost circuit cutting for molecular VQE execution.

### 5. Smart Glasses, Wearable Edge & AR-Stream
* **[Edge_AI_SmartGlasses](https://github.com/Mentra-Community/Edge_AI_SmartGlasses):** Localized on-device AI computer vision and processing models for open-source smart glasses.
* **[MentraOS-Extended-Example-App](https://github.com/Mentra-Community/MentraOS-Extended-Example-App):** Advanced modular application implementations utilizing MentraOS data streams, voice tool calls, 
* **[RtmpStreamExampleBasic](https://github.com/Mentra-Community/RtmpStreamExampleBasic):** Lightweight streaming pipeline examples for real-time video/audio ingestion and broadcasting from wearable nodes.
---

## 📊 System Architecture & Data Flow

```text
  [ Spatial AR Visor / Voice ] ──> [ Jan.ai / Chromium Extension ]
                                                │
                                                ▼ (MCP / JSON-RPC)
                                     [ QISKIT.mcp-servers ]
                                                │
                                ┌───────────────┴───────────────┐
                                ▼                               ▼
                     [ qiskit-rs / Serverless ]       [ metakernel.__CFFI__ ]
                     Quantum VQE Simulation           C++ Realtime Bridge
                                │                               │
                                └───────────────┬───────────────┘
                                                ▼
                                    [ BTT SKR 3 / Klipper ]
                                    STM32H7 Realtime Extrusion
```

---

## ⚡ Tech Matrix

| Domain | Technologies |
| :--- | :--- |
| **Languages:** | C++, C, Rust, Python (CFFI/Cython), GLSL, JavaScript/TypeScript, Shell |
| **Embedded & HW:** | ARM CMSIS, STM32, Rockchip (RK3566/RK3588), ESP32, Klipper MCU |
| **AI & Quantum:** | llama.cpp, Qiskit, Qiskit-Serverless, Qiskit-RS, MCP Protocol |
| **Web & Display:** | WebGPU, WebGL Vertex Shaders, Flask, Jinja2, ipywidgets, pychromecast |
| **DevOps & OS:** | Docker, Podman, Chromebrew, iPXE, Cobbler, GitHub Actions CI/CD |

---

<p align="center">
  <sub>Maintained by <b>M4tth4ck333</b> · Deterministic Systems Engineering</sub>
</p>
