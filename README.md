Hepatitis C Virus (HCV) Classification with AI-Driven Pipeline
📌 Overview

This project introduces an AI-driven machine learning pipeline for accurate classification and stage prediction of Hepatitis C Virus (HCV) using clinical and demographic data.
The study demonstrates how structured preprocessing, feature selection, and model optimization can significantly enhance prediction accuracy and generalizability—while addressing challenges such as missing data, outliers, class imbalance, and feature redundancy.

📖 Related Publication

Motamedi, B., & Villányi, B. J. (2025).
A comprehensive diagnostic framework for hepatitis C using structured data and predictive analytics.
Healthcare Analytics, 100412.
👉 https://doi.org/10.1016/j.health.2025.100412

📊 Dataset

Source: https://doi.org/10.24432/C5D612

License: Creative Commons Attribution 4.0 International (CC BY 4.0)

Samples: 615 (healthy blood donors + HCV patients at various stages)

Features (12): Age, Sex, Albumin (ALB), Alkaline Phosphatase (ALP), Alanine Aminotransferase (ALT), Aspartate Aminotransferase (AST), Bilirubin (BIL), Cholinesterase (CHE), Cholesterol (CHOL), Creatinine (CREA), Gamma-glutamyl Transferase (GGT), and Total Protein (PROT)

Target (1): Category (5 classes: Blood Donor, Suspect Blood Donor, Hepatitis, Fibrosis, Cirrhosis)

The dataset is multivariate, supporting classification and clustering tasks for predictive modeling and clinical decision support.

🚀 Key Contributions
🔹 Four-Phase Preprocessing Pipeline

Baseline – Imputation of missing values using class-specific means.

Refine – Outlier handling with class-specific medians and min-max normalization.

Balanced – Class imbalance mitigation across five stages via localized random affine shadow-sampling (LoRAS).

Augmented – Addition of clustering-derived feature (Ensemble: K-means + Gaussian Mixture Models), combined with PCA.

🔹 Proposed Model

ReliefF-RSO-RF-CF (ReliefF with Random Search-Optimized Random Forest and Clustering Feature)

ReliefF → Robust feature selection

Clustering ensemble (K-means + GMM) + PCA → Feature augmentation

Random Search Optimization → Fine-tuned RF classifier
