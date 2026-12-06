# Getting Started

## Requirements

Python 3.11+ and SQLite with FTS5 support.

```bash
git clone https://github.com/totalbrain/rellune.git
cd rellune
python -m venv .venv
source .venv/bin/activate
python -m pip install -e .
python -m unittest discover -s tests -v
```

## First local archive

```bash
rellune --database archive.sqlite3 import chatgpt export.json
rellune --database archive.sqlite3 search "keyword"
rellune --database archive.sqlite3 browse CONVERSATION_ID
rellune --database archive.sqlite3 export export.json
rellune --database archive.sqlite3 backup archive.backup.sqlite3
```

Never commit personal exports, tokens, or secrets.
