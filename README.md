# FogShield-AI

**Hierarchical Edge-Fog Intrusion Detection & Adaptive Threat Mitigation System**

FogShield-AI is a distributed Machine Learning and Computer Networks project designed to detect and block Layer 3/Layer 4 network anomalies (DDoS, Port Scans, Botnet Beacons, Brute-Force) at the local network boundary with sub-millisecond latency.

Instead of sending every raw packet to a centralized cloud server, FogShield-AI processes traffic across a 3-tier **Edge → Fog → Cloud** architecture.

---

## Architecture Overview

1. **Edge Tier (`< 2 ms`)**: Lightweight packet sniffing (`PyShark` / `Scapy`) + quantized binary classifier (`ONNX Runtime`) to quickly separate benign traffic from suspicious flows.
2. **Fog Tier (`10–25 ms`)**: Regional gateway (`FastAPI` in Docker) running multi-class attack classification (`LightGBM` / `XGBoost`) and executing automated local firewall rules (`iptables`) to drop malicious IPs.
3. **Cloud Tier (Central SOC)**: Real-time web dashboard (`React` + `Vite` + `WebSockets`) displaying live alerts, traffic analytics, and an interactive IP geolocation threat map (`Leaflet.js`).

---

## Target Threats & Scope

* **Volumetric DDoS** (packet rate spikes, byte ratio anomalies)
* **Port Scans & Probing** (SYN/ACK flag ratio, destination port entropy)
* **Botnet C2 Beacons** (periodic inter-arrival time patterns)
* **Brute-Force Attempts** (high-frequency connection resets)

---

## Tech Stack

* **Machine Learning:** Python 3.12, LightGBM, XGBoost, Scikit-learn, ONNX Runtime
* **Networking & Security:** PyShark / Scapy, `iptables` (dynamic OS firewall rules)
* **Backend & Infrastructure:** FastAPI, WebSockets, Docker, Docker Compose
* **Frontend (SOC Dashboard):** React, Vite, Tailwind CSS, Leaflet.js, Recharts
* **Database:** InfluxDB / MongoDB Atlas
* **Datasets:** [Edge-IIoTset](https://www.kaggle.com/datasets/mohamedamineferrag/edgeiiotset-cyber-security-dataset-of-iot-iiot), CIC-DDoS2019

---

## Planned Repository Structure

```text
fogshield-ai/
├── edge-node/          # Live packet sniffer & ONNX binary classifier
├── fog-gateway/        # FastAPI multi-class ML engine & iptables mitigation
├── cloud-soc/          # React + Vite + WebSocket SOC dashboard
├── ml-pipeline/        # Notebooks, preprocessing, training & ONNX export
├── docker-compose.yml  # Multi-container Edge-Fog-Cloud simulation
└── README.md
```

---

## Quickstart (Phase 1: Build-First MVP)

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/fogshield-ai.git
cd fogshield-ai

# 2. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# 3. Install core dependencies
pip install pandas numpy scikit-learn lightgbm onnxruntime fastapi uvicorn pyshark
```

---

## Roadmap

* \[ \] **Month 1:** Basic CSV-to-model prototype using Edge-IIoTset sample
* \[ \] **Month 2:** Live packet capture (`PyShark`/`Scapy`) + FastAPI + barebones React alert table
* \[ \] **Month 3:** ONNX Runtime quantization + Dockerized Edge/Fog/Cloud setup
* \[ \] **Month 4:** Automated `iptables` mitigation + Leaflet.js threat map & DB logging
* \[ \] **Month 5:** Dataset balancing (SMOTE), hyperparameter tuning & simulated attack testing
* \[ \] **Month 6:** Latency/bandwidth benchmarking & IEEE-format research paper

---

## Team

* **Member A:** Edge/Fog Node, ML Tuning & Active Mitigation
* **Member B:** Cloud SOC Dashboard, Telemetry DB & Attack Simulation
