
# GAN_MNIST

## Description
This project implements a Generative Adversarial Network (GAN) using TensorFlow and Keras to generate handwritten digit images based on the MNIST dataset.

The model learns patterns from real handwritten digits and generates new artificial images that resemble the original MNIST samples.

## Objective
- Study the working principles of Generative Adversarial Networks.
- Build Generator and Discriminator neural networks.
- Train a GAN model using the MNIST dataset.
- Generate new handwritten digit images.
- Analyze Generator and Discriminator loss during training.

## Technologies Used
- Python 3
- Google Colab
- TensorFlow
- Keras
- NumPy
- Matplotlib

## Dataset
MNIST is a dataset containing 60,000 training images of handwritten digits from 0 to 9.

- Image size: 28 × 28 pixels
- Color: Grayscale
- Training samples: 60,000

## Model Architecture

### Generator
The Generator creates new images from random noise vectors.

Architecture:
- Input: 100-dimensional random vector
- Dense(256)
- Dense(512)
- Dense(1024)
- Dense(784) with Tanh activation
- Reshape to 28 × 28 × 1

### Discriminator
The Discriminator determines whether an image is real or generated.

Architecture:
- Flatten
- Dense(512)
- Dense(256)
- Dense(1) with Sigmoid activation

## Training Parameters
- Epochs: 30
- Batch Size: 256
- Latent Dimension: 100
- Learning Rate: 0.0002
- Optimizer: Adam
- Loss Function: Binary Crossentropy

## Results
The project produces:
- Original MNIST sample images.
- 16 newly generated handwritten digit images.
- Generator and Discriminator loss curves.

## Files
- `GAN_MNIST.ipynb` — Google Colab notebook containing the implementation.
- `mnist_samples.png` — Original MNIST samples.
- `generated_digits.png` — Generated digit images.
- `gan_losses.png` — Training loss graph.

## Conclusion
In this project, a Generative Adversarial Network was implemented and trained using the MNIST dataset. The Generator and Discriminator learned through an adversarial training process, allowing the model to generate new handwritten digit images.

This laboratory work demonstrates the basic principles of generative neural networks and their application in image generation.

## Author
Student project — Laboratory Work No. 11.
