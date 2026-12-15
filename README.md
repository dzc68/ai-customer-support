# AI Customer Support

Automated email support agent for **Harbor & Pine**, a home and outdoor store. It polls a Gmail inbox, classifies incoming emails with a fast model, drafts replies with a capable model, and applies deterministic business rules before sending — escalating to a human when it should.

## How it works

```
Gmail inbox
  │
  ▼
Poller (polls every N seconds)
  │
  ▼
Guards (skip sent mail, auto-replies, bulk mail)
  │
  ▼
Classifier (Claude Haiku) ──► needs_human? ──► Escalate + acknowledge
  │
  ▼
Agent (Claude Sonnet) ──► writes reply using knowledge base tools
  │
  ▼
Rules engine (Python) ──► decides: send reply or escalate
  │
  ▼
Gmail (send reply, label thread)
  │
  ▼
Supabase (log event, update ticket)
```

### Key design choices

- **Models propose, Python decides.** The classifier and agent return structured output. Deterministic rules in [`app/ai/rules.py`](app/ai/rules.py) and [`app/ai/decide.py`](app/ai/decide.py) make the final call on whether to reply or escalate.
- **Knowledge base as tools.** The agent calls `get_section` and `list_sections` to retrieve product info from Supabase at inference time, so answers stay grounded.
- **Output validation.** A Pydantic AI output validator rejects empty replies and replies that mention AI or the knowledge base.
- **Escalation over bad answers.** If the knowledge base doesn't cover the question, the reply promises an action, or a business rule requires a human, the system escalates instead of guessing.

## Stack

| Layer | Technology |
|-------|-----------|
| AI | [Pydantic AI](https://ai.pydantic.dev/) + Anthropic (Claude) |
| Email | Gmail API (OAuth2, polling) |
| Database | Supabase (PostgreSQL) |
| API | FastAPI |
| Package manager | [uv](https://docs.astral.sh/uv/) |

## Setup

### Prerequisites

- Python 3.13+
- [uv](https://docs.astral.sh/uv/)
- A Supabase project
- A Google Cloud project with the Gmail API enabled
- An Anthropic API key

### 1. Install dependencies

```bash
uv sync
```

### 2. Configure environment variables

```bash
cp .env.example .env
```

Fill in your `.env`:

| Variable | Description |
|----------|-------------|
| `GOOGLE_CLIENT_ID` | Google OAuth client ID |
| `GOOGLE_CLIENT_SECRET` | Google OAuth client secret |
| `GOOGLE_REFRESH_TOKEN` | Gmail refresh token (see step 3) |
| `DATABASE_URL` | Supabase PostgreSQL connection string |
| `ANTHROPIC_API_KEY` | Anthropic API key |
| `CLASSIFIER_MODEL` | Model for triage (default: `anthropic:claude-haiku-5-5`) |
| `AGENT_MODEL` | Model for replies (default: `anthropic:claude-sonnet-5-5`) |
| `POLL_INTERVAL_SECONDS` | Seconds between inbox checks (default: `30`) |
| `DASHBOARD_USERNAME` | Dashboard login username |
| `DASHBOARD_PASSWORD` | Dashboard login password |

### 3. Get a Gmail refresh token

```bash
uv run python scripts/get_refresh_token.py
```

This opens a browser for OAuth consent and prints the credentials to add to your `.env`.

### 4. Set up the database

Apply the migration in your Supabase project:

```bash
supabase db push
```

### 5. Seed the knowledge base

```bash
uv run python scripts/seed_knowledge_base.py
```

### 6. Run the poller

```bash
uv run python -m app.poller
```

## Project structure

```
app/
  ai/
    agent.py        # Support agent — drafts replies using knowledge base tools
    classifier.py   # Triages emails by topic, decides if a human is needed
    decide.py       # Orchestrates classify → write → rules → decision
    rules.py        # Deterministic issue resolution (ship part, replace, escalate)
    schemas.py      # Pydantic models for classification, replies, and decisions
  config.py         # Settings from environment variables
  db.py             # Supabase/PostgreSQL queries
  gmail.py          # Gmail API wrapper (read, send, label)
  guards.py         # Filters out mail the bot should not answer
  main.py           # FastAPI app (health check)
  pipeline.py       # End-to-end message handling
  poller.py         # Polling loop
evals/
  golden_emails.py  # Test email fixtures
  run_evals.py      # Evaluation suite using pydantic-evals
knowledge_base/     # Markdown source files for product knowledge
scripts/            # Setup and utility scripts
supabase/           # Supabase config and migrations
```

## Evals

Run the evaluation suite against a set of golden emails:

```bash
uv run python -m evals.run_evals
```

This checks that the classifier picks the right section and the pipeline takes the right action (reply vs. escalate) for each test case.
