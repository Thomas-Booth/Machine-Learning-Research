# ML-Research: EEG-Based Brain Activity Classification
A machine learning research project implementing custom Random Forest classifiers and ensemble methods for EEG brain scan classification using the BraVL dataset. This project explores advanced techniques including one-shot learning, multi-view learning, and semi-supervised approaches to achieve high accuracy with limited labeled data.

## Project Overview
This research focuses on developing and implementing machine learning models for brain EEG scan data analysis. The project demonstrates:

- Custom Random Forest Implementation: Built from scratch to understand the underlying mechanics
- Ensemble Learning Pipeline: Multiple models working together for improved predictions
- Multi-view Learning: Leveraging different perspectives of the same data
- Semi-supervised Learning: Reducing dependency on labeled training data
- One-shot Learning: Efficient learning with minimal examples

## Dataset
BraVL Dataset: Brain activity data captured through EEG (Electroencephalography) scans

- Contains brain electrical activity measurements
- Multiple channels and temporal features
- Suitable for classification tasks related to brain states or conditions

## Key Features
### Custom Random Forest Classifier

- Implemented from scratch to provide deep understanding of the algorithm
- Optimized for EEG data characteristics
- Includes feature importance analysis

### Ensemble Learning Pipeline

- Multiple complementary models working together
- Voting mechanisms for final predictions
- Improved robustness and accuracy over individual models

### Semi-supervised Learning

- Utilizes both labeled and unlabeled data
- Reduces the requirement for expensive manual labeling
- Implements techniques to leverage unlabeled samples effectively

### Multi-view Learning

- Processes the same data from different perspectives
- Combines multiple feature representations
- Enhanced model understanding through diverse viewpoints

## Getting Started
### Prerequisites
```bash
Python 3.8+
NumPy
Pandas
Scikit-learn
Matplotlib
Seaborn
```

## Research Methodology
1. Data Preprocessing

    - Feature extraction from temporal and frequency domains
    - Data augmentation techniques for improved generalization

2. Model Development

    - Custom Random Forest implementation
    - Ensemble Methods
    - Semi-supervised, Self-training algorithms
    - Multi-view

3. Evaluation Metrics

    - Classification accuracy
    - Precision, recall, and F1-score
    - ROC-AUC
    - Feature importance analysis

## Results
The implemented pipeline achieves high accuracy while requiring significantly less labeled training data compared to traditional supervised approaches:
- See report for detailed results
