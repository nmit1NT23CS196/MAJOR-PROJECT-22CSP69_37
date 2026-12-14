# Intelligent Tongue Diagnosis Model

An AI-powered academic prototype for non-invasive gastrointestinal (GI) disease screening using tongue image analysis, computer vision, and deep learning. The system combines HSV-based tongue segmentation with MobileNetV2 transfer learning and a Streamlit web interface to classify tongue photographs into two categories: **Normal** and **GI Disease**.

> **Medical disclaimer:** This project is for academic and research purposes only. Predictions are not clinically validated and must not be used to diagnose, rule out, or treat any medical condition. A confidence score is a model output, not a clinical probability.

## Overview

Inspired by tongue morphology observations in Traditional Chinese Medicine (TCM), this project investigates whether visual characteristics of tongue images can be used for automated GI disease classification. Phase 1 focuses on an end-to-end binary classification prototype, from image upload and preprocessing to segmentation, inference, and visualization.

## Key Features

- **Image preprocessing:** Resizing, Gaussian denoising, RGB conversion, and pixel normalization.
- **Tongue segmentation:** HSV color-space masking, morphological operations, and contour detection.
- **Deep learning:** MobileNetV2 with ImageNet-pretrained weights and a custom binary classification head.
- **Transfer learning:** Frozen feature extractor and data augmentation for training on a small dataset.
- **Interactive web application:** Streamlit interface with JPG/PNG upload and intermediate processing previews.
- **Prediction visualization:** Class label, confidence score, and progress indicator.
- **Model evaluation:** Classification report, confusion matrix, ROC-AUC, and training/validation curves.

## System Architecture

```mermaid
flowchart TD
    A[Tongue image - JPG or PNG] --> B[Image preprocessing]
    B --> C[HSV masking and contour detection]
    C --> D[MobileNetV2 feature extraction]
    D --> E[Binary classification head]
    E --> F[Normal or GI Disease]
    F --> G[Streamlit prediction display]
```

### Image Processing Pipeline

1. Load the input image using OpenCV.
2. Resize to 224 × 224 pixels.
3. Apply Gaussian blur with a 5 × 5 kernel.
4. Convert BGR to RGB and normalize pixel values.
5. Convert to HSV for red/pink region masking (OpenCV hue bands 0–25 and 160–180).
6. Apply morphological closing and opening to refine the mask.
7. Identify the largest contour, crop with 10% padding, and mask the background.
8. Resize the segmented region to 224 × 224 for inference.

## Model Architecture

| Layer | Configuration |
| --- | --- |
| Input | 224 × 224 × 3 |
| Feature extractor | MobileNetV2, ImageNet weights, frozen |
| Pooling | GlobalAveragePooling2D |
| Classification head | Dense (128), Batch Normalization, ReLU |
| Regularization | Dropout (0.3) |
| Output | Dense (1), Sigmoid |

### Training Configuration

| Parameter | Value |
| --- | --- |
| Optimizer | Adam |
| Learning rate | 0.0001 |
| Loss function | Binary Cross-Entropy |
| Batch size | 16 |
| Epochs | Up to 30 with early stopping |
| Train/validation split | 80:20 |
| Callbacks | EarlyStopping, ReduceLROnPlateau, ModelCheckpoint |

Data augmentation includes horizontal flipping, rotation (±15°), zoom (±10%), brightness variation (±20%), and shifts (±10%).

## Dataset

The Phase 1 design specifies a Kaggle tongue disease classification dataset.

- **Classes:** Normal and GI Disease
- **Target minimum:** 200 images, 100 per class
- **Formats:** JPG and PNG
- **Split:** 80% training, 20% validation

The exact Kaggle dataset URL, dataset license, labeling procedure, and final sample count have not been specified. Verify that labels are appropriate for GI disease classification and that the dataset is permitted for the intended use before training.

## Technology Stack

| Category | Technologies |
| --- | --- |
| Programming language | Python 3.10+ |
| Deep learning | TensorFlow 2.13, Keras, MobileNetV2 |
| Computer vision | OpenCV 4.8, Pillow 10 |
| Data processing | NumPy, Pandas |
| Machine learning evaluation | Scikit-learn |
| Web interface | Streamlit 1.27 |
| Visualization | Matplotlib, Seaborn |

## Getting Started

The commands below are a suggested setup for the Phase 1 implementation. Repository-specific entry points, dependency files, and model checkpoint paths should be confirmed against the actual source code.

### 1. Set up a virtual environment

Python 3.10 is recommended for compatibility with the listed TensorFlow version.

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.\\.venv\\Scripts\\Activate.ps1
```

Linux/macOS:

```bash
source .venv/bin/activate
```

### 2. Install dependencies

If the repository includes a `requirements.txt` file:

```bash
pip install -r requirements.txt
```

Otherwise, install the documented core libraries:

```bash
pip install tensorflow==2.13.0 opencv-python==4.8.0.76 Pillow==10.0.0 streamlit==1.27.0 numpy pandas scikit-learn matplotlib seaborn
```

### 3. Prepare the dataset and model

Obtain the appropriate labeled tongue image dataset, configure the data paths in the training implementation, train the model, and save its checkpoint. The web app must be configured to load that checkpoint before inference.

### 4. Launch the Streamlit interface

For an implementation whose entry point is named `app.py`, run:

```bash
streamlit run app.py
```

Open `http://localhost:8501` in a browser. Upload a JPG/PNG tongue image to view the original, preprocessed, and segmented images alongside the predicted class and model confidence.

## Evaluation

The Phase 1 presentation specifies the following **target benchmarks**, not verified experimental results:

| Metric | Target benchmark |
| --- | ---: |
| Accuracy | 83.6% |
| Precision | 85.2% |
| Recall | 81.4% |
| F1-score | 83.2% |

Planned evaluation artifacts in `evaluation/`:

- Per-class classification report
- Normalized confusion matrix
- ROC curve and AUC score
- Metrics comparison chart
- Training and validation accuracy/loss curves

Actual performance depends on the dataset and experimental methodology. Independent clinical validation is required before any real-world medical use.

## Limitations

- Phase 1 supports binary classification only.
- HSV-based segmentation can be sensitive to lighting, camera settings, and variations in tongue appearance.
- Small datasets can limit generalization.
- The model's confidence score is not necessarily calibrated.
- Tongue appearance alone cannot establish the presence or absence of gastrointestinal disease.

## Future Enhancements

- Multi-class classification for conditions such as gastritis, H. pylori infection, GERD, and ulcers.
- U-Net-based tongue segmentation.
- Grad-CAM heatmaps for model interpretability.
- Larger, clinically labeled datasets through clinical partnerships.
- React Native mobile application.

## Project Team

| Contributor |
| --- |
| Ravina Kamble |
| Riya Agarwal |
| Agastya Bansal |
| Abhinav Gupta |

**Project Guide:** Dr. Jayashree  
**Department:** Computer Science & Engineering  
**University:** Visvesvaraya Technological University (VTU)  
**Academic Year:** 2025–26  
**Project:** Major Project — Phase 1
