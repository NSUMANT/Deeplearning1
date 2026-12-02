# Image Denoising with a Denoising Autoencoder

**Course:** Deep Learning Laboratory (23DS5PCDLG) · Lab 8

## Aim

To train a fully-connected autoencoder that removes Gaussian noise from handwritten digit images. Noisy images are given as input and the original clean images are used as the target, so no class labels are needed (self-supervised learning).

## Dataset

**MNIST** (loaded via `tensorflow.keras.datasets`): 60,000 training and 10,000 test grayscale images of handwritten digits, each 28×28 pixels. Images are flattened to 784-dimensional vectors and scaled to [0, 1]. Gaussian noise (`noise_factor = 0.2`) is added and the result is clipped back to [0, 1].

## Model

A symmetric "hourglass" network built with Keras `Sequential`:

784 → 500 → 300 → **100** (bottleneck) → 300 → 500 → 784

- ReLU activations in the hidden layers, sigmoid at the output
- Loss: Mean Squared Error; optimiser: Adam
- Total parameters: 1,146,484
- Training: 2 epochs, batch size 200

## Results

| Epoch | Train loss (MSE) | Validation loss (MSE) |
|-------|------------------|-----------------------|
| 1     | 0.0416           | 0.0206                |
| 2     | 0.0164           | 0.0135                |

Even after only 2 epochs, the validation loss drops to about 0.0135, and the denoised test digits are clearly cleaner than the noisy inputs. The reconstructions are slightly blurry, which is expected because MSE loss favours smooth averages of pixel values. Training for more epochs would likely improve the results further.

> Note: Despite the original file name mentioning "VAE", this is a standard denoising autoencoder, not a variational autoencoder.
