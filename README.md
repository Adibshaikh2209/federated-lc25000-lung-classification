# Federated Lung Cancer Histopathology Classification (LC25000)

A deep learning and federated learning framework for multi-class lung histopathology image classification (**Adenocarcinoma**, **Squamous Cell Carcinoma**, and **Benign Tissue**) using an **InceptionV3** backbone on the **LC25000** dataset.

---

## Publication & Acceptance

> **Accepted Paper:** This work was accepted at the **4th International Conference on Paradigm Shifts in Communication, Embedded Systems, Machine Learning and Signal Processing (PCEMS 2025)**, held on **November 6–7, 2025**, at **Visvesvaraya National Institute of Technology (VNIT), Nagpur, Maharashtra, India**.

---

## Overview

Histopathological analysis of lung tissue is critical for accurate cancer subtyping, yet centralizing patient biopsy slides across medical institutions raises strict data privacy and governance challenges. This repository provides:

* **Centralized Baseline (`Federated_Learning_Using_Lung__Cancer.ipynb`):** End-to-end preprocessing, exploratory visualization, and **InceptionV3** transfer learning pipeline trained on pooled lung histopathology data as an upper-bound benchmark.
* **Privacy-Preserving Extension:** Designed to extend into decentralized multi-client training across simulated hospital nodes without sharing raw patient tissue images.

---

## Dataset & Attribution

This project uses the lung subset (**15,000 histopathological images**, 768 × 768 pixels, balanced across 3 classes) from the **LC25000 (Lung and Colon Cancer Histopathological Image Dataset)**:

| Class Label | Folder Name | Tissue Type | Image Count |
| :--- | :--- | :--- | :---: |
| **Adenocarcinoma** | `lung_aca` | Malignant | 5,000 |
| **Squamous Cell Carcinoma** | `lung_scc` | Malignant | 5,000 |
| **Benign Tissue** | `lung_bnt` (`lung_n`) | Normal / Benign | 5,000 |

### Credits & Citation
* **Kaggle Dataset:** [Lung and Colon Cancer Histopathological Images (LC25000)](https://www.kaggle.com/datasets/andrewmvd/lung-and-colon-cancer-histopathological-images) — curated on Kaggle by Larxel (`andrewmvd`).
* **Original Authors:** Borkowski AA, Bui MM, Thomas LB, Wilson CP, DeLand LA, Mastorides SM. *"Lung and Colon Cancer Histopathological Image Dataset (LC25000)."* arXiv:1912.12142 [eess.IV], 2019.
* **License:** The LC25000 dataset is distributed under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) license.

```bibtex
@article{borkowski2019lc25000,
  title={Lung and Colon Cancer Histopathological Image Dataset (LC25000)},
  author={Borkowski, Andrew A and Bui, Marilyn M and Thomas, L Brannon and Wilson, Catherine P and DeLand, Lauren A and Mastorides, Stephen M},
  journal={arXiv preprint arXiv:1912.12142},
  year={2019}
}

```

---

## Repository Structure

```text
federated-lc25000-lung-classification/
├── Federated_Learning_Using_Lung__Cancer.ipynb   # Main Colab notebook (preprocessing, training & evaluation)
├── requirements.txt                              # Python dependencies
├── LICENSE                                       # MIT License
└── README.md                                     # Project documentation & dataset credits

```

---

## Setup & Usage

### 1. Clone the Repository

```bash
git clone [https://github.com/Adibshaikh2209/federated-lc25000-lung-classification.git](https://github.com/Adibshaikh2209/federated-lc25000-lung-classification.git)
cd federated-lc25000-lung-classification

```

### 2. Install Dependencies

```bash
pip install -r requirements.txt

```

### 3. Run the Notebook

* **Google Colab (Recommended):** Open `Federated_Learning_Using_Lung__Cancer.ipynb` in Google Colab with a GPU runtime (`T4`), configure your Kaggle API credentials (`kaggle.json`), and execute the cells sequentially.
* **Local Environment:** Update the `/content/...` dataset paths in Cells 2–4 to point to your local LC25000 directory before running.

---

## License

The source code and notebooks in this repository are licensed under the **MIT License** — see the [LICENSE](https://www.google.com/search?q=LICENSE) file for details.
