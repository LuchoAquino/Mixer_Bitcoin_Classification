# 🕵️‍♂️ AI-Based Forensic Tool for Bitcoin Mixer Detection (AML)

![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)
![LightGBM](https://img.shields.io/badge/LightGBM-Enabled-brightgreen)
![SHAP](https://img.shields.io/badge/Explainable%20AI-SHAP-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📌 Project Overview
This project develops a **Machine Learning classification system** designed to detect and identify Bitcoin mixing services (e.g., Wasabi, Samourai, JoinMarket, Bitcoin Fog). In the context of **Anti-Money Laundering (AML)** and blockchain compliance, distinguishing between organic user traffic and automated obfuscation protocols is critical.

Rather than just providing a "black-box" prediction, this project heavily emphasizes **Explainable AI (XAI)**, allowing compliance officers to audit exactly *why* a transaction was flagged as suspicious.

## 🎯 Business Value
* **Regulatory Compliance:** Helps crypto exchanges and financial institutions comply with AML regulations by identifying high-risk transactions.
* **Forensic Auditing:** Uses SHAP values to generate human-readable explanations for every triggered alert.
* **Scalability:** The LightGBM architecture ensures rapid inference suitable for large-scale blockchain parsing.

---

## 🔬 Methodology & Feature Engineering

To accurately detect mixers, we engineered domain-specific features based on cryptographic protocols and transaction structures:

1. **Structural Fingerprints (CoinJoin detection):** Features like `ratio_uniq_out_val` and `output_std` to detect forced output uniformity.
2. **Technological Signatures:** Tracking the adoption of specific address types (`pct_segwit`, `pct_p2sh`) which vary heavily between modern mixers (Samourai) and legacy ones (Bitcoin Fog).
3. **Temporal Patterns:** Utilizing `locktime` to distinguish between time-locked transactions and immediate broadcasts.

### Dimensionality Reduction (PCA)
A Principal Component Analysis (PCA) confirmed that the engineered features successfully map different mixer protocols into distinct geometric clusters, proving the linear separability of the classes prior to modeling.

<img width="1389" height="989" alt="PCA" src="https://github.com/user-attachments/assets/1a0d7a4d-9c14-4ec5-a651-c6056d6aabcc" />
---

## 🚀 Model Performance

After benchmarking multiple algorithms (Random Forest, XGBoost), **LightGBM** was selected as the optimal model due to its superior handling of imbalanced datasets and computational efficiency.

* **Overall Accuracy:** ~98.5%
* **Macro F1-Score:** > 0.95
* **ROC-AUC:** ~1.00 across all classes.

<img width="511" height="451" alt="Matrix-Confussion" src="https://github.com/user-attachments/assets/feeb82eb-300c-4626-86de-ce5777c900ee" />

---

## 🔍 Explainable AI (XAI) & Error Analysis

A key component of this project is the **Forensic Error Analysis**. Using **SHAP (SHapley Additive exPlanations)**, the model's decision-making process is fully transparent. 

Instead of hiding false positives/negatives, we audited them. The SHAP Waterfall plots revealed that misclassifications were not due to algorithm bias, but rather because certain legitimate "power-user" transactions mathematically mimic the rigid structures of CoinJoin protocols.

<img width="764" height="499" alt="SHAP" src="https://github.com/user-attachments/assets/dbfafbe7-b6b7-4099-a6fd-9c0df6ac04e8" />

---

## 💻 Tech Stack
* **Data Processing & EDA:** `pandas`, `numpy`, `matplotlib`, `seaborn`
* **Machine Learning:** `scikit-learn`, `LightGBM`
* **Explainability (XAI):** `shap`
