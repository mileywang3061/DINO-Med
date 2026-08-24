# DINO-Med 🦖🏥

**A Unified Patch-Based Adaptation Framework for Multi-Modal Medical Image Analysis Applied to Liver Fibrosis Staging**

[![GitHub Repo stars](https://img.shields.io/github/stars/mileywang3061/DINO-Med?style=social)](https://github.com/mileywang3061/DINO-Med)
[![Paper](https://img.shields.io/badge/Paper-Springer-024E82.svg?style=flat&logo=springer&logoColor=white)](https://link.springer.com/chapter/10.1007/978-3-032-35387-0_9)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=flat&logo=PyTorch&logoColor=white)](https://pytorch.org/)

> **Authors:** Boya Wang, Ruizhe Li, Chao Chen, Xin Chen  
> **Institution:** School of Computer Science, University of Nottingham, UK
> **Publication:** [Read the official paper on Springer](https://link.springer.com/chapter/10.1007/978-3-032-35387-0_9)

This repository contains the official implementation of **DINO-Med**, a powerful, fine-tuning-free baseline for multi-parametric MRI diagnostics. It addresses the significant domain gap between natural color images and multi-channel medical scans, successfully capturing subtle textural patterns critical for clinical diagnosis.

---

## 🌟 Key Contributions
1. **Unified Patch-Based Adaptation Framework:** A novel two-stage pipeline for multi-modal medical imaging classification.
2. **Frozen DINOv3 Multi-Modal Descriptors:** Leverages DINOv3 as a robust feature extractor without the need for expensive fine-tuning.
3. **Clinical Benchmarking:** Achieves state-of-the-art performance on liver fibrosis staging (CARE 2025 cohort), outperforming Radiomics, ResNet, and SAM-Med2D.

## 🏗️ Architecture overview

DINO-Med consists of a two-stage framework:

### Stage 1: Preprocessing
- **Input:** 3D multi-modal MRIs (T1, T2, DWI).
- **Alignment:** Training-free registration (Search-MIND) to align all modalities to a GED4 reference.
- **Cropping:** Organ ROI extraction using 3D bounding boxes + 5 voxel margins.
- **Resizing:** Extraction of $K$ axial slices (224x224 per modality).

### Stage 2: Feature Extraction & Classification
- **Frozen Streams:** Modalities are converted to pseudo-RGB and fed into parallel, frozen **DINOv3 ViT-S/16** encoders.
- **Filtering:** Only valid patches (mask-ratio $\ge 0.7$) are retained.
- **Fusion & Classification:** Multi-modal patches are concatenated and passed through a lightweight trainable MLP head.
- **Aggregation:** 
  - *Patch-to-Subject Pooling:* Patch-level probabilities are averaged to generate a subject-level score.
  - *Threshold Calibration:* Piecewise linear mapping using validation-optimized thresholds ($\tau_{12}$ for Substantial Fibrosis, $\tau_{34}$ for Cirrhosis).

## 📊 Main Results

Evaluated on the **CARE 2025 Liver Track 4** training cohort (360 subjects) using 10 random runs of 90/10 train-test splits (nested CV).

**Highlight:** DINO-Med provides the widest **Discriminative Margin** (the gap between thresholds $\tau_{12}$ and $\tau_{34}$), demonstrating its superior capability in extracting discriminative feature representations compared to SAM-Med2D and other baselines.
