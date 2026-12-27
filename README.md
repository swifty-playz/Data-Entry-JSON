# Data Entry JSON

A universal command-line Python utility for creating reusable JSON schema blueprints and building, querying, and managing structured JSON databases interactively—without hand-writing repetitive JSON syntax. Built using Python's standard library with zero external dependencies.

---

## Features
* **Schema Blueprint Builder:** Design custom field lists (`_schema.json`) interactively and reuse them across multiple database files.
* **Schema-Driven Database Creation:** Generate new JSON databases directly from an existing schema blueprint with automatic `schema_used` tracking and auto-incrementing entry `id` fields.
* **Empty Field Catch-Up:** **IN PROGRESS.** Dedicated workflow (`Go Through Empty Field Values`) to quickly locate and fill in missing or blank values across existing records.
* **Search, View & Edit:** Search entries, inspect entire database or schema files, delete records, or drop into a manual database editor when needed.
* **Clean Folder Organization:** Separates blueprints and data cleanly into `schemas/` and `databases/` directories.

---

## How It Works

### Home Screen
1. **Edit schema file** — Load an existing schema blueprint (`schemas/*.json`) to inspect or modify.
2. **Edit database file** — Open a JSON database (`databases/*.json`) with its linked schema automatically loaded.
3. **Create a brand new SCHEMA blueprint** — Build a new list of field keys from scratch.
4. **Create a brand new DATABASE file from a schema** — Initialize a new JSON dataset bound to a chosen schema.

### Main Action Menu
1. **Add New Entry** — Prompt for each field defined in the active schema and append a new object with an auto-generated `id`.
2. **Search Entries** — Filter and look up matching records in the active database.
3. **Delete an Entry** — Remove a specific entry from the database.
4. **View Entire Database** — Display all stored entries in the terminal.
5. **View Schema** — Inspect the fields of the currently active schema.
6. **Drop to Manual Database Editor** — Edit specific fields or records directly.
7. **Change Active File/Schema** — **IN PROGRESS.** Switch to a different schema or database file without restarting.
8. **Delete Schema** — **IN PROGRESS.** Remove an unused schema file.
9. **Delete Database** — **IN PROGRESS.** Remove a database file.
10. **Go Through Empty Field Values** — **IN PROGRESS.** Step through incomplete records and fill in blank fields.

---

## Example Structure

**Schema (`schemas/english_schema.json`):**
```json
[
  "word",
  "part_of_speech",
  "meaning",
  "example_sentence",
  "type"
]
```

**Database (`databases/english.json`):**
```json
{
  "schema_used": "english_schema.json",
  "entries": [
    {
      "word": "noun",
      "part_of_speech": "noun",
      "meaning": "A noun is a word that names a person, place, thing, or idea.",
      "example_sentence": "\"The word 'dog' is a noun.\"",
      "type": "vocabulary",
      "id": 1
    }
  ]
}
```

---

## Getting Started

### Prerequisites
* **Python 3.x** (Uses only built-in `json`, `os`, `subprocess` and `sys` modules—no `pip install` required)

### How to Run
1. Clone or download this repository.
2. Run the script:
   ```bash
   python data_entry.py
   ```
