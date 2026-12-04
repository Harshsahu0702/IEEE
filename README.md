# OmniSense AI — Universal AI+IoT Autonomous Monitoring Platform

**OmniSense AI** is a real-time, multi-modal AI+IoT monitoring platform built with FastAPI, React, YOLO-World (OpenVINO INT8), Vision-Language Reasoning (Gemini / Ollama), and MQTT edge telemetry. Operators specify **any** real-world monitoring goal in natural language (English or Hinglish), review and approve the generated plan, inspect live 20 FPS annotated video and adaptive sensor telemetry, and verify incidents under a strict **Human-in-the-Loop Governance Gate**.

---

## Key Features & Architecture

1. **Universal Monitoring Engine (Zero Scenario Sprawl)**
   - Replaces rigid per-scenario plugins with a **Universal VLM + Motion Filter** pipeline (`backend/monitoring/universal/` & `universal_runner.py`).
   - **Tier 1 — Fast Open-Vocabulary Detector (`UniversalWorldDetector`):** Uses OpenVINO Static INT8 (`yolov8s-worldv2_int8_openvino_model/`) for low-latency CPU detection and PyTorch `YOLOWorld` (`yolov8s-worldv2.pt`) with cached CLIP embeddings for arbitrary open-vocabulary targets.
   - **Tier 2 — Cognitive VLM Reasoner (`VLMReasoner`):** Evaluates motion-gated frames against the operator's natural-language goal using Google Gemini (cloud) or local Ollama (`moondream`), with an offline heuristic fallback.
   - **20 FPS Motion Tripwire (`MotionFilter`):** Rising-edge frame differencing (<2 ms CPU) gates VLM calls so static scenes consume minimal compute.

2. **Human-in-the-Loop Governance & Privacy Guardrails**
   - **Gate 1 — Plan Approval Gate:** Natural-language commands are parsed into strict Pydantic `MonitoringPlan` schemas (`pending_approval`) and never execute until an operator explicitly clicks **Approve**.
   - **Gate 2 — Incident Review Gate:** AI-detected events always enter SQLite as `pending_review` with an evidence snapshot saved to `evidence/`; only an authorized operator can mark them `confirmed`, `false_positive`, or `resolved`.
   - **Safety Policy & Audit Trail:** `SafetyPolicy` (`backend/agents/safety.py`) blocks facial recognition, biometric identification, and prompt-injection attempts, logging every decision to an immutable `audit_logs` table.

3. **Low-Latency Streaming & Performance Engineering**
   - **20 FPS WebSocket `<canvas>` Feed:** Binary JPEG frames stream over `/ws/live-feed` with timestamp gating and `createImageBitmap` GPU rendering (eliminating HTTP MJPEG TCP buffer drift).
   - **Single-Inference Producer & Pre-Encoding:** YOLO detection and JPEG compression run once per frame in the worker thread; disk snapshot writes and SQLite commits are offloaded asynchronously (`_persist_evidence_async`).
   - **Sub-15ms Hardware Alarm Push:** Alerts publish over MQTT (`omnisense/alerts/strobe`) directly to `run_arduino_bridge.py` (`ALARM:ON` / `ALARM:OFF`), replacing slow HTTP polling.
   - **Two-Speed Adaptive React UI:** Live video and alert badges update at 20 FPS while Recharts trend graphs update at 1 Hz to keep browser main-thread usage low.

4. **Dynamic Hardware Discovery & Edge IoT**
   - Probes local webcams, Arduino USB serial ports (`COM*`), IP cameras, and verified host telemetry via `psutil` (`backend/iot/hardware_discovery.py`).
   - Includes a standalone pure-Python MQTT broker (`backend/iot/run_broker.py`), an IoT telemetry simulator (`backend/iot/simulator.py`), and optional microcontroller firmware (`firmware/`).

---

## System Architecture

```mermaid
flowchart TD
    subgraph Frontend["React SOC Dashboard (Vite + Tailwind + Recharts)"]
        UI_Cmd["AI Command Center (NL Input & Profiles)"]
        UI_Gate["Plan Approval Gate"]
        UI_Live["Live Monitoring (20 FPS Canvas + Adaptive Charts)"]
        UI_Events["Events & Alerts (Human Review Gate)"]
        UI_Reports["Reports & Audits (PDF / CSV)"]
    end

    subgraph Backend["FastAPI Modular Monolith"]
        API["REST API & WebSockets (/ws/dashboard, /ws/live-feed)"]
        Agent["Master Agent (SafetyPolicy + Gemini/Fallback Parser)"]
        Runner["UniversalMonitorRunner (MotionFilter + YOLO-World + VLM)"]
        EnvPlugin["Environment Plugin (DHT22 / MQ-2 / PIR)"]
        ReportsMod["ReportLab PDF & CSV Generator"]
        DB[(SQLite Database)]
    end

    subgraph IoT["IoT & Edge Layer"]
        Broker["Standalone Python MQTT Broker (1883)"]
        Bridge["Arduino USB Serial Bridge (run_arduino_bridge.py)"]
        Sim["CLI Telemetry Simulator (simulator.py)"]
        FW["Optional Edge Firmware (UNO Q / ESP32)"]
    end

    UI_Cmd -->|Natural Language Goal| API
    API --> Agent --> UI_Gate
    UI_Gate -->|Operator Approve| Runner
    Runner -->|Live Frames & Metrics| API
    Runner -->|Pending Review + Snapshot| DB
    Broker -->|MQTT Telemetry| EnvPlugin
    Bridge --> Broker
    Sim --> Broker
    FW --> Broker
    API --> UI_Live
    DB --> UI_Events
    DB --> ReportsMod --> UI_Reports
```

