# 🛡️ Fall Detection and Prevention for Elderly Members using AI

![System Architecture](./review2Arch.drawio.png)

## 📌 Overview

This project presents an AI-based fall detection system designed to monitor elderly individuals through CCTV footage and automatically detect falls using deep learning and pose estimation techniques. Once a fall is detected, the system immediately triggers an alert to caregivers or concerned authorities.

Our goal is to enhance safety and response times, especially for seniors living alone or in care homes.

---

## 🧠 System Architecture

The detection pipeline is divided into three main layers:

### 1. **Input Layer**
- **CCTV Camera** captures real-time footage of the monitored area.

### 2. **Processing Layer**
- **YOLO Model (You Only Look Once)**: Performs fast and accurate human detection in each video frame.
- **MediaPipe Pose Estimation Model**: Extracts key body landmarks to understand human posture.
- **Decision Fusion Module**: Combines the outputs from both models using probabilistic techniques to make a more accurate fall detection decision.

### 3. **Output Layer**
- The fused decision is used to check:
  - ✅ If a fall is detected → **An alert is automatically sent**.
  - ❌ If no fall is detected → **System continues monitoring**.

---


---

## 🧪 Demo

### 📹 Test Video
A sample video is used to validate the pipeline, showcasing a simulated fall event. The system accurately detects the fall and sends an alert.

### 🖼️ Detection Outputs
**YOLO model**


**False Negative using the YOLO model**

**Fusion Model Output**



---

## 🚀 Features

- 🔍 **Accurate Human Detection** using YOLOv5
- 🧍‍♂️ **Pose Understanding** using MediaPipe Pose
- 🧠 **Decision Fusion** for higher reliability
- 🔔 **Automatic Alert System**
- 📷 **Real-time Monitoring via CCTV**

---

## 📦 Requirements

- Python 3.8+
- OpenCV
- PyTorch
- MediaPipe
- NumPy

Install dependencies:
```bash
pip install -r requirements.txt

