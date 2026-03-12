# CLAUDE.md — Financial Advisor

This file provides guidance for AI assistants (Claude and others) working in this repository.
Read it fully before making any changes.

---

## Project Overview

**Financial Advisor** is an AI-powered personal finance application that helps users:
- Track income, expenses, and net worth
- Set and monitor savings/investment goals
- Receive personalized financial recommendations
- Visualize spending patterns and forecasts

The project is owned by **IntroML2026** and lives at `IntroML2026/Financial_Advisor`.

---

## Repository Status

> **Note:** This repository was initialized on 2026-03-12. It is in early setup.
> As the codebase grows, update this file to reflect the actual structure,
> dependencies, and conventions that are adopted.

---

## Expected Project Structure

```
Financial_Advisor/
├── CLAUDE.md               # This file
├── README.md               # User-facing documentation
├── .env.example            # Environment variable template (never commit .env)
├── pyproject.toml          # Python project config (or package.json for Node)
├── requirements.txt        # Python dependencies (if Python project)
│
├── src/                    # Application source code
│   ├── __init__.py
│   ├── main.py             # Entry point
│   ├── api/                # API routes / controllers
│   ├── models/             # Data models / ORM schemas
│   ├── services/           # Business logic (financial calculations, AI calls)
│   ├── utils/              # Shared utilities
│   └── config.py           # Configuration loading from env vars
│
├── tests/                  # Test suite
│   ├── unit/
│   ├── integration/
│   └── conftest.py
│
├── data/                   # Static reference data (tax brackets, benchmarks)
│   └── .gitkeep
│
└── docs/                   # Extended documentation
```

Adjust this section once the actual tech stack is committed.

---

## Development Workflow

### Branch Strategy

- **Main branch:** `main` — production-ready code only. Never push directly.
- **Feature branches:** `feature/<short-description>`
- **Fix branches:** `fix/<short-description>`
- **AI-generated branches:** `claude/<task-id>` (auto-created by Claude Code)

```bash
git checkout -b feature/budget-tracker
# ... make changes ...
git push -u origin feature/budget-tracker
# Open a pull request against main
```

### Commit Messages

Follow **Conventional Commits**:

```
<type>(<scope>): <short summary>

[optional body]
```

Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `perf`

Examples:
```
feat(goals): add compound interest projection endpoint
fix(auth): handle expired JWT tokens gracefully
test(services): add unit tests for expense categorization
```

### Pull Requests

- PRs must pass all CI checks before merge
- Include a description of **what** changed and **why**
- Link to relevant issues with `Closes #<issue-number>`
- Keep PRs focused — one logical change per PR

---

## Environment Setup

```bash
# 1. Clone the repo
git clone http://local_proxy@127.0.0.1:38195/git/IntroML2026/Financial_Advisor
cd Financial_Advisor

# 2. Copy and fill in environment variables
cp .env.example .env
# Edit .env with your credentials

# 3. Install dependencies (update command once stack is decided)
pip install -r requirements.txt   # Python
# OR
npm install                        # Node.js

# 4. Run tests
pytest                             # Python
# OR
npm test                           # Node.js

# 5. Start the development server
python src/main.py
# OR
npm run dev
```

---

## Environment Variables

Never commit secrets. All secrets must live in `.env` (git-ignored).

| Variable | Description | Required |
|---|---|---|
| `DATABASE_URL` | Connection string for the database | Yes |
| `SECRET_KEY` | App secret for session signing | Yes |
| `ANTHROPIC_API_KEY` | Anthropic Claude API key (for AI features) | Yes |
| `PLAID_CLIENT_ID` | Plaid API client ID (for bank connections) | Optional |
| `PLAID_SECRET` | Plaid API secret | Optional |
| `ENVIRONMENT` | `development`, `staging`, or `production` | Yes |

---

## Coding Conventions

### General

- **No magic numbers** — define constants with descriptive names
- **No hardcoded credentials** — always use environment variables
- **No commented-out dead code** — delete it; git history preserves it
- Prefer explicit over implicit; clarity over cleverness
- Keep functions small and single-purpose (≤40 lines as a guideline)

### Python (if applicable)

- Python 3.11+
- Type hints on all public functions and methods
- `black` for formatting, `ruff` for linting
- `pytest` for tests; aim for ≥80% coverage on `src/services/`
- Docstrings on all public classes and functions (Google style)

