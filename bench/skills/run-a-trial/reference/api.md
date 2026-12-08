# Bench API calls

Most coding agents run each command in a new shell, so a variable you set in
one command is gone in the next. Start every command with these lines, and
write ids into later commands as literal text after you print them:

```bash
BENCH_API=${BENCH_API:-https://bench.api.veris.ai/v1}
AUTH="Authorization: Bearer $VERIS_API_KEY"
BENCH_ID=bench_...
```

Never print `$VERIS_API_KEY`, and never write it to a file or put it on a
command line. A call that fails returns `{"detail": ...}` (and sometimes a
`code`) instead of the object you asked for, so every call below prints
`detail`. `{"detail": "not signed in"}` means the key is missing or malformed.

The full schema is at the host root, not under `/v1`:
`https://bench.api.veris.ai/openapi.json` (browse it at `/docs`).

## Access

```bash
curl -s "$BENCH_API/benches/$BENCH_ID" -H "$AUTH" | jq '{name, access, detail}'
```

`"access": "write"` is required. With `"read"`, fork the bench
(`POST /benches` with `{"name": "...", "source": {"type": "fork", "bench_id": "<id>"}}`)
and work on the fork, or ask the user for write access.

## Read the bench

```bash
# Tasks in the exam (a trial runs only these)
curl -s "$BENCH_API/benches/$BENCH_ID/exams" -H "$AUTH" | jq '.items[] | {id, name, task_count}'
curl -s "$BENCH_API/benches/$BENCH_ID/tasks?limit=200" -H "$AUTH" | jq -r '.items[] | "\(.id)  \(.name)"'
# Callers, candidates, world
curl -s "$BENCH_API/benches/$BENCH_ID/personas?limit=200" -H "$AUTH" \
  | jq -r '.items[] | "\(.id)  \(.name)  rate=\(.style.speech_rate // "normal")"'
curl -s "$BENCH_API/benches/$BENCH_ID/candidates?limit=200" -H "$AUTH" | jq -r '.items[] | "\(.id)  \(.name)"'
curl -s "$BENCH_API/benches/$BENCH_ID/worlds" -H "$AUTH" | jq '.items[] | {id, name, scope, services: [.services[].service]}'
# Noise pool (null = none) and the noise library
curl -s "$BENCH_API/benches/$BENCH_ID" -H "$AUTH" | jq '.settings.actor.audio_effects'
curl -s "$BENCH_API/noise-library" -H "$AUTH" | jq '.sources'
```

There is no API to search the world's data (accounts, customers, phone
types). Existing tasks are the map: their `agent_context`, `actor.identity`
and `actor.knowledge` name the world's records, and two tasks with the same
account tell you more about it than one.

The grader instructions every task shares:

```bash
curl -s "$BENCH_API/benches/$BENCH_ID" -H "$AUTH" | jq -r '.settings.judge.instructions'
```

## Task

Read the closest existing task in full:

```bash
curl -s "$BENCH_API/tasks/task_..." -H "$AUTH" | jq 'del(.created_at, .updated_at)'
```

Fields of a task (`POST /benches/{id}/tasks`):

| Field | Required | What it is |
| --- | --- | --- |
| `name` | yes | The bench's naming scheme, with the next free number. |
| `description` | yes | The bench's note on the task. Match the closest task's style; on some benches it is the agent's instruction, so don't name what is tested. |
| `actor.objectives` | yes | What the caller tries to do, in order. Plain strings on a voice bench. |
| `actor.identity` | no | `{name, gender: man\|woman\|neutral, accent?, email?}`. No other keys. On some benches `email` binds the caller to the world's records; on others it is a placeholder and `agent_context` binds the call. |
| `actor.role_in_situation` | no | Who the caller is and why they're on the call. |
| `actor.knowledge` | no | `{knows: [...], does_not_know: [...]}`. Each `knows` entry states the value ("card ends in 5841"). |
| `actor.initial_message` | no | The caller's first line. |
| `success_criteria.assertions` | yes, or `solution` | Up to 30 checks: a string, or `{statement, tags}`. |
| `success_criteria.solution` | no | The grader's answer key: what a correct call does, often citing checks by number. Rewrite it when the checks change. |
| `agent_context` | no | An object of string values handed to the agent under test, such as `{"account_id", "phone_id", "call_time"}`. Never shown to the caller. |
| `start_at` | no | The world clock at call start (ISO 8601 with offset). |
| `world_id` | no | A task-scoped world; leave it as the closest task has it. |
| `tags`, `max_turns` | no | Labels for results filters; turn cap (1–50). |

Unknown top-level keys are dropped without an error. Build the body from the
closest task and edit it, then create it and read it back:

```bash
curl -s "$BENCH_API/tasks/task_<closest>" -H "$AUTH" \
  | jq '{name, description, actor, success_criteria, agent_context, start_at, world_id, tags, max_turns}' > task.json
# edit task.json, then:
curl -s -X POST "$BENCH_API/benches/$BENCH_ID/tasks" -H "$AUTH" -H "Content-Type: application/json" \
  -d @task.json | jq '{id, name, detail}'
curl -s "$BENCH_API/benches/$BENCH_ID/exams" -H "$AUTH" | jq '.items[] | {id, task_count}'
```

