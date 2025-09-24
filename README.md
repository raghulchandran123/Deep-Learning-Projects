# Deep Learning Projects

This repository contains a collection of deep learning projects demonstrating skills in computer vision, natural language processing, and audio processing.

## Projects

### 1. Multi-Lingual Sentiment Analysis with Llama 3.1

*   **Notebook:** `21f2001093-nppe1 (7).ipynb`
*   **Description:** This project fine-tunes the Llama 3.1 8B-Instruct model for multi-lingual sentiment analysis. The goal is to classify text as "Positive" or "Negative".
*   **Technologies Used:**
    *   PyTorch
    *   Hugging Face `transformers`
    *   PEFT (Parameter-Efficient Fine-Tuning) with LoRA
    *   BitsAndBytes for 4-bit quantization

### 2. Deepfake Audio Detection

*   **Notebook:** `21f2001093-nppe2.ipynb`
*   **Description:** This project tackles the problem of deepfake audio detection. It uses a pre-trained Wav2Vec2 model to extract features from audio files and then trains a neural network to classify the audio as either real or synthetically generated (Text-to-Speech).
*   **Technologies Used:**
    *   PyTorch
    *   Hugging Face `transformers` and `datasets`
    *   Librosa for audio processing
    *   Scikit-learn

### 3. Low-Light Image Enhancement

*   **Notebook:** `21f2001-nppe3 (1).ipynb`
*   **Description:** This project focuses on enhancing low-light images. It uses a U-Net-like model with a ResNet-50 backbone to improve the brightness and quality of the input images.
*   **Technologies Used:**
    *   PyTorch
    *   TorchVision
    *   OpenCV
    *   Timm

## How to Use

Each project is contained within its own Jupyter Notebook. To run them, you will need to have the specified libraries installed. The notebooks are set up to download data from Kaggle, so you may need to adjust the data paths if you are running them locally.
