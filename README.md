# StoryTelling

Flask prototype that narrates short genre stories through PlayHT voice cloning and speech synthesis.

[app.py](app.py) selects a prepared story by genre. Choosing fantasy exercises the default path. The spoken audio comes from a remote service and the text comes from the local story dictionary.

## Local setup

Use Python 3.11 with FFmpeg on PATH for audio conversion. In a fresh virtual environment run `python -m pip install -r requirements.txt`. Copy [.env.example](.env.example) to `.env` or set `USER_ID` and `API_KEY` in your shell for PlayHT authentication. Run `python app.py` and open http://127.0.0.1:5000/ to inspect the interface.

## Start with the browser or the API

| Goal | Guide |
| --- | --- |
| Record a story | [Browser template](templates/) and [client assets](static/) |
| Submit the four recordings using HTTP | [API examples](docs/API.md) |
| Understand local files and provider calls | [Architecture](docs/ARCHITECTURE.md) |
| Check container startup and timeouts | [Deployment](docs/DEPLOYMENT.md) |
| Diagnose missing clips or failed synthesis | [Troubleshooting](docs/TROUBLESHOOTING.md) |

## Check the interface without sending audio

After startup, request the home page locally.

```sh
curl -fsS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:5000/
```

A 200 response confirms that Flask can render the interface. It leaves audio decoding, microphone permissions and provider access untested. To diagnose a failed narration, first check that all four numbered files exist before the generation request. After a partial failure, inspect the upload directory again before retrying because some inputs may already have been consumed.

## Recording lifecycle

1. Each POST to `/upload_audio` saves the multipart field `audio_file` under its submitted filename and returns the filename. The next step expects four files named `answer_1.wav` through `answer_4.wav` in `uploads/`.
2. A POST to `/generate_story` with `{"genre":"fantasy"}` combines the clips and deletes each input as it goes. It then requests cloning and speech synthesis. A successful response contains MPEG audio.
3. The handler attempts to delete the remote voice and combined recording. Check provider retention separately after failures. Only use recordings with explicit consent for cloning and external processing. Requests can incur charges.

Keep the debug server local. Concurrent sessions share filenames and can overwrite each other’s recordings. The [Dockerfile](Dockerfile) runs Gunicorn on port 8000. For a single-user preview, build with `docker build -t story-local .` and run `docker run --rm --env-file ../story.env -p 127.0.0.1:8000:8000 story-local`. Keep secrets and recordings outside the build context.
