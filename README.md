# StoryTelling: Voice Story Generator

A small Flask web app that records your voice in the browser, clones it with the [Play.ht](https://play.ht) API, and reads a short story back to you **in your own voice**.

You answer four spoken questions, pick a genre, and a few moments later an audio player appears with the story narrated by the cloned voice. The cloned voice is deleted from Play.ht as soon as the audio is generated.

![Python](https://img.shields.io/badge/python-3.11-blue)
![Flask](https://img.shields.io/badge/flask-3.0-lightgrey)
![Docker](https://img.shields.io/badge/docker-ready-2496ED)

---

## Table of contents

- [How it works](#how-it-works)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [Running with Docker](#running-with-docker)
- [Documentation](#documentation)
- [Known limitations](#known-limitations)
- [Roadmap ideas](#roadmap-ideas)

---

## How it works

```mermaid
sequenceDiagram
    participant U as Browser
    participant F as Flask app
    participant P as Play.ht API

    loop 4 questions
        U->>U: Record answer (MediaRecorder)
        U->>F: POST /upload_audio (answer_N.wav)
        F->>F: Save to uploads/
    end
    U->>F: POST /generate_story {genre}
    F->>F: Merge 4 answers into combined_audio.wav (pydub + ffmpeg)
    F->>P: Create instant cloned voice
    F->>P: Poll until voice id is ready
    F->>P: Text-to-speech with cloned voice
    P-->>F: MP3 audio
    F->>P: Delete cloned voice
    F-->>U: audio/mpeg stream
    U->>U: Play story in <audio> player
```

1. The page asks four questions ("What is your name?", "Where are you from?", and so on). Each answer is recorded in the browser and uploaded.
2. The answers are only used as **voice samples**. Their content is not transcribed or used in the story.
3. When you choose a genre, the server stitches the four recordings into one sample, sends it to Play.ht's instant voice cloning endpoint, and waits for the voice to be ready.
4. The server sends the story text to Play.ht text-to-speech using the new voice and streams the MP3 back to the browser.
5. Temporary files and the cloned voice are removed.

A deeper walkthrough is in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Features

- In-browser recording with the MediaRecorder API, no plugins
- Guided four-question flow to collect enough speech for a voice clone
- Four genres: Fantasy, Sci-Fi, Mystery, Romance
- Narration in the user's own cloned voice via Play.ht
- Cleanup of uploaded answers, the merged sample, and the cloned voice after each run
- Dockerfile with ffmpeg included, served by Gunicorn

## Tech stack

| Layer | Tools |
| --- | --- |
| Backend | Python 3.11, Flask 3, Gunicorn |
| Audio processing | pydub, ffmpeg |
| Voice cloning and TTS | Play.ht API v2 |
| Frontend | HTML, CSS, vanilla JavaScript (MediaRecorder, Fetch) |
| Deployment | Docker |

## Project structure

```
StoryTelling/
├── app.py              # Flask app: routes, Play.ht calls, audio merging
├── templates/
│   └── index.html      # Single-page UI (markup, styles and JS inline)
├── static/
│   └── style.css       # Older stylesheet, not referenced by index.html
├── requirements.txt    # Python dependencies
├── Dockerfile          # Python 3.11 slim + ffmpeg + Gunicorn
├── .env.example        # Template for Play.ht credentials
└── docs/               # Architecture, API, deployment, troubleshooting
```

## Quick start

**Prerequisites**

- Python **3.11** (3.12 also works). Python 3.13+ removed the `audioop` module that pydub needs; see [Troubleshooting](docs/TROUBLESHOOTING.md#python-313-modulenotfounderror-pyaudioop).
- [ffmpeg](https://ffmpeg.org/download.html) on your `PATH`
- A Play.ht account with API access (User ID and secret key)

**Install and run**

```bash
git clone https://github.com/devpatel122003/StoryTelling.git
cd StoryTelling
python3.11 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env             # then fill in USER_ID and API_KEY
python app.py
```

Open <http://127.0.0.1:5000>, allow microphone access, and answer the questions.

> Browsers only allow microphone access on `localhost` or over HTTPS. If you open the app from another device on your network, serve it over HTTPS.

## Configuration

The app reads two environment variables (from the shell or a `.env` file):

| Variable | Description |
| --- | --- |
| `USER_ID` | Your Play.ht user ID, sent as the `X-USER-ID` header |
| `API_KEY` | Your Play.ht secret key, sent as the `AUTHORIZATION` header |

Never commit your `.env` file. It is listed in `.gitignore`.

## Running with Docker

```bash
docker build -t storytelling .
docker run --rm -p 8000:8000 --env-file .env storytelling
```

Then open <http://localhost:8000>. See [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) for hosting notes, including why you should raise Gunicorn's worker timeout.

## Check the interface without sending audio

After startup, request the home page locally.

```sh
curl -fsS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:5000/
```

A 200 response confirms that Flask can render the interface. It leaves audio decoding, microphone permissions and provider access untested. To diagnose a failed narration, first check that all four numbered files exist before the generation request. After a partial failure, inspect the upload directory again before retrying because some inputs may already have been consumed.

## Documentation

| Doc | What it covers |
| --- | --- |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Request flow, frontend state machine, backend functions |
| [docs/API.md](docs/API.md) | HTTP endpoints, request and response formats |
| [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) | Docker, Gunicorn settings, hosting on a PaaS |
| [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | Common errors and fixes |

## Known limitations

This started as a prototype, so a few things are worth knowing before you build on it:

- **Story text is a fixed one-line opener per genre** (see `generate_story_text` in `app.py`). It is not generated by a language model, and the spoken answers do not influence the story.
- **Single user at a time.** All users share the same `uploads/answer_1..4.wav` and `combined_audio.wav` paths, so two people recording at once will overwrite each other.
- **No timeout on voice cloning.** `retrieve_voice_id` polls every 5 seconds with no upper limit.
- **Uploaded filenames are not sanitized** before being written to disk.
- **Recordings are labelled `.wav` but are usually WebM/Opus or Ogg** (whatever the browser's MediaRecorder produces). ffmpeg detects the real format, so this works, but the extension is misleading.

Details and suggested fixes are in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#known-issues).

## Roadmap ideas

- Generate the story with an LLM and use the transcribed answers (name, hometown, hobby, memory) as story details
- Per-session upload folders so multiple users can use the app at once
- A timeout and progress updates while the voice is cloning
- Cache cloned voices for a session instead of re-cloning for every story

## Author

**Dev Patel** · [GitHub](https://github.com/devpatel122003) · [LinkedIn](https://linkedin.com/in/devpatel122003)
