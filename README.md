# 20MCQ — AI-assisted question generator

A Flask web prototype for teachers who want topic-specific multiple-choice questions in a spreadsheet format.

## Features

- Select a school board, class, subject, chapter and difficulty.
- Request 20 questions with four answer options, an answer key and explanations.
- Parse complete question blocks and export them to an Excel workbook.
- Provide a browser-based form and a Docker configuration.

## How it works

```text
Web form -> Flask -> Gemini API -> Parse question blocks
         -> Validate option count and answer index -> Excel export
```

The parser keeps questions with four options and a valid answer index. This checks formatting, not whether the generated questions or answers are factually correct. Incomplete blocks may be skipped.

## Project status

This is an earlier generative AI prototype. Its original Gemini 1.5 Flash model is retired; the model/API integration needs migration to an available model before live generation can work. See the [Gemini model documentation](https://ai.google.dev/gemini-api/docs/models). No current live deployment is claimed.

## Local setup (after updating the Gemini integration)

Python 3.12 is specified by the project.

```bash
git clone https://github.com/h-akhil/20mcq.git
cd 20mcq
python -m venv .venv
```

Activate the environment and install the dependencies:

```bash
pip install -r requirements.txt
```

Set these environment variables locally; never commit their values:

| Variable | Purpose |
| --- | --- |
| `GOOGLE_AI_API_KEY` | Gemini API access |
| `FLASK_SECRET_KEY` | Flask session signing key |

```bash
flask --app app run
```

Open http://127.0.0.1:5000 in your browser. Live generation requires working model access and the migration noted above.

## Repository structure

| File | Purpose |
| --- | --- |
| `app.py` | Flask routes, generation, parsing and Excel export |
| `templates/index.html` | User interface |
| `requirements.txt` | Python dependencies |
| `Dockerfile` | Container configuration |

## Responsible use

Generated content should be reviewed by a teacher before use in lessons or assessments. This is not a verified question bank or a source of official board-exam questions.
