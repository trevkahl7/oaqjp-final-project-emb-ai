# CLAUDE.md

This file provides context for Claude Code when working in this repository.

## Project Overview

**NLP Emotion Detection** — A Flask web application that analyzes text input and detects emotions using a Watson NLP backend. Users enter text in the browser, and the app returns emotion analysis results via a REST API call to the `/emotionDetector` endpoint.

## Project Structure

```
oaqjp-final-project-emb-ai/
├── templates/
│   └── index.html          # Main UI — text input form and result display
├── static/
│   └── mywebscript.js      # Frontend JS — sends GET request to /emotionDetector
├── requirements.txt        # Python dependencies
├── .claude/
│   ├── hooks/
│   │   └── session-start.sh  # Installs pip dependencies on session start
│   └── settings.json         # Claude Code hook registration
└── README.md
```

## Tech Stack

- **Backend**: Python, Flask
- **Frontend**: HTML, Bootstrap 4, Vanilla JS (XMLHttpRequest)
- **NLP**: Watson NLP emotion detection API
- **Testing**: pytest
- **Linting**: flake8, black

## Key Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/` | Serves the main UI (`templates/index.html`) |
| GET | `/emotionDetector?textToAnalyze=<text>` | Returns emotion analysis for the provided text |

## Common Commands

### Install dependencies
```bash
pip install -r requirements.txt
```

### Run the Flask server
```bash
flask run
# or
python server.py
```

### Lint Python files
```bash
flake8 .
black --check .
```

### Run tests
```bash
pytest
```

## Development Notes

- The frontend (`static/mywebscript.js`) sends a GET request to `/emotionDetector` with a `textToAnalyze` query parameter and renders the response directly into the DOM.
- The Flask backend should route `/emotionDetector` to a function that calls the Watson NLP API and returns the formatted emotion result as a string.
- The emotion detector module lives in `EmotionDetection/` (to be created) and is imported by the Flask server.
