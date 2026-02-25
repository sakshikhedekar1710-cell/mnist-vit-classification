#  🔢 MNIST Digit Classification using Vision Transformer

This project implements a Vision Transformer (ViT) from scratch to classify handwritten digits from the MNIST dataset (28×28 grayscale images, 10 classes).

Instead of using convolutional layers, the model divides each image into small patches and processes them using Transformer encoder layers with self-attention to capture relationships across the entire image.

The notebook includes data preparation, model training, evaluation, and performance analysis using a confusion matrix.

This helped me understand how Vision Transformers differ from traditional CNN-based approaches in image classification.
