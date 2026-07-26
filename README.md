# Movie Genre Classification Based on Movie Plot

![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Project-blue)
![NLP](https://img.shields.io/badge/NLP-Text%20Classification-orange)
![Python](https://img.shields.io/badge/Python-3.x-yellow)

##  Project Overview
Movie genre classification is a challenging and highly relevant task in the era of digital streaming platforms. The rapid growth of movie content necessitates automated, scalable, and accurate systems to enhance content organization and user recommendation systems. 

This project explores the classification of movie genres based on textual plot summaries. A key highlight of this repository is the **methodological comparison between manual from-scratch implementations and optimized library-based (Scikit-Learn) models** to deeply understand the underlying mathematical mechanics and computational efficiencies of classical machine learning algorithms.

##  Datasets
The models were trained and evaluated using two distinct datasets obtained from Kaggle:
*   **Wiki Movie Plots:** Features longer, complex, and more detailed plot descriptions.
*   **IMDb Movies:** Contains shorter, keyword-focused plot summaries.

**Data Splitting:** A standard hold-out method was applied, utilizing **70%** of the data for training and **30%** for testing and evaluation.

##  Data Preprocessing (NLP Pipeline)
To prepare the raw textual data for the machine learning algorithms, a rigorous Natural Language Processing (NLP) pipeline was implemented using the `NLTK` library:
1.  **Noise Removal:** Eradication of non-alphabetic characters and special symbols using Regex.
2.  **Tokenization:** Splitting text into semantically meaningful individual words.
3.  **Stop Words Removal:** Filtering out common English stop words and domain-specific terms (e.g., "movie", "film").
4.  **Lemmatization:** Reducing words to their root forms using the WordNet Lemmatizer.
5.  **Vectorization:** Converting text to a sparse numerical matrix using the **Bag of Words (BoW)** model with N-grams (1, 2).

##  Models Implemented

### 1. Logistic Regression (One-Vs-Rest)
*   **Manual Implementation:** Built from scratch using a One-Vs-Rest (OVR) strategy. Weights were optimized via Stochastic Gradient Descent using the Sigmoid function.
*   **Performance:** Achieved ~60% accuracy. Showed high proficiency in linearly separable genres (e.g., Horror, Action) but struggled with semantically overlapping genres (e.g., Drama vs. Romance).
*   **Insights:** The manual gradient descent was computationally expensive during training (up to ~20 mins for IMDb) but offered lightning-fast inference times (< 2 seconds).

### 2. Random Forest
*   **Manual Implementation:** Constructed multiple decision trees using recursive partitioning and Gini Impurity calculations, utilizing ensemble voting for final predictions.
*   **Comparison:** The Scikit-Learn optimized model vastly outperformed the manual build in both accuracy and speed (e.g., Sklearn achieved 75.49% on Wiki vs. Manual's 61.43%).
*   **Feature Importance:** The model successfully learned semantic indicators (e.g., the word "love" correlating to Romance; "kill" and "police" to Crime/Action).

### 3. Complement Naive Bayes
*   **Manual Implementation:** Tailored specifically for imbalanced datasets, calculating parameters using data from all classes except the target class.
*   **Performance:** Proved to be the most computationally efficient model. Achieved **68% accuracy on Wiki Movies** and an impressive **78% accuracy on IMDb Movies**. 
*   **Insights:** Excelled at identifying niche genres (like Westerns) due to unique high-frequency keywords.

##  Challenges Addressed
*   **Multi-Label Complexity:** Movies rarely fit into a single genre, causing overlapping feature spaces (especially between Drama, Romance, and Comedy).
*   **Class Imbalance:** Datasets inherently feature a long-tailed distribution where dominant genres (Drama/Comedy) overshadow rare ones (Westerns), potentially biasing the model.

## 👥 Authors
*   **Yavuz Selim Uyaner** - *Department of Computer Engineering, Ankara University*
*   **Nazanin Daneshkhoo** - *Department of Computer Engineering, Ankara University*
*   **Muhammed Selçuk** - *Department of Computer Engineering, Ankara University*