A new task joins the bench's exam by itself. Other refusals: 422 when there
are no assertions and no solution, or a control token like `###STOP###` is in
the caller's text.

Optional outline (nothing is saved; up to 2,000 characters of prompt):

```bash
jq -n --arg p "<short description of the failure>" '{prompt: $p}' \
  | curl -s -X POST "$BENCH_API/benches/$BENCH_ID/tasks/draft" -H "$AUTH" \
      -H "Content-Type: application/json" -d @- | jq '{task, hint, detail, code}'
```

## Personas

A persona is how the caller sounds; who they are is in the task. To vary only
the speed, copy a persona and set `style.speech_rate`: `very_slow`, `slow`,
`fast` or `very_fast` (absent is normal).

```bash
curl -s "$BENCH_API/personas/pers_..." -H "$AUTH" \
  | jq '{name: (.name + " · very fast speech"), description, tags: (.tags + ["speech_rate:very_fast"]),
         style: (.style + {speech_rate: "very_fast"})}' \
  | curl -s -X POST "$BENCH_API/benches/$BENCH_ID/personas" -H "$AUTH" \
      -H "Content-Type: application/json" -d @- | jq '{id, name, rate: .style.speech_rate, detail}'
```

## Noise

The bench holds a noise pool; a trial plays some or all of it. Add the clean
slot (`null`) and the sources you need. `level_pct` is how loud the noise is
against the voice (60 is medium); a first pool needs it.

```bash
curl -s -X PATCH "$BENCH_API/benches/$BENCH_ID/noise" -H "$AUTH" -H "Content-Type: application/json" \
  -d '{"add": [null, "gs://.../cafe_24k.raw"], "level_pct": 60}' \
  | jq '{noise: .settings.actor.audio_effects.noise, detail}'
```

Use source URIs exactly as `GET /noise-library` lists them. Once a bench has
a pool, a trial that leaves out `noise_sources` plays the whole pool.

## Trial

One trial runs every combination of candidates × personas. Noise is dealt by
repeat: with `repeats` equal to the number of `noise_sources`, each repeat of
the task plays a different source, and every candidate and persona hears that
same source on that repeat. So 1 task × 1 candidate × 2 personas ×
`noise_sources: [null, cafe]` × `repeats: 2` = 4 calls: each caller once clean,
once in the cafe.

```bash
curl -s -X POST "$BENCH_API/benches/$BENCH_ID/trials" -H "$AUTH" -H "Content-Type: application/json" \
  -d '{"name": "LAW-33 · speed × noise", "kind": "smoke",
       "task_ids": ["task_..."], "candidate_ids": ["cand_..."],
       "persona_ids": ["pers_normal...", "pers_fast..."],
       "noise_sources": [null, "gs://.../cafe_24k.raw"], "repeats": 2}' \
  | jq '{id, status, attempt_count, detail}'
```

`persona_ids: null` runs every persona on the bench and `[]` runs none;
`noise_sources: null` plays the whole pool and `[]` none. Unknown keys are a
422. Loudness and packet loss are bench-wide settings, not trial fields.

Poll until nothing is pending:

```bash
curl -s "$BENCH_API/trials/trial_..." -H "$AUTH" | jq '{status, attempt_count, pending_count, failed_count, detail}'
```

## Results

```bash
TRIAL_ID=trial_...
curl -s "$BENCH_API/trials/$TRIAL_ID/attempts?limit=200" -H "$AUTH" | jq -r '.items[].id' \
  | while read -r a; do
      curl -s "$BENCH_API/attempts/$a" -H "$AUTH" | jq -c '{id, candidate_id, persona_id,
        noise: (.audio_asset // "clean"), status, passed, turns, duration_s,
        failed: [.assertion_results[]? | select(.passed == false) | {statement, reasoning}],
        error_end: (.error // "" | .[-300:])}'
    done
```

Each attempt also has `repeat_index`, and the attempt list accepts
`persona_id`, `source` (`clean` for no noise) and `status` filters.
`GET /trials/{id}/results` adds rollups: `sources[]` per noise condition
(`source: null` is clean) and `archetypes[]` per persona when there are two or
more.

## Downloads

Each attempt lists its files in `artifact_uris`; fetch them by name:

```bash
a=att_...; out=results/<condition>_$a; mkdir -p results
for f in voice-recording.mp3 transcript.jsonl; do
  curl -s "$BENCH_API/attempts/$a/artifacts/$f" -H "$AUTH" -o "${out}_$f"
done
```

| File | What it is |
| --- | --- |
| `voice-recording.mp3` | The call, stereo: left is the caller, right is the agent. |
| `transcript.jsonl` | The conversation, one turn per line. |
| `agent_trace.json` | The agent's model calls and tool calls, as the grader read them. |
| `events.jsonl` | Timed call events (who spoke when). |
| `ledger.jsonl` | Every request the world's services received. |
| `candidate.log` | The agent container's output. |
| `voice-recording-timeline.json` | When each side's audio starts and stops in the recording. |
| `candidate_stop.json`, `otel_spans.jsonl` | How the agent's container stopped; its raw telemetry. |

There is no single download for a whole trial; loop over the attempts.
