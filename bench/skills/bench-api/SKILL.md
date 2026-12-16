---
name: bench-api
description: Use when working with Veris Bench through its API, for example to create or change a persona or task, set a voice caller's accent, speed, interruptions, backchannels or background noise, run a trial, or get a trial's results, grader reasoning, reply times, talk-over counts, call recordings and transcripts.
argument-hint: "[what you want to do]"
---

# Veris Bench API

How to use the API, one section per job. The sections don't depend on each
other: read "Setup", then go to the one you need.

This page covers what the API reference doesn't make obvious. For every
endpoint and field, use the reference: https://bench.api.veris.ai/docs, or the
same thing as JSON:

```bash
SPEC=https://bench.api.veris.ai/openapi.json
curl -s $SPEC | jq -r '.paths | to_entries[] | .key as $p | .value | keys[] | "\(ascii_upcase) \($p)"'
curl -s $SPEC | jq '.components.schemas | keys'
curl -s $SPEC | jq '.components.schemas.TrialCreate'
```

## Setup

`VERIS_API_KEY` is an environment variable that starts with `vbk_`. A person
issues it in the console (https://benchmark.veris.ai): **Overview**, **API
keys**, **Issue**. Don't print it or write it to a file.

The examples use these variables. If each of your commands runs in a new
shell, set them in every command:

```bash
BENCH_API=https://bench.api.veris.ai/v1
AUTH="Authorization: Bearer $VERIS_API_KEY"
JSON="Content-Type: application/json"
```

- A refused call returns `{"detail": ...}` in place of the object, so print
  `detail` too.
- Lists return `items` and `total`, 50 items by default and 200 at most. For
  the rest, pass `limit=200` and `offset`.
- An unknown field in a request is a 422.
- Reading needs read access to the bench; creating or changing anything needs
  write (`access` on `GET /benches/{id}`).

## Copy a bench

You can copy any bench you can read, and change the copy without touching the
original:

```bash
curl -s -X POST "$BENCH_API/benches" -H "$AUTH" -H "$JSON" \
  -d '{"name": "My copy", "source": {"type": "fork", "bench_id": "bench_..."}}' \
  | jq '{id, name, counts, detail}'
```

- The tasks, personas, candidates, world and settings come over, all with new
  ids. Trials and the description don't.
- The candidates' environment variables and secrets come over only when the
  copy stays in the same organization.

## What is what

| Object | What it holds |
| --- | --- |
| Bench | Everything below, plus `settings` that apply to all its calls. |
| World | The data the agent's tools reach: accounts, customers, records. |
| Candidate | An agent under test. |
| Task | Who the caller is, what they want, and the checks that grade the agent. |
| Persona | How the caller talks. It can run on any task. |
| Trial | A run of chosen candidates, tasks and personas. Each single call is an attempt. |

## Voice settings

| To change | Set | On |
| --- | --- | --- |
| Accent | `actor.identity.accent`, in words: `"Indian English"` | Task |
| Voice | `actor.identity.gender`: `man`, `woman`, `neutral` | Task |
| Speed | `style.speech_rate`: `very_slow`, `slow`, `fast`, `very_fast`; unset is normal, and a read leaves it out | Persona |
| Energy, mood | `style.speaking_style`, in words | Persona |
| Interrupting the agent | `style.voice_behavior.cut_ins`: `off`, `medium`, `high` | Persona |
| Saying "mm-hm" while the agent talks | `style.voice_behavior.backchannels`: `off`, `medium`, `high` | Persona |
| Reacting when the agent talks over them | `style.voice_behavior.talks_over`: `off` stops at once, `medium` sometimes stops, `high` keeps talking | Persona |
| Background noise | `PATCH /benches/{id}/noise`, then `noise_sources` on the trial | Bench, trial |

- **Unset doesn't mean off.** Once you set one `voice_behavior` level, the ones
  you leave out are `medium`. With none set, they follow the persona's
  description: an impatient caller interrupts often. For a
  caller who never interrupts, set `"cut_ins": "off"`.
- **`voice_behavior` needs the bench's `settings.actor.voice_backend` to be
  `cascade`.** Other values ignore it without an error. See "Change bench
  settings".

## Create a persona

```bash
curl -s -X POST "$BENCH_API/benches/bench_.../personas" -H "$AUTH" -H "$JSON" -d '{
  "name": "Impatient",
  "description": "In a hurry. Wants a straight answer.",
  "style": {
    "descriptor": "impatient and direct",
    "speaking_style": "Brisk, a little annoyed.",
    "speech_rate": "fast",
    "voice_behavior": {"cut_ins": "high", "backchannels": "off", "talks_over": "high"}
  }
}' | jq '{id, name, style, detail}'
```

`PATCH /personas/{id}` changes one. It replaces `style` as a whole, so send
all of it.

## Create a task

`name`, `description`, `actor` and `success_criteria` are required. The caller
has to be someone the bench's world knows, or the agent can't find them. The
API has no search over a world's records, so the simplest start is a task that
already works:

```bash
curl -s "$BENCH_API/benches/bench_.../tasks?limit=200" -H "$AUTH" | jq -r '.total, (.items[] | "\(.id)  \(.name)")'
curl -s "$BENCH_API/tasks/task_..." -H "$AUTH" \
  | jq '{name, description, actor, success_criteria, agent_context, start_at, world_id,
         tags, max_turns, actor_mode, time_control}' > task.json
# edit task.json, then
curl -s -X POST "$BENCH_API/benches/bench_.../tasks" -H "$AUTH" -H "$JSON" -d @task.json | jq '{id, name, detail}'
```

- `actor.identity`, `agent_context`, `start_at` and `world_id` tie the task to
  the world. Keep them to reach the same customer.
- `actor.objectives` is what the caller tries to do, in order. `actor.knowledge`
  is what they know and don't know. `actor.initial_message` is their first line.
- `success_criteria.assertions` are the checks, up to 30. Each is a string, or
  `{"statement": "...", "tags": [...]}`. `success_criteria.solution` is the
  grader's answer key; update it when the checks change.
- `agent_context` goes to the agent, not to the caller.
- A new task joins the bench's exam, so later trials that leave out `task_ids`
  run it too.
- `PATCH /tasks/{id}` changes a task. It replaces `actor` and
  `success_criteria` as a whole.

One task has one accent. For the same call in two accents, make two tasks.

## Set up background noise

```bash
curl -s "$BENCH_API/noise-library" -H "$AUTH" | jq '.sources'
curl -s "$BENCH_API/benches/bench_..." -H "$AUTH" | jq '.settings.actor.audio_effects.noise'   # null: none yet
curl -s -X PATCH "$BENCH_API/benches/bench_.../noise" -H "$AUTH" -H "$JSON" \
  -d '{"add": [null, "gs://.../cafe_24k.raw"], "level_pct": 0.6}' \
  | jq '{noise: .settings.actor.audio_effects.noise, detail}'
```

- `null` is a clean line. Add it if you also want calls without noise.
- `level_pct` is a percentage of the voice's energy: 0.6 is a medium
  background, 100 is as loud as the voice. It applies to the whole bench, and
  the first sound you add needs it.

## Change bench settings

`PATCH /benches/{id}` replaces `settings` as a whole: a block you leave out is
deleted. Read it, change one thing, and send all of it back:

```bash
curl -s "$BENCH_API/benches/bench_..." -H "$AUTH" | jq '{settings}' > before.json
jq '.settings.actor.voice_backend = "cascade"' before.json \
  | curl -s -X PATCH "$BENCH_API/benches/bench_..." -H "$AUTH" -H "$JSON" -d @- \
  | jq '{settings, detail}' > after.json
diff <(jq -S .settings before.json) <(jq -S .settings after.json)
```

Settings apply to everyone's later trials on the bench, and changing
`voice_backend` marks its earlier voice trials as outdated.

## Run a trial

```bash
# the ids to choose from
for kind in candidates personas tasks; do
  curl -s "$BENCH_API/benches/bench_.../$kind?limit=200" -H "$AUTH" | jq -r '.total, (.items[] | "\(.id)  \(.name)")'
done

curl -s -X POST "$BENCH_API/benches/bench_.../trials" -H "$AUTH" -H "$JSON" -d '{
  "name": "Impatient caller, clean and cafe",
  "kind": "smoke",
  "candidate_ids": ["cand_..."],
  "task_ids": ["task_..."],
  "persona_ids": ["pers_..."],
  "noise_sources": [null, "gs://.../cafe_24k.raw"],
  "repeats": 2
}' | jq '{id, status, attempt_count, voice_backend, noise: .audio_effects.noise, detail}'
```

- Calls = candidates × tasks × personas × `repeats`. Every call costs money.
- **Leaving a list out runs all of it.** Without `persona_ids` the trial runs
  every persona on the bench, without `task_ids` every task, without
  `noise_sources` every sound in the bench's noise. `[]` means none, for
  personas and noise.
- Noise doesn't multiply the calls. Each repeat of a task gets one sound, and
  every candidate and persona hears the same one. To hear each sound once, set
  `repeats` to the number of sounds.
- `"casting": "split"` gives each task one persona instead of all of them, but
  the API picks the pairs. To choose the pairs yourself, start one trial per
  pair.
- `parallel` is how many calls run at once, 1 to 100.

Read the trial until `pending_count` is 0, about once a minute. Keep reading it
while you wait: a read is what moves it forward. A small voice trial usually
takes 5 to 15 minutes.

```bash
curl -s "$BENCH_API/trials/trial_..." -H "$AUTH" | jq '{status, attempt_count, pending_count, failed_count, detail}'
```

In the console:
`https://benchmark.veris.ai/benchmarks/<bench id>?tab=results&trial=<trial id>`.

To add to a trial later: `POST /trials/{id}/candidates`, `/personas` or
`/repeats`.

To run failed calls again, after `pending_count` is 0 (`{}` is all of them;
name some with `{"attempt_ids": ["att_..."]}`):

```bash
curl -s -X POST "$BENCH_API/trials/trial_.../retries" -H "$AUTH" -H "$JSON" -d '{}' | jq '{status, pending_count, failed_count, detail}'
```

## Get results

Totals per candidate (`rollups`), persona (`archetypes`) and noise (`sources`).
`archetypes` is empty unless the trial has two or more personas, and `sources`
is empty when every call was clean:

```bash
curl -s "$BENCH_API/trials/trial_.../results" -H "$AUTH" | jq '{rollups, archetypes, sources, detail}'
```

Each call, with the checks it failed and the grader's reasoning:

```bash
curl -s "$BENCH_API/trials/trial_.../attempts?limit=200" -H "$AUTH" | jq '.total, (.items[] | {
  id, task_id, candidate_id, persona_id, noise: (.audio_asset // "clean"), status, passed, duration_s,
  failed_checks: [.assertion_results[]? | select(.passed == false) | {statement, reasoning}],
  failure_class, error})'
```

- Read `status` before `passed`. Only a `completed` call has a grade; `passed`
  is `false` until then.
- A `failed` call couldn't finish. `failure_class` says whose side it was:
  `platform` is Veris, `candidate` is the agent.

## Compare how agents take turns

How fast each agent replies, how often it talks over the caller and how fast it
stops when interrupted, per agent and caller, for a finished voice trial.

The figures aren't calculated until someone asks. Check first, because a POST on
a trial that is already `ready` starts over:

```bash
T=trial_...
curl -s "$BENCH_API/trials/$T" -H "$AUTH" | jq '{bench_id, status, pending_count, casting, repeats, voice_metrics_status}'

# only if voice_metrics_status isn't "ready": each POST does a part, so repeat it
while r=$(curl -s -X POST "$BENCH_API/trials/$T/voice-metrics" -H "$AUTH"); do
  printf '%s' "$r" | jq -c '{voice_metrics_status, voice_metrics_pending, voice_metrics_error, detail}'
  [ "$(printf '%s' "$r" | jq -r .voice_metrics_status)" = computing ] || break
done
```

After adding calls to a trial or retrying some, POST to
`/voice-metrics?only_missing=true` until `voice_metrics_pending` is 0. A 409
there means the older calls were measured by earlier rules: run the loop above.

```bash
B=bench_...
curl -s "$BENCH_API/benches/$B/personas?limit=200" -H "$AUTH" > personas.json
curl -s "$BENCH_API/trials/$T/results" -H "$AUTH" > results.json
jq -r --slurpfile p personas.json '
  def secs: if . then . * 100 | round / 100 else . end;
  ($p[0].items | map({key: .id, value: .name}) | from_entries) as $callers
  | ["agent", "caller", "calls", "caller_lines", "reply_s", "cut_ins", "late_answers", "mm_hm",
     "caller_cut_ins", "kept_talking", "kept_talking_s", "unanswered"],
    (.voice[] | .name as $agent | .turn_taking_by_persona | to_entries[] | .value as $v
     | [$agent, ($callers[.key] // .key), $v.attempts, $v.persona_turns, ($v.reply_delay.median_s | secs), $v.cut_ins,
        $v.late_answers, $v.backchannels, $v.persona_cut_ins.n, $v.persona_cut_ins.went_on,
        ($v.persona_cut_ins.went_on_median_s | secs), $v.unanswered])
  | map(. // "-") | @tsv' results.json

# what each of those callers was set to do
jq -c --slurpfile r results.json '[$r[0].voice[].turn_taking_by_persona | keys[]] as $ran
  | .items[] | select(.id | IN($ran[]))
  | {name, speech_rate: .style.speech_rate, voice_behavior: .style.voice_behavior}' personas.json
```

| Column | In `turn_taking_by_persona` | What it is |
| --- | --- | --- |
| `reply_s` | `reply_delay.median_s` | Median seconds from the end of a caller's line to the agent's next sound. An opening "mm-hm" or "hang on" stops the clock. |
| `cut_ins` | `cut_ins` | Times the agent started talking over the caller. |
| `late_answers` | `late_answers` | How many of `cut_ins` were most likely a slow reply to the caller's line before, not an interruption. |
| `mm_hm` | `backchannels` | The agent's short "mm-hm" or "okay" during a caller's line. Not counted as cut-ins. |
| `caller_cut_ins` | `persona_cut_ins.n` | Times the caller cut in on the agent. |
| `kept_talking` | `persona_cut_ins.went_on` | How many of `caller_cut_ins` the agent talked on through, however briefly. |
| `kept_talking_s` | `persona_cut_ins.went_on_median_s` | For those, the median seconds the caller still heard the agent. |
| `unanswered` | `unanswered` | Times the caller had to speak again because the agent said nothing. |

- They are measured on the call recording, so they mean the same for any agent.
- Only graded calls count. `-` means there was nothing to measure, not zero.
- A caller missing from the table had no measured call: the calls were made
  before these figures existed, or constant background sound on the agent's side
  hides when it speaks. Run the trial again for the first.
- Callers compare fairly only when they ran the same tasks, which the default
  casting does. With `"casting": "split"` each caller had a different task, so a
  difference can come from the task.
- One call has few cut-ins. Use `repeats` of 3 or more, and show the number of
  calls next to the figures.
- A setting allows a behavior; it doesn't force it in every call. Before you
  compare how agents handle interruptions, check that `caller_cut_ins` isn't 0.
- For the moments behind a figure, read `voice_metrics.turn_taking` on the call
  in `/trials/{id}/attempts`: each event has `at_s`, its second in the
  recording. `unclear_sounds` there are short sounds without words, counted in
  no column.
- Before you call an interruption badly handled, read what the caller said at
  that second in the transcript. "Okay, go on" counts as a caller cut-in, and
  the agent is right to keep talking.

## Get recordings and transcripts

```bash
a=att_...
curl -s "$BENCH_API/attempts/$a" -H "$AUTH" | jq '.artifact_uris | keys'
for f in voice-recording.mp3 transcript.jsonl; do
  curl -s --fail-with-body "$BENCH_API/attempts/$a/artifacts/$f" -H "$AUTH" -o "${a}_$f" || cat "${a}_$f"
done
```

| File | What it is |
| --- | --- |
| `voice-recording.mp3` | The call in stereo: caller on the left, agent on the right. |
| `transcript.jsonl` | One line per turn. `speaker` is `actor` (the caller) or `agent`. |
| `agent_trace.json` | The agent's model calls and tool calls. |
| `voice-recording-timeline.json` | Which clock time each point of the recording is, to find a transcript line in it. |

In `transcript.jsonl`:

- Sort by `occurred_at` where the two talk over each other.
- When the bench runs `cascade`, the caller's lines say how they were spoken:
  `turn_kind` is `reply`, `cutin` or `backchannel`, and `yield` is `stopped` or
  `kept_talking` when the agent talked over them.
- `interrupted` is `true` on an agent line that overlapped the caller, whichever
  of them started first. `talked_over_ms` lists the overlapping parts of that
  line; one that starts at 0 means the agent started while the caller was
  talking.
- It can miss words, mostly where the two overlap. The recording is the full
  call. `agent_trace.json` has the agent's full text, which can include words
  it never got to say.

## Common refusals

| Refusal | Cause |
| --- | --- |
| `401 not signed in` | The key is missing or malformed. |
| `409 ... is not background noise of this bench` | Add the sound, or `null` for a clean line, to the bench first. |
| `409 task ... is not a member of the exam` | The task is from another bench, or was deleted. |
| `429` with `code: run_limit` | The workspace's limit on calls per trial or at once. Run fewer, or wait. |
