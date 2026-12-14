# SMART Steam Workshop Loader

[![Electron](https://shields.io)](https://electronjs.org)
[![Windows](https://shields.io)](https://microsoft.com)
[![License: MIT](https://shields.io)](https://opensource.org)

Desktop GUI wrapper around SteamCMD for downloading Steam Workshop mods and collections in bulk. Paste your links or IDs, and the app queues everything up without manual console commands.

## Features
* **Collections & single mods:** Paste a link or ID — the app checks if it's a collection and grabs all included items automatically.
* **Fallback parser:** Uses a 3-step lookup (Steam API -> Chromium DOM scraping -> Regex) to extract mod IDs even if the API fails or rate-limits.
* **Download tracking:** Shows real-time speed (MB/s), total download size, and ETA.
* **Session & User-Agent handling:** Configured to get past basic Steam anti-bot checks when scraping collection pages.
* **Localization:** Interface and console logs translated into English, Russian, and Spanish.
* **Themes & logs:** Dark and Light themes with color-coded console output.
* **Bundled SteamCMD:** `steamcmd.exe` is included in the build, so you don't need to install or configure it separately.

## Screenshots

<div align="center">
  <img width="800" alt="Black Theme" src="https://github.com/user-attachments/assets/d3def4ba-01c6-4e5b-87ce-cf4d7783ddd5" />
  <br/>
  <i>Dark Theme</i>
  <br/><br/>
  <img width="800" alt="White Theme" src="https://github.com/user-attachments/assets/97be7daf-65bf-47f1-a6ae-b3c5594daefd" />
  <br/>
  <i>Light Theme</i>
</div>

## How it works
1. You paste Workshop URLs or numeric IDs.
2. The app queries the Steam API to see if an ID belongs to a single item or a collection.
3. If the API doesn't return the items, a hidden Electron window loads the page and parses the IDs directly from the DOM.
4. Before starting the download, the app fetches file sizes from Valve's servers to skip deleted mods and calculate progress.
5. `steamcmd.exe` runs in the background and saves everything to `steamapps/workshop/content/`.

## Running from source
Make sure you have [Node.js](https://nodejs.org) installed, then run:

```bash
git clone https://github.com
cd SMARTSteamWorkshopLoader
npm install
npm start
```
