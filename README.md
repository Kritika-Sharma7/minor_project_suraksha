# Suraksha — Safety Intelligence Platform

<div align="center">
<img src="docs/suraksha-banner.svg" width="100%" alt="Suraksha — safety intelligence" />
</div>

`Python` · `FastAPI` · `React` · `scikit-learn` · `Librosa` · `WebSocket`

An academic safety-monitoring prototype combining audio, motion and GPS signals with explainable risk scoring and temporal state transitions.

> Research prototype, not a certified emergency response system. Detection reliability and alert delivery have not been independently validated.

## Threat engine architecture

```mermaid
flowchart TD
 A[Sensor frames] --> B[StreamBuffer]
 B --> C[FeatureExtractor]
 C --> D[RiskEngine]
 D --> E[TemporalSmoother]
 E --> F[ConfidenceScorer]
 F --> G[SafetyFSM]
 G --> H[ExplainabilityEngine]
```

Pipeline based on the documented implementation in `threat_engine.py`.

```mermaid
stateDiagram-v2
 SAFE --> WARNING
 WARNING --> DANGER
 DANGER --> ALERT
```

Illustrative escalation path; the engine also uses hysteresis and persistence to control transitions. Safety score is calculated as `100 - risk`. Confidence is a persistence-based heuristic, not a calibrated probability.

---

## ✨ Core Pillars of Intelligence

### 🧬 Explainable System Protocol (X-AI)
Moving beyond "black-box" heuristics, Suraksha v3 provides natural language "reasoning" for every state transition. This ensures that users and first responders understand exactly *why* a threat level was escalated.

### 🛰️ Multi-Sensor Fusion Matrix
The system synthesizes data from three primary vectors:
- **Acoustic Intelligence**: Real-time spectral analysis (ZCR, RMS) and ML-driven distress classification.
- **Kinematic IMU**: 6-axis motion tracking for advanced fall and struggle detection.
- **Geodesic Engine**: Continuous GPS isolation and velocity variance monitoring.

### 🕰️ Temporal Reasoning & Persistence
Threat detection is temporal, not instantaneous. The engine maintains a memory of recent states, calculating trends (UP/DOWN/STABLE) and using hysteresis to reduce false positives from transient sensor noise.

### Adaptive safety modes
The inspected threat engine defines recommendations for women safety and cab journey monitoring, including route deviation and unusual stops. Other modes are not confirmed in this audit.

---

## 🖥️ Platform Modules

### 📊 Safety Intelligence Matrix (Analytics)
Visualize the live "Heartbeat" of the system. Monitor sensor fusion health, risk probability distributions, and longitudinal safety trends.

### 🏛️ Intelligence Bureau (Incidents)
A centralized log of all detected safety incidents with deep-dive explainability, geo-tagged locations, and status tracking (Safe vs. Responding).

### 🛠️ Hardware Diagnostics (Devices)
Monitor the health of connected IoT nodes and local sensors. Real-time telemetry visualization for accelerometers, gyroscopes, and microphones.

### 🧪 Simulation Lab (Academic Mode)
Designed for researchers and evaluators. Inject scenario-based sensor vectors and manually trigger edge-case scenarios to calibrate the engine's sensitivity.

---

## 🛠 Tech Stack

- **Frontend**: React 18, TailwindCSS (Glassmorphism UI), Lucide Icons, Framer Motion.
- **Backend**: FastAPI (Python 3.10+), WebSocket for real-time telemetry.
- **ML Engine**: Scikit-Learn (RandomForest) for acoustic classification, Librosa for feature extraction.
- **Storage**: Incident logging is described in the original documentation; database implementation has not been verified.
- **Deployment**: Local development instructions below; hosted deployment has not been verified.

---

## 🚀 Quick Start

### 1. Prerequisites
- Python 3.10+
- Node.js 18+
- ffmpeg (for audio processing)

### 2. Backend Setup
```bash
# Clone the repository
git clone https://github.com/Kritika-Sharma7/minor_project_suraksha.git
cd minor_project_suraksha

# Setup virtual environment
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# (Optional) Generate Training Data & Train ML Model
python generate_data_and_train.py

# Start the API & WebSocket Server
python main.py
```

### 3. Frontend Setup
```bash
# Navigate to project root
npm install
npm run dev
```

---

## 📂 Project Architecture

```
suraksha/
├── audio_ml.py        # ML Model definition and feature extraction
├── threat_engine.py   # Core FSM and Probabilistic Risk Logic
├── main.py            # FastAPI Entry point & WebSocket handling
├── alerts.py          # Notification services (Twilio/Email)
├── ...                # Modular Backend Services (storage, sensors, etc)
├── App.jsx            # React Dashboard Hub
├── components/        # Specialized Vista Components (Analytics, Alerts, etc)
└── ...
```

---

## 🎓 Academic Contribution
Suraksha was developed for a Minor Project evaluation, exploring the integration of signal processing, machine learning and real-time software systems.

## Limitations

Sensor permissions, signal quality, connectivity and notification configuration affect operation. False positives and missed detections are possible. Do not rely on this prototype as a substitute for emergency services.

---

<div align="center"><sub>KS / DIGITAL LAB · DESIGNED TO LEARN. BUILT TO CREATE.</sub></div>
