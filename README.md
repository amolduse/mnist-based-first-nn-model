# MNIST Neural Network Project

## Overview
This project implements a neural network in Python to classify handwritten digits from the MNIST dataset. The model is trained using a custom architecture and achieves 95% accuracy in just one epoch.

## Project Structure
- `main.py`: Contains the code for building, training, and evaluating the neural network on the MNIST dataset.

# MNIST CNN Classifier 🖤✏️

A simple **Convolutional Neural Network (CNN)** built with **PyTorch** to classify handwritten digits from the [MNIST dataset](http://yann.lecun.com/exdb/mnist/).

---

## 📌 Dataset
- **Dataset**: MNIST (60,000 training images, 10,000 test images)
- **Image size**: 28 × 28 (grayscale)
- **Classes**: 10 (digits 0–9)

---

## 🧠 Model Architecture
The model is a lightweight CNN designed for fast training and high accuracy:

Input: 1 × 28 × 28

Conv2d(1, 32, kernel_size=3, padding=1) → ReLU
Conv2d(32, 64, kernel_size=3, padding=1) → ReLU → MaxPool2d(2,2)

Flatten → 64 × 14 × 14 = 12544

Linear(12544, 128) → ReLU
Linear(128, 10)

Output: Log-Softmax over 10 classes


---

## ⚙️ Training Setup
- **Optimizer**: Adam (`lr=1e-3`)
- **Loss function**: CrossEntropyLoss
- **Batch size**: 512
- **Epochs**: 1 (achieves >90% test accuracy in just 1 epoch 🚀)
- **Transforms**:
  - Random center crop & rotation (data augmentation)
  - Normalize with mean `0.1307`, std `0.3081`

---

## 📊 Training Logs (Sample)
Example run on **1 epoch** with a single NVIDIA GPU:

Epoch 1
Train: Loss=0.1195 Batch_id=117 Accuracy=90.17: 100%|██████████| 118/118 [00:18<00:00,  6.55it/s]
Test set: Average loss: 0.0002, Accuracy: 58094/60000 (96.82%)


✅ Accuracy exceeds **90% within 1 epoch**.

---

## 🚀 How to Run
1. Clone repo and install requirements:
   ```bash
   pip install torch torchvision matplotlib tqdm

2. Train the model:

python train.py

3. Logs will display training and test accuracy per epoch.

Epoch 1
Train: Loss=0.1195 Batch_id=117 Accuracy=90.17: 100%|██████████| 118/118 [00:18<00:00,  6.55it/s]
Test set: Average loss: 0.0002, Accuracy: 58094/60000 (96.82%)

Results

1 Epoch Accuracy: ~92–95%

5 Epoch Accuracy: ~98–99%