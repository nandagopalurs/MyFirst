# MyFirst

Simple static UI mockup for capturing basic travel insurance details.

## Run locally

Option 1 (recommended): run from this project folder.

```bash
cd <path-to-MyFirst>
python3 -m http.server 8000
```

Option 2: run from anywhere by pointing `--directory` to your local repo path.

```bash
python3 -m http.server 8000 --directory <path-to-MyFirst>
```

Then open:
- http://localhost:8000/
- or directly: http://localhost:8000/index.html

## Why you may see a folder list in the browser

If you start the server in a different directory (or pass the wrong `--directory` path), Python serves that folder instead and shows a directory listing.
Use your actual local project path for `cd` / `--directory`.
