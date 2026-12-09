# Mountain pass seasons in Europe

Version **2026-12-09** · 23 passes and mountain roads · 144 dated seasons · Austria, France, Iceland, Norway, Romania, Switzerland

Opening and winter-closing dates of seasonal mountain passes and mountain roads in Switzerland, Norway, Austria, France, Romania and Iceland: every opening and closing since 2000 for the five Canton of Uri passes, the operators' earliest and latest dates, this year's dates, night closures and live-status links. Every row cites the road operator or public authority it was read from and the date it was checked.

Page: https://roadcutco.com/open-data/

## Files

| File | Content |
|---|---|
| [mountain-passes.json](https://roadcutco.com/data/open/mountain-passes.json) | Everything: one record per pass with its yearly dates nested in `years` |
| [mountain-passes.csv](https://roadcutco.com/data/open/mountain-passes.csv) | One row per pass |
| [mountain-pass-seasons.csv](https://roadcutco.com/data/open/mountain-pass-seasons.csv) | One row per pass and year |
| [mountain-passes.schema.json](https://roadcutco.com/data/open/mountain-passes.schema.json) | JSON Schema (draft 2020-12) of the JSON file |
| [datapackage.json](https://roadcutco.com/data/open/datapackage.json) | Frictionless Data Package describing both CSV files |

CSV: comma-separated, UTF-8 with BOM, CRLF line endings, empty cell = no value. Dates are ISO 8601 (YYYY-MM-DD); recurring days are MM-DD.

## Licence and how to cite

Creative Commons Attribution 4.0 International (https://creativecommons.org/licenses/by/4.0/). You may copy, adapt and use the data, also commercially, if you credit **Roadcut (roadcutco.com)**.

Suggested citation:

> Roadcut (2026). Mountain pass seasons in Europe [Data set], version 2026-12-09. https://doi.org/10.5281/zenodo.24952356. Licence: CC BY 4.0.

Exception: `elevation_m` comes from OpenStreetMap (© OpenStreetMap contributors, Open Data Commons Open Database License 1.0, https://opendatacommons.org/licenses/odbl/1-0/). Credit OpenStreetMap when you use that column.

The underlying facts were published by these road operators and public authorities; each row links the exact page:

- CNAIR, Romanian National Company for Road Infrastructure Administration
- Canton of Graubünden, Civil Engineering Office
- Canton of Uri, Baudirektion
- Département de la Savoie
- Großglockner Hochalpenstraßen AG (road operator)
- Nasjonale turistveger (Norwegian Public Roads Administration)
- Vegagerðin (Icelandic Road and Coastal Administration)

## Fields: mountain-passes.csv and the records in mountain-passes.json

| Field | Type | Empty allowed | Description |
|---|---|---|---|
| `id` | string | no | Stable identifier (lower-case, ASCII, hyphens). Never reused or renamed. |
| `name` | string | no | Name of the pass or mountain road, in the local language. |
| `road` | string | yes | Road number where the operator uses one (e.g. DN7C, Fv63). |
| `country_code` | string | no | ISO 3166-1 alpha-2 country code. |
| `country` | string | no | Country name in English. |
| `elevation_m` | integer | yes | Summit elevation in metres, from the OpenStreetMap mountain_pass node (ODbL, see elevation_source). Empty where not measured. |
| `elevation_source` | string | yes | OpenStreetMap node the elevation comes from, with its licence (© OpenStreetMap contributors, ODbL 1.0). |
| `season_type` | string (yearly_record, record_window, weather_closure, average, operator_text, year_round) | no | What the season fields rest on: yearly_record = dated opening and closing for every year (typical = median); record_window = earliest and latest dates published by the operator, without years; weather_closure = closed every winter, but on no fixed date: the road authority closes the road when the weather requires and announces the reopening each year (no typical dates are given); average = the operator's published average opening; operator_text = the operator's own wording, no dates; year_round = kept open all winter. |
| `season_description_en` | string | no | The usual season in one English sentence, exactly as printed on roadcutco.com where the site prints one. |
| `season_basis` | string | no | What the season figures are based on (series, period, regulation). |
| `typical_open` | month-day | yes | Typical opening day (MM-DD): median of the yearly record, or the operator's average. |
| `typical_close` | month-day | yes | Typical winter closing day (MM-DD): median of the yearly record. |
| `open_earliest` | month-day | yes | Earliest opening on record (MM-DD). |
| `open_earliest_year` | integer | yes | Year of open_earliest, where the source gives it. |
| `open_latest` | month-day | yes | Latest opening on record (MM-DD). |
| `open_latest_year` | integer | yes | Year of open_latest, where the source gives it. |
| `close_earliest` | month-day | yes | Earliest winter closing on record (MM-DD). |
| `close_earliest_year` | integer | yes | Year of close_earliest, where the source gives it. |
| `close_latest` | month-day | yes | Latest winter closing on record (MM-DD). May fall in January of the following year. |
| `close_latest_year` | integer | yes | Year of close_latest, where the source gives it. |
| `closed_by_rule_from` | month-day | yes | Start of a closure period fixed by date in regulation (MM-DD). Empty in every row since version 2026-12-09: no pass in the dataset has one (the Romanian rows wrongly carried 20 Oct – 30 Jun until then, see Changes). Kept so the columns stay stable. |
| `closed_by_rule_to` | month-day | yes | End of a closure period fixed by date in regulation (MM-DD). Empty in every row since version 2026-12-09, see closed_by_rule_from. |
| `night_closure` | boolean | yes | Closed at night even in season. Empty where not known. |
| `source_url` | string | no | Official page the season was read from (road operator or public authority). |
| `source_publisher` | string | no | Who publishes source_url. |
| `live_status_url` | string | no | Where the operator publishes the current status. This dataset is a record, not live status. |
| `checked` | date | no | Date (YYYY-MM-DD) the source was last read by Roadcut. |
| `page_url` | string | no | Roadcut page about this pass (Pass of the Week page, or the winter pass closures table). |
| `roadcut_route_url` | string | yes | Roadcut road trip that drives this pass, if any. |
| `years_recorded` | integer | no | Number of years with a dated opening or closing in this dataset (see mountain-pass-seasons.csv). |
| `latest_year` | integer | yes | Newest year with a dated opening or closing. |
| `latest_opened` | string | yes | Opening in latest_year (YYYY-MM-DD, or YYYY-MM). |
| `latest_closed` | date | yes | Winter closure in latest_year. |

(`years_recorded`, `latest_year`, `latest_opened` and `latest_closed` are CSV only; the JSON carries the full `years` list.)

## Fields: mountain-pass-seasons.csv and `years` in the JSON

| Field | Type | Empty allowed | Description |
|---|---|---|---|
| `id` | string | no | Pass id (see mountain-passes.csv). |
| `name` | string | no | Pass name. |
| `year` | integer | no | Season year. |
| `opened` | string | yes | Opening date (YYYY-MM-DD, or YYYY-MM when only the month is certain). Empty if not recorded. |
| `opened_precision` | string (day, month) | yes | day or month. |
| `opened_status` | string (actual, planned) | yes | actual, or planned where only the operator's plan was confirmed. |
| `closed` | date | yes | Winter closure date (YYYY-MM-DD). Empty if not recorded. |
| `note` | string | yes | The source's own remark, untranslated (e.g. German from the Canton of Uri). |
| `opened_source` | string | yes | Official page the opening was read from. |
| `closed_source` | string | yes | Official page the closure was read from. |

## Method

- Every date was read on the road operator's or public authority's own page or document, linked in `source_url`, `opened_source` or `closed_source`, on the date in `checked`. Press reports and private websites are not used.
- Canton of Uri passes (Furka, Susten, Gotthard, Klausen, Oberalp): parsed from the canton's table "Passöffnungen und Passschliessungen seit 2000". `typical_open` and `typical_close` are the medians over all years.
- Norwegian roads: the earliest and latest dates on each Nasjonale turistveger route page; the operator gives no years, so no typical date is computed.
- What a source does not publish is left empty, never estimated.
- This is a historical record, not live road status. Before driving, check `live_status_url`.

## Known limitations

- Romanian roads (`weather_closure`): CNAIR has closed the high sections by the weather, not on a fixed date, since 2023, and announces each reopening; no typical dates are given. Earlier versions of this dataset wrongly listed a regulated closure 20 Oct – 30 Jun (see Changes).
- `opened_status = planned` marks an opening announced by the operator but not confirmed afterwards.
- Coverage is limited to the passes on Roadcut's routes; it is not a complete list of European passes.

## Changes

- 2026-12-09: Correction: Transalpina (DN67C) and Transfăgărășan (DN7C) no longer have season_type `statutory` with closed_by_rule_from/to 10-20 and 06-30 ("closed by regulation 20 Oct – 30 Jun"). That has not been true since 2023: the road authority CNAIR closes the high sections when the weather requires (usually from late October) and announces each reopening. They are now season_type `weather_closure`, with no closure dates. The value `statutory` is no longer used; closed_by_rule_from/to are empty in every row.

## Updates

The files are rebuilt from Roadcut's source data every time roadcutco.com is published. `version` is the newest date a source was checked. Corrections: hello@roadcutco.com.
