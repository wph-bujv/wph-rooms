# WPH QR Status Pages

Live status pages for the Qiddiya Water Park Hotel (WPH) project, opened by scanning QR codes on site.
Published with GitHub Pages at **https://wph-bujv.github.io/wph-rooms/**.

This repository holds two separate systems. Their paths are printed in QR codes on site,
so **do not rename, move or delete any of the files or folders below**.

## 1. Guest rooms

Lives at the top level of the repository.

| File / folder | Purpose |
|---|---|
| `index.html` | Room status page. Room QR codes open `…/wph-rooms/?room=<QR ID>` |
| `explore.html` | Building explorer: towers, levels and clickable level layouts |
| `plans/` | Level layout images (Tower A `AL…`, Tower B `BL…`) |
| `plans.json` | Layout data used by the building explorer |
| `WPH_Room_Register.xlsx` | Room register, the data source for all room pages (updated daily) |

## 2. BOH (back of house)

Lives entirely inside the `boh/` folder.

| File / folder | Purpose |
|---|---|
| `boh/index.html` | BOH room progress page. BOH QR codes open `…/wph-rooms/boh/?room=<room>` |
| `boh/BOH_Close_Out_List.xlsx` | BOH close-out list, the data source for the BOH pages |
| `boh/scopes.js` | Scope definitions used by the BOH page |
| `boh/logos/` | Qiddiya, DSA and BUJV logos shown on the BOH page |

## Updating data

To update the pages, replace the Excel file with a new version **under the same name** in the same place:

- Rooms: `WPH_Room_Register.xlsx` (top level)
- BOH: `boh/BOH_Close_Out_List.xlsx`

The pages read the files directly, so changes appear within a minute or two of the commit.

---
Managed by ABCC-UCC Joint Venture (BUJV), Technical & Design Department.
