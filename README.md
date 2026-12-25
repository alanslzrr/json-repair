# JSON Repair Web Demo

**Paste broken JSON and get a valid document.**

Language models and hand-edited files often produce JSON with missing quotes, trailing commas or unclosed brackets, which `json.loads` rejects. This project comes from the need to recover those documents without correcting them by hand. Its main value is a page that returns the repaired JSON together with the list of changes, on the user's own computer.

**The repair library in this repository is [json_repair](https://github.com/mangiucugna/json_repair) by Stefano Baccianella, published under the MIT License.** This repository packages a copy of it with a self-contained Flask application that repairs malformed JSON in the browser.

The page sends the text to a local endpoint and shows the repaired document next to the parser log.

**Technologies:** Python, Flask, Flask-CORS, plain JavaScript, HTML and CSS.

![Web page with malformed JSON on the left, the repaired document on the right and the logged repair actions below](docs/demo.png)

## Origin of the code

| Part | Origin |
|---|---|
| `backend/src/`, `backend/tests/` | json_repair 0.29.8, unmodified except for one import line in the tests |
| `backend/app.py` | Based on the demo in the upstream `docs/` folder. Added: the application also serves the page |
| `frontend/static/js/index.js` | Based on the same demo. Added: a copy button, a local endpoint and a division into functions |
| `frontend/templates/index.html` | Redesigned page with the same three text areas |

## How it works

1. The page waits 500 ms after the last keystroke and cancels the previous request.
2. `POST /api/repair-json` receives `{"malformedJSON": "..."}` and calls `loads(text, logging=True)`.
3. Valid input is parsed with the standard `json` module. Otherwise the parser returns the repaired object and its log.

## Getting started

```bash
git clone https://github.com/alanslzrr/json-repair.git
cd json-repair
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m flask --app backend.app run --port 8000
```

The page is then available at `http://127.0.0.1:8000`. The library tests run from `backend/`:

```bash
cd backend
python -m pytest tests/test_json_repair.py
```

The commands were verified with Python 3.12 and Flask 3.1.

## Limitations

- A repair is a heuristic guess. For example, `{"a": , "b": 2}` becomes `{"a": "b"}`, and an unclosed array can absorb the keys that follow it.
- The page lists repairs that this version does not perform: MongoDB types, concatenated strings and escaped JSON strings are not converted correctly, and `None` becomes the string `"None"`.
- Input that is already a valid JSON array produces an error message or, when its second element is also an array, only its first element, because the script confuses it with the pair of result and log.
- The log is incomplete. Single quotes, trailing commas, missing commas, Python booleans and some missing closing brackets are repaired without an entry.
- Object keys are returned in alphabetical order, the default of Flask.
- The full input is stored in the page address.
- The copy of the library dates from October 2024. New projects should install the current release with `pip install json-repair`.

## Licence

json_repair, and the upstream demo on which this application is based, are distributed under the MIT License, Copyright (c) 2023 Stefano Baccianella. The notice is kept in [LICENSE-json_repair.txt](LICENSE-json_repair.txt). Adaptation by Alan Salazar.
