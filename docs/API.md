# HTTP API

The app exposes three routes. All are used by the bundled frontend; you can also call them directly.

## `GET /`

Returns the single-page UI (`templates/index.html`).

## `POST /upload_audio`

Saves one recorded answer to `uploads/`.

**Request:** `multipart/form-data`

| Field | Type | Notes |
| --- | --- | --- |
| `audio_file` | file | The frontend names it `answer_1.wav` to `answer_4.wav`. `/generate_story` expects exactly these four names. |

**Response:** `200 OK`

```json
{ "filename": "answer_1.wav" }
```

**Example**

```bash
curl -F "audio_file=@my_answer.wav;filename=answer_1.wav" http://127.0.0.1:5000/upload_audio
```

## `POST /generate_story`

Merges the four uploaded answers, clones the voice, and returns the narrated story.

**Request:** `application/json`

```json
{ "genre": "fantasy" }
```

| Field | Values | Default |
| --- | --- | --- |
| `genre` | `fantasy`, `scifi`, `mystery`, `romance` | `fantasy`. Any other value gets a generic "Once upon a time..." line. |

**Responses**

| Status | Body | When |
| --- | --- | --- |
| `200` | MP3 bytes, `Content-Type: audio/mpeg` | Success |
| `500` | `{"error": "Voice cloning initiation failed"}` | Play.ht rejected the clone request (bad credentials, sample too short, quota) |
| `500` | `{"error": "TTS generation failed"}` | Play.ht text-to-speech failed |
| `500` | HTML error page | One of `uploads/answer_1..4.wav` is missing |

**Example**

```bash
# after uploading answer_1.wav ... answer_4.wav
curl -X POST http://127.0.0.1:5000/generate_story \
  -H "Content-Type: application/json" \
  -d '{"genre":"mystery"}' \
  --output story.mp3
```

> The four answer files are deleted during this call, so you need to upload them again before generating another story.

## External calls (Play.ht v2)

Every request sends `X-USER-ID: $USER_ID` and `AUTHORIZATION: $API_KEY`.

| Step | Method and path |
| --- | --- |
| Clone | `POST https://api.play.ht/api/v2/cloned-voices/instant` (form field `sample_file`, `voice_name=user_cloned_voice`) |
| Wait for voice | `GET https://api.play.ht/api/v2/cloned-voices` |
| Speak | `POST https://api.play.ht/api/v2/tts/stream` (`{"text", "voice"}`) |
| Clean up | `DELETE https://api.play.ht/api/v2/cloned-voices/` (`{"voice_id"}`) |
