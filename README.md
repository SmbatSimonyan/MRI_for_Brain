# 🧠 MRI Brain Tumor Detection

A deep learning computer vision project that detects and classifies brain tumors from MRI images using Convolutional Neural Networks (CNNs) built with TensorFlow and Keras.

The project demonstrates an end-to-end medical image classification pipeline, including data preprocessing, model training, evaluation, and prediction on unseen MRI scans.

---

## 📌 Project Overview

Brain tumors are among the most serious neurological disorders, and early diagnosis plays a crucial role in improving patient outcomes. Magnetic Resonance Imaging (MRI) is one of the primary imaging techniques used for brain tumor detection.

This project leverages Deep Learning and Computer Vision to automatically analyze MRI images and classify them into their respective categories, providing a fast and reliable computer-aided diagnostic approach.

> **Disclaimer:** This project is intended for educational and research purposes only. It is **not** designed for clinical or medical diagnosis.

---

## 🚀 Features

- MRI image preprocessing
- Image normalization and resizing
- Data augmentation
- CNN-based image classification
- TensorFlow/Keras implementation
- Training and validation pipeline
- Performance evaluation
- Prediction on unseen MRI images
- Visualization of training history
- Jupyter Notebook implementation

---

## 🧠 Model Architecture

The project utilizes a Convolutional Neural Network (CNN) consisting of:

- Convolution Layers
- ReLU Activation
- MaxPooling Layers
- Batch Normalization
- Dropout Layers
- Dense Layers
- Softmax Output Layer

The architecture automatically learns discriminative features from MRI scans for accurate classification.

---

## 📂 Dataset

This project uses the **MRI for Brain Tumor with Bounding Boxes** dataset from Kaggle.

Dataset Link:

https://www.kaggle.com/datasets/ahmedsorour1/mri-for-brain-tumor-with-bounding-boxes

The dataset contains MRI brain images organized into different tumor categories and includes bounding box annotations for tumor localization.

Typical structure:

```
dataset/
│
├── train/
├── validation/
└── test/
```

---

## 🛠 Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- OpenCV
- Matplotlib
- Scikit-learn
- Pillow
- Jupyter Notebook

---

## 📁 Project Structure

```
MRI_for_Brain/
│
├── MRI.ipynb
├── dataset/
│   ├── train/
│   ├── validation/
│   └── test/
│
├── models/
├── images/
├── requirements.txt
├── .gitignore
└── README.md
```

---

## ⚙ Installation

Clone the repository

```bash
git clone https://github.com/SmbatSimonyan/MRI_for_Brain.git
```

Navigate to the project

```bash
cd MRI_for_Brain
```

Install dependencies

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

Open

```
MRI.ipynb
```

---

## ▶️ Usage

Run the notebook sequentially to:

1. Load the MRI dataset
2. Preprocess images
3. Train the CNN model
4. Evaluate model performance
5. Predict brain tumor classes on new MRI images

---

## 📊 Model Evaluation

The trained model is evaluated using metrics such as:

- Training Accuracy
- Validation Accuracy
- Training Loss
- Validation Loss
- Classification Report
- Confusion Matrix (if implemented)

---

## 📈 Future Improvements

- Transfer Learning (EfficientNetB0, ResNet50, DenseNet121)
- Brain tumor segmentation using U-Net
- Bounding box prediction using Object Detection models (YOLOv8, Faster R-CNN)
- Grad-CAM visualization for explainable AI
- Flask/FastAPI deployment
- TensorFlow Lite support for mobile devices
- Web application for MRI upload and prediction

---

## 💻 Requirements

- Python 3.10+
- TensorFlow
- Keras
- NumPy
- Pandas
- OpenCV
- Matplotlib
- Scikit-learn
- Pillow
- Jupyter Notebook

---

## 🤝 Contributing

Contributions are welcome.

Feel free to fork this repository and submit a Pull Request for improvements or additional features.

---

## 👨‍💻 Author

**Smbat Simonyan**

GitHub:
https://github.com/SmbatSimonyan

---

## 📚 Dataset Credits

Ahmed Sorour

MRI for Brain Tumor with Bounding Boxes

https://www.kaggle.com/datasets/ahmedsorour1/mri-for-brain-tumor-with-bounding-boxes

---

## ⭐ Support

If you found this project helpful, please consider giving it a ⭐ on GitHub.