<div align="center">

# 🚦 Smart Pedestrian Traffic Light System

### AI-powered crosswalk controller using YOLOv8 + OpenCV

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue?style=flat-square&logo=python)](https://python.org)
[![YOLOv8](https://img.shields.io/badge/YOLOv8-Ultralytics-purple?style=flat-square)](https://ultralytics.com)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.8%2B-green?style=flat-square&logo=opencv)](https://opencv.org)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Raspberry%20Pi%20%7C%20PC-orange?style=flat-square)](https://raspberrypi.com)

<br/>

> **Automatically turns the traffic light RED when 10+ pedestrians are detected AND it is a busy hour, ensuring safe road crossing without manual intervention.**

<br/>

</div>

---

## 📌 Table of Contents

- [How It Works](#-how-it-works)
- [Features](#-features)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Usage](#-usage)
- [Configuration](#-configuration)
- [Busy Hour Schedule](#-busy-hour-schedule)
- [Light State Machine](#-light-state-machine)
- [Raspberry Pi GPIO Wiring](#-raspberry-pi-gpio-wiring)
- [Running Tests](#-running-tests)
- [Tech Stack](#-tech-stack)
- [Author](#-author)

---

## 🧠 How It Works

The system uses **two conditions** that must both be `True` at the same time to trigger a RED light:

```
Condition 1:  People detected at crosswalk  ≥  threshold (default: 10)
Condition 2:  Current time is within a busy hour window
                  ──────────────────────────────────────
                  Both TRUE  →  GREEN → YELLOW (3s) → RED (30s) → GREEN
                  One FALSE  →  Stay GREEN
```

**Detection Pipeline (3 layers):**

```
Camera Frame
    │
    ▼
[ Layer 1 ]  YOLOv8 Object Detection     →  raw bounding boxes
    │
    ▼
[ Layer 2 ]  Confidence Filter           →  removes weak detections (< 0.50)
    │
    ▼
[ Layer 3 ]  Size Filter                 →  removes tiny/noise boxes (< 500px²)
    │
    ▼
Final People Count  ──►  Traffic Light Decision
```

---

## ✨ Features

| Feature | Description |
|--------|-------------|
| 🎯 **Real-time detection** | YOLOv8 nano model — fast and lightweight |
| 🕐 **Busy hour awareness** | Morning, lunch, evening rush detection |
| 🚦 **3-state light machine** | GREEN → YELLOW → RED → GREEN cycle |
| 📷 **Live camera overlay** | Bounding boxes, confidence scores, HUD |
| 🖥️ **Demo mode** | Run without a real camera for testing |
| 🍓 **Raspberry Pi GPIO** | Drive real traffic light hardware |
| 📝 **Event logging** | Coloured console + persistent `.log` file |
| ⚙️ **Fully configurable** | Threshold, confidence, durations via CLI |
| 🧪 **Unit tested** | Full test suite included |

---

## 📁 Project Structure

```
smart_traffic/
│
├── main.py                        ← Entry point — run this file
├── requirements.txt               ← Python dependencies
├── README.md                      ← You are here
│
├── core/
│   ├── detector.py                ← YOLOv8 pedestrian detection (3-layer pipeline)
│   ├── time_analyzer.py           ← Busy hour scoring and detection
│   └── traffic_controller.py     ← Light state machine + main orchestrator
│
├── utils/
│   ├── display.py                 ← OpenCV drawing: boxes, HUD, light widget
│   └── logger.py                  ← Coloured console + file logging
│
└── tests/
    └── test_all.py                ← Unit tests for all components
```

---

## ⚙️ Installation

### Step 1 — Clone the repository

```bash
git clone https://github.com/yourusername/smart-pedestrian-traffic-light.git
cd smart-pedestrian-traffic-light
```

### Step 2 — Install dependencies

```bash
pip install -r requirements.txt
```

> **Note:** YOLOv8 model weights (`yolov8n.pt`, ~6 MB) are downloaded **automatically** on first run.

### Step 3 — Raspberry Pi only (optional)

```bash
pip install RPi.GPIO
```

---

## 🚀 Usage

### Demo mode — no camera needed

```bash
python main.py --demo
```

Runs through 5 pre-built scenarios (morning rush, off-peak, lunch, etc.) and shows exactly how the light responds.

### Live webcam

```bash
python main.py
```

### Video file

```bash
python main.py --source path/to/video.mp4
```

### Custom settings

```bash
# Change people threshold to 8, confidence to 60%
python main.py --threshold 8 --conf 0.6

# Run headless (no window — for servers)
python main.py --no-display

# Enable real GPIO on Raspberry Pi
python main.py --gpio
```

### All CLI options

| Argument | Default | Description |
|----------|---------|-------------|
| `--source` | `0` | Camera index or video file path |
| `--threshold` | `10` | Number of people to trigger the light |
| `--conf` | `0.5` | YOLO detection confidence (0.0–1.0) |
| `--demo` | `False` | Run demo without camera |
| `--gpio` | `False` | Enable Raspberry Pi GPIO pins |
| `--no-display` | `False` | Run headless (no OpenCV window) |

---

## 🔧 Configuration

Edit constants inside each file to change default behaviour:

**`core/time_analyzer.py`** — Busy hour windows
```python
BUSY_WINDOWS = [
    (7,  9,  "Morning rush"),
    (12, 13, "Lunch hour"),
    (17, 19, "Evening rush"),
]
```

**`core/traffic_controller.py`** — Light timing
```python
YELLOW_DURATION = 3    # seconds of warning before RED
RED_DURATION    = 30   # seconds pedestrians have to cross
DETECT_INTERVAL = 0.5  # how often to run AI detection (seconds)
```

**`core/detector.py`** — Detection sensitivity
```python
MIN_CONFIDENCE = 0.50   # ignore detections below this score
MIN_BOX_AREA   = 500    # ignore boxes smaller than this (pixels²)
```

---

## 🕐 Busy Hour Schedule

The system scores how deep into a busy window the current time is (0.0 = edge, 1.0 = peak):

| Window | Hours | Peak time |
|--------|-------|-----------|
| 🌅 Morning rush | 07:00 – 09:00 | 08:00 |
| 🍽️ Lunch hour | 12:00 – 13:00 | 12:30 |
| 🌆 Evening rush | 17:00 – 19:00 | 18:00 |
| 😴 Off-peak | All other times | — |

---

## 🚦 Light State Machine

```
            ┌─────────────────────────────────┐
            │                                 │
            ▼                                 │
       ┌─────────┐   Both conditions met   ┌──────────┐
       │  GREEN  │ ──────────────────────► │  YELLOW  │
       └─────────┘                         └──────────┘
            ▲                                   │
            │                                3 seconds
            │                                   │
            │                                   ▼
       30 seconds                          ┌─────────┐
       elapsed                             │   RED   │
            └───────────────────────────── └─────────┘
                                     pedestrians cross
```

| State | Duration | Trigger |
|-------|----------|---------|
| 🟢 GREEN | Until both conditions met | Default state |
| 🟡 YELLOW | 3 seconds | 10+ people AND busy hour |
| 🔴 RED | 30 seconds | Pedestrians cross safely |

---

## 🍓 Raspberry Pi GPIO Wiring

```
Raspberry Pi          Traffic Light
─────────────         ─────────────
BCM Pin 17  ──────►   RED    bulb
BCM Pin 27  ──────►   YELLOW bulb
BCM Pin 22  ──────►   GREEN  bulb
GND         ──────►   Common ground
```

> ⚠️ **Always use a 220Ω resistor** between each GPIO pin and LED to prevent hardware damage.

Enable GPIO mode:
```bash
python main.py --gpio
```

---

## 🧪 Running Tests

```bash
python tests/test_all.py
```

Expected output:
```
==================================================
  TimeAnalyzer Tests
==================================================
  [PASS] Hour 07:00 → busy=True  score=0.47  label=Morning rush
  [PASS] Hour 08:00 → busy=True  score=0.53  label=Morning rush
  [PASS] Hour 10:00 → busy=False score=0.00  label=Off-peak
  ...
  Result: 8/8 passed

==================================================
  Traffic Light State Machine Tests
==================================================
  Scenario A: Off-peak + 3 people  → PASS (stayed GREEN)
  Scenario B: Busy + 5 people      → PASS (stayed GREEN)
  Scenario C: Busy + 12 people     → PASS (went YELLOW → RED)

==================================================
  Summary: 3/3 test groups passed
```

---

## 🛠️ Tech Stack

| Technology | Purpose |
|-----------|---------|
| [Python 3.9+](https://python.org) | Core language |
| [YOLOv8 (Ultralytics)](https://ultralytics.com) | Real-time person detection |
| [OpenCV](https://opencv.org) | Camera capture and frame annotation |
| [NumPy](https://numpy.org) | Frame processing and array math |
| [RPi.GPIO](https://pypi.org/project/RPi.GPIO/) | Raspberry Pi hardware control |

---

## 🎓 About This Project

This project was built as a **smart city / IoT AI project** combining:

- **Computer vision** — detecting people in real time using deep learning
- **Context awareness** — understanding rush hour patterns by time of day
- **Embedded systems** — controlling real hardware via GPIO pins
- **Clean software design** — modular, tested, and fully documented code

The detection pipeline uses a 3-layer filtering approach (YOLO → confidence → size) inspired by multi-layer validator design patterns, which removes false positives and makes the system robust in noisy real-world conditions.

---

## 👤 Author

**Your Name**
- GitHub: [@Javid-Mushtan](https://github.com/Javid-Mushtan)
- Project link: [smart-pedestrian-traffic-light](https://github.com/Javid-Mushtan/smart-pedestrian-traffic-light)

---

## 📄 License

This project is licensed under the **MIT License** — feel free to use, modify, and share.

---

<div align="center">

Made with ❤️ | Smart City AI Project

⭐ **Star this repo if you found it useful!**

</div>
