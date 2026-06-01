#  AI Health Chatbot using Hugging Face & Mistral-7B-Instruct

---

##  Problem Statement

The goal of this project is to develop an AI-powered health chatbot that can answer general health-related questions using a Large Language Model (LLM).

The chatbot is designed to provide basic health-related information and guidance while ensuring safety and clarity in responses.

 This chatbot is NOT a medical diagnosis system and should not replace professional medical advice.

---

##  Objectives

- Build a chatbot using a Hugging Face LLM
- Accept user health-related questions
- Generate intelligent and context-aware responses
- Implement safety filtering to block harmful queries
- Evaluate chatbot responses using test questions
- Develop a user-friendly interface using Gradio

---

##  Model Used

- Model: **Mistral-7B-Instruct**
- Provider: Hugging Face
- Type: Large Language Model (LLM)

🔗 Model Link:  
https://huggingface.co/mistralai/Mistral-7B-Instruct-v0.2

---

##  Tech Stack

- Python 
- Gradio 
- Hugging Face Inference API 
- dotenv (Environment Variables)
- NLP Prompt Engineering

---

##  Project Structure

```text
AI-Health-Chatbot/
│
├── health_chatbot.ipynb   # Main notebook file
├── requirements.txt       # Dependencies
├── .env                   # API token (hidden)
└── README.md              # Project documentation

