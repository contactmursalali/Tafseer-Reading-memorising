# Hifz — Web App

A web-first 16-line Indo-Pak Mushaf memorization app. Android/Gradle build files have been removed.

## Run locally

Serve this directory with any static HTTP server (for example `python -m http.server 8000`) and open `http://localhost:8000`. Using a server is recommended because the app loads local JSON files.

## Deploy

Upload the contents of this folder to your GitHub repository and enable GitHub Pages for the appropriate branch/folder.

## Tafsir

The Tools menu includes an Ayah-by-Ayah Tafsir lookup for selected editions from spa5k/tafsir_api. It requests public JSON records at runtime and needs an internet connection. The endpoint path follows the repository README (`/tafsir/editions/{edition}/{surah}/{ayah}.json`). Some additional external sources are marked as not yet integrated until their endpoint and data format can be verified. The complete Tafsir corpora are not bundled locally. Missing records are reported rather than replaced with invented commentary.

## Data and attribution

Existing Quran/Mushaf, font, meanings, mutashabihat, rub and ruku data are retained from the supplied project. Review each source's license and attribution requirements before public distribution. The Darussalam screenshot is a visual reference; the current page text/layout data has not been converted into a verified facsimile of that specific printed edition.


## Font file note

The app uses `fonts/DigitalKhattIndoPak.otf` as its actual Indo-Pak font. The separately supplied `indopak-nastaleeq.db` is a SQLite word-location database (not a font file); it contains word records keyed by Surah/Ayah/word and is not substituted for the OTF font.
