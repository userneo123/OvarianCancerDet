# Ovarian Cancer Detection using Artificial Neural Networks

This project implements a **feedforward Artificial Neural Network (ANN) from scratch using NumPy** to classify ovarian cancer samples based on biomarker data.

The model distinguishes between **cancerous and non-cancerous samples** using a dataset containing **4000 biological features per sample**.

---

## Project Objective

Early detection of ovarian cancer is critical for improving patient survival rates.  
This project demonstrates how neural networks can classify biomedical samples using high-dimensional biomarker data.

The neural network is implemented **entirely from scratch without deep learning frameworks such as TensorFlow or PyTorch**.

---

## Dataset

The dataset is loaded from a MATLAB `.mat` file containing:

- **obs** → Feature matrix (samples × 4000 features)
- **grp** → Class labels (Cancer / Normal)

Labels are converted to binary values:

```
Cancer → 1
Normal → 0
```

---

## Neural Network Architecture

Two neural network architectures were implemented and compared.

### Architecture 1

```
Input Layer: 4000 neurons
Hidden Layer 1: 32 neurons (ReLU)
Hidden Layer 2: 32 neurons (ReLU)
Output Layer: 1 neuron (Sigmoid)
```

### Architecture 2

```
Input Layer: 4000 neurons
Hidden Layer 1: 128 neurons (ReLU)
Hidden Layer 2: 64 neurons (ReLU)
Output Layer: 1 neuron (Sigmoid)
```

---

## Training Details

- Loss Function: **Binary Cross Entropy**
- Optimizer: **Stochastic Gradient Descent (SGD)**
- Learning Rate: **0.001**

Dataset split:

```
70% Training
15% Validation
15% Testing
```

Early stopping is used to prevent overfitting.

---

## Evaluation Metrics

The model performance is evaluated using:

- Confusion Matrix
- Sensitivity (True Positive Rate)
- Specificity (True Negative Rate)
- ROC Curve
- Area Under ROC Curve (AUROC)

---

## Requirements

This project requires the following Python libraries:

```
numpy
scipy
matplotlib
scikit-learn
```

Install them using:

```
pip install numpy scipy matplotlib scikit-learn
```

---

## Project Structure

```
ovarian-cancer-detection
│
├── ovarianCancerDet.py
├── README.md
└── images
```

---

## How to Run

Run the script:

```
python ovarianCancerDet.py
```

---

## Future Improvements

Possible improvements include:

- Implementing batch gradient descent
- Adding regularization
- Testing deeper neural networks
- Implementing the model using PyTorch or TensorFlow for comparison

---

## Author

Machine learning project for biomedical data classification using neural networks.