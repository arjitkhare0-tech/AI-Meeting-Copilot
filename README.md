# 🎬AI Meeting Copilot — Multimodal Intelligence & Knowledge Retrieval Platform

An intelligent meeting analysis tool that transcribes, summarizes, and enables chat-based interaction with video content from YouTube or local files.

## ✨ Features

- **Audio/Video Processing**: Download and process audio from YouTube URLs or local video files
- **Speech-to-Text**: Local transcription using OpenAI Whisper (supports English and Hinglish)
- **AI-Powered Summarization**: Automatic meeting summaries using Mistral AI
- **Smart Extraction**: Extract action items, key decisions, and open questions
- **RAG Chat Interface**: Ask questions about your meeting transcript with context-aware responses
- **Beautiful UI**: Modern Streamlit interface with real-time pipeline status
- **Dual Mode**: Use via web UI (Streamlit) or command-line interface

## 📋 Prerequisites

- **Python 3.10 or higher**
- **FFmpeg**: Must be installed separately on your system
  - Windows: Download from [ffmpeg.org](https://ffmpeg.org/download.html) and add to PATH
  - macOS: `brew install ffmpeg`
  - Linux: `sudo apt install ffmpeg`

## 🚀 Installation

1. **Clone the repository** (or navigate to the project directory)

2. **Create a virtual environment** (recommended)
   ```bash
   python -m venv venv
   
   # Windows
   venv\Scripts\activate
   
   # macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r Requirements.txt
   ```

4. **Set up environment variables**
   - Copy `.env.example` to `.env` (or create `.env` file)
   - Add your Mistral AI API key:
     ```
     MISTRAL_API_KEY=your_mistral_api_key_here
     ```
   - Get your API key from [Mistral AI](https://console.mistral.ai/)

## 🎯 Usage

### Streamlit Web UI (Recommended)

1. **Start the application**
   ```bash
   streamlit run app.py
   ```

2. **Open your browser**
   - Navigate to `http://localhost:8501`

3. **Analyze a video**
   - Enter a YouTube URL or local file path in the sidebar
   - Select language (English or Hinglish)
   - Click "⚡ Analyse"
   - View the pipeline progress in the sidebar
   - Once complete, explore the summary, action items, decisions, and questions
   - Use the chat interface to ask specific questions about the meeting

### Command-Line Interface

1. **Run the pipeline**
   ```bash
   python main.py
   ```

2. **Follow the prompts**
   - Enter YouTube URL or local file path
   - Select language (english/hinglish)
   - View the analysis results in the terminal

3. **Chat with your meeting**
   - Ask questions about the transcript
   - Type `exit`, `quit`, or `q` to end the session

## 📁 Project Structure

```
AI-Video-Assistant--main/
├── app.py                 # Streamlit web application
├── main.py                # CLI entry point
├── Requirements.txt       # Python dependencies
├── .env                   # Environment variables (create this)
├── core/
│   ├── transcriber.py     # Whisper-based transcription
│   ├── summarizer.py      # AI summarization & title generation
│   ├── extractor.py       # Action items, decisions, questions extraction
│   ├── rag_engine.py      # RAG pipeline for chat
│   └── vector_store.py    # ChromaDB vector storage
└── utils/
    └── audio_processor.py # Audio download and processing
```

## 🔧 Configuration

### Environment Variables

Create a `.env` file in the project root with:

```env
MISTRAL_API_KEY=your_mistral_api_key_here
```

### Supported Languages

- **English**: Standard English transcription
- **Hinglish**: Hindi-English mixed transcription (auto-translated to English for processing)

## 🛠️ Technology Stack

- **UI Framework**: Streamlit
- **Speech-to-Text**: OpenAI Whisper (local)
- **LLM**: Mistral AI (mistral-small-latest)
- **Vector Store**: ChromaDB
- **Embeddings**: Sentence Transformers (HuggingFace)
- **Orchestration**: LangChain
- **Audio Processing**: yt-dlp, pydub, FFmpeg

## 📝 Pipeline Steps

1. **Audio Processing**: Download/extract audio from video source
2. **Transcription**: Convert speech to text using Whisper
3. **Title Generation**: Generate a professional meeting title
4. **Summarization**: Create comprehensive meeting summary
5. **Extraction**: Extract action items, key decisions, and questions
6. **RAG Engine**: Build vector store and enable chat-based queries

## 🐛 Troubleshooting

- **FFmpeg not found**: Ensure FFmpeg is installed and added to your system PATH
- **Mistral API errors**: Verify your API key in `.env` file
- **Whisper download issues**: First run will download model files (~300MB for base model)
- **Memory issues**: For long videos, consider using a smaller Whisper model or splitting audio

## 📄 License

This project is provided as-is for educational and personal use.

## 🤝 Contributing

Feel free to submit issues and enhancement requests!
