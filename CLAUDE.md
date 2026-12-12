# Working on this repository

ESPHome firmware that turns a Waveshare ESP32-S3-AUDIO-Board into a
Sendspin speaker for Music Assistant / Home Assistant. Layout and how-tos
are in [README.md](README.md); this is the checklist. Infrastructure (Home
Assistant, servers) is not in this repository. Sister repo:
`esp32-sendspin-speaker` (ESP32-A1S) — Sendspin lessons learned there
(fork, buffer, stacks in internal RAM, amp timing) apply here too.

## Ground rules

- **Start with `git pull` on `dev`.** The owner works from more than one
  computer.
- **Work on `dev`, commit and push to `dev`.** `main` gets releases only,
  when the owner asks.
- **Push and copy to Home Assistant without asking once the compile
  check passes**: push `dev`, then copy to HA as in *Home Assistant copy*.
  Still ask before flashing, merging to `main`, other changes in HA.
- **One change = one commit** with the YAML, the version bump, README and
  CHANGELOG.
- **The owner flashes.** Never upload to the device unasked.
- **No secrets in the repo** (it is public). `secrets.yaml` is ignored;
  passwords and keys only as `!secret`.

## Checking a change

ESPHome checks run on the build server (CT 117 on pve_rptu_dev), never
locally while it is reachable:

```bash
bash ../claude-setup/scripts/esphome-check.sh speaker.yaml config    # every change
bash ../claude-setup/scripts/esphome-check.sh speaker.yaml           # + compile
```

## Home Assistant copy

The ESPHome app builds `/homeassistant/esphome/speaker-2.yaml` (device
`speaker-2`), a plain copy of `speaker.yaml`. The chime
`/homeassistant/esphome/sounds/boot.wav` is shared with speaker-1 (same
file). The shared `secrets.yaml` there has `speaker_2_key` and
`speaker_2_ota_password`. Copy every new version whose compile check
passed: back up the old file to
`/config/project-backups/esphome/esp32-s3-audio-sendspin/` first, copy
with `git show <commit>:speaker.yaml`, check the files match.

## Hardware notes

- Pins come from Waveshare's schematic
  (`files.waveshare.com/wiki/ESP32-S3-AUDIO-Board/ESP32-S3-AUDIO-Board-Schematic.pdf`).
  Its `Extend_IOn` labels are 1-based: `Extend_IO9` (PA_CTRL) is TCA9555
  pin 8, Key1–3 are pins 9–11.
- GPIO10/11 are I²C only. GPIO19/20 are USB; EXIO7 (TCA9555 pin 6,
  *Camera_SEL*) switches them — leave it alone or USB flashing breaks.
- Battery voltage (`BAT_ADC`, ⅓ of BAT_OUT, behind the battery switch)
  reaches no pin as delivered: jumpers R53/R78 route it to GPIO1 (camera
  HREF lost; the owner has no camera, 2026-11-23) or GPIO6.
  `battery_pin` substitution, default GPIO1. Not soldered yet.
- LED ring colour order is **RGB** (checked 2026-12-12: GRB showed red as
  green).
- Battery (owner, 2026-11-23): bought separately (none in the box),
  **max 30 × 45 mm** in the enclosure → 103045 (~1200 mAh) or thinner,
  protected, MX1.25. Charger ETA6098, ISET R6 = 82 kΩ ≈ 2 A (from the
  ETA6096; ETA6098 datasheet not found) — too much for that cell: measure
  the charge current first, then likely swap R6 (~160–180 kΩ ≈ 1 A).
- **Not checked on hardware yet** (board ordered 2026-11-23): which key is
  which on the board, ES8311 output level/volume range, mono downmix. A forum post
  (community.home-assistant.io …/1009883, 2026-05) reports the TCA9555
  staying in input mode after a cold power-up with Arduino code — if the
  amp or keys are dead after power-on but fine after a reset, look there.

## Versions to bump

| Change | Bump |
|---|---|
| fix | patch: `speaker.yaml` (`esphome.project.version`), README badge, CHANGELOG |
| new feature or setting | minor, same three places |
| breaks setups (new secrets, renamed entities) | major (minor while 0.x) |
| docs only | none; `## Unreleased` → *Under the hood* |

## Conventions

- Files use LF line endings (`.gitattributes`).
- The player's `on_state` also fires on volume changes: start/stop logic
  goes through `was_playing` and the `playback_started` /
  `playback_stopped` scripts, never straight into `on_state`.
- **Auto off** (v0.8.0 / v0.3.0, owner 2026-12-04): `idle_timer` counts
  *Auto Off* minutes while not playing, then `power_off` enters deep
  sleep. Anything new that counts as use (a key, a control) calls
  `script.execute: idle_timer`; playback start stops it. Asleep, the
  speaker is unreachable for MA/HA/OTA: set *Auto Off* to 0 before a
  long OTA session or wake it with its key first.
- **Night light** (v0.4.0) also blocks auto off (`idle_timer` and its
  final check both test `night_light`); anything else that should keep the
  speaker awake goes there too. The ring belongs to the night light while
  it is on: `show_volume` skips it.
- **Bedtime playlist** (v0.4.0): the one place the firmware leans on Home
  Assistant — the first play press after boot fires
  `esphome.speaker_bedtime_playlist` (HA's `arthur_music.yaml` plays the Baby
  playlist); without the API connection it falls back to resume.
- Keys call the device's own player (`media_player.next` etc.), not Home
  Assistant: the speaker must keep working without HA.

## sendspin-cpp fork

Same override as in `esp32-sendspin-speaker` (see its `CLAUDE.md` for the
history): `Boisti13/sendspin-cpp` tag `v0.9.3-yield-pacer.1` = 0.9.3 +
upstream #265 YieldPacer + sync-task busy yield. ESPHome 2026.11.0 still
pins 0.9.3; the check build's `dependencies.lock` shows the fork at
`622f889`. Drop it in both repos once ESPHome ships a sendspin-cpp with
#265.
