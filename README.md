# Meeting Recorder – ESP32-C3 SuperMini

A small, standalone meeting recorder built around the ESP32-C3 SuperMini and an INMP441 I²S microphone.  
It records meetings in short chunks, converts speech to text with ElevenLabs, and generates clean meeting notes with Google Gemini — all controlled from a phone or laptop browser. No SD card, no screen, no extra buttons required (though a physical button is supported).

---

### What it does

- Records audio in 15-second parts directly to the board’s flash
- Transcribes each part using ElevenLabs Speech-to-Text (`scribe_v1`)
- Automatically (or on demand) creates structured meeting notes with Google Gemini
- Hosts its own simple web interface — works on phone or computer
- Supports a physical push button to start/stop recording without opening the browser
- Light / Dark theme
- Summary language selection (English, Punjabi, Hindi, Hinglish, or same as transcript)

---

### Hardware

| Component              | Notes                          |
|------------------------|--------------------------------|
| ESP32-C3 SuperMini     | 4 MB flash version             |
| INMP441 I²S microphone |                              |
| Push button (optional) | For start/stop without phone   |
| USB cable              | Good quality recommended       |

**Wiring (INMP441 → SuperMini)**

| INMP441 | ESP32-C3 SuperMini |
|---------|--------------------|
| VDD     | 3V3 (never 5V)     |
| GND     | GND                |
| SCK     | GPIO4              |
| WS      | GPIO5              |
| SD      | GPIO6              |
| L/R     | GND                |

**Physical record button (optional)**  
Connect a normal push button between **GPIO7** and **GND**.  
Short press = start or stop recording.

> Tip: Solder the microphone header pins. Loose pins are the most common cause of intermittent silence.

---

### Software setup (Arduino IDE)

1. Install board package: **esp32 by Espressif** (version 3.x)
2. Install library: **ArduinoJson** (version 7.x)
3. Board settings:
   - Board: `ESP32C3 Dev Module`
   - USB CDC On Boot: `Enabled`
   - Flash Size: `4MB`
   - Partition Scheme: `No OTA (2MB APP / 2MB SPIFFS)`
4. Open `MeetingRecorder_C3.ino` and upload

Serial Monitor baud rate: **115200**

---

### First-time setup

1. Power the board.
2. Connect to the WiFi network `MeetingRecorder-Setup` (password: `12345678`).
3. Open http://192.168.4.1 in your browser.
4. Enter your home WiFi (2.4 GHz only), ElevenLabs API key, and Google AI key.
5. Press **Save and restart**.

After restart the board will join your home network. The address to open is shown at the bottom of every page (or try http://meetingrec.local).

The board’s own access point stays on permanently as a backup way to reach it.

---

### How to use

- **Record tab** → Start / Stop meeting. Live transcript appears every ~15 seconds.
- **Meetings tab** → Open any past meeting, regenerate summary, download as text, or delete.
- **Settings** → Microphone test, volume boost, audio quality (8 kHz / 16 kHz), theme, default summary language, WiFi power, etc.

You can also start and stop recording with the physical button on GPIO7. The web page auto-refreshes so the interface stays in sync.

---

### Useful notes

- Default audio quality is **8 kHz (Light)** — better for weaker WiFi connections.
- Volume boost default is 8. Raise it if voices are quiet, lower it if the sound is distorted.
- Summary language can be chosen per meeting or set as default in Settings.
- The SoftAP password is fixed in code (`12345678`). Change it if you want stronger security.
- API keys are stored in the board’s flash (Preferences) and never appear in the source code.

---

### Known limitations

- No speaker identification
- Words can be cut at the 15-second boundaries
- HTTPS certificate verification is disabled (`setInsecure`)
- The interface has no login protection
- Some SuperMini boards have weak RF performance — lower TX power (5 dBm default) usually helps

---

### License

MIT License – feel free to use, modify, and share.

---

### Credits

Built with a lot of trial and error on real hardware.  
Special thanks to the open-source ESP32 community and the creators of the libraries used.
