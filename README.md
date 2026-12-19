# MNIST Digit Classification

A machine learning project focused on handwritten digit classification using the MNIST dataset and Scikit-Learn.

## Project Overview

The MNIST dataset contains 70,000 grayscale images of handwritten digits (0-9). Each image has a resolution of 28 x 28 pixels and 784 features.

This project explores:

- Binary classification using SGDClassifier.
- Cross-validation and model evaluation.
- Class imbalance and accuracy limitations.
- Confusion matrix, precision, recall, and F1-score.
- Precision-Recall and ROC curves.
- SGDClassifier and Random Forest comparison.
- Multiclass classification using SVM and SGD.
- Feature scaling and error analysis.
- Multilabel classification using KNN.
- Multioutput classification and image denoising.

## Dataset

- Total images: 70,000
- Training images: 60,000
- Test images: 10,000
- Image dimensions: 28 x 28 pixels
- Features per image: 784

The dataset is loaded using Scikit-Learn's fetch_openml function.

## Key Results

### Binary Classification

| Metric | SGDClassifier | Random Forest |
|---|---:|---:|
| ROC AUC | 0.96049 | 0.99834 |

SGDClassifier F1-score: 0.7325

### Multilabel Classification

KNN Macro F1-score: 0.9764

### Image Denoising

- Noisy input MSE: 3275.97
- Reconstructed image MSE: 1878.45
- MSE reduction: approximately 42.7%

## Technologies

- Python
- NumPy
- Matplotlib
- Scikit-Learn
- Jupyter Notebook

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/MNIST.git
cd MNIST
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Running the Project

```bash
jupyter notebook
```

Open `notebooks/mnist_classification.ipynb` and run the cells in order.

## Project Structure

```text
MNIST/
|-- notebooks/
|   |-- mnist_classification.ipynb
|-- README.md
|-- requirements.txt
|-- .gitignore
```

## Reference

Based on *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow* by Aurelien Geron, Second Edition.

## Author

Mohammad Fazil M