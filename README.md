# 😊 Emotion Detection from Text

A text classification project that predicts the emotion behind a sentence — trained on the
[`dair-ai/emotion`](https://huggingface.co/datasets/dair-ai/emotion) dataset using TF-IDF
features and Logistic Regression, with an interactive command-line prediction mode.

## 🚀 Features
- Loads and cleans text data (URL removal, punctuation normalization, lowercasing)
- TF-IDF vectorization (unigrams + bigrams, top 7000 features)
- Multinomial Logistic Regression classifier
- Evaluation via accuracy, classification report, and confusion matrix visualization
- Interactive CLI mode — type a sentence and get its predicted emotion in real time

## 🛠️ Tech Stack
| Component | Tool |
|---|---|
| Dataset | dair-ai/emotion (via Hugging Face `datasets`) |
| Feature extraction | TF-IDF (scikit-learn) |
| Model | Logistic Regression (scikit-learn) |
| Evaluation | scikit-learn metrics + matplotlib |

## 📂 Project Structure
```
├── DL_project.ipynb   # Main notebook: training, evaluation, interactive demo
├── requirements.txt
├── .gitignore
└── README.md
```

## ⚙️ Setup

1. Clone the repo
   ```bash
   git clone https://github.com/<your-username>/emotion-detection.git
   cd emotion-detection
   ```

2. Install dependencies
   ```bash
   pip install -r requirements.txt
   ```

3. Open and run `DL_project.ipynb` in Jupyter or Google Colab, top to bottom.

4. At the bottom, an interactive prompt lets you type a sentence and see the predicted
   emotion live. Type `exit` to quit.

## 📊 Example Output
```
Text: I am so happy and grateful for today!
Predicted Emotion: joy

Text: I feel terrified about the exam tomorrow.
Predicted Emotion: fear
```

## 📌 Notes
- Built as a college project to explore basic NLP text classification.
- Uses classic ML (TF-IDF + Logistic Regression) rather than deep learning — lightweight and
  fast to train, no GPU required.

## 📄 License
MIT
