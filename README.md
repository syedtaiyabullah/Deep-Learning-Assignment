Lab Assignment – Multi-Label Text Classification

This repository contains a Jupyter notebook (lab-assignment.ipynb) implementing a multi-label text classification pipeline using Python, PyTorch, scikit-learn, and Transformer-based embeddings.

📌 Features

Data preprocessing using:

Regular expressions

pandas

MultiLabelBinarizer for multi-label targets

Word embedding support with:

Gensim KeyedVectors

BERT (HuggingFace Transformers)

Model training using:

PyTorch neural networks

Train/validation split with train_test_split

Data handling through TensorDataset and DataLoader

Evaluation metrics:

Precision

Recall

F1-score

Accuracy

Hamming loss

What the Notebook Does

Loads and preprocesses text data

Converts text into embeddings (Word2Vec/BERT)

Trains multi-label classification models
