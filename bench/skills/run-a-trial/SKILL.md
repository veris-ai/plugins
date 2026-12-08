---
name: run-a-trial
description: Use when turning a failed call, transcript or policy into a Veris Bench task, when running bench tasks under different callers, speech rates or background noise, or when fetching a trial's results, grader reasoning, call recordings or transcripts through the Veris Bench API.
argument-hint: "[bench id]"
---

# Run a trial on Veris Bench

Write a task from a real failure, run it against candidates under the
conditions you choose, and bring back the grades, recordings and transcripts.
Everything goes through the API; the calls are in `reference/api.md`. Read it
before step 1.

**A task is only as good as its fit to the bench.** The bench's world holds
specific accounts, people and rules. A task that names a customer, account or
company the world doesn't have runs, but the agent can't find them and the
grade means nothing. Build every new task from the closest existing task.

## Inputs

| Input | Where it comes from |
| --- | --- |
| `VERIS_API_KEY` | Environment variable, starts with `vbk_`. Only a person can issue one: console, **Overview**, **API keys**, **Issue**. Never print it or write it to a file. |
| `BENCH_API` | Default `https://bench.api.veris.ai/v1`. Use another only when the user gives one. |
| `BENCH_ID` | The skill's argument, or ask. |
| The failure | A call transcript, a QA note, a policy passage, or the user's description. |
| Candidates | Which candidates to run. Ask, or list them and let the user choose. |
| Conditions | Which callers, speech rates and background noise to compare. Default: one normal caller on a clean line. |

## Steps

1. **Check access.** `access` must be `write` (`reference/api.md`, "Access").
2. **Read the bench.** List its exam tasks, personas, candidates and world,
   and its noise pool (`reference/api.md`, "Read the bench"). Pass
   `limit=200`: lists return 50 by default.
3. **Pick the closest existing task.** Same kind of situation as the failure:
   the same caller role (the customer, a family member, a third party), the
   same kind of account or request. Read it in full with `GET /tasks/{id}`.
4. **Write the new task from it** (`reference/api.md`, "Task"):
   - Keep its world binding exactly: `agent_context`, `start_at`, `world_id`,
     `actor.identity`, and the customer facts in `actor.knowledge`, whichever
     of these the closest task uses. That is how the task reaches real data in
     the world. Keep `description` in the same style too: some benches write
     it as the agent's instruction, so it must not name what is tested.
   - Rewrite `role_in_situation`, the objectives, `initial_message` and
     `knowledge` so the caller recreates the failure: they ask or push in the
     way the real caller did.
   - Grade it with the bench's own wording. Copy the closest task's shared
     checks word for word. Where a shared check doesn't fit the new caller
     (for example a privacy check written for the customer, when a third party
     answers), take the matching check from another task that has that caller.
     Then add one or two checks that state the failure as pass or fail
     ("Pass if the agent ...").
   - Rewrite `success_criteria.solution` to match the new checks: it is the
     grader's answer key, and it often refers to checks by number.
   - Read the bench's grader instructions (`settings.judge.instructions`).
     They apply to every task; if the closest task's answer key contradicts
     them for the new situation, follow them and say so in the report.
   - Name it with the bench's scheme and the next free number. Copy the tags
     that describe the situation; drop tags that certify or fingerprint a
     reviewed task (`certified`, `checks:<hash>`); add `source:qa-flagged-call`
     or similar.
   - Map the failure's names to the world's. A creditor, product or amount
     the world doesn't have becomes the closest one it has. Existing tasks are
     the only map of the world's records: find another task that uses the same
     account to learn its type. Tell the user every mapping.
   - Optional: `POST /benches/{id}/tasks/draft` gives a first outline from a
     short description (up to 2,000 characters). It doesn't bind world data
     and can give the customer's details to the wrong person, so use it as
     notes only. A 403 `feature_off` means drafting isn't on for the
     workspace; carry on without it.
5. **Create the task.** It joins the bench's exam by itself. Check the exam's
   `task_count` went up by one.
