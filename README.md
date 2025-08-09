# OpenAI Assistant with Google Drive Integration

his project is an AI-powered assistant built using the OpenAI API that can interact with Google Drive.  
It can read, search, and summarize files from your Google Drive, answer questions based on document content, and help you manage your stored files — all through natural language commands.

---

## 🚀 Features

- **Natural Language Interaction** – Communicate with the assistant using plain English.
- **Google Drive Integration** – Connect your Google account and allow the assistant to read your files.
- **Search & Retrieve** – Quickly find relevant files and data from your Drive.
- **Summarization** – Summarize large documents directly from Google Drive.
- **Context-Aware Answers** – Get responses based on document content.
- **Secure OAuth2 Authentication** – User consent before accessing Drive files.

---

## 🛠️ Tech Stack

- **Backend**: Python (Flask / FastAPI)
- **AI Model**: OpenAI API (GPT-4 / GPT-3.5)
- **Google API**: Google Drive API, Google OAuth2
- **Storage**: Google Drive
- **Other**: Requests, LangChain (optional for document parsing), PyPDF2 / docx

---

## Workflow
<img width="1096" height="467" alt="Screenshot 2025-08-09 171742" src="https://github.com/user-attachments/assets/888b947e-e2e1-4014-9161-7767dfef29c8" />


## 🔑 Prerequisites

1. **Python 3.8+** installed.
2. **OpenAI API key** – Get from [OpenAI Dashboard](https://platform.openai.com/).
3. **Google Cloud Project** with:
   - Google Drive API enabled
   - OAuth2 Client ID & Secret
4. Install dependencies:
   ```bash
   pip install -r requirements.txt
