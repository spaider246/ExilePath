# ExilePath — PoE 2 Progression Assistant

**A standalone Windows desktop companion by SPAIdER24.** From your first steps in the campaign to the Atlas.

> **ExilePath 1.0.0 Public Beta** — visit Releases for the Windows installer, SHA-256 checksum and release notes.

[Releases / Downloads](https://github.com/spaider246/ExilePath/releases) · [Report a bug or suggest a feature](https://github.com/spaider246/ExilePath/issues) · [Community discussions](https://github.com/spaider246/ExilePath/discussions)

## Features

- Campaign guide, automatic local log detection and progress tracking.
- Automatic character league recognition when you open the character panel (C), including a reminder for permanent leagues such as Standard. The character league and currency market league are shown separately.
- Quest assistance using screen OCR and manual controls.
- Permanent reward checklist, Atlas tracking and endgame guide.
- Campaign item-search regex presets with explanations.
- Currency market estimates and price history (internet connection required).
- 12 interface languages with Windows-language selection and English fallback.
- Optional voice assistance with compatible local voices.
- Separate profiles, local backups, session statistics and an optional mini overlay.

## Screenshots

![Campaign progression, league and reward tracker](screenshots/01-campaign.png)

| Quest OCR | Objectives |
| --- | --- |
| [![Quest OCR](screenshots/02-quest-ocr.png)](screenshots/02-quest-ocr.png) | [![Objectives](screenshots/03-objectives.png)](screenshots/03-objectives.png) |
| **Atlas progression** | **Beginner guide** |
| [![Atlas progression](screenshots/04-atlas.png)](screenshots/04-atlas.png) | [![Beginner guide](screenshots/05-guide.png)](screenshots/05-guide.png) |
| **Campaign regex (earlier build)** | **Interface languages** |
| [![Campaign regex](screenshots/06-regex-tools.png)](screenshots/06-regex-tools.png) | [![Interface languages](screenshots/07-languages.png)](screenshots/07-languages.png) |

[![Tools menu](screenshots/08-tools.png)](screenshots/08-tools.png)

*Actual app screenshots. Character names and internal ExilePath version labels have been removed. Currency prices are historical snapshots; click an image to enlarge.*

## Getting started

Download the Windows installer and checksum from Releases. Requires 64-bit Windows 10/11, .NET Framework and Windows PowerShell. OCR recognition uses English game text; compatible OCR and voices must be available locally. Open the character panel (C) for automatic league recognition. New users start with empty profiles; existing ExilePath profiles are kept.

The public beta does not have a publicly trusted digital code signature. Windows may show a warning. Verify the SHA-256 checksum and keep Windows security protections enabled.

## How it works — no game modification

ExilePath runs as a separate desktop app. It reads the local Client.txt log in read-only mode and recognizes visible text using OCR.

- **Does not modify game files.**
- **Does not inject code or read/write the game's process memory.**
- **Does not automate gameplay, simulate keystrokes/clicks or control your character.**
- Does not require your game account credentials or an ExilePath account.
- Stores its own settings and progress separately. Optional market and artwork features contact third-party online services.

This is not an endorsement or guarantee of compliance by Grinding Gear Games.

## Feedback

Use Issues to report bugs, suggest improvements or report translation problems. Include the app version, Windows version, languages, steps to reproduce and an anonymized screenshot if useful. Do not upload private gameplay logs, profiles, certificates or account data.

## Informacje po polsku

ExilePath to niezależny program pomagający w kampanii i endgame PoE 2. Publiczna wersja 1.0.0 Beta jest przeznaczona dla Windows. Pobieranie: Releases, zgłoszenia błędów: Issues, komentarze: Discussions. Automatyczne wykrywanie ligi działa po otwarciu panelu postaci (C) w angielskiej wersji gry.

**Program nie ingeruje w pliki ani pamięć gry, nie automatyzuje rozgrywki i nie steruje postacią.** Wykorzystuje wyłącznie odczyt lokalnych logów gry oraz rozpoznawanie tekstu z ekranu (OCR). Nie wymaga danych logowania do gry. Dane aplikacji są przechowywane oddzielnie, a opcjonalne ceny i grafiki korzystają z zewnętrznych serwisów.

---

ExilePath is an unofficial fan-made utility, not affiliated with or endorsed by Grinding Gear Games. Path of Exile and related trademarks belong to their respective owners.

This repository is for downloads, feedback and release notes; application source code is not published here.
