# 🩺 Breast Cancer Detection using CNN Ensemble

This project presents a **Gamma Function–based Ensemble Learning Framework** for classifying **breast cancer histopathology images**.  
It explores how combining diverse CNN architectures improves diagnostic accuracy and robustness.

## 🧠 Overview
Traditional single CNNs often face overfitting and bias in medical imaging.  
This project fuses outputs from **GoogleNet, VGG11, VGG16, and DenseNet121** using a **Gamma function-based rank fusion** approach to form adaptive ensembles.

- **Dataset:** BreakHis (7,909 biopsy images)
- **Magnifications:** 40X, 100X, 200X, 400X
- **Goal:** Classify images as *benign* or *malignant*
- **Total Ensembles Tested:** 11 different CNN combinations

## ⚙️ Methodology
- **Models Used:** GoogleNet, VGG11, VGG16, DenseNet121 (ImageNet pretrained)
- **Optimizer:** SGD with Momentum (0.9)
- **Learning Rates:** 0.005 (40X,100X), 0.002 (200X,400X)
- **Data Augmentation:** 
  - Width/height shift (12.5%)
  - Horizontal flip (50%)
- **Fusion Technique:** Gamma function–based rank transformation of model confidence scores

## 📊 Results
| Ensemble Combination | Accuracy (%) | Observation |
|----------------------|--------------|--------------|
| GoogleNet + VGG16 | 92.8 | Best 2-model setup |
| GoogleNet + VGG16 + DenseNet121 | 88–92 | Best overall ensemble |
| 4-Model Ensemble | Slightly lower | Redundant architecture |

- **100X magnification** yielded the best results.
- Ensembles with **architectural diversity** performed better than similar ones.
- High **recall (>95%)**, reducing false negatives — crucial in medical use.

