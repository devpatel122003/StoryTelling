# Troubleshooting

### Python 3.13: `ModuleNotFoundError: pyaudioop`

pydub imports the standard library `audioop` module, which was removed in Python 3.13. Either use Python 3.11 or 3.12, or install the backport:

```bash
pip install audioop-lts
```

### `FileNotFoundError: ffmpeg` / `Couldn't find ffprobe`

pydub calls ffmpeg to decode the browser recordings. Install it:

- macOS: `brew install ffmpeg`
- Ubuntu/Debian: `sudo apt-get install ffmpeg`
- Windows: download from <https://ffmpeg.org/download.html> and add the `bin` folder to `PATH`

### `pip install` fails on `sounddevice` or `PyAudio`

`sounddevice` needs the PortAudio library. On Debian/Ubuntu: `sudo apt-get install portaudio19-dev`. The app itself does not import `sounddevice`, so you can also remove it from `requirements.txt`.

### "Error accessing microphone. Please check your permissions."

- Allow microphone access in the browser's site settings.
- The page must be served from `localhost` or over HTTPS.

### "Error generating story. Please try again."

Check the server logs. Common causes:

| Log message | Cause |
| --- | --- |
| `Voice cloning failed with status code: 401` / `403` | Wrong `USER_ID` or `API_KEY`, or the plan does not include voice cloning |
| `Voice cloning failed with status code: 400` | Sample too short or unreadable; give longer answers |
| `FileNotFoundError: uploads/answer_N.wav` | Not all four answers were uploaded, or another user's request already consumed them |
| `WORKER TIMEOUT` (Gunicorn) | Cloning took longer than 30 s; see [DEPLOYMENT.md](DEPLOYMENT.md#raise-the-worker-timeout) |
| `TTS generation failed` | Play.ht TTS error or quota exhausted |

### The page hangs on "Crafting your story..."

`retrieve_voice_id` polls Play.ht forever until the voice is ready. Look for repeated `Voice ID retrieval failed` warnings in the logs, and check your Play.ht dashboard.
