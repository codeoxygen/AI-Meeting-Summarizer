# AI-Meeting-Summarizer
Real-Time AI meeting Summariser , that Identify different speakers and transcript and summarise meeting content and assign tasks.

# AI Meeting Summarizer

## Overview
The **AI Meeting Summarizer** is a real-time meeting transcription and analysis application. It captures audio from meetings, identifies different speakers using **speaker diarization**, transcribes conversations in real-time with **OpenAI Whisper**, and leverages a **Large Language Model (LLM)** to extract tasks, assign them to specific participants, and highlight key points from the discussion.

This tool is designed to improve productivity by providing accurate meeting summaries and actionable insights without requiring manual note-taking.

---

## Features
- **Real-Time Transcription:** Converts meeting audio to text using OpenAI Whisper.
- **Speaker Diarization:** Identifies and separates multiple speakers in a conversation.
- **Task Extraction:** Automatically detects tasks and assigns them to the relevant participant.
- **Key Points Highlighting:** Summarizes the most important points discussed during the meeting.
- **Frontend Dashboard:** Displays meeting summaries, tasks, and speaker-specific notes in a clear interface.
- **Data Storage:** Securely stores transcripts, speaker labels, tasks, and key points for future reference.

---

## Architecture
The application consists of the following components:

1. **Audio Input:** Captures live or recorded meeting audio.
2. **Speaker Diarization:** Labels and segments the conversation by speaker.
3. **Real-Time Transcription (Whisper):** Converts audio segments to text.
4. **LLM Processing:** Extracts tasks, assigns them to participants, and identifies key discussion points.
5. **Data Storage:** Stores structured data in a database (PostgreSQL/MongoDB).
6. **Frontend Dashboard:** Presents meeting summaries, tasks, and highlights.

---

## Technology Stack
- **Frontend:** React.js, TailwindCSS
- **Backend:** FastAPI or Flask
- **Audio Processing:** Pyannote or similar diarization library
- **Transcription:** OpenAI Whisper
- **LLM Processing:** OpenAI GPT-4, Claude, or Mistral
- **Database:** PostgreSQL or MongoDB
- **Optional:** Redis or RabbitMQ for real-time audio streaming

---

## Installation
```bash
# Clone the repository
git clone https://github.com/codeoxygenn/ai-meeting-summarizer.git
cd ai-meeting-summarizer

# Install backend dependencies
pip install -r requirements.txt

# Install frontend dependencies
cd frontend
npm install

