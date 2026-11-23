# Third-Party Notices

The project's own files are under the MIT License. `sounds/boot.wav` is
synthesised by `scripts/make-boot-sound.py` and under the same licence.

## ESPHome and build libraries

The firmware is built with [ESPHome](https://esphome.io) (MIT / GPLv3 for
its C++ parts) and ESP-IDF (Apache 2.0). sendspin-cpp comes from
[Boisti13/sendspin-cpp](https://github.com/Boisti13/sendspin-cpp), a fork of
[Sendspin/sendspin-cpp](https://github.com/Sendspin/sendspin-cpp) (Apache
2.0). They are fetched at build time, not stored here.

## Pin assignments

Taken from Waveshare's published schematic of the ESP32-S3-AUDIO-Board;
cross-checked with [jensenbox/waveshare-esp32-s3-audio](https://github.com/jensenbox/waveshare-esp32-s3-audio)
(MIT). No code copied.
