Welcome to the NIDAR-Disaster-Relief-Drone-System wiki!

# INDEX SECTION
Overview
1.  Overview
2.  Objectives
3.  Mission Scope (NIDAR Rules)
4.  System Architecture
5.  Drone A: Scout System
6.  Drone B: Delivery System
7.  AI & Computer Vision Module
8.  Command & Control Dashboard (GCS)
9.  Testing & Simulation
10.  Compliance & Pre-Flight Checklist
11.  Sprint Plan & Progress Tracker
12.  Presentations & Business Pitch
13.  Resources & References

# 📌 Overview

Welcome to the **NIDAR Disaster Relief Drone System** project.

This repository contains all documentation, designs, AI models, software code, testing setups, and project management assets used to develop a real-time, autonomous, dual-drone system for detecting and aiding flood victims during post-cyclone disasters.

Built under the official mission structure of **NIDAR 2025**, this project integrates robotics, edge-AI, geospatial systems, and aerial delivery to solve a real-world emergency relief problem with cutting-edge technology.

> 🚨 Goal: Scan a 30-hectare area, locate 10+ human survivors, and deliver 200g aid kits autonomously using drones.

# 🚀 Objectives

- Build a two-drone system:
  - A **Scout Drone** to locate and geotag survivors in real-time.
  - A **Delivery Drone** to deliver survival kits accurately from altitude.

- Operate under disaster recovery constraints:
  - 30 hectares area
  - Full autonomy (manual control penalized)
  - Real-time dashboard updates
  - Mission time cap: 30 minutes

- Adhere to all **NIDAR Rulebook Specifications** including:
  - Drone size, weight, payload, and component constraints
  - Geofencing, RTH, fail-safe systems
  - Pre-Flight and Mission validation phases

# 🧭 Mission Scope (NIDAR Rules)

## 🔹 Mission Type:
Disaster Management Mission – Phase 3 (Final)

## 🔹 Core Tasks:
1. Autonomous aerial scanning of a flood-affected area.
2. Detection and geotagging of 10+ real human survivors.
3. Voice broadcast of help confirmation.
4. Delivery of 10 survival kits via second drone.
5. Operation from a single Ground Control Station (GCS).

## 🔹 Constraints:
- Flight area: 30 hectares
- Payload: 200g, dimensions 20x10x5 cm
- No manual intervention except drone reloading
- Use of KML file for navigation

# 🔧 System Architecture

The NIDAR Disaster Relief Drone System is composed of **two autonomous drones**, a **real-time AI detection pipeline**, and a **command & control dashboard**. Below is the high-level modular breakdown:

## 🗺️ Modular Components

### 1. Scout Drone (Drone A)
- Equipped with Jetson Nano for onboard inference
- Real-time human detection using YOLOv8
- Geotags GPS positions and transmits to dashboard
- Speaker announcement for survivor reassurance

### 2. Delivery Drone (Drone B)
- Servo-controlled payload drop mechanism
- GPS-autonomous routing based on survivor logs
- Delivers kits to survivors in designated drop zones

### 3. Ground Control Station (GCS)
- Centralized dashboard for both drones
- Displays live mission telemetry and map
- Manual override capability (with penalties)

## 🧱 Architecture Diagram (Add image later)








# 🚁 Drone A: Scout System

## 🔍 Objective
To autonomously scan the 30-hectare region, detect survivors using computer vision, and record their geolocations for later aid delivery.

## 🧰 Hardware

- Frame: Custom quad/hex-copter
- Companion: NVIDIA Jetson Nano
- Flight Controller: Pixhawk 4 / Cube Orange
- Sensors: GPS, IMU, Compass, Camera
- Speaker: DFPlayer Mini + 3W speaker

## 🧠 Software

- PX4/ArduPilot firmware
- YOLOv8-n/s for real-time human detection
- OpenCV + Python integration
- GPS + timestamp logger
- Audio trigger system upon detection

## 📡 Output

