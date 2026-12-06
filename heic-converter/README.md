# HEIC Converter

Converts HEIC photos to JPG and copies EXIF (date, camera, GPS, and the rest) into each JPG. Orientation is normalized so a photo is not rotated twice. Version 1.0.1.

## How to use

1. Open `index.html` in Chrome or Edge (or the live demo).
2. Drop HEIC files on the box, or click **Browse…**.
3. Click **Convert to JPG**. Photos convert one at a time.
4. Five or fewer files download as separate JPGs. More than five download as one ZIP named like `Snafu Tools HEIC - YYYY-MM-DD.zip`.

## Privacy

Everything runs locally in the browser. Your photos are not uploaded. Works offline in Chrome and Edge.

## Known limits

- Comfortable with about 40 photos at a time. There is no hard cap, but a very large batch uses a lot of memory.
- A HEIC that holds several images converts the primary image.
- Keep the tab open until the downloads finish.
