# AI-Powered Sentiment Analysis System

An end-to-end Sentiment Analysis Machine Learning project trained on the Sentiment140 Twitter dataset, featuring explainable predictions and multiple interactive deployment interfaces using Streamlit, Flask, and Gradio.

# 🚀 Project Overview

This project analyzes the sentiment of textual data (Positive or Negative) using traditional machine learning techniques. It includes:

A robust ML pipeline for training and evaluation

Explainable AI insights (word-level influence)

Interactive dashboards and APIs

Batch and real-time sentiment analysis

Easy deployment via ngrok

The system is ideal for analyzing social media posts, customer feedback, reviews, and brand sentiment.

# 🧠 Model Details
Component Description
Algorithm Logistic Regression
Vectorizer TF-IDF (Unigrams + Bigrams)
Dataset Sentiment140 (1.6M tweets)
Training Samples 100,000
Features 10,000 n-grams
Accuracy ~80%

# 🛠️ Tech Stack

Machine Learning: Scikit-learn

Data Processing: Pandas, NumPy

Visualization: Matplotlib, Seaborn, Plotly

Frontend: Streamlit, HTML/CSS

Backend API: Flask

Demo Interface: Gradio

Deployment: ngrok

Dataset Access: KaggleHub

# 📂 Project Structure
├── sentiment_model.pkl # Trained ML model
├── streamlit_app.py # Streamlit dashboard
├── main_notebook.ipynb # Training & evaluation notebook
├── README.md # Project documentation

# 🔄 Machine Learning Pipeline

Data Loading – Sentiment140 dataset from Kaggle

Text Cleaning – URLs, mentions, hashtags removed

Feature Extraction – TF-IDF vectorization

Model Training – Logistic Regression

Evaluation – Accuracy, classification report, confusion matrix

Explainability – Word-level contribution analysis

# ✨ Key Features
**🔍 Sentiment Prediction**

Real-time sentiment classification

Confidence score and probability breakdown

**🧠 Explainable AI**

Highlights words influencing predictions

Shows positive and negative indicators

**📊 Analytics Dashboard (Streamlit)**

Sentiment distribution

Confidence trends

Analysis history tracking

CSV export support

**📝 Batch Processing**

Analyze CSV files

Analyze multiple text inputs at once

**🌐 Multiple Interfaces**

Streamlit – Full-featured dashboard

Flask – REST API + Web UI

Gradio – Lightweight demo interface

# ▶️ How to Run
**1️⃣ Install Dependencies**
pip install kagglehub scikit-learn pandas numpy matplotlib seaborn streamlit flask pyngrok gradio plotly

**2️⃣ Configure Kaggle API**

Upload your kaggle.json file and place it in:

~/.kaggle/kaggle.json

**3️⃣ Train the Model**

Run the notebook or script to:

Load data

Train the model

Save sentiment_model.pkl

**4️⃣ Launch Applications**

Flask API (port 5000)

Streamlit Dashboard (port 8501)

Gradio Interface

ngrok is used to expose public URLs for all services.

# 📡 API Endpoints (Flask)
Endpoint Method Description
/ GET Web UI
/predict POST Sentiment prediction
/api/health GET Health check

Sample Request

{
 "text": "I love this product!"
}

# 📈 Example Output
{
 "prediction": "Positive",
 "confidence": 0.92,
 "positive_prob": 0.92,
 "negative_prob": 0.08,
 "positive_words": ["love", "amazing"],
 "negative_words": []
}

# 🎯 Use Cases

Social media sentiment tracking

Product & service reviews analysis

Customer feedback monitoring

Brand reputation analysis

Market research

# 🔮 Future Improvements

Neutral sentiment support

Deep learning models (LSTM, BERT)

Multi-language sentiment analysis

Cloud deployment (AWS / GCP)

Model performance monitoring

# 🤝 Contributing

Contributions are welcome!
Feel free to fork the repository, create a new branch, and submit a pull request.

# 📜 License

This project is open-source and available under the MIT License.

# ❤️ Acknowledgements

Sentiment140 Dataset

Scikit-learn

Streamlit

Flask

Gradio

**⭐ If you like this project, don’t forget to star the repository!**
