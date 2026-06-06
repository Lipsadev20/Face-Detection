# 👤 Face Detection System using OpenCV

## 📌 Project Overview

The **Face Detection System** is a Computer Vision-based application developed using **Python** and implemented in the **Spyder IDE** within the **Anaconda** environment. The project uses the **Haar Cascade Classifier** from OpenCV to detect and recognize human faces in real time through a webcam feed or image input.

The system is designed to identify and recognize **three registered individuals** by comparing detected faces with stored facial data. It demonstrates the practical application of Computer Vision techniques in facial recognition and surveillance systems.

---

## 🚀 Features

- Real-time face detection using webcam input
- Recognition of three registered individuals
- Detection of multiple faces simultaneously
- Fast and lightweight implementation using OpenCV
- Bounding box visualization around detected faces
- Easy-to-use and scalable architecture

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|----------|
| Python | Programming Language |
| OpenCV | Computer Vision & Face Detection |
| NumPy | Numerical Computations |
| Spyder IDE | Development Environment |
| Anaconda | Package & Environment Management |

---

## 📂 Haar Cascade Classifier

This project uses OpenCV's pre-trained Haar Cascade model:

```text
haarcascade_frontalface_default.xml
```

The classifier detects frontal human faces by analyzing facial features such as:

- Eyes
- Nose
- Mouth
- Facial contours

---

## ⚙️ How It Works

1. Capture live video frames through a webcam.
2. Convert each frame into grayscale for efficient processing.
3. Apply the Haar Cascade classifier to detect faces.
4. Draw bounding boxes around detected faces.
5. Compare detected faces with stored face data.
6. Display the identity of recognized individuals.

---

## 📊 Workflow

```text
Webcam Input
      │
      ▼
Frame Capture
      │
      ▼
Grayscale Conversion
      │
      ▼
Face Detection using Haar Cascade
      │
      ▼
Face Recognition
      │
      ▼
Display Result
```

---

## 📷 Sample Output

### Detected Face

```text
+-------------------+
|     PERSON 1      |
|   [ Face Box ]    |
+-------------------+
```

---

## 🎯 Applications

- Smart Attendance Systems
- Access Control Systems
- Security & Surveillance
- Human-Computer Interaction
- Visitor Monitoring Systems

---

## 📁 Project Structure

```text
Face-Detection-System/
│
├── haarcascade_frontalface_default.xml
├── face_detection.py
├── dataset/
├── images/
├── README.md
└── requirements.txt
```

---

## 🔧 Installation

### Clone Repository

```bash
git clone https://github.com/your-username/Face-Detection-System.git
```

### Navigate to Project Directory

```bash
cd Face-Detection-System
```

### Install Dependencies

```bash
pip install opencv-python numpy
```

### Run the Application

```bash
python face_detection.py
```

---

## 📈 Future Enhancements

- Deep Learning-based Face Recognition
- Support for larger face datasets
- Face Mask Detection
- Emotion Recognition
- Attendance Management Integration
- Cloud Deployment

---

## 👩‍💻 Author

**Lipsa Behera**

B.Tech Student | AI/ML Enthusiast | Computer Vision Developer

### Connect with Me

- LinkedIn: [Your LinkedIn Profile]
- GitHub: [Your GitHub Profile]

---

⭐ If you found this project useful, consider giving it a star!
