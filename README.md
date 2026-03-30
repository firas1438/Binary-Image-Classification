## Binary Classification with Transfer Learning

This notebook demonstrates **binary classification** of images using **pre-trained CNNs** (VGG16, ResNet50, InceptionV3) for feature extraction and traditional classifiers (SVM, Decision Tree, XGBoost) for classification.

## Datasets

- **MNIST**: Handwritten digits (subset of 1000 training images and 200 test images)  
- **CIFAR-10**: Small color images (subset of 1000 training images and 200 test images)  

The task is to classify **even vs. odd digits/classes**.

## Workflow

1. Load and preprocess the dataset  
2. Resize images to 224×224 and apply model-specific preprocessing  
3. Extract features using pre-trained CNNs (without the top layers)  
4. Train classifiers on the extracted features  
5. Evaluate using accuracy, precision, recall, F1-score, and confusion matrices  
6. Compare the performance of all CNN + classifier combinations  

## Requirements

- Python 3.11
- TensorFlow / Keras  
- scikit-learn  
- XGBoost  
- OpenCV  
- matplotlib, seaborn, pandas, numpy  

## Usage

1. Clone the repository  
2. Open the notebook in Jupyter or VSCode  
3. Run all cells to reproduce results for MNIST and CIFAR-10  
