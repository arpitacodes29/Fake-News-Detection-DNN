📰 Fake News Detection using DNN & NLP

📌 Project Overview

This project implements a Fake News Detection system using Natural Language Processing (NLP) and a Deep Neural Network (DNN).
The model classifies news as Real or Fake using the FakeNewsNet dataset.

📊 Dataset

Dataset: FakeNewsNet (PolitiFact)

Files used:

fake_news.csv
real_news.csv
Columns:
title
label (0 = Fake, 1 = Real)

⚙️ Technologies Used

Python
Pandas
NumPy
Scikit-learn
TensorFlow/Keras
NLTK

Jupyter Notebook

🧠 Workflow

Load fake and real news data
Merge and label dataset
Clean text using NLP techniques
Convert text to TF-IDF vectors
Train Deep Neural Network
Evaluate model performance

📈 Model Architecture

Input Layer (TF-IDF features)
Dense Layer (512 neurons + ReLU)
Dropout Layer
Dense Layer (256 neurons + ReLU)
Dropout Layer
Output Layer (Sigmoid)

✅ Results

Achieved accuracy: ~79%

🚀 How to Run
Install dependencies:
pip install -r requirements.txt

Open Jupyter:
jupyter notebook

Run:

Open FakeNews_DNN.ipynb and execute all cells.

🔮 Future Improvements

Use full news text
Implement LSTM / BERT
Increase dataset size
Deploy as web app

📚 References

FakeNewsNet Dataset
TensorFlow Documentation

Scikit-learn Documentation
