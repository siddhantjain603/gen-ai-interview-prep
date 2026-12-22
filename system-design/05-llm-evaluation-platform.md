# Design an LLM evaluation platform

## Why they ask
Tests whether you understand evaluation as infrastructure: datasets, runners, judges, statistics, gating and history.

## Clarifying questions to ask first
- Who uses it (one team or many) and for what (RAG, agents, extraction)?
- How often are evals run (on every change, nightly, on demand)?
- Do you need human labelling workflows?
- Which judges and models are allowed, and what budget?
- Where do results need to be visible (CI, dashboards)?

## Requirements
- Versioned datasets with dev and test splits
- Run a system version against a dataset reproducibly
- Metrics with confidence intervals
- Judge and human scoring
- CI gating and result history

## Estimates (say them aloud)
- Example (made-up): 5 apps, 500 cases each, and each case needs 2 judge calls, so one full run is 1,000 judge calls per app. At 20 runs a day across the platform that is 20,000 judge calls a day.
- Storage is small: 500 cases x tens of KB of traces per run is tens of MB; keep every run for comparison.

## Architecture
1. Dataset registry: cases with inputs, expected evidence or answers, tags (category, difficulty, hard negative, unanswerable), split, version.
2. Runner: executes the system under test for each case with pinned model and prompt versions, with concurrency limits, retries and rate-limit awareness, and records the full trace.
3. Scorers: code-based checks first (exact match, schema, abstention), then LLM judges from a different provider with clear rubrics, and a human review queue for samples and disagreements.
4. Statistics: seeded bootstrap intervals, comparisons between runs, per-category breakdowns.
5. Gate and history: compare against a baseline with thresholds, post results to CI, store every run with versions, and render dashboards.
6. Feedback loop: import production failures into the dataset.

```
Dataset registry (versioned) -> Runner (system under test, pinned versions)
   -> Traces -> Scorers (code, LLM judge, human queue) -> Stats (bootstrap, per-category)
   -> Baseline compare + gate (CI) -> Results store -> Dashboards
Production traces -> sample -> label -> dataset
```

## Key decisions and trade-offs
- Code-based scoring wherever possible; use judges only for open-ended judgements.
- Judge from a different provider, and measure judge agreement with humans.
- Test split is run once per release; tuning happens on dev only.
- Run long evals as scheduled or on-demand jobs, not on every commit; keep a cheap smoke set for each commit.

## Failure modes
- Rate limits and timeouts during long runs: concurrency control, resumable runs, and marking unknown rather than counting failures as wrong answers.
- Judge drift when the judge model changes: pin the version and keep a calibration set.
- Flaky results from sampling: temperature zero, repeated runs for noisy metrics, and intervals.
- Overfitting to the dataset: refresh it with production cases and keep a hidden test split.

## Evaluation and monitoring
- Platform health: run success rate, time per run, judge cost; quality trends per app and per category over time.

## Cost levers
- Cache unchanged system outputs between runs, use smaller judges for easy rubrics, sample instead of running everything for every change.

## Follow-up questions and how to answer

**How do you know the judge is trustworthy?**
Compare with human labels on a sample, report agreement, review disagreements and pin the judge version.

**How do you compare two runs fairly?**
Same dataset version and split, paired comparison by case, intervals on the difference, and a note when intervals overlap.

**What do you do with a flaky metric?**
Reduce randomness, repeat runs, widen the interval and avoid claiming small differences.

## Hinglish me samjho
- Dataset, runner, scorers, stats, gate: 5 blocks.
- Code score pehle, judge baad me, aur judge alag provider ka.
- Test split ek baar, dev pe tune.
- Unknown results ko galat mat ginna.

## From my projects (be honest)
P2 and P3 have this in small form: dev/test splits, seeded bootstrap intervals, a different-provider judge, GitHub Actions runs and published results. They are scripts, not a platform.

## My own notes
- 

---
[Previous](04-agent-with-human-approval.md)
