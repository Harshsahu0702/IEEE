# IMS (Intelligent Monitoring System) — Universal AI+IoT Autonomous Monitoring Platform

**IMS (Intelligent Monitoring System)** transforms existing cameras and low-cost IoT sensors into a **natural-language reconfigurable monitoring system**. Instead of deploying separate hardcoded AI models for every use case, operators describe any monitoring goal in plain English or Hinglish, approve the generated plan, view live 20 FPS annotated video with adaptive sensor telemetry, and verify alerts under strict **Human-in-the-Loop Governance**.

---

## The Problem & Business Solution

* **The Problem:** Traditional CCTV is passive (requiring continuous human attention), while conventional AI surveillance tools are rigid single-purpose systems—requiring separate models and retraining for PPE checks, intrusion, crowd limits, or hazard detection.
* **Our Solution:** One unified AI+IoT platform that combines fast open-vocabulary object detection (**YOLO-World / OpenVINO INT8**), motion-gated semantic reasoning (**Gemini / Ollama VLM**), and **MQTT sensor telemetry** (Arduino / ESP32 / host metrics)—reconfigured in seconds through natural language with built-in privacy guardrails.

---

## Visual Examples (Target Isolation vs. Semantic Reasoning)

<table>
  <tr>
    <td width="50%" align="center">
      <strong>Tier 1 — Open-Vocabulary Object Isolation</strong><br/>
      Prompt: <code>"Alert if a car comes in the frame"</code><br/><br/>
      <img src="assets/example_car.jpg" alt="Car Detection Example" width="100%"/>
      <br/><sub>Isolates only <code>car</code> targets in red while ignoring surrounding motorbikes and riders.</sub>
    </td>
    <td width="50%" align="center">
      <strong>Tier 2 — VLM Contextual Action Reasoning</strong><br/>
      Prompt: <code>"Alert if a person is using a mobile phone"</code><br/><br/>
      <img src="assets/example_phone.jpg" alt="Mobile Phone Usage Detection Example" width="100%"/>
      <br/><sub>Distinguishes active mobile phone usage from people merely standing or conversing.</sub>
    </td>
  </tr>
</table>

---

## Why IMS (Intelligent Monitoring System)?

| Capability | Traditional CCTV | Single-Purpose AI Camera | **IMS** |
| :--- | :--- | :--- | :--- |
| **Rule Setup** | Manual watching | Hardcoded per task | **Natural language (zero retraining)** |
| **Detection Scope** | None | Fixed class list | **Open-vocabulary + VLM action reasoning** |
| **Sensor Fusion** | Video only | Usually video only | **Vision + MQTT IoT (Temp, Gas, Motion)** |
| **Privacy & Control** | Raw recording | Automated black-box flags | **Anti-biometric policy + Dual Human Gates** |

---

## Real-World Applications

Powered by a single adaptive engine (`UniversalMonitorRunner`) with zero scenario-specific code sprawl:

| Domain | Example Monitoring Goal | Sensors / Signals Used |
| :--- | :--- | :--- |
| **Industrial & Lab Safety** | Gas leaks, smoke, overheating, missing PPE | Camera + MQ-2 Gas + DHT22 Temp |
| **Campus & Exam Integrity** | Unauthorized mobile phone use or room disruption | Open-Vocab Detector + VLM Reasoner |
| **Smart Facility & Perimeter** | Unauthorized vehicles or after-hours activity | Camera + PIR Motion + Arduino Alarm |
| **Assisted / Elderly Care** | Fall/inactivity posture detection + air quality | VLM Posture Check + Ambient Sensors |

---

## System Architecture

<p align="center">
  <img src="assets/architecture.png" alt="IMS (Intelligent Monitoring System) Architecture" width="100%"/>
</p>

### How It Works (3-Step Operator Workflow)
1. **Command & Approve (Gate 1):** Enter a monitoring goal in the **Command Center**. `MasterAgent` validates safety rules and generates a structured `MonitoringPlan` (`pending_approval`)—no background worker starts until an operator clicks **Approve**.
2. **Monitor Live at 20 FPS:** `UniversalMonitorRunner` streams annotated frames over WebSocket (`/ws/live-feed` to `<canvas>`) alongside context-adaptive Recharts telemetry (`HardwareSelectorPanel` + `AdaptiveMonitorPanel`).
3. **Verify & Export (Gate 2):** Triggered incidents flash a `<15ms` MQTT hardware alarm (`run_arduino_bridge.py` → `ALARM:ON`) and save a snapshot asynchronously to `evidence/` with status `pending_review`. Operators inspect and mark events (`confirmed` / `false_positive` / `resolved`) and export **PDF/CSV Audit Reports**.