- Survivor photo snapshot
- GPS Coordinates (lat, long)
- Detection timestamp
- Audio confirmation to survivor


# 📦 Drone B: Delivery System

## 🎯 Objective
To autonomously deliver survival kits (200g) to GPS-tagged locations identified by the Scout Drone.

## 🧰 Hardware

- Frame: Custom hexacopter (larger lift capacity)
- Payload: 10x survival kits (each 20x10x5cm)
- Servo mechanism for kit drop
- GPS, IMU, Altimeter
- Telemetry radio for status communication

## 🔧 Payload Drop System

- Controlled via servo motor
- Altitude check: drops only at ≥20 ft
- Accuracy zones considered as per NIDAR scoring

## 🧠 Software

- PX4 mission planner with waypoints from KML
- Drop location loaded from detection logs
- Drop confirmation signal sent to GCS

# 🧠 AI & Computer Vision

## 🎯 Objective
To identify and geolocate human survivors using onboard AI in real-time on the Scout Drone, even in flooded, occluded, or cluttered environments.

## 🧠 Model Overview

- Model Type: YOLOv8n / YOLOv8s (for edge deployment)
- Framework: Ultralytics PyTorch/ONNX
- Inference Device: NVIDIA Jetson Nano 4GB / Xavier NX
- Input: Real-time video feed from HD camera
- Output: Human bounding boxes, class confidence, coordinates

## 🔧 Detection Pipeline

1. Capture frame from drone camera (30–60 FPS)
2. Pass frame to YOLOv8 model
3. Detect human presence
4. Extract geolocation from GPS
5. Log:
   - Frame image
   - GPS Lat-Long
   - Timestamp
6. Trigger onboard speaker for audible alert

## 📦 Optimizations

- ONNX model conversion for Jetson Nano
- TensorRT acceleration (optional)
- Region-based ROI filtering (to ignore trees, water, etc.)

## 🔍 Accuracy Considerations

| Parameter       | Value                        |
|----------------|------------------------------|
| Model size      | ~5MB (YOLOv8n)               |
| Target accuracy | ≥90% Precision in daylight   |
| FPS target      | ≥20 FPS                      |
| Detection Range | 10–40 meters (altitude-dependent) |
# 🧠 AI & Computer Vision

## 🎯 Objective
To identify and geolocate human survivors using onboard AI in real-time on the Scout Drone, even in flooded, occluded, or cluttered environments.

## 🧠 Model Overview

- Model Type: YOLOv8n / YOLOv8s (for edge deployment)
- Framework: Ultralytics PyTorch/ONNX
- Inference Device: NVIDIA Jetson Nano 4GB / Xavier NX
- Input: Real-time video feed from HD camera
- Output: Human bounding boxes, class confidence, coordinates

## 🔧 Detection Pipeline

1. Capture frame from drone camera (30–60 FPS)
2. Pass frame to YOLOv8 model
3. Detect human presence
4. Extract geolocation from GPS
5. Log:
   - Frame image
   - GPS Lat-Long
   - Timestamp
6. Trigger onboard speaker for audible alert

## 📦 Optimizations

- ONNX model conversion for Jetson Nano
- TensorRT acceleration (optional)
- Region-based ROI filtering (to ignore trees, water, etc.)

## 🔍 Accuracy Considerations

| Parameter       | Value                        |
|----------------|------------------------------|
| Model size      | ~5MB (YOLOv8n)               |
| Target accuracy | ≥90% Precision in daylight   |
| FPS target      | ≥20 FPS                      |
| Detection Range | 10–40 meters (altitude-dependent) |


# 🌐 Command & Control Dashboard (GCS)

## 🎯 Objective
To provide a single interface to monitor and manage both Scout and Delivery drones, visualize mission data, and track survivor locations.

## 💻 Features

