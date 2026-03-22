# ChromaDB CLI-Anything Harness

## Overview

Complete CLI harness for ChromaDB vector database, built on the cli-anything methodology.
Connects to ChromaDB HTTP API v2 at `http://localhost:8000`.

## Architecture

```
agent-harness/
├── setup.py                          # Package setup with click, prompt-toolkit, requests
├── CHROMADB.md                       # This file
└── cli_anything/
    └── chromadb/
        ├── __init__.py
        ├── __main__.py               # python -m entry point
        ├── README.md                 # Usage docs
        ├── chromadb_cli.py           # Click CLI + REPL dispatcher
        ├── core/
        │   ├── collections.py        # list, create, delete, info
        │   ├── documents.py          # add, get, delete, count
        │   ├── query.py              # semantic search
        │   └── server.py             # heartbeat, version
        ├── utils/
        │   ├── chromadb_backend.py   # HTTP client for ChromaDB v2 API
        │   └── repl_skin.py          # Unified REPL skin
        ├── skills/
        │   └── SKILL.md
        └── tests/
            ├── __init__.py
            └── TEST.md
```

## API Endpoints Used

All under ChromaDB v2 API (`/api/v2/`):

| Endpoint | Method | Command |
|----------|--------|---------|
| `/api/v2/heartbeat` | GET | `server heartbeat` |
| `/api/v2/version` | GET | `server version` |
| `/api/v2/tenants/.../collections` | GET | `collection list` |
| `/api/v2/tenants/.../collections` | POST | `collection create` |
| `/api/v2/tenants/.../collections/{name}` | GET | `collection info` |
| `/api/v2/tenants/.../collections/{name}` | DELETE | `collection delete` |
| `/api/v2/tenants/.../collections/{id}/add` | POST | `document add` |
| `/api/v2/tenants/.../collections/{id}/get` | POST | `document get` |
| `/api/v2/tenants/.../collections/{id}/delete` | POST | `document delete` |
| `/api/v2/tenants/.../collections/{id}/count` | POST | `document count` |
| `/api/v2/tenants/.../collections/{id}/query` | POST | `query search` |

## Current Collections

- **hub_knowledge** -- Main knowledge base with 230+ indexed documents
- **team** -- Team information collection
