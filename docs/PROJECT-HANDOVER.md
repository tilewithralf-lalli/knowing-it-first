# Knowing It First — project handover

Updated 24 December 2026

**Status: Done so far.** The live app, GitHub data setup, Drive handover and initial media outreach are in place. Wider suburb coverage and media replies can continue.

## Live app and repository

- Public web app: https://tilewithralf-lalli.github.io/knowing-it-first/
- Public source repository: https://github.com/tilewithralf-lalli/knowing-it-first
- Owner branding: Team Lalli61

## What the app does

Knowing It First is a free mobile-friendly app that brings public suburb information together for people checking a place before moving, visiting or settling there. Where verified exact-suburb crime data is available, the app shows police-recorded offences, ABS 2021 Census population and a five-period view.

The app does not give suburbs a safety score, predict crime, invent zeroes, or substitute a nearby area when an exact source match is missing. The public Queensland Police Service suburb map data does not include a solved or unsolved status for each record, so the app does not guess case outcomes. It is not an emergency service.

## How it works

1. GitHub Pages serves the responsive front end in index.html. The repository also contains app-icon.svg, manifest.webmanifest and service-worker.js for the installable web app.
2. The visitor enters a suburb. The app matches the locality and asks for a state when the same name is used in more than one place.
3. Population is looked up from the Australian Bureau of Statistics 2021 General Community Profile service using the suburb/locality code.
4. NSW, Victoria and South Australia figures come from a generated public-data bundle. Queensland figures are retrieved from Queensland Police Service map data through the separate crime-help-australia service.
5. The app displays the most recent five periods using each jurisdiction’s own labels, categories and reporting periods. When an exact feed is unavailable, it explains the gap and links to an official source.
6. The home page links to ABC Emergency, Bureau of Meteorology warnings, state police news and official Queensland Daniel’s Law information. These links open official sites; they are not in-app live alerts.

## Data files and current runtime

This repository stores the public snapshot data/area-crime-data.json.gz and the full suburb/locality audit data/coverage-audit-2026-12-24.csv.gz. The crime bundle was generated on 24 December 2026. It expands to 15,224,167 bytes and contains NSW, Victoria and South Australia records with source, period, attribution and licence metadata.

The live page loads its NSW, Victoria and South Australia crime bundle from data/area-crime-data.json.gz on GitHub Pages and decompresses it in the browser. It falls back to the public crime-help-australia JSON file if the GitHub copy cannot be loaded or the browser cannot decompress gzip. Queensland crime records are looked up live through the separate crime-help-australia service and are not a separate full static Australian data dump. Do not add upstream credentials, worker-template.js or generated server files to this public repository.

## Coverage audit

The audit has 15,352 ABS 2021 suburb/locality rows. It records the state, locality, official source, matched source name and coverage status.

| Jurisdiction | Audit result |
| --- | --- |
| NSW | 4,515 matched; 29 with no matching row in the current file |
| Victoria | 2,879 matched; 67 with no matching row in the current file |
| Queensland | 3,131 exact boundary matches; 90 localities matched across council boundary sections; 14 with no exact QPS suburb boundary name |
| South Australia | 1,508 matched; 190 with no matching row in the current file |
| Western Australia | 1,701 with no suburb-level five-period feed in the app |
| Tasmania | 778 with no suburb-level five-period feed in the app |
| ACT | 138 with no suburb-level five-period feed in the app |
| Northern Territory | 305 with no suburb-level five-period feed in the app |
| Other territories | 7 with no suburb-level five-period feed in the app |

This audit confirms that exact suburb crime charts are not yet available for every Australian locality. The row-by-row results are in the compressed CSV file in data/.

## Sources and periods

- NSW Bureau of Crime Statistics and Research: calendar years 2022–2025 plus January–September 2026. CC BY.
- Crime Statistics Agency, Victoria: years ending September 2022–2026. CC BY 4.0.
- South Australia Police: financial years 2021–22 to 2025–26. CC BY 4.0.
- Queensland Police Service maps and statistics: live suburb lookup through the separate service.
- ABS 2021 General Community Profile: population source used for suburb context.
- Western Australia, Tasmania, ACT and Northern Territory: the app links to official public information while an exact suburb-level feed is unavailable.

See data/README.md for source URLs and attribution details.

## Juvenile data view

The search form has a separate **Juvenile data (10–17)** choice. It is an official-source guide, not an age filter for the app’s suburb crime chart. The current suburb crime bundle has no alleged-offender age field.

- NSW BOCSAR provides suburb selection and an age filter when the selected offence and counting unit support it.
- Queensland QPS offender statistics are available at LGA, police district and region level, not exact-suburb level. Counts represent offences, not unique people.
- Victoria’s Crime Statistics Agency publishes alleged-offender incident tables by LGA, which are broader than a suburb.
- For other states and territories, the source view links to ABS youth-offender statistics at state and territory level.

Juvenile reporting generally means ages 10–17. This differs from “under 21”, which also includes ages 18–20. The app keeps its existing all-age suburb results separate from these source links.

## Verified live check

A live page check using Currumbin Valley, Queensland returned 2,084 residents from the 2021 Census, 234 recorded offences across the five displayed periods, and a 2025 rate of 31.2 per 1,000 residents. The annual totals shown were 31 for 2022, 67 for 2023, 52 for 2024, 65 for 2025 and 19 for 2026 year to date.

## Public wording

The copy-ready Facebook post is in docs/FACEBOOK-POST.md. A media enquiry was sent to the Gold Coast Bulletin, 9News and Guardian Australia on 24 December 2026, followed by individual enquiries to the Sydney Morning Herald, The Age, The Advertiser, The West Australian, The Mercury, The Canberra Times and NT News. Guardian Australia sent an automatic receipt; publication has not been confirmed.