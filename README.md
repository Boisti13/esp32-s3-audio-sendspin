# ESP32-S3 Audio Sendspin Speaker

[![Release](https://img.shields.io/github/v/release/Boisti13/esp32-s3-audio-sendspin?include_prereleases)](https://github.com/Boisti13/esp32-s3-audio-sendspin/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Version](https://img.shields.io/badge/version-0.1.0-orange)
![ESPHome](https://img.shields.io/badge/ESPHome-2026.11.0-black)

A network speaker for Home Assistant and Music Assistant on the
[Waveshare ESP32-S3-AUDIO-Board](https://www.waveshare.com/wiki/ESP32-S3-AUDIO-Board).
It plays [Sendspin](https://www.sendspin-audio.com/) streams (Music
Assistant's synchronised multi-room audio), shows the volume on the
board's LED ring and uses the three keys for volume and play/pause.
Built with ESPHome.

> **Status:** written from Waveshare's schematic before the board arrived.
> It compiles; nothing has been tried on the hardware yet.

Sister project of [esp32-sendspin-speaker](https://github.com/Boisti13/esp32-sendspin-speaker)
(ESP32-A1S with a screen); the Sendspin setup and its fixes are the same.

## Highlights

- **Sendspin player**: shows up in Music Assistant as a player and plays in
  sync with other Sendspin speakers.
- **ES8311 codec + NS4150B amplifier**, 48 kHz / 16-bit I²S, one speaker
  output; stereo streams are mixed down to mono.
- **Amplifier switched with playback** through the TCA9555 expander: on
  150 ms after playback starts (no pop), off 300 ms after it stops or
  pauses (no click).
- **Volume on the LED ring**: for 2 s after every volume change, one LED
  per seventh. The ring is also a normal light in Home Assistant (with a
  rainbow effect); while it is on, the volume isn't shown over it.
- **Rides out Wi-Fi gaps**: 2.5 MB of audio buffered ahead in PSRAM
  (Sendspin's default is 1 MB, about 5 s).
- **Keys that work without Home Assistant**: volume down/up; play/pause,
  double click for next, hold for previous. With nothing playing, play asks
  Music Assistant to resume the speaker's queue.
- **Chime when it's online**: a short three-note chime when Wi-Fi first
  connects after power-on. *Boot Sound* in Home Assistant turns it off.
- **Diagnostics in Home Assistant**: Wi-Fi signal, uptime, free PSRAM and
  heap, and the reason for the last restart.
- **sendspin-cpp with the watchdog fixes** (upstream #265 backported, from
  the fork `Boisti13/sendspin-cpp`) until ESPHome ships them.

## Hardware

| Part | |
|---|---|
| Board | Waveshare ESP32-S3-AUDIO-Board (ESP32-S3R8: 8 MB octal PSRAM, 16 MB flash) |
| I²C | SDA GPIO11, SCL GPIO10 — ES8311 0x18, ES7210 0x40, TCA9555 0x20, PCF85063 0x51 |
| I²S | MCLK GPIO12, BCLK GPIO13, LRCLK GPIO14, DOUT GPIO16 (to ES8311), DIN GPIO15 (from ES7210) |
| Amplifier | NS4150B, enable on TCA9555 pin 8 (EXIO9, `PA_CTRL`), 10k pull-down |
| Speaker | 2-pin GH1.25 connector, mono |
| LED ring | 7 × WS2812B-0807, GPIO38 |
| Microphones | 2 × MEMS on the ES7210 — not used by this firmware |
| Battery | MX1.25 LiPo connector, on-board charger; voltage needs a 0R fitted (R53, then GPIO1 — the camera can't be used) — not used |

### Keys

| Key | Pin | Does | Entity in Home Assistant |
|---|---|---|---|
| Key1 | TCA9555 pin 9 (EXIO10) | volume down | *Key 1 Volume Down* |
| Key2 | TCA9555 pin 10 (EXIO11) | click play/pause, double click next, hold (0.8 s) previous | *Key 2 Play/Pause* |
| Key3 | TCA9555 pin 11 (EXIO12) | volume up | *Key 3 Volume Up* |
| BOOT | GPIO0 | flashing only | — |

## Install

| Step | |
|---|---|
| 1 | Copy `secrets.example.yaml` to `secrets.yaml` (or use Home Assistant's ESPHome `secrets.yaml`) and set Wi-Fi, `speaker_2_key` (`openssl rand -base64 32`) and `speaker_2_ota_password`. |
| 2 | Copy `speaker.yaml` and `sounds/` into the ESPHome folder (`/homeassistant/esphome/`). |
| 3 | First flash over USB-C (hold BOOT while plugging in if it doesn't show up), later updates over the air. |
| 4 | Home Assistant finds it; add it. Music Assistant finds the Sendspin player by itself. |

## Example

After the first flash: the chime plays when Wi-Fi connects, Music
Assistant lists *Speaker_2 Sendspin Media Player*. Play a playlist on it
and press Key3: the ring lights up 5 of 7 LEDs for two seconds, the volume
in Music Assistant moves with it. Pause from the app and the amplifier
switches off 300 ms later (*Amplifier Power* in Home Assistant).

## Layout

| Path | What |
|---|---|
| `speaker.yaml` | the firmware |
| `sounds/boot.wav` | boot chime, made by `scripts/make-boot-sound.py` |
| `secrets.example.yaml` | secret names, dummy values |
| `requirements.txt` | ESPHome version for a local check |

## Development

Branches: `dev` for work, `main` for releases. Check a change:

```bash
pip install -r requirements.txt
esphome config speaker.yaml      # needs a secrets.yaml (copy the example)
esphome compile speaker.yaml
```

## License

MIT, see [LICENSE](LICENSE). Third-party parts: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
