# 🐶🐱 Deep Learning: Cats vs Dogs Classification

![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange)
![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

## 📌 Project Overview

This project builds a **deep learning image classification model** to distinguish between cats and dogs using convolutional neural networks (CNNs).

The goal is to demonstrate how deep learning can be applied to computer vision problems and how neural networks learn visual patterns from image data.

---

## 🎯 Objectives

- Build and train a CNN for image classification  
- Understand feature extraction using deep learning  
- Evaluate model performance on unseen data  
- Apply transfer learning for improved results  

---

## 🧠 Methodology

### 1. Data Preparation
- Loaded image dataset (cats vs dogs)
- Resized images to consistent dimensions (224x224)
- Split into training, validation, and test sets

### 2. Model Development
- Used **VGG16 (pre-trained model)** with `include_top=False`
- Froze base layers for transfer learning
- Added custom dense layers for classification

### 3. Training
- Compiled model using Binary Crossentropy
- Optimized using Adam optimizer
- Trained on labeled image dataset

### 4. Evaluation
- Measured model performance on validation/test data
- Analyzed accuracy and loss trends

---

## 📊 Results

- Model successfully learned to distinguish between cats and dogs
- Demonstrated strong performance using transfer learning
- Showed effectiveness of CNNs for image classification tasks

---

## 🛠️ Technologies Used

- Python  
- TensorFlow / Keras  
- NumPy  
- Matplotlib  

---

## 📁 Project Structure

```
├── data/
├── models/
├── notebooks/
│   └── cats-vs-dogs-cnn.ipynb
├── src/
├── README.md
├── requirements.txt
```

---

## ▶️ How to Run

### 1. Install dependencies
    pip install -r requirements.txt

### 2. Run notebook
Open the notebook in Jupyter:
    notebooks/cats-vs-dogs-cnn.ipynb

---

## 🔮 Future Improvements

- Fine-tune more layers of VGG16  
- Add data augmentation  
- Deploy as a web app  
- Improve model accuracy with hyperparameter tuning  

---

## 👤 Author

**Scott Whitfield**  
Data Analyst | Machine Learning Enthusiast  

---

## ⭐ If you like this project

Give it a ⭐ on GitHub — it helps a lot!