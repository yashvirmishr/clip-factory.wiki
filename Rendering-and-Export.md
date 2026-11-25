# Rendering and Export

Rendering makes the vertical master inside Clip Factory. Export hands the reel to another editor with the cuts, hooks and captions intact. They are separate operations: a render is a finished MP4, an export is an editable timeline.

## Before you render

1. Trim the clip and save the hook.
2. Check the **Captions** tab for page warnings.
3. Review the frame in the Monitor with the 9:16 guides on.
4. Confirm the source is on a disk that will still be connected while ffmpeg runs.

Only one background job runs at a time. Rendering is queued behind an analysis and blocks another render until it finishes.

## The render

Open **Output** in the Inspector. The render section shows the delivery size, a caption preset, a framing strategy and the encoder once a render exists.

### Caption presets

| Preset | Look |
|---|---|
| **Hormozi** | Heavy Arial Black, large uppercase words with a dark outline; warm white fills to tungsten as each word is spoken. The default. |
| **Box** | Heavy uppercase type in a translucent dark box with no outline; the most legible on busy footage |
| **Karaoke** | Heavier type with a yellow-green sweep fill across each word |
| **Minimal** | Smaller Segoe UI Semibold, sentence case, quiet outline, less visual weight |
| **Landscape** | Smaller sentence-case type with a tighter bottom margin for wide source framing |

Presets are style definitions, not editable templates in the UI. Their colours are fixed in ASS and do not follow the interface theme. Changing a preset's font, size or colour means editing `backend/clipper/render/ass.py`; changing the words means editing the captions, not the render.

The font, size and karaoke mode are shown in the preset tooltip. If the preset service is unavailable, the panel falls back to Hormozi and says so.

Caption pages themselves are grouped elsewhere: at most four words, 22 characters per line, two lines and a 19 characters-per-second ceiling, with a minimum page duration and a split on speech gaps. Those limits are in `CaptionConfig` and are reflected in the warnings on the Captions tab.

### Framing

| Mode | Behaviour |
|---|---|
| **Auto** | Builds a subject-aware 9:16 column, one crop position per shot, with a measured confidence. Falls back to a centred crop when no plan is usable. |
| **Blur pad** | Fits the whole frame inside the vertical canvas over a blurred fill. Nothing is cropped. |
| **Crop** | Centre-crops to fill the canvas. No tracking. |

Auto does not use a face model. It measures motion and skin density on a small grid, then pans linearly between shot centres. It is deliberately one decision per shot rather than a handheld follow, which would wobble on every gesture. This keeps the feature explainable and dependency-free, but it can track a moving background as readily as a person.

### What ffmpeg does

A render is one ffmpeg command:

- seek to the in-point and cut the clip duration;
- build the 1080 × 1920 frame with the chosen framing;
- burn the ASS captions with libass;
- normalise audio to -14 LUFS with a -1.5 dB true-peak ceiling, AAC 192 kbit/s at 48 kHz;
- encode H.264 with `libx264`, or with a hardware encoder only after a test encode passed;
- write a fast-start MP4.

NVENC and AMF are probed and tested. If a hardware encoder disappears or fails during the real encode, the render retries once with `libx264` rather than failing. The encoder chip on a finished render reports which path was used.

### Caching

Renders are cached under the local `renders/` directory. The key includes the clip, caption preset, resolved framing and a digest of the caption pages. Changing the trim or captions produces a different file; pressing **Render again** forces a fresh pass even when a cached file exists.

Changing the hook does not invalidate the MP4, because the hook is not burned into the picture. It is metadata and monitor overlay, not a video layer.

When a render completes, the panel shows the preview, filename, duration, pages, encoder and a download link. **Open** opens the MP4 in the system player.

## Export

The **Handoff** section in Output offers four downloads. They are generated on demand from the current ranked reel.

| Format | File | Use |
|---|---|---|
| **Bundle** | `.zip` | Everything below plus a manifest and any matching renders |
| **OTIO** | `.otio` | Resolve, Premiere with the OTIO adapter, FilmCraft |
| **FCP7 XML** | `.xml` | Native import in Premiere and Resolve |
| **EDL** | `.edl` | CMX 3600 universal fallback; no media, no captions |

The bundle contains:

```text
reel.otio
reel.xml
reel.edl
README.txt
manifest.json
captions/<clip-id>.srt
render/<clip-id>-...mp4   (when a matching render exists)
```

The API can also return a single merged `.srt`; the Output panel does not expose that button.

### Which clips

Export uses **every ranked clip** in the source, in rank order. It does not filter to approved clips. Approvals are a review record and feed the learning loop; they are not an export selection. A clip rejected for this audience will still be in the timeline unless you trim or remove it in the receiving editor.

This is deliberate for handoff work: the editor needs the whole reel and the evidence, not a hidden subset. It is also the most common surprise in the app, so check the clip count before sending the file.

### Media and timecode

The timeline references source media by absolute path. Nothing is copied into the zip. If the source moves, the import shows an offline clip; relink it to the same path and the cut survives. A two-hour VOD inside a zip would be useless as an attachment.

Every format gets its timecodes from the same functions, at the source frame rate. Timecode is non-drop-frame: 29.97 counts at 30 fps and 23.976 at 24 fps. For short clips this is within a frame of the clock and avoids a half-correct drop-frame implementation. Long-form drop-frame workflows are not supported.

Hooks appear as clip names, OTIO markers and EDL comments, not as burned-in text. Captions appear as SRT files next to the timeline, not as a separate subtitle track inside the XML.

### Import advice

Try OTIO first, then FCP7 XML, then EDL. This is the order the bundle README recommends. None of these formats is a guarantee on every NLE version; import one test reel before committing to a delivery workflow.

## Rendered-file locations

Rendered MP4s live in the data directory under `renders/`, and are served from `/api/renders/<filename>`. Export downloads are generated in memory and streamed; they are not stored as files.

---

Next: [Themes](Themes).
