# ExilePath — PoE 2 Progression Assistant

> [!WARNING]
> **ExilePath 1.0.0 beta has been withdrawn. Please do not use the old version.** The installer has been removed. We are preparing and testing version 1.0.1 to replace periodic OCR with one explicit manual keypress per screen read, following [GGG's current third-party tool policy](https://www.pathofexile.com/developer/docs). There is no public download until testing is complete.

**A standalone Windows desktop companion by SPAIdER24.** From your first steps in the campaign to the Atlas.

[Release status](https://github.com/spaider246/ExilePath/releases) · [Report a bug or suggest a feature](https://github.com/spaider246/ExilePath/issues) · [Community discussions](https://github.com/spaider246/ExilePath/discussions)

## Features

- Campaign guide, local read-only log detection and progress tracking.
- Character league recognition, with a reminder for permanent leagues such as Standard. In the forthcoming version, screen OCR will require one explicit manual keypress.
- Quest assistance, permanent reward checklist, Atlas tracking and endgame guide.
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
| **Campaign regex** | **Interface languages** |
| [![Campaign regex](screenshots/06-regex-tools.png)](screenshots/06-regex-tools.png) | [![Interface languages](screenshots/07-languages.png)](screenshots/07-languages.png) |

[![Tools menu](screenshots/08-tools.png)](screenshots/08-tools.png)

*Historical screenshots of withdrawn development builds, not the upcoming release. Character names and internal version labels have been removed. Currency prices are historical snapshots.*

## How it works

ExilePath runs independently as a desktop app. It reads local game logs in read-only mode. The forthcoming update is intended to recognize visible English game text only upon explicit manual request, with no automatic screen polling.

- Does not modify game files.
- Does not inject code or read/write the game's process memory.
- Does not automate gameplay, simulate keystrokes/clicks or control your character.
- No game-account credentials or ExilePath account required.
- Settings and progress are stored separately. Optional market and artwork features use third-party online services.

No guarantee of compliance or account safety is made. Do not use 1.0.0; await the replacement build.

## Feedback

Use Issues to report bugs, suggest improvements or report translation problems. Include the app version, Windows version, languages, steps to reproduce and an anonymized screenshot if useful. Do not upload private gameplay logs, profiles, certificates or account data.

## Informacje po polsku

**Publiczna beta 1.0.0 została wycofana. Nie używaj tej wersji.** Przygotowujemy poprawkę 1.0.1, aby odczyt ekranu OCR wykonywał się wyłącznie po jednym ręcznym naciśnięciu klawisza. Do czasu zakończenia testów pobieranie jest wstrzymane. ExilePath odczytuje lokalne logi gry w trybie tylko do odczytu i nie steruje postacią. Nie wymagamy danych logowania do gry.

---

ExilePath is an unofficial fan-made utility, not affiliated with or endorsed by Grinding Gear Games. Path of Exile and related trademarks belong to their respective owners.

This repository is for downloads, feedback and release notes; application source code is not published here.
