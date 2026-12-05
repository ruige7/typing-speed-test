# Typing Speed Test

A single-file typing speed test that runs entirely in the browser. No build step, no dependencies, no server.

## Features

- Live WPM, accuracy, countdown timer, and progress
- Per-character highlighting: correct, wrong, and current character
- Three difficulty levels (easy words, medium sentences, hard passages)
- 30 / 60 / 120 second test durations
- Personal best WPM saved in `localStorage`
- Timer starts on your first keystroke

## Usage

Open `index.html` in any modern browser — or serve it statically:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

Click the text box and start typing. Press **New test** for a fresh passage.

## License

MIT
