# 🏋️ PoseGuru – AI-Based Human Pose Correction System

**AI-Powered Human Pose Detection, Temporal Analysis, and Actionable Exercise Guidelines**

## 📌 Project Overview

PoseGuru is an AI-powered, real-time Human Pose Detection and Correction System designed to analyze human body movements, evaluate exercise posture, and provide actionable feedback to improve workout performance.

Traditional pose detection systems primarily focus on identifying body landmarks in individual video frames. However, accurate exercise evaluation requires more than detecting body positions at a particular moment. It requires understanding how the body moves over time.

PoseGuru addresses this limitation by integrating **Temporal Analysis** with AI-based human pose estimation. It continuously tracks body landmarks, analyzes movement patterns, evaluates exercise sequences, and identifies incorrect postures throughout an exercise.

The system provides real-time, on-screen guidance to help users correct their posture, maintain proper exercise techniques, and reduce the risk of injuries caused by incorrect movements.

## 🎯 Problem Statement

Many individuals perform physical exercises without proper supervision or professional guidance. Incorrect posture, improper movement patterns, and inconsistent exercise techniques can reduce workout effectiveness and increase the possibility of injuries.

Existing pose detection systems can identify human body landmarks, but analyzing a single frame is insufficient to understand the complete movement of an exercise.

For example:
- A person may have the correct posture at the beginning but perform the movement incorrectly during execution.
- Incorrect joint angles may occur temporarily during an exercise.
- A single-frame detection system may fail to recognize incomplete or inconsistent movements.
- Users need immediate and understandable feedback rather than just visual body landmark detection.

**PoseGuru aims to overcome these challenges through continuous pose tracking and temporal movement analysis.**

## 💡 Project Objectives

- Develop a real-time human pose detection system using computer vision.
- Identify and track important body landmarks and joint positions.
- Analyze body posture and joint angles during exercise execution.
- Apply temporal analysis to understand continuous body movements.
- Detect incorrect exercise postures and movement patterns.
- Provide actionable feedback to help users correct their posture.
- Track exercise movements and repetitions.
- Develop an interactive interface using Streamlit.

## ✨ Key Features

### 1. Real-Time Human Pose Detection
- Detects the human body using a webcam or video input.
- Identifies important body landmarks such as shoulders, elbows, wrists, hips, knees, and ankles.
- Visualizes detected landmarks and skeletal connections.
- Tracks body positions continuously.

### 2. Posture Analysis and Correction
- Evaluates body alignment using detected landmarks.
- Calculates relevant joint angles to assess exercise posture.
- Identifies potential posture deviations.
- Provides corrective instructions based on detected movement patterns.

### 3. Temporal Movement Analysis
- Analyzes body movements across consecutive video frames.
- Tracks changes in joint positions and angles over time.
- Evaluates the complete exercise movement instead of relying on individual frames.
- Helps identify inconsistent movements and incorrect exercise execution.

### 4. Exercise Tracking
- Monitors exercise movements throughout the workout.
- Tracks exercise repetitions based on movement patterns.
- Evaluates exercise execution and movement consistency.
- Supports continuous exercise monitoring.

### 5. Actionable On-Screen Feedback
- Displays posture-related feedback in real time.
- Highlights incorrect body positioning.
- Provides guidance to help users improve their exercise technique.
- Presents exercise analysis through an interactive interface.

### 6. Interactive Streamlit Interface
- Provides a simple and user-friendly interface.
- Displays real-time pose detection results.
- Presents posture analysis and exercise feedback.
- Makes the system accessible without requiring complex software interaction.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language and application development |
| OpenCV | Video processing, webcam access, and image manipulation |
| MediaPipe | Human pose estimation and body landmark detection |
| TensorFlow | Machine learning and deep learning framework |
| Streamlit | Interactive web application interface |

## ⚙️ System Architecture

PoseGuru follows a computer vision and AI-based processing pipeline.

**System Workflow:**