| Feature                      | Status      |
|-----------------------------|-------------|
| Live drone position on map  | ✅           |
| Survivor pin plotting       | ✅           |
| Drone health stats panel    | ✅           |
| Delivery task trigger       | ✅ (manual)  |
| Log exporter (CSV)          | ✅           |
| Dual-drone real-time sync   | ✅           |

## 🧰 Tech Stack

- Frontend: React.js + TailwindCSS + Leaflet.js
- Backend: Node.js + Express
- Database: Firebase Realtime DB (for demo) or SQLite (offline)
- Map Provider: Mapbox / OpenStreetMap
- Communication: WebSockets / Firebase listeners

## 📐 Screens

- **Map View:** Displays drone paths and survivor GPS pins
- **Mission Timeline:** Logs time, actions, detections, drops
- **Health Panel:** Battery, signal, errors, GPS fix, altitude
- **Kit Delivery Panel:** Trigger drop, confirm success/failure

## ⚙️ Deployment

- Local mode: Raspberry Pi + HDMI or laptop
- Cloud mode: Vercel/Netlify (only if internet is allowed)


# 🧪 Testing & Simulation

## 🎯 Objective
To validate system functionality, safety, and mission readiness under simulated conditions before the final NIDAR mission round.

## 🧪 Types of Testing

### 1. Hardware Tests
- Motor calibration & arm/disarm
- GPS fix & telemetry sync
- Servo drop testing at 20 ft
- Battery drain test (with payload)

### 2. AI Simulation
- Human dummy detection across distances
- Accuracy test in occluded environments
- Lighting sensitivity tests
- FPS benchmarks on Jetson Nano

### 3. End-to-End Mission Simulation
- Upload dummy KML file (arena mock)
- Run scout drone over fixed grid
- Log detections + trigger dummy speaker
- Pass logs to delivery drone → drop at exact GPS

## 🧪 Simulation Tools

| Tool            | Purpose                            |
|-----------------|-------------------------------------|
| Gazebo + PX4    | Drone flight simulation             |
| Python Matplotlib| Plot flight + detection coverage   |
| Ground Dry Run  | 10 dummies over 100m x 100m plot    |

## ✅ Success Criteria

| Task                        | Target                 |
|-----------------------------|------------------------|
| Human detection accuracy    | ≥ 90% precision        |
| Payload delivery accuracy   | Zone A (max points)    |
| Mission duration            | ≤ 30 minutes total     |
| Logging + UI sync latency   | ≤ 2 seconds            |


# ✅ Compliance & Pre-Flight Checklist

Before participating in the final mission round of NIDAR, the entire system must pass a **Pre-Flight Inspection** based on the rulebook. Below is a checklist structured by regulation areas.

## 📦 Drone-Specific Compliance

| Criteria                      | Drone A (Scout) | Drone B (Delivery) |
|------------------------------|------------------|----------------------|
| Max Takeoff Weight < 25 kg  | ✅                | ✅                    |
| Frame within 6x6 ft area     | ✅                | ✅                    |
| Custom Frame (not readymade) | ✅                | ✅                    |
| RTH Enabled                  | ✅                | ✅                    |
| Geofencing Active            | ✅                | ✅                    |
| Battery failsafe setup       | ✅                | ✅                    |
| Manual override blocked      | ✅ (with fallback)| ✅ (with fallback)    |
| Speaker announcement on A    | ✅                | N/A                  |
| Servo drop system            | N/A              | ✅                    |

## 🛑 Safety Tests

- [ ] Motor safety disarm tested
- [ ] GPS Lock before arming confirmed
- [ ] Battery warning buzzer audible
- [ ] Payload weight balance checked
- [ ] Wind tolerance dry-tested
- [ ] Emergency return tested (loss of link)

## ✅ Flight Software Compliance

- [ ] Mission flown via uploaded KML only
- [ ] No flight exceeds 400ft AGL
- [ ] Command station runs both drones’ telemetry
- [ ] All signals on delicensed frequency

> 📌 *Note:* Failure to comply may result in mission disqualification as per Rulebook Section 12.6.


# ✅ Sprint Plan & Progress Tracker

