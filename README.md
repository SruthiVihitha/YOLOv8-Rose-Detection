# 🌹 YOLOv8-Rose-Detection: Custom Object Detection

This project demonstrates the implementation of **YOLOv8 (You Only Look Once)** for a custom object detection task: identifying and localizing roses in images and video streams.

This work was completed as part of an internship with the **AIMER Society** and highlights practical experience in training and deploying modern deep learning models.

## ✨ Project Highlights & Learning Outcomes

| Category | Outcome |
| :--- | :--- |
| **Model Mastery** | Mastered the full workflow of **YOLOv8**, from data preparation and configuration to training and deployment/inferencing. |
| **Technical Skills** | Enhanced practical skills in deep learning, particularly focusing on object detection metrics (mAP, F1 Score) and efficient model inferencing. |
| **Real-World Application** | Gained experience applying Artificial Intelligence to solve a specific, real-world visual recognition problem. |

## ⚙️ Setup and Installation

### 1. Prerequisites

You need **Python 3.8+** and a working CUDA installation (for GPU acceleration, highly recommended).

### 2. Dependencies

This project relies on the `ultralytics` library, which contains the YOLOv8 implementation.

```

# Install the necessary library

pip install ultralytics

# Install common visualization and utility libraries

pip install opencv-python Pillow

```

### 3. Repository Structure

The required files for training and inferencing follow the standard YOLOv8 structure:

```

YOLOv8-Rose-Detection/
├── README.md                 \# This documentation file
├── data/
│   ├── roses.yaml            \# Custom dataset configuration (class names, image paths)
│   ├── images/               \# Training and Validation images
│   └── labels/               \# YOLO format .txt files for bounding boxes
├── train.py                  \# Script used for training the custom model
└── infer.py                  \# Script used for running detection on new data

```

## 🚀 Model Training & Inferencing

### 1. Training the Custom Model

The model was trained on a custom dataset of rose images. The primary command structure used was:

```

# Example training command (assuming 100 epochs and batch size of 16)

yolo detect train  
data=data/roses.yaml  
model=yolov8n.pt  
epochs=100  
imgsz=640  
batch=16  
name=yolov8\_rose\_detector

```

### 2. Inferencing (Running Detection)

After training, the best weights (`runs/detect/yolov8_rose_detector/weights/best.pt`) were used for real-time detection on new images and the final demo video.

```

# Example inferencing command on a video file

yolo detect predict  
model=runs/detect/yolov8\_rose\_detector/weights/best.pt  
source="path/to/test\_video.mp4"

```

## 📊 Performance and Results

| Metric | Result | Description |
| :--- | :--- | :--- |
| **mAP50** | `[Insert your mAP@0.5 score here]` | Mean Average Precision at an IoU threshold of 50%. |
| **mAP50-95** | `[Insert your mAP@0.5:0.95 score here]` | Mean Average Precision averaged over multiple IoU thresholds (0.5 to 0.95). |
| **Training Time** | `[Insert total training time]` | Duration required to train the model to convergence. |
| **Model Size** | `[e.g., YOLOv8n (Nano)]` | The base architecture used for training. |

### ⏯️ Live Demonstration

The final results and real-time object detection capabilities are best showcased in the demonstration video.

https://drive.google.com/file/d/1SuipDHw7-jyfTPQAGndnESqMZqFqZ_Vk/view?usp=sharing
https://drive.google.com/file/d/1Zj8ObVLuyHwn4xB5GcqDL8-e-dEYv7Lu/view?usp=sharing
<img width="1021" height="586" alt="image" src="https://github.com/user-attachments/assets/9a96eab7-31a6-4505-bebe-756bcac3befb" />
<img width="976" height="611" alt="image" src="https://github.com/user-attachments/assets/9e25203b-a81a-45f3-affc-987709df5658" />

