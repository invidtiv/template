# Template

This template provides:
- A standard `.gitignore` for Android, Python, and React/Node.
- GitHub Actions CI workflow at `.github/workflows/ci.yml` with Android/Gradle, Python/pytest, and React/Node jobs.
- Change-tracking folders: `.todo`, `.plan`, `.changelog`.

Change tracking rule:
- Any change made to code must automatically create three files, one in each folder:
  - `.todo/todo_YYYYMMDD_HHMMSS.md`
  - `.plan/plan_YYYYMMDD_HHMMSS.md`
  - `.changelog/changelog_YYYYMMDD_HHMMSS.md`

## License
MIT License (see LICENSE).
