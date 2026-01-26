# Text to Speech Converter (Text to Voice)

A lightweight, client-side **Text-to-Speech** web app that converts typed text into spoken audio using the browser’s **Web Speech API**.

## Features

- **Instant text-to-speech** in the browser (no backend required)
- **Voice selection** from available system/browser voices
- Clean, responsive UI with custom styling

## Tech Stack

- **HTML / CSS / JavaScript**
- **Web Speech API** (`window.speechSynthesis`, `SpeechSynthesisUtterance`)

## Project Structure

```
.
├── voice.html   # Main page
├── voice.css    # Styles
├── voice.js     # Text-to-speech logic
├── front.png    # Button icon
└── eye.jpeg     # Select dropdown icon
```

## Getting Started

### Option A — Open directly (quickest)

1. Open `voice.html` in a modern browser (Chrome / Edge recommended).
2. Type text into the textarea.
3. Pick a voice from the dropdown.
4. Click **Listen**.

> Note: Some browsers may restrict speech features when opening files directly. If voice loading doesn’t work, use Option B.

### Option B — Run via a local server (recommended)

From the project folder, start a simple local server:

#### Using Python

```bash
python -m http.server 8000
```

Then open `http://localhost:8000/voice.html`.

#### Using Node (optional)

```bash
npx serve .
```

## Browser Compatibility

- Works best on **Chrome** and **Microsoft Edge**.
- Available voices depend on your **OS**, installed voices, and the browser.
- If the voice list is empty, try refreshing the page or switching browsers.

## Notes

- This project runs fully on-device; **no text is sent to a server**.
- Speech output behavior can vary by browser and system settings.

## 👩‍💻 Author

*Varshitha I P*  
BE in Data Science | Aspiring Software Developer  

Focused on building clean, scalable, and responsive web applications.  This project is part of my internship-focused portfolio to demonstrate front-end development skills.


