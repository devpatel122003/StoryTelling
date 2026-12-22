# StoryTelling

Flask prototype that narrates short genre stories through PlayHT voice cloning and speech synthesis.

[app.py](app.py) selects a prepared story by genre. Choosing fantasy exercises the default path. The spoken audio comes from a remote service and the text comes from the local story dictionary.

## Local setup

Use Python 3.11 with FFmpeg on PATH for audio conversion. In a fresh virtual environment run `python -m pip install -r requirements.txt`. Copy [.env.example](.env.example) to `.env` or set `USER_ID` and `API_KEY` in your shell for PlayHT authentication. Run `python app.py` and open http://127.0.0.1:5000/ to inspect the interface.

Uploading the multipart field `audio_file` to `POST /upload_audio` starts voice cloning. The story request goes to `POST /generate_story`, where the app selects text and requests speech. Only use recordings with explicit consent for cloning and external processing. Requests can incur charges. Check provider retention and deletion separately if a request fails. Keep the debug server local.
