# 🔐 Multi-Factor Gesture Passcode & Anti-Spoofing Gate

### Deep Learning-Based Biometric Authentication System

## 📌 Project Overview

Multi-Factor Gesture Passcode & Anti-Spoofing Gate is a computer vision and deep learning-based authentication project designed to enhance security by combining facial verification, real-time liveness detection, and hand gesture-based authentication.

The project explores multiple authentication layers to reduce the possibility of unauthorized access through static images or impersonation.

## 🎯 Project Objectives

- Develop a multi-layer biometric authentication system.
- Verify user identity through facial recognition.
- Detect live users through randomized facial challenges.
- Explore sequential hand gesture recognition for dynamic passcode authentication.
- Improve authentication security using computer vision and deep learning techniques.

## ⚙️ Technologies & Libraries

- **Programming Language:** Python
- **Computer Vision:** OpenCV
- **Face Recognition:** DeepFace, FaceNet512
- **Facial Landmark Detection:** MediaPipe Face Mesh
- **Deep Learning:** TensorFlow, Keras, LSTM (planned gesture recognition component)
- **Data Processing:** NumPy
- **Visualization:** Matplotlib
- **Machine Learning:** Scikit-learn

## 🔑 Core Modules

### 1. Face Enrollment
- Captures the authorized user's face using a webcam.
- Saves the enrolled face image for future verification.
- Uses OpenCV for real-time image capture.

### 2. Face Verification
- Uses DeepFace for facial verification.
- Implements the FaceNet512 recognition model.
- Compares the enrolled face with the candidate face.
- Returns verification success or failure.

### 3. Real-Time Liveness Detection
Uses MediaPipe Face Mesh to analyze facial landmarks and verify user presence through randomized challenges.

Implemented challenges:
- Eye blinking detection.
- Head movement towards the left.
- Head movement towards the right.

**Eye Aspect Ratio (EAR):** Used to identify eye closure and blinking.

**Head Direction Estimation:** Uses facial landmark positions to estimate horizontal head movement.

### 4. Dynamic Hand Gesture Passcode (Planned)

The gesture recognition component is designed around three gesture classes:

- ✊ Fist
- ✋ Open Palm
- ✌️ Peace

Proposed configuration:
- Sequence Length: 30 frames.
- Hand Landmark Features: 63 features per frame.
- Landmark Representation: 21 hand landmarks × 3 coordinates.
- Planned Model: LSTM-based sequential gesture recognition.

## 🔄 Proposed Authentication Workflow

1. **Face Enrollment:** Register the authorized user's face.
2. **Face Verification:** Verify the user's identity.
3. **Liveness Detection:** Complete a randomized blink or head-turn challenge.
4. **Gesture Authentication:** Enter the predefined hand gesture sequence.
5. **Access Decision:** Grant or deny access based on authentication results.


## 📚 Learning Outcomes

- Practical implementation of facial verification using DeepFace.
- Understanding facial landmark detection using MediaPipe.
- Implementing real-time blink detection using Eye Aspect Ratio.
- Understanding biometric authentication and anti-spoofing concepts.
- Exploring sequential gesture recognition using LSTM architectures.

## 🚀 Future Enhancements

- Implement and train an LSTM-based hand gesture recognition model.
- Develop dynamic gesture passcode verification.
- Integrate all authentication modules into a unified workflow.
- Improve anti-spoofing capabilities.
- Develop a real-time secure access control interface.

## 📌 Project Status

**Development in Progress**

The current notebook includes face enrollment, FaceNet512-based face verification, and MediaPipe-based liveness detection. Sequential hand gesture recognition and complete multi-factor integration are planned extensions.

---

**Project Domain:** Artificial Intelligence | Deep Learning | Computer Vision | Biometric Security
