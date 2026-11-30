# CNN Hyperparameter Tuning with Keras Tuner

## Project Overview

This project builds a Convolutional Neural Network (CNN) for classifying clothing images from the Fashion-MNIST dataset. It uses **Keras Tuner Random Search** to explore different CNN hyperparameter combinations and compare their validation accuracy.

> This project performs hyperparameter tuning of a CNN trained from scratch. It does not use a pretrained model or transfer learning.

## Dataset

Fashion-MNIST is loaded directly through `keras.datasets.fashion_mnist.load_data()`.

- Training images: 60,000
- Test images: 10,000
- Image size: 28 × 28 pixels
- Image channels: 1 (grayscale)
- Classes: 10 clothing categories

| Label | Category |
|---:|---|
| 0 | T-shirt/top |
| 1 | Trouser |
| 2 | Pullover |
| 3 | Dress |
| 4 | Coat |
| 5 | Sandal |
| 6 | Shirt |
| 7 | Sneaker |
| 8 | Bag |
| 9 | Ankle boot |

## Workflow

1. Import the required Python and deep-learning libraries.
2. Load the Fashion-MNIST training and test datasets.
3. Inspect image dimensions and display a sample image.
4. Normalize pixel values to the range 0–1.
5. Reshape images to `(number_of_images, 28, 28, 1)` for Conv2D.
6. Define a CNN-building function (`hyper_model`) with tunable parameters.
7. Configure Keras Tuner `RandomSearch` to optimize `val_accuracy`.
8. Run the search using the training data and a 20% validation split.

## CNN Hyperparameters

The notebook asks Keras Tuner to explore these settings:

| Hyperparameter | Search space |
|---|---|
| First Conv2D filters | 16 to 128, step 8 |
| First kernel size | 3, 4, or 5 |
| Second Conv2D filters | 8 to 64, step 4 |
| Second kernel size | 3, 4, or 5 |
| Dense units | 32 to 256, step 4 |
| Adam learning rate | 0.01, 0.001, or 0.0001 |

## Tuner Configuration

- Search algorithm: Random Search
- Maximum trials: 5
- Epochs per trial: 10
- Batch size: 32
- Validation split: 20%
- Optimization objective: `val_accuracy`

The best hyperparameter combination is selected according to validation accuracy among the trials completed by the search. Results can vary between runs.

## Technologies Used

- Python
- TensorFlow
- Keras
- Keras Tuner
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
04-CNN-Hyperparameter-Tuning/
├── cnn_hyperparameter_tuning.ipynb
├── README.md
└── requirements.txt
```

## Setup and Run

Run these commands from the repository root:

```bash
cd 04-CNN-Hyperparameter-Tuning
python -m venv .venv
```

Activate the environment on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start Jupyter:

```bash
jupyter notebook
```

Open `cnn_hyperparameter_tuning.ipynb` and run the cells from top to bottom. Fashion-MNIST is downloaded automatically by Keras when first loaded.

## Notes

- The notebook searches for a good hyperparameter configuration; the result is not a guaranteed global optimum.
- The notebook's current workflow focuses on the tuner search and validation accuracy. It does not include a separate final test-set evaluation of the best tuned model.
- No fixed accuracy result is stated because tuner results can vary depending on the environment and run.
