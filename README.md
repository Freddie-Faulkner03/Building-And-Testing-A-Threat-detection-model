# Building And Testing A Threat Detection Model

This project explores the intersection of cybersecurity and machine learning, focusing specifically on the security risks associated with training data poisoning attacks and the effectiveness of defensive mechanisms.

The work is structured around the lifecycle of a machine-learning model used for attack detection, covering:

## 🔍 Machine Learning for Attack Detection

The project begins by developing a baseline classifier capable of identifying different types of network attacks. This includes preparing and encoding the dataset, addressing class imbalance, and training a Multi-Layer Perceptron (MLP) model for classification.

## ☣️ Training Data Poisoning Attack

The project simulates adversarial manipulation of training data using entropy-based label-flipping attacks.

Different poisoning percentages are applied to observe how the model’s predictive performance deteriorates under increasingly corrupted data.

This demonstrates:

• How subtle changes to training labels can mislead ML models

• The sensitivity of neural networks to biased or manipulated inputs

## 🛡️ Defensive Security Mechanisms

To address poisoning threats, the project incorporates two defense strategies:

1. Hash-Based Data Integrity Verification

Uses hashing to detect unintended or malicious modifications in datasets before training.

2. Entropy-Based Anomaly Detection

Analyzes label distributions to identify and remove suspicious, low-entropy or inconsistent samples that may indicate poisoning.

The effectiveness of these defenses is evaluated by comparing model performance with and without protection in place.

## 🧰 Technologies and Tools Used

### Programming & Data Analysis

• Python

• Pandas — data manipulation

• NumPy — numerical computation

### Machine Learning & AI

• TensorFlow / Keras — neural network (MLP) modeling

• scikit-learn — preprocessing, model evaluation

• SMOTE (imblearn) — handling imbalanced datasets

### Security & Defense Methods

• Hashing algorithms (via Python libraries) for data integrity

• Entropy-based heuristics for anomaly detection

### Visualization

• Matplotlib — plotting accuracy/loss curves and comparisons

