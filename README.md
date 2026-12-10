# Screen recorder

A screen recorder that runs entirely in a browser page. It captures a screen, window or tab with `getDisplayMedia`, adds microphone and system audio and an optional webcam, records with `MediaRecorder`, and converts the recording to MP4 in the page with ffmpeg.wasm. Each page is a single HTML file with inline CSS and JavaScript; there is no build step and no server code.

The repository holds two versions of the page:

- `index.html` is served at the repository root and is live at https://gpl-gpl-gpl.github.io/screen-recorder/. It draws the webcam into the recorded frames and loads ffmpeg.wasm from a CDN.
- `index-v1.html` is the earlier version. It adds pause and resume, a floating Picture-in-Picture webcam window and live transcription, and loads the ffmpeg.wasm build vendored in `vendor/ffmpeg/`.

## What it does

Both pages:

- Record the screen, window or tab chosen in the browser's share picker, with system audio and microphone as options.
- Mix system audio and microphone into a single audio track.
- Show an elapsed-time counter, and stop when the browser's own "Stop sharing" control is used.
- Offer the recording as WebM straight away, and as MP4 (H.264 video, AAC audio) after an in-page conversion that reports its progress.
- Keep recording the screen when the microphone or camera is refused. A cancelled share picker shows an error and leaves the controls ready.

`index.html`:

- Draws the webcam into the bottom-right corner of every recorded frame as a rounded, bordered inset, so it is part of the file whatever surface was shared.
- Shows the composited frames as a live preview while recording.

`index-v1.html`:

- Pauses and resumes the recording.
- Shows the webcam in a draggable, resizable panel and asks the browser to move it into a Picture-in-Picture window, with a Pop out / Bring back button. The recording includes the webcam only when that window is visible on the captured surface.
- Transcribes speech into a draggable panel while recording.
- Lets an MP4 conversion be cancelled by clicking its button again, and saves the raw WebM if conversion fails.

## How it works

- **Capture.** The page calls `getDisplayMedia` first, then `getUserMedia` for microphone and camera in parallel. Each optional source can fail without stopping the others.
- **Audio mixing.** `MediaRecorder` records one audio track, so when system audio and microphone are both present, each is connected as a `MediaStreamAudioSourceNode` to one `MediaStreamAudioDestinationNode` in an `AudioContext`, and that node's track is recorded.
- **Compositing (`index.html`).** The screen and webcam streams play in detached `<video>` elements. A 2D canvas sized to the shared surface draws the screen on `requestAnimationFrame`, limited to 30 fps, then the webcam clipped to a rounded rectangle. `canvas.captureStream(30)` supplies the recorded video track.
- **Recording.** `MediaRecorder` writes WebM in one-second chunks, preferring VP9 with Opus, then VP8 with Opus, then the browser default.
- **MP4 conversion.** ffmpeg.wasm loads on the first MP4 request. `index.html` imports `@ffmpeg/ffmpeg` 0.12.10 and `@ffmpeg/util` 0.12.1 from esm.sh and fetches `@ffmpeg/core` 0.12.10 from unpkg as blob URLs. `index-v1.html` loads the same-origin files in `vendor/ffmpeg/`: the wrapper and its worker chunk, `ffmpeg-core.js` and `ffmpeg-core.wasm`. Both encode with `libx264` and `aac` at 192 kb/s and pass `-movflags +faststart`, which puts the MP4 index at the start of the file. `index.html` uses preset `veryfast` at CRF 20; `index-v1.html` uses `ultrafast` at CRF 23 with `yuv420p`.
- **Transcription (`index-v1.html`).** The Web Speech API's `SpeechRecognition` runs with continuous and interim results in US English and is restarted whenever it ends. Each new interim result is matched against the previous one with a longest-common-subsequence pass, so only words that changed are added to or removed from the panel.

The vendored ffmpeg.wasm core is a GPL build; see `THIRD_PARTY_NOTICES.md`.

## Run it

Serve the folder over HTTP: `index-v1.html` fetches `vendor/ffmpeg/` at run time, and the capture APIs need a secure context such as `localhost`. With Python installed:

```
python -m http.server 8787 --bind 127.0.0.1
```

Then open http://127.0.0.1:8787/ for `index.html`, or http://127.0.0.1:8787/index-v1.html.

## Tests

The Playwright tests in `tests/` run in Chromium and load `index-v1.html` only; `index.html` has no tests. Playwright starts the same Python server on port 8787 before the run.

```
npm install
npx playwright install chromium
npm test
```

`npm run test:headed` runs the same tests in a visible browser.

- `tests/screen-recorder.spec.js` replaces the media stack with fakes (`getDisplayMedia`, `getUserMedia`, `MediaRecorder`, `AudioContext`, `SpeechRecognition`, Picture-in-Picture, object URLs and downloads) and injects a fake ffmpeg through `window.__SCREEN_RECORDER_TEST_FFMPEG__`. Its ten tests cover the initial control state with the annotation UI hidden; recording with system audio, microphone and webcam, including track cleanup; pause and resume; a cancelled share picker; a refused webcam; transcription starting and its panel hiding on stop; the MP4 arguments (`libx264`, `aac`, `+faststart`, `ultrafast`) and removal of temporary files; the raw WebM download; cancelling a stalled conversion; and the raw-file fallback when conversion fails.
- `tests/ffmpeg-loader.spec.js` loads the real vendored ffmpeg.wasm through `window.loadFfmpeg()` and checks that it exposes `writeFile`, `exec` and `readFile` with no console errors.

## Status and limits

- Screen capture with `getDisplayMedia` is a desktop-browser API. `index.html` checks for it, for `MediaRecorder` and for canvas capture, and shows a message when one is missing.
- System audio is recorded only when the share picker offers it. In Chromium-based browsers that is tab audio, plus whole-screen audio on Windows and ChromeOS.
- `index.html` draws frames on `requestAnimationFrame`, which browsers pause in hidden tabs, so the recorder page should stay visible while recording.
- `index.html` has no pause control, and its MP4 conversion needs network access to reach the CDNs.
- Transcription in `index-v1.html` needs a browser that implements `SpeechRecognition`. It is shown only during recording and is not saved with the file.
- ffmpeg.wasm runs single-threaded and keeps the input and output files in memory, so the length of a recording that can be converted to MP4 is bounded by available memory.
- `index-v1.html` also contains an annotation editor (text, arrow, box, highlight and pen tools with colors, a per-annotation display duration, undo and clear) and an export path that re-records the video with annotations and the transcript drawn in. This build hides the editor with CSS and nothing reveals it, so it cannot be reached from the interface.
- `index-v1.html` defines a canvas compositor for the webcam but does not call it; it records the screen track directly.
