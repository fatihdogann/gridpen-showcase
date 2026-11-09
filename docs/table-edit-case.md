# Gridpen: speeding up a single edit in a 100,000-cell table

**English** · [Türkçe](tablo-duzenleme-vakasi.md) · [Gridpen showcase](../README.md)

Gridpen puts tables, formulas and charts on the same canvas. In a local test board with 100,000 populated cells and 1,000 formulas, editing a single cell took about 898 ms in Chromium. I wanted to find out what the browser was doing between committing the edit and displaying the updated result.

## The change

I traced the edit through the canvas and selection UI. An unchanged view could read and convert the same document objects again. I changed the view to reuse its validated object snapshot. The snapshot refreshes when the object, its rich content or a connected endpoint changes. The view owns the snapshot, so reuse stays tied to the data that view displays.

## What I measured

The October 13, 2026 local comparison used the same synthetic table and waited for the first canvas object to render before measuring. Each browser ran three edits before and three after. The values below are median times from committing the edit to verifying the recalculated cell.

| Browser | Before | After |
| --- | ---: | ---: |
| Chromium | 897.9 ms | 565.8 ms |
| WebKit | 490.2 ms | 334.3 ms |
| Firefox | 628.4 ms | 407.9 ms |

Chromium's median fell by about 37%. The first change still left a browser task of about 534 ms in that scenario. These figures describe the local workload above.

## What I checked

The first row starts with A1 = 1 and B1 = 2. B1 contains the formula `=A1*2`. Setting A1 to 42 changes B1 to 84. The browser test also reloads the board and reads the exported backup to verify the input, the recalculated result and the 100,000 cells in the table.

![Gridpen test board. A1 changes from 1 to 42 and B1 recalculates from 2 to 84.](../assets/table-edit-case.gif)

The clip is a separate Chromium run of the same synthetic scenario, captured after the benchmark. It illustrates the edit. The table above comes from the paired October measurements.
