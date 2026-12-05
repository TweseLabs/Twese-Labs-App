# Twese Labs — Burundi CHW hypertension programme

Community health workers (CHWs) screen adults for high blood pressure, refer people who need a
clinician, and follow them up. Clinics confirm diagnoses and prescribe. Built on the open-source
[Simple](https://www.simple.org) app and server.

**Status: not production ready.** Synthetic test data only. Screening rules await Burundi clinical
sign-off, Kirundi translations are pending, and nothing is deployed. See
[`docs/deployment-checklist.md`](docs/deployment-checklist.md).

## What's in this repository

| Folder | What it is | Start here |
|---|---|---|
| [`android/`](android/) | The CHW Android app (fork of Simple Android, Kotlin) | [`docs/implementation-plan.md`](docs/implementation-plan.md) |
| [`server/`](server/) | The Burundi server (fork of simple-server, Ruby on Rails + PostgreSQL) | [`server/BURUNDI.md`](server/BURUNDI.md) |
| [`docs/`](docs/) | Project docs: feature status, data model, API contract, clinical rules to approve, deployment checklist | [`docs/implementation-plan.md`](docs/implementation-plan.md) |

The app and server talk through the Burundi CHW sync API, described in [`docs/api-contract.md`](docs/api-contract.md).
Upstream Simple's own README and docs are kept inside `android/` and `server/`.

## Build and test

App (JDK 17 and the Android SDK, platform 37):
```bash
cd android
echo "sdk.dir=$ANDROID_HOME" > local.properties
./gradlew :app:assembleQaDebug :app:testQaDebugUnitTest
```

Server (Ruby 2.7.8, PostgreSQL, Redis): see [`server/BURUNDI.md`](server/BURUNDI.md), which also
explains the live test where the app syncs referrals with a running server.

## History

Each folder keeps its history. In both, the first commit is the unmodified upstream Simple import, so
the commits after it show exactly what the Burundi work changed.

## Licence

This repository is licensed under GPL v3 ([`LICENSE`](LICENSE)). It includes code from Simple
Android and simple-server, © Resolve to Save Lives, under the MIT licence:
[`android/LICENSE`](android/LICENSE) and [`server/LICENSE`](server/LICENSE).
