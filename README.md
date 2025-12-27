# MultiClass-Classification-of-Wafer-using-Resnet-50
🧠 MultiClass Classification of Wafer Mask using ResNet-50

This repository contains a deep learning–based multiclass image classification project for wafer mask patterns, implemented using ResNet-50.
The complete workflow — from data loading to model training and evaluation — was developed and executed entirely in Google Colab.

📌 Project Overview

Wafer defect and pattern classification is a critical task in semiconductor manufacturing for quality control and yield improvement.
This project aims to classify wafer mask images into multiple categories using a pretrained ResNet-50 CNN model, leveraging transfer learning for better accuracy and faster convergence.

🧩 Key Features

Multiclass wafer mask classification

Transfer learning using ResNet-50

Image preprocessing and augmentation

Model training, validation, and testing

Performance evaluation using accuracy and loss

Implemented fully in Google Colab

🛠️ Tech Stack & Tools

Python

TensorFlow / Keras

ResNet-50 (Pretrained CNN)

NumPy

Matplotlib

Google Colab

📂 Project Structure
MultiClass-Classification-of-Wafer-mask-using-Resnet-50/
│
├── resnet-50.ipynb        # Complete Google Colab notebook
├── README.md             # Project documentation


⚠️ Note:
All code (data loading, preprocessing, training, evaluation) is contained inside a single Google Colab notebook.

📊 Dataset

The dataset consists of wafer mask images categorized into multiple defect/pattern classes.

Images are preprocessed and resized to match ResNet-50 input requirements (224×224).

Data augmentation techniques are applied to improve generalization.

(The dataset is assumed to be available within the Colab environment or mounted via Google Drive.)

⚙️ Model Architecture

Base Model: ResNet-50 (pretrained on ImageNet)

Approach: Transfer Learning

Custom Layers Added:

Global Average Pooling

Fully Connected (Dense) layers

Softmax output layer for multiclass classification


📈 Results & Evaluation

Model performance is evaluated using:

Training accuracy

Validation accuracy

Training loss

Validation loss

Graphs are plotted to visualize learning trends

Results demonstrate the effectiveness of ResNet-50 for wafer mask classification

🧪 Possible Improvements

Hyperparameter tuning

Trying alternative CNN architectures (EfficientNet, DenseNet)

Handling class imbalance

Adding confusion matrix and per-class metrics

Deploying the model using Streamlit or FastAPI

📚 Learning Outcomes

Understanding of transfer learning

Hands-on experience with ResNet-50

Image preprocessing for CNNs

Multiclass classification workflow

