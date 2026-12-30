# Cyber incidents at India’s banks, December 2026

An interactive dashboard of twelve reported cases from December 2026. It is a manually curated snapshot of public reporting as of 30 December 2026, 3:00 pm IST. It is not a live threat feed.

## Run it

Open `index.html` in a browser. No server or install is needed. To put it online, upload `index.html` and `data.js` together to any static host, such as GitHub Pages.

## Files

| File | Purpose |
|---|---|
| `index.html` | The dashboard |
| `data/incidents.json` | The data you edit |
| `build.py` | Checks the data, then writes `data.js` and the CSV files (Python 3, no packages) |
| `data.js` | Generated copy that the dashboard reads |
| `data/*.csv` | Generated tables for Power BI or Excel, linked by `incident_id` |

## Update an incident

1. Edit the incident in `data/incidents.json`.
2. Change its `last_updated_date`, and `as_of` and `as_of_label` under `meta`.
3. Run `python build.py`. If something is wrong, it lists the errors and writes nothing.
4. Refresh the page.

Use `null` for anything unknown, never `0`. Dates are `YYYY-MM-DD`. Amounts are in ₹ crore (`INR crore`). Every incident needs all eight `chain` stages. The first, Initial access, has no column in the grid: it feeds the line under the title and the Facts tab of each case. The money chart has its own figures, under `money`.

## Add a source

Add an entry to `sources` with a new `source_id` and the right `incident_id`. Set `access` to `read` (page checked), `excerpt` (search excerpt only) or `not_opened` (needs verification). Then list the `source_id` in the stage or event it supports.

## Add a timeline event

Add an entry to the incident's `timeline`, in date order: `date` for sorting, `when` as the source words it, `type`, `text`, `evidence` and `sources`. Reuse the existing types: First known activity, Detection, Public disclosure, Service restriction, Restoration, Restoration expected, Investigation.

## Add your own view

Set `analyst_note` on an incident to a sentence or two of your own. It appears as "Analyst's read" on that bank's Cases page. Leave it `null` to show nothing. Your byline comes from `curator` under `meta`.

## Evidence labels

| Value | Shown as | Use when |
|---|---|---|
| `bank` | Confirmed by bank | A bank disclosure, or a bank statement quoted by a named outlet |
| `authority` | Confirmed by authority | Police, a regulator or an agency said it on record |
| `reported` | Reported | News or an unnamed official said it |
| `claimed` | Claimed / unverified | A threat actor or other source alleges it |
| `inference` | Analytical inference | You are interpreting known facts |
| `unknown` | Unknown / not disclosed | No reliable public detail exists |

Cell colours are separate from evidence: `green` mitigation or restored, `amber` partial or open, `red` customer or financial impact, `gray` unknown, `purple` unverified claim. Solid cells are confirmed; outlined cells are reported.

## Known limits

- Six links from the original brief could not be opened and are marked "Not opened, needs verification".
- Indian Bank's details stay "Reported" because no original bank document was found, although press reports quote its statement.
- The police and cash-withdrawal details for Bank of Maharashtra come partly from a secondary site that cites the original reports.
