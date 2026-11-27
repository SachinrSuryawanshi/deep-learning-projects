# CNN Binary Image Classification

A Convolutional Neural Network (CNN) project for binary image classification using TensorFlow and Keras.

## Overview

This project implements a CNN model to classify images into two categories: Cats and Dogs.

The model takes RGB images of size 100 × 100 pixels as input and learns visual features through convolutional and pooling layers.

## Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Workflow

1. Load training and testing datasets.
2. Explore image dimensions and pixel values.
3. Reshape images into 100 × 100 × 3 format.
4. Normalize pixel values.
5. Build a CNN architecture.
6. Compile and train the model.
7. Evaluate model performance.
8. Predict image classes.

## Model Architecture

- Convolutional Layer
- Max Pooling Layer
- Convolutional Layer
- Max Pooling Layer
- Flatten Layer
- Fully Connected Dense Layer
- Sigmoid Output Layer

## Project Structure

- `notebooks/` – Model implementation and experiments.
- `data/` – Training and testing datasets.
- `models/` – Saved trained CNN model.
- `app.py` – Optional image prediction interface.

## How to Run

1. Clone this repository.
2. Create and activate a virtual environment.
3. Install dependencies using `pip install -r requirements.txt`.
4. Open the Jupyter Notebook and execute the cells.

## Model Evaluation

Evaluation metrics and training performance will be documented after model training.

## Learning Outcomes

- Understanding CNN architecture.
- Image preprocessing and normalization.
- Binary image classification.
- Model training and evaluation.
- Making predictions using a trained CNN.