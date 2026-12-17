<div align="center">

# 🤖 Generative Chatbot API

**A neural-network chatbot served as a REST API.**

Send a question, get an answer. A Keras intent classifier maps free-text questions to intents and returns a response, over plain `GET` or `POST`.

![Python](https://img.shields.io/badge/Python-3.9-3776AB?style=flat-square&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.5-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-NLP-154f3c?style=flat-square)

</div>

---

## 📖 Overview

The model was trained on a COVID-19 question-and-answer intent set (`intents.json`) and exposed as a small Flask API, so any website, form or app can talk to it with one HTTP call.

## 🧠 How It Works

```
question ─► tokenize + lemmatize (NLTK)
         ─► bag-of-words vector over the trained vocabulary
         ─► Keras neural network ─► intent probabilities
         ─► keep intents above 0.25 confidence, pick the best
         ─► return a random response for that intent
```

If no intent clears the confidence threshold, the API answers `"Sorry, Not Understood your question"`.

## 🔌 API Reference

### `GET /?q=<question>`
```bash
curl "http://localhost:5000/?q=Hello"
```

### `POST /`
Form field name must be `question`.
```bash
curl -X POST -d "question=Hello" http://localhost:5000/
```

### Response
```json
{
  "isError": false,
  "message": "Success",
  "statusCode": 200,
  "data": "<chatbot answer>"
}
```

### `GET /test`
Health check. Returns `"API STATUS LIVE"`.

CORS is enabled (`Access-Control-Allow-Origin: *`), so the API can be called straight from browser JavaScript.

## 🚀 Run Locally

```bash
git clone https://github.com/Abhaysardhara/Generative-covid-chat-bot-api.git
cd Generative-covid-chat-bot-api

# Python 3.9 recommended (pinned TensorFlow 2.5 / Keras 2.4)
python -m venv venv && source venv/bin/activate     # Windows: venv\Scripts\activate
pip install -r requirements.txt
python -m nltk.downloader punkt wordnet

python api.py      # http://localhost:5000
```

## 📁 Project Structure

```
├── api.py              # Flask app: preprocessing, prediction, endpoints
├── chatbot_model.h5    # Trained Keras model
├── words.pkl           # Vocabulary
├── classes.pkl         # Intent labels
├── intents.json        # Patterns and responses (training data)
├── Procfile · runtime.txt · requirements.txt   # Deployment (gunicorn)
└── test.py
```

## 🧰 Tech Stack

Python 3.9 · TensorFlow 2.5 / Keras · NLTK · NumPy · Flask · Gunicorn

## ⚠️ Notes

- Retrieval-style bot: it selects from the responses in `intents.json` and does not generate free text. Answers are only as good as the intents.
- Not medical advice. Do not use it for health decisions.
- Pinned dependencies are from 2021, so use the Python version above.

## 👤 Author

**Abhay Sardhara** · [LinkedIn](https://www.linkedin.com/in/abhaysardhara7675/) · [GitHub](https://github.com/Abhaysardhara)
