
# Plant Leaf Disease Detection using CNN

A deep learning project that classifies plant leaf diseases using a Convolutional Neural Network (CNN) built from scratch using PyTorch.

The model is trained on the PlantVillage dataset and predicts one of 15 plant disease categories from an input leaf image.

## Project Overview

Plant diseases can negatively affect agricultural productivity. This project explores how deep learning and computer vision can help identify plant diseases from leaf images.

A CNN was developed and trained to classify leaf images into 15 categories.

## Dataset

- Dataset: PlantVillage
- Total Images: 20,638
- Number of Classes: 15
- Image Size: 128 × 128 pixels
- Training Set: 70%
- Validation Set: 15%
- Testing Set: 15%

## Model Architecture

The CNN was built from scratch using PyTorch.

Architecture:
- Convolutional Layer 1: 3 → 32 filters
- Convolutional Layer 2: 32 → 64 filters
- Convolutional Layer 3: 64 → 128 filters
- ReLU activation
- Max Pooling
- Fully Connected Layer: 32,768 → 256
- Output Layer: 15 classes

## Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Kaggle Notebooks

## Model Performance

| Metric | Result |
|---|---:|
| Training Accuracy | 97.89% |
| Validation Accuracy | 91.31% |
| Test Accuracy | 91.12% |
| Test Loss | 0.3820 |

The model achieved 91.12% accuracy on the held-out test dataset.

## Project Workflow

1. Dataset loading and exploration
2. Image preprocessing and normalization
3. Training, validation and testing split
4. CNN architecture development
5. Model training using GPU
6. Model evaluation
7. Confusion matrix and classification report
8. Saving the trained model
9. Single-image prediction

## Repository Structure

```text
plant-leaf-disease-detection/
│
├── README.md
├── requirements.txt
├── notebooks/
│   └── plant_disease_detection.ipynb
├── models/
│   └── plant_disease_cnn.pth
└── class_names.json
```

## Limitations

- The model recognizes only the 15 categories included in the training dataset.
- The dataset contains controlled leaf images, so performance on real-world field photographs may differ.
- Predictions should not replace professional agricultural diagnosis.

## Future Improvements

- Develop a Streamlit web application.
- Allow users to upload leaf images for predictions.
- Display confidence scores and top predictions.
- Improve generalization using data augmentation.
- Explore transfer learning with pretrained CNN architectures.

## Author

Developed as a hands-on deep learning project using PyTorch.
