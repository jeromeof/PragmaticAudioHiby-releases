# Pragmatic Audio for HiBy and Hidizs players

Downloads and installation instructions for **Pragmatic Audio** on small Linux music players: a full music player built for headphone listening, with headphone profiles (PEQ), your bass and treble preference, and bit-perfect playback where the hardware allows it.

**Status: in testing. There is no download yet.** The first firmware will be published here once it has been installed and checked on real players. Watch this repository (Watch > Custom > Releases) to be told when it is out.

## Players

| Player | Screen | DAC | Status |
|---|---|---|---|
| HiBy R1 | 3.0" 480 x 800 | Cirrus Logic CS43131 | In testing |
| Hidizs AP80 Pro Max | 2.95" 360 x 640 | ESS ES9219C | In testing |

One program runs on both. It recognises the player it is on and sizes everything for its screen (no button smaller than 7 mm), and it uses that player's keys, jacks and DAC filters.

## What it does

- Headphone profiles: OPRA's community presets, your saved profiles, or your own PEQ, with an A/B test.
- Your bass and treble preference, effects, ReplayGain and safe headroom.
- Your music card, Plex, network shares, Dropbox, Google Drive and OneDrive, and internet radio (Radio Paradise, FIP, the BBC) with what is playing and its cover.
- AirPlay and DLNA to the player, Bluetooth headphones and USB DACs from it.
- Live views (spectrum, VU meters, a stereo goniometer and more), lyrics, and a clean Now Playing screen.
- Audiobooks with chapters, speed, silence trimming and a voice boost.

## How installing will work

The firmware is the maker's own firmware with Pragmatic Audio added. The maker's player stays on the device.

### HiBy R1

1. Download the Pragmatic Audio firmware for the R1 from this page's Releases (when it is out).
2. Copy it to the root of the microSD card, named `r1.upt`.
3. Turn the R1 off. Turn it on while holding **Power** and **Volume Up** together, until the update screen appears.
4. Wait for the update to finish. The R1 restarts into Pragmatic Audio.

### Hidizs AP80 Pro Max

The steps will be the same idea (the firmware file on the card, then the player's update mode). The AP80's file name and key combination are being confirmed and will be written here with the first release.

## Going back to the maker's player

Install the maker's own firmware the same way: HiBy's `r1.upt` from HiBy's firmware page for the R1, Hidizs's for the AP80. Your music on the card is not touched either way.

## Before you install

- Charge the player to at least 50 %.
- Keep a copy of the maker's own firmware file, so you can go back.
- Installing firmware is at your own risk. Each release is checked on the players listed above first.

## Reporting a problem

Open an issue here with the player, the firmware version and what happened. In the player, Settings > About > (ten taps on "Buy Pragmatic Audio a coffee") shows the developer settings, where **Copy the log to the SD card** saves `pragmatic-audio-log.txt` to attach.

## Support

If it is useful to you, you can [buy Pragmatic Audio a coffee](https://buymeacoffee.com/pragmaticaudio). More at [pragmaticaudio.com](https://www.pragmaticaudio.com).
