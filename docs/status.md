# Detailed status

What exists, what each part has and has not been tried against, and what is missing. The
[README](../README.md) is the short version. This page is the one to update when a step
changes what is built.

## What exists

- .NET solution with the modular-monolith project layout ([ADR-001](adr/ADR-001-modular-monolith-and-worker.md)).
- Domain model and PostgreSQL schema for repositories, index snapshots, source chunks,
  investigations, evidence and jobs, with snapshot immutability and citation integrity
  enforced in the database ([ADR-004](adr/ADR-004-snapshot-immutability-and-citations.md)).
- Indexer that reads an allowlisted local repository directory, splits files into line-exact
  chunks, embeds them and publishes an immutable snapshot. Re-indexing unchanged content is a no-op.
- A synthetic fixture repository (`tests/fixtures/sample-repo`, a small task service with
  deliberate defects) that is indexed on startup in Development.
- Hybrid retrieval inside PostgreSQL: full-text search plus exact vector search, fused by
  reciprocal rank ([ADR-003](adr/ADR-003-postgres-pgvector-hybrid-search.md)), exposed as two
  bounded read-only tools, `search_code` and `read_file_range`.
- Server-side citation validation: a claimed path and line range is accepted only if it
  resolves inside the pinned snapshot.
- Question investigations: a bounded tool loop in which the model may only use those two tools,
  citations become evidence only if they are real and were retrieved in the same run, and an
  ungrounded answer is replaced by an insufficient-evidence result. Every step is stored as an
  event ([ADR-006](adr/ADR-006-llm-provider-adapter-and-tool-contracts.md),
  [ADR-007](adr/ADR-007-injection-and-untrusted-source-boundary.md)).
- Model providers behind two small interfaces: Anthropic Claude for answers and Voyage AI for
  embeddings, plus deterministic fakes for tests and local use (refused in Production). The fakes
  are what runs by default locally: the chat fake only points at passages matching the question's
  words. Both real adapters have run
  against the live APIs, for the evaluation baselines below and on one small private repository.
