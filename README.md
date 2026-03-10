# Business AI Meeting Companion

An AI-powered meeting assistant that transcribes audio recordings and summarizes key points and decisions. Built with OpenAI Whisper, IBM Watson AI, and Hugging Face Gradio. Developed as part of IBM's AI Developer course on Cognitive Class.

## Overview

Consider you're attending a business meeting where all conversations are being captured by an advanced AI application. This application not only transcribes the discussions with high accuracy but also provides a concise summary of the meeting, emphasizing the key points and decisions made.

This project combines three powerful AI technologies:
- **OpenAI Whisper** to transform speech into text
- **IBM Watson AI** to summarize the transcription and extract key points
- **Hugging Face Gradio** as the user interface

## Features

- Upload an audio recording of a meeting
- Automatic speech-to-text transcription using OpenAI Whisper
- AI-generated summary of key points using IBM Watson's LLM (LLaMA2)
- Simple and intuitive web interface powered by Gradio

## Technologies Used

- **Python** — core programming language
- **OpenAI Whisper** — speech-to-text transcription
- **IBM Watson Machine Learning** — LLM for summarization
- **LangChain** — prompt templating and LLM chaining
- **Hugging Face Gradio** — web interface
- **PyTorch** — deep learning framework

## Installation & Setup

1. Create and activate a Python virtual environment:
```bash
pip3 install virtualenv
virtualenv my_env
source my_env/bin/activate
```

2. Install required libraries:
```bash
pip install --force-reinstall "setuptools<70" transformers==4.36.0 torch==2.1.1 gradio==5.23.2 langchain==0.0.343 ibm_watson_machine_learning==1.0.335 huggingface-hub==0.28.1
```

3. Install ffmpeg for audio file processing:
```bash
sudo apt update
sudo apt install ffmpeg -y
```

## Running the App

```bash
python app.py
```

Then visit `http://0.0.0.0:7860` in your browser, upload an audio file, and the app will transcribe and summarize it.

## How It Works

1. The user uploads an audio file through the Gradio interface
2. OpenAI Whisper transcribes the audio into text
3. The transcribed text is passed to IBM Watson's LLaMA2 model via a LangChain prompt template
4. The model returns a concise summary of key points and decisions
5. The summary is displayed in the Gradio text output

## Acknowledgements

- Built as part of the [IBM AI Developer course](https://cognitiveclass.ai/) on Cognitive Class
- Whisper model by [OpenAI](https://github.com/openai/whisper) — released under the MIT License
- LLM powered by [IBM Watson Machine Learning](https://www.ibm.com/watson)
- UI built with [Hugging Face Gradio](https://gradio.app)
