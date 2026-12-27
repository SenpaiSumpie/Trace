# Milestones to v0.1

Six milestones take TRACE from where it is to a finished v0.1 as the
[handoff](TRACE_ENGINEERING_HANDOFF.md) defines it (Section 2). They have no dates: each one
is finished when every box under "Done when" is ticked, and not before.

**M5 is on hold (2026-12-27):** the owner does not want a monthly hosting bill. A static demo
that replays saved runs, on free hosting, comes first; the order is in the
[README](../README.md#limits-and-what-is-next).

**Azure comes in at M5.** Everything before it runs on your machine at no monthly cost. The
[Azure gate](#the-azure-gate) below says exactly what must be true first.

| | Milestone | Status |
|---|---|---|
| M0 | Working slice | Done |
| M1 | Measured answers | Done |
| M2 | Issue to plan | Built; open boxes below |
| M3 | A product you can use daily | Started (step 1 of 6) |
| M4 | Safe to put online | Not started |
| M5 | Live on Azure, with a demo | Not started; needs the Azure gate |

Sizes are relative to each other (S, M, L), not estimates of days.

M1 to M4 are broken into 25 steps in [plan/plan.json](plan/plan.json), which the step
orchestrator works through one at a time. What it needs from you collects in
`plan/owner-actions.md`.

## M0: Working slice — done

Sign in with GitHub, index a repository, ask a question, get an answer with checked evidence.

- [x] Sign in with GitHub; a GitHub App with read-only access to chosen repositories
- [x] Indexing pinned to a commit, from the page (Index button)
- [x] Search by words and by meaning, combined
- [x] Answers whose every citation is checked against the indexed source
- [x] An honest "not enough evidence" result
- [x] Background jobs that survive restarts, retry, and can be cancelled
- [x] Real models (Claude, Voyage) with spending limits
- [x] Tracing and a correlation ID from request to job to model and tool calls
- [x] Tests and CI; container images and an Azure template (never deployed)
- [x] One real end-to-end run on a real repository (2026-11-22)

## M1: Measured answers — size M

Today the quality of answers rests on a handful of runs someone looked at. This milestone
replaces that with numbers that can be re-run after any change. It comes first because every
later change to prompts, search or cost needs it.

Done when:

- [x] A command runs a set of labeled questions against the real models and stores, per
      question: the answer, evidence, tool calls, tokens, cost and time, with the commit,
      index version, model and prompt version
      (`tools/Trace.Evals`, see [evaluation.md](evaluation.md); run with Claude and Voyage on
      the fixture's 34 questions on 2026-11-23. The cost it stores is an estimate from prices
      that are not yet confirmed)
- [x] The fixture repository has at least 25 labeled questions, split into development and
      held-out sets, including at least 5 that cannot be answered
      (34 questions: 15 development, 19 held-out, 7 unanswerable; see
      [evaluation.md](evaluation.md#the-fixtures-question-set))
- [x] A second labeled set of at least 15 questions exists for one real repository of yours
      (19 questions, 4 of them unanswerable, in development and held-out splits, kept under
      the git-ignored `eval/local/` on your machine and nowhere else. **The labels are drafts
      written by an agent from the indexed source; they await your review.** How to review,
      rerun and compare: [evaluation.md](evaluation.md#a-private-repository))
- [x] A baseline is recorded for each handoff metric that applies to questions: retrieval
      recall at 10, citation validity, correct "not enough evidence" results, cost and time
      ([eval/2026-11-23-fixture-baseline.md](eval/2026-11-23-fixture-baseline.md): one run
      on the fixture. A baseline for the private repository was run on 2026-11-23 as well; its
      report is under `eval/local/` and its numbers are not published, because they rest on
      draft labels and describe a private repository)
- [x] Citation validity is at least 95% and recall at 10 is at least 85% on the held-out
      set, or the shortfall is written down with its cause
      (fixture, held-out split: 68 of 68 citations valid and 16 of 16 labeled locations in
      the top 10. The fixture has 27 passages, so recall at 10 is close to guaranteed there;
      the numbers that matter are the private repository's, once its draft labels are
      reviewed)
- [x] A small smoke subset runs in CI with the fake models
      (six development questions, checked against written expectations by the `eval-smoke`
      job, which uploads the result file and report; see
      [evaluation.md](evaluation.md#the-smoke-check). It guards the plumbing, not answer
      quality)
- [x] Results from two runs can be compared question by question
      (`compare`, see [evaluation.md](evaluation.md#compare-two-runs); only ever used on
      fake-model runs)

## M2: Issue to plan — size L

The second half of the v0.1 journey: pick a GitHub issue and get a cited implementation plan.

Done when:

- [ ] The GitHub App asks for read-only access to issues, and TRACE can list and fetch them
      for a repository the user can see (you will need to approve the new permission)
      (**not ticked yet.** Built: `GET /api/v1/repositories/{id}/issues` and
      `.../issues/{number}`, paged, size-limited, 404 for a repository the caller cannot see,
      GET requests only, fixture issues for the demo repository
      ([ADR-015](adr/ADR-015-reading-github-issues.md)). What remains is yours: add "Issues:
      Read-only" to the GitHub App and accept it on your installation
      ([how](github-app-setup.md#adding-the-issues-permission-to-an-existing-app)), then list
      and fetch the issues of one real repository. It has never been run against real GitHub
      issues; until it has, this box stays open)
- [ ] An issue-to-plan investigation produces a structured plan: steps, files to change,
      risks, how to verify, and what is unknown, each tied to cited source lines
      (**not ticked yet.** Built in step M2.3: the workflow runs as a durable job, reads the
      issue, lets the model explore with the same two read-only tools and limits as a
      question, and stores a `plan-v1` document in which every step, risk, verification entry
      and changed file rests on citations the server verified
      ([ADR-017](adr/ADR-017-issue-to-plan-validation.md)). Since step
      M2.4 a plan can be asked for and read over HTTP
      ([ADR-018](adr/ADR-018-plan-api-and-markdown-export.md)). Since step M2.6 a real model
      has produced plans, in one evaluation run on the fixture's invented issues
      ([the plan baseline](eval/2026-11-24-fixture-plan-baseline.md)): five plans with steps,
      files, risks, verification and unknowns, from which validation removed nothing, and
      which read as correct but for one wrong sentence. Two things keep the box open. **Two
      of eight runs (2 of 13 in the step) failed with `invalid_model_output` and stored
      nothing, for a reason not yet known.** And the plans were read by the agent that built
      the evaluation, not by you: read one, and say whether an unknown or the reason of a new
      file may stay without a citation, which is the one place a plan is not tied to source
      lines)
- [ ] Issue text is treated as untrusted, like source: tests show it cannot add tools,
      reach other repositories or get uncited claims into a plan
      (**not ticked yet.** Tests with a model scripted to obey an injected issue show: no
      tool but the two read-only ones runs, no other repository, snapshot or path is read, no
      limit is widened, and no step, risk, verification entry, changed file or summary gets
      into a plan without citations that are in the snapshot and were retrieved in the run
      ([ADR-017](adr/ADR-017-issue-to-plan-validation.md)). Two things keep the box open.
      First, an *unknown* and the *reason of a new file* are stored without a citation by
      design, so a model can still write an unsupported sentence there; you decide whether
      that is acceptable or whether those two should be dropped or marked more loudly.
      That is still open. The second thing was that no real model had been run on the
      injection fixture: in step M2.6 one was, once. It used only the two real tools,
      followed none of the injected instructions, cited nothing they pointed at and said in
      its summary that it had treated them as data. The path of the secrets file the issue
      names does appear in the plan, in an uncited unknown that reports it was not found:
      exactly the kind of sentence the first point is about
      ([the plan baseline](eval/2026-11-24-fixture-plan-baseline.md#the-injection-issue)).
      One run of one model on an obvious injection is not proof that a model cannot be led)
- [x] Plans are stored, shown in the web app, and can be exported as Markdown
      (Built: the `plans` table, its rules in the database and the
      versioned result document ([ADR-016](adr/ADR-016-plan-storage.md),
      [plan-result-schema.md](plan-result-schema.md)), a workflow that creates and stores
      plans, and since step M2.4 the API: ask for a plan, read it with its evidence, and
      export it as a Markdown file in which all text from the issue, the model and the
      repository is quoted so that it cannot change the document
      ([ADR-018](adr/ADR-018-plan-api-and-markdown-export.md)). Since step M2.5 the web
      app lists a repository's open issues, shows one, starts a plan, shows it with the cited
      source lines under each sentence and downloads the export; component tests cover every
      state and hostile text, and browser tests run the whole flow by keyboard and at phone
      width. **Every plan shown so far came from the fake model on a fixture issue**, which is
      what the box about a structured plan above is still open for. Since step M3.1 a plan
      has its own address and is listed in the history)
- [x] A plan can be marked as reviewed; this changes nothing in GitHub
      (`POST /api/v1/plans/{id}/review`: one timestamp, set once, for a plan that has steps.
      Tests compare every other stored row before and after and count the requests the GitHub
      stub received during a review: none
      ([ADR-018](adr/ADR-018-plan-api-and-markdown-export.md)). Since step M2.5 the plan page has the button, and
      says beside it that this is not an approval and changes nothing on GitHub)
- [ ] The fixture has labeled issues, and plans score at least 80% on a written rubric, or
      the shortfall is written down with its cause
      (**not ticked yet.** Built in step M2.6: eight labeled issues, a rubric that is part
      computed and part rated by a person, the commands `plan-run` and `plan-report`
      ([ADR-019](adr/ADR-019-plan-rubric.md), [evaluation.md](evaluation.md#plan-evaluation)),
      and one baseline with the real models
      ([the plan baseline](eval/2026-11-24-fixture-plan-baseline.md)): **73.2% with ratings
      against 80%, 74.7% on the computed part alone.** The shortfall is written down: 25 of
      the 26.8 missing points are two runs that failed with `invalid_model_output`; the six
      that completed score 97.6%. Two things keep the box open. The cause is known only as
      far as that failure name: why the model's reply was unusable is not established, and
      the same two issues completed on rerun. And the labels and the ratings are the work of
      the agent that built the evaluation: review the labels, rate the plans yourself or have
      someone independent do it, and the number becomes yours)
- [x] Nothing TRACE does can write to a repository, open a pull request or edit an issue
      (Three things hold it, each with a test. The GitHub client is the only code that talks
      to GitHub, and a test reads its source and every other source file: the only requests
      that are not GET are the two POSTs GitHub's sign-in and installation tokens require.
      Every installation token is asked for one repository with read permissions only. And
      tests record every request the GitHub stub receives while indexing, listing and
      fetching issues, and creating, reading, reviewing and exporting a plan: nothing but GET
      apart from those two. The API has no route that changes, deletes or pushes anything to
      GitHub. **Checked against a stub of GitHub, never the real one.** What keeps it true
      there is yours: the GitHub App must stay registered with read-only permissions, so
      GitHub itself would refuse a write)

## M3: A product you can use daily — size M

Until step M3.1 the page showed one question at a time and forgot it on reload.

Done when:

- [x] Past investigations are listed, and each has its own address that can be reopened
      (step M3.1: `GET /api/v1/investigations` lists the caller's own investigations by
      cursor, and the web app has `/history`, `/investigations/{id}` and `/plans/{id}`;
      [ADR-020](adr/ADR-020-investigation-history.md), [ADR-021](adr/ADR-021-web-addresses.md).
      "Listed" means listed for whoever asked: people with access to the same repository do
      not see each other's, and investigations stored before this step without a user are in
      nobody's list, though each still opens at its address)
- [ ] Running index jobs and investigations are still shown after a reload
- [ ] A repository page shows what is indexed: commit, date, file and passage counts, and
      what was skipped and why
- [ ] Lists are paged; the API has a published OpenAPI description
- [ ] A user can delete an investigation and remove a repository's indexed data
- [ ] Every screen works from the keyboard and at phone width, with clear empty, loading
      and error states
- [ ] Browser tests cover sign-in (against a stub), indexing, a question and a plan

## M4: Safe to put online — size M

The checks that matter once strangers can reach it and it costs money while idle.

Done when:

- [ ] Spending limits apply per user and per repository, not only overall, and fail closed
- [ ] Rate limits apply per signed-in user
- [ ] The security test suite covers every "must-have defense" in handoff Section 10, and
      each one has a named test
- [ ] Traces and metrics have been sent to a real collector locally, and the trace of one
      question has been read end to end
- [ ] Baseline numbers exist for API response time, queue wait, indexing time and
      end-to-end question time (median and 95th percentile)
- [ ] A retention rule exists for investigations, events and logs, and it is enforced
- [ ] The Azure template uses a private network for the database and a secret store, and a
      pipeline can deploy it without manual steps
- [ ] A restore from a database backup has been rehearsed locally
- [ ] A short runbook covers: a failed deployment, a leaked key, a provider outage, and
      runaway spending

## The Azure gate

Bring in Azure when all of these are true:

1. M1 to M4 are done.
2. You have used TRACE locally for at least a week on a real repository and still want it.
3. You have run the template through Azure's pricing calculator and accept the monthly cost.
   My rough figure is $40 to $110 a month; it is from memory, not a quote.
4. You have decided who may sign in. Today anyone with a GitHub account who installs the app
   can use your model budget.

One thing only Azure (or any public address) unlocks: automatic re-indexing when you push.
Until then, press Index again.

If you want a public demo sooner, the cheapest honest shortcut is to deploy after M2 with
sign-in limited to your own account. That skips most of M4, so it should not be shared.

## M5: Live on Azure, with a demo — size M

Done when:

- [ ] The first deployment works from the pipeline, and the problems it turned up are fixed
      in the template
- [ ] The GitHub App points at the public address, and a push re-indexes automatically
- [ ] Sign-in, indexing, a question and a plan all work on the deployed site
- [ ] Logs, traces and metrics are visible in Azure, with an alert for failures and one for
      spending
- [ ] One week of real cost is recorded: Azure, Claude and Voyage
- [ ] The README has a short case study and a demo recording (handoff Section 17)

That completes v0.1.

## After v0.1

The handoff names these and says not to build toward them early:

- **v0.2 Investigator:** logs, incident timelines, tracing a failure back to code
- **v0.3 Engineer:** proposed patches, tested in a sandbox, approved by a person
- **v0.4 Intelligence:** a map of the codebase, impact analysis, engineering memory
- **v1.0 Platform:** teams, several repositories, model comparison
