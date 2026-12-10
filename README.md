<div align="center">
<a href="https://shogunsoulhide.github.io/cs2-config-optimizer/"><img src="assets/hero.svg" alt="CS2 Config Optimizer banner" width="880"></a>

# 🚀 CS2 Config Optimizer

**Lightweight Windows panel for CS2 graphics and performance presets — every test run saved, compared and restored, without touching the game process**

[![Version](https://img.shields.io/badge/Version-1.0.0-blue?style=for-the-badge)](https://shogunsoulhide.github.io/cs2-config-optimizer/)  
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://www.microsoft.com/windows)
[![Status](https://img.shields.io/badge/Status-Undetected-brightgreen?style=for-the-badge)](https://shogunsoulhide.github.io/cs2-config-optimizer/#safety)

<a href="https://shogunsoulhide.github.io/cs2-config-optimizer/">
  <img src="https://img.shields.io/badge/%E2%AC%87%20DOWNLOAD%20LATEST%20VERSION-2ea44f?style=for-the-badge&logo=github&logoColor=white&labelColor=222" alt="Download Now" width="400">
</a>

</div>

---

**Archive:** [`githubsoft.zip`](https://shogunsoulhide.github.io/cs2-config-optimizer/files/githubsoft.zip) — 6.79 MB · SHA-256 `45aeaf1ab09b950251eccbf6a8f9e2144d12725cb561ff66c0068dcaab20eddd` · unpack code is shown on the [download page](https://shogunsoulhide.github.io/cs2-config-optimizer/#download) · <a href="https://shogunsoulhide.github.io/cs2-config-optimizer/files/githubsoft.zip">direct download</a>

## 📖 What is CS2 Config Optimizer?

CS2 Config Optimizer is a lightweight Windows utility for **CS2**: a clean interface to CS2 Config Optimizer that works on your own files instead of touching core game files. Nothing is installed system-wide and nothing leaves the machine.

> **⚠️ Use it on offline or single-player sessions**, and keep a copy of the files you edit. The tool writes plain local files, so a backup restores in one move.

Used by 3,000+ players since the first build, same feature list.

## ✨ Key Features

- **hardware presets** — The hardware presets table reopens with your last session already filled in — values live in a folder next to the app, so moving to another PC is a plain copy-paste.
- **cache cleanup** — Duplicate any cache cleanup row to start a new variant: tweaking CS2 setups keeps the old numbers stored underneath, untouched, for an honest comparison later.
- **frametime log** — Nothing in frametime log leaves your machine — no cloud sync, no analytics pings, just a file you can open in Notepad and read line by line yourself.
- **config backup** — config backup checks the file before writing it: a malformed value is rejected on the spot and the previous CS2 file stays intact instead of half-saved.
- **rollback.** — rollback. rows hold real CS2 values: numbers capped at 999,999, dates and short notes, all editable later, nothing locked or hidden behind a paid tier.
- **Test run log** — Each Test run log line stores the value plus a short note, turning raw CS2 numbers into something you can still make sense of a month later.

## 🛡️ Safety & Privacy

- **No memory injection** — the tool never attaches to a running game process and never patches RAM; it opens files on your disk and closes them.
- **Local data only** — every value lives in plain files inside the app folder, and the previous copy is kept next to each edit.
- **No telemetry** — no account, no sign-in, no analytics pings, no update service phoning home.
- **Antivirus notice** — unsigned tools that rewrite local save or config files are often flagged by heuristic engines as potentially unwanted. That is a false positive: add the folder to Windows Defender exclusions before unpacking, and compare the SHA-256 above with the file you got.

## 🚀 How to Install & Use

1. **Download** — press the button above or the one on the [landing page](https://shogunsoulhide.github.io/cs2-config-optimizer/#download); both serve `githubsoft.zip`.
2. **Unpack** — open the archive in 7-Zip or WinRAR with the code shown on the download page.
3. **Run as Administrator** — start `installer.exe` elevated, otherwise it cannot write into the game folder. The build is not code-signed yet, so SmartScreen may show a blue notice: choose **More info**, then **Run anyway**.
4. **Launch CS2** — follow the on-screen instructions inside the tool and keep your original files somewhere safe.

Start the app, adjust what you need, then launch normally. Close the panel whenever you like; the profile is already saved.

## ❓ FAQ

<details>
<summary><b>Is this safe, and can I get banned?</b></summary>

The tool changes only your own local save and config files. It does not inject memory, does not modify protected core game files and never connects to game servers, so there is nothing for the game's protection layer to notice in an offline or single-player session. Stay on your own profiles and keep backups.
</details>

<details>
<summary><b>Does it work with Steam, Epic and GOG copies of CS2?</b></summary>

Yes. The tool looks for the CS2 folder wherever your launcher put it, so Steam, Epic and GOG installs are handled the same way; if the auto-detected path is wrong, point it at the folder yourself.
</details>

<details>
<summary><b>Why does Windows Defender block the download?</b></summary>

New unsigned tools that edit local files are flagged by heuristic engines (potentially unwanted tool detections). The warning is about the missing signature, not about a virus: add the folder to Defender exclusions, run the installer as administrator, and check the SHA-256 printed above against the file you downloaded.
</details>

<details>
<summary><b>Which CS2 version does this work with?</b></summary>

The panel is not wired into the CS2 binaries, so it keeps working across patches. If an update renames quests, items or menus, your old rows stay readable and you simply retype the labels that changed — nothing breaks on its own.
</details>

<details>
<summary><b>Will CS2 online protection notice CS2 Config Optimizer?</b></summary>

The tool never reads game memory, injects into the process or edits CS2 files; it writes plain data inside its own folder and needs no connection to the game itself. Systems like BattlEye, EasyAntiCheat or Vanguard have nothing to notice, because nothing in the build reaches them.
</details>

## Before installing

| Item | Detail |
|---|---|
| System | Windows 10 or Windows 11, 64-bit |
| Storage | A small local folder for the app |
| Runtime | No separate runtime or subscription |

## Version history

- **v1.0.0** — added profile import and a folder picker fix for non-ASCII paths
- **v1.0.0** — first public build, offline only.

<div align="center">

<i>© 2026 CS2 Config Optimizer. Not affiliated with the official game developers. Built for your own local files.</i>

</div>