1. **Video Input:** Captures live video through a webcam or processes video input.
2. **Frame Processing:** OpenCV processes incoming video frames.
3. **Pose Detection:** MediaPipe detects human body landmarks and skeletal connections.
4. **Feature Extraction:** Extracts relevant joint coordinates and calculates joint angles.
5. **Temporal Analysis:** Analyzes changes in body positions and joint angles across consecutive frames.
6. **Posture Evaluation:** Evaluates exercise movements against defined posture conditions.
7. **Feedback Generation:** Identifies potential errors and generates corrective instructions.
8. **Visualization:** Displays the detected pose, exercise information, and feedback through Streamlit.

## 🧠 Understanding Temporal Analysis

Temporal Analysis is one of the core concepts behind PoseGuru.

Traditional pose estimation identifies the human body's position in a single frame. Temporal analysis goes further by examining how body positions change across multiple consecutive frames.

For example, consider a person performing a squat:

- **Initial Position:** Identifies the standing posture.
- **Descent Phase:** Tracks the downward movement of the hips and knees.
- **Bottom Position:** Evaluates the posture at the lowest point of the squat.
- **Ascent Phase:** Tracks the upward movement.
- **Completion:** Determines whether the person has returned to the initial position.

By analyzing these movement stages, PoseGuru can evaluate the exercise as a continuous sequence rather than treating every frame independently.

This approach helps identify movement inconsistencies, incorrect joint positions, and incomplete exercise repetitions.

## 🔄 Application Workflow

```text
        Webcam / Video Input
                |
                v
        Video Frame Capture
                |
                v
        OpenCV Frame Processing
                |
                v
        MediaPipe Pose Detection
                |
                v
        Body Landmark Extraction
                |
                v
        Joint Angle Calculation
                |
                v
        Temporal Movement Analysis
                |
                v
        Posture Evaluation
                |
                v
        Corrective Feedback
                |
                v
        Streamlit Dashboard
```

## 📂 Project Structure

```text
PoseGuru/
│
├── app.py                  # Streamlit application entry point
├── requirements.txt        # Project dependencies
├── README.md               # Project documentation
│
├── models/                 # Machine learning models
│
├── utils/                  # Supporting functions
│   ├── pose_detection.py   # Human pose detection
│   ├── angle_calculation.py# Joint angle calculations
│   └── temporal_analysis.py# Movement sequence analysis
│
├── assets/                 # Images and application resources
│
└── data/                   # Sample data and exercise references
```

*Note: This is a suggested repository structure. Adjust the filenames and folders according to your actual implementation.*

## 🚀 Installation and Setup

### Prerequisites

- Python 3.9 or compatible version
- Webcam or video input
- Git
- pip package manager

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/PoseGuru.git
```

### Step 2: Navigate to the Project Directory

```bash
cd PoseGuru
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Run the Application

```bash
streamlit run app.py
```

The application will open in your default browser.

## 📊 Expected Output

The application is designed to provide:

- Real-time human body landmark detection.
- Visual representation of body joints and skeletal connections.
- Joint angle and posture analysis.
- Continuous exercise movement monitoring.
- Exercise repetition tracking.
- On-screen posture correction guidelines.

## 🔮 Future Enhancements

- Support for additional exercises such as push-ups, lunges, planks, and deadlifts.
- Advanced temporal models such as LSTM or other sequence-learning architectures.
- Personalized exercise recommendations based on movement analysis.
- Exercise performance scoring.
- Workout history and progress tracking.
- Voice-based posture correction.
- Mobile application integration.
- Advanced movement classification using deep learning.

## 🌟 Project Highlights

- Combines Artificial Intelligence and Computer Vision for real-time human movement analysis.
- Uses MediaPipe for human pose estimation.
- Integrates temporal analysis to understand continuous exercise movements.
- Focuses on actionable feedback rather than basic pose visualization.
- Provides an interactive application using Streamlit.

## 👨‍💻 Author

**Udhaya P**

B.Tech – Artificial Intelligence and Data Science

**Project:** PoseGuru – AI-Based Human Pose Correction System

---

*PoseGuru – Move Better. Train Smarter. Improve Your Form.*
