# 🖐️ Finger Detection using Raspberry Pi 4B

This project demonstrates **real-time finger detection** using a Raspberry Pi 4B, Pi Camera, and MediaPipe.  
It tracks hand landmarks and counts the number of raised fingers, displaying the result on a live video feed.  

---

## 📌 Features
- Detects a single hand using **MediaPipe Hands**.
- Counts raised fingers (Thumb, Index, Middle, Ring, Pinky).
- Displays **finger landmarks** and count in real time.
- Runs directly on Raspberry Pi 4B with Pi Camera (Picamera2 + libcamera).

---

## 🛠️ Hardware Requirements
- Raspberry Pi 4B (4GB recommended)  
- Raspberry Pi Camera Module (libcamera supported) / USB Camera  
- HDMI Monitor, Keyboard, Mouse  

---

## 💻 Software Requirements
- Python 3.9+  
- OpenCV  
- MediaPipe  
- NumPy  
- Picamera2 (Raspberry Pi OS Bullseye or newer)  

---

## ⚙️ Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/finger-detection-rpi.git
   cd finger-detection-rpi
Install dependencies:

bash
Copy code
pip install opencv-python mediapipe numpy
sudo apt install -y python3-picamera2
▶️ Run the Project
bash
Copy code
python3 finger_detection.py
Show your hand to the camera.

The live feed will display hand landmarks and the finger count.

Press q to quit.
