# Transcriber

Turns an audio or video recording into a Markdown transcript with a time at the start of each paragraph. Speech-to-text uses Whisper through transformers.js, in the browser. Version 1.1.1.

## How to use

1. Open `index.html` in Chrome or Edge (or the live demo).
2. Drop a recording on the box, or click **Browse…**. MP4, MOV, M4A, MP3, WAV, WebM, MKV, AAC, OGG/Opus, and FLAC are accepted.
3. Leave the model on **Standard** (Whisper base.en) for long sessions. Pick **Best** (Whisper small.en) for a short or hard-to-hear clip.
4. Click **Transcribe** and keep the tab open.
5. Click **Download .md**. A new paragraph starts when the speaker pauses (default 1.5 seconds).

## Privacy

The recording is transcribed inside the browser and is not uploaded. The page loads `@huggingface/transformers` 4.3.1 from jsDelivr, and the first run downloads the Whisper model (about 80 MB for base.en, about 250 MB for small.en). After that, the model stays in the browser cache.

## Known limits

- The first run needs a network connection for the library and the model. Later runs can work from cache.
- Long recordings, including 2–3 hour meetings, are read in small pieces. A one-hour session uses roughly 1 GB of memory. Close other heavy tabs.
- Long files need WebCodecs, so use Chrome or Edge.
- Machine transcripts misspell names and jargon. Check anything important.
- A file with no audio track, or a codec the browser cannot decode, will fail. Export as MP4, M4A, or MP3 and try again.
