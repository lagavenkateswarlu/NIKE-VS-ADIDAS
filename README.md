# Nike vs Adidas Shoe Image Classification using CNN

## Project Overview

This project uses Deep Learning and Convolutional Neural Networks (CNN) to classify shoe images into two categories: **Nike and Adidas**.

The model learns image features during training and predicts the brand of a new shoe image.

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- PIL (Python Imaging Library)
- Google Colab

## Project Workflow

1. Import required libraries.
2. Load shoe images from the training dataset.
3. Preprocess images by converting them into grayscale.
4. Resize images to 120 × 120 pixels.
5. Assign labels to Nike and Adidas images.
6. Build a CNN model.
7. Train the model using training images.
8. Test the model with a new shoe image.
9. Predict whether the image belongs to Nike or Adidas.

## CNN Architecture

The CNN model consists of:

- Convolutional Layer – Extracts image features.
- Max Pooling Layer – Reduces feature map dimensions.
- Flatten Layer – Converts feature maps into a one-dimensional array.
- Dense Layer – Learns patterns for classification.
- Dropout Layer – Helps reduce overfitting.
- Output Layer – Predicts Nike or Adidas using Softmax.

## Model Configuration

| Parameter | Value |
|---|---|
| Image Size | 120 × 120 |
| Image Channels | 1 (Grayscale) |
| Optimizer | Adam |
| Loss Function | Categorical Crossentropy |
| Activation Function | ReLU |
| Output Activation | Softmax |
| Output Classes | 2 |
| Epochs | 10 |

## Label Encoding

- Nike: `[1, 0]`
- Adidas: `[0, 1]`

## Model Prediction

The trained CNN model accepts a new shoe image and predicts its class based on the output probabilities.

Example:

- Nike: 95%
- Adidas: 5%

Predicted Class: **Nike**

*Example probabilities only.*

## How to Run the Project

1. Clone this repository:

   ```bash
   git clone YOUR_GITHUB_REPOSITORY_URL
   ```

2. Open the project notebook in Google Colab or Jupyter Notebook.

3. Upload the training dataset and test image.

4. Update the dataset paths if required.

5. Run all notebook cells in order.

6. Train the CNN model and test it with a new image.

## Applications

- Shoe brand image classification.
- Image recognition.
- Deep Learning practice.
- Understanding CNN architecture.

## Learning Outcomes

- Learned image preprocessing.
- Understood CNN architecture.
- Practiced model training and prediction.
- Learned how to use TensorFlow and Keras for image classification.

## Author
LAGA VENKATESWARLU
