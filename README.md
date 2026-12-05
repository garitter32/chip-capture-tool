# Chip Go! Capture Tool

A single-page web tool for recording, live, how much operator attention one remote-parking request uses. It was built by the URB team (Chip Motors x URB, remote parking study) for a supervisor using a computer.

**Goal:** measure **m** (occupied operator time) and **w** (elapsed request time) on real requests, so the staffing simulator and the cost model can use measured values instead of assumptions. The ratio m/w is the key number.

**Status:** prototype. It has only been tested with synthetic data. No real requests have been recorded.

## Open the tool

- Live link: https://garitter32.github.io/chip-capture-tool/
- Or download `index.html` and open it in Chrome or Edge. It needs no installation and no server.

For how to use it, see the user guide: https://docs.google.com/document/d/1eTsF85Kyv6hnEsXR-F3lj9FNVuZsGeXxCbO0pYFSp9U/edit?usp=sharing.

## What is in this repo

| File | What it is |
|---|---|
| `index.html` | The whole tool: page, styling and code in one file |
| `README.md` | This file |
| `DATA_DICTIONARY.md` | Every exported table and column, with its meaning |

The capture schema (the design behind the exports) is in a separate document: https://docs.google.com/document/d/1eTsF85Kyv6hnEsXR-F3lj9FNVuZsGeXxCbO0pYFSp9U/edit?usp=sharing.

## Definitions

- **Occupied:** the operator is remotely operating a vehicle, so their attention is fully on it. Attach time counts as occupied (confirmed by Chris).
- **Supervising:** the operator is watching one or more vehicles but is not operating any.
- **w (wall clock):** the length of the request. For a drop-off, it starts when the customer tells the vehicle to park and ends when the vehicle is parked. For a retrieval, it starts when the customer requests the vehicle and ends when they confirm pickup. These boundaries are assumptions, listed below.
- **m:** all occupied seconds for a request, including attach, planned driving and parking work, and problems.
- **Attach wait:** seconds from the start of the request until the operator is in control, measured as the length of the attach phase.
- **Issue seconds:** the part of m spent on problems. It is a subset of m.

## How it works

- Each tap is saved as a timestamped event. Durations (w, m, per-phase times) are calculated from the timestamps. Nothing is typed in as a duration.
- Data is saved in the browser's local storage. It stays until browser data is cleared or **Clear all data** is used.
- Exports are CSV files, one per table. The tool offers download (all tables or one) and copy-to-clipboard.
- Every request is labeled `real`, `synthetic` or `test`, and the label is shown on screen and in the export.
- Nothing is guessed. A value that was not recorded is left empty and exported as `n/a`.
- Ids are made from a short random device code, for example `R-X4LY-1`, so exports from different computers can be combined.

## Edit or host it elsewhere

- **Edit:** open `index.html` in any text editor. The file has three parts: styles (top), page shell, and one script. Functions are short and named by what they do (`start`, `phase`, `op`, `inc`, `hand`, `end`, `build`, `dl`).
- **Host it:** upload `index.html` to any static host (Chip's own site, Netlify, Cloudflare Pages, GitHub Pages). It works as soon as the file is reachable.
- **Change the address:** saved runs are tied to the exact web address. Moving to a new address leaves old runs behind in the old address's browser storage. Export everything before moving.

## Known limits

- Tested with synthetic data only.
- Not an installable offline app. A loaded page keeps working if the connection drops, but refreshing without a connection will fail.
- No import. Exported CSVs cannot be loaded back into the tool.
- Data lives in one browser on one computer. Export after every session.
- Not built: cancelled and rejected outcomes (only completed and aborted), per-phase elapsed seconds in the request export (the data is in `phase_event`), an account id, and unoccupied errands as a request type.
- Utilization in the shift table is only accurate if every request an operator handled during the shift was recorded in the tool.
- The on-screen label reads "Prototype v0.2". The schema document (v0.3) describes this same build.

## Assumptions and open questions

Assumptions:

1. Attach counts toward both w and m.
2. Drop-off: w starts when the customer tells the vehicle to park and ends when the vehicle is parked.
3. Retrieval: w starts when the customer requests the vehicle and ends when they confirm pickup.
4. An operator holds at most two vehicles at once and operates one at a time.
5. Whether w includes queue time is undecided. Attach wait is recorded separately, so w can be adjusted later without recapturing.
6. The real requests will be run. This is not confirmed.

Open questions:

- The exact clock boundaries for retrievals, to be confirmed.
- How to measure the extra operator time that can fall between the customer stepping out and the request starting. The tool does not record it.

## Quick test

1. Open the tool and set the data source to `synthetic`.
2. Press **Start request**, then work through the phases and operator states.
3. Log an intervention, press **Undo last tap** once, then press **Completed**.
4. Press **Download all tables**, open the `request` file in Google Sheets, and check that `w_sec`, `m_sec` and `m_over_w` look sensible.

## License

**[License to be chosen by Chip.]** No license has been added yet.

## Contact

Built by the URB team for Chip Motors. For questions, use the shared Slack channel with the team.
