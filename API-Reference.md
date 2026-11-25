# API Reference

The API is a local FastAPI service. It is unversioned, unauthenticated, and intended for the bundled frontend, the desktop shell, and local scripting on the same machine.

Base URL: `http://127.0.0.1:8756/api` in development and with `scripts/run.cmd`.

## Conventions

- Request and response bodies are JSON unless noted.
- Errors use FastAPI's `{"detail": "..."}` envelope with a 4xx or 5xx status.
- Long operations return a job immediately; poll `GET /api/jobs/{id}`. There is no WebSocket or SSE.
- A completed job exposes its result as `analysis`, regardless of whether it was an analysis, a download or a render.
- There is one worker. A second long request queues.

### Job shape

```json
{
  "id": "1710000000000-12",
  "kind": "analyze",
  "status": "running",
  "stage": "score",
  "pct": 0.62,
  "detail": "judging 10 of 14 candidates",
  "error": "",
  "created_at": 1710000000.0,
  "updated_at": 1710000002.4,
  "elapsed": 2.4
}
```

`status` is `queued`, `running`, `done` or `error`. `pct` is 0–1. On success, the result is attached to the job response as `analysis`.

## System

| Method | Path | Returns |
|---|---|---|
| GET | `/api/health` | `ok`, version, data dir, busy flag, llama URL, whisper path |
| GET | `/api/hardware?refresh=false` | Hardware profile, tier advice, model recommendations |
| GET | `/api/ffmpeg` | libass availability and hardware encoder availability |

`/api/ffmpeg` calls ffmpeg directly on every request. It reports `available: true` when the ffmpeg build has the `ass` filter, which is the libass requirement for burning captions.

## Sources

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/sources` | List sources with `analyzed`, `clip_count` and `reel_quality` |
| POST | `/api/sources` | Register a local path synchronously |
| POST | `/api/sources/url` | Download an HTTP(S) VOD as a job |
| POST | `/api/demo` | Generate and register the demo stream |
| GET | `/api/sources/{id}` | One source |
| GET | `/api/media/{id}` | Stream the source file |
| GET | `/api/sources/{id}/chat` | Chat coverage and origin |
| POST | `/api/sources/{id}/chat/fetch` | Fetch Twitch chat replay as a job |
| POST | `/api/sources/{id}/analyze` | Run analysis as a job |
| GET | `/api/jobs` | The 20 most recent jobs |
| GET | `/api/jobs/{id}` | One job and its result |
| GET | `/api/sources/{id}/analysis` | The stored analysis, or 404 |
| GET | `/api/sources/{id}/peaks?buckets=1400` | Min/max peak envelope, 50–4000 buckets |

### Register a local source

```bash
curl -X POST http://127.0.0.1:8756/api/sources \
  -H "Content-Type: application/json" \
  -d '{"path": "C:/media/stream.mp4", "name": "Stream"}'
```

Returns a `SourceInfo`. This route does not download; the path must exist. A URL input is rejected unless you use `/api/sources/url`.

### Import a URL

```bash
curl -X POST http://127.0.0.1:8756/api/sources/url \
  -H "Content-Type: application/json" \
  -d '{"path": "https://www.twitch.tv/videos/123456789"}'
```

Returns a job. Requires `yt-dlp`; otherwise 409 with an install hint. Playlists are refused by the fetcher.

### Analyze

```bash
curl -X POST http://127.0.0.1:8756/api/sources/<source-id>/analyze \
  -H "Content-Type: application/json" \
  -d '{"limit": 10, "force": false}'
```

| Field | Type | Meaning |
|---|---|---|
| `subtitle_path` | string? | Path to an SRT/VTT file. Used only when no whisper backend is available, and not when a transcript artifact already exists. |
| `chat_path` | string? | Use a local chat dump |
| `limit` | int | Number of clips requested from selection; default 10 |
| `force` | bool | Ignore the cached analysis result and run the pipeline again. Reuses `artifacts/<source-id>/transcript.json`; delete that file to change ASR output. |

Returns a job. The finished analysis is on `job.analysis` and is also persisted for `GET /analysis`.

### Analysis shape

```text
AnalysisResult
  source          SourceInfo
  candidates      ClipCandidate[]
  asr_backend     string
  llm_backend     string
  duration_s      number
  reel_quality    number (0-1)
  warnings        string[]
