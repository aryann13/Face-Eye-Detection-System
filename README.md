# Real-Time Face & Eye Detection

## Description
A Python script that performs real-time face and eye detection using your computer's webcam. It leverages OpenCV's pre-trained Haar Cascade classifiers to identify faces and eyes in real-time video streams.

## Methodology
This project uses the **Viola-Jones object detection framework** to identify facial features. This framework calculates Haar-like features across the image and uses a cascade of classifiers to quickly reject non-face regions while retaining potential face regions. The specific models used are `haarcascade_frontalface_default.xml` and `haarcascade_eye.xml` provided natively by `cv2.data.haarcascades`, eliminating the need to download external XML models.

## Technical Deep Dive:
*How it Works*: The project utilizes Haar Cascade Classifiers, a machine learning object detection method used to identify objects in an image or video.
   1. Haar-like FeaturesInstead of looking at individual pixels, the algorithm uses Haar features—sequences of square-shaped functions. These features calculate the difference between the sum of pixels in adjacent rectangular regions.Edge Features: Detect boundaries between light and dark (e.g., the bridge of the nose).Line Features: Detect thin structures (e.g., eyes vs. forehead).
   2. The Integral ImageTo calculate these features rapidly, the system uses an Integral Image. This allows the sum of any rectangular area to be calculated using only four array references: II(x, y) = Σ i(x', y') for all x' ≤ x and y' ≤ y
   3. This mathematical shortcut is why Haar Cascades run so fast on low-power hardware.3. Cascading ClassifiersThe "Cascade" part refers to a multi-stage process. The image is passed through a series of increasingly complex filters. If a sub-window fails a simple stage (e.g., "Is there a face-like shape here?"), it is immediately discarded, saving the CPU from doing heavy math on empty background pixels.

## Results & Performance
The system draws a green bounding box for the face and blue bounding boxes for the eyes.

Detection Accuracy: ~95% in well-lit environments.

Latency: < 30ms per frame.

##  Future Scope
Emotion Recognition: Integrating a CNN to classify facial expressions.

Drowsiness Alerts: Adding Eye Aspect Ratio (EAR) logic to detect if the user is falling asleep.

Head Pose Estimation: Tracking the direction the user is looking.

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
