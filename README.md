# Face Mask Detection 😷

<div align="center">
  <img src="https://github.com/Vrushti24/Face-Mask-Detection/blob/logo/Logo/facemaskdetection.ai%20%40%2051.06%25%20(CMYK_GPU%20Preview)%20%2018-02-2021%2018_33_18%20(2).png" width="200" height="200"/>
  
  <h4>
    Face Mask Detection System built using OpenCV, TensorFlow, and Keras to detect face masks in images and real-time video streams.
  </h4>
</div>

---

## Motivation

Amid the COVID-19 pandemic, face mask detection systems became important for monitoring safety compliance in public spaces such as transportation hubs, offices, schools, and crowded areas.

This project uses Deep Learning and Computer Vision techniques to build an efficient real-time face mask detection system.

---

## Tech Stack

- OpenCV
- TensorFlow
- Keras
- MobileNetV2
- Python

---

## Features

- Real-time face mask detection
- Detects masks in images and video streams
- Lightweight MobileNetV2 architecture
- Suitable for embedded systems like Raspberry Pi
- High accuracy model

---

## Dataset

Dataset contains **4095 images** across two classes:

- **with_mask**: 2165 images
- **without_mask**: 1930 images

Dataset sources:
- Bing Search API
- Kaggle datasets
- RMFD dataset

---

## Installation

### Clone the repository

```bash
git clone https://github.com/kshtiij-a11y/Face-Mask-Detection.git
```

### Move into project directory

```bash
cd Face-Mask-Detection
```

### Create virtual environment

```bash
python3 -m venv venv
source venv/bin/activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

---

## Usage

### Train the model

```bash
python3 train_mask_detector.py --dataset dataset
```

### Detect mask in image

```bash
python3 detect_mask_image.py --image images/pic1.jpeg
```



---

## Results

- Achieved approximately **98% accuracy**
- Efficient real-time performance
- Lightweight deployment support


---

## Streamlit App

Run the Streamlit web app:

```bash
streamlit run app.py
```

---


## Hardware Support

Compatible with:
- Raspberry Pi 4
- PiCamera modules
- Embedded AI systems