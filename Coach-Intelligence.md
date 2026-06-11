# Coach Intelligence

## Overview
The TrainAR coach is a voice-driven AI assistant that runs on the Flask backend and responds to
wake-word triggers from the Ray-Ban Meta glasses. It provides real-time exercise guidance,
progressive overload recommendations, and post-workout summaries.

## Architecture

### Provider Abstraction (`src/assistant/service.py`)
The coach uses OpenAI when `OPENAI_API_KEY` is set, and falls back to Groq (llama-3.3-70b-versatile)
when only `GROQ_API_KEY` is available. `build_openai_client()` handles provider selection;
`get_chat_model()` returns the right model name for whichever is active.

### Chat Route (`src/assistant/chat_route.py`)
Registered on `/api/chat` via `register_chat_route()`. Parses the user message into a structured
`AssistantAction`, retrieves relevant evidence from the library, builds a styled reply, and streams
it back with source citations.

### Evidence Library (`src/assistant/evidence.py`)
11 evidence sources covering hypertrophy, progressive overload, rest intervals, and RPE. Retrieval
is keyword-matched to the user's message and injected into the system prompt.

### Progressive Overload (`src/coach/progression.py`)
Analyzes recent workout history from Supabase and recommends weight/rep progressions using a
conservative 5% weekly increase model with deload detection.

### Post-Workout Summary (`src/coach/summary.py`)
Generates a structured summary after each session: volume by muscle group, PRs hit, and a
one-sentence recommendation for the next session.

### Audio Guidance (`src/glasses/audio/guidance.py`)
Exercise-specific coaching cues (bracing, tempo, depth) surfaced during active sets via the
glasses audio bridge.

## Export
Workout history is exportable to CSV via `src/export/csv/exporter.py`, registered on
`/api/export/csv`. Produces a flat file with date, exercise, set, reps, weight, and volume columns.

## Spreadsheet Ingestion
`.xlsx` and `.csv` training programs are parsed natively via `openpyxl`/`csv` in
`src/ingestion/parsers/document_extractors.py` — no Docling dependency required.