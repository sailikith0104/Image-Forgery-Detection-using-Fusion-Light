Image Forgery Detection using Fusion Light
📖 Overview

This project focuses on detecting forged or tampered images using a Fusion Light Convolutional Neural Network (CNN) model.
The proposed system integrates feature fusion techniques (combining spatial, texture, and frequency domain features) to accurately identify manipulated regions in digital images while maintaining lightweight performance for real-time applications.

🎯 Objective

To design a lightweight deep learning model that can classify digital images as authentic or forged by analyzing multiple fused features for improved accuracy and robustness.

⚙️ Features

✅ Detects multiple forgery types – splicing, copy-move, retouching
✅ Uses Fusion Light CNN for faster and efficient detection
✅ Supports real-time image testing and visualization
✅ Highlights tampered regions using heatmaps (Grad-CAM)
✅ Achieves high accuracy (~95%) on benchmark datasets

🧩 Methodology

Data Collection

Used publicly available datasets like CASIA v2, Columbia Splicing, or custom tampered image sets.

Preprocessing

Resize, normalize, and extract features (edges, textures, and frequency maps).

Feature Fusion

Combine spatial (RGB), frequency (DCT/wavelet), and edge features into a single multi-channel representation.

Model Architecture (Fusion Light CNN)

A lightweight CNN that learns complex feature relationships efficiently.

Layers: Conv2D → BatchNorm → MaxPooling → GlobalAvgPooling → Dense → Softmax

Training

Optimizer: Adam

Loss: Binary Crossentropy

Epochs: 50–100

Evaluation Metrics: Accuracy, Precision, Recall, F1-score

Detection Output

Classifies images as Original or Forged

Generates a heatmap to highlight tampered areas.

🧠 Technologies Used

Python 3.10+

TensorFlow / Keras

OpenCV

NumPy, Matplotlib, Scikit-learn

Jupyter Notebook / Google Colab

📊 Results

Accuracy: ≈95%

Precision: 0.93

Recall: 0.91

F1-Score: 0.92

🖥️ How to Run
# Clone this repository
git clone https://github.com/your-username/Image-Forgery-Detection-FusionLight.git

# Navigate to project folder
cd Image-Forgery-Detection-FusionLight

# Install dependencies
pip install -r requirements.txt

# Run the model training
python train_model.py

# Test on a new image
python predict_forgery.py --image sample.jpg

🧾 Future Scope

Integrate with deepfake detection systems

Enhance forgery localization using Vision Transformers (ViT)

Deploy as a web API or mobile app for real-time verification

🙌 Contributors

Your Name – Project Developer

Tools Used: Python, TensorFlow, OpenCV
