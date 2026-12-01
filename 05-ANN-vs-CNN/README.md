# ANN vs CNN – Handwritten Digit Classification

## Project Overview

This project compares an Artificial Neural Network (ANN) and a Convolutional Neural Network (CNN) for handwritten digit classification using the MNIST dataset.

The goal is to understand how two neural network approaches perform on the same image classification task.

## Dataset

- **Dataset:** MNIST
- **Training images:** 60,000
- **Testing images:** 10,000
- **Image dimensions:** 28 × 28 pixels
- **Color:** Grayscale
- **Classes:** 10 (digits 0–9)

The dataset is loaded using `keras.datasets.mnist.load_data()`.

## Models Implemented

### 1. Artificial Neural Network (ANN)

The ANN uses:
- Flatten layer to convert each 28 × 28 image into a one-dimensional vector
- Dense layer with 128 neurons and ReLU activation
- Dropout layer (0.2)
- Dense layer with 64 neurons and ReLU activation
- Dropout layer (0.2)
- Output Dense layer with 10 neurons and Softmax activation

### 2. Convolutional Neural Network (CNN)

The CNN uses:
- Conv2D with 32 filters and a 3 × 3 kernel
- MaxPooling2D
- Dropout (0.2)
- Conv2D with 64 filters and a 5 × 5 kernel
- MaxPooling2D
- Dropout (0.25)
- Flatten
- Dense layer with 128 neurons and ReLU activation
- Dropout (0.30)
- Output Dense layer with 10 neurons and Softmax activation

## Training Configuration

| Setting | ANN | CNN |
|---|---:|---:|
| Optimizer | Adam | Adam |
| Loss function | Categorical Crossentropy | Categorical Crossentropy |
| Epochs | 10 | 5 |
| Validation split | 20% | 20% |
| Output classes | 10 | 10 |

**Comparison note:** The original class notebook trains ANN for 10 epochs and CNN for 5 epochs. Results should be interpreted with this difference in training duration in mind.

## Evaluation

The notebook includes:
- Sample image visualization
- Model predictions compared with actual labels
- Confusion matrix
- Classification report (precision, recall and F1-score)
- Test loss and test accuracy
- Training time comparison

The notebook's saved original classification reports show approximately 98% test accuracy for ANN and 99% for CNN (rounded report values). Re-run the notebook to obtain current evaluation results in your environment.

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Project Structure

```text
05-ANN-vs-CNN/
│
├── ann_vs_cnn.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Installation and Setup

1. Clone your repository:

```bash
git clone <your-repository-url>
```

2. Navigate to the project folder:

```bash
cd deep-learning-projects/05-ANN-vs-CNN
```

3. Create and activate a virtual environment (Windows):

```powershell
python -m venv .venv
.venv\Scripts\activate
```

4. Install dependencies:

```bash
pip install -r requirements.txt
```

5. Start Jupyter Notebook:

```bash
jupyter notebook
```

6. Open `ann_vs_cnn.ipynb` and run the cells from top to bottom.

## Learning Outcomes

- Understanding the difference between ANN and CNN.
- Preparing image data for neural networks.
- Building and training ANN and CNN models using Keras.
- Understanding convolution and pooling layers.
- Evaluating image classification models using accuracy, confusion matrices and classification reports.
- Comparing model training time and test performance.

---

**Project Type:** Deep Learning | ANN | CNN | Image Classification
