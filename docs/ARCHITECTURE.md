# Architecture

StoryTelling is a single Flask process with one HTML page. There is no database; all state lives in the browser (which question you are on) and in a few temporary files on the server.

## Components

```mermaid
flowchart LR
    subgraph Browser
        UI[index.html<br/>MediaRecorder + Fetch]
    end
    subgraph Server["Flask app (app.py)"]
        R1["/upload_audio"]
        R2["/generate_story"]
        FS[(uploads/ and<br/>combined_audio.wav)]
    end
    PH[Play.ht API v2]

    UI -- answer_N.wav --> R1 --> FS
    UI -- "{genre}" --> R2
    FS --> R2
    R2 -- clone / poll / TTS / delete --> PH
    R2 -- audio/mpeg --> UI
```

## Frontend (`templates/index.html`)

Everything (markup, CSS and JavaScript) is inline in one template. The page moves through four states:

| State | Visible element | Moves on when |
| --- | --- | --- |
| Questions | `#questionContainer` with the record button | Fourth answer uploads successfully |
| Genre choice | `#genreSelection` | A genre button is clicked |
| Loading | `#loading` spinner | `/generate_story` responds |
| Done | `#storyReady` with `<audio>` player | (end) |

Recording flow for each question:

1. Click the mic button: `getUserMedia({audio: true})` starts a `MediaRecorder`.
2. Click again: the recorder stops, chunks are joined into a `Blob`, and posted to `/upload_audio` as `answer_<N>.wav`.
3. On success the next question is shown; after question 4 the genre buttons appear.

Errors (microphone denied, upload failed, generation failed) show in `#error` for 5 seconds.

The four questions are defined in the `questions` array in the script. They exist to get the user talking for long enough to produce a usable voice sample.

## Backend (`app.py`)

| Function | Role |
| --- | --- |
| `index()` | Serves `index.html` |
| `upload_audio()` | Saves the uploaded file to `uploads/<filename>` |
| `generate_story()` | Orchestrates the full pipeline below |
| `clone_voice(path)` | `POST /api/v2/cloned-voices/instant` with the sample; returns the new voice's id |
| `retrieve_voice_id(id)` | `GET /api/v2/cloned-voices` every 5 s until an id is returned |
| `generate_tts(text, voice_id)` | `POST /api/v2/tts/stream`; returns MP3 bytes |
| `delete_cloned_voice(voice_id)` | `DELETE /api/v2/cloned-voices/` |
| `generate_story_text(genre)` | Returns a hardcoded opening line for the genre |

### `generate_story` pipeline

1. Load `uploads/answer_1.wav` to `answer_4.wav` with pydub (ffmpeg decodes whatever format the browser actually recorded), append them, and delete each file.
2. Export the result as `combined_audio.wav`.
3. Clone the voice from that file, then wait for its id.
4. Look up the story text for the chosen genre and send it to TTS.
5. Delete the cloned voice and `combined_audio.wav` (on both success and TTS failure).
6. Return the MP3 bytes with `Content-Type: audio/mpeg`.

The request stays open for the whole pipeline, so its duration depends on how fast Play.ht clones the voice.

## Data and privacy

- Raw answers are deleted right after merging.
- The merged sample is deleted after the request.
- The cloned voice is deleted from Play.ht after TTS. If the process crashes mid-request, the clone and local files may be left behind.

## Known issues

These are visible from reading the code. None are fixed yet; they are listed so contributors know where to start.

| Issue | Where | Effect | Suggested fix |
| --- | --- | --- | --- |
| Story text is static | `generate_story_text` | Every story in a genre is the same single sentence | Generate text with an LLM, optionally using transcribed answers |
| Shared file paths | `upload_audio`, `generate_story` | Concurrent users overwrite each other's answers | Use a per-session folder (e.g. a UUID in a cookie) |
| Unbounded polling | `retrieve_voice_id` | A stuck clone hangs the request forever | Add a max attempt count and return an error |
| `json_response[0]` on an empty list | `retrieve_voice_id` | `IndexError` if Play.ht returns no voices | Check the list length first |
| Unsanitized filename | `upload_audio` | A crafted filename could write outside `uploads/` | `werkzeug.utils.secure_filename` and an allow-list of `answer_1..4` |
| Missing answer files | `generate_story` | Calling it before all 4 uploads raises a 500 | Check files exist and return 400 |
| File handle not closed | `clone_voice` | Leaks a file descriptor per request | Use `with open(...)` |
| Gunicorn default timeout (30 s) | `Dockerfile` | Long clones get the worker killed | Add `--timeout 180` |
| Unused code and deps | `static/style.css`, `scipy`, `sounddevice`, `playsound` | Larger image, confusing to readers | Remove or use them |
