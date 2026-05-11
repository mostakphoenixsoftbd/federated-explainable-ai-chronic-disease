# Federated Explainable AI for Chronic Disease Prediction

> **Status:** Under review (submitted 2026)  
> **Associated paper:** Ahmed, M. et al. "Federated, Explainable, and Privacy‑Preserving AI for Early Detection of Chronic Diseases" – *International Journal of Mathematical, Engineering and Management Sciences*

## Abstract
Early detection of chronic diseases (e.g., heart disease, kidney disease, diabetes) can significantly reduce mortality. This project implements a **multimodal deep reinforcement learning framework** combined with **federated learning** and **explainable AI** (SHAP/LIME). The model trains across distributed hospitals without sharing patient data, while providing clinician‑friendly explanations for each prediction.

## Methodology

| Component | Technique |
|-----------|-----------|
| Federated learning | FedAvg with differential privacy |
| Deep reinforcement learning | DQN with multimodal state (clinical + imaging) |
| Explainability | SHAP values + attention maps |
| Backbone | PyTorch + Ray RLlib |

## Key Results (on validation set)
- **AUC‑ROC:** 0.94  
- **Sensitivity (recall):** 0.91  
- **Specificity:** 0.89  
- **Privacy budget (ε):** 3.2

## How to Run (simulated example)
```bash
git clone https://github.com/mostakphoenixsoftbd/federated-explainable-ai-chronic-disease
cd federated-explainable-ai-chronic-disease
pip install -r requirements.txt
python federated_train.py --rounds 10 --clients 3
