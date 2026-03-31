# Real-Time Face & Eye Detection

## Description
A Python script that performs real-time face and eye detection using your computer's webcam. It leverages OpenCV's pre-trained Haar Cascade classifiers to identify faces and eyes in real-time video streams.

## Methodology
This project uses the **Viola-Jones object detection framework** to identify facial features. This framework calculates Haar-like features across the image and uses a cascade of classifiers to quickly reject non-face regions while retaining potential face regions. The specific models used are `haarcascade_frontalface_default.xml` and `haarcascade_eye.xml` provided natively by `cv2.data.haarcascades`, eliminating the need to download external XML models.

## Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone https://github.com/aryann13/Face-Eye-Detection-System.git
   cd Face-Eye-Detection-System
   ```
2. **Install dependencies:**
   Ensure you have Python installed, then run:
   ```bash
   pip install -r requirements.txt
   ```
3. **Run the application:**
   ```bash
   python main.py
   ```
   Press `q` to exit the video window.

## License
MIT License
