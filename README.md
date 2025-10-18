# dr-esrgan-grading
Enhancing Diabetic Retinopathy Grading with ESRGAN-based Super-Resolution and Deep Learning
# Enhancing Diabetic Retinopathy Grading with ESRGAN-based Super-Resolution and Deep Learning

This repository contains the official implementation of the paper:

**"Enhancing Diabetic Retinopathy Grading with ESRGAN-based Super-Resolution and Deep Learning"**

---

## 🚀 Overview
Diabetic Retinopathy (DR) grading requires high-quality retinal fundus images. However, many publicly available datasets contain images of varying resolutions and quality.  
In this work, we integrate **ESRGAN (Enhanced Super-Resolution Generative Adversarial Network)** with deep learning classifiers to improve DR grading performance.

---

## 🏗️ Methodology
- **Super-Resolution**: Apply ESRGAN to enhance low-resolution retinal images.
- **CNN-based Grading**: Train deep CNN models (e.g., ResNet, DenseNet) on enhanced images.
- **Evaluation**: Compare grading performance with/without ESRGAN preprocessing.

---

## 📊 Results (Highlights)
- ESRGAN preprocessing improves recall for moderate DR while maintaining precision for no DR.
- Significant improvement in overall classification accuracy across multiple datasets.

---

## 📂 Datasets
We used publicly available datasets:
- [APTOS 2019 Blindness Detection](https://www.kaggle.com/c/aptos2019-blindness-detection/data)
- [IDRiD](https://idrid.grand-challenge.org/)
- [DDR](https://github.com/nkicsl/DDR-dataset)
- [Messidor-2](https://www.adcis.net/en/third-party/messidor2/)

- 

*(Due to licensing, datasets are not included in this repo. Please download them directly from the sources above.)*

---

## ⚙️ Installation
```bash
# Clone the repo
git clone https://github.com/your-username/dr-esrgan-grading.git
cd dr-esrgan-grading

# Create environment
conda create -n dr_esrgan python=3.9
conda activate dr_esrgan

# Install dependencies
pip install -r requirements.txt
