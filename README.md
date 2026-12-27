# TRACE

[![CI](https://github.com/SenpaiSumpie/Trace/actions/workflows/ci.yml/badge.svg)](https://github.com/SenpaiSumpie/Trace/actions/workflows/ci.yml)

**Ask a question about a codebase, or hand it a GitHub issue, and get back an answer or an
implementation plan whose code citations have been checked by the server, not just claimed by
the model.**

Language models are fluent about code they have not read. TRACE treats everything a model says
about a repository as a claim: a citation is kept only if those lines exist at the pinned
commit *and* were shown to the model during that run. If nothing survives the check,
you get "not enough evidence" instead of an answer.

| Ask a question | Plan from an issue |
|---|---|
| ![A question about API keys, with the answer above the cited source file and its line numbers](docs/images/question.png) | ![An implementation plan for issue 5, with one step opened to show the source lines it cites](docs/images/plan.png) |

<sub>Both screenshots show the default local setup, which uses a deterministic test model so
that it runs without API keys. It only points at matching passages. With Claude switched on,
the same screens show written answers and plans.</sub>

## An example

The sample repository in this project is a small task service with bugs planted in it.
In the recorded evaluation run, Claude was asked about its paging:

- **Finding:** the list skips `Page * PageSize` rows although pages start at 1, so page 1
  silently drops the first 20 tasks. The fix is `(Page - 1) * PageSize`.
- **Evidence:** six citations, all of them valid.
- **Cost:** three tool calls, 14 seconds, about $0.05.

Asked which region the service is deployed to, which the repository never says, it declined to
answer. (Both are summarized from the
[evaluation record](docs/eval/2026-11-23-fixture-baseline.md).)

## How it works

```mermaid
flowchart LR
    Web["Web app<br/>React + TypeScript"] --> API["API<br/>ASP.NET Core"]
    API -->|"queue a job"| DB[("PostgreSQL + pgvector<br/>snapshots, search, jobs, evidence")]
    Worker["Worker<br/>.NET"] -->|"claim with a lease"| DB
    GitHub["GitHub App<br/>read-only"] -->|"source and issues"| Worker
    Worker <-->|"two read-only tools"| Claude["Claude"]
    Worker -->|"text to embed"| Voyage["Voyage AI"]
    Worker --> Check{"Citation real<br/>and seen in this run?"}
    Check -->|"yes"| Keep["Stored as evidence"]
    Check -->|"no"| Drop["Discarded and recorded"]
```

1. **Index.** A repository is read at one commit, split into passages with exact line numbers,
   and stored as a snapshot that can never change afterwards.
2. **Investigate.** A background job lets the model search the code and read line ranges. It
   has those two tools and nothing else, with hard limits on turns, calls and tokens.
3. **Check.** The server verifies each citation and copies the excerpt from the snapshot, never
   from the model. A plan step, risk or edit to an existing file is
   removed unless every citation on it checks out.
4. **Show.** The reader sees the answer beside the source lines, what stayed unsettled, and
   every step the run took.

## Engineering decisions

| Problem | What I chose | Why |
|---|---|---|
| Source code and issues can contain instructions aimed at the model | Assume the model may be [fully controlled by what it reads](docs/adr/ADR-007-injection-and-untrusted-source-boundary.md), and limit what it can do in code | No security property depends on a prompt being obeyed. Tests use a scripted model that follows the injected instructions, and its attempts are refused |
| A citation is worthless if the content behind it can change | [Immutability enforced in the database](docs/adr/ADR-004-snapshot-immutability-and-citations.md) with triggers and composite foreign keys | A bug in application code cannot corrupt it. Tests attack the rules with raw SQL |
| Investigations are slow and workers die | [Durable jobs in PostgreSQL](docs/adr/ADR-005-durable-jobs-and-idempotency.md) with leases, fencing tokens and retries | Work survives a crash, and queueing shares a transaction with the data, without running a message broker |
| Exact names and paraphrased questions need different kinds of search | [Full-text and vector search, fused by rank](docs/adr/ADR-003-postgres-pgvector-hybrid-search.md), in one database | One store to run and keep consistent. Exact vector search is fast enough at the size of one repository |
| "It seems to work" is not a measurement | A [labeled evaluation set](docs/evaluation.md) run through the production pipeline, with held-out questions | Changes to prompts or search can be compared question by question |

All 21 decisions, with the options that were rejected, are in [docs/adr](docs/adr).

## Measured results

One run each with Claude (`claude-opus-5-5`) and Voyage (`voyage-code-3`) on the sample
repository, in November 2026.

| Questions (34) | Result |
|---|---|
| Citations that were valid | 130 of 130 |
| Labeled source locations found in the top 10 results | 31 of 31 |
| Unanswerable questions correctly declined | 6 of 7 |
| Median time and estimated cost per question | 10.9 seconds, $0.048 |

| Plans from issues (8) | Result |
|---|---|
| Rubric score, against a target of 80% | **73.2%, target missed** |
| Runs that failed because the model's reply was unusable | 2 of 8 |
| Average score of the six that completed | 97.6% |

**How far to trust these.** The sample repository is small (21 files, 27 passages), so finding
the right passage in the top 10 is close to guaranteed. A valid citation is real and was read;
that does not prove it supports the sentence. The person-rated part of the plan score was
rated by the AI agent that built the evaluation, not by an independent reviewer. Full records,
including every failure: [questions](docs/eval/2026-11-23-fixture-baseline.md) and
[plans](docs/eval/2026-11-24-fixture-plan-baseline.md).

## Run it locally

You need the .NET 10 SDK, Node.js 24 and Docker. No API keys are required.

```sh
cp .env.example .env
docker compose --env-file .env -f infra/docker-compose.yml up -d
dotnet run --project src/Trace.Api --launch-profile http
```

Then, in a second terminal:

```sh
cd apps/web
npm ci
npm run dev
```

Open http://localhost:5173 and ask something about the demo repository, which is indexed on
startup. The [development guide](docs/development.md) covers using Claude and Voyage, running
the tests and running the evaluation. To use your own repositories, follow the
[GitHub App setup](docs/github-app-setup.md).

**Tests:** more than 1,100 .NET tests (the integration tests use a real PostgreSQL), 138 web
component tests and 18 browser tests. CI runs all of them, plus a small evaluation check.

## Limits and what is next

- Plan generation is not reliable yet: the two failed runs above are not explained.
- Plans have only been made from the sample repository's invented issues, never from a real
  GitHub issue.
- There is no hosted version.

Next, in order: find and fix the plan failures, then publish a static demo that replays saved
Claude runs on the sample repository, then finish the everyday-use features such as progress
that survives a reload and deleting old work.

The [detailed status](docs/status.md) lists what each part has and has not been tried against.
The original specification is the [engineering handoff](docs/TRACE_ENGINEERING_HANDOFF.md).

## License

No license has been chosen yet, so all rights are reserved.