---

## Project Structure

```text
.
├── backend/
│   ├── main.py                     # FastAPI entrypoint, CORS, static /evidence mount, lifespan warmup
│   ├── config.py                   # Pydantic Settings (.env loader)
│   ├── agents/                     # MasterAgent, SafetyPolicy, Gemini & Hinglish/English fallback parsers
│   ├── api/                        # Auth, Agent, Tasks, Devices, Events, Reports, Profiles, Video, WebSocket
│   ├── database/                   # SQLAlchemy models, CRUD helpers, SQLite init & seed data
│   ├── iot/                        # MQTT client, standalone broker, hardware discovery, simulator
│   ├── monitoring/                 # UniversalMonitorRunner, plugin registry, environment & universal plugins, retention cleanup
│   ├── reports/                    # ReportLab PDF & CSV report generator
│   └── vision/                     # Threaded CameraStream, UniversalWorldDetector (YOLO-World/OpenVINO), MotionFilter, VLMReasoner
├── frontend/
│   ├── src/                        # React pages, AdaptiveMonitorPanel, HardwareSelectorPanel, LiveVideoCanvas, services
│   ├── package.json
│   └── vite.config.js
├── firmware/                       # Optional edge sketches & scripts (Arduino UNO Q, ESP32, USB Serial test sketch)
├── yolov8s-worldv2_int8_openvino_model/  # Compiled OpenVINO Static INT8 detector
├── run_arduino_bridge.py           # USB Serial <-> MQTT bridge for physical Arduino alarms & sensors
├── requirements.txt                # Python dependencies
└── .env.example                    # Environment configuration template
```

---

## Quickstart (Local Host)

### 1. Configure Environment
Copy `.env.example` to `.env` and set your `GEMINI_API_KEY` (optional—offline fallback parsers operate if omitted):
```powershell
copy .env.example .env
```

### 2. Install Dependencies
```powershell
pip install -r requirements.txt
cd frontend
npm install
cd ..
```

### 3. Run the Platform (Separate Terminals)

**Terminal 1 — Standalone MQTT Broker:**
```powershell
python backend/iot/run_broker.py
```

**Terminal 2 — FastAPI Backend:**
```powershell
python backend/main.py
```
* API Docs: `http://localhost:8000/docs`
* Health Check: `http://localhost:8000/api/health`

**Terminal 3 — React SOC Dashboard:**
```powershell
cd frontend
npm run dev
```
* Dashboard: `http://localhost:5173`

**Terminal 4 (Optional) — IoT Simulator or Arduino USB Bridge:**
```powershell
# Simulated sensor stream (add --spike to test gas/thermal alerts):
python backend/iot/simulator.py

# OR physical Arduino USB Serial bridge (requires pyserial):
python run_arduino_bridge.py
```

---

## Environment Variables (`.env.example`)

| Variable | Default | Description |
|---|---|---|
| `DATABASE_URL` | `sqlite:///./omnisense.db` | SQLAlchemy SQLite database URI |
| `SECRET_KEY` | `change-in-production` | JWT signing secret |
| `GEMINI_API_KEY` | `""` | Google Gemini API key (optional; offline fallback works without it) |
| `VLM_PROVIDER` | `gemini` | VLM backend (`gemini`, `ollama`, or `offline`) |
| `OLLAMA_HOST` / `OLLAMA_MODEL` | `http://127.0.0.1:11434` / `moondream` | Local VLM endpoint and model |
| `MQTT_BROKER_HOST` / `PORT` | `localhost` / `1883` | MQTT broker host and TCP port |
| `CAMERA_INDEX` | `0` | Default webcam index |
| `EVIDENCE_DIR` | `./evidence` | Local directory for incident snapshots (auto-created, gitignored) |
| `DATA_RETENTION_DAYS` | `30` | Auto-purge evidence snapshots older than N days on startup |
