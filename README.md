# Face-Detection
This project is a Face Detection System developed using Python and implemented in the Spyder IDE within the Anaconda environment. The system utilizes Computer Vision and Deep Learning concepts to detect and identify human faces from live video streams or images.

The project is designed to recognize and detect the faces of three specific individuals. For face detection, the Haar Cascade Classifier provided by OpenCV was used. The model relies on the haarcascade_frontalface_default.xml file, a pre-trained classifier that detects frontal human faces by identifying facial features such as the eyes, nose, and mouth.

#Technologies Used
Programming Language: Python
IDE: Spyder
Platform: Anaconda
Libraries: OpenCV, NumPy
Classifier: Haar Cascade (haarcascade_frontalface_default.xml)

Working of the Project
The webcam captures real-time video frames.
Each frame is converted into grayscale to improve processing efficiency.
The Haar Cascade classifier scans the frame and detects facial regions.
Detected faces are marked with bounding boxes.
The system compares the detected faces with the stored face data of the three registered individuals.
If a match is found, the corresponding person's identity is displayed; otherwise, the face remains unidentified.

#Features
Real-time face detection.
Detection of multiple faces in a frame.
Recognition of three registered individuals.
Fast and efficient implementation using OpenCV.
User-friendly development environment through Spyder and Anaconda.

#Applications
Attendance management systems.
Access control and security systems.
Smart surveillance applications.
Human-computer interaction systems.
