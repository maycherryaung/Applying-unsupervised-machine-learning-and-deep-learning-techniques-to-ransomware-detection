# Applying-unsupervised-machine-learning-and-deep-learning-techniques-to-ransomware-detection
An unsupervised machine learning project done for ransomware detection using Windows PE file characteristics. Implements and compares K-Means Clustering and Artificial Neural Network Autoencoders to differentiate malicious executable files from benign ones.


# Ransomware Detection Using Machine Learning & Deep Learning

## Overview

This project explores the application of unsupervised machine learning and deep learning techniques to detect ransomware using static characteristics of Windows Portable Executable (PE) files.

Using an open-source ransomware detection dataset, the project analyses PE file structures and develops two detection approaches: **K-Means Clustering** and an **Artificial Neural Network (ANN) Autoencoder**.

Ransomware is constantly evolving with new variants bypassing traditional signature-based detection methods. The objective is to find out how effectively these models can distinguish ransomware from benign files without relying only on traditional signature-based detection.


## Dataset

**Source:** [Ransomware Detection Dataset – Kaggle](https://www.kaggle.com/datasets/amdj3dax/ransomware-detection-data-set)

- Original records: 62,485
- Original columns: 18
- Input features: 15 numerical PE characteristics
- Target variable: `Benign`
- Format: CSV

The dataset contains both malicious and benign PE files, including executable files and DLLs.

**Target variable:**
- `0` – Malicious (Ransomware)
- `1` – Benign

## Approach

Two unsupervised learning approaches were implemented.

**Artificial Neural Network Autoencoder**

- Trained using benign samples to learn normal PE file characteristics.
- Used an encoder-decoder architecture to reconstruct input features.
- Reconstruction error was used as an anomaly indicator.
- Files with reconstruction errors exceeding the selected threshold were classified as suspicious.

**K-Means Clustering**

- Applied K-Means with two clusters.
- Grouped PE files according to similarities in their structural characteristics.
- Analysed cluster assignments to distinguish benign and ransomware samples.

Both models were trained without using class labels during the learning process.


### Key Findings

**Autoencoder**
- Achieved higher overall accuracy, precision and F1-score.
- Provided a more balanced trade-off between precision and recall.
- Demonstrated relatively stable training and validation loss.

**K-Means**
- Achieved a higher ransomware recall of 96.44%.
- Detected a larger proportion of ransomware samples.
- Produced more false positives, reflected in its lower precision.
- Its Silhouette Score indicated relatively weak cluster separation.


## Technologies & Techniques

- Python
- Machine Learning
- Deep Learning
- Artificial Neural Networks
- Autoencoders
- K-Means Clustering
- Exploratory Data Analysis
- Feature Engineering
- Statistical Analysis
- Principal Component Analysis (PCA)
- Anomaly Detection
- Windows Portable Executable (PE) Analysis

## Limitations

- The project relies on static PE characteristics and does not analyse runtime behaviour.
- The dataset may not fully represent newer or previously unseen ransomware variants.
- Model performance depends on the quality and accuracy of dataset labels.
- Neither model provides perfect ransomware detection.


## Contributors

| Name | Contributions |
|---|---|
| May Cherry Aung | Multivariate analysis, feature engineering, predictive modelling |
| Javier Yeo Jun Hong | Data sourcing, univariate analysis, data preprocessing, model evaluation |

## References

1. [Ransomware Detection Dataset – Kaggle](https://www.kaggle.com/datasets/amdj3dax/ransomware-detection-data-set)


**Disclaimer:** This project was developed for academic and cybersecurity research purposes. The models demonstrate the application of unsupervised learning and anomaly detection techniques to ransomware detection.
