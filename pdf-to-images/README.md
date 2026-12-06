# PDF to Images

Renders the pages of one PDF as JPG or PNG files, and can also rebuild those images into a printable PDF. Version 1.0.1.

## How to use

1. Open `index.html` in Chrome or Edge (or the live demo).
2. Drop one PDF on the box, or click **Browse…**. The page count shows right away.
3. Pick JPG or PNG, a resolution (Print · 200 DPI is the default), and an optional page range such as `1-10` or `1-3,5,8-12`. Leave the range blank for every page.
4. Leave **Also make a printable PDF** checked if you want one image-only PDF for the printer.
5. Click **Convert to images**. Five or fewer pages download as separate files. More than five come as one ZIP.

## Privacy

Everything runs locally in the browser. Your PDF is not uploaded. Works offline in Chrome and Edge.

## Known limits

- A PDF that needs a password just to open cannot be opened. Files that open normally but block printing or copying still render.
- The rebuilt printable PDF is image-only. Text is not selectable.
- Pages render one at a time. Keep the tab open. High DPI on a long PDF uses more memory.
