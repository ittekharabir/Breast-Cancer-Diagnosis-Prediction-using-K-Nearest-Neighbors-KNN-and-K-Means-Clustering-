# **Breast Cancer Diagnosis Prediction using KNN & K-Means**

This machine learning project predicts whether a breast tumor is **Malignant (M)** or **Benign (B)** using:

* **K-Nearest Neighbors (KNN) Classifier**
* **K-Means Clustering (Unsupervised Learning)**

The dataset used is the **Breast Cancer Wisconsin Diagnostic Dataset**.

---

## 🔍 **Objectives**

* Encode diagnosis values: **M → 1**, **B → 0**
* Remove unnecessary columns (`id`, `Unnamed: 32`)
* Apply **Min-Max Normalization** to all features
* Split dataset into **80% training** and **20% testing**
* Apply **K-Means Clustering (k=2)** to explore separation of malignant vs benign tumors
* Train **KNN classifier (k=5)**
* Evaluate the model using:

  * Accuracy
  * Precision
  * Recall
  * F1-score

---

## 📁 **Dataset**

The dataset contains breast cancer diagnostic measurements extracted from digitized images of fine needle aspirate (FNA) of a breast mass.

Each record contains various features related to the tumor, such as texture, radius, perimeter, smoothness, symmetry, etc.

---

## 🧪 **Technologies Used**

* Python
* NumPy
* Pandas
* Scikit-learn
* Google Colab

---

## 📊 **Project Workflow**

### **1. Data Preprocessing**

* Loaded dataset (`Dataset.csv`)
* Dropped unnecessary columns (`id`, `Unnamed: 32`)
* Encoded diagnosis:

  ```
  M → 1  
  B → 0
  ```
* Scaled feature values using **Min-Max Normalization**

---

### **2. K-Means Clustering (k = 2)**

* Performed unsupervised clustering to see natural groups in the dataset.
* Compared clusters with actual diagnosis values to observe overlap.

---

### **3. KNN Classification (k = 5)**

* Trained the model using **80% of the data**
* Tested on the remaining **20%**

---

## 📈 **Model Evaluation Results**

The following results were obtained during model testing:

```
Accuracy  : 0.9649
Precision : 0.9535
Recall    : 0.9535
F1-Score  : 0.9535
```

The high accuracy and balanced precision/recall indicate strong performance of the KNN classifier for breast cancer diagnosis.

---

## 📂 **Repository Contents**

```
├── Dataset.csv  
├── Breast_Cancer_KNN_KMeans.ipynb  
├── README.md  
```

---

## ▶️ **How to Run**

1. Open the Google Colab notebook
2. Upload `Dataset.csv`
3. Run each cell step-by-step
4. View clustering output and evaluation metrics

---

## ✅ **Conclusion**

This project demonstrates the effective use of:

* **K-Means** for unsupervised grouping
* **KNN** for high-accuracy breast cancer classification

The pipeline is easy to extend using additional algorithms and visualizations.



Just tell me!
