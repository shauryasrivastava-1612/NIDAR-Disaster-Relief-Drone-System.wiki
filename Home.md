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

