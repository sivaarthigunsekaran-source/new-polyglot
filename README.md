# Polyglot Chat Pro 🌍

A real-time, WhatsApp-styled chat application with instant translation, voice messaging, WebRTC video calls, and persistent chat history.

## Features
- **WhatsApp-Style UI**: Auto-saves user names and renders chat bubbles with sender/receiver formatting.
- **Live Translation**: Automatically translates incoming messages to the user's preferred language using `deep-translator`.
- **Voice Messages**: Record and send voice message snippets that are saved directly into the chat history.
- **Video Calling**: Peer-to-peer WebRTC video calling.
- **Persistent History**: Powered by a local SQLite database (`chat.db`) to keep track of conversations across reloads.
- **Text-to-Speech**: Click the speaker icon to dub translated messages out loud.

## Requirements
- Python 3.8+
- [ngrok](https://ngrok.com/) (For exposing the local server to the internet)

## Dependencies
The backend requires the following Python packages:
- `fastapi`
- `uvicorn`
- `python-socketio`
- `deep-translator`

*(Note: Audio recording and standard WebRTC APIs are handled natively by the browser.)*

---

## Installation & Setup

1. **Navigate to the Backend Directory**:
   ```bash
   cd POLYGLOTT/ai_backend
   ```

2. **Activate the Virtual Environment** (Windows):
   ```powershell
   .\venv\Scripts\Activate.ps1
   ```

3. **Install Requirements**:
   If your environment isn't set up yet, install the required packages:
   ```bash
   pip install fastapi uvicorn python-socketio deep-translator
   ```

## How to Run

1. **Start the Chat Server**:
   Ensure you are in the `ai_backend` folder with your virtual environment activated, then run:
   ```bash
   python server.py
   ```
   *This starts the server locally on `http://0.0.0.0:5000` and initializes the database.*

2. **Expose to the Internet**:
   Open a **new, separate terminal window** and run ngrok to create a secure tunnel:
   ```bash
   ngrok http 5000
   ```

3. **Share the Link**:
   Ngrok will generate a secure `https` forwarding URL (e.g., `https://abc-123.ngrok-free.dev`). Copy that link and share it! 
   
   When users click the link, they will be prompted to enter a contact name and join the chat room with full translation/voice capabilities intact.