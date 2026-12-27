# Development guide

How to run, test and evaluate TRACE on your own machine. Every command is run from the
repository root unless it says otherwise.

## Prerequisites

- .NET SDK 10 (see `global.json`)
- Node.js 24
- Docker with Compose (also required to run the integration tests)

## Local setup

```sh
cp .env.example .env
docker compose --env-file .env -f infra/docker-compose.yml up -d

dotnet build
dotnet run --project src/Trace.Api --launch-profile http     # http://localhost:5120/health/ready
dotnet run --project src/Trace.Worker                        # optional locally, see below

cd apps/web
npm ci
npm run dev                                                  # http://localhost:5173
```

Open http://localhost:5173, type a question about the demo repository and press Ask.

In the Development environment the API applies pending migrations, seeds the public demo
repository (`trace-demo/sample-repo`) and indexes the fixture directory on startup, using the
fake embedding provider. Demo seeding and the fake models are refused in Production.

In Development the API also runs background jobs itself (`Jobs:ProcessInThisHost`), so the
worker is optional. To run them the production way, start the API with
`Jobs__ProcessInThisHost=false` and run the worker; any number of workers can share the queue.

Ask the fixture a question (bash, with `jq`):

```sh
repo=$(curl -s localhost:5120/api/v1/repositories | jq '.[0]')
curl -s localhost:5120/api/v1/investigations -H 'Content-Type: application/json' -d "$(jq -n \
  --argjson r "$repo" '{repositoryId: $r.id, snapshotId: $r.latestSnapshot.id, type: "question",
  question: "Which requests are let through without an API key?"}')" | jq
```

The response is `202` with a queued investigation; fetch `/api/v1/investigations/<investigationId>`
until its `state` is `completed`.

List the demo repository's issues and fetch one (they are invented, read from
`tests/fixtures/sample-repo.issues/`; no GitHub call is made):

```sh
id=$(curl -s localhost:5120/api/v1/repositories | jq -r '.[0].id')
curl -s "localhost:5120/api/v1/repositories/$id/issues?limit=3" | jq     # { items, nextCursor }
curl -s "localhost:5120/api/v1/repositories/$id/issues/3" | jq           # body, comments, truncation flags
```

The answer comes from the extractive fake model: it lists matching passages as evidence and
says so; it is not a model-written explanation.

The web dev server proxies `/api` and `/health` to the API (`TRACE_API_URL`, default
`http://localhost:5120`).

## Using the real models

Set these for the API and the worker (environment variables shown; never commit keys):

```sh
export Chat__Provider=anthropic        ANTHROPIC_API_KEY=...   # optional: Chat__Model, Chat__Effort
export Embeddings__Provider=voyage     VOYAGE_API_KEY=...
```

Snapshots record the embedding model they were built with, so after switching embedding
provider, index again (the Index again button, or `POST /api/v1/repositories/<id>/index-jobs`) before asking
questions. With real providers, indexed source text is sent to Voyage and retrieved passages to
Anthropic.

What it costs: on one small repository a question measured about $0.12-$0.14 with
`claude-opus-5-5` (two questions, one run each; see row 64 of
[docs/open-questions.md](open-questions.md)). Each result shows the tokens it used.

## Evaluation

Run the fixture's labeled questions through the investigation pipeline with the fake models
(needs the database from Local setup; costs nothing):

```sh
dotnet run --project tools/Trace.Evals -- run --dataset tests/fixtures/sample-repo.questions.json --source tests/fixtures/sample-repo
```

It indexes the fixture into a database of its own, which it drops afterwards (your development
data is not touched), and writes `eval/results/sample-repo-<time>-<run id>.json` (git-ignored).
Then compute its metrics, or compare two runs:

```sh
dotnet run --project tools/Trace.Evals -- report eval/results/<result file>.json
dotnet run --project tools/Trace.Evals -- compare eval/results/<baseline>.json eval/results/<candidate>.json
```

`report` prints retrieval recall at 10, citation validity, abstention precision and recall,
cost and time, for all questions and for each split. `compare` lists every question with what
changed, regressions first. Both also write Markdown and JSON next to the result file.

CI runs a fixed smoke subset of six questions the same way and fails the build if the result
does not meet the expectations in `tests/fixtures/sample-repo.smoke.json`. To do the same
locally (`check` exits 3 when an expectation is not met):

```sh
dotnet run --project tools/Trace.Evals -- run --dataset tests/fixtures/sample-repo.questions.json --source tests/fixtures/sample-repo --expectations tests/fixtures/sample-repo.smoke.json
dotnet run --project tools/Trace.Evals -- check eval/results/<result file>.json --expectations tests/fixtures/sample-repo.smoke.json
```

