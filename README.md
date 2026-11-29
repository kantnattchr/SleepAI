# SleepAI

Automatic sleep stage classification from single-channel EEG using a 1D convolutional neural network (CNN) implemented in PyTorch.

## 1. Project Overview

Conventional sleep staging requires trained personnel to manually classify polysomnography recordings into different sleep stages. This project explores the application of deep learning to automate sleep stage classification using EEG signals.

## 2. Objective

To develop and evaluate a deep learning model capable of classifying 30-second EEG epochs into five sleep stages:

- W: Wakefulness
- N1: Non-REM stage 1
- N2: Non-REM stage 2
- N3: Non-REM stage 3
- REM: Rapid eye movement sleep

## 3. Dataset

This project uses the publicly available Sleep-EDF Expanded database from PhysioNet.

Dataset source:
https://physionet.org/content/sleep-edfx/1.0.0/

## 4. Methodology

The project consists of the following steps:

1. EEG data acquisition
2. Data preprocessing and epoch segmentation
3. Sleep stage label preparation
4. Training, validation, and test dataset preparation
5. CNN model development
6. Model training and validation
7. Model performance evaluation
8. Saving the trained model

## 5. Model Architecture

A one-dimensional convolutional neural network (1D CNN) is implemented using PyTorch to extract temporal features directly from EEG signals.

The model consists of convolutional layers, activation functions, pooling layers, and fully connected layers to classify EEG signals into five sleep stages.

## 6. Model Evaluation

Model evaluation is performed using the test dataset. Detailed performance results and visualizations are provided in the Jupyter Notebook.

## 7. Repository Contents

| File | Description |
| --- | --- |
| SleepAI.ipynb | Main code for data preparation, model training, and evaluation |
| SleepAI.pt | Saved trained PyTorch model |
| README.md | Project documentation |

## 8. How to Run

1. Download or clone this repository.
2. Open SleepAI.ipynb using Jupyter Notebook or Google Colab.
3. Install the required Python libraries specified in the notebook.
4. Run the notebook cells sequentially.
5. Review the model performance and evaluation results.

This project is developed for educational purposes and is not intended for clinical diagnosis.

## Inference Using the Pretrained Model

The trained SleepAI model is provided as `SleepAI.pt`, allowing users to perform sleep stage classification without retraining the model.

To perform inference:

1. Open `SleepAI.ipynb`.
2. Run the required library imports, data preprocessing, and model architecture cells.
3. Load the pretrained model from `SleepAI.pt`.
4. Run the inference section to predict the sleep stage of an example EEG epoch.

The model takes a 30-second Fpz-Cz EEG epoch sampled at 100 Hz (3,000 samples) and classifies it into one of five sleep stages: Wake, N1, N2, N3, or REM.

## Example Outputs

The notebook includes the following outputs:

- Training and validation results
- Test accuracy
- Macro F1-score
- Cohen's kappa
- Confusion matrix
- Example sleep stage prediction using the pretrained model

These outputs demonstrate the performance of the model and its application to automatic sleep stage classification.
