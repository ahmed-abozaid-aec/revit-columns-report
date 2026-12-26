# Columns Report

![C#](https://img.shields.io/badge/C%23-239120?style=flat-square)
![Revit API](https://img.shields.io/badge/Revit%20API-2024-186BFF?style=flat-square)
![WinForms](https://img.shields.io/badge/UI-WinForms-5C2D91?style=flat-square)
![Open XML](https://img.shields.io/badge/output-.xlsx%20(Open%20XML)-217346?style=flat-square)

Exports every structural column in a Revit model to a formatted Excel report in one click.

*Individual project. KAITECH Revit API course assignment. Shown in Revit 2024.*

![One click in Revit: the report opens in Excel with one row per structural column](evidence/screenshots/columns-demo.gif)

**[▶ Watch the 40-second walkthrough on YouTube](https://youtu.be/WMfJdvUZ5S4)**: the ribbon button, choosing the folder, the export, the Excel report and the built-in guards.

**[Read the full case study](https://ahmed-abozaid-aec.github.io/columns-report/)** on the portfolio website.

*Short version: [21-second demo clip](evidence/demo/columns-demo.mp4).*

## The problem

Column locations, levels, heights and volumes are often needed in Excel for checking and quantities. Copying them out of Revit schedules by hand is slow and easy to get wrong.

## What it does

- Collects every structural column of the active model, sorted by element ID.
- Writes one row per column with 11 fields, converted to meters and cubic meters.
- Uses the project location for the coordinates, so Easting and Northing match the site.
- Saves a timestamped `.xlsx` to the chosen folder and opens it.
- Reads the model only. Nothing in Revit is changed.

![The Columns Report window over the structural model](evidence/screenshots/columns-window.png)

## Result

The demo model has **86 structural columns from 2 families**: 43 steel `UC356x368x129` columns and 43 concrete `900x900mm` columns. One click on Export gives an 86-row report.

![The report in Excel: one row per column, with filters on every header](evidence/screenshots/columns-excel.png)

## The report

| Column | Content | Unit |
|---|---|---|
| Family | Family name | — |
| Type | Type name | — |
| ID | Revit element ID | — |
| Easting | East-West position from the project location | m |
| Northing | North-South position from the project location | m |
| Base Level | Base level name | — |
| Base Offset | Offset from the base level | m |
| Top Level | Top level name | — |
| Top Offset | Offset from the top level | m |
| Height | Column height | m |
| Volume | Computed volume | m³ |

- Numbers are shown with 3 decimals.
- The header row is frozen and every column has a filter.
- The sheet is named `Columns` and is set to print in landscape.
- File name: `<model>-Columns Report [yyyy-MM-dd_hh-mm-ss AM/PM].xlsx`, for example `Structural 04-Columns Report [2026-08-29_09-33-51 PM].xlsx`.

## Worked example

From the demo report:

| | Steel column | Concrete column |
|---|---|---|
| Type | `UC356x368x129` | `900x900mm` |
| Base | Level 1, offset 0.000 m | T.o.footing, offset −0.700 m |
| Top | `Parpet` (the level name as typed in the model), offset 0.000 m | Level 1, offset 0.000 m |
| Height | 15.418 m | 3.570 m |
| Volume | 0.250 m³ | 1.020 to 2.795 m³ |

![The end of the report: row 87 is the 86th column, and the header stays frozen](evidence/screenshots/columns-excel-end.png)

## Guards

| Case | What happens |
|---|---|
| No project open, or a family document | It stops with a clear message |
| The folder is empty or does not exist | "Choose a valid report saving path before exporting." |
| No structural columns in the model | A report with the headers only, and a message. No crash |
| A file with the same name already exists | A new file name is used. Nothing is overwritten |
| The report is saved but cannot be opened | The saved path is shown so it can be opened by hand |
| Any export error | The message is shown and the window stays open |

## How it works

![The Columns Report button on its own ribbon tab, with its tooltip](evidence/screenshots/columns-ribbon.png)

1. A ribbon button opens a WinForms window owned by Revit.
2. The user picks a folder, or keeps the default Documents folder, and clicks Export.
3. The collector reads every structural column and builds the rows.
4. The writer creates the `.xlsx` and Excel, or any program that reads `.xlsx`, opens it.

## How it is built

- Separate services for collecting the columns, reading parameters, converting units and writing the file.
- **Location fallback:** the location point, then the midpoint of the location curve (for slanted columns), then the center of the bounding box.
- **Height fallback:** the height parameter, then "Unconnected Height", then the top and base levels with their offsets, then the bounding box.
- **Excel is not needed to create the file:** the `.xlsx` package (ZIP and XML parts) is written directly, with styles, number formats, column widths, a frozen pane, an AutoFilter and page setup.

## Revit API used

`FilteredElementCollector` with `OST_StructuralColumns`, `FamilyInstance` and `FamilySymbol`, built-in parameters (base and top level and offset, height, computed volume), `LocationPoint` and `LocationCurve`, `ProjectLocation.GetProjectPosition`, bounding boxes, and an `IExternalApplication` ribbon tab.

## How it is checked

- **Counted against the model:** the demo model has 86 structural columns from 2 families, 43 steel and 43 concrete. All 86 are in the report, rows 2 to 87, sorted by element ID.
- **Values read row by row:** the steel columns run from Level 1 to the roof level, 15.418 m high and 0.250 m³ each; the concrete columns are 3.570 m high, or 4.970 m for the two on a deeper footing.
- **Read-only:** the command starts no transaction, so it cannot change the model.

## Limits

- Host model only: columns in linked models are not included.
- The whole model is exported. There is no selection or view filter.
- A missing parameter is written as empty text or zero, so the report should be reviewed.
- The column widths are fixed, so a few long headers are cut until the column is widened in Excel.

---

[Ahmed Abozaid](https://github.com/ahmed-abozaid-aec) · BIM Developer · [Portfolio](https://ahmed-abozaid-aec.github.io/) · Project documentation only. Source code is not included.
