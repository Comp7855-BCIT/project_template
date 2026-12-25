# COMP 7855 — Team Project Repository

**Term:** Winter 2027 (202710)
**Course:** COMP 7855 Software Systems

| Team / repo name | `7855-202710-team-<NN>` |
|---|---|
| **Product Owner (Sprint 1)** | |
| **Team members (3–5)** | 1. <br>2. <br>3. <br>4. <br>5. |

## Project Overview

_1–3 sentences: what your Distributed Power Monitoring System does and why._
See `docs/architecture.md` for the full architecture package.

**Core stack:** Python 3.15 · Flask · Firebase Auth + Firestore · Chart.js ·
pytest · Docker · GitHub Actions · Render (or equivalent PaaS).

## Quick Start (local development)

```bash
python3.15 -m venv .venv
source .venv/bin/activate          # Windows: .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt

cp .env.example .env               # edit values locally
# put your Firebase service account JSON next to the app (default:
# serviceAccountKey.json) — never commit it

python app.py
```

Run tests (once added from Lab 9 onward):

```bash
pytest tests -v
pytest tests/ --cov=utils --cov=blueprints --cov=decorators
```

## Repository Structure

```text
.
├── app.py                  # Flask app / blueprint registration
├── requirements.txt
├── .env.example            # required env vars with placeholders
├── docs/
│   ├── architecture.md     # Sprint 1 architecture package
│   ├── feature.md          # Sprint 2 feature description
│   ├── sprint3_design.md   # Sprint 3 architecture/UI/security spec
│   └── deployment_notes.md # only if deployment issues occur
├── tests/                  # pytest suite (mocked Firestore)
├── .github/
│   ├── pull_request_template.md
│   └── ISSUE_TEMPLATE/task.md
└── README.md
```

## Sprint Map (2027)

| Sprint | Focus | Key due weeks |
|---:|---|---|
| 1 | Sprint 1 Plan + architecture package; walking skeleton | Week 4 deliverables; demo Week 6 |
| 2 | End-to-end feature + Firestore | Plan/feature Week 7; demo Week 9 |
| 3 | Blueprints, secured endpoints, Chart.js dashboard, pytest suite | Plan/spec Week 10; demo Week 13 |
| 4 | Docker, logging, CI, deployment, README/handoff | Plan Week 13; deliverables Week 14; final demo Week 15 |

Full instructions: course Project Handbook, sprint briefs, and templates
provided by the instructor.

## Team Workflow

- Track work on your Trello board (or GitHub Project): Backlog → Sprint →
  In Progress → Done. Every task is **SMART**, estimated, and assigned.
- Work on branches; open a **pull request** using the PR template; at least
  one teammate reviews before merging to `main`.
- Tag submissions, e.g. `git tag sprint-1 && git push --tags`, and submit the
  repository URL + commit SHA/tag through the course dropbox.
- Update `README.md` and `docs/` as the system changes.

## Security Rules

- **Never commit** `.env`, `serviceAccountKey*.json`, API keys, or any
  credentials. Keep `.env.example` as placeholder-only.
- Rotate any credential accidentally committed/pushed.
- Tests in CI must mock Firebase/Firestore (no real database calls).

## Handoff Checklist (end of Sprint 4)

- [ ] `README.md` covers project overview, architecture, ≤5-step Docker setup,
      test command, and API table
- [ ] `Dockerfile`, `docker-compose.yml`, `.env.example` complete
- [ ] Structured logging on startup/auth/errors
- [ ] `.github/workflows/ci.yml` green on `main`
- [ ] Tests pass with mocked Firestore
- [ ] Public deployment URL (or `docs/deployment_notes.md`)
- [ ] Final project board up to date; backup demo video recorded