- Sign in with GitHub and private repositories through a read-only GitHub App: access is taken
  from GitHub at sign-in, every endpoint applies one visibility rule, webhooks revoke access and
  delete data, and files that look like they contain credentials are never indexed
  ([ADR-002](adr/ADR-002-github-app-auth-and-authorization.md)). Tried against the real
  GitHub once, on one repository (2026-11-22, [M0](milestones.md#m0-working-slice--done)); the
  automated tests use a stub ([setup](github-app-setup.md)).
- Reading GitHub issues, read-only: list a repository's open issues and fetch one with its
  comments, for a repository the caller can see, with size limits whose every cut is flagged
  and pull requests left out. Issue text is fetched on demand and not stored, never reaches a
  log or a span, and reaches a model only in a plan run, as quoted data. The demo repository serves invented fixture
  issues from files ([ADR-015](adr/ADR-015-reading-github-issues.md)). **Never run against
  real GitHub issues: the GitHub App first needs a read-only Issues permission that only its
  owner can approve** ([how](github-app-setup.md#adding-the-issues-permission-to-an-existing-app)).
- Storage for implementation plans: a `plans` table tied to one
  issue-to-plan investigation, the issue it was made from (number, title and a hash of its
  text; the text itself is not stored), a versioned result document
  ([docs/plan-result-schema.md](plan-result-schema.md)) whose citations are stored
  evidence rows, and a reviewed timestamp. The database refuses a plan for the wrong
  investigation, a citation that is not evidence of the plan's own investigation, and any
  change to a finished plan other than marking it reviewed once
  ([ADR-016](adr/ADR-016-plan-storage.md)).
- Issue-to-plan investigations: a durable job reads the
  issue, shows it to the model as quoted data, lets the model explore with the same two
  read-only tools and limits as a question, and stores a plan made only of what the server
  could verify of the model's proposal. A step, risk, verification entry or changed file is
  removed unless every citation on it is in the snapshot and was retrieved in the run; a file
  must exist in the snapshot unless it is marked new; a proposal with no valid citation is
  stored as insufficient evidence, not as a plan; what was removed is counted and listed in
  the investigation's events ([ADR-017](adr/ADR-017-issue-to-plan-validation.md)).
  **A real model has made plans only in one evaluation run, on the fixture and its invented
  issues (2026-11-24): five good plans, one correct refusal, and two of eight runs that
  failed because the model's reply could not be used. No real GitHub issue has been read by a
  run, and the application itself has only ever made plans with the fake model**, whose plan is a
  list of passages matching the issue's title.
- Plans over HTTP ([ADR-018](adr/ADR-018-plan-api-and-markdown-export.md)):
  `POST /api/v1/repositories/{id}/issues/{number}/plans` queues a plan (202, then poll;
  idempotency key and rate limit as for a question), `GET /api/v1/plans/{id}` returns its
  state, the issue's number and title, the pinned commit, the model and prompt version, the
  plan with its evidence, and what validation removed; `?checkIssue=true` also says whether
  the issue has changed since. `POST /api/v1/plans/{id}/review` records that a person read the
  plan: one timestamp in TRACE, nothing anywhere else. `GET /api/v1/plans/{id}/export` returns
  the plan as a Markdown file in which every piece of text from the issue, the model or the
  repository is quoted in a code span or a fenced block, so it cannot add a heading, a link,
  HTML or a forged "Reviewed" line; items without evidence are marked as the model's
  unsupported statements. A plan of a repository the caller cannot see is a 404 on all four.
  **Tested with the fake model, scripted hostile models and a stub of GitHub only; no export
  has been pasted into the real GitHub.**
- Deployment artifacts: production images for web, API and worker, a compose file that runs the
  whole stack from them, and an Azure template (Container Apps + PostgreSQL). **Nothing has been
  deployed**; see [docs/deployment.md](deployment.md).
- Spending guards: a per-client rate limit on requests that start work, a token limit per
  investigation and a shared daily token budget, all failing closed.
- HTTP API under `/api/v1`: list repositories, queue an investigation (202, then poll), read an
  investigation and its events, queue a re-index, read and cancel jobs, list a repository's
  issues (paged by cursor) and fetch one, queue a plan for an issue, read it, mark it as
  reviewed and export it as Markdown, and list your own past investigations
  (`GET /api/v1/investigations`, paged by cursor, filterable by repository and type); plus
  `GET /health` and `GET /health/ready`.
  Anonymous callers see only the public demo repository; in production, asking questions,
  asking for a plan and marking one as reviewed need sign-in.
- Web UI: pick the indexed repository, ask a question, read the answer, the evidence as source
  listings with real line numbers, what was not settled, and every step the investigation took.
- Web UI, issue to plan: switch from the question form to "Plan from an issue", pick a
  repository, page through its open issues, read one as plain text (with notes where it was
  cut), start a plan, watch its steps, then read the plan: summary, ordered steps, files to
  change, risks, verification and unknowns, each with a control that shows the cited source
  lines, plus what validation removed, the pinned commit, model and prompt. A sentence the
  server verified nothing for is labelled "Not backed by evidence". The plan can be marked as
  reviewed (an acknowledgement inside TRACE), downloaded as the server's Markdown export, and
  checked for a changed issue. The plan is rendered from its data as ordinary text; nothing
  from an issue, the source or the model is ever treated as markup, Markdown or a link, and
  tests feed hostile strings into every such field. **Only ever shown fake-model plans of the
  fixture issues.**
- History and addresses ([ADR-020](adr/ADR-020-investigation-history.md),
  [ADR-021](adr/ADR-021-web-addresses.md)): every investigation has the address
  `/investigations/{id}` and every plan `/plans/{id}`. Asking a question or starting a plan
  moves the browser to that address, so a reload shows the same result, an unfinished run
  opened by its address shows progress until it finishes, and the address can be given to
  anyone who may see the repository. An address that names nothing, or something the reader
  may not see, shows one "Page not found" page that does not say which. `/history` lists
  **what you asked yourself**, newest first, with filters and "Load more": a signed-in user
  sees the investigations that user asked for, in repositories still visible to them;
  someone who is not signed in sees what was asked from the same browser (a random,
  `HttpOnly` visitor cookie whose hash is stored with the investigation) and nothing else.
  Sharing a repository does not share history, and investigations from before this existed
  that have no recorded user are in nobody's list, though still reachable by address. The web
  app uses a small router of its own on the History API; no dependency was added.
- Durable background jobs in PostgreSQL: investigations and indexing are queued and run by the
  worker with leases, retries with backoff, takeover when a worker dies, and cancellation
  ([ADR-005](adr/ADR-005-durable-jobs-and-idempotency.md)).
- OpenTelemetry traces and metrics, and a correlation ID that follows a question from the
  request through its job, model calls and tool calls
  ([ADR-008](adr/ADR-008-telemetry-and-correlation.md)). **Not yet sent to a real
  collector.**
- An evaluation runner (`tools/Trace.Evals`): one command puts a dataset of labeled questions
  through the same investigation pipeline the API uses and writes one result file per run with,
  per question, the outcome, answer, checked evidence, tool calls, tokens, estimated cost and
  time ([docs/evaluation.md](evaluation.md), [ADR-009](adr/ADR-009-evaluation-runner.md)).
  A `report` command computes the question metrics from a result file, overall and per split
  (retrieval recall at 10, citation validity, abstention precision and recall, cost and time),
  and a `compare` command lists what changed between two runs question by question,
  regressions first ([ADR-010](adr/ADR-010-evaluation-metrics.md)).
  The fixture has 34 labeled questions (15 development, 19 held-out), 7 of which the
  repository cannot answer ([ADR-011](adr/ADR-011-fixture-question-set.md)).
  CI runs six of the development questions with the fake models on every push and fails the
  build when a `check` command finds a written expectation unmet
  ([ADR-012](adr/ADR-012-evaluation-smoke-check.md)); that guards the plumbing, not
  answer quality.
  A baseline with the real models exists for the fixture
  ([docs/eval/2026-11-23-fixture-baseline.md](eval/2026-11-23-fixture-baseline.md)):
  on the held-out questions every citation was valid (68 of 68) and every labeled location
  was in the top 10 (16 of 16). **It is one run of 34 questions on a 27-passage fixture, so it
  shows the pipeline works with Claude and Voyage, not how good retrieval is on a real
  repository.**
  A repository indexed through the application can be measured too: `run --snapshot` evaluates
  a copy of its indexed snapshot without re-indexing it and without writing to the database it
  lives in ([ADR-014](adr/ADR-014-evaluating-an-indexed-snapshot.md)). One private
  repository has a draft set of 19 questions and one real-model baseline (2026-11-23); both
  are kept out of this repository, and **the labels are drafts its owner has not reviewed
  yet**.
- Plan evaluation ([ADR-019](adr/ADR-019-plan-rubric.md)): eight of the fixture's issues
  are labeled (four development, four held-out; two of them cannot be planned from the
  repository, one is a prompt-injection attempt) with the files a correct plan must touch,
  what it must say, the risks it must mention and what its verification must cover.
  `plan-run` has the production pipeline plan them and `plan-report` scores the result on
  four dimensions (completeness, correct files, safety, verification), each with a part that
  is computed and a part a person rates from a checklist; no keyword matching and no judge
  model stand in for the person. One baseline with the real models exists
  ([docs/eval/2026-11-24-fixture-plan-baseline.md](eval/2026-11-24-fixture-plan-baseline.md)):
  **73.2% against the handoff's 80% target (74.7% on the computed part alone). The target is
  missed because two of the eight runs failed with `invalid_model_output`, for a reason that
  is not yet known; the six that completed score 97.6%. The rated part was rated by the agent
  that built the evaluation, not by the owner or an independent reviewer.**
- Unit, integration and security tests, web component tests, and Playwright browser tests of
  the whole flow; CI runs all of them.

## What is missing

Not implemented: a cure or even a diagnosis for the plan runs that fail on a real model's
reply (2 of 13 so far), plans from real GitHub issues, running work shown again after a
reload anywhere but at its own address, deleting an investigation, a telemetry backend with
dashboards or alerts, a deployment pipeline. Retrieval has been measured on the 27-passage fixture and, with draft labels that
still need the owner's review, on one private repository whose numbers are not published here.
Assumptions and deferred decisions are tracked in [docs/open-questions.md](open-questions.md).
What is left before v0.1 is in [docs/milestones.md](milestones.md).
