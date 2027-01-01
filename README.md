# SRCNN: Image Super-Resolution


## 1. Project Overview

This project implements a Super-Resolution Convolutional Neural Network (SRCNN) for single-image super-resolution.

The main objective is to reconstruct high-resolution images from low-resolution inputs using a deep convolutional neural network.

The project includes:

- Implementation of the baseline SRCNN architecture.
- Training and evaluation on standard image super-resolution datasets.
- An ablation study investigating the effects of architectural modifications.
- Quantitative evaluation using PSNR and SSIM.
- A Gradio-based web interface for image super-resolution and visual comparison.

The upscaling factor used in this project is ×3.

## 2. Model Architecture

The baseline model follows the three-layer SRCNN architecture.

| Layer | Kernel Size | Input Channels | Output Channels |
|---|---:|---:|---:|
| Conv1 | 9×9 | 1 | 64 |
| Conv2 | 5×5 | 64 | 32 |
| Conv3 | 5×5 | 32 | 1 |

The network operates on the luminance (Y) channel of images.

The architecture consists of three main stages:

1. **Patch Extraction:** Extracts feature representations from the input image.
2. **Non-linear Mapping:** Maps the extracted features into a higher-dimensional representation.
3. **Reconstruction:** Reconstructs the high-resolution image.

## 3. Datasets

Two datasets are used in this project.

| Dataset | Purpose | File |
|---|---|---|
| 91-image | Training | `91-image_x3.h5` |
| Set5 | Testing | `Set5_x3.h5` |

### 3.1. Training Dataset: 91-image

The 91-image dataset is used to train the SRCNN model.

The preprocessed HDF5 file contains 21,884 low-resolution and high-resolution image patch pairs.

Each image patch has a spatial size of 33×33 pixels.

Download:

[91-image_x3.h5](https://www.dropbox.com/s/curldmdf11iqakd/91-image_x3.h5?dl=1)

### 3.2. Testing Dataset: Set5

The Set5 benchmark dataset is used to evaluate the trained model.

It contains five standard benchmark images and their corresponding low-resolution and high-resolution versions.

Download:

[Set5_x3.h5](https://www.dropbox.com/s/58ywjac4te3kbqq/Set5_x3.h5?dl=1)

### 3.3. Dataset Preparation

Download both HDF5 files and place them in the `data/` directory.

The expected directory structure is:

```text
data/
├── 91-image_x3.h5
└── Set5_x3.h5
```

Both datasets are prepared for a ×3 super-resolution scale factor.

## 4. Environment Setup

The project is implemented using Python and PyTorch.

### Requirements

- Python 3.10 or later
- PyTorch
- NumPy
- h5py
- Pillow
- Matplotlib
- scikit-image
- tqdm
- Gradio

### Installation

Clone the repository:

```bash
git clone [GITHUB_REPOSITORY_URL]
cd [PROJECT_DIRECTORY]
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

For GPU acceleration, install the PyTorch version compatible with the available CUDA environment.

## 5. Training Configuration

The baseline SRCNN model uses the following training configuration:

| Parameter | Value |
|---|---|
| Framework | PyTorch |
| Upscaling Factor | ×3 |
| Number of Epochs | 30 |
| Batch Size | 16 |
| Optimizer | Adam |
| Learning Rate | 0.0001 |
| Loss Function | Mean Squared Error (MSE) |
| Training Dataset | 91-image |
| Testing Dataset | Set5 |
| Hardware | Single GPU |

## 6. Ablation Study

An ablation study is conducted to investigate the impact of architectural modifications on SRCNN performance.

The experiments examine the effects of:

- Different convolution kernel sizes.
- Different numbers of feature channels.
- Modified convolutional layer configurations.

The baseline architecture is used as the reference model.

The experimental variants are trained and evaluated under the same experimental conditions to ensure a fair comparison.

Performance is assessed using PSNR and SSIM.

Detailed experimental results are reported in the project report.

## 7. Evaluation Metrics

The models are evaluated using two commonly used image quality metrics.

### PSNR (Peak Signal-to-Noise Ratio)

PSNR measures the reconstruction error between the generated high-resolution image and the ground-truth image. Higher PSNR values indicate better reconstruction quality.

### SSIM (Structural Similarity Index)

SSIM measures structural similarity between the reconstructed image and the ground-truth image. Values closer to 1 indicate greater structural similarity.

## 8. Running the Experiments

After installing the dependencies and preparing the datasets, run the main experiment using:

```bash
python main.py
```

The main execution script is intended to perform the following steps:

1. Load the training and testing datasets.
2. Initialize the SRCNN model.
3. Train the model using the specified configuration.
4. Evaluate the trained model on Set5.
5. Calculate PSNR and SSIM.
6. Save the trained model weights and evaluation results.

**Note:** The final execution script must be included in the repository and configured to run the complete experiment using this command.

## 9. Web Interface

The project includes a web interface developed using Gradio.

The interface allows users to interact with the trained SRCNN model.

Main functionalities include:

- Uploading low-resolution images.
- Generating ×3 super-resolution outputs.
- Visualizing input and reconstructed images.
- Comparing bicubic interpolation and SRCNN reconstruction results.

The complete web interface source code is included in this repository and in the submitted ZIP archive.

## 10. Pre-existing Code and Model Weights

The SRCNN architecture is based on the following research paper:

Dong, C., Loy, C. C., He, K., and Tang, X. (2016).

"Image Super-Resolution Using Deep Convolutional Networks."

IEEE Transactions on Pattern Analysis and Machine Intelligence.

Paper: https://arxiv.org/abs/1501.00092

The model implementation and experimental modifications are developed using PyTorch.

No pretrained SRCNN model weights are used in the experiments. The model weights are obtained through training conducted as part of this project.

The HDF5 datasets are externally obtained preprocessed resources. Their download sources are provided in Section 3.

## 11. Project Structure

The project is organized into the following components:

```text
SRCNN/
│
├── README.md
├── requirements.txt
│
├── data/
│   ├── 91-image_x3.h5
│   └── Set5_x3.h5
│
├── models/
│   └── srcnn.py
│
├── checkpoints/
│
├── results/
│   ├── baseline/
│   └── ablation/
│
├── web/
│   └── app.py
│
└── main.py
```

The directory structure is illustrative and should be adjusted to match the final repository.

## 12. References

1. Dong, C., Loy, C. C., He, K., and Tang, X. (2016). "Image Super-Resolution Using Deep Convolutional Networks." IEEE Transactions on Pattern Analysis and Machine Intelligence.

   https://arxiv.org/abs/1501.00092


This project was developed as part of an academic deep learning assignment.
