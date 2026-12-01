
# Institute360 – Intelligent AI Chatbot

## Project Overview
Institute360 is an AI-powered chatbot application designed to provide intelligent question answering and document assistance through a simple web interface.

## Features
- Interactive chatbot interface
- AI-powered text question answering
- Image understanding and description
- PDF and document analysis
- CSV data analysis and summarization
- Voice input and text-to-speech
- Chat history and session management
- REST API integration using FastAPI
- Local AI model integration using Ollama

## Technologies Used
- HTML
- CSS
- JavaScript
- Python
- FastAPI
- Uvicorn
- Ollama
- Llama 3.2
- Moondream

## Project Structure
```text
institute360/
│
├── institute360.html
│
└── Backend/
    ├── requirements.txt
    └── app/
        ├── __init__.py
        ├── main.py
        ├── models/
        ├── routers/
        └── services/
```

## Installation and Setup

### 1. Install Python Dependencies

Open the terminal inside the Backend folder:

```bash
python -m pip install -r requirements.txt
```

### 2. Start Ollama

Make sure Ollama is running and the required models are available:

```bash
ollama pull llama3.2
ollama pull moondream
```

### 3. Start the FastAPI Backend

Navigate to the Backend folder and run:

```bash
python -m uvicorn app.main:app --reload
```

### 4. Open the Application

Open `institute360.html` in your web browser.

Backend API:
`http://127.0.0.1:8000`

API Documentation:
`http://127.0.0.1:8000/docs`

## API Endpoint

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/chat` | Chat and AI question answering |
| GET | `/api/health` | Backend health check |

## Note
The application is configured for local development. Ollama and the FastAPI backend must be running for AI-powered responses to work.

## Project Purpose
To develop an intelligent assistant that can answer general questions, understand images, analyze documents, and process CSV data through an integrated AI-powered interface.
