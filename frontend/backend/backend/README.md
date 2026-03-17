# Nepal Constitution Chatbot — Backend Setup Guide

## 1. Prerequisites
- Python 3.10 or higher installed.
- A Google API Key from [Google AI Studio](https://aistudio.google.com/app/apikey).

## 2. Installation
Open your terminal in the `backend` folder and run:
```powershell
# Create a virtual environment (optional but recommended)
python -m venv venv
.\venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

## 3. Configuration
1. Open the `.env` file in the `backend` folder.
2. Replace `your_google_api_key_here` with your actual Google API Key.

## 4. Run the Backend
```powershell
uvicorn main:app --reload --port 8000
```

## 5. Usage
Once the backend is running, the frontend will automatically connect to it at `http://localhost:8000`. You can now ask questions about the Nepal Constitution!
