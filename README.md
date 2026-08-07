# ARVA Avalanche Victim Classification using Spectrum Analysis and Deep Learning

[![MATLAB Version](https://img.shields.io/badge/MATLAB-R2024b%2B-blue.svg)](https://www.mathworks.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

An end-to-end MATLAB deep learning system designed to estimate the number of buried avalanche victims (1 to 4 victims) using time-frequency spectrum analysis (scalograms) derived from simulated **ARVA (Appareil de Recherche de Victimes d'Avalanche)** signals and transfer learning with **ResNet-50**.

---

## Project Overview

ARVA emergency transceivers operate at **457 kHz** using On/Off-Keying (OOK) pulse characteristics. When multiple transceivers operate simultaneously under snowpack, their signals overlap and create complex time-frequency interference patterns.

This project implements:
1. **Signal Simulation:** Synthesizes realistic 457 kHz ARVA beacon signals compliant with **ETSI EN 300 718-1** standards.
2. **Scalogram Generation:** Converts 1D signals into high-resolution time-frequency image representations using Continuous Wavelet Transform (CWT).
3. **Deep Learning Classification:** Fine-tunes a pretrained **ResNet-50** CNN model to classify signal scalograms into 1, 2, 3, or 4 victims.

---

## Key Results

- **Test Accuracy:** `96.00%` on unseen test scalograms.
- **Training Time:** ~10 minutes on a single GPU.
- **Performance Summary:**

| Victim Count | Precision | Recall | F1-Score |
| :--- | :---: | :---: | :---: |
| **1 Victim** | 1.0000 | 1.0000 | 1.0000 |
| **2 Victims** | 0.9802 | 0.9900 | 0.9851 |
| **3 Victims** | 0.9039 | 0.9400 | 0.9216 |
| **4 Victims** | 0.9579 | 0.9100 | 0.9333 |

---

## Requirements & Prerequisites

- **MATLAB Version:** R2024b or newer
- **Required MATLAB Toolboxes:**
  - Deep Learning Toolbox
  - Signal Processing Toolbox
  - Wavelet Toolbox
  - Image Processing Toolbox
  - Deep Learning Toolbox Model for ResNet-50 Network

---

## Quick Start

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/ARVA-Avalanche-Victim-Classification.git](https://github.com/your-username/ARVA-Avalanche-Victim-Classification.git)
   cd ARVA-Avalanche-Victim-Classification
