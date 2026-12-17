repo: codes99del/Expanded-ratings
branch: main

## Last sync
date: 2026-12-17T00:00:00Z
Pushed from this project via git. Project files are the source of truth. Rating data is maintained in the "Equipment Ratings Master" Claude Sheet and synced into data/ratings-data.js.

### Updated in this project
- Rating data now comes from the Equipment Ratings Master sheet (Equipment / Cooling / Heating tabs).
- Added 4 top-discharge two-piece AHU combinations (T2, R32, 24/36/48/60K) with cooling and heating data, as their own group in the equipment list.
- Batch panel (Alt+Shift+B): new "Download data table (CSV)" button — one row per tonnage with heating at 17/26/30/47°F and total/sensible/latent cooling at 95/100/102/104°F.
- data/ratings-data.json refreshed to match data/ratings-data.js.
- Dropdown headings: Side Discharge now shows (R454B); Top Discharge Two-Piece shows (R32) and its PDFs print R32.
- Side Discharge (SD) and Top Discharge (TD) archived: moved to the bottom of the list, grayed out and labeled "Archived", still selectable. Default selection is now 24K Side Discharge Two-Piece (S2-24).
- Top Discharge Two-Piece (T2) heating replaced with the R32 heating worksheet (20260910); previously a copy of Top Discharge data. T2 cooling still awaits its R32 worksheet.
- T2 heating kW at 70°F indoor, lowest airflow, 52–86°F outdoor (24 cells) replaced by linear interpolation between the 60°F and 75°F indoor rows; the worksheet values (1.8/2/2.1/2.3/2.5/2.7) looked like placeholders.

## Screen map
| Project screen | Repo file |
| --- | --- |
| Ratings Calculator.dc.html | Ratings Calculator.dc.html |
| Rating dataset | data/ratings-data.js |
| Interpolation engine | data/interpolate.js |
