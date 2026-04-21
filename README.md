# MNIST Autoencoder for Image Reconstruction

## 📌 Overview

This project implements an **Autoencoder neural network** using the MNIST dataset of handwritten digits. The model learns to compress input images into a lower-dimensional representation and reconstruct them back with minimal loss.

It demonstrates key concepts of **unsupervised learning**, **dimensionality reduction**, and **image reconstruction**.

---

## 🎯 Objective

* To build an Autoencoder model for image compression
* To reduce 28×28 images into a compact latent representation
* To reconstruct images from compressed data
* To evaluate reconstruction quality

---

## 🧠 What is an Autoencoder?

An Autoencoder is a neural network designed to learn efficient representations of data.

It consists of:

* **Encoder** → Compresses input into latent space
* **Decoder** → Reconstructs original input

---

## 📊 Dataset

* **MNIST dataset** (handwritten digits 0–9)
* Image size: 28 × 28 pixels
* Grayscale images

MNIST is widely used as a benchmark dataset in machine learning for image-based tasks.

---

## 🏗️ Model Architecture

The model uses a fully connected (Dense) architecture:

* Input Layer: 784 neurons (28×28 flattened)
* Encoder: Reduces dimensionality
* Latent Space: Compressed representation
* Decoder: Reconstructs image
* Output Layer: 784 neurons

---

## ⚙️ Algorithm

1. Import required libraries
2. Load MNIST dataset
3. Normalize pixel values (0–1)
4. Flatten images into vectors
5. Build encoder network
6. Build decoder network
7. Combine into Autoencoder model
8. Compile using Mean Squared Error (MSE)
9. Train model using training data
10. Predict reconstructed images
11. Visualize results

---

## 📈 Results

* The model successfully compresses input images
* Reconstructed images are visually similar to original
* Demonstrates effective feature learning

---

## 📷 Output Visualizations

The notebook includes:

* Sample MNIST input images
* Model summary
* Training loss graph
* Original vs reconstructed images

---

## 🛠️ Technologies Used

* Python
* TensorFlow / Keras
* NumPy
* Matplotlib

---

## 🚀 How to Run

1. Clone the repository
2. Open the Jupyter Notebook
3. Run all cells step-by-step
4. Observe training process and outputs

---

## 🔗 GitHub Repository

(Add your repository link here)

---

## 👩‍💻 Author

**Charvi B**

---

## 📌 Notes

* This is a basic implementation for learning purposes
* Can be extended to applications like image denoising, compression, and anomaly detection

---
