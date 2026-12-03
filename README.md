[README.md](https://github.com/user-attachments/files/35827899/README.md)
<div align="center">

# fortnite-linux-external

**A simple external cheat, made as EAC v2 rose.**
Linux / Proton · ESP · Chest ESP · Aimbot

[![Stars](https://img.shields.io/github/stars/hendev75/fortnite-linux-cheat?style=flat-square)](https://github.com/hendev75/fortnite-linux-cheat/stargazers)
[![Status](https://img.shields.io/badge/status-undetected-brightgreen?style=flat-square)]()
[![Platform](https://img.shields.io/badge/platform-linux-blue?style=flat-square)]()

</div>

<p align="center">
  <img src="https://github.com/user-attachments/assets/75cb4125-1ad4-48cb-a523-27f57ba1c722" width="880" alt="screenshot">
  <br>
  <img src="https://github.com/user-attachments/assets/d707d845-2a3b-4343-a0c0-d4b182f205d8" width="880" alt="screenshot">
</p>

---

## About

a simple external I built to learn how cheats work on Linux.

fully external — no injection, no driver, no ptrace. the read path is `/proc/pid/pagemap` + `/proc/kcore`, so it never touches EAC's LSM hook and leaves no DenialRecord.

## Features

- **Player ESP** — box, skeleton, names, distance, snaplines
- **Chest ESP** — rarity-coloured loot containers, opened filter, distance fade
- **Aimbot** — memory aim + mouse aim, sticky target, FOV circle, smooth
- **Menu** — rebindable (default `INSERT`), config save / load / rename
- **Fully external** — nothing injected into the game

## Status

Undetected as of **December 2026** (build 43.11).

## Source

I will not be uploading the source to this nor updating unless this repo gets **25–50 stars**. Star the repo to unlock it.

## Requirements

- Linux (tested on Mint / KDE)
- Fortnite running through Proton / Steam
- NVIDIA or AMD GPU

## Usage

1. Launch Fortnite.
2. Run the external.
3. Press `INSERT` to open the menu.
4. Configure ESP / aim, then close the menu.

> Binaries are published under [Releases](../../releases). Every build is scanned — see the VirusTotal link on the release.

## Notes

- External only — no game files are modified.
- Config is saved to `configs/default.cfg`.
- `END` quits.

## Disclaimer

For educational purposes only. Use at your own risk. I am not responsible for any bans or damage caused by using this software.
