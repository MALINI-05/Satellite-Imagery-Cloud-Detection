Cloud Detection using Deep Learning (U-Net)
Overview

This project implements a deep learning–based cloud detection system for satellite imagery using a U-Net semantic segmentation architecture. The model performs pixel-wise classification to distinguish cloud and non-cloud regions from multispectral satellite images.
The goal is to improve automated cloud masking for remote sensing applications such as environmental monitoring, weather analysis, and satellite data preprocessing.

Key Features

Pixel-level cloud segmentation using U-Net
Trained on multi-band satellite imagery
Uses deep convolutional encoder–decoder architecture
Evaluated with pixel-wise accuracy metrics
Optimized training using GPU acceleration

Dataset

Dataset used: SWIMSEG

The dataset contains:

Satellite images (multiple spectral bands)
Ground truth segmentation masks for cloud regions

Data split:

Training set
Validation set
Test set

Model Architecture

The model is based on the U-Net architecture, which consists of:
Encoder (Downsampling)
Convolution layers
Batch normalization
ReLU activation
Max pooling
Decoder (Upsampling)
Transposed convolution
Skip connections from encoder layers
Feature map concatenation

Final output layer:

Sigmoid activation
Generates pixel-wise cloud probability mask

Technologies Used
Programming
Python

Deep Learning Frameworks
PyTorch / TensorFlow

Computer Vision
OpenCV
NumPy
Visualization
Matplotlib

Hardware

NVIDIA RTX 5060 GPU

Training Details

Model trained using:
Loss Function: Binary Cross Entropy
Optimizer: Adam
Hardware: GPU acceleration

Results
Metric	Score
Validation Pixel Accuracy	87.57%
Test Pixel Accuracy	88.67%

The model successfully detects cloud regions with high pixel-wise accuracy across validation and test datasets.
