# Student Performance Prediction using Neural Networks (PyTorch)

## Problem Description
This project builds a neural network model to predict student academic performance based on demographic and academic features.  
The goal is to classify students into Pass / Fail based on their exam scores and background information.

---

## Dataset
The dataset used is:
https://www.kaggle.com/datasets/spscientist/students-performance-in-exams

It contains information about:
- Gender
- Race/Ethnicity
- Parental level of education
- Lunch type
- Test preparation course
- Math, reading, and writing scores

---

## Project Pipeline

### 1. Data Preprocessing
- Handling categorical variables using Label Encoding
- Feature scaling using StandardScaler
- Creating target variable (Pass/Fail)
- Train/Validation/Test split
- Data augmentation using Gaussian noise

---

### 2. Model Architecture
A Multi-Layer Perceptron (MLP) built using PyTorch:
- Fully connected layers
- Batch Normalization
- ReLU activation
- Dropout regularization
- Sigmoid output layer

---

### 3. Training Strategy
- Loss Function: Binary Cross Entropy (BCELoss)
- Optimizer: Adam
- Learning Rate Scheduler: StepLR
- Early Stopping to prevent overfitting

---

### 4. Experiments
The project includes:
- Baseline model (ReLU, LR=0.001)
- Activation function comparison (ReLU vs Tanh)
- Learning rate comparison (0.001 vs 0.01)

---

## Results
Final results comparison includes:
- Test Accuracy
- Validation Loss
- Confusion Matrix
- Training curves

Best model is selected based on highest test accuracy.

---

## Output Files (Results Folder)
- baseline_loss_curve.png
- baseline_accuracy_curve.png
- baseline_confusion_matrix.png
- score_distributions.png
- experiments_comparison.png

---

## Technologies Used
- Python
- PyTorch
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

---

## How to Run

```bash
pip install -r requirements.txt
```

Then run the notebook:

```
project notebook.ipynb
```

---

## Author
Mai Ehab

