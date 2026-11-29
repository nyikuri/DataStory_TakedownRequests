# Kenya's Takedown Requests to Google, in Context

A data story for **Visual Communication and Data Storytelling** (Constructor University). It asks how hard Kenya's government presses Google to remove content, and how that compares with the rest of Africa.

## What the story shows

- Kenya filed **93 takedown requests** to Google between 2019 and 2025, second only to Egypt in Africa.
- Google removed only **17%** of the items Kenya asked for. Among the 13 African countries with at least 20 items requested, only Tanzania is lower.
- Requests are set against protest activity (ACLED) and internet shutdown records (Access Now STOP).
- The Information and Communications Authority files the most requests (39 of 93). Court orders name the most items but get under 10% removed.

## Notebook

All visuals are interactive Plotly charts in `requests.ipynb`. Run the cells from the top, in order.

Python packages: `pandas`, `numpy`, `plotly`, `pycountry`, `openpyxl`, `nbformat`, `ipykernel`.

## Data

Raw data is not committed (`data/raw/` is git-ignored). Download these files and put them in `data/raw/`:

| File | Source |
|---|---|
| `google-government-removal-requests.csv` | Google Transparency Report, "Government requests to remove content" (CSV download) |
| `Africa_aggregated_data_up_to_week_of-*.xlsx` | ACLED, Africa aggregated data (weekly, Admin 1) |
| a file with `STOP` in its name (`.xlsx`) | Access Now #KeepItOn STOP dataset: https://www.accessnow.org/shutdown-tracker/ |

The notebook finds the ACLED and STOP files by pattern, so the exact file names can differ.

## Caveats

- ACLED's rise in recorded protests may partly reflect wider coverage. The protest comparison shows correlation, not cause.
- STOP counts platform blocks, such as Telegram, as shutdowns. Five of Kenya's six government-ordered records are Telegram blocks.
- Small samples are flagged in the charts. Countries with fewer than 20 requested items are left out of the share-removed map.