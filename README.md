# Knowing It First

Free mobile-friendly web app for checking Australian suburb population, police-recorded offences and official information links.

The public website is served by GitHub Pages: https://tilewithralf-lalli.github.io/knowing-it-first/

The front end uses exact suburb matching, ABS 2021 population data and jurisdiction-specific police records. The app does not score suburbs or predict crime. Its official warning and police links open the source websites; Knowing It First does not send live alerts.

## Project and data files

- [Project handover](docs/PROJECT-HANDOVER.md)
- [Data sources, licences and coverage limits](data/README.md)
- [Copyable Facebook post](docs/FACEBOOK-POST.md)
- Compressed suburb crime data snapshot: data/area-crime-data.json.gz
- Compressed 15,352-locality coverage audit: data/coverage-audit-2026-12-24.csv.gz

## Runtime service

The live page reads its NSW, Victoria and South Australia data bundle from data/area-crime-data.json.gz on GitHub Pages and decompresses it in the browser. If that file cannot be loaded or the browser cannot decompress it, the page falls back to the public service at https://crime-help-australia.tilewithralf.chatgpt.site/data/area-crime-data.json. Queensland Police search requests still use that separate service for live lookups. Server credentials and server-only files are not included in this public repository.

The app shows only verified source figures. Some Australian localities do not yet have an exact suburb-level crime feed.