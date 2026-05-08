# Deep Learning-Based Side-Channel Analysis of AES Experiments

This repository contains the Google Colab notebooks used during the experimental part of my diploma thesis.

The notebooks include implementations and experiments related to deep learning-based Side-Channel Analysis of AES implementations. The experiments include neural network models such as Multilayer Perceptron (MLP), Convolutional Neural Network (CNN), One Cycle Learning Rate (OCLR), Late Fusion approaches, and key ranking / Guessing Entropy evaluation.

## Repository Content

- `01_MLP_KeyRanking_ASCAD_Experiments.ipynb` — MLP-related experiments, ASCAD processing, key ranking and Guessing Entropy evaluation.
- `02_CNN_OCLR_ASCAD_Desync100_Experiment.ipynb` — CNN experiment with One Cycle Learning Rate on ASCAD variable/desynchronized traces.
- `03_CNN_OCLR_LateFusion_ASCAD_Experiments.ipynb` — CNN/OCLR and Late Fusion experimental notebook for ASCAD-based side-channel analysis.

## Dataset

The experiments are based on the ASCAD side-channel analysis dataset.

The dataset is not included in this repository because of its large size. The notebooks are designed to load the dataset from Google Drive or from an external dataset source.

## Main Evaluation Metrics

- Training and validation accuracy
- Training and validation loss
- Key rank
- Guessing Entropy

## Tools and Libraries

- Python
- Google Colab
- TensorFlow / Keras
- NumPy
- h5py
- Matplotlib

## Note

Some notebooks contain multiple experimental approaches in the same file, since they were used as working Google Colab environments during the experimental stage of the diploma thesis.

## Author

Garik Baghdasaryan
