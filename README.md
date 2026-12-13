# DeepFER – Facial Emotion Recognition Using CNN and EfficientNet-B0

## 📌 Project Overview

DeepFER is a Deep Learning-based Facial Emotion Recognition system that identifies human emotions from facial images. The project uses Convolutional Neural Networks (CNN) and Transfer Learning with EfficientNet-B0 to classify facial expressions into seven emotion categories.

The objective is to develop an image classification model capable of recognizing different human emotions from facial features.

## 🎯 Objectives

- Develop a custom CNN model for facial emotion classification.
- Apply Transfer Learning using EfficientNet-B0.
- Improve model performance through fine-tuning.
- Evaluate models using classification metrics.
- Build an interactive application for image-based emotion prediction.

## 😊 Emotion Categories

The model classifies facial expressions into seven categories:

1. Angry
2. Disgust
3. Fear
4. Happy
5. Neutral
6. Sad
7. Surprise

## 🛠️ Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- OpenCV
- Gradio
- Google Colab

## 🧠 Models Implemented

### 1. Custom CNN

Developed a CNN architecture from scratch using:

- Convolutional layers
- Batch Normalization
- Max Pooling
- Dropout
- Flatten
- Dense layers
- Softmax output layer

The model learns facial features directly from the training images.

### 2. EfficientNet-B0 – Transfer Learning

Implemented EfficientNet-B0 using pretrained ImageNet weights.

The training process was divided into two stages:

**Stage 1 – Feature Extraction**
- Froze the pretrained EfficientNet-B0 layers.
- Added a custom classification head.
- Trained the classification head for seven emotion categories.

**Stage 2 – Fine-Tuning**
- Unfroze the last 40 layers of the pretrained model.
- Kept the earlier layers frozen.
- Continued training with a lower learning rate to adapt the model to facial emotion recognition.

## ⚙️ Project Workflow

1. Dataset collection and exploration.
2. Image preprocessing and resizing.
3. Data augmentation.
4. Dataset preparation using TensorFlow.
5. Custom CNN model development.
6. EfficientNet-B0 implementation.
7. Transfer learning and fine-tuning.
8. Model evaluation and comparison.
9. Emotion prediction using input images.
10. Interactive application development using Gradio.

## 📊 Model Evaluation

Both models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Classification Report

The models were compared to understand their classification performance across all seven emotion categories.

## 🚀 Application

The project includes an interactive image prediction workflow using Gradio.

Users can upload a facial image and receive the model's predicted emotion.

## 🔍 Key Learning Outcomes

- Understanding CNN architecture and image classification.
- Working with TensorFlow and Keras.
- Applying data augmentation to improve model generalization.
- Understanding Transfer Learning and Fine-Tuning.
- Implementing pretrained EfficientNet architectures.
- Evaluating multiclass classification models.
- Developing an interactive image prediction application.

## 🔮 Future Improvements

- Improve recognition of challenging and underrepresented emotions.
- Experiment with additional pretrained architectures.
- Improve generalization across different lighting conditions and facial poses.
- Explore real-time facial emotion recognition using a webcam.


