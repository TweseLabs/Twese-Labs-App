# Upstream Simple workflows (not active)

These are Simple Android's GitHub Actions workflows, moved out of `.github/workflows/` so GitHub
does not run them here. They build and deploy with Simple's own secrets and services, and
`auto_request_review.yml` requests reviews from Simple's team (`.github/reviewers.yml`).

To use CI in this repository, write a new workflow in `.github/workflows/` (for example running
`./gradlew :app:assembleQaDebug :app:testQaDebugUnitTest`), using these files as reference.
