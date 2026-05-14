# 4990-final-project-unet

# BraTS2020 Brain Tumor Segmentation with U-Net

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yourusername/brats-brain-tumor-segmentation/blob/main/Copy_of_unet.ipynb)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0+-EE4C2C.svg)](https://pytorch.org/)

## Overview

This project implements a **U-Net architecture** for automatic brain tumor segmentation using the **BraTS2020** (Brain Tumor Segmentation) dataset. The model leverages multi-modal MRI images (T1, T1ce, T2, FLAIR) to segment three distinct tumor sub-regions:

- **Class 0**: Background / Healthy tissue
- **Class 1**: Edema (Peritumoral edema)
- **Class 2**: Enhancing tumor (Active tumor core)

## Model Architecture

The U-Net architecture consists of:
- **Encoder path**: 4 downsampling blocks with double convolutions and max pooling
- **Bottleneck**: Double convolution at the deepest level
- **Decoder path**: 4 upsampling blocks with transpose convolutions and skip connections
- **Output layer**: 1x1 convolution for pixel-wise classification

## Dataset

**BraTS2020 Training Dataset** ([Kaggle](https://www.kaggle.com/datasets/awsaf49/brats2020-training-data))

| Modality | Description | Role |
|----------|-------------|------|
| **T1** | Pre-contrast T1-weighted | Anatomical reference |
| **T1ce** | Post-contrast T1-weighted | Highlights enhancing tumor |
| **T2** | T2-weighted | Shows edema and tumor extent |
| **FLAIR** | Fluid-attenuated inversion recovery | Best for peritumoral edema |

- **Total samples**: 5,7195 H5 files (slices from 369 patients)
- **Training subset**: 1,400 samples (70%)
- **Validation subset**: 300 samples (15%)
- **Test subset**: 300 samples (15%)

## Key Features

- **Multi-modal input** - Uses all 4 MRI modalities
- **Data augmentation** - Random horizontal and vertical flips
- **Mixed precision training** - Faster training with AMP
- **Model checkpointing** - Saves best model based on validation Dice score
- **Dice score metric** - Standard evaluation metric for medical segmentation

## Results

### Quantitative Performance

| Metric | Score |
|--------|-------|
| **Best Validation Dice** | 0.9961 |
| **Final Validation Dice** | 0.7526 |
| **Best Validation Loss** | 0.0162 |

### Per-Class Dice Scores (Test Set)

| Class | Dice Score |
|-------|------------|
| Background | 0.99+ |
| Edema | ~0.79 |
| Enhancing Tumor | ~0.91 |


*Input MRI modalities (T1, T1ce, T2, FLAIR) with Ground Truth and Model Prediction*

## Running the Program
We used Google Colab to run the model. In order to download the dataset, you must enter your Kaggle username and key token when prompted.
