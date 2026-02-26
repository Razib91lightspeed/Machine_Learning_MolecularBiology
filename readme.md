# Peptide Function Classification Using Multi-Label XGBoost

## Objective

The goal of this project was to develop a machine learning model capable of predicting the biological functions of peptides using embedding representations derived from protein sequences. The task was formulated as a **multi-label classification problem**, where each peptide can belong to multiple functional categories simultaneously.

Two prediction scenarios were investigated:
1. **Subtype Prediction (48 labels)** — detailed biological functions (e.g., Anti-HIV, Analgesic).
2. **Main Category Prediction (15 labels)** — broader biological categories represented as a 15-dimensional output vector.

---

## Methods

Precomputed peptide embeddings were used as input features, including raw **ESM-2 embeddings** and **fine-tuned embeddings**.

The classification architecture utilized:
- **XGBoost** as the base estimator.
- **MultiOutputClassifier** framework to handle independent binary classifiers for each label.
- **Data Split**: 80/20 train-test split.
- **Evaluation Metrics**: Micro/Macro F1 Score, Subset Accuracy, and Hamming Accuracy.

---

## Results & Visualizations

The model demonstrates high precision in functional annotation, with a notable ability to identify specialized peptide activities.

### 1. 48-Subtype Prediction Performance
The subtype model achieved a **Micro F1 score of 0.84**, showing that the model is highly effective at identifying specific biological niches.
- **Top Performers**: Subtypes like **Anti-HIV** and **Antimicrobial** reached near-perfect F1 scores (>0.90).
- **Class Distribution**: The model maintains robust performance even across a highly granular 48-label space.



### 2. Main Category Prediction (15-Dimensional Vector)
For the broader 15-dimensional functional vector, the model achieved a **Micro F1 score of 0.74**. This represents a significant **+0.14 improvement** over the Logistic Regression baseline (0.60).

| Model | Micro F1 Score | Subset Accuracy |
| :--- | :--- | :--- |
| Logistic Regression (Baseline) | 0.60 | 0.42 |
| **XGBoost (Proposed)** | **0.74** | **0.58** |

### 3. Key Insights: Frequency vs. Performance
Analysis shows a strong correlation between the number of available training samples and the resulting F1 score. Subtypes with higher data volume consistently yield higher predictive confidence, while rare subtypes represent the primary area for future data augmentation.

---

## Discussion

The results confirm that **multi-label formulation** is a more realistic representation of peptide biology than single-label classification, as many peptides are "multipurpose" (e.g., a single sequence acting as both an antibacterial and an anti-cancer agent).

The performance gap between the 48-subtype task (0.84 F1) and the 15-main-category task (0.74 F1) suggests that the more specific subtype labels actually have more distinct "embedding signatures" than the broader, more overlapping main categories.



---

## Conclusion

This project successfully implements a 15-dimensional functional vector prediction as required by the assignment. By leveraging **XGBoost** and **ESM-2 embeddings**, we have created a tool capable of high-throughput functional annotation that recognizes the multi-functional nature of therapeutic peptides.

---
*Note: Visualizations for this project were generated using Matplotlib and Seaborn, focusing on F1-score distribution and class-frequency analysis.*