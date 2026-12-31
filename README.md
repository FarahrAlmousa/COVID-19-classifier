# COVID-19 CT Scan Classifier

## Project Overview

This project uses Deep Learning and Computer Vision to classify CT scan images into three categories:

- **NiCT:** Non-informative CT scans.
- **nCT:** Normal CT scans.
- **pCT:** COVID-19 positive CT scans.

The project uses **MobileNetV3-Large**, a pretrained convolutional neural network, with a customized classification layer to perform image classification.

The model was developed and trained using PyTorch in a Kaggle Notebook.

## Dataset

The dataset contains **19,685 CT scan images** distributed across three classes:

| Class | Number of Images |
|---|---:|
| NiCT | 5,705 |
| nCT | 9,979 |
| pCT | 4,001 |
| **Total** | **19,685** |

The dataset is organized into three folders, with each folder representing one class.

*Note: The dataset images are not included in this repository.*

## Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Scikit-learn
- PIL (Pillow)
- Kaggle

## Model Architecture

The project uses **MobileNetV3-Large** with ImageNet pretrained weights when available.

The original classification layer is replaced with a custom classifier consisting of:

- Input layer: 960 features
- Hidden layer: 1280 neurons
- ReLU activation
- Dropout: 0.2
- Output layer: 3 classes
- LogSoftmax activation

## Data Preprocessing

The CT scan images undergo the following preprocessing steps:

1. Resize images to 224 × 224 pixels.
2. Convert images into PyTorch tensors.
3. Normalize images using ImageNet mean and standard deviation.
4. Split the dataset into training, validation, and testing sets.

## Dataset Split

| Split | Number of Images |
|---|---:|
| Training | 13,778 |
| Validation | 2,951 |
| Testing | 2,956 |

## Training Configuration

- Model: MobileNetV3-Large
- Optimizer: AdamW
- Learning Rate: 0.0001
- Weight Decay: 0.0001
- Batch Size: 16
- Epochs: 25
- Loss Function: NLLLoss
- Input Image Size: 224 × 224

## Evaluation Results

The initial evaluation produced the following results:

| Dataset | Accuracy | Loss |
|---|---:|---:|
| Training | 99.92% | 0.0021 |
| Validation | 99.09% | 0.0318 |
| Testing | 99.49% | 0.0145 |

These are preliminary results. Further evaluation, including confusion matrix analysis and checks for duplicate-image and patient-level data leakage, is important before drawing conclusions about model generalization.

## Project Features

- CT scan image preprocessing.
- Deep learning model training.
- Three-class image classification.
- Single-image prediction.
- Prediction probability visualization.
- Model evaluation and performance analysis.
- Model checkpoint saving and loading.

## Repository Structure

```text
COVID-19-CT-Scan-Classifier/
│
├── COVID-19-CT-Scan-Classifier.ipynb
├── README.md
│
└── results/
    ├── confusion_matrix.png
    └── prediction_example.png
```

## How to Run

1. Open the notebook in Kaggle.
2. Add the required CT scan dataset.
3. Enable GPU acceleration if available.
4. Run the notebook cells in order.
5. Train the model and evaluate its performance.
6. Test predictions using individual CT scan images.

## Limitations

This project is developed for educational and research purposes. It is not a clinically validated diagnostic system and should not be used to diagnose COVID-19 or make medical decisions.

## Author

**Farah Almousa**

Computer Science Student

Balqa Applied University – Al-Huson College

---

*This project was developed as a Deep Learning and Computer Vision project using Python and PyTorch.*
