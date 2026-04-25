# Fake-News-Detection-System-using-DistilBERT
Fake News Detection using DistilBERT - 99.75% accuracy. Real-time fake news detection with web interface and API. Fine-tuned on 44k+ news articles.
# 🚨 Fake News Detection System using DistilBERT

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/GajapriyaGowtham/Fake-News-Detection-System-using-DistilBERT/blob/main/Fake_news_detector_.ipynb)
[![Made with Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Hugging Face](https://img.shields.io/badge/🤗-Transformers-yellow.svg)](https://huggingface.co/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 📌 About The Project

This project implements a **Real-time Fake News Detection System** using **DistilBERT** - a lightweight and efficient version of BERT that maintains ~95% of its accuracy while being significantly faster and computationally efficient.

The model is fine-tuned on a dataset of 44,898 news articles (23,481 fake + 21,417 real) and achieves an impressive **99.75% accuracy** on test data.

### 🎯 Key Highlights

| Feature | Description |
|---------|-------------|
| ✅ **99.75% Accuracy** | High precision fake news detection |
| ⚡ **Fast & Lightweight** | DistilBERT for quick inference |
| 🌐 **Web Interface** | User-friendly UI for instant testing |
| 🚀 **API Ready** | REST API with FastAPI |
| 📊 **Confidence Scores** | Detailed probability breakdown |
| 🎓 **Educational** | Perfect for learning NLP & Transformers |

## 📊 Model Performance

After training on balanced dataset (1000 fake + 1000 real articles):

| Metric | Score |
|--------|-------|
| Accuracy | **99.75%** |
| Precision | **99.75%** |
| Recall | **99.75%** |
| F1-Score | **99.75%** |

### Confusion Matrix
Predicted
FAKE REAL
Actual FAKE 199 1
Actual REAL 0 200


## 🚀 Quick Start

### Run in Google Colab (Recommended)

1. Click the **"Open In Colab"** badge at the top
2. Go to `Runtime` → `Change runtime type` → Select **GPU (T4)**
3. Run all cells sequentially
4. The web interface will open automatically
5. Start detecting fake news!

> **Note**: Make sure to add your Kaggle API credentials when prompted (cells 3-4)

## 📁 Dataset

The notebook automatically downloads the **Fake and Real News Dataset** from Kaggle:

| Category | Number of Articles |
|----------|-------------------|
| Fake News | 23,481 |
| Real News | 21,417 |
| **Total** | **44,898** |

*Training uses a balanced subset of 2000 samples for faster fine-tuning*

## 🛠️ Technical Stack

### Model Architecture
| Component | Specification |
|-----------|---------------|
| Base Model | `distilbert-base-uncased` |
| Framework | PyTorch + Hugging Face Transformers |
| Classification | 2-class sequence classification |
| Max Sequence Length | 256 tokens |
| Mixed Precision | FP16 (for faster training) |

### Training Configuration
| Parameter | Value |
|-----------|-------|
| Epochs | 3 |
| Learning Rate | 2e-5 |
| Batch Size (Train) | 16 |
| Batch Size (Eval) | 64 |
| Warmup Steps | 100 |
| Weight Decay | 0.01 |
| Optimizer | AdamW |

## 📝 Notebook Sections

The notebook is organized into clear, executable sections:

| # | Section | Description |
|---|---------|-------------|
| 1 | **Installation** | Installs all required packages |
| 2 | **Imports** | Loads necessary libraries |
| 3 | **Data Loading** | Downloads dataset from Kaggle |
| 4 | **Preprocessing** | Cleans and prepares text data |
| 5 | **Train-Test Split** | 80/20 split with stratification |
| 6 | **Dataset Creation** | Converts to Hugging Face format |
| 7 | **Model Loading** | Loads DistilBERT with classification head |
| 8 | **Tokenization** | Converts text to model inputs |
| 9 | **Metrics Definition** | Accuracy, precision, recall, F1 |
| 10 | **Training** | Fine-tunes the DistilBERT model |
| 11 | **Evaluation** | Calculates performance metrics |
| 12 | **Confusion Matrix** | Visualizes predictions |
| 13 | **Testing** | Predicts on new articles |
| 14 | **Save Model** | Exports to Google Drive |
| 15 | **API Setup** | Creates FastAPI backend |
| 16 | **Web Interface** | Launches interactive UI |
| 17 | **Ngrok Tunnel** | Creates public URL |

## 🌐 Web Interface Features

Once the web interface is running, you can:

| Feature | Description |
|---------|-------------|
| 📰 **Headline** | Optional headline field |
| 📝 **News Text** | Main article content (required) |
| 🔗 **Source** | Optional source attribution |
| 🚀 **Analyze Button** | Triggers prediction |
| 📊 **Results** | Shows verdict with confidence |
| 📈 **Probability Bars** | Visual confidence display |
| 🧪 **Example Buttons** | Quick test with samples |

### Sample Predictions

| Article Type | Example | Prediction | Confidence |
|--------------|---------|-----------|------------|
| Real News | "The Federal Reserve announced interest rates will remain unchanged..." | ✅ REAL | 92.83% |
| Fake News | "BREAKING: Scientists discover proof of aliens on Mars!" | ⚠️ FAKE | 94.08% |
| Real News | "President signs new infrastructure bill into law..." | ✅ REAL | 93.20% |
| Fake News | "SHOCKING: This one weird trick removes belly fat!" | ⚠️ FAKE | 99.31% |

## 🔧 API Endpoints (Created by Notebook)

When you run the notebook, it automatically creates:

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/` | GET | Health check |
| `/predict` | POST | Fake news detection |
| `/docs` | GET | Interactive API docs (Swagger) |

### Example API Call
```python
import requests

response = requests.post(
    "https://your-ngrok-url.ngrok-free.app/predict",
    json={"text": "Your news article here"}
)

print(response.json())
# Output: {'prediction': 'REAL', 'confidence': 0.9331, ...}


📦 Requirements
The notebook automatically installs these packages:

torch
transformers
datasets
pandas
numpy
scikit-learn
fastapi
uvicorn
pyngrok
matplotlib
seaborn
kaggle
accelerate
nest-asyncio

##🎯 Learning Outcomes
By exploring this notebook, you'll learn:

✅ How to fine-tune DistilBERT for text classification

✅ Text preprocessing techniques for NLP

✅ Working with Hugging Face Transformers library

✅ Building REST APIs with FastAPI

✅ Deploying ML models with ngrok

✅ Creating web interfaces for ML models

✅ Evaluating classification models with multiple metrics
