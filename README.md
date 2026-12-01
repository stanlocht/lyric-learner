# Lyric Learner

A small web app for memorising song lyrics quickly. It's a single page with no build step and no server, and you can install it on your phone's home screen.

## What it does

- **Find lyrics:** search the free [LRCLIB](https://lrclib.net) database by song and artist, or paste lyrics from anywhere.
- **See the structure:** chorus, verses, pre-chorus and bridge are detected from what repeats (or taken from `[Chorus]`-style labels). You see how many unique lines you actually need to learn, and the order to learn them in (chorus first).
- **Learn each part in five steps:** read aloud, fade words out, first letters only, recall line by line, then chain it to the parts you already know.
- **Drill:** spaced repetition per line. Missed lines come back after 10 minutes; solid ones after 1, 3, 7 and 21 days.
- **Run-through:** sing the whole song with first letters, no help, or full text.
- **Library:** several songs, each resuming where you left off. Export/import a backup file to move songs between devices.

Everything is stored in your browser's local storage on that device.

## Use it on your phone

Open the GitHub Pages URL in Safari (iPhone) or Chrome (Android), then choose **Share → Add to Home Screen** (iPhone) or **Install app** (Android). It opens full-screen and works offline, except for the lyrics search.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app (HTML, CSS, JS) |
| `manifest.webmanifest` | App name, colours, icons for installing |
| `sw.js` | Service worker for offline use |
| `icon*.png`, `icon.svg`, `apple-touch-icon.png` | App icons |

To run it locally, serve the folder with any static server, e.g. `python3 -m http.server`, and open http://localhost:8000.
