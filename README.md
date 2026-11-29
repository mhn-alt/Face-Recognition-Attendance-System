# Face Recognition-Based Attendance System

## Overview

A real-time attendance management system developed using Python and Computer Vision. The system uses facial recognition through a webcam to identify registered individuals and automatically record attendance with the date and time.

## Features

- Face recognition using registered images
- Real-time webcam face detection
- Automatic attendance marking
- Recognition of unknown faces
- Duplicate attendance prevention for the day
- Attendance records stored in CSV format
- View all attendance records and today's attendance

## Technologies Used

- Python
- OpenCV
- face_recognition
- NumPy
- Pandas

## How It Works

1. Loads registered face images from the `image` directory.
2. Detects faces in the images and generates face encodings.
3. Captures live video through a webcam.
4. Detects faces in the video frames and compares them with stored encodings.
5. Recognizes known individuals based on face distance and a tolerance threshold.
6. Records recognized individuals' names, dates, and times in `attendance.csv`.
7. Displays unknown faces without recording attendance.

##

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/Face-Recognition-Attendance-System.git
cd Face-Recognition-Attendance-System
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Add consented demonstration face images to the `image` folder. Then open and run the notebook:

```bash
jupyter notebook attendance_system.ipynb
```

## Attendance Data

Attendance is saved in a CSV file with the following fields:

| Name    | Date       | Time     |
| ------- | ---------- | -------- |
| Example | 2026-11-29 | 09:15:30 |

## Future Improvements

- Add a graphical user interface
- Add employee registration functionality
- Integrate a database
- Export attendance reports
- Improve recognition robustness and security
- Add anti-spoofing / liveness detection

## Disclaimer

This project is created for educational and demonstration purposes. Use facial images responsibly and obtain appropriate consent before collecting or processing biometric information.
