# Ark-Recog

CCTV camera module with intelligent theft detection and alerting: face detection/tracking,
age & gender classification, and pose tracking, wired to an Arduino-driven camera mount.

> Combine `age_net.caffemodel.part1/2/3` into a single `age_net.caffemodel` before running.

### Key Features

1. **Face Detection and Tracking**
   - Pre-trained models for face detection and recognition.
   - Continuous tracking of detected faces within the camera's field of view.

2. **Theft Detection**
   - Motion detection to flag suspicious activity.
   - Logic to differentiate normal movement from theft-related behavior.

3. **Alert System**
   - Real-time alerts to residents or designated emergency contacts.
   - Alerts include captured images of the intruder's face and incident details.

### Technologies and Tools Used

- **Python** — face detection, tracking, and motion detection.
- **OpenCV** — computer vision: detection, image processing, tracking.
- **Arduino** — hardware control for the camera mount, sensors, and communication modules.
- **Pre-trained models** — Haar cascades and deep-learning-based detectors for face/age/gender.

### Implementation Details

1. **Face Detection and Tracking**
   - Pre-trained OpenCV face detection models.
   - Tracking algorithm to follow detected faces within the camera's view.

2. **Motion Detection**
   - Background subtraction to identify unusual movement.

3. **Alert Mechanism**
   - Arduino communication modules (e.g. GSM) for sending alerts.
   - Python-side image capture and notification (email/SMS) handling.

### Code Components

- **Python** — `face_gender_pose_tracker.py`: face detection/tracking, age & gender
  classification, pose tracking, and serial communication with the Arduino.
- **Arduino** — `Arduino_cctv.ino`: camera/sensor interfacing and alert communication.

### Outcome

A functional CCTV system capable of detecting and tracking intruders, capturing their
images, and alerting designated contacts — intended as a deterrent and fast-response aid.
