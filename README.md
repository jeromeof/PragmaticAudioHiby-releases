# Pragmatic Audio for HiBy and Hidizs players

Downloads and installation instructions for **Pragmatic Audio** on small Linux music players: a full music player built for headphone listening, with headphone profiles (PEQ), your bass and treble preference, and bit-perfect playback where the hardware allows it.

**Download:** [the latest release](https://github.com/jeromeof/PragmaticAudioHiby-releases/releases) has `r1.upt` for the HiBy R1 and `ap80max.upt` for the Hidizs AP80 Pro Max. Download the file for your player only. Watch this repository (Watch > Custom > Releases) to be told about new versions.

**Guide:** [Pragmatic Audio firmware on Informed Listening](https://www.informedlistening.com/articles/pragmatic-audio-firmware/), with screenshots of every part of the player.

## Players

| Player | Screen | DAC | Status |
|---|---|---|---|
| HiBy R1 | 3.0" 480 x 800 | Cirrus Logic CS43131 | Available |
| Hidizs AP80 Pro Max | 2.95" 360 x 640 | ESS ES9219C | Available |

One program runs on both. It recognises the player it is on and sizes everything for its screen (no button smaller than 7 mm), and it uses that player's keys, jacks and DAC filters.

## What it does

- Headphone profiles: OPRA's community presets, your saved profiles, or your own PEQ, with an A/B test.
- Your bass and treble preference, effects, ReplayGain and safe headroom.
- Your music card, Plex, network shares, Dropbox, Google Drive and OneDrive, and internet radio (Radio Paradise, FIP, the BBC) with what is playing and its cover.
- AirPlay and DLNA to the player, Bluetooth headphones and USB DACs from it.
- Live views (spectrum, VU meters, a stereo goniometer and more), lyrics, and a clean Now Playing screen.
- Audiobooks with chapters, speed, silence trimming and a voice boost.

## Installing

The firmware is the maker's own firmware with Pragmatic Audio added. The maker's player stays on the device.

Charge the player to at least 50 %, download the file for your player from [Releases](https://github.com/jeromeof/PragmaticAudioHiby-releases/releases), and copy it to the root of the microSD card, keeping its name.

### HiBy R1

1. The file is `r1.upt`.
2. Turn the R1 off. Turn it on while holding **Power** and **Volume Up** together, until the update screen appears.
3. Wait for the update to finish. The R1 restarts into Pragmatic Audio.

### Hidizs AP80 Pro Max

1. The file is `ap80max.upt`.
2. In the maker's player, go to System Settings > Firmware Update > via SD Card > Update System Firmware. If Pragmatic Audio is already running, first choose Settings > About > "Use HiBy's player until the next restart".
3. Wait for the update to finish. The AP80 restarts into Pragmatic Audio.

Your music, settings and sign-ins are kept.

If you prefer, the [firmware builder](https://www.pragmaticaudio.com/devices/builder/) makes the same firmware in your browser from the maker's file you downloaded yourself.

## Going back to the maker's player

Start it from Settings > About > "Use HiBy's player until the next restart". It also starts by itself if Pragmatic Audio fails to start three times in a row, or if a file named `start-hiby` is in the root of the card.

To go back for good, install the maker's own firmware the same way: HiBy's `r1.upt` from [HiBy's help center](https://store.hiby.com/apps/help-center) for the R1, Hidizs' `ap80max.upt` from the [Hidizs download center](https://www.hidizs.net/pages/download-center) for the AP80. Your music on the card is not touched either way.

## Before you install

- Charge the player to at least 50 %.
- Keep a copy of the maker's own firmware file, so you can go back.
- Installing firmware is at your own risk.

## Reporting a problem

Open an issue here with the player, the firmware version and what happened. In the player, Settings > About > (ten taps on "Buy Pragmatic Audio a coffee") shows the developer settings, where **Copy the log to the SD card** saves `pragmatic-audio-log.txt` to attach.

## Thanks

[Sonix Player](https://github.com/Tartarus6/sonix-player), a replacement player for the HiBy R3 Pro II and the R1 written on LVGL, was the inspiration for this project. Pragmatic Audio is a separate player, written from scratch. The system underneath (Linux and the drivers) is still the maker's.

## Support

If it is useful to you, you can [buy Pragmatic Audio a coffee](https://buymeacoffee.com/pragmaticaudio). More at [pragmaticaudio.com](https://www.pragmaticaudio.com).