```python
def calculate_compound_interest(
    principal: float,
    annual_rate: float,
    years: int,
    compounds_per_year: int = 12,
) -> float:
    """Calculate compound interest.

    Args:
        principal: Initial investment amount in dollars.
        annual_rate: Annual interest rate as a decimal (e.g., 0.07 for 7%).
        years: Investment horizon in years.
        compounds_per_year: Number of compounding periods per year.

    Returns:
        Final value after compound growth.
    """
    return principal * (1 + annual_rate / compounds_per_year) ** (compounds_per_year * years)
```

### JavaScript / TypeScript (if applicable)

- TypeScript strict mode enabled
- ESLint + Prettier for formatting
- Jest for tests
- No `any` types — use proper interfaces
- Async/await over raw Promises

### Financial Calculations

- **Currency:** Use integer arithmetic in cents (avoid floating-point errors)
  ```python
  # Good: 1234 cents ($12.34)
  # Bad:  12.34 (float precision issues)
  ```
- **Dates:** Use ISO 8601 format (`YYYY-MM-DD`); avoid timezone-naive datetimes
- **Rates:** Store interest rates as decimals (0.07 = 7%)
- All monetary outputs must be rounded to 2 decimal places for display

---

## Security Guidelines

Financial applications have heightened security requirements:

1. **Authentication:** Use JWT with short expiry (≤1 hour) + refresh tokens
2. **Authorization:** Every endpoint must verify the user owns the requested resource
3. **Input validation:** Validate and sanitize all user inputs; reject unexpected fields
4. **SQL injection:** Always use parameterized queries / ORM — never string formatting
5. **PII handling:** Never log account numbers, SSNs, or passwords — even partially
6. **HTTPS only:** No HTTP in staging or production
7. **Rate limiting:** Apply to all public endpoints
8. **Dependencies:** Run `pip audit` / `npm audit` before merging dependency changes

---

## Testing Strategy

- **Unit tests** (`tests/unit/`): Pure logic — financial calculations, data transformations
- **Integration tests** (`tests/integration/`): Database queries, external API mocks
- **End-to-end tests** (future): Critical user flows (login → view dashboard → add expense)

Run the full suite before opening a PR:
```bash
pytest --cov=src --cov-report=term-missing
```

Tests must not make real network calls. Use `pytest-mock` or `responses` to mock external APIs.

---

## AI Features (Claude Integration)

If the project uses the Anthropic API for AI-powered advice:

- Use `claude-sonnet-4-6` or `claude-opus-4-6` as the default model
- Keep system prompts in versioned files under `src/prompts/`
- Never pass raw financial data to the model without scrubbing PII first
- Always set a `max_tokens` limit on API calls
- Log model responses at `DEBUG` level (not `INFO`) to avoid cluttering logs with AI output
- Handle `anthropic.APIError` gracefully with user-friendly messages

---

## Common Tasks for AI Assistants

### Adding a new feature

1. Read related existing code before writing anything new
2. Follow the file structure above; place logic in `src/services/`, routes in `src/api/`
3. Write tests in `tests/unit/` or `tests/integration/` as appropriate
4. Update this CLAUDE.md if new conventions are introduced

### Fixing a bug

1. Reproduce the bug with a failing test first
2. Fix the root cause — do not suppress errors or add workarounds
3. Ensure the test you wrote now passes
4. Check for similar bugs elsewhere in the codebase

### Reviewing code

- Check for hardcoded secrets or credentials
- Verify financial calculations use integer cent arithmetic
- Confirm every API route has authorization checks
- Ensure no user data is logged

### What NOT to do

- Do not push directly to `main`
- Do not commit `.env` or any file containing secrets
- Do not add unnecessary dependencies without discussion
- Do not use `eval()`, `exec()`, or dynamic SQL string building
- Do not silently swallow exceptions (`except: pass`)
- Do not add placeholder comments like `# TODO: implement later` without a linked issue

---

## Useful Commands

```bash
# Run linter
ruff check src/

# Format code
black src/ tests/

# Run tests with coverage
pytest --cov=src --cov-report=term-missing

# Check for security vulnerabilities in dependencies
pip audit

# Generate requirements.txt from current environment
pip freeze > requirements.txt
```

---

## Updating This File

This file should be updated whenever:
- New major dependencies are added
- A new environment variable is required
- Architectural decisions are made (new services, new data models)
- CI/CD pipelines are added or changed
- Coding conventions change

Include the date of the update in your commit message:
```
docs(claude): update CLAUDE.md with actual stack details
```
