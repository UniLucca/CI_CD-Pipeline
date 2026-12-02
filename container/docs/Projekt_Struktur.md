.
├── app/
│   ├── __init__.py
│   ├── main.py            # FastAPI routes, /health, /version
│   ├── models.py          # Pydantic schemas (request/response validation)
│   └── repository.py      # Isolated CRUD logic & storage (easy to unit test)
├── tests/
│   ├── unit/              # Pure logic tests (no HTTP, no FastAPI)
│   ├── api/               # FastAPI TestClient route & schema tests
│   └── e2e/               # Full HTTP lifecycle tests against a running container
├── k8s/                   # Owned by Person C (Finn-Lukas)
├── .github/workflows/     # Owned by Person B (Muajed)
├── docs/
│   └── app-and-testing.md # Your detailed technical docs
├── Dockerfile
├── .dockerignore
├── pyproject.toml         # Ruff & pytest configuration
├── requirements.txt       # Runtime dependencies only (keeps image lean)
├── requirements-dev.txt   # Test & lint tools (pytest, httpx, ruff)
└── README.md              # Shared project overview + quickstart

**Subject to Change with contiued project progress**