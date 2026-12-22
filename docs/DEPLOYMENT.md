# Deployment

## Docker

The `Dockerfile` uses `python:3.11-slim`, installs `ffmpeg` (needed by pydub) and `portaudio19-dev` (needed to build `sounddevice`), installs the Python requirements, and starts Gunicorn on port 8000 with 4 workers.

```bash
docker build -t storytelling .
docker run --rm -p 8000:8000 --env-file .env storytelling
```

### Raise the worker timeout

Gunicorn kills a worker whose request takes longer than **30 seconds** by default. `/generate_story` waits for Play.ht to finish cloning a voice, which can take longer than that. The Dockerfile sets `--graceful-timeout 120`, but that only applies during restarts, not to slow requests.

If stories fail with `WORKER TIMEOUT` in the logs, override the command:

```bash
docker run --rm -p 8000:8000 --env-file .env storytelling \
  gunicorn --bind 0.0.0.0:8000 --workers 4 --timeout 180 app:app
```

### Use one worker unless you fix shared files

All requests read and write the same `uploads/answer_N.wav` files. With several workers (or several users) the files can be overwritten mid-flow. For a demo, `--workers 1 --threads 4` is safer.

## Hosting on a PaaS (Render, Railway, Fly.io, etc.)

1. Create a web service from this repository using the Dockerfile.
2. Set `USER_ID` and `API_KEY` as environment variables in the dashboard.
3. Expose port `8000`.
4. Make sure the service is served over **HTTPS**; browsers block microphone access on plain HTTP (except `localhost`).
5. Raise the request timeout on the platform as well as in Gunicorn, if the platform has one.

The filesystem on most PaaS containers is ephemeral, which is fine here: files only need to live for the length of one story.

## Running without Docker

```bash
pip install -r requirements.txt
gunicorn --bind 0.0.0.0:8000 --workers 1 --timeout 180 app:app
```

`python app.py` starts Flask's development server with `debug=True`. Do not use it in production.
