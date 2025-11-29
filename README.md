# LSTM Next Word Prediction

A Shakespeare-inspired next word prediction app using LSTM neural networks.

## 🚀 Live Demo
[Try it here](your-streamlit-url-here)

## 📖 About
This application uses an LSTM (Long Short-Term Memory) neural network trained on Shakespeare's Hamlet to predict the next word in a sequence. Enter a phrase and the model will suggest what word should come next!

## 🛠️ Technologies Used
- **TensorFlow/Keras**: Deep learning framework
- **Streamlit**: Web app framework
- **LSTM**: Recurrent neural network architecture

## 📦 Model Details
- Trained on Shakespeare's Hamlet text
- Sequence length: Determined by model architecture
- Vocabulary size: ~3000+ unique words

## 🏃 Running Locally

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Run the app:
```bash
streamlit run app.py
```

3. Open your browser to `http://localhost:8501`

## 📁 Project Structure
```
.
├── app.py                  # Streamlit web application
├── next_word_lstm.h5       # Trained LSTM model
├── tokenizer.pickle        # Tokenizer for text preprocessing
├── hamlet.txt              # Training data (Shakespeare's Hamlet)
└── requirements.txt        # Python dependencies
```

## 🎯 How It Works
1. Enter a sequence of words (e.g., "To be or not to")
2. The text is tokenized using the pre-trained tokenizer
3. The LSTM model predicts the probability distribution for the next word
4. The word with the highest probability is displayed

## 📝 License
MIT License

## 🤝 Contributing
Feel free to open issues or submit pull requests!

---
Made with ❤️ using TensorFlow and Streamlit
