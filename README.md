# My Quran App

A web app for reading, searching, reciting and memorising the Quran. It works in the browser and can be installed on Android. It can also be added to the Home Screen on iPhone and iPad (Safari, Share, Add to Home Screen) and installed on a computer in Chrome or Edge, though it has only been tested on Android.

**Open it:** https://thequranapp.github.io/

## What it does

- **Read:** all 114 surahs, word by word, with Urdu and English translations, tafsir, tajwid colours and 12 reciters
- **Search:** ask about a topic, by typing or by voice in English or Urdu, or find a word
- **Recite:** checks your recitation on your own device. Treat its warnings as prompts, not verdicts
- **Hifz:** a memorisation plan with daily revision

## Text and sources

The Arabic is the King Fahd Complex text in the reading of Hafs from Asim, supplied by Quran.com. Each surah is checked against a stored fingerprint before it is shown. Full credits are in the app under Settings, Sources.

The topic list, key ayahs and tajwid guide were written for this app and have not been reviewed by a scholar.

## Privacy

No accounts, adverts or trackers. Bookmarks, the Hifz plan, typed searches and recitation stay on your device. Voice search uses the browser's own speech recognition, which usually sends the recording to the browser's maker, such as Google.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `manifest.json`, `sw.js`, `icon-*.png` | Let it be installed and opened without internet |

Please don't add Hifz backups or the offline file to this repository.

Developed by Rao Abdur Rehman.
