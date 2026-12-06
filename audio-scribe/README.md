# Audio Scribe

Records the microphone and saves an audio file plus a Markdown notes file with markers. Version 3.0.1.

## How to use

1. Open `index.html` in Chrome or Edge (or the live demo). Get permission to record, and tell the people nearby.
2. Type a session name. Click **Test** and talk: the level meter should move.
3. Click **Start recording** and allow the microphone. After about 10 seconds you should see that recording is live, and **Captured** keeps growing (about 15 MB per hour).
4. Press Alt+Shift+M (Option+Shift+M on a Mac) to drop a marker. **Pause** covers breaks. **Pop out** opens a small always-on-top window in Chrome or Edge 116 or newer.
5. Click **Stop**. Downloads gets the audio (usually `.webm`) and a Notes & Markers `.md` file.
6. For a transcript, open the audio in [Transcriber](../transcriber/) afterward.

## Privacy

Recording, markers, and notes stay in this browser. Nothing is uploaded. While you record, pieces are backed up in IndexedDB (`snafutools-audio-scribe`) so a crash can be recovered from **Recover a recording**.

## Known limits

- Needs a microphone and Chrome or Edge. Other browsers show that they cannot record.
- Keep the tab open and the computer plugged in for a long session.
- A red banner means stop and start again; that take did not capture audio.
- Pop-out controls need document picture-in-picture (Chrome or Edge 116+).
- The Markdown file points you at Transcriber. This page does not transcribe by itself.
