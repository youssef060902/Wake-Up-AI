# 👁️ Wake Up AI

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=for-the-badge&logo=mediapipe&logoColor=white)

An AI-powered web application that detects prolonged eye closure
in real time using Computer Vision and facial landmark tracking.

## 🌐 Live Demo

[🚀 Try Wake Up AI](https://wake-up-eyes.earnedfoal64.chatgpt.site)

## 🎯 Project Overview

Wake Up AI is a Computer Vision project designed to monitor
eye activity through a webcam and trigger an audio alert
when both eyes remain closed for a configurable duration.

The entire inference process runs directly in the browser,
ensuring that camera frames remain on the user's device.

## ✨ Features

- Real-time face detection
- Eye opening and closure detection
- Facial landmark tracking
- Independent monitoring of both eyes
- Visual feedback with green and red landmarks
- Customizable alert duration
- Voice alert saying "Wake Up!"
- Real-time countdown
- Browser-based AI inference
- No backend required

## 🧠 How It Works

1. Capture video frames from the webcam.
2. Detect facial landmarks using MediaPipe Face Landmarker.
3. Extract eye blink blendshape scores.
4. Determine the state of each eye.
5. Measure the duration of simultaneous eye closure.
6. Trigger a visual and audio alert when the threshold is reached.

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| HTML5 | Application structure |
| CSS3 | User interface and styling |
| JavaScript | Application logic |
| MediaPipe Face Landmarker | Facial landmark detection |
| Canvas API | Real-time landmark visualization |
| Web Speech API | Voice notifications |
| Web Audio API | Audio alerts |

## 🤖 AI Model

This project uses Google's pretrained MediaPipe Face Landmarker.

The model provides facial landmarks and facial expression
blendshape scores, including:

- eyeBlinkLeft
- eyeBlinkRight

These scores are used to estimate whether each eye is
open or closed.

## 📊 Detection Logic

| Eye State | System Response |
|-----------|----------------|
| Eyes open | Green landmarks |
| Eyes closed | Red landmarks |
| Brief blink | No alert |
| Prolonged closure | Voice and visual alert |
| Face not detected | Reset timer |

## ⚙️ Configuration

| Parameter | Default Value |
|-----------|---------------|
| Eye closure threshold | 0.5 |
| Alert delay | 2 seconds |
| Minimum delay | 0.5 seconds |
| Maximum delay | 5 seconds |
| Landmarks displayed per eye | 8 |

## 📂 Project Structure

    Wake-Up-AI/
    ├── WakeUp.html
    └── README.md

## 🚀 Getting Started

### Clone the repository

    git clone https://github.com/youssef060902/Wake-Up-AI.git

### Navigate to the project

    cd Wake-Up-AI

### Run the application

    python -m http.server 8000

Open your browser at:

    http://localhost:8000/WakeUp.html

Allow camera access and start detection.

## 🔒 Privacy

- No video recording
- No webcam images uploaded to a server
- Local AI inference
- Internet connection required to load model assets

## 📚 Concepts Applied

- Artificial Intelligence
- Computer Vision
- Deep Learning
- Facial Landmark Detection
- Real-time Inference
- Feature Extraction
- Threshold-based Classification
- Human-Computer Interaction

## 🔮 Future Improvements

- Train a custom CNN for eye classification
- Compare CNN and MediaPipe performance
- Implement eye aspect ratio (EAR)
- Add yawning detection
- Add head pose estimation
- Implement personalized threshold calibration
- Add a fatigue monitoring dashboard
- Improve performance in low-light conditions

## ⚠️ Disclaimer

This application is an educational Computer Vision prototype.
Eye closure alone cannot reliably determine whether a person
is asleep or fatigued.

It should not be used as a safety-critical system or while driving.

## 👨‍💻 Author

Developed by [Youssef](https://github.com/youssef060902)

## ⭐ Support

If you find this project interesting, consider giving it a star!
