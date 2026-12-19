# ML Library From Scratch

Machine learning algorithms built from scratch in Python and NumPy for the **CyberLabs Winter of Code Hackathon 8.0**, without using ML libraries such as scikit-learn, PyTorch or TensorFlow.

---

## Implemented Models

- **Linear Regression:** Implemented batch gradient descent from scratch using vectorized NumPy operations, with Z-score and mean normalization on a 70/30 train/validation split.
- **Polynomial Regression:** Added polynomial feature expansion with Z-score scaling and options to handle missing values (dropna, mean, median, or mode imputation).
- **Binary Logistic Regression:** Built binary classification using the sigmoid function, binary cross-entropy loss with probability clipping, and learning rate tuning.
- **K-Means Clustering:** Implemented unsupervised clustering with random centroid initialization, Euclidean distance assignment, and multiple restarts to pick the lowest distortion.
- **K-Nearest Neighbors:** Built a vectorized KNN classifier using Euclidean distance and majority voting to predict multi-class labels across different values of K.
- **Decision Tree Classifier:** Implemented a recursive decision tree using Shannon entropy and information gain on one-hot encoded categorical data, tuned across tree depths.
- **Neural Network (MLP):** Built a multi-layer perceptron supporting ReLU, Linear, and Softmax activations with forward propagation and backpropagation for both regression and multi-class classification.

---

## Repository Structure

```text
ml-library/
├── README.md
├── .gitignore
├── models/          # Jupyter notebooks for all 7 algorithms
├── data/            # Train and test CSV datasets (>5 MB files excluded via .gitignore)
├── outputs/         # Generated test prediction CSVs
└── report/          # Winter of Code 8.0 Final Report (PDF)
```

---

Built by Aarav Gupta for CyberLabs Winter of Code 8.0