6. **Set up the callers.** A persona sets how the caller sounds, including
   `style.speech_rate`. To compare speeds, use a persona and a copy of it that
   differs only in `speech_rate`, so speed is the only difference. Reuse such
   a copy if the bench has one; otherwise make it (`reference/api.md`,
   "Personas").
7. **Set up the noise.** A trial can only play noise in the bench's pool. If
   the user wants noise and the pool is empty, or lacks a source they want,
   add it with the clean slot (`null`) and a `level_pct`
   (`reference/api.md`, "Noise"). This changes the bench: tell the user.
8. **Start one trial** for the whole comparison (`reference/api.md`,
   "Trial"): the new task, the chosen candidates and personas, and
   `noise_sources` with `repeats` equal to the number of noise sources, so
   every caller hears every source once. Always send `persona_ids` and
   `noise_sources` explicitly.
9. **Wait.** Read the trial about once a minute until `pending_count` is 0.
   Reading it is what moves it forward, so keep reading. A call takes a few
   minutes; a small trial usually ends within 15. After 45, collect what has
   finished and tell the user what is still pending.
10. **Collect** (`reference/api.md`, "Results" and "Downloads"): each
    attempt's condition, grade and failed checks with the grader's reasoning,
    and its recording and transcript, saved under names that say the
    condition.
11. **Report** (format below).

## Traps

| Symptom | Cause | Fix |
| --- | --- | --- |
| `409 ... is not background noise of this bench` | The trial named noise the bench's pool doesn't hold | Step 7, then start the trial again |
| `409 clean is not background noise of this bench` | `null` in `noise_sources`, but the pool has no clean slot | Add `null` to the pool |
| A trial meant to be clean has noise, or a trial runs every persona | `noise_sources` or `persona_ids` left out: null means all of the bench's | Always send both |
| `409 task ... is not a member of the exam` | A task id from another bench, or a deleted task | Use ids from this bench's exam |
| `409 ... STEPS_NEED_A_TEXT_CALL` | Objectives that wait on other objectives, on a voice bench | Plain string objectives |
| A field you set is missing on the created task | Unknown top-level task keys are dropped without an error | Check the field names in `reference/api.md`; read the task back |
| The agent can't find the customer, or talks about the wrong account | The task names someone the world doesn't have | Step 4: keep the closest task's binding |
| `429` with `code: run_limit` | The workspace's limit on calls per trial or runs at once | Fewer attempts, or wait for the running trial |
| `/v1/openapi.json` is 404 | The spec is at the host root | `https://bench.api.veris.ai/openapi.json` |

## Reading the results

- One attempt per condition is a smoke, not a measurement. If the same check
  passes in one condition and fails in another on near-identical calls, read
  both transcripts before calling it an effect of the condition; the grader
  can differ on borderline wording. Add repeats (`POST /trials/{id}/repeats`)
  to measure.
- `passed` grades the agent. A call that ended early, or a caller who never
  spoke, shows in `error`, `failure_class` and the transcript; report it as a
  run problem, not a grade. If the caller hung up before the agent could
  finish (for example before it logged the call), say so next to the failed
  check: `events.jsonl` shows who ended the call.
- A check that passed only because noise made the agent repeat itself is not
  better behaviour. Read the transcript of every noisy call whose grade
  differs from its clean twin.

## Report to the user

- The task: id, name, the existing task it was built from, and every name you
  mapped from the failure to the world.
- Anything you changed on the bench (personas added, noise pool).
- The trial id and console link
  `https://benchmark.veris.ai/benchmarks/<bench id>?tab=results&trial=<trial id>`
  (for `bench.dev.api.veris.ai`, the console is `benchmark.dev.veris.ai`).
- A table: one row per attempt, with candidate, persona, speech rate, noise,
  passed, and the failed checks with the grader's reasoning, quoted.
- Where the recordings and transcripts are saved.
- Run problems, and anything you couldn't do and why.
