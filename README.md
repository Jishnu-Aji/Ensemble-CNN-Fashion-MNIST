# Ensemble CNN for Fashion-MNIST Classification

## Project Overview

This project implements an ensemble of five Convolutional Neural Networks (CNNs) to classify clothing images from the Fashion-MNIST dataset.

The ensemble model uses bootstrap sampling to train five independent CNN models. Their prediction probabilities are averaged to generate the final predictions. The ensemble model is compared with a single CNN model.

## Objective

- Develop an ensemble of five CNN models.
- Apply bootstrap sampling to create different training datasets.
- Average prediction probabilities across all five models.
- Train a single CNN model for comparison.
- Evaluate and compare validation and test accuracy.

## Technologies Used

- Python
- TensorFlow and Keras
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Dataset

Dataset: Fashion-MNIST

Fashion-MNIST contains grayscale images of clothing items belonging to 10 different classes.

| Property | Details |
|---|---|
| Dataset | Fashion-MNIST |
| Training records selected | First 50 |
| Testing records selected | First 50 |
| Image dimensions | 28 × 28 pixels |
| Image format | Grayscale |
| Number of classes | 10 |

### Fashion-MNIST Classes

| Label | Class |
|---|---|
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

## Data Preprocessing

The following preprocessing steps were performed:

1. Loaded the Fashion-MNIST dataset using Keras.
2. Selected the first 50 training records and first 50 testing records.
3. Normalized pixel values to the range [0, 1].
4. Reshaped images into (28, 28, 1) for CNN input.
5. Split the training data into training and validation sets.

Training and validation distribution:

- Training images: 40
- Validation images: 10
- Testing images: 50

## CNN Architecture

The CNN model consists of the following layers:

| Layer | Configuration |
|---|---|
| Conv2D | 32 filters, 3 × 3 kernel, ReLU activation |
| MaxPooling2D | 2 × 2 pool size |
| Flatten | Converts feature maps into a 1D vector |
| Dense | 10 neurons, Softmax activation |

### Model Compilation

- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy
- Evaluation Metric: Accuracy
- Training Epochs: 3

## Ensemble Learning

Five independent CNN models were trained using bootstrap sampling.

### Training Process

1. Created five independent CNN models.
2. Generated bootstrap datasets by sampling training records with replacement.
3. Trained each model for 3 epochs.
4. Generated prediction probabilities from each model.
5. Averaged the prediction probabilities to obtain final ensemble predictions.

## Single CNN Model

A single CNN model with the same architecture was trained using the full training subset for 3 epochs.

Its performance was evaluated on the validation and test datasets.

## Performance Comparison

The ensemble CNN was compared with the single CNN using validation and test accuracy.

| Model | Validation Accuracy | Test Accuracy |
|---|---:|---:|
| Ensemble CNN | 60% | 32% |
| Single CNN | 50% | 34% |

## Visualizations

### Accuracy Comparison

![Accuracy Comparison](accuracy_comparison.png)

### Prediction Visualization

![Fashion-MNIST Predictions](prediction_visualization.png)

The prediction visualization displays the actual and predicted clothing categories.

Correct predictions are displayed in green, while incorrect predictions are displayed in red.

## Conclusion

The Ensemble CNN achieved 60% validation accuracy and 32% test accuracy, while the Single CNN achieved 50% validation accuracy and 34% test accuracy.

The ensemble model performed better on validation data, whereas the single CNN performed slightly better on test data.

This experiment demonstrates how ensemble learning combines predictions from multiple CNN models. However, the small dataset size limits the generalization and reliability of the results.

## How to Run

1. Open the Google Colab notebook.
2. Run the code cells in sequential order.
3. Load and preprocess the Fashion-MNIST dataset.
4. Train the five ensemble CNN models.
5. Train the single CNN model.
6. Evaluate both models.
7. Generate the accuracy comparison and prediction visualizations.

## Author

Jishnu Aji

## Project Task

Task 11 - Ensemble CNN for Fashion-MNIST Classification
