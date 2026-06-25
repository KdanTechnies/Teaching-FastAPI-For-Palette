# Color Palette API — Backend

A simple FastAPI backend that returns color palettes based on a mood. Built to teach students how a backend receives requests, processes logic, and returns structured JSON.

---

## What it does

- Accepts a `POST /palette` request with a mood string
- Matches the mood to a predefined palette
- Returns the colors, theme name, and a tip
- Exposes a `GET /moods` endpoint listing available moods

---

## Tech stack

- **Python 3.10+**
- **FastAPI** — API framework
- **Pydantic** — request validation
- **Uvicorn** — development server

---

## Project structure

```
backend/
├── main.py        # all routes and logic
└── requirements.txt
```

---

## Getting started

**1. Clone the repo**
```bash
git clone https://github.com/your-username/color-palette-api.git
cd color-palette-api/backend
```

**2. Install dependencies**
```bash
pip install fastapi uvicorn
```

**3. Run the server**
```bash
uvicorn main:app --reload
```

Server runs at `http://localhost:8000`

---

## Endpoints

### `POST /palette`
Send a mood, get a color palette back.

**Request body**
```json
{ "mood": "calm" }
```

**Response**
```json
{
  "mood": "calm",
  "theme": "calm",
  "colors": ["#A8DADC", "#457B9D", "#1D3557", "#F1FAEE", "#E9C46A"],
  "tip": "This 'calm' palette works great for calm vibes."
}
```

### `GET /moods`
Returns all available mood keywords.

```json
{ "available_moods": ["calm", "energy", "nature", "dark", "warm"] }
```

---

## Key concepts for students

**Pydantic validation** — the request body is automatically validated before your function runs. If `mood` is missing, FastAPI returns a `422` error without you writing any validation code.

**CORS middleware** — allows the HTML frontend (running on a different origin) to call this API. Without it, the browser blocks the request silently.

**Route decorators** — `@app.post("/palette")` is how FastAPI maps a URL + HTTP method to a Python function.

---

## Available moods

| Keyword | Description |
|---|---|
| `calm` | Cool blues and soft teals |
| `energy` | Bright purples and electric blues |
| `nature` | Earthy greens and warm browns |
| `dark` | Deep navy and dark purples |
| `warm` | Reds, oranges, and yellows |

Any unrecognized mood returns a random palette.