The dataset format, the result file, the definition of every metric and every option are in
[docs/evaluation.md](evaluation.md). With the fake models the numbers show that the
plumbing works, not that answers or retrieval are good: on the fixture's 34 questions, recall
at 10 is 30 of 31 labeled locations with the bag-of-words fake embeddings, and the fake chat
model answers all 7 questions that cannot be answered, because it does not read.

With the real models (one run, 2026-11-23): 31 of 31 labeled locations in the top 10, 130 of
130 citations valid, 6 of the 7 unanswerable questions declined, and an estimated $1.62 for
the 34 questions (median $0.048 and 10.9 seconds each). The prices behind that estimate are
not confirmed, and the answers were read by hand rather than scored. The full record and its
limits are in
[docs/eval/2026-11-23-fixture-baseline.md](eval/2026-11-23-fixture-baseline.md);
[docs/evaluation.md](evaluation.md#running-with-the-real-models) says how to run it
again, which costs money.

Plans are measured with two more commands:

```sh
dotnet run --project tools/Trace.Evals -- plan-run --labels tests/fixtures/sample-repo.plan-labels.json --issues tests/fixtures/sample-repo.issues --source tests/fixtures/sample-repo
dotnet run --project tools/Trace.Evals -- plan-report eval/results/<plan result file>.json [--ratings <ratings file>]
```

`plan-run` plans the fixture's eight labeled issues through the production pipeline (with the
fake model by default, which costs nothing). `plan-report` prints the rubric score twice:
from the computed checks alone, and with a person's ratings once a ratings file is given;
without one it says "needs a human" rather than guessing. It also writes a rating sheet and
an empty ratings file next to the result. With the real models (one run, 2026-11-24): 73.2%
with the agent's own ratings against a target of 80%, two of eight runs failed, an estimated
$0.76 for the eight plans. The record, its limits and the ratings are in
[docs/eval/2026-11-24-fixture-plan-baseline.md](eval/2026-11-24-fixture-plan-baseline.md);
the rubric is in [docs/evaluation.md](evaluation.md#plan-evaluation).

To measure a repository of your own that the application has indexed, without committing
anything about it:

```sh
dotnet run --project tools/Trace.Evals -- run --dataset eval/local/<name>/<name>.questions.json --snapshot <snapshot id>
```

The dataset, the result files and the reports stay under the git-ignored `eval/local/`.
[docs/evaluation.md](evaluation.md#a-private-repository) has the whole workflow: finding
the snapshot ID, writing the questions, running, comparing, and checking that nothing leaks
into a commit.

## Telemetry

Every response carries an `X-Correlation-ID` header (send your own, or one is generated). The
same value is on every log line of the request and of the job it queued, and the web app shows
it next to an error as "Reference".

Traces and metrics stay inside the process unless you name a collector:

```sh
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317   # for the API and the worker
```

Spans carry IDs, counts, durations and outcome names only: never questions, source text,
model output or keys.

## Database migrations

Migrations live in `src/Trace.Infrastructure/Persistence/Migrations`.

```sh
dotnet tool restore

# After changing the model:
dotnet ef migrations add <Name> --project src/Trace.Infrastructure --output-dir Persistence/Migrations

# Apply or roll back manually (bash syntax; the connection string is read from the environment):
export ConnectionStrings__Trace="Host=localhost;Port=54320;Database=trace;Username=trace;Password=<from .env>"
dotnet ef database update --project src/Trace.Infrastructure
dotnet ef database update <PreviousMigration> --project src/Trace.Infrastructure
```

## Checks

```sh
dotnet format --verify-no-changes
dotnet test            # integration tests start a disposable PostgreSQL container

cd apps/web
npm run lint
npm run build
npm test               # component tests (no servers needed)

# Browser tests. Need the database running; they start the API and the web app themselves.
npx playwright install chromium   # once
npm run test:e2e
```

## Layout

```text
apps/web/                  React + Vite + TypeScript
src/Trace.Api/             Endpoints, auth, request validation
src/Trace.Application/     Use cases, orchestration contracts
src/Trace.Domain/          Entities, domain rules
src/Trace.Infrastructure/  Database, GitHub, LLM adapters
src/Trace.Worker/          Background jobs
src/Trace.Contracts/       Shared API DTOs
tests/                     Unit, integration and security tests
tests/fixtures/sample-repo Synthetic repository that TRACE indexes (not built or run)
tests/fixtures/sample-repo.issues  Invented issues for it (not indexed)
tools/Trace.Evals/         Evaluation runner (command line; not deployed)
infra/                     Local Docker Compose
docs/                      Handoff, ADRs, evaluation, open questions
```
