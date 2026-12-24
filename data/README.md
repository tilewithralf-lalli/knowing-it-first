# Data files, sources and coverage

## Files

- area-crime-data.json.gz is a compressed snapshot generated on 24 December 2026. It expands to 15,224,167 bytes and includes 4,515 NSW areas, 2,880 Victorian areas and 1,979 South Australian areas. The JSON includes source periods, update dates, source links, attribution and licence fields.
- coverage-audit-2026-12-24.csv.gz is the compressed row-by-row audit of 15,352 ABS 2021 suburb/locality records. Decompress it with a standard gzip utility to read the CSV.

The crime snapshot came from Knowing-It-First-Android-Source-v23.zip. The audit lists state, ABS locality, official source, matched source suburb and coverage status. Neither file contains personal names, phone numbers, email addresses or street addresses.

## Data sources and attribution

- NSW Bureau of Crime Statistics and Research, Recorded Criminal Incidents by month — by Suburb. Calendar years 2022–2025 plus January–September 2026. Creative Commons Attribution (CC BY). Source: https://bocsar.nsw.gov.au/statistics-dashboards/open-datasets/criminal-offences-data.html
- Crime Statistics Agency, Victorian Government, Data tables — Recorded offences, year ending September 2026. Periods are years ending September 2022–2026. Creative Commons Attribution 4.0 International (CC BY 4.0). Source: https://discover.data.vic.gov.au/en_AU/dataset/data-tables-recorded-offences
- South Australia Police, Crime statistics. Financial years 2021–22 to 2025–26. Creative Commons Attribution 4.0 (CC BY 4.0). Source: https://data.sa.gov.au/data/dataset/crime-statistics
- Australian Bureau of Statistics, 2021 General Community Profile. Population values are retrieved by the app from the ABS ArcGIS feature service: https://services1.arcgis.com/vHnIGBHHqDR6y0CR/arcgis/rest/services/2021_ABS_General_Community_Profile/FeatureServer/5/query
- Queensland Police Service, Maps and statistics. The web app uses live exact-suburb lookups through the separate service: https://www.police.qld.gov.au/maps-and-statistics

## Coverage limits

The audit found 4,515 matched NSW records and 29 unmatched localities; 2,879 matched Victorian records and 67 unmatched; 1,508 matched South Australian records and 190 unmatched. Queensland returned 3,131 exact boundary matches, 90 localities matched across council boundary sections and 14 with no exact QPS boundary name. WA, Tasmania, ACT, NT and other territories do not yet have an exact suburb-level five-period feed in the app.

The app links to official sources when an exact feed is unavailable. The audit is a coverage check, not a safety rating and not a crime prediction.

## Runtime note

The live web page reads the NSW, Victoria and South Australia crime bundle from area-crime-data.json.gz on GitHub Pages and decompresses it in the browser. It falls back to the separate crime-help-australia JSON endpoint if the GitHub file cannot be loaded or the browser cannot decompress gzip. Queensland still uses that service’s live QPS API proxy. Keep credentials and server-only files out of the public repository.

## Juvenile age view

The web app includes a separate **Juvenile data (10–17)** view. It does not filter the existing suburb crime totals, because those incident files do not contain offender ages.

- Queensland: the app shows age 10–17 offender counts from the latest QGSO regional tables (2024–25) for all seven QPS police regions. Currumbin Valley and common Gold Coast area names are matched to South Eastern Police Region. These are region totals, not exact suburb counts.
- Queensland categories are offences against the person, offences against property and other offences. A person may appear more than once or in more than one category; the figures are not unique young people. Some small cells in the source tables are confidentialised.
- NSW: BOCSAR provides an age filter for supported offences and counting units, but the current app bundle does not include that age field.
- Victoria: CSA publishes alleged-offender incident tables by LGA; the current suburb feed does not include offender age.
- Other states and territories: the app links to official youth offender sources, which do not provide an exact-suburb age count in the current app.

Sources: QGSO, [Crime report, Queensland, 2024–25 appendix](https://www.qgso.qld.gov.au/issues/7856/crime-report-qld-2024-25-appendix.pdf); QPS, [Maps and statistics](https://www.police.qld.gov.au/maps-and-statistics).

The label **Juvenile** uses the official 10–17 age band. It is not the same as under 21, which also includes people aged 18–20.