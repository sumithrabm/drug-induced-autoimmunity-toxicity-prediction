# Drug-Induced Autoimmunity Toxicity Prediction

## 📌 Project Overview
Drug-induced autoimmunity is a serious adverse reaction caused by certain pharmaceutical compounds.  
This project aims to **predict drug-induced autoimmune toxicity** using **machine learning techniques** based on **molecular descriptors generated using RDKit**.

The goal is to assist early-stage drug discovery by identifying potentially toxic compounds before clinical trials.

---

## 🧠 Problem Statement
Adverse autoimmune reactions to drugs are difficult to predict using traditional methods.  
Machine learning models can analyze chemical structure descriptors to identify toxicity patterns efficiently.

---

## 📂 Dataset Description
The dataset contains **RDKit-generated chemical descriptors** for drug compounds.

- **Training Dataset**:  
  `DIA_trainingset_RDKit_descriptors.xls`

- **Test Dataset**:  
  `DIA_testset_RDKit_descriptors.xls`

Each row represents a drug compound with multiple molecular features.

---

## ⚙️ Technologies Used
- Python
- Jupyter Notebook
- Pandas, NumPy
- Scikit-learn
- RDKit (descriptor-based features)
- Machine Learning (Classification models)

---

## 🔬 Methodology
1. Data loading and preprocessing
2. Handling missing values
3. Feature selection
4. Model training using machine learning algorithms
5. Performance evaluation using accuracy and metrics

---

## 📊 Results
The trained model successfully predicts drug-induced autoimmune toxicity with reasonable accuracy, demonstrating the usefulness of molecular descriptors in toxicity prediction.

---

## 📁 Project Structure
