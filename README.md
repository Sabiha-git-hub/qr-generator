# QR Code Generator

A lightweight, browser-based QR code generator. No installation, no backend — just open `index.html` in any browser and start generating.

---

## How to Run

1. Download or clone this project folder.
2. Double-click `index.html` to open it in your browser.
3. That's it — everything runs locally in the browser.

---

## Features

### Generate QR Codes
- Type or paste any **text or URL** into the input box.
- Click **Generate QR Code** (or press `Cmd+Enter` / `Ctrl+Enter`).
- A QR code appears instantly in the preview area below.

### Custom Colors
- **Foreground** — the color of the QR code dots (default: black).
- **Background** — the color of the QR code background (default: white).
- Use the color pickers to choose any combination.

### Adjust Size
- Use the **size slider** to set the output size from 128px to 512px.
- The current size is shown as you drag.

### Download as PNG
- After generating, click **Download PNG** to save the QR code as an image file.
- The filename is automatically generated from your input text.

### History
- The last **10 unique** QR codes you generated are saved automatically.
- History persists between browser sessions (stored in `localStorage`).
- Click any history item to **reload it** into the editor.
- Click **Download** on a history item to re-download that QR code.
- Click **Clear all** to wipe the history.

---

## File Structure

```
Amity/
├── index.html    # The entire application — HTML, CSS, and JavaScript in one file
└── README.md     # This file
```

---

## How It Works (Technical Overview)

| Part | Details |
|---|---|
| **QR generation** | Uses the [`qrcode`](https://github.com/soldair/node-qrcode) library (loaded from CDN) to render QR codes onto an HTML `<canvas>` element. |
| **Download** | Reads the canvas pixel data via `canvas.toDataURL('image/png')` and triggers a file download — no server involved. |
| **History** | Each generated QR code is saved to `localStorage` as a JSON array, including the text, colors, size, a small thumbnail (as a base64 data URL), and a timestamp. Max 10 entries are kept. |
| **Styling** | Pure CSS — dark theme, no external CSS framework. |
| **No build step** | Everything is in a single `index.html` file. The only external dependency is the `qrcode` library loaded from a CDN. |

---

## Dependencies

| Library | Version | How it's loaded |
|---|---|---|
| [qrcode](https://github.com/soldair/node-qrcode) | 1.5.3 | CDN (`jsdelivr.net`) — requires internet on first load |

---

## Browser Support

Works in all modern browsers: Chrome, Firefox, Safari, Edge.
