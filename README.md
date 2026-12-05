# Chat-Hat

This project took 1st place in the underclassman division at the 2026 Cornell Makeathon!

Chat Hat is the first AI Enabled hat with Computer Vision, GPS, Retractable Sunglass capabilities, and Google Calendar integration!

## Features

- **Voice assistant** — always-listening mic with Whisper speech-to-text; say “Chat Hat” to wake it
- **Short spoken answers** — GPT replies (≤20 words) spoken back via text-to-speech
- **Computer vision** — ESP32 camera + YOLOv8 object detection so the hat can describe what it sees
- **Retractable sunglasses** — voice-controlled servo (“Chat Hat glasses”) raises/lowers shades
- **Google Calendar** — upcoming events injected into the assistant context
- **GPS** — ESP32 NMEA parsing for location (see `gps_test.py`)

## Hardware

- AI-enabled hat with built-in mic / speaker
- [XIAO ESP32S3 Sense](https://wiki.seeedstudio.com/xiao_esp32s3_getting_started/) (camera)
- Servo for retractable sunglasses
- GPS module (optional; tested via serial NMEA)

Firmware sketches live in `esp_files/`:

| Sketch | Purpose |
|--------|---------|
| `cam_servo.ino` | Camera frames over serial + servo `ANGLE` commands |
| `camera.ino` | Camera-only streaming |
| `servo_control.ino` | Servo-only control |

## Setup

### 1. Python environment

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

A YOLOv8 weights file (`yolov8m.pt`) is expected in the project root for detection.

### 2. Environment variables

Create a `.env` file:

```env
OPENAI_API_KEY=your_key_here
```

### 3. Google Calendar (optional)

1. Enable the Google Calendar API and download OAuth client credentials as `credentials.json`
2. Set `G_CAL = True` in `main.py`
3. On first run, complete the browser OAuth flow; `token.json` is saved automatically

### 4. Hardware (optional)

1. Flash the appropriate sketch from `esp_files/` to the ESP32
2. Connect the board over USB (default port in code: `COM4`)
3. Set `HAT_ATTATCHED = True` in `main.py`

Without the hat attached, the app still runs as a voice + calendar assistant using a local USB mic.

## Usage

```bash
python main.py
```

| Phrase | Action |
|--------|--------|
| “Chat Hat …” | Send the utterance to GPT and speak the reply |
| “Chat Hat glasses” | Toggle sunglasses via servo |

Press `Ctrl+C` to stop.

### Flags in `main.py`

| Flag | Default | Meaning |
|------|---------|---------|
| `HAT_ATTATCHED` | `False` | Enable ESP32 camera + servo |
| `G_CAL` | `True` | Pull upcoming Google Calendar events into the prompt |

## Project layout

```
main.py              # Voice loop, wake words, GPT, TTS
detection_utils.py   # Serial frame grab + YOLOv8 detection
esp_32_utils.py      # Servo serial helpers
g_cal.py             # Google Calendar upcoming events
gps_test.py          # GPS NMEA listener (standalone)
servo_test.py        # Servo smoke test
glasses_down.py      # Glasses position helper
esp_files/           # ESP32 Arduino sketches
```

## Notes

- Wake-word matching is fuzzy (`chat`, `hat`, `chet`, etc.) to tolerate Whisper mishears
- Detection and calendar context are only added to the prompt when those features are enabled and return data
- Secrets (`.env`, `credentials.json`, `token.json`) and model weights (`*.pt`) are gitignored
