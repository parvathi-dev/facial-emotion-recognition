# Emotion Recognition Using CNN and Flask

## Project Description

This project implements a Real-Time Facial Emotion Recognition System
using Convolutional Neural Networks (CNN). The system detects human
emotions from facial expressions using a webcam or uploaded video.

## Objectives

-   Detect facial emotions in real time
-   Show probabilities of mixed emotions
-   Analyze emotions while consuming food
-   Build an interactive web interface

## Technologies Used

-   Python
-   Flask
-   OpenCV
-   TensorFlow / Keras
-   CNN (Mini-XCEPTION model)
-   HTML, CSS, JavaScript

## Project Structure

├── app.py\
├── real_time_video1.py\
├── real_time_video2.py\
├── models/\
│ └── emotion_model.h5\
├── templates/\
│ └── index.html\
├── static/\
│ ├── images/\
│ └── uploads/\
├── README.md\
├── requirements.txt

## Installation

pip install -r requirements.txt

## How to Run

python app.py

Open in browser: http://127.0.0.1:5000/

## Output

-   Face detected with bounding box
-   Emotion label on face
-   Probability graph for emotions

## Dataset

FER-2013 Dataset from Kaggle
https://www.kaggle.com/datasets/msambare/fer2013

Accuracy: \~66%

## Future Scope

-   Add more emotion classes
-   Improve accuracy with better datasets
-   Deploy on cloud
-   Mobile application





