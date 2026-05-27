# AI Smart Theft Alert System

An AI + IoT based smart theft alert system using ESP32, Laser Security, OpenCV, CNN, and Telegram Alerts.

---

# 📌 Overview

This project is a real-time intelligent surveillance system that combines:

- ESP32
- Laser + LDR Security
- Python Automation
- OpenCV
- CNN Deep Learning
- Telegram Alerts
- Mobile Camera Streaming

The system detects intrusion using a laser beam. When the laser beam is interrupted, ESP32 triggers the AI pipeline. Python captures an image from the live camera feed, processes it using CNN, and sends a Telegram alert with the captured image.

---

# 🚀 Features

- Real-time intrusion detection
- AI-powered human detection
- CNN image classification
- Telegram instant alerts
- Mobile camera streaming
- Laser security mechanism
- Smart surveillance automation
- Low-cost IoT security solution

---

# 🛠 Technologies Used

| Technology | Purpose |
|---|---|
| ESP32 | Main Controller |
| Python | AI Processing |
| OpenCV | Image Capture |
| CNN | Human Detection |
| Telegram Bot | Alert Notification |
| IP Webcam | Mobile Camera Streaming |
| TensorFlow/Keras | Deep Learning |

---

# 📦 Hardware Components

| Component | Quantity |
|---|---|
| ESP32 Dev Board | 1 |
| Laser Module | 1 |
| LDR Sensor | 1 |
| LED | 1 |
| Buzzer | 1 |
| 10K Resistor | 1 |
| Breadboard | 1 |
| Jumper Wires | Multiple |
| Mobile Phone | 1 |
| Laptop/PC | 1 |

---

# 🔌 Hardware Connections

## LDR Connection

```text
LDR → GPIO34
LDR → 3.3V
10K Resistor → GND
```

---

## Buzzer Connection

```text
Positive → GPIO26
Negative → GND
```

---

## LED Connection

```text
Positive → GPIO27
Negative → GND
```

---

## Laser Module

```text
VCC → 3.3V
GND → GND
```

---

# 🧠 System Architecture

```text
Laser Beam
    ↓
LDR Sensor
    ↓
ESP32 Detection
    ↓
Serial Communication
    ↓
Python Trigger
    ↓
Camera Capture
    ↓
CNN Detection
    ↓
Telegram Alert
    ↓
User Notification
```

---

# ⚙️ Complete Working Process

---

## STEP 1 — Laser Security Setup

A laser beam continuously falls on the LDR sensor.

During normal conditions:

- Laser reaches the LDR
- ESP32 reads stable values
- System remains safe

---

## STEP 2 — Intrusion Detection

When someone crosses the laser beam:

- Laser path gets interrupted
- LDR value changes
- ESP32 detects intrusion

Immediately:

- LED turns ON
- Buzzer activates
- Intrusion signal is generated

---

## STEP 3 — ESP32 Communication

After detecting intrusion:

- ESP32 sends a trigger signal to Python
- Communication happens through serial connection

This connects hardware with the AI pipeline.

---

## STEP 4 — Mobile Camera Streaming

The mobile camera streams live video using the IP Webcam application.

The Python system accesses the live stream.

---

## STEP 5 — Image Capture

When intrusion is detected:

- Python captures an image
- The image is saved locally

This image becomes the AI input.

---

## STEP 6 — CNN Detection

The CNN model analyzes the image.

The system classifies the object as:

- Human
- Animal
- Empty Scene

Confidence score is generated.

---

## STEP 7 — Telegram Alert

If a human is detected:

- Telegram bot sends alert
- Captured image is attached
- User receives instant notification

---

# 📂 Dataset Structure

```text
dataset/
│
├── human/
├── animal/
└── empty/
```

---

## Human Dataset

Contains:

- Walking people
- Standing people
- Different poses
- Different lighting conditions

---

## Animal Dataset

Contains:

- Dogs
- Cats
- Cows
- Other animals

---

## Empty Dataset

Contains:

- Empty rooms
- Empty hallways
- Empty outdoor areas

---

# 🖼 Images Folder

```text
images/
│
├── detections/
├── alerts/
├── logs/
└── telegram_alert_sample.jpg
```

---

# 📲 Telegram Alert System

The Telegram bot sends:

- Detection result
- Confidence score
- Timestamp
- Captured image

Example:

```text
🚨 SECURITY ALERT

Human Detected
Confidence: 97%
Time: 04:50 PM
```

---

# 📁 Project Structure

```text
AI-Smart-Surveillance-System/
│
├── esp32/
│
├── python/
│
├── dataset/
│   ├── human/
│   ├── animal/
│   └── empty/
│
├── images/
│
└── README.md
```

---

# 💻 Software Requirements

- Arduino IDE
- Python
- OpenCV
- TensorFlow
- Telegram
- IP Webcam App

---

# 📱 Mobile Applications

| App | Purpose |
|---|---|
| IP Webcam | Camera Streaming |
| Telegram | Alert Notification |

---

# 🎯 Use Cases

- Smart Home Security
- Office Surveillance
- College Security
- Hostel Monitoring
- Warehouse Security
- Research Projects
- Final Year Projects
- AI + IoT Demonstration

---

# 🔥 Advantages

- Real-time detection
- Smart AI classification
- Low-cost setup
- Instant notifications
- Easy scalability
- Intelligent automation

---

# 🔮 Future Improvements

- Face Recognition
- Weapon Detection
- Cloud Dashboard
- Firebase Integration
- Mobile App
- Live Tracking
- Voice Alarm System
- Night Vision Support

---

# 🌍 Project Vision

This project demonstrates how Artificial Intelligence and IoT can work together to create intelligent and affordable surveillance systems.

The aim is to build smart real-time security solutions capable of protecting homes, offices, and industrial environments using modern AI technologies.

---

# ▶️ How To Run

## Step 1

Setup hardware connections.

---

## Step 2

Upload ESP32 firmware.

---

## Step 3

Start IP Webcam on mobile.

---

## Step 4

Run Python AI system.

---

## Step 5

Interrupt laser beam.

---


## Step 6

Receive Telegram alert.

---
# 👨‍💻 Authors

| Name | Role |
|---|---|
| Hemant Sharma | AI, IoT & Computer Vision Developer |
| Himanshi Jain | AI Research, CNN Training & System Documentation |
| Himanshu Tiwari | Hardware Integration, IoT Systems & Embedded Development |

---

# 🤝 Connect With Us

## Hemant Sharma

🔹 AI + IoT Developer  
🔹 Computer Vision Enthusiast  
🔹 Smart Surveillance Systems  

📧 Email:  
hemant.sharma2871@gmail.com

💼 LinkedIn:  
https://www.linkedin.com/in/hemant-sharma-3135b4290

---

## Himanshu Tiwari

🔹 Deep Learning & AI Research  
🔹 CNN Model Optimization  
🔹 Technical Documentation & System Design  

📧 Email:  
tiwarihimanshu0211@gmail.com

💼 LinkedIn:  
www.linkedin.com/in/himanshu-kumar-tiwari

---

## Himanshi Jain

🔹 Embedded Systems Developer  
🔹 ESP32 & Hardware Integration  
🔹 IoT Automation & Smart Devices  

📧 Email:  
himanshi.20.jain@gmail.com

💼 LinkedIn:  
https://www.linkedin.com/in/himanshi-jain-341176337/

---

# ⭐ Support The Project

If you found this project useful:

- ⭐ Star this repository
- 🍴 Fork the repository
- 📢 Share the project
- 🤝 Contribute to development

---