This page logs our agile-style project roadmap using 7 weekly sprints. Each sprint consists of focused tasks mapped from Jira Epics.

---

## 📅 Sprint Timeline

| Sprint # | Focus Area                          | Key Goals                                     | Status  |
|----------|-------------------------------------|-----------------------------------------------|---------|
| Sprint 0 | Setup + Planning                    | Finalize tools, repo, Jira board              | ✅ Done |
| Sprint 1 | Scout Drone Hardware + Flight       | PX4 config, frame, GPS, camera integration    | 🔄 In Progress |
| Sprint 2 | AI Inference + Geotag Logging       | YOLOv8 + speaker + GPS+DB                     | ⏳ Pending |
| Sprint 3 | Delivery Drone Payload Mechanics    | Servo + drop path + test drops                | ⏳ Pending |
| Sprint 4 | GCS Dashboard Integration           | Map, survivor pins, logs, mission panel       | ⏳ Pending |
| Sprint 5 | RTH, Failsafe, Pre-Flight Testing   | All compliance features                       | ⏳ Pending |
| Sprint 6 | Pitch Decks + Final Dry Run         | Design + Business Pitch + Testing             | ⏳ Pending |

---

## 🧩 Progress Tracker (Kanban Metrics)

- 🟩 **Total Tasks:** 55
- ✅ **Completed:** 5
- 🚧 **In Progress:** 8
- ⏳ **Remaining:** 42

> 📌 Use GitHub Projects or Jira to update these in real-time.

# ✅ Presentations & Business Pitch

As part of NIDAR Phase 1A & 1B, the team must deliver two distinct presentations to the jury:

---

## 🛠️ Phase 1A: Technical Design Deck

### 🔧 Minimum Slides

- ✅ Team Introduction & Roles
- ✅ Drone A & B CAD views
- ✅ Airframe Materials & Build Process
- ✅ Flight Controller & Autonomy Stack
- ✅ Computer Vision Model + Pipeline
- ✅ Ground Control System Overview
- ✅ Safety & Fail-safes
- ✅ Innovation & Modular Strategy

---

## 💼 Phase 1B: Business Pitch Deck

### 💰 Minimum Slides

- ✅ Market Need (Disaster Response)
- ✅ Target Stakeholders (NDRF, NGOs, Govt)
- ✅ How Our Tech Solves It Better
- ✅ Cost Breakdown & Current Funding
- ✅ Competitive Landscape / Differentiator
- ✅ Go-to-Market (Post NIDAR)
- ✅ Pricing Strategy / SaaS Integration
- ✅ Team Vision & Long-Term Impact

---

📎 Upload Final Decks to:
- `/docs/decks/phase1a-design-deck.pdf`
- `/docs/decks/phase1b-business-pitch.pdf`

# 📎 Resources & References

This section contains useful documentation, technical links, and learning resources used to build this system.

---

## 📖 NIDAR Official Documents

- [✔️ Rulebook Summary PDF](link to repo file)
- [✔️ KML Arena Sample (to be uploaded)](link)
- [✔️ Accuracy Zone Diagram (for delivery)](link)

---

## 📚 Tech References

- PX4 Autopilot Docs: https://docs.px4.io/
- YOLOv8 Docs: https://docs.ultralytics.com/
- MAVSDK Python: https://mavsdk.mavlink.io/main/en/
- Jetson AI Deployment: https://developer.nvidia.com/embedded
- DFPlayer Mini Audio Control: https://wiki.dfrobot.com/DFPlayer_Mini

---

## 🛠 Tools & Components

| Tool / Lib            | Use Case                        |
|------------------------|---------------------------------|
| Jetson Nano            | CV inference onboard            |
| Pixhawk / Cube Orange  | Flight control & KML nav        |
| Firebase / SQLite      | Live survivor logs              |
| Leaflet.js + React     | GCS Dashboard                   |
| Servo motor + Arduino  | Payload drop logic              |
