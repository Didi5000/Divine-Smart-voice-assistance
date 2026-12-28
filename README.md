# ESP32-S3 Voice Assistant (Divine)

A push-to-talk AI voice assistant built on the **ESP32-S3** using an INMP441 I2S microphone, PDM audio playback through an HW-104 amplifier and RC filter, an SSD1306 OLED display, a DHT11 environmental sensor, and MicroSD conversation logging.

## Pipeline

```text
Push Button -> INMP441 Mic (I2S RX, 16 kHz)
            -> DC-blocking HPF + Peak Normalization (PSRAM)
            -> Groq Whisper STT (whisper-large-v3-turbo)
            -> Groq Chat (openai/gpt-oss-20b, date/time + DHT11 context)
            -> Wit.ai TTS (/synthesize, audio/wav)
            -> ESP32-S3 PDM TX (48 kHz) -> RC Filter -> HW-104 Amp -> Speaker
            -> OLED Display + MicroSD Log (/history.txt)
```

## Key Features

- **Clean microphone capture:** Startup pop flush (64 ms), automatic L/R slot latching, 1st-order DC-blocking high-pass filter (~76 Hz at 16 kHz), and guarded peak normalization.
- **Low-latency networking:** Wi-Fi modem sleep disabled, persistent HTTP/1.1 keep-alive TLS sessions (`groqClient` and `witClient`) with automatic reconnect, and chunked-transfer decoding for WAV downloads.
- **Balanced PDM playback:** Dynamic RIFF chunk parsing (8–48 kHz, 16-bit PCM), soft-compression leveling, 5 ms fade-in/fade-out, and silence tail drain before stopping I2S.
- **UI & logging:** Word-wrapped 128x64 OLED showing clock, temperature/humidity, prompts, and replies; NeoPixel state indicator; MicroSD logging deferred until after playback.
- **Built-in diagnostics:** Serial Monitor commands for hardware audits, mic level metering, offline loopback testing, and TTS replay.

## Hardware & Pinout

| Component | ESP32-S3 Pin | Notes |
| :--- | :--- | :--- |
| Push-to-Talk Button | GPIO 15 | External 10 kΩ pull-up to **3.3V** (never 5V); button pulls LOW to GND |
| INMP441 Mic `WS` | GPIO 5 | `VDD` = 3.3V, `L/R` = GND (left channel) |
| INMP441 Mic `SCK` | GPIO 4 | |
| INMP441 Mic `SD` | GPIO 6 | |
| Audio Out (PDM TX) | GPIO 17 | Through 150 Ω + capacitor RC filter to HW-104 `L` input (amp powered at 5V) |
| SSD1306 OLED `SDA` | GPIO 8 | I2C @ 400 kHz (`0x3C` or `0x3D`) |
| SSD1306 OLED `SCL` | GPIO 9 | |
| MicroSD `CS` | GPIO 10 | FAT32 formatted |
| MicroSD `MOSI` | GPIO 11 | |
| MicroSD `SCK` | GPIO 12 | |
| MicroSD `MISO` | GPIO 13 | |
| DHT11 `DATA` | GPIO 18 | 3.3V power |
| Onboard RGB LED | GPIO 48 / 38 | Dual-pin support for common ESP32-S3 boards |

> **Important:** ESP32-S3 GPIOs are **3.3V logic only**. Never connect the button pull-up resistor to 5V. If you use a different GPIO for the button (for example `14` or `21`), update `#define BTN_PIN` in the sketch.

## Required Libraries & Board Settings

Install these libraries via **Arduino IDE → Library Manager**:

- `ArduinoJson` (**v7.x**)
- `Adafruit GFX Library`
- `Adafruit SSD1306`
- `Adafruit NeoPixel`
- `DHT sensor library` (by Adafruit)

Board settings in **Tools**:

- **Board:** `ESP32S3 Dev Module`
- **PSRAM:** `OPI PSRAM` *(required for audio buffers)*
- **Serial Monitor Baud:** `115200`

## Setup

1. Clone or download this repository into a folder named `DivineVoiceAssistant`.
2. Copy `secrets.example.h` to `secrets.h`.
3. Edit `secrets.h` with your Wi-Fi credentials, Groq API key, and Wit.ai Server Access Token:
   - **Groq:** Create a key at `console.groq.com/keys`.
   - **Wit.ai:** Create an app at `wit.ai` and copy the **Server Access Token** from **Management → Settings**.
4. Adjust `GMT_OFFSET_SEC` in `DivineVoiceAssistant.ino` for your timezone (default: `3600` for UTC+1).
5. Verify `BTN_PIN` matches your wiring (`pinMode(BTN_PIN, INPUT)` expects an external pull-up resistor; switch to `INPUT_PULLUP` if not using one).
6. Compile and upload `DivineVoiceAssistant.ino`.

## RGB LED Status Indicator

| Color | State |
| :--- | :--- |
| Purple | Booting |
| Dim Cyan | Ready / Idle |
| Amber | Wi-Fi disconnected |
| Blue | Listening (button held) |
| Violet | Thinking (STT / LLM) |
| Green | Speaking (TTS playback) |
| Red | Error / missing keys / too-short recording |

## Serial Diagnostics (115200 baud)

| Command | Action |
| :--- | :--- |
| `s` | Run full system audit (Wi-Fi, keys, heap/PSRAM, OLED, SD, DHT11, button) |
| `t` | Play startup speaker chime |
| `m` | 3-second live microphone level meter (aim for `8000–24000` peaks) |
| `r` | 3-second offline mic-to-speaker loopback test |
| `p` | Replay the last downloaded TTS response |
| `h` | Print command menu |

## Project Structure

```text
DivineVoiceAssistant/
├── DivineVoiceAssistant.ino   # Main firmware
├── secrets.example.h          # Credential template (safe to commit)
├── secrets.h                  # Local credentials (gitignored — do not commit)
├── .gitignore                 # Excludes secrets.h and test audio files
└── README.md                  # Documentation
```

## Security Note

`secrets.h` is listed in `.gitignore` so Wi-Fi credentials and API tokens stay out of version control. Always verify with `git status` before committing.

## Troubleshooting

- **PSRAM allocation failed:** Enable **Tools → PSRAM → OPI PSRAM** and re-upload.
- **Mic clipping (`MaxPeak >= 30000`):** Increase `MIC_SHIFT` from `14` to `15`.
- **Wit.ai HTTP 400:** Confirm the `v=` API version date and `WIT_VOICE` name match your Wit.ai app dashboard.
- **Button unresponsive:** Run `s` in the Serial Monitor both released (`HIGH`) and held (`LOW`) to confirm wiring and `BTN_PIN`.
