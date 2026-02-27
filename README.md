# Variational Autoencoders for Color Image Synthesis (VAE & β-VAE)

This repository contains my final semester assignment for the course  
**GenAI and Foundational Models**, taught by **Prof. Navchethan Awasthi**.

The project focuses on building and analyzing **Variational Autoencoders (VAEs)** and their extension **β-VAE** for generating color images using the **CIFAR-10 dataset**.

---

## 🎯 Objective

- Build a VAE capable of generating 32×32 RGB images from random noise
- Understand how high-dimensional image data is organized in latent space
- Analyze the trade-off between image quality and feature disentanglement using β-VAE

---

## 🧠 Key Concepts Implemented

- Encoder–Decoder architecture for RGB images
- Reparameterization trick for backpropagation through stochastic layers
- KL Divergence + Reconstruction loss
- β-VAE modification for disentangled representations
- Latent space interpolation (image morphing)

---

## 🛠️ Implementation Details

- **Dataset:** CIFAR-10
- **Framework:** PyTorch
- **Environment:** Google Colab
- **Latent Space:** Multivariate Gaussian

---

## 🔬 Experiments & Results

### 1. Standard VAE (β = 1)
- Better visual quality
- Latent features are more entangled

### 2. β-VAE (β = 5)
- Slightly blurrier images
- Improved disentanglement of features such as shape and color

---

## 🖼️ Visual Outputs

- 📈 Training loss curves
- 🎨 Grid of 16 images generated from random latent vectors
- 🔄 10-step latent space interpolation between two samples
- 🔍 Comparative analysis between VAE and β-VAE

---

## 📂 Files in This Repository

- `m24aid027_assign_1.ipynb` – Complete implementation and experiments
- `Assignment_1.pdf` – Problem statement and requirements

---

## ✍️ Summary

This project helped me gain a deeper understanding of **generative modeling**,  
**latent representations**, and the practical challenges in balancing reconstruction quality  
with interpretability in foundational generative models.

---

## 🚀 Future Improvements

- Experiment with higher-resolution datasets
- Conditional VAE (cVAE)
- Quantitative disentanglement metrics
- Comparison with GAN-based approaches

---

## 📬 Contact

If you’d like to discuss this work or collaborate on generative AI projects, feel free to connect!
