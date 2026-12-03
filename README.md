# Budget Performance Report

A static dashboard (no server, no build step) that reads `data/budget.csv` and shows totals,
a chart by division, and a searchable, sortable table of budget lines.

## Publish on GitHub
1. Create a repository and upload `index.html`, `README.md` and the `data/` folder.
2. **Settings → Pages → Deploy from a branch → `main` / root → Save.**
3. Your report appears at `https://<username>.github.io/<repo>/`.

## Update the data ("live")
1. Replace `data/budget.csv` with your latest export (paste the full table in, tab-separated is fine,
   or save from Excel as CSV). Keep the same column headings:
   `Coding Block, Description, Division, Source, Type, Original Budget, Revised Budget,
   Difference, Payment, PO, PR, TotalExps, Available Balance`.
2. Commit the file. GitHub Pages republishes in about a minute and open pages refresh every 5 minutes.

Numbers in brackets, such as `(13.00)`, are read as negatives. Revenue rows are credits.
The sample `budget.csv` has 4 rows only; replace it with your full data.
