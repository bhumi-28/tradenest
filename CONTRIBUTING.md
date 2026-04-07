# Contributing Guide

Thanks for your interest in contributing.

## Workflow

1. Fork the repository.
2. Create a feature branch from `main`.
3. Make focused changes with clear commit messages.
4. Run local checks before opening a PR.
5. Open a pull request with a short summary and screenshots (if UI changed).

## Local Setup

1. Install dependencies in each app:
   - `backend`
   - `frontend`
   - `dashboard`
2. Add `MONGO_URL` in `backend/.env`.
3. Start apps using `npm start` in each folder.

## Pull Request Checklist

- Code is readable and scoped to one change.
- No secrets are committed.
- README/docs updated if behavior changed.
- UI changes include before/after screenshots.

## Commit Message Style

Use a short prefix:

- `feat:` new feature
- `fix:` bug fix
- `docs:` docs-only change
- `refactor:` structural change without behavior change
- `chore:` tooling or maintenance
