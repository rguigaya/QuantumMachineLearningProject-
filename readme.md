# 🧠 Quantum Machine Learning for Brain Imaging

## 📌 Overview
Brain imaging is a critical tool in **mental health diagnostics**, particularly for detecting anomalies associated with behavioral disorders, anxiety, depression, and neuropsychiatric conditions.  
Traditional deep learning approaches, such as **Convolutional Neural Networks (CNNs)**, have shown promise in analyzing functional MRI (fMRI). However, they often face challenges such as:
- High computational cost
- Feature extraction inefficiencies
- Limited generalization across datasets

**Quantum Machine Learning (QML)** offers a transformative alternative by:
- Enhancing feature representation
- Improving classification accuracy
- Leveraging quantum computation for large-scale medical imaging

This project explores the potential of quantum models in anomaly detection for brain imaging.

---

## 🚀 Objectives
- Compare **quantum models** (VQC, QCNN, QSVM) against **classical models** (CNNs, SVMs).  
- Evaluate performance on medical imaging data for **mental health diagnostics**.  
- Identify models that maximize **recall**—a critical metric in clinical applications.

---

## 📂 Dataset
- **UCLA Consortium for Neuropsychiatric Phenomics dataset**  
  Includes fMRI scans used for anomaly detection in mental health research.

---

## 🛠️ Methods
### Quantum Models
- **Variational Quantum Classifier (VQC)**
- **Quantum Convolutional Neural Network (QCNN)**
- **Quantum Support Vector Machine (QSVM)**

### Classical Models
- **Support Vector Machine (SVM)**
- **Convolutional Neural Network (CNN)**

---

## 📊 Results
| Model   | Accuracy | Precision | Recall | F1-Score |
|---------|----------|-----------|--------|----------|
| QSVM    | **92%**  | 91%       | **100%** | 95% |
| VQC     | **92%**  | 91%       | **100%** | 95% |
| QCNN    | 74%      | **90%**   | 80%    | 85% |
| SVM     | 87%      | 85%       | 88%    | 86% |
| CNN     | 83%      | 82%       | 84%    | 83% |

✅ **Key Findings**  
- **VQC and QSVM** outperformed classical models, reaching **92% accuracy** and **100% recall**, making them highly effective in clinical diagnostics.  
- **QCNN** showed strong **precision (90%)**, useful for reducing false positives.  
- Classical models performed moderately well but lacked the consistency of quantum approaches.  

---

## ⚙️ Installation
Clone this repository:
```bash
git clone https://github.com/your-username/QuantumMachineLearningProject.git
cd QuantumMachineLearningProject
