# Intelligent Calculator — API (Backend)

A Python **FastAPI** service that powers the Intelligent Calculator: safe expression parsing, scientific functions, a natural-language "AI" endpoint, and session-based calculation history. It also exposes its calculator tools to AI assistants through **MCP (Model Context Protocol)**.

👉 The web interface lives in a separate repo: [intelligent-calculator-frontend](https://github.com/prince-orji/intelligent-calculator-frontend)

![API docs screenshot](docs/screenshot-api.png)

---

## What it does

| Feature | Endpoint | Example |
|---|---|---|
| Basic calculation | `POST /api/v1/calculate` | `{"expression": "2+3*4"}` → `14` |
| Scientific functions | `POST /api/v1/scientific` | `{"operation": "sqrt", "value": 144}` → `12` |
| Natural-language maths | `POST /api/v1/ai/calculate` | `{"prompt": "15% of 200"}` → `30` |
| Calculation history | `GET / DELETE /api/v1/history` | Per session, via the `X-Session-ID` header |
| Health and version | `GET /health/live`, `/health/ready`, `/api/v1/version` | Used by Kubernetes and CI/CD |

## Tech stack

- **Python 3.11+**, **FastAPI**, **Uvicorn**
- **Pydantic** for request validation
- **SQLAlchemy** with SQLite (local) or PostgreSQL (production)
- **FastMCP** to expose the calculator as tools for AI assistants
- **pytest** and **ruff** for testing and linting
- **Docker**, **Jenkins** and **Kubernetes** files for deployment

## Run it locally (macOS)

```bash
git clone https://github.com/prince-orji/intelligent-calculator-backend.git
cd intelligent-calculator-backend
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
uvicorn app.main:app --reload --port 8000
```

Then open **http://localhost:8000/docs** to try every endpoint in the browser.

Run the tests:

```bash
pytest -q
```

## What I changed

This project started as a class project and I am extending it:

- ✅ **Fixed a broken install.** `pip install -e ".[dev]"` failed because setuptools found two top-level folders (`app` and `k8s`). I added package discovery to `pyproject.toml` so only `app` is packaged.
- ✅ Added the pip `*.egg-info/` build folder to `.gitignore`.
- 🔜 **Planned:** replace the rule-based natural-language interpreter with a real LLM using tool-calling, so questions like *"What's a 15% tip on £84 split three ways?"* are answered by the model calling the calculator tools.
- 🔜 **Planned:** better handling of `%` in standard expressions (e.g. `15%200`).

## Important notes

- The natural-language endpoint is currently **offline and rule-based**, not a real AI model.
- Session history uses a simple header for teaching purposes. It is **not** authentication, so don't deploy this publicly without adding proper auth.

## Credits

Originally built as part of a [Blue Lambda University](https://github.com/Blue-Lambda-University) class project. Extended and maintained by **Rigwell J. Orji**.

Licensed under the MIT License. See [LICENSE](LICENSE).
