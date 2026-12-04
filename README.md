# CSV Quality Workbench

A CSV quality checker with a React dashboard, FastAPI upload endpoint, and Python CLI. It reports data row and column counts, blank values per column, and exact duplicate data rows. The browser can download the report as JSON. Uploaded files are processed in memory and are not saved.

## Project map

| Path | Purpose |
| --- | --- |
| `checker.py` | Shared CSV analyzer and command-line entry point. |
| `api.py` | Upload limit, encoding and delimiter validation, HTTP errors, optional built frontend hosting. |
| `test_api.py` | API-level `unittest` cases. |
| `frontend/src/App.jsx` | Upload form, report view, JSON download. |
| `frontend/src/App.css`, `index.css` | Dashboard styling. |
| `frontend/vite.config.js` | React integration and development `/api` proxy. |
| `frontend/package.json` | Frontend dependencies and scripts. |
| `sample.csv` | Example input. |

## Run locally

The project targets Python 3.12 and needs Node.js and npm for the dashboard. From the project root:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m uvicorn api:app --reload
```

In another terminal:

```powershell
cd frontend
npm install
npm run dev
```

Open the URL Vite prints, usually `http://localhost:5173`. Vite proxies `/api` requests to `http://127.0.0.1:8000`; both servers must run. The API documentation is at `http://127.0.0.1:8000/docs`. On PowerShell installations that block `npm.ps1`, use `npm.cmd` instead of `npm`.

For a locally hosted production build, run `npm run build` in `frontend`, then start Uvicorn from the project root. `api.py` serves `frontend/dist` at `/` only when the directory exists. Rebuild after frontend changes. This does not deploy the app.

CLI usage: `python checker.py sample.csv`. It accepts comma-separated input and prints blank counts and the duplicate total, without the API's detailed report.

## How analysis works

The browser posts `multipart/form-data` to `POST /api/analyze` with `file` and `delimiter`. The delimiter defaults to comma; comma, semicolon, and tab are accepted. The API reads up to 5 MiB plus one byte, decodes UTF-8 (including a BOM), and passes the text to `checker.analyze_csv`. The analyzer uses `csv.DictReader` in strict mode, validates the header, then scans the records once. The dashboard calculates blank percentages as `blank_counts / row_count`.

Example response for a header and two identical data rows:

```json
{
  "row_count": 2,
  "column_count": 2,
  "columns": ["name", "age"],
  "blank_counts": {"name": 0, "age": 0},
  "duplicate_count": 1,
  "duplicate_rows": [{"row": 2, "matches_row": 1}]
}
```

Duplicate row numbers start at 1 after the header, and each duplicate points to the first identical data record. A blank is a missing field, an empty string, or whitespace-only text. Duplicates compare original parsed strings, so case, spaces, and missing versus empty fields differ. Short rows are accepted and missing fields count as blanks. Quoted newlines can span physical lines; the extra-cell error uses the parser's physical line number.

The API returns HTTP 400 for an unsupported delimiter, invalid UTF-8, an empty file, blank or duplicate header names, malformed CSV, or a row with more cells than the header. Files above 5 MiB return HTTP 413. The server does not validate filename extension or MIME type.

## Checks

```powershell
python -m unittest -v
cd frontend
npm run lint
npm run build
```

`test_api.py` covers clean input, blanks, duplicates, empty input, extra cells, invalid encoding, supported alternate delimiters, and an unsupported delimiter. There are no automated frontend tests.

## Known issues and limits

- The analyzer retains unique rows and duplicate references in memory. The API has a 5 MiB input cap; the CLI has no size cap.
- The CLI supports only comma-separated files and has fewer report details than the API.
- Several strings in `frontend/src/App.jsx` contain visibly corrupted punctuation (`Â`, `â€¦`, `â€”`).
- `frontend/index.html` still has the template title `frontend`, and `frontend/README.md` is the Vite template.
- The frontend assumes successful API responses have the expected fields; it has no response schema check or UI tests.
- The API has no authentication, row limit, or report persistence. Review these before exposing it publicly.

## Change guide

Change CSV rules and report fields in `checker.py`, then update `test_api.py` and `frontend/src/App.jsx`. Change upload limits, delimiters, or HTTP error behavior in `api.py` and align the form and guidance in the frontend. Change local backend routing in `frontend/vite.config.js`. Keep response field names and row numbering consistent across Python and React.
