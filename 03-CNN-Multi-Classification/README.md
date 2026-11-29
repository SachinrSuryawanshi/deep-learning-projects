# CNN Multi-Class Image Classification

## Project Overview

This project implements a Convolutional Neural Network (CNN) using TensorFlow and Keras to classify images into 10 different categories using the CIFAR-10 dataset.

The model is trained to recognize objects such as airplanes, automobiles, birds, cats, deer, dogs, frogs, horses, ships, and trucks.

## Dataset

- **Dataset:** CIFAR-10
- **Training Images:** 50,000
- **Testing Images:** 10,000
- **Image Dimensions:** 32 × 32 pixels
- **Channels:** 3 (RGB)
- **Number of Classes:** 10

The dataset is loaded directly using `keras.datasets.cifar10.load_data()`.

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## CNN Model Architecture

The CNN model consists of the following layers:

1. Conv2D – 32 filters with ReLU activation
2. MaxPooling2D
3. Conv2D – 64 filters with ReLU activation
4. MaxPooling2D
5. Flatten
6. Dense – 128 neurons with ReLU activation
7. Dense – 64 neurons with ReLU activation
8. Output Dense – 10 neurons with Softmax activation

**Model Configuration:**
- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy
- Evaluation Metric: Accuracy
- Epochs: 10
- Validation Split: 20%

## Model Performance

The model was evaluated using 10,000 test images.

- **Training Accuracy:** 85.31%
- **Validation Accuracy:** 68.52%
- **Test Accuracy:** 68.25%
- **Test Loss:** 1.1012

## Evaluation Techniques

- Random image visualization
- Actual vs. predicted class comparison
- Confusion Matrix
- Classification Report
- Precision, Recall and F1-Score

## Project Structure

```text
03-CNN-Multi-Class-Image-Classification/
│
├── cnn_multi_classification.ipynb
├── README.md
└── requirements.txt
```

## Installation and Setup

1. Clone the repository:

```bash
git clone <your-repository-url>
```

2. Navigate to the project folder:

```bash
cd deep-learning-projects/03-CNN-Multi-Class-Image-Classification
```

3. Create a virtual environment:

```bash
python -m venv .venv
```

4. Activate the environment (Windows):

```bash
.venv\Scripts\activate
```

5. Install the required libraries:

```bash
pip install -r requirements.txt
```

6. Start Jupyter Notebook:

```bash
jupyter notebook
```

7. Open `cnn_multi_classification.ipynb` and run the cells.

## Learning Outcomes

- Understanding CNN architecture and its working.
- Working with multi-class image classification.
- Loading and preprocessing image datasets.
- Building and training CNN models using TensorFlow and Keras.
- Evaluating model performance using classification metrics.

---

**Project Type:** Deep Learning | Multi-Class Image Classification