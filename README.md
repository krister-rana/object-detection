# Real-Time Object Detection using OpenCV & YOLO

## 📌 Description
This project implements a real-time object detection system using Python and OpenCV.
A pre-trained YOLO model is used to detect common objects through a live webcam feed.

## 🛠 Tech Stack
- Python
- OpenCV
- YOLO (Pre-trained)
- NumPy

## 🚀 Features
- Real-time object detection
- Bounding boxes with labels
- Fullscreen camera display
- Webcam-based detection

## ⚠️ Known Limitations
- Model is trained on a limited dataset (COCO)
- Similar-looking objects may be misclassified
- Performance depends on hardware and lighting

## ⚠️ Model Weights
YOLOv3 weights file is not included due to GitHub size limits.

Download it from:
https://pjreddie.com/media/files/yolov3.weights

Place the file in the project root directory before running the code.

## 📦 How to Run
```bash
pip install -r requirements.txt
python object.py