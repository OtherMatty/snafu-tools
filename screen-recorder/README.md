# Screen Recorder

Records a screen or window, with optional microphone audio, bookmarks, and screenshots. Version 3.0.1.

## How to use

1. Open `index.html` in Chrome or Edge (or the live demo). Check that recording is allowed, tell the people nearby, and use practice data.
2. Type a session name. Optionally tick **Also write the video straight to a file as it records** and pick a folder outside a synced drive.
3. Click **Start recording**. Choose the screen or window, tick **Share audio** if it is offered, and allow the microphone.
4. After about 10 seconds, look for the green live confirmation and check that **Captured** keeps growing.
5. Alt+Shift+B (Option+Shift+B on a Mac) bookmarks a moment. Alt+Shift+S takes a screenshot. **Pop out** opens a small always-on-top window in Chrome or Edge 116 or newer.
6. Click **Stop** here, rather than closing the tab. The video (`.webm`), bookmarks (`.md`), and screenshots (`.png`) download. Allow multiple downloads if the browser asks.
7. For a transcript, open the video in [Transcriber](../transcriber/) afterward.

## Privacy

The recording stays on this device. Nothing is uploaded. A copy is also backed up in IndexedDB (`snafutools-screen-recorder`) as it records, so **Recover a recording** can bring back a recent session if the tab crashes.

## Known limits

- Needs Chrome or Edge (`getDisplayMedia` and MediaRecorder).
- A red banner means stop and start again.
- Pop-out controls need document picture-in-picture (Chrome or Edge 116+).
- This page does not transcribe. Use Transcriber on the saved video.
- Sharing a window or screen can include whatever is on it. Use practice data.
