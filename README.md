# Surface Crack Detection using CNN

## Overview

Surface Crack Detection using Convolutional Neural Networks (CNN) is a Deep Learning project designed to automatically detect cracks in concrete surfaces from images. The system classifies images into two categories: **Crack** and **No Crack**.

This project helps automate structural inspection processes, reducing manual effort and improving detection accuracy in construction and infrastructure maintenance.

---

## Features

* Automated crack detection from images
* Image preprocessing and augmentation
* CNN-based binary image classification
* Training and validation performance visualization
* Confusion Matrix and Classification Report
* Single image prediction support
* Model saving and reuse

---

## Problem Statement

Manual inspection of concrete structures is time-consuming and prone to human error. Large-scale infrastructure such as bridges, roads, tunnels, and buildings require efficient monitoring systems.

This project provides an AI-based solution that can identify surface cracks automatically using image classification techniques.

---

## Tech Stack

* Python
* TensorFlow
* Keras
* NumPy
* Matplotlib
* Scikit-Learn

---

## Dataset

The dataset contains two classes:

```text
Concrete Crack Dataset/
│
├── Positive/     # Crack Images
└── Negative/     # No Crack Images
```

### Dataset Note

The complete dataset is not included in this repository because of GitHub storage limitations.

You can use:

* Public Concrete Crack Datasets
* Custom collected images
* Drone inspection images
* Mobile captured images

---

## Project Workflow

### 1. Data Collection

* Crack Images
* No Crack Images

### 2. Data Validation

* Check image availability
* Remove corrupt files
* Verify labels
* Check class balance

### 3. Data Splitting

* Training Set (80%)
* Testing Set (20%)

### 4. Image Preprocessing

* Resize Images (128 × 128)
* Normalize Pixel Values
* Convert Images to Tensors

### 5. Data Augmentation

* Rotation
* Zoom
* Horizontal Flip

### 6. CNN Model Architecture

```text
Input Image (128x128x3)
        │
Conv2D (32)
        │
MaxPooling
        │
Conv2D (64)
        │
MaxPooling
        │
Conv2D (128)
        │
MaxPooling
        │
Flatten
        │
Dense (128)
        │
Dropout (0.5)
        │
Dense (1, Sigmoid)
        │
Output
```

### 7. Model Training

* Optimizer: Adam
* Loss Function: Binary Crossentropy
* Metric: Accuracy

### 8. Model Evaluation

* Test Accuracy
* Test Loss
* Confusion Matrix
* Classification Report

### 9. Prediction

The trained model can predict whether a given concrete image contains a crack or not.

---

## Project Structure

```text
Surface-Crack-Detection/
│
├── crack_detection.py
│
├── crack_detection_model.keras
│
├── Concrete Crack Dataset
│   ├── Positive/ 
│   └── Negative/
│
├── requirements.txt
└── README.md
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/Surface-Crack-Detection.git
cd Surface-Crack-Detection
```

Install required libraries:

```bash
pip install -r requirements.txt
```

Run the project:

```bash
python crack_detection.py
```

---

## Results

The model is capable of learning crack patterns from concrete surface images and classifying unseen images into:

* Crack Detected
* No Crack Detected

Performance can be analyzed using:

* Accuracy Graph
* Loss Graph
* Confusion Matrix
* Classification Report

---

## Real-World Applications

* Building Inspection
* Bridge Monitoring
* Road Surface Analysis
* Tunnel Inspection
* Infrastructure Maintenance
* Smart Construction Systems

---

## Future Enhancements

* Transfer Learning using MobileNetV2
* Real-Time Crack Detection using Webcam
* Flask/FastAPI Deployment
* Cloud Deployment
* Mobile Application Integration

---

## Author

**Yogiraj Mohan Khaladkar**

Engineering Student | Python Developer | Machine Learning Enthusiast
