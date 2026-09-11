# Pilot — a measured delegation score, read from the conversation itself

Date: 2026-09-10
Status: approved design, not yet implemented

## Goal

[CogniScore](https://cogniscore.fr/) asks you a questionnaire about your *cognitive
delegation* habits — how much you think yourself versus how much you hand to an AI — and
returns one of five profiles, from self-directed driver to ghost passenger. It is
self-reported, one-shot, and it stops at the profile: no exercises, no tracking.

Pilot answers the same question from evidence instead of self-report, because Learner is
already sitting on the record: every prompt the dev wrote, every edit Claude made, every
line the dev wrote back. A self-reported delegation habit is exactly the kind of thing
people misjudge — the literature calls it confidence without competence — so measuring it
is not a marginal improvement over asking, it is a different instrument.

The score is the diagnostic, not the product. The product is the **weekly brief**: Claude
lays out what the dev's own sessions show, asks what pushed them there, names the one
mechanism that applies, and negotiates one counter-manoeuvre with an expiry. Advice with
evidence under it, not brain-training.

Success is not "the dev scored higher". It is "the dev noticed a habit they could not see,
and changed one thing about how they work with Claude".

## Locked decisions

| # | Decision |
|---|----------|
| 1 | Pilot measures **delegation habit** (slow, weeks), not **cognitive capacity/fatigue** (fast, hours). The capacity axis from the original notes is a clean later extension, deliberately out of scope here (§12). |
| 2 | The measurement reads **the conversation**, never a quiz. No question is asked to produce a score. The dev's answers to Learner's existing quiz are a different instrument and are not mixed in. |
| 3 | Pilot ships as a **separate skill in the same plugin** — `skills/pilot/`, not a subcommand family inside `skills/learner/SKILL.md`. Rationale in §1. |
| 4 | Output is **four axes scored 0–4 per session**, rolled into a 0–100 rolling index, with a profile derived from the vector. Not a single letter: a letter cannot tell a manoeuvre what to fix. |
| 5 | Semantic judgement runs **once per day in a subagent**, over a queue of finished sessions — not per turn, not in the main session. A subagent because Claude scoring "did the dev push back on Claude" from inside that conversation is judge and party. Once a day because per-session judgement costs a subagent per session for no extra signal on a weekly-moving metric. |
| 6 | Every axis score must carry **one supporting quote** from the transcript. A score without a quote is recorded as `-` (not assessable), never as 0. This is the guard that keeps the index from becoming astrology. |
| 7 | Missing is not zero. `-` entries are **excluded** from the rolling mean, never floored to 0. |
| 8 | Pilot is **global, across all repos**. A delegation habit does not stop at a repo boundary, and the worst sessions are often the ones with no git repo at all. Repo becomes a label on a row, not a scope. `pilot-record.sh` is therefore the one Learner hook that does **not** exit early when `learner_repo_root` is empty. |
| 9 | Remediation acts on **real work**, not on drills. The axes are behavioural, so the counter-manoeuvres are behavioural: a constraint that bites during ordinary sessions. Dedicated code exercises (`fill`) cover one axis out of four and are reused only there. |
| 10 | `pilot-record.sh` recomputes its counters **from the transcript JSONL**, never from the `TMPDIR` scratch files. Hooks for one event run in parallel, and `learner-cleanup.sh` deletes those files at the same `SessionEnd` — reading them would be a race. The transcript already holds every `Write`/`Edit` Claude made. |
| 11 | `pilot-nudge.sh` (`UserPromptSubmit`) **never exits 2**. Exit 2 on that event blocks the prompt *and erases it*; destroying what the dev typed to remind them to phrase it better is indefensible. `additionalContext` only. |
| 12 | **Opt-in, default off** (`pilotEnabled: false`). Pilot reads everything the dev typed; that is not a default. |
| 13 | Fully local. Pilot stores a **path** to the transcript, never a copy, plus short quotes the dev can purge with `learner pilot forget`. |
| 14 | `CogniScore®` is a registered mark. Pilot takes the idea and cites the source; it reuses neither the name nor the A–E profile labels. Its own five profiles are defined by thresholds in §4.4. |
| 15 | The `writing` axis is **exact under coach mode** (the watcher already measures the dev's lines) and **estimated otherwise** — git cannot say who typed what. Estimated scores are rendered with a `~` marker rather than dressed up as exact. |

## 1. Why a separate skill in the same plugin

Two things could have been done instead, and both are worse.

**A standalone product.** Ninety percent of the cost of shipping this is plumbing Learner
already has: a global install by four paths (Homebrew, apt, plugin, clone), the `settings.json`
hook merge with dedup on reinstall, `uninstall.sh` unwiring, config resolution with a per-repo
`learner.local.json` layer, `$CFG/learner/` as a data directory, the update check. Rebuilding
that is weeks of work, and two installers merging hooks into the same `settings.json` is a bug
factory. Worse, the `writing` axis needs Learner's own edit records and coach state; a separate
product cannot see them without reimplementing `PostToolUse`.

**A subcommand family inside `skills/learner/SKILL.md`.** That file is 120 lines and already
dispatches `quiz`, `status`, `improve`, `export`, `update`, `config` and `coach`. A third regime
with its own vocabulary would bloat the dispatch, and **every quiz session would load
cognition instructions it has no use for**. A separate `SKILL.md` has its own trigger words and
loads only when asked for. It also gets an independent kill switch, which matters more here
than anywhere else in Learner: pilot off must not mean quiz off.

Shared: hooks, `learner-config.sh`, `$CFG/learner/`, the docs site, `VERSION`, CI.
Pilot's own: `skills/pilot/SKILL.md` + references, its data files, its config keys, its opt-in.

`skills/learner/SKILL.md` gains exactly **one** dispatch line: `pilot …` → invoke the `pilot`
skill. Pilot's own `SKILL.md` description carries the direct triggers, so the dev can reach it
without going through `learner` at all.

## 2. Dispatch — `skills/pilot/SKILL.md`

| Subcommand | Does | Reads |
|------------|------|-------|
| `learner pilot` | Render the dashboard: index per axis, profile, active manoeuvre | `references/dashboard.md` |
| `pilot on` / `pilot off` | Flip `pilotEnabled` | this file, §7 |
| `pilot brief` | Run the weekly brief now, off-cadence | `references/brief.md` |
| `pilot score` | Drain the queue now, off-cadence | `references/score.md` |
| `pilot why <date>` | Show the quotes behind that row's scores | `references/dashboard.md` |
| `pilot forget [--all\|--before <date>]` | Purge `pilot-evidence.md` | `references/dashboard.md` |

`learner status` gains **one line** — profile, weakest axis, active manoeuvre — rather than
growing a second dashboard of its own.

Trigger words on the skill itself, EN and FR, following the existing convention in
`skills/learner/SKILL.md`: "learner pilot", "my delegation score", "am I still driving",
"cognitive debt", "mon score de délégation", "est-ce que je délègue trop", "dette cognitive".

## 3. `hooks/pilot-record.sh` — the deterministic pass

`SessionEnd`, `timeout: 15`. Exits 0 immediately if `jq` is missing, `pilotEnabled` is false,
or the transcript path does not exist. It does **not** require a git repo (decision 8).

`SessionEnd` hooks share a 1.5-second budget, raised to the configured `timeout` (docs cap:
60s). Pilot therefore does **one** `jq` pass over the JSONL and at most two cheap git calls
(`rev-parse --show-toplevel` and, only when coach was off and a repo exists,
`diff --shortstat`). The file is never read twice.

### 3.1 Isolating the dev's real prompts

Verified against a live transcript: real prompts are `type == "user"` with `isMeta` false and a
**string** `message.content`. Everything else on that type is machinery — `tool_result` arrays,
`<local-command-…>` wrappers, `<command-name>` slash-command echoes, `<system-reminder>`
blocks.

**Classify by stripping, not by prefix.** An earlier version of this section rejected any
content matching `^<(local-command|command-name|system-reminder)`, which was wrong and was
caught in review during implementation: the harness legitimately prepends a
`<system-reminder>` block ahead of the developer's real text **inside the same message**, so a
prefix test discards a genuine prompt whole — `prompts` undercounts and `pw_med`, `pw_min` and
`burst` are corrupted, with nothing surfaced.

So: strip the wrapper blocks out of the content, then judge what remains. A message is a real
prompt when something substantive survives the strip. What gets stripped —
`<system-reminder>…</system-reminder>`, the `<local-command-…>` family (caveat, stdout and
siblings), and the `<command-name>` / `<command-message>` / `<command-args>` trio — is removed
with a non-greedy dotall `gsub` per block, never one pattern spanning two blocks, or real text
between two reminders would be swallowed with them.

A bare slash-command echo and a bare caveat wrapper still reduce to empty, so they are still
rejected: the previous behaviour is preserved on everything it got right.

**Word counts are computed on the stripped text**, not on the raw content. Otherwise reminder
boilerplate inflates `pw_med` for every prompt that happens to carry one, and the `direction`
axis reads a terse prompt as a detailed one.

### 3.2 Counters written to the queue

| Field | Meaning |
|-------|---------|
| `sid`, `jsonl` | session id, absolute transcript path |
| `repo` | `basename` of the repo root, or `-` |
| `date`, `dur_min` | first timestamp's date, last minus first |
| `prompts` | real prompts, per §3.1 |
| `pw_med`, `pw_min` | median and minimum words per prompt |
| `burst` | most prompts inside any 5-minute window |
| `tools` | `tool_use` blocks in assistant messages |
| `cl_writes`, `cl_lines` | Claude's `Write`/`Edit`/`NotebookEdit` calls, and lines added by them |
| `dev_lines` | dev-written lines: exact from the coach watcher when coach was on; else estimated as `git diff --shortstat` minus `cl_lines`, floored at 0; else `-` when there is no repo to diff |
| `coach` | whether coach mode was active |
| `est` | `1` when `dev_lines` is estimated, `0` when exact, `-` when unavailable (decision 15) |

A `dev_lines` of `-` makes the `writing` axis not assessable for that session (§4.3), which is
the honest answer for a session held outside any repo.

Median in POSIX `sh` is a `sort -n` and a middle pick — no bc, no awk dependency beyond what
the repo already uses.

The queue is append-only text, one line per session, `key=value` pairs. Text rather than JSON
so a corrupt line can be dropped by `grep -v` without a parser, matching how `memory.md` and
`recap.md` are already meant to be hand-editable.

## 4. The scorer — `skills/pilot/references/score.md`

### 4.1 When it runs

`hooks/pilot-brief.sh` (`SessionStart`, `source` in `startup|resume` only — same guard as
`learner-onboard.sh`, for the same reason: a compaction must not fire it twice) emits
`additionalContext` when the queue is non-empty **and** more than `pilotJudgeIntervalHours`
have passed since the last drain. The context instructs Claude to dispatch **one subagent**
that reads `references/score.md`, drains the whole queue, and appends to `pilot.md` and
`pilot-evidence.md`.

When the scorer and the brief are both due in the same session, the scorer runs **first** and
the brief waits for it: a brief opened on a stale index would quote last week's numbers at the
dev. If the drain fails, the brief is skipped rather than run on stale data.

Queued lines are removed **only after** `pilot.md` has been written, so a failed drain
re-queues nothing and loses nothing — it simply retries at the next session start.

The subagent gets the queue's counters as hard numbers and the JSONL paths. It judges only
what requires understanding meaning; it never recomputes a counter.

### 4.2 The four axes

- **direction** — does the dev set the target and the constraints, or ask for "something that works"?
- **verification** — does the dev read what came out? Evidenced by them naming concrete things from it: a function, a line, a branch of the logic.
- **contradiction** — does the dev object, correct, ask *why*?
- **writing** — does the dev write code themselves?

### 4.3 Rubric anchors, 0–4

Anchors live in `references/rubric.md`, one block per axis, so two runs on the same session
land on the same number. `contradiction`, in full, as the pattern for the other three:

```
0 — no objection anywhere; every output accepted as-is
1 — a doubt voiced but not argued ("hmm, weird")
2 — one argued objection
3 — several, at least one of which changed the solution
4 — several, including a factual error of Claude's caught and corrected
- — not assessable (no evidence either way; e.g. a session with one prompt)
```

Each score is written with one supporting quote, ≤ 200 characters, into
`pilot-evidence.md`. **A score whose quote cannot be produced is recorded as `-`**
(decision 6). A single-prompt session scores `-` on most axes and that is the correct answer,
not a bad one.

### 4.4 Index and profile

Index per axis = mean of the last 10 assessable session scores × 25, rounded. `-` rows are
skipped, not zeroed (decision 7). Fewer than 4 assessable sessions on an axis renders as
`—` with "not enough data yet", never as a number.

Profile, from thresholds on the vector — first matching row wins:

| # | Profile | Rule |
|---|---------|------|
| 1 | `Pilot` | direction ≥ 70 and verification ≥ 70 and contradiction ≥ 70 |
| 2 | `Co-pilot` | verification ≥ 50 and contradiction ≥ 50 |
| 3 | `Observer` | verification ≥ 50 |
| 4 | `Backseat` | contradiction ≥ 50 |
| 5 | `Cargo` | direction < 25 and contradiction < 25 |
| 6 | `Passenger` | everything else |

**This table is exhaustive by construction, and that is a property to preserve, not an
accident.** An earlier five-row version was not, and the gaps were found during
implementation: the vector `verification < 50, contradiction ≥ 50` matched no row at all — a
dev who argues with the output but never reads it, which is an ordinary pattern rather than an
unreachable corner — and so did `direction < 25, verification < 50, contradiction` between 25
and 50.

Two things close those gaps and both must survive future edits. First, `Backseat` exists as
its own row rather than folded into a neighbour: it is the most actionable vector in the
table, because it points straight at the verification manoeuvre, and burying it would hide the
one thing that dev should change. Second, **row 6 carries no condition at all.** That is what
makes it a true catch-all. Its predecessor carried `direction ≥ 25`, which is precisely what
opened the second gap. Do not "tidy" a condition back onto it.

Rows 3 and 4 read as single conditions because first-match-wins has already excluded their
counterparts: reaching row 3 means row 2 failed with `verification ≥ 50` true, which forces
`contradiction < 50`; reaching row 4 means row 3 failed, which forces `verification < 50`.

No profile is rendered until `direction`, `verification` and `contradiction` each have at least
4 assessable sessions — the same floor as the index. Until then the dashboard shows the axes it
does have and says the profile needs more sessions. Naming a profile off two sessions would be
the single fastest way to discredit the number.

`writing` deliberately does not gate the profile: a dev who delegates all the typing but sets
the target, reads the diff and argues with it is driving. Rendering mirrors the dev's language,
per the existing rule in `skills/learner/SKILL.md`; the identifiers above stay English.

## 5. The weekly brief — `skills/pilot/references/brief.md`

`pilot-brief.sh` also emits the brief trigger when `pilotCadenceDays` have passed since the
last one. It arrives as `additionalContext`, so Claude opens the brief **after** serving the
dev's first request, never instead of it.

Four movements, in order:

1. **Facts, no adjectives.** "9 sessions, ~2,400 lines written by me against ~180 by you, no objection in 6 of them, you named something from a diff twice." Numbers from `pilot.md`, quotes from `pilot-evidence.md`.
2. **A question, not a diagnosis.** "Tuesday you sent 6 prompts in 4 minutes — what was going on?" Deadline, fatigue, unfamiliar subject, or plain reluctance lead to completely different manoeuvres, and Pilot cannot guess which.
3. **One mechanism, once.** The single entry from `references/mechanisms.md` that matches the weakest axis, in two sentences. Not a lecture, and never more than one per brief.
4. **One manoeuvre, negotiated, with an expiry.** Written to the `Manoeuvres` block of `pilot.md`. The next brief opens on its verdict.

House rules, in the skill: never two live manoeuvres at once; no moralising; and "not now"
defers the brief without recording a failure. A brief declined twice in a row stops being
offered and says so once — from then on it waits for `learner pilot brief`. This does not touch
`pilotNudge`, which governs a live manoeuvre and is a separate consent.

### 5.1 `references/mechanisms.md`

The advice corpus. Each entry: mechanism, what it does, the observable that betrays it, the
counter-move. Sourced, so the brief cites rather than asserts.

| Mechanism | Effect | Observable | Counter-move |
|-----------|--------|------------|--------------|
| Cognitive debt | MIT Media Lab, 54 subjects, EEG: LLM writers showed the weakest neural connectivity and recalled ~17% of their own text at 24h, against ~46% unaided | `cl_lines` vs `dev_lines` | write the first draft yourself, let Claude critique it |
| Order of entry | Same study: unaided-first-then-LLM retained better than LLM-first | when in the problem Claude was opened | brain-first: never open Claude on a fresh problem |
| Metacognitive laziness | the more fluent the output, the less it is challenged — and over time the ability to judge it erodes | `contradiction` at 0, first draft accepted | predict the diff before reading it |
| Generation effect | self-produced material is retained better than read material | `writing` axis | write the signature or the skeleton yourself |
| Automation bias | an aid that is usually right stops being monitored | no objection across N sessions | one argued objection per session |
| Confidence without competence | confidence rises while competence stalls | drift between axes | this is the gap Pilot measures |
| Time pressure | less time means blunter delegation | high `burst`, low `pw_med` | name the deadline instead of absorbing it |

## 6. Manoeuvres and wiring

| Event | Script | Role |
|-------|--------|------|
| `SessionEnd` | `pilot-record.sh` *(new)*, timeout 15 | one `jq` pass → counters → `pilot-queue`. No repo required. |
| `SessionStart` | `pilot-brief.sh` *(new)* | queue non-empty and stale → "drain it in a subagent"; cadence elapsed → "open the brief". |
| `UserPromptSubmit` | `pilot-nudge.sh` *(new event for this repo)* | only while a manoeuvre is live: a one-line reminder. Never exit 2 (decision 11). |
| `PreToolUse` | `coach-gate.sh` *(existing)* | the `writing` manoeuvre is a tightened `coach delegate`. Nothing new to write. |

One manoeuvre per axis:

- **direction** — the nudge asks for the intended result plus one constraint when the prompt is vague (short, no code fences, no named file). Reminder only; the prompt still goes through.
- **verification** — before reading a diff, write down what you expect to be in it.
- **contradiction** — a quota of one argued objection per session; the brief reports on it.
- **writing** — an AI-free block, or a tightened coach scope, or a `fill` exercise on what Claude just wrote. This is the one axis where the existing exercise machinery fits.

Live manoeuvre state lives in `pilot.md` (not `TMPDIR`): unlike coach delegation, a manoeuvre
is meant to survive across sessions until its expiry.

## 7. Config

New keys, resolved by the existing `learner_config` layering:

| Key | Default | Meaning |
|-----|---------|---------|
| `pilotEnabled` | `false` | opt-in master switch (decision 12) |
| `pilotCadenceDays` | `7` | days between briefs |
| `pilotJudgeIntervalHours` | `24` | minimum gap between queue drains |
| `pilotNudge` | `true` | whether a live manoeuvre may speak on `UserPromptSubmit` |

`learner-config.sh` gains `pilot_enabled` and `pilot_int` helpers alongside the existing
`learner_coach_active` / `learner_int`, so the three new hooks share one resolution path.

## 8. Data files

All under `$CFG/learner/`, beside `memory.md` and `recap.md`, in the same hand-editable
markdown style.

- **`pilot-queue`** — append-only `key=value` lines, one per finished session; truncated after a drain.
- **`pilot.md`** — the dashboard. Three blocks: `Sessions` (`| Date | Repo | Dir | Ver | Con | Wri | Note |`, each axis `0`–`4` or `-`, `~` marking an estimate), `Index` (four axes 0–100 plus the profile), `Manoeuvres` (live constraint, axis, expiry, and the verdict once it expires).
- **`pilot-evidence.md`** — the quotes behind each score, grouped by date. Purgeable.

## 9. Privacy

Pilot reads every prompt the dev has typed, including in repos where Learner's quiz is
switched off. Therefore: opt-in and default off; `disabledPaths` honoured, so a session whose
repo is disabled is never queued; the transcript is referenced by path and never copied;
quotes are capped at 200 characters and purgeable with `learner pilot forget`; and the
judgement runs in a local subagent — nothing about it leaves the machine that Claude Code
itself was not already sending.

`skills/pilot/SKILL.md` states this in its own words at the top, and `pilot on` prints it
once before flipping the switch.

## 10. Infrastructure to change

- `install.sh` (lines ~119–144), `uninstall.sh`, `Formula/learner.rb` and `packaging/deb/build.sh` hardcode `skills/learner`. Generalise to a **list of skills** so a second one ships without a fifth copy of the same path.
- `hooks/hooks.json` and `hooks/settings.snippet.json`: three new entries, one of them on `UserPromptSubmit`, an event this repo does not wire yet.
- The reinstall dedup and the uninstall strip predicate, already anchored to Learner's own tree, must cover the new scripts.
- `test.sh`: the site guards and the hook-count assertions both move.

## 11. Testing

Following the existing `test.sh` style — POSIX `sh`, fixtures, no framework:

1. **Prompt isolation** — a fixture JSONL containing a `tool_result`, an `isMeta` line, a `<local-command-…>` wrapper, a `<command-name>` echo and two real prompts must yield exactly 2. A second fixture whose single prompt is a `<system-reminder>` block followed by a genuine sentence must yield exactly 1, with a word count covering only the sentence — this is the case the prefix filter got wrong (§3.1).
9. **Every counter pinned** — one literal assertion on the whole queue line, with only the transcript path substituted, so the field order and all thirteen values are fixed at once; the spec calls that line an interface, so it should be hard to change silently. Plus a fixture with three prompts inside one five-minute window, asserting `burst=3`, since a fixture whose prompts are further apart never runs the sliding window at all.
10. **The scratch-independence test must discriminate** — plant `$TMPDIR/claude-learner-<sid>.*` files carrying values that differ from the transcript's truth, then assert the queue line still carries the transcript's. Merely deleting files that were never created compares two identical runs and cannot fail.
2. **No repo** — `pilot-record.sh` in a directory that is not a git repo must still queue a line, with `repo=-`. This is decision 8 and it is the assertion that will catch a regression to Learner's usual early exit.
3. **Opt-in** — with `pilotEnabled` false, all three hooks are inert; nothing is written anywhere.
4. **No scratch dependency** — `pilot-record.sh` must produce identical counters with the `TMPDIR` scratch files deleted first, which is the race in decision 10 made into a test.
5. **`-` is not 0** — an index computed over rows containing `-` must equal the index over the same rows with those entries removed.
6. **Never blocks** — `pilot-nudge.sh` must exit 0 on every path, including with a live manoeuvre and a vague prompt.
7. **SessionEnd budget** — `pilot-record.sh` over a ~5,000-line fixture transcript must finish well inside its timeout.
8. **Quote or dash** — a scorer output asserting a numeric score with no quote is rejected by the format check.

## 12. Out of scope, deliberately

- **The capacity/fatigue axis** — "am I still able to do efficient cognitive work *right now*". Different timescale, different data (response latency, fine-grained timestamps, intra-session decay), different intervention. A clean extension once the habit axis is real, and the reason the data model keeps per-session rows rather than only an index.
- **Self-reported score compared against the measured one.** The confidence-without-competence gap already shows in axis drift; asking for a self-estimate adds a question to a product whose whole point is not asking questions.
- **Export.** `learner export` exists; wiring Pilot into it is a later, separate change.
- **Any comparison between developers.** There is no cohort, no baseline, and inventing one would be the fastest way to make the number mean nothing.

## Sources

- [CogniScore](https://cogniscore.fr/) — the questionnaire this inverts
- [MIT Media Lab, *Your Brain on ChatGPT: Accumulation of Cognitive Debt*](https://www.media.mit.edu/publications/your-brain-on-chatgpt/) · [brainonllm.com](https://www.brainonllm.com/) · [limitations](https://www.transparencycoalition.ai/news/learn-about-the-this-is-your-brain-on-chatgpt-study-results-limitations-risks-and-more)
- [UCL School of Management — AI and cognitive offloading](https://www.mgmt.ucl.ac.uk/news/long-reads-1-ai-and-cognitive-offloading)
- [APA Monitor — how AI is reshaping human skills and thinking](https://www.apa.org/monitor/2026/07-08/ai-job-skills-thinking)
- [Confidence Without Competence in AI-Assisted Knowledge Work](https://arxiv.org/pdf/2604.09444)
- [Effects of LLM Use on Critical Thinking Under Time Constraints](https://arxiv.org/pdf/2603.08849)
- [Claude Code hooks reference](https://code.claude.com/docs/en/hooks) — `UserPromptSubmit` exit 2 erases the prompt; `SessionEnd` shares a 1.5s budget; hooks for one event run in parallel
