# AI-Driven SQL Agent (QueryMind)

A collaborative, modular **Flask** backend and AI data engineering platform that lets users upload tabular datasets, inspect schemas, query SQLite databases in natural language, and search uploaded documents via RAG.

---

## Architecture Overview

The application (`app.py`) uses Flask's **Blueprint** architecture with CORS enabled to combine four specialized modules developed collaboratively across team branches:

| Blueprint | URL Prefix | Module Path | Responsibility |
| :--- | :--- | :--- | :--- |
| `sql_bp` | `/sql` | `modules.sql_agent.agent` | Natural-language to SQL query generation & execution |
| `file_bp` | `/file` | `modules.file_to_db.uploader` | CSV/Excel ingestion, column sanitization & SQLite persistence |
| `rag_bp` | `/rag` | `modules.rag_system.rag` | Document indexing & retrieval-augmented Q&A (FAISS + Gemini) |
| `schema_bp` | `/schema` | `modules.schema_insights.schema_agent` | Database schema inspection & analytical insights |

> **Branch Note:** On the `habiba/file-to-db` branch, `modules/file_to_db/` contains the file ingestion service, while the sibling modules (`sql_agent`, `rag_system`, `schema_insights`) and frontend templates live on their respective feature branches and are integrated on `main`.

---

## File-to-DB Ingestion Module (`modules/file_to_db/uploader.py`)

Developed by **Habiba** on `habiba/file-to-db`, this module transforms raw spreadsheet uploads into query-ready SQLite tables:

- **`POST /file/upload`**
  - Accepts `multipart/form-data` uploads (`file` field) for `.csv`, `.xlsx`, and `.xls` files.
  - Validates file extensions and sanitizes filenames with `werkzeug.utils.secure_filename` before storing in `uploads/`.
  - Parses files using **Pandas** (`pd.read_csv` / `pd.read_excel`).
  - **SQL Column Normalization (`clean_column_names`)**: Strips whitespace, lowercases headers, and converts spaces/special characters to underscores (e.g., `"Student Name"` -> `"student_name"`).
  - Derives a SQL-safe table name from the filename and writes the DataFrame into `database/data.db` (`if_exists='replace'`).
  - Returns JSON metadata containing `table_name`, normalized `columns`, `total_rows`, and a 5-row `preview`.
- **`GET /file/tables`**
  - Queries `sqlite_master` in `database/data.db` and returns a JSON list of all available tables.

---

## Tech Stack

- **Web Framework:** Python, Flask (`3.1.3`), Flask-CORS
- **Data Ingestion & Storage:** Pandas (`3.0.2`), SQLite (`sqlite3`)
- **AI / Orchestration / RAG (Full Platform):** Google Gemini (`google-genai`, `langchain-google-genai`), LangChain, LangGraph, FAISS (`faiss-cpu`), Plotly

---

## Local Setup

1. **Create and activate a virtual environment**:
   ```bash
   python -m venv .venv
   # Windows PowerShell
   .\.venv\Scripts\Activate.ps1
   # macOS/Linux
   source .venv/bin/activate
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the Flask server**:
   ```bash
   python app.py
   ```
   The API starts on `http://127.0.0.1:5000` (with `/file/upload` and `/file/tables` exposed by the `file_bp` blueprint).
