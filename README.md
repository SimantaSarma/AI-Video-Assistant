# 🎥 AI Video Assistant

An AI-powered Video Intelligence Assistant that can **transcribe, summarize, and chat with YouTube videos or local audio/video files**.

The system supports both **English** and **Hindi/Hinglish** content and uses **Retrieval-Augmented Generation (RAG)** to enable intelligent question-answering directly from video transcripts.

Built using **Whisper**, **Sarvam AI**, **Mistral AI**, **LangChain**, **ChromaDB**, and **Streamlit**.

---

## ✨ Features

* 🎬 Analyze YouTube videos or local media files
* 🇺🇸 English transcription using local OpenAI Whisper
* 🇮🇳 Hindi/Hinglish transcription using Sarvam AI
* ✂️ Automatic audio chunking for long recordings
* 📝 AI-generated summaries
* 🏷️ Automatic title generation
* 📋 Extract key insights from videos
* 🧠 RAG-based conversational question answering
* 📚 ChromaDB vector database for semantic retrieval
* 🤖 Mistral AI powered summarization and chat
* 🌐 Interactive Streamlit web interface
* 💻 CLI version included
* ⚡ Fast environment management using uv

---

# 🏗️ System Architecture

```text
YouTube URL / Local File
            │
            ▼
      Audio Extraction
            │
            ▼
      Audio Chunking
            │
            ▼
      Speech-to-Text
   ┌────────────────────┐
   │ Whisper (English)  │
   │ Sarvam (Hindi)     │
   └────────────────────┘
            │
            ▼
        Transcript
            │
            ▼
      Text Chunking
            │
            ▼
 Sentence Transformers
            │
            ▼
         ChromaDB
            │
            ▼
        Mistral AI
            │
            ▼
 Summary + RAG Chat
```

---

# 🧠 Retrieval-Augmented Generation (RAG)

This project uses **RAG** to allow users to ask questions directly from video content.

### How it Works

1. Video/audio is transcribed into text.
2. Transcript is split into chunks.
3. Chunks are converted into embeddings using Sentence Transformers.
4. Embeddings are stored in ChromaDB.
5. User asks a question.
6. Relevant transcript chunks are retrieved.
7. Retrieved context is sent to Mistral AI.
8. Mistral generates a grounded response.

### Benefits

* Reduces hallucinations
* Improves factual accuracy
* Enables semantic search
* Provides context-aware responses

---

# 🚀 Technologies Used

## Speech-to-Text

### English

* OpenAI Whisper (Local)

Default model:

```env
WHISPER_MODEL=small
```

Runs locally without external API calls.

### Hindi / Hinglish

* Sarvam AI Speech-to-Text API

Sarvam transcribes Hindi/Hinglish audio and translates it into English for downstream processing.

---

## LLM

* Mistral AI

Used for:

* Title generation
* Summary generation
* Question answering
* RAG responses

---

## RAG Stack

* LangChain
* ChromaDB
* Sentence Transformers

---

## Frontend

* Streamlit

---

## Audio Processing

* yt-dlp
* FFmpeg
* pydub

---

# 📦 Installation

## Install uv (Recommended)

### Windows

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### Linux / macOS

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Verify installation:

```bash
uv --version
```

---

## Clone Repository

```bash
git clone <your-repository-url>
cd AI-Video-Assistant
```

---

## Create Virtual Environment

```bash
uv venv
```

Activate:

### Windows

```bash
venv\Scripts\activate
```

### Linux / macOS

```bash
source venv/bin/activate
```

---

## Install Dependencies

```bash
uv pip install -r requirements.txt
```

---

# 🎵 Install FFmpeg

FFmpeg is required for audio extraction and processing.

### Windows

1. Download FFmpeg from:

https://ffmpeg.org/download.html

2. Extract the archive.

3. Add the `bin` folder to your PATH.

4. Verify installation:

```bash
ffmpeg -version
```

---

# 🔑 Environment Variables

Create a `.env` file in the project root:

```env
MISTRAL_API_KEY=your_mistral_api_key

SARVAM_API_KEY=your_sarvam_api_key


```

---

# ▶️ Running the Application

## Streamlit UI

Launch the web application:

```bash
streamlit run app.py
```

Open:

```text
http://localhost:8501
```

---

## CLI Version

Run:

```bash
python main.py
```

You will be prompted:

```text
Enter YouTube URL or local file path:
Language (english/hinglish):
```

Example:

```text
Enter YouTube URL or local file path:
https://youtu.be/example

Language:
english
```

---

# 📸 Application Screenshots

## Home Screen

Paste a YouTube URL or provide a local file path.

Choose:

* english → Whisper
* hinglish → Sarvam AI

Click **Analyse**.

![Home Screen](screenshots/home.png)

---

## Processing Pipeline

The application performs:

* Audio Extraction
* Audio Chunking
* Speech-to-Text
* Transcript Generation
* Embedding Creation
* Vector Store Creation
* Summary Generation
* RAG Initialization

![Pipeline Running](screenshots/pipeline-running.png)
---

## Generated Summary

After processing, the system generates:

* Session Title
* Transcript Summary
* Key Insights

![Summary](screenshots/summary.png)
---

## RAG Chat Interface

Ask questions directly from the transcript.

Example:

```text
What are the key points discussed in this video?
```

The system retrieves relevant transcript chunks and generates grounded answers using Mistral AI.

![RAG Chat](screenshots/rag-chat.png)

---

# 📂 Project Structure

```text
AI-Video-Assistant/
│
├── app.py
├── main.py
├── requirements.txt
├── .env
│
├── core/
│   ├── transcriber.py
│   ├── summarizer.py
│   ├── rag_engine.py
│   └── vector_store.py
│
├── utils/
│   └── audio_processor.py
│
├── vector_db/
│
└── screenshots/
    ├── home.png
    ├── pipeline-running.png
    ├── summary.png
    └── rag-chat.png
```

---

# 🌍 Supported Languages

| Language | Engine                 |
| -------- | ---------------------- |
| English  | OpenAI Whisper (Local) |
| Hindi    | Sarvam AI              |
| Hinglish | Sarvam AI              |

---

# ⚙️ Processing Flow

1. User enters a YouTube URL or local file path.
2. Audio is extracted.
3. Audio is chunked.
4. Transcription is performed.
5. Transcript is generated.
6. Transcript is embedded.
7. Embeddings are stored in ChromaDB.
8. Mistral AI generates a title and summary.
9. RAG pipeline is created.
10. User can chat with the transcript.

---

# 🛠️ Troubleshooting

### SARVAM_API_KEY Not Found

Ensure:

```env
SARVAM_API_KEY=your_key_here
```

exists in the `.env` file.

---

### FFmpeg Not Found

Verify:

```bash
ffmpeg -version
```

returns a valid version.

---

### yt-dlp JavaScript Runtime Warning

Install Node.js:

```bash
node -v
```

This improves YouTube extraction compatibility.

---

### Whisper Running Slowly

Whisper runs locally.

For faster inference:

```env
WHISPER_MODEL=tiny
```

---

# 🚀 Future Enhancements

* Speaker diarization
* PDF export
* Meeting minutes generation
* Timestamp search
* Multi-language support
* Real-time meeting transcription
* Cloud deployment
* Authentication
* Chat history

---

## ⭐ If you found this project useful, consider giving it a star on GitHub!
