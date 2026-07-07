# 🧠 LSTM Word Predictor

A Deep Learning project that predicts the next word in a sequence using a Long Short-Term Memory (LSTM) neural network. The model is trained on text data to learn language patterns and generate accurate next-word predictions.

---

## 📌 Project Overview

This project demonstrates the use of **Recurrent Neural Networks (RNNs)**, specifically **LSTM (Long Short-Term Memory)**, for natural language processing tasks.

The model learns from sequences of words and predicts the most probable next word based on the input context.

---

## 🚀 Features

- Text preprocessing and tokenization
- Sequence generation using Keras Tokenizer
- Padding sequences for uniform input length
- LSTM-based deep learning model
- Next-word prediction
- Model training and evaluation
- Interactive prediction using custom input

---

## 🛠️ Tech Stack

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab / Jupyter Notebook

---

## 📂 Project Structure

```
LSTM-Word-Predictor/
│
├── notebook/
│   └── LSTM_Word_Predictor.ipynb
│
├── dataset/
│   └── dataset.txt
│
├── model/
│   └── lstm_model.keras
│
├── tokenizer/
│   └── tokenizer.pkl
│
├── README.md
└── requirements.txt
```

---

## ⚙️ Workflow

1. Load the text dataset
2. Clean and preprocess text
3. Tokenize words
4. Generate input sequences
5. Pad sequences
6. Build LSTM model
7. Train the model
8. Save trained model
9. Predict the next word

---

## 🧠 Model Architecture

- Embedding Layer
- LSTM Layer
- Dense Layer (ReLU)
- Output Dense Layer (Softmax)

---

## 📊 Training

The model is trained using:

- Loss Function: Categorical Crossentropy
- Optimizer: Adam
- Evaluation Metric: Accuracy

---

## 💡 Example

### Input

```
Artificial Intelligence is
```

### Output

```
changing
```

---

## 📈 Future Improvements

- Use Bidirectional LSTM
- Implement GRU architecture
- Train on larger datasets
- Deploy using Streamlit or Flask
- Add Beam Search for better predictions
- Fine-tune hyperparameters

---

## 🎯 Learning Outcomes

This project helped in understanding:

- Natural Language Processing (NLP)
- Text preprocessing
- Tokenization
- Sequence generation
- Word embeddings
- LSTM architecture
- Deep Learning model training
- Next-word prediction

---

## 📚 Requirements

Install dependencies using:

```bash
pip install -r requirements.txt
```

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Open a Pull Request

---

## 👨‍💻 Author

**Ravikishan Pandey**

B.Tech in Artificial Intelligence & Machine Learning

Passionate about AI, Deep Learning, NLP, and Full-Stack AI Development.

---

## ⭐ If you found this project helpful, consider giving it a Star!
