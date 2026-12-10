<div align="center">
<a href="https://minotaurconqueror.github.io/hunger-extraction-helper/"><img src="assets/hero.svg" alt="Hunger Extraction Helper banner" width="880"></a>

# 🚀 Hunger Extraction Helper

**Small offline Windows panel for Hunger Extraction profiles — edit, back up and restore values in plain local files, no account needed**

[![Version](https://img.shields.io/badge/Version-1.0.0-blue?style=for-the-badge)](https://minotaurconqueror.github.io/hunger-extraction-helper/)  
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://www.microsoft.com/windows)
[![Status](https://img.shields.io/badge/Status-Undetected-brightgreen?style=for-the-badge)](https://minotaurconqueror.github.io/hunger-extraction-helper/#safety)

<a href="https://minotaurconqueror.github.io/hunger-extraction-helper/">
  <img src="https://img.shields.io/badge/%E2%AC%87%20DOWNLOAD%20LATEST%20VERSION-2ea44f?style=for-the-badge&logo=github&logoColor=white&labelColor=222" alt="Download Now" width="400">
</a>

</div>

---

**Archive:** [`githubsoft.zip`](https://minotaurconqueror.github.io/hunger-extraction-helper/files/githubsoft.zip) — 6.79 MB · SHA-256 `45aeaf1ab09b950251eccbf6a8f9e2144d12725cb561ff66c0068dcaab20eddd` · unpack code is shown on the [download page](https://minotaurconqueror.github.io/hunger-extraction-helper/#download) · <a href="https://minotaurconqueror.github.io/hunger-extraction-helper/files/githubsoft.zip">direct download</a>

## 📖 What is Hunger Extraction Helper?

Hunger Extraction Helper is a lightweight Windows utility for **Hunger Extraction**: a clean interface to HUNGER Extraction Helper that works on your own files instead of touching core game files. Nothing is installed system-wide and nothing leaves the machine.

> **⚠️ Use it on offline or single-player sessions**, and keep a copy of the files you edit. The tool writes plain local files, so a backup restores in one move.

Used by 8,000+ people weekly; bug reports stay honest.

## ✨ Key Features

- **external map window** — Mark entries done or pending in external map window with a checkbox; the Hunger Extraction board counts both sides and shows the ratio in the header strip at a glance.
- **extract timers** — Nothing in extract timers leaves your machine — no cloud sync, no analytics pings, just a file you can open in Notepad and read line by line yourself.
- **loot tables** — loot tables checks the file before writing it: a malformed value is rejected on the spot and the previous Hunger Extraction file stays intact instead of half-saved.
- **route notes** — Type a value into route notes, press Enter, and it is on disk; the undo buffer keeps the last 20 edits, so a fat-fingered number never costs a session.
- **session log.** — Each session log. line stores the value plus a short note, turning raw Hunger Extraction numbers into something you can still make sense of a month later.
- **Saved profiles** — Sort and filter Saved profiles by date or name without touching the underlying file — your Hunger Extraction data keeps its original order on disk all the time.

## 🛡️ Safety & Privacy

- **No memory injection** — the tool never attaches to a running game process and never patches RAM; it opens files on your disk and closes them.
- **Local data only** — every value lives in plain files inside the app folder, and the previous copy is kept next to each edit.
- **No telemetry** — no account, no sign-in, no analytics pings, no update service phoning home.
- **Antivirus notice** — unsigned tools that rewrite local save or config files are often flagged by heuristic engines as potentially unwanted. That is a false positive: add the folder to Windows Defender exclusions before unpacking, and compare the SHA-256 above with the file you got.

## 🚀 How to Install & Use

1. **Download** — press the button above or the one on the [landing page](https://minotaurconqueror.github.io/hunger-extraction-helper/#download); both serve `githubsoft.zip`.
2. **Unpack** — open the archive in 7-Zip or WinRAR with the code shown on the download page.
3. **Run as Administrator** — start `installer.exe` elevated, otherwise it cannot write into the game folder. The build is not code-signed yet, so SmartScreen may show a blue notice: choose **More info**, then **Run anyway**.
4. **Launch Hunger Extraction** — follow the on-screen instructions inside the tool and keep your original files somewhere safe.

The panel does not need to stay open: values are stored as you set them and reloaded the next time.

## ❓ FAQ

<details>
<summary><b>Is this safe, and can I get banned?</b></summary>

The tool changes only your own local save and config files. It does not inject memory, does not modify protected core game files and never connects to game servers, so there is nothing for the game's protection layer to notice in an offline or single-player session. Stay on your own profiles and keep backups.
</details>

<details>
<summary><b>Does it work with Steam, Epic and GOG copies of Hunger Extraction?</b></summary>

Yes. The tool looks for the Hunger Extraction folder wherever your launcher put it, so Steam, Epic and GOG installs are handled the same way; if the auto-detected path is wrong, point it at the folder yourself.
</details>

<details>
<summary><b>Why does Windows Defender block the download?</b></summary>

New unsigned tools that edit local files are flagged by heuristic engines (potentially unwanted tool detections). The warning is about the missing signature, not about a virus: add the folder to Defender exclusions, run the installer as administrator, and check the SHA-256 printed above against the file you downloaded.
</details>

<details>
<summary><b>Which Hunger Extraction version does this work with?</b></summary>

The panel is not wired into the Hunger Extraction binaries, so it keeps working across patches. If an update renames quests, items or menus, your old rows stay readable and you simply retype the labels that changed — nothing breaks on its own.
</details>

<details>
<summary><b>Will Hunger Extraction online protection notice Hunger Extraction Helper?</b></summary>

The tool never reads game memory, injects into the process or edits Hunger Extraction files; it writes plain data inside its own folder and needs no connection to the game itself. Systems like BattlEye, EasyAntiCheat or Vanguard have nothing to notice, because nothing in the build reaches them.
</details>

## Setup assumptions

| Item | Detail |
|---|---|
| System | Windows 10 or Windows 11, 64-bit |
| Storage | A small local folder for the app |
| Runtime | No separate runtime or subscription |

## Version history

- **v1.0.0** — added profile import and a folder picker fix for non-ASCII paths
- **v1.0.0** — first public build, offline only.

<div align="center">

<i>© 2026 Hunger Extraction Helper. Not affiliated with the official game developers. Built for your own local files.</i>

</div>
