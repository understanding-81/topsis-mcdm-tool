# TOPSIS MCDM Tool

A Python implementation of the TOPSIS multi-criteria decision-making method, with:

- a command-line interface
- a Flask API
- a React/Vite web interface

## CSV format

The input CSV must have at least three columns:

1. An identifier for each alternative (for example, a model or project name)
2. One or more numeric criterion columns

The first column is preserved in the output and is not used as a criterion. The
remaining columns must contain numeric values.

Example:

```csv
Model,Cost,Performance,Battery,Camera
M1,250,7,4000,12
M2,300,9,4500,16
M3,200,6,3800,8
M4,275,8,4200,13
```

Use `sample.csv` for the CLI or `frontend/public/sample_input.csv` for the web
interface.

## Command-line interface

Python 3.7 or newer is required.

Install the package from the repository root:

```bash
python -m pip install .
```

Run TOPSIS with:

```bash
topsis <input-file> <weights> <impacts> <output-file>
```

- `<weights>` is a comma-separated list with one value per criterion.
- `<impacts>` is a comma-separated list of `+` or `-`.
- `+` means a benefit criterion (larger is better).
- `-` means a cost criterion (smaller is better).

The command writes `Topsis Score` and `Rank` columns to `output.csv`.

There is no packaged executable or installer in this repository. Use the
Python package installation above.

## Run the web application locally

### 1. Start the Flask backend

From the repository root:

```bash
python -m pip install -r backend/requirements.txt
python backend/app.py
```

The API listens on `http://localhost:5000`. The health endpoint is
`GET /`; the TOPSIS endpoint is `POST /api/topsis`.

`/api/topsis` accepts a `multipart/form-data` request with:

- `file`: a CSV file
- `weights`: comma-separated numeric weights
- `impacts`: comma-separated `+` or `-` values

### 2. Start the React frontend

In another terminal:

```bash
cd frontend
npm install
npm run dev
```

Vite prints the local frontend URL (normally `http://localhost:5173`). To point
the frontend at a backend other than the configured `VITE_API_BASE_URL`, create
`frontend/.env.local`:

```dotenv
VITE_API_BASE_URL=http://localhost:5000
```

Restart the Vite development server after changing environment variables.

## Other frontend commands

```bash
cd frontend
npm run build
npm run preview
```

`npm run build` creates the production files, and `npm run preview` serves the
previous build locally.

## Development

- CLI package: `topsis/topsis.py`
- Flask API: `backend/app.py`
- React application: `frontend/src`
- API dependency file: `backend/requirements.txt`
- Python package metadata and console entry point: `setup.py`

## License

This project is licensed under the MIT License.
