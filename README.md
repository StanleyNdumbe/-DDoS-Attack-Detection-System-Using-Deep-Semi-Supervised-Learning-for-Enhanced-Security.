🚀 DDoS Attack Detection System
📖 Overview

This project implements a Distributed Denial of Service (DDoS) Attack Detection System using machine learning techniques.
The system is designed to analyze network traffic and classify it as either Benign or Attack, providing an automated way to detect malicious traffic patterns.

It is developed as part of an academic project in cybersecurity and data science, showcasing the application of artificial intelligence to real-world security challenges.

📊 Dataset

The project uses the CICDDoS2019 dataset, published by the Canadian Institute for Cybersecurity (CIC).

Includes multiple types of DDoS attacks such as UDP Flood, SYN Flood, and DrDoS.

Contains benign traffic for comparison.

Each entry is a network flow with ~88 features (packet counts, bytes/s, TCP flags, inter-arrival times, etc.).

Dataset size: millions of flows (~3GB compressed).

⚙️ Methodology

Data Preparation

Combined multiple raw CSV files into unified training and testing datasets.

Encoded labels (Benign = 0, Attack = 1).

Dropped irrelevant text-based columns (e.g., Flow ID, IPs, Timestamps).

Normalized numerical features for training.

Model Training

Implemented a neural network classifier using PyTorch.

Trained the model on preprocessed traffic data.

Evaluated on a hold-out test set.

Evaluation Metrics

Accuracy

Precision, Recall, and F1-score

Confusion Matrix for visual interpretation

📌 Current Progress

✅ Project folder structure created (data/, src/, models/, reports/)

✅ Dataset downloaded and organized

✅ Preprocessing pipeline implemented

✅ Basic neural network training completed

⏳ Future improvements: hyperparameter tuning, semi-supervised learning, visualization enhancements

🛠 Tools & Libraries

Python 3.10+

Pandas / Numpy → Data handling

Scikit-learn → Preprocessing & evaluation

PyTorch → Neural network training

Matplotlib → Visualizations

🎯 Goals

Build an effective detection system for DDoS attacks.

Demonstrate real-world application of ML in cybersecurity.

Provide clear documentation and system design diagrams (Use Case, Sequence, Architecture, DFDs, ERD).
