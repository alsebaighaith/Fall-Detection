# 🛡️ AI-Powered Fall Detection & Risk Assessment

An intelligent fall detection system that combines **Computer Vision (CV)** and **Large Language Models (LLMs)** to monitor human movement and assess the severity of potential falls.

Unlike traditional systems that only detect falls, this project performs a **clinical-style risk assessment** to help determine whether **emergency services should be contacted**.

---

# 🌟 Overview

The system uses **YOLOv8** for real-time person detection in video feeds.
When a potential fall is detected using **bounding box geometry**, the system captures the frame and sends it to a **vision-capable LLM** for safety analysis.

The AI model then evaluates the situation and determines:

* Risk level
* Consciousness indicators
* Body posture
* Whether an ambulance may be required

---

# 🚀 Key Features

### Real-time Person Tracking

Uses the **YOLOv8 nano model** for fast and lightweight human detection.

### Geometric Fall Detection

A fall is flagged when the **bounding box aspect ratio** changes:

[
h / w < 1
]

This typically indicates that the person is lying down rather than standing.

### AI Risk Assessment

Integrates **Groq API** with a vision-capable LLM to analyze:

* Body position
* Possible head impact
* Signs of consciousness
* Severity of the fall

### Dynamic Visual Feedback

Real-time overlays on the video showing:

* Fall detection status
* Risk level
* Emergency recommendation

### Automated Incident Reporting

Every detected fall produces a **structured JSON report**.

---

# 🛠️ Tech Stack

| Component            | Technology                                |
| -------------------- | ----------------------------------------- |
| Object Detection     | YOLOv8 (Ultralytics)                      |
| Inference Engine     | Groq Cloud API                            |
| Vision Model         | meta-llama/llama-4-scout-17b-16e-instruct |
| Image Processing     | OpenCV                                    |
| Programming Language | Python 3.12+                              |

---

# 📦 Installation

Install the required dependencies:

```bash
pip install ultralytics opencv-python groq
```

---

# ⚙️ How It Works

### 1️⃣ Detection

The system detects people in each video frame using **YOLOv8**.

### 2️⃣ Trigger

A fall event is triggered if:

```
height < width
```

This suggests that the person may be lying on the ground.

### 3️⃣ Frame Analysis

The system:

1. Captures a frame of the fall
2. Converts it to **Base64**
3. Sends it to the LLM using the **Groq API**

### 4️⃣ Risk Evaluation

The AI evaluates the fall using **5 risk levels**:

| Risk Level | Description        | Ambulance   |
| ---------- | ------------------ | ----------- |
| Level 1    | Minimal risk       | ❌ No        |
| Level 2    | Mild risk          | ❌ No        |
| Level 3    | Moderate risk      | ⚠️ Possibly |
| Level 4    | Serious risk       | ✅ Yes       |
| Level 5    | Critical condition | 🚑 Yes      |

### 5️⃣ Output

The processed video is saved as:

```
output_fall.mp4
```

The video contains:

* Detection status
* Risk score
* AI reasoning
* Emergency recommendation

---

# 📝 Example AI Response

Example structured JSON returned by the LLM:

```json
{
  "fall_detected": true,
  "risk_level": 2,
  "should_call_ambulance": false,
  "confidence": 80,
  "reason": "The person appears to have fallen but is on all fours and seems conscious."
}
```

---

# 🔑 Configuration

To enable AI analysis you must add your **Groq API key** inside the function:

```
send_frame_to_llm()
```

Example:

```python
client = Groq(api_key="YOUR_API_KEY")
```

---

# ⚠️ Notes

* This project requires a **valid Groq API key** to enable AI risk analysis.
* Without the API key, the system will still detect falls but **won't perform medical risk evaluation**.

---

# 📌 Future Improvements

* Multi-person fall tracking
* Temporal analysis across multiple frames
* Integration with smart home systems
* Automatic emergency alert notifications
* Deployment on edge devices (Jetson / Raspberry Pi)

---

# 👨‍💻 Author

Ghaith Al Sebai
