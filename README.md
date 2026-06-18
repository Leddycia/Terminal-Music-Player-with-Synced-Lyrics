# Lyrics — Terminal Music Player with Synced Lyrics

A Python terminal application that plays MP3 audio files while displaying **real-time synchronized lyrics** and a **live audio waveform visualizer** — all rendered in color directly in your terminal.

---

## Features

- **MP3 Playback** — Plays audio files directly from your terminal
- **Synced Lyrics (LRC)** — Displays lyrics line-by-line in real time, perfectly timed with the music
- **Auto-fetch lyrics** — Automatically retrieves synced lyrics from [LRCLIB.net](https://lrclib.net) based on the song title and artist
- **Local LRC fallback** — Falls back to local `.lrc` files stored in `~/lyrics/` if online fetch fails
- **Live waveform visualizer** — Renders a real-time audio spectrum using Unicode block characters
- **Dynamic color theming** — Colors shift over time using HSV color cycling
- **Skip support** — Configure a `START_TIME` to jump to any point in the song

---

## Preview

```
██████████████████████████████████████████████
──────────────────────────────────────────────
██████████████████████████████████████████████

Falling like the last leaves of autumn
So cold, so cold
And I can't find a way to bring her home
```

*(Rendered in your terminal with full RGB color support)*

---

## Project Structure

```
pythonProject/
├── Lyrics.py                          # Main script
├── *.mp3                              # Audio files (place your songs here)
├── *_private.lrc                      # Optional local LRC lyrics files
└── ~/lyrics/                          # Default folder for local LRC files
```

---

## Requirements

### Python Version
- Python 3.10+

### Dependencies

Install all dependencies via pip:

```bash
pip install numpy sounddevice soundfile requests pyfiglet
```

| Package       | Purpose                             |
|---------------|-------------------------------------|
| `numpy`       | Audio signal processing             |
| `sounddevice` | Real-time audio output              |
| `soundfile`   | MP3/audio file reading              |
| `requests`    | Fetching lyrics from LRCLIB API     |
| `pyfiglet`    | ASCII art (imported, decorative)    |

> **Note:** `sounddevice` requires a working audio backend. On Windows, this works out of the box. On Linux, you may need `portaudio19-dev`.

---

## Usage

### 1. Set your audio file

Open `Lyrics.py` and edit the `AUDIO_FILE` variable at the top:

```python
AUDIO_FILE = "Zleepyfred - Last Leaves of Autumn (Lyrics)(MP3_160K).mp3"
```

> **Tip:** Name your file as `Artist - Song Title.mp3` for best results with the auto-fetch feature.

### 2. (Optional) Configure playback

```python
START_TIME   = 0      # Start position in seconds (e.g. 30 to skip intro)
LYRIC_OFFSET = -1.7   # Sync offset in seconds (positive = delay, negative = advance)
```

### 3. Run the script

```bash
python Lyrics.py
```

The terminal will clear and display the waveform and lyrics in real time.

---

## Lyrics Fetching Logic

The script resolves lyrics in this priority order:

1. **Online fetch** — Queries `https://lrclib.net/api/search` with the parsed song title and artist
2. **Local match** — Looks in `~/lyrics/` for the closest matching `.lrc` file (fuzzy matching via `difflib`)
3. **No lyrics** — Plays audio only if no lyrics source is found

---

## LRC File Format

The app supports standard `.lrc` files with timestamps:

```
[00:12.50] I feel the rain fall down
[00:15.80] My hands are cold
[01:02.00] Falling like the last leaves of autumn
```

Place your custom `.lrc` files in `~/lyrics/` (e.g. `C:\Users\YourName\lyrics\` on Windows).

---

## Troubleshooting

| Problem | Solution |
|---|---|
| Lyrics don't appear | Ensure file is named `Artist - Title.mp3` or add a local `.lrc` |
| Lyrics are out of sync | Adjust `LYRIC_OFFSET` (negative = advance, positive = delay) |
| No audio output | Check your default audio device and that `sounddevice` is installed |
| Waveform looks wrong | Try a larger or smaller `BLOCKSIZE` value (default: `2048`) |

---

## License

This project is for personal / educational use.