```

Each candidate carries `id`, `rank`, `start`, `end`, `text`, `words`, `signals`, `features`, `gates`, `scorecard`, `llm`, `fused`, `final`, `caption_pages` and `blocked`. `llm` can be null on an unscored candidate.

## Clips

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/sources/{sid}/clips/{cid}` | One candidate |
| GET | `.../captions` | Generated or edited caption pages and stats |
| PUT | `.../captions` | Save a manual caption pass |
| DELETE | `.../captions` | Discard manual pages and regroup from words |
| POST | `.../decision` | Approve, reject or undo |
| POST | `.../hook` | Set the hook text |
| POST | `.../trim` | Set in/out points |
| GET | `.../framing` | The auto-framing plan without rendering |

### Decision

```json
{ "action": "reject", "reason": "boring" }
```

`action` must be `approve`, `reject` or `undo`. Rejection reasons are free text; the UI offers `boring`, `confusing`, `cut off`, `spoiler`, `off topic`, `duplicate` and `unspecified`. The response includes the learner state and, when a decision was recorded, the learning outcome.

`undo` is accepted for client convenience. It does not delete the earlier decision row from the append-only log.

### Hook

```json
{ "hook": "The part nobody warns you about" }
```

Requires a scored candidate (`llm` present). The edit is recorded in `hook_edits`, applied to the analysis and reflected in the profile state.

### Trim

```json
{ "start": 142.5, "end": 187.0 }
```

Either edge can be omitted. The server clamps to the source, enforces a 5-second minimum, re-cuts words, rebuilds text, re-runs gates and rebuilds the scorecard. Caption pages are cleared and regenerated from the new word set.

### Captions

`PUT` takes a page array of caption words:

```json
{
  "pages": [
    [
      { "text": "The", "start": 0.0, "end": 0.18 },
      { "text": "first", "start": 0.18, "end": 0.46 }
    ]
  ]
}
```

The server re-groups the words under the configured line, word, CPS and duration limits. Invalid words or pages return 400. This route exists because the UI caption editor is read-only; it is the supported way to script a caption change.

### Framing

Returns the planned crop width, source dimensions, confidence and knots for the `auto` strategy. It does not render. A clip with no usable plan reports that the render will fall back to centre crop.

## Rendering and export

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/render/presets` | The five caption style summaries |
| POST | `/api/sources/{sid}/clips/{cid}/render` | Queue a render |
| GET | `/api/renders/{filename}` | Serve a rendered MP4 |
| GET | `/api/sources/{sid}/export?format=bundle` | Download a handoff |

### Render

```json
{ "preset": "hormozi", "framing": "auto", "force": false }
```

Returns a job. `framing` is `auto`, `blur` or `crop`. `force` skips the cached MP4. A fresh result includes `url`, `filename`, `duration`, `bytes`, `pages`, `style`, `framing`, `encoder`, `crop` and `cached: false`. A cache hit returns `url`, `filename`, `duration`, `style`, `framing`, `crop` and `cached: true`, without encoder or page count.

### Export

`format` is `bundle`, `otio`, `fcpxml`, `edl` or `srt`. The response is a file attachment. `bundle` includes `reel.otio`, `reel.xml`, `reel.edl`, `README.txt`, `manifest.json`, per-clip SRT files and any existing renders for exported clips.

Exports include every ranked clip, not only approved clips. A source without a ranked clip returns 409.

## Models

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/models` | Manifest, install state, active model, fit |
| POST | `/api/models/{id}/download` | Download as a job |
| POST | `/api/models/{id}/activate` | Activate a downloaded model |

Activation persists in `config.json` and survives restart. A model that is not installed returns 409; an unknown id returns 404.

## Learning

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/learn/state` | Decision counts, threshold progress, gate and style profile |
| POST | `/api/learn/profile/refresh` | Rebuild the style profile |
| GET | `/api/learn/export` | JSONL dataset of decisions |

The export is `application/jsonl`. It is generated from the local decision log and is not automatically uploaded anywhere.

## Errors

| Status | Typical cause |
|---|---|
| 400 | Unknown export format, invalid decision action, malformed caption pages, not an HTTP(S) URL |
| 404 | Source, clip, job, render or model not found; analysis or peaks not built |
| 409 | URL import without yt-dlp, no ranked clips to export, model not downloaded |
| 500 | ffmpeg missing, malformed peaks artifact, demo generation failure |

ffmpeg failures inside a render job are reported on the job's `error` field, not as HTTP 500, because the request only queued the work.

## Not in the API

There is no authentication, user model, project lock, webhook, batch render endpoint or streaming progress channel. The app is designed to be the only client on a loopback interface.

---

Next: [Development](Development).
