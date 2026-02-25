# Mistral Local Chat with Persistent Google Sheets Storage

A production-quality Streamlit chat application that interfaces with a local Mistral LLM running on Ollama, and persists all conversational history directly to a Google Sheets document.

## Features

- **Local LLM Integration**: Uses [Ollama](https://ollama.com/) to communicate with the `mistral` model locally, ensuring total privacy.
- **Persistent Storage**: Automatically connects to Google Sheets to save and read conversation flows across runs via the Google Drive API.
- **Streamlit Chat Native UI**: Utilizes Streamlit's built-in chat UI components (`st.chat_message`, `st.chat_input`) for a seamless chatting experience.
- **Session Management**: Automatically establishes unique `session_ids` using UUID so you can pick up exactly where you left off or clear the slate.
- **Sidebar Analytics**: Quick glance statuses for your Google Sheet connection and Ollama process.

---

## Prerequisites

Before running the app, make sure you have the following installed on your machine:
1. Python 3.8 or higher.
2. [Ollama](https://ollama.com/) installed and running on your local machine.
3. Access to a Google Cloud Platform (GCP) project with the **Google Drive API** and **Google Sheets API** enabled.

### 1. Model Setup
Through your terminal or command prompt, pull the model and serve it:
```bash
# Start Ollama service (if not already running silently in the background)
ollama serve

# Run the Mistral model
ollama run mistral
```

### 2. Google Cloud Platform Setup
1. Go to the [Google Cloud Console](https://console.cloud.google.com/).
2. Create a new project (or use an existing one).
3. Under "APIs & Services" > "Library", search for and enable both the **Google Sheets API** and the **Google Drive API**.
4. Under "APIs & Services" > "Credentials", create a new **Service Account**.
5. Generate a new JSON key for that service account, download it, and rename it to `credentials.json`.
6. **Move `credentials.json` directly into this project's root folder**. 

> **Important:** The app is configured to look for `credentials.json`. Do not upload this key to public repositories like GitHub! Ensure it remains in your `.gitignore`.

---

## Installation

Clone this repository and open a terminal inside the project directory.

Install the required Python modules using:
```bash
pip install -r requirements.txt
```

---

## Usage

Start the Streamlit Application:
```bash
streamlit run app.py
```

- When the application launches, it will attempt to authenticate your `credentials.json`. If this is the first time running, it will automatically generate a new Spreadsheet named **Chat_History** in the Google Drive associated with the Service Account.
- Check the sidebar to verify both Google Sheets and Ollama are showing a green **Connected/Running** status.
- Start chatting!

## Customization

You can swap out the model parameters at the top of the `app.py` execution script:
```python
OLLAMA_MODEL = "llama3" # Example swapping to LLaMA 3
```

Ensure you have pulled the model using `ollama pull llama3` beforehand.
