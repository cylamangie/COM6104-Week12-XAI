# COM6104-Week12-XAI
COM6104 Week 12 lab — Explainable AI with Decision Trees and SHAP. Includes dataset preprocessing, model training, visualization, and interpretability outputs.

## 📌 Overview
This project explores **Explainable AI (XAI)** techniques applied to a **Decision Tree classifier** trained on the Car Evaluation dataset.  
It demonstrates how to preprocess categorical data, train a model, visualize the decision tree, and use **SHAP (SHapley Additive Explanations)** to interpret predictions.

> 📝 **Note**: This is the **twelfth lab assignment** for **COM6104 – Topics in Data Science and Artificial Intelligence**.

---

## 🎯 Motivation
Machine learning models can be powerful but often act as “black boxes.”  
This lab highlights:
- How to preprocess categorical data with `OrdinalEncoder`.  
- How to train and evaluate a **Decision Tree classifier**.  
- How to visualize the decision tree for interpretability.  
- How to use **SHAP** to explain individual predictions and feature contributions.  

---

## ⚙️ Files
- **`COM6104-Week12-XAI.ipynb`** → Notebook with full workflow.  
- **`screenshots/`** → Example outputs:  
  - Decision tree visualization (`tree.png`).  
  - SHAP force plots for sample predictions.  
  - Explanations for new customer records.  

---

## 📊 Key Steps
1. **Dataset**: Car Evaluation dataset from Kaggle.  
2. **Preprocessing**: Encode categorical features with `OrdinalEncoder`.  
3. **Model Training**: Train a Decision Tree classifier.  
4. **Evaluation**: Achieved ~98% validation accuracy.  
5. **Visualization**: Plot the decision tree with `matplotlib`.  
6. **Interpretability**: Use SHAP to explain predictions, showing how features influence outcomes.  

---

## 🚀 How to Run
Install dependencies:
```bash
pip install -r requirements.txt
```
Run the notebook:
```bash
jupyter notebook COM6104-Week12-XAI.ipynb
```

---

## 📚 Course Context
Completed as part of COM6104 – Topics in Data Science and Artificial Intelligence at The Hang Seng University of Hong Kong.

---

## 💡 Reflection
This lab helped me understand how XAI techniques make models more transparent.
I learned how to visualize decision trees and use SHAP to explain predictions at both global and local levels.
It reinforced the importance of interpretability in AI, especially when models are used in decision-making contexts.

---

## 📚 Acknowledgements
Parts of this code were adapted from COM6104 lab materials and SHAP documentation.
This repository is licensed under the MIT License, which permits reuse and modification with proper attribution.

---

## 📄 Suggested `requirements.txt`

```txt
pandas
numpy
scikit-learn
matplotlib
shap
```
