# Changelog

## Unreleased

### Under the hood

- README → Battery: which cell to use, and the charger's likely 2 A
  charge current (R6) — measure before using a small cell.

### Fixed

- v0.4.2: builds against ESPHome's own sendspin-cpp again (0.10.0 since
  ESPHome 2026.12.0, with upstream's YieldPacer #265) instead of the fork
  tag `v0.9.3-yield-pacer.1`. Needs ESPHome 2026.12.0 or later.
- v0.4.1: LED colours — the ring's LEDs take RGB order, not GRB (red
  showed as green on the board).

### Added

- v0.4.0: **bedtime speaker**. The first play press after power-on
  (nothing played yet, *Bedtime Playlist* on, Home Assistant connected)
  fires `esphome.speaker_bedtime_playlist` instead of resuming, so a Home
  Assistant automation can start a playlist (README → Example). **Red
  night light**: *Night Light* switch and *Night Light Brightness*
  (default 50 %); auto off waits while it is on, the volume display is
  skipped. Not tried on hardware (LED colour order still unchecked).
- v0.3.0: **auto off**. After *Auto Off* minutes (default 30, 0 = never,
  new setting in Home Assistant) without playback the speaker goes into
  deep sleep; the BOOT key (GPIO0) wakes it. Playback ending, keys,
  volume changes and a new setting restart the count; an OTA update
  stops it. Not tried on hardware (deep-sleep current unknown: codec,
  mics and expander stay powered).
- v0.2.0: *Battery Voltage* and *Battery Level* (LiPo curve). Needs a
  solder bridge on R53/R78 so the battery divider reaches GPIO1 (README →
  Battery); `battery_pin` substitution for GPIO6 instead.
- v0.1.0: first version, written from Waveshare's schematic before the
  board arrived; compiles with ESPHome 2026.11.0, not tried on hardware.
  Sendspin player (ES8311, NS4150B switched with playback through the
  TCA9555), 2.5 MB audio buffer, volume on the LED ring, keys for volume,
  play/pause, next and previous, boot chime, diagnostics. sendspin-cpp
  from the fork with the YieldPacer backport (`v0.9.3-yield-pacer.1`).
