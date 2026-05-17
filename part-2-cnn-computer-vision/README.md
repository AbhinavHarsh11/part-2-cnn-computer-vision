# Part 2: Computer Vision Problem Formulation and CNN Prototype

## Project Overview

This project builds a Convolutional Neural Network (CNN) to classify manufacturing product images into one of four categories:

- normal
- scratch
- dent
- stain

The objective is to understand how CNNs use convolution, activation functions, pooling layers, and dense layers to learn visual patterns and automatically detect defects in images.

---

## Problem Identification

### Problem Type: Image Classification

This dataset represents a **multiclass image classification** problem because each image belongs to exactly one of four predefined classes.

The model receives an image as input and predicts the most likely class label.

---

## Dataset Description

This project uses the synthetic manufacturing defect image dataset provided for Part 2.

### Classes

- **normal** – Product surface without any significant defect
- **scratch** – Surface containing scratch-like marks
- **dent** – Surface containing dent-like circular marks
- **stain** – Surface containing colored stain-like marks

### Dataset Files

- `images/normal/`
- `images/scratch/`
- `images/dent/`
- `images/stain/`
- `labels.csv`

### Number of Classes

4

---

## Dataset Exploration

The notebook includes:

- Number of images per class
- Class distribution visualization
- Sample images from each class
- Image dimensions
- Class imbalance analysis

---

## Image Preprocessing

The following preprocessing steps were performed:

1. Resized all images to **128 × 128 pixels**
2. Normalized pixel values to the range **0 to 1**
3. Split data into **training (80%)** and **validation (20%)**
4. Applied data augmentation:
   - Rotation
   - Zoom
   - Horizontal flipping

---

## CNN Architecture

The CNN model consists of:

1. Convolution Layer (32 filters, 3×3)
2. ReLU Activation
3. Max Pooling Layer
4. Convolution Layer (64 filters, 3×3)
5. ReLU Activation
6. Max Pooling Layer
7. Convolution Layer (128 filters, 3×3)
8. ReLU Activation
9. Max Pooling Layer
10. Flatten Layer
11. Dense Layer (128 neurons)
12. Dropout (0.3)
13. Output Layer (4 neurons, Softmax)

---

## Model Training

### Loss Function
- Categorical Crossentropy

### Optimizer
- Adam

### Evaluation Metric
- Accuracy

### Epochs
- 15

### Batch Size
- 32

---

## Model Evaluation

The model was evaluated using:

- Training Accuracy and Loss
- Validation Accuracy and Loss
- Classification Report
- Confusion Matrix
- Sample Predictions

Generated outputs include:

- `results/accuracy_loss_curves.png`
- `results/confusion_matrix.png`
- `sample_predictions/prediction_outputs.png`

---

## CNN Concept Explanation

### What is Convolution?

Convolution applies small filters over an image to detect important features such as edges, textures, and shapes.

### Why is Pooling Used?

Pooling reduces the size of feature maps while retaining the most important information. This reduces computation and helps prevent overfitting.

### Why is ReLU Commonly Used?

ReLU introduces non-linearity and is computationally efficient. It also helps reduce the vanishing gradient problem.

### Why are CNNs Better Than Regular Feed-Forward Networks for Images?

CNNs automatically learn spatial patterns and use shared weights, making them much more efficient and effective for image data.

---

## Business Use Case Mapping

### Manufacturing Quality Inspection

This computer vision solution can be used in manufacturing plants to automatically inspect products for defects such as scratches, dents, and stains.

### Benefits

- Faster inspection process
- Reduced human effort
- Consistent quality control
- Lower production costs
- Early defect detection

---

## Repository Structure

```text
part-2-cnn-computer-vision/
├── notebook.ipynb
├── README.md
├── requirements.txt
├── labels.csv
├── sample_predictions/
│   └── prediction_outputs.png
└── results/
    ├── accuracy_loss_curves.png
    └── confusion_matrix.png
