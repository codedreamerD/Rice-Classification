# Rice Image Classification

## Project Overview
This project implements a deep learning model for classifying rice varieties using Convolutional Neural Networks (CNN).

## Dataset
- **Source**: Kaggle Rice Image Dataset
- **Classes**: 5 rice varieties (Arborio, Basmati, Ipsala, Jasmine, Karacadag)
- **Total Images**: 75,000 images (15,000 per class)
- **Image Size**: 128x128x3

## Model Architecture
- **Type**: Custom CNN
- **Layers**: 8 Convolutional + 3 Dense layers
- **Parameters**: 422,853
- **Input Shape**: (128, 128, 3)
- **Output Classes**: 5

## Performance
- **Training Accuracy**: 97.44%
- **Validation Accuracy**: 95.67%
- **Test Accuracy**: 95.04%

## Model Formats
- **SavedModel**: For server deployment
- **TF-Lite**: For mobile applications  
- **TensorFlow.js**: For web applications