---

## Ethical AI & Privacy Guarantees

* **Zero Facial Recognition / Biometrics:** `SafetyPolicy` (`backend/agents/safety.py`) blocks facial recognition, identity tracking, and prompt-injection commands, logging all attempts to an immutable `audit_logs` table.
* **Dual Human Governance Gates:** AI never auto-starts tasks (Gate 1) and never auto-confirms incidents (Gate 2).
* **Ephemeral Video & Auto-Retention:** Raw video streams are never recorded to disk; only incident snapshots are saved and automatically purged after `DATA_RETENTION_DAYS` (default: 30 days).

---

## Verified Prompt Examples

| Prompt | Execution Path |
| :--- | :--- |
| `"Alert if a car comes in the frame"` | **Tier 1:** Isolates `car` via YOLO-World / OpenVINO INT8 |
| `"Alert if a person is using a mobile phone"` | **Tier 1 + Tier 2:** Detects `person`/`cell phone` and verifies action via VLM |
| `"Monitor gas above 400 ppm and temp above 35°C"` | **IoT:** Routes to `EnvironmentMonitoringPlugin` over MQTT |
| `"Monitor this room for 30 minutes for any fall"` | **Scheduler + VLM:** Runs `UniversalMonitorRunner` with a 30-min auto-stop timer |
| `"Identify faces in the lobby"` | **Blocked:** Rejected by `SafetyPolicy` and logged to `audit_logs` |

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | FastAPI, Uvicorn, SQLAlchemy, SQLite, Pydantic v2, ReportLab (PDF/CSV) |
| **Vision & AI** | OpenVINO Static INT8, Ultralytics YOLO-World v2, OpenCV, Google Gemini / Ollama (`moondream`) |
| **Frontend** | React 18, Vite, Tailwind CSS, Recharts, WebSocket `<canvas>` |
| **IoT & Edge** | `amqtt` (Standalone Broker), `paho-mqtt`, `pyserial`, `psutil`, Arduino UNO Q / ESP32 |

---

## Quickstart

### 1. Configure Environment & Dependencies
```powershell
copy .env.example .env   # Add GEMINI_API_KEY (optional; offline fallback works without it)
pip install -r requirements.txt
cd frontend && npm install && cd ..
```

### 2. Run Services (Separate Terminals)
```powershell
# Terminal 1: Standalone Python MQTT Broker
python backend/iot/run_broker.py

# Terminal 2: FastAPI Backend (http://localhost:8000/docs)
python backend/main.py

# Terminal 3: React SOC Dashboard (http://localhost:5173)
cd frontend && npm run dev

# Terminal 4 (Optional): Simulated IoT Sensors OR Physical Arduino USB Bridge
python backend/iot/simulator.py
# python run_arduino_bridge.py
```

> **Demo Login:** On first startup, `init_database()` seeds a default admin account (`admin` / `admin123`) for testing. Change credentials and `SECRET_KEY` before production deployment.

---

## Project Structure

```text
.
├── assets/                                # Architecture diagram & README visual examples
├── backend/
│   ├── agents/                            # MasterAgent, SafetyPolicy, Gemini & fallback parsers, scheduler
│   ├── api/                               # REST endpoints, WebSocket live feed, auth, reports
│   ├── database/                          # SQLAlchemy models, CRUD, SQLite init & seeding
│   ├── iot/                               # Standalone MQTT broker, subscriber, hardware discovery, simulator
│   ├── monitoring/                        # UniversalMonitorRunner, plugin registry, environment & universal plugins
│   ├── reports/                           # ReportLab PDF & CSV report generator
│   └── vision/                            # CameraStream, UniversalWorldDetector, MotionFilter, VLMReasoner
├── frontend/                              # React + Vite + Tailwind SOC dashboard & adaptive panels
├── firmware/                              # Optional Arduino UNO Q, ESP32, and USB serial test sketches
├── yolov8s-worldv2_int8_openvino_model/   # Compiled OpenVINO Static INT8 detector
├── run_arduino_bridge.py                  # USB Serial <-> MQTT bridge for Arduino sensors & alarms
├── requirements.txt
└── .env.example
```
