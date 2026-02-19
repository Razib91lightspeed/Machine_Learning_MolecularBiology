# Peptide Function Classification Using Multi-Label XGBoost

## Objective

The goal of this project was to develop a machine learning model capable of predicting the biological functions of peptides using embedding representations derived from protein sequences. The task was formulated as a **multi-label classification problem**, where each peptide can belong to multiple functional categories simultaneously.

Two prediction scenarios were investigated:

1. **Subtype Prediction (48 labels)** — detailed biological functions.
2. **Main Category Prediction (15 labels)** — broader biological categories represented as a 15-dimensional output vector.

The second task directly matches the assignment requirement of predicting a vector rather than a single class.

---

## Methods

Precomputed peptide embeddings were used as input features, including:

- Raw **ESM-2 embeddings**
- **Fine-tuned embeddings** optimized using supervised learning

The classification models were implemented using **XGBoost** combined with a **MultiOutputClassifier** framework to support multi-label prediction.

The dataset was divided into training and testing subsets using an **80/20 split**, and model performance was evaluated using the following metrics:

- Micro F1 score
- Macro F1 score
- Subset accuracy
- Hamming accuracy

---

## Results

The subtype prediction task achieved a Micro F1 score of approximately **0.80**, indicating strong predictive performance for detailed functional labels.

The main category prediction task, which involves predicting a **15-dimensional output vector** representing broader biological functions, achieved a Micro F1 score of approximately **0.74**. Although slightly lower than the subtype prediction performance, this result remains strong given the increased complexity and broader functional overlap among main biological categories.

A Logistic Regression model was used as a baseline for comparison, achieving a Micro F1 score of approximately **0.60** on the main category prediction task. The higher performance of XGBoost demonstrates the advantage of nonlinear tree-based models in capturing complex relationships within peptide embedding features.

#### Model Comparison (Main Category Prediction)

| Model                     | Micro F1 Score |
|---------------------------|----------------|
| Logistic Regression (Baseline) | 0.60 |
| XGBoost                   | 0.74 |
| **Performance Gain**      | **+0.14** |


Confusion matrices for selected categories (Antibacterial, Anticancer, and Antifungal) further illustrate the classification performance and highlight the impact of class imbalance, particularly in categories with limited positive samples such as Anticancer.

In general, the results demonstrate that the embedding-based multi-label approach is effective for predicting peptide functional categories at both detailed and high-level representations.


---

## Discussion

The difference in performance between the two tasks is expected because subtype labels are more specific and may exhibit clearer embedding patterns, whereas main biological categories are broader and may overlap biologically.

Importantly, the multi-label formulation used in this work provides a more realistic representation of peptide functionality compared to traditional single-class classification approaches, since peptides can possess multiple biological activities simultaneously.

---

## Conclusion

The results demonstrate that embedding-based representations combined with XGBoost are effective for predicting peptide functions in both detailed and high-level classification scenarios.

The successful prediction of a **15-dimensional functional vector** confirms the feasibility of modeling peptide functionality as a multi-label problem and satisfies the primary objective of the assignment.
