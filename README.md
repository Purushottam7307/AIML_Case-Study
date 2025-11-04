# AIML_Case-Study
Project summary

This repository implements a pipeline to detect semantic relations (support, conflict, neutral) between requirement pairs (especially non-functional requirements) using transformer models (BERT / RoBERTa). The pipeline includes data cleaning, tokenization, fine-tuning, evaluation (precision / F1), and visualization of requirement-relation graphs with NetworkX.

# Table of contents

Motivation
Dataset
Features
Repository structure
Requirements
Quick start
Data cleaning & preprocessing
Training
Evaluation & metrics
Prediction / Inference
Visualization
Results & expected outputs
References
License

# Motivation

Understanding relationships between requirements (especially NFRs) helps detect conflicts, support traceability, and surface hidden dependencies. Transformer-based classifiers (BERT / RoBERTa) provide strong contextual representations that improve relation detection over traditional features.

# Dataset

Recommended datasets:
QARM or PURE derived datasets (or your custom dataset with 300+ labeled pairs).
Include columns: req1, req2, label (labels: support, conflict, neutral or numeric ids).

# Features

End-to-end pipeline from raw CSV → cleaned CSV → tokenized HF Dataset → fine-tuned Transformer model.
Binary and multi-class label support.
Training with Hugging Face Trainer.
Evaluation (precision, recall, F1, accuracy).
Graph visualization of requirements and relations using NetworkX + Matplotlib.
Ready-to-run notebooks and scripts.

# Requirements

Python 3.8+ (3.10/3.12 tested) and these major packages:
transformers
datasets
torch
scikit-learn
pandas
networkx
matplotlib
evaluate (optional)

