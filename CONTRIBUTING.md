# Contributing Guidelines

## External Contributions Policy

This repository is public strictly for transparency and showcase purposes. **External pull requests are closed by default.**

Only verified members and authorized maintainers of the **Coding & AI Club, NIT Mizoram** may submit changes. If you are not an authorized club contributor, please do not fork or submit pull requests to this repository.

---

## Authorized Club Contributor Setup

### 1. Prerequisites

- Python 3.12+
- `uv` (or `pip`)
- Node.js 18+ (for `htmlhint` template validation)

### 2. Local Environment Configuration

1. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
2. Populate the required environment variables in `.env` (obtain authorized development credentials from the club lead; **never commit `.env`**).

### 3. Install Dependencies & Run Locally

```bash
uv pip install -r requirements.txt
uv run python app.py
```

The application starts locally at `http://127.0.0.1:5000`.

### 4. Verification Before Opening a Pull Request

All pull requests must pass unit tests, linting, and HTML validation before review:

```bash
uv run python -m unittest discover -s tests -p "test_*.py"
uv run flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics
npx --yes htmlhint "templates/**/*.html" --config .htmlhintrc
```

### 5. Pull Request Workflow

1. Push changes to your authorized `development` branch.
2. Open a Pull Request targeting `main` using the PR template.
3. Wait for the `Run Test Suite & Linting` CI check to pass.
4. Only the official club maintainer account (`coding-ai-club-nitmz`) merges approved pull requests into `main`.
