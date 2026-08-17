# Emotion Detector

A Flask-based AI web application that detects emotions from text using the Watson NLP Emotion Detection library.

## Project Overview

This project uses IBM Watson NLP to analyze text and identify emotions such as:
- Anger
- Disgust
- Fear
- Joy
- Sadness

It also identifies the **dominant emotion** from the input text.

## Technologies Used

- Python 3
- Flask
- IBM Watson NLP (Emotion Predict API)
- HTML/JavaScript (Frontend)

## Project Structure

```
final-project-emb-ai/
├── EmotionDetection/
│   ├── __init__.py
│   └── emotion_detection.py
├── templates/
│   └── index.html
├── static/
├── server.py
├── test_emotion_detection.py
└── README.md
```

## How to Run

```bash
python server.py
```

Then open your browser and navigate to `http://localhost:5000`

## Running Unit Tests

```bash
python -m pytest test_emotion_detection.py -v
```

## Static Code Analysis

```bash
pylint server.py
```
