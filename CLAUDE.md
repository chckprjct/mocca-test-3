# Mocca Test 3 — project rules (Hepherus coding)

This project is built round by round through Hepherus (see the workspace `CLAUDE.md` one folder up).

- **Hepherus project:** Mocca Test 3 (id 8ad28479-16da-41d1-b70a-16e0814b2005)
- **GitHub repository:** `chckprjct/mocca-test-3` (private) · default branch `main`
- **Project log:** `PROJECT_LOG.md` in this folder (kept on this computer only; not committed). Read it before
  every round and append one entry per round.

## Rules
- Work only on the job's own branch (`hepherus/job-…`); never commit or push to `main`. Branch protection on
  GitHub rejects it anyway.
- Run only the commands an instruction's `commands` field lists, one plain command per call.
- Never read, print or commit a secret. Setting NAMES live in `.env.example`; values never enter the repository.
- The Hepherus check (`.github/workflows/hepherus-checks.yml`) is checksum-verified: never edit it by hand.
- Use the Hepherus skills in the workspace's `.claude/skills/` (round, styling, modules, security, testing, git,
  providers, look).
