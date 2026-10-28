# Columns Report

**C# and Revit API · Windows Forms · Model-data extraction**

## Overview

A Revit reporting add-in that converts structural-column instance data into a formatted Excel workbook without requiring Excel automation.

Individual KAITECH Revit API assignment.

## What It Does

- Collects host-model structural-column instances and orders them by element ID.
- Exports family/type identity, coordinates, level offsets, height and volume.
- Converts length and volume values to metric units.
- Builds a formatted workbook with filters, a frozen header row and page settings.
- Uses a selected output folder, a timestamped filename and an optional open-after-export action.

## How It Works

1. Open the report dialog in Revit and choose an existing output folder.
2. Run the export.
3. Review the saved workbook and any result messages.

## Technical Highlights

- C# and Revit API
- Windows Forms
- Model-data extraction
- Open XML workbook generation
- Metric reporting

## Scope and Limitations

- The scope is host-document structural columns, not linked models or a selected/view-specific subset.
- Missing parameters and location/height fallbacks can produce zero, approximate or fallback values that need model review.
- Configured build targets are not a cross-version runtime verification claim.

**Model or data impact:** Reads model data and writes an external workbook without modifying model elements.

## Validation and Evidence

This page describes the reviewed implementation. Visual evidence is planned: screenshots and, where interaction benefits from it, a short demonstration will be added after capture and review.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
