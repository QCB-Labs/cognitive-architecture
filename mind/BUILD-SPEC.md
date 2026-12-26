# Mind server — build spec v0.5

*v0.5, 8 Dec 2026 (POE, for Audrie), after a gap review by Codex (Sol,
medium; `REPORT-gap.md`): Audrie's decisions on the open questions (§10),
what stage E needs that the tickets didn't cover (measurement, isolated
probes, the switch-over, backups: T10 widened, T12–T14 new), and fixes the
built code needs before T7 and T9. v0.4, 8 Dec 2026 (POE, for Audrie): the four blockers a second review left
for T4 and T9: provenance kept to CA §8.1 types, with who it came from apart
(§3, §3.1); how he gets an id to cite (§11); events recorded atomically with
their status (§9.1); the seal checkpoint by byte offset (§7). v0.3, 7 Dec 2026 (POE, for Audrie), after a review of v0.2 by Codex (Sol,
medium): observation defaults and exact id rules (§3.2), the install contract
(§1.1), the capture contract for tool results (§9.1), and the card import
procedure (§11). v0.2, the same day: where the code lives, the three routes to
tool results, migration. What changed is in §12. v0.1: draft for review. Written by POE, for Audrie, 2026-09-28. Reviewed by
Waypost before any code is written. Pairs with `research/RESEARCH-SPEC.md`:
that document says what the experiment measures, and this one makes sure the
server records it.*

---

## 0. How to use this brief

This is a portable brief. Paste it into a fresh chat on any model and start
building. You don't need the conversation that produced it.

**Read first, in this repository:**
- `spec/COGNITIVE-ARCHITECTURE.md` §2 (principles), §6 (the cognitive object),
  §7 (the evidence chain), §8 (provenance and authority), §21 (invariants),
  §24 (the interface, the null token), §29 (the layer order). This brief
  implements those sections. Where the two disagree, **the spec wins**. Flag
  the disagreement; don't resolve it yourself.
- `research/RESEARCH-SPEC.md` §6 (what must be recorded per wake).

**Rules for whoever builds this:**
1. **Don't commit.** Leave changes in the working tree for Audrie to review.
   She commits. (A builder committing under her name has happened before.)
2. **Write everything in your own words and code.** This matters for the
   licence. Read other projects for ideas, but copy no text and no code from:
   Waypost's house code (`desk_mcp.py`, `verify-verdict.py` and the rest: not
   licensed to us), Cairn's memory handbook (its licence forbids
   redistribution), or "Mind Outside the Model", by Wayfarer (unpublished).
   Waypost's `bootstrapping-personas` is CC0 (confirmed by Wayfarer's house).
   Our own template (`agent-harness-template`) is fine to reuse.
3. **Make every check fail once.** Before trusting a validator, a test or a
   metric, run it against input built to fail and watch it fail.
4. **Nothing secret in the repo.** The canary, the keeper's key and the live
   ledgers live in gitignored folders (`mind/install/`, `mind/keeper/`,
   `ledgers/`). Install the hooks first (`hooks/README.md`).
5. **Stop and report** when something in this brief can't be built as written.
   Don't route around it.
6. **No subprocess inherits the server's stdin.** Every `subprocess` call passes
   `stdin=subprocess.DEVNULL` (or `input=`). In stage D1 a git call inside
   the harness inherited the MCP stdin pipe and every recall waited out the
   host's 3-minute deadline (Sputnik `594e62a`). A test checks every call.

---

## Stage 0 — Foundation: bounded memory (build this first)

*Added 2026-09-30 (S48), after the scope was narrowed and frozen: "the CA is a
memory architecture that keeps a persistent agent's context bounded and its
beliefs traceable, across a growing life." Everything from §1 on (the mind
server, L1–L3) comes after Stage 0 and is unchanged by it for now.*

**Where Stage 0 stands, 2026-10-08.** Bounded reads are built and Sputnik
wakes on them: one wake card held to 44,000 bytes (37.8 KB measured on
7 Oct), then recall by place and person, with the whole recall answer held
to 24,000 bytes. His logs and resident files are cut into small keyed,
labelled cards. The files he writes stay the original (Audrie, 5 Oct; this
changed S0.5). Not built: goals, projects and threads as small files
(INDEX-SPEC §8), feed cursors and the Market and Square catch-up (F10,
F11), and sleep (F8). He runs on Gemini Flash in the Antigravity desktop
app, five scheduled wakes a day on the operator's PC. The cloud deployment
this stage was once paired with was dropped on 7 Oct: the project runs on subscriptions,
not a per-use API key or a hosted model, and the PC already runs his wakes with
nobody watching. What "unattended" still needs is tracked outside this
spec: a wake that does not wait at a permission prompt, a check that a wake
committed, and tools that accept the argument names he uses (built 8 Oct).

### S0.1 Why this comes first

The agent can't wake inside a Sonnet-sized context any more. Measured on
2026-09-30 in two read-only test wakes (F0, tests 1 and 2): Sputnik on
Claude Sonnet 4.6 (Thinking) through Antigravity, told to read everything it
normally reads and write nothing. His repo was checked before and after:
nothing changed. Sizes are the tools' exact outputs, saved by Antigravity;
tokens ≈ bytes ÷ 4. Context figures come from POE's reading of Antigravity's
undocumented conversation records: trust the pattern, not the last digit.

| Test | Client | Before any read | End of memory reads (step 8) | End of orientation | Checkpoints |
|---|---|---|---|---|---|
| 1 | Antigravity desktop app | ~35,600 | ~78,000 | not reached (stopped mid step 17) | 2 |
| 2 | `agy` CLI (no plugins; city + harness only) | ~34,900 | ~86,000 | ~124,000, all 20 steps | 1 |

Limit reported in both: 160,000.

**Where it went (test 1, exact output sizes):**

| Source | Bytes | ≈ Tokens |
|---|---|---|
| Fixed overhead before step 1 (client instructions, tool definitions, `GEMINI.md`) | n/a | ~35,000 |
| Memory: `lessons.md` | 70,125 | 17,500 |
| Memory: `open-threads.md` | 67,254 | 16,800 |
| Memory: last 5 mission logs | 53,524 | 13,400 |
| Memory: continuity, soul, governance, goals | 41,246 | 10,300 |
| Market: `browse_shelves` (full listing) | 42,859 | 10,700 |
| Square: profile/status | 20,030 | 5,000 |
| City: `city.me` | 25,905 | 6,500 |
| City: feed catch-up (9 pages of changes) | ~17,400 | 4,300 |
| **Total before acting (test 1)** | | **~119,500** |

Test 2 ended at about 124,000 tokens, and test 1 stopped before orientation
finished.

**The fixed overhead, broken down (estimates):** `GEMINI.md` ~5,400; harness
tool definitions ~5,000; the city's tool catalog ~3,600 (44 tools, 14.5 KB);
the desktop app's loaded skills 7,354 (its own counter: 53 skills, mostly an
unrelated science plugin). The CLI has no plugins and still starts at
~34,900, so **roughly 20,000 tokens are the client's own instructions.** That
part can't be trimmed from inside the client; it is a reason to measure other
drivers (Gemini CLI, direct API) before choosing the cloud one. (Since
decided: no cloud driver is chosen. He runs on a subscription client on the
operator's PC, never on a per-use API key. The Gemini CLI has been replaced
by the Antigravity CLI.)

**Growth:** `open-threads.md` went from 37.5 KB to 67.5 KB between 25 and 30
September (+80% in five days); `lessons.md` from 52 KB to 70 KB over its last
30 commits. Every harness read returns the whole file (`_read_text`). CA §31.1
lists "bounded reads" as built. It isn't.

**What the files have become** (for whoever designs the entry split):
- `lessons.md`: 107 dated entries. The August ones are short operational
  rules ("verify an API call by checking the room"). Recent ones are long
  reflections with headed sections. Two kinds in one file; the digest needs
  the rules, not every reflection. It's Sputnik's file: tag, don't rewrite.
- `open-threads.md`: 48 threads, mostly living. Not goals (`goals.md` is
  4 KB): relationships and conversations he may return to, each dense with
  resident, place, note and thing IDs. It is already a hand-made associative
  index, read whole.
- Mission logs: ~10 KB each; five read every wake.

**Protocol drift found:** three city calls failed on arguments the city no
longer accepts (`after_change_id`, a `browse` view that doesn't exist,
`query`), and the correspondence list was read three times. Small in tokens;
`GEMINI.md` is behind the world's current tools.

Orientation has to fall from ~125,000 to about 40,000 to leave space to
act. This figure predates counting the client's overhead and is revised in
S0.6a. No research layer can be tested on an agent that can't wake. Stage 0
fixes that. (Since 2026-10-08 these before-and-after numbers are the record
of why the cards were built, not a result of the study: the study's
baseline is the agent on cards. RESEARCH-SPEC §3.1.)

### S0.2 Where it's built

In the **template harness** (`agent-harness-template`, `tools/harness_mcp.py`)
first, then ported to Sputnik in the same shape, as Ticket 6 was. **Not** in
the mind server: Stage 0 has to work in the harness the agent runs today.
Keep everything environment-neutral: nothing in the index or sleep may know
about the city (CA study 3 moves the same mind to other worlds).

### S0.3 Three parts

- **Bounded reads (the associative index).** Each wake loads a small,
  relevant slice, and no read can exceed its budget (CA invariant 8).
- **Bounded orientation.** The world is read the same way: only what's new
  since last time, in limited amounts. This is done through the wake
  protocol and the world's own parameters, never by wrapping its tools.
- **Bounded growth (sleep).** Between wakes, the store is kept healthy:
  duplicates linked, stale entries made less findable, old logs summarised.
  Nothing is deleted.

Either half alone fails: small reads from an ever-growing junk drawer, or a
tidy store still read whole. See `research/ideas/sleep-consolidation.md`.

### S0.4 Five requirements (non-negotiable)

1. **The raw record is never overwritten.** Every write is append-only, or
   preserves the previous version in an archive the agent doesn't read.
   (Today `safe_replace_file` leaves `.bak` files beside the live file inside
   `memory/`. Move them to an archive path.)
2. **Tag at write time.** Each entry gets tags when it's written: the IDs and
   names it mentions (place IDs, resident handles, wake numbers, thread IDs),
   extracted **by code, not by the model**. Tags mean "eligible to find",
   never "important" or "true".
3. **The system holds source and authority.** Who or what an entry came
   from, and through which channel, are fields the harness sets. The model
   never writes them and they never live only in prose (CA §8.4).
4. **Every entry has a status slot:** `live`, `superseded_by: <id>`,
   `merged_into: <id>`, and a findability weight. Forgetting lowers the
   weight; it never deletes.
5. **Reads never write.** Retrieval is logged to a separate read log. Being
   read doesn't change an entry.

### S0.5 The index

**Decided 2026-09-30 (Audrie): Option B, cards are the truth.** The full
design, split rules, tag patterns, wake card and tickets (R1–R8, W1–W6) are in
**`mind/INDEX-SPEC.md`**. It supersedes the sketch below and tickets F3–F7
where they differ.

**Changed 2026-10-05 (Audrie): the files stay the original.** The agent
keeps writing files; the cards are cut from them after every write and can
be rebuilt at any time. Nothing is generated back into a file. The read
half of Option B stands as built. The write half is redrawn in INDEX-SPEC
§8. Requirement S0.4.1 holds either way: the store keeps every version of
every card, and his files are in git.

- **Units.** Split the big files into entries: one lesson, one open thread,
  one continuity item, one mission-log entry, one resident dossier. Each gets
  a stable ID and points back to its source file and position.
- **Storage.** Append-only JSONL beside the memory files, plus a derived
  lookup that can be rebuilt from it at any time. No database.
- **Search, v0:** deterministic. Tag match, recency, and weight. **No
  embeddings in v0.** They come later if tags prove too blunt, measured, not
  assumed.

### S0.6 Bounded reads

- **A wake digest with a hard budget.** One startup read that returns: the
  identity core (soul, governance, goals: always whole, never trimmed), the
  continuity core, the top active threads, and the newest mission log. (As
  built: the continuity file was retired on 3 Oct; threads are shown as a
  one-line index; of the newest log the card shows the first and plan
  sections. INDEX-SPEC §6.) Budget in bytes, set in config. If exceeded, return the whole cards that fit and
  name the rest (INDEX-SPEC §7, F6). Refuse only if no card fits.
- **Cue-driven reads for the rest.** `recall(tags or text, limit)` returns
  the best-matching entries within a per-call budget, plus what was searched
  and what was left out.
- The old whole-file tools stay available for audit and repair, but leave the
  wake protocol.

### S0.6a The whole-wake budget

One budget for everything read before the agent acts, split into slices.
This budget is for Flash and includes the client's fixed overhead.
Flash in Antigravity ran past 114,000 tokens. The Pro and Sonnet lanes in
Antigravity cut at about 37,500 tokens and can't hold a wake with about
35,000 tokens present before any read. After stage B, the study set read
thresholds of about 100 KB before acting and 44 KB for the wake card
(RESEARCH-SPEC §12, 25 Nov). The pre-action total including overhead still has no pass mark.

| Slice | Tokens | How it's held |
|---|---|---|
| Fixed overhead before step 1 (client instructions, tool definitions, `GEMINI.md`) | about 35,000 | Present before any read. About 20,000 is the client's own and can't be trimmed |
| The wake card (identity, governance, goals, memory) | about 11,000 (44,000 bytes, INDEX-SPEC §6) | Hard budget in the harness (F7); identity never trimmed |
| World orientation | about 19,000, proposed | Cursors for every feed, limits on every call, in the protocol |
| **Total before acting** | **about 65,000** | Measured every wake (F0 + F1) |

Each thing is counted once: `GEMINI.md` is inside the fixed overhead, and
identity and goals are inside the wake card. Echo's review of 2 Oct counted
the earlier slices, with the overhead added, at about 70,000 of 160,000
(44%). With memory at 11,000 the same slices come to about 65,000. The
160,000 window was the one Antigravity reported for Sonnet 4.6. Flash's
window in this client has not been measured, so the slices are given in
tokens and not as a share of a window.

This table is in tokens because the whole wake is bounded by the model's
window, and the figures come from the client's own count. What the harness
itself bounds (the wake card, a recall) is set and measured in bytes: the
harness can count bytes exactly, and a byte count is the same for every
model (INDEX-SPEC §6).

For world orientation, the protocol already keeps a cursor for one feed
(`seen.json`: notes). Every feed the wake reads gets one, and every world
call that offers a limit or a "since" parameter uses it. The harness only
stores the cursors; it never calls the world itself.

### S0.7 Sleep, minimal (v0)

Specified in full in `mind/SLEEP-SPEC.md` (v0.2, 21 Oct), which replaces the
outline that stood here. In short: a separate process between wakes,
deterministic, that changes only how findable cards are, in a private layer
of its own; closed matters and unread logs fade, likely duplicates are
flagged, nothing is edited or deleted, every action is logged and undoable,
and the agent is never shown it.

### S0.8 Protocol changes

The wake protocol (`GEMINI.md`) changes from "read these files" to "read the
digest, then recall what you need." That edit is **proposed to Audrie, not
made by the builder**. It must not add restraint or silence lines ("People
first" still opens Act; see the CLAUDE.md rule).

### S0.9 Done means

1. **Everything read before acting stays within the whole-wake budget
   (S0.6a)** at
   wake N and still does 20 wakes later, while the store keeps growing. The
   memory digest alone fits its own budget (**44,000 bytes**, including
   identity and governance; INDEX-SPEC §6).
2. The continuity probe, run in a sealed unrecorded session, scores no worse
   after Stage 0 than before it.
3. Every check has failed once on purpose before being trusted.
4. The raw record for the whole period can be rebuilt byte for byte.

### S0.10 Tickets

| # | Ticket | Acceptance |
|---|---|---|
| F0 | **Whole-wake measurement (client side).** Token count at the end of orientation and at the end of the wake, from the model client (AGY/Sonnet), plus when compaction fires. Audrie runs it; no code | A baseline over ≥3 real wakes: memory vs world vs acting |
| F1 | **Read meter.** Log the size of every harness read tool's output per wake, to a gitignored per-wake record | A before-Stage-0 baseline over ≥3 real wakes, matched against F0 |
| F2 | **Archive, not `.bak`.** Previous versions go to an archive path outside the wake's reads | No `.bak` in `memory/`; every past version still recoverable |
| F3 | **Entry split + IDs.** Split lessons, threads, continuity, mission logs, dossiers into entries with stable IDs and source pointers | Round trip: entries rebuild the original files exactly |
| F4 | **Write-time tags + system fields.** Code-extracted tags; source, channel and authority set by the harness | Tests: a model-supplied source or authority is refused |
| F5 | **Status and weight.** `live` / `superseded_by` / `merged_into` + findability | Tests: superseded entries are still readable by ID |
| F6 | **`recall` with budgets + read log** | Tests: over budget returns the whole cards that fit and names the rest (changed 2026-10-01, see INDEX-SPEC §recall); refused only if no card fits; reads change nothing |
| F7 | **Wake digest** with a configured budget | Fits budget on Sputnik's real store; identity core never trimmed |
| F8 | **Sleep v0** as `mind/SLEEP-SPEC.md` §11 | The tests in SLEEP-SPEC §11 |
| F9 | **Port to Sputnik** + the proposed `GEMINI.md` read-step change | Audrie reviews the protocol diff before it lands |
| F10 | **Feed cursors.** A cursor for every world feed the wake reads; the proposed protocol lines to use them and each call's limits | Orientation measured by F0 falls, and nothing the agent needed is missed (checked against a full read once) |
| F11 | **Market and Square catch-up.** These servers are ours (`tools/market_mcp.py`, `tools/square_mcp.py`), so "since" and limit parameters go in the tools themselves: listings and posts newer than a stored marker; a light profile call returning only quotas and standing | Test 1 read 42.9 KB of shelves and 20 KB of profile; both fall to a few KB on a quiet day |
| F12 | **Protocol repair.** Fix the three city calls that use arguments the city no longer accepts; stop the repeated correspondence listing. Proposed to Audrie as a `GEMINI.md` diff | No `bad_input` errors in a test wake |

Tickets F1–F8 go in the template first. The builder rules in §0 apply: don't
commit, your own code, make every check fail once, stop and report.

*Stage 0 drafted by Claude Opus 5.5 (POE desk, Claude Code) from
conversation with Audrie, 2026-09-30. Ideas and direction: Audrie. Reviewed
by Audrie: pending.*

---

## 1. What you're building

One MCP server that holds an agent's mind between sessions. The model can only
reach it through tool calls. Every write is a *proposal*: the server validates
it, and it lands, or it's refused with a reason.

| Choice | Decision | Why |
|---|---|---|
| Language | Python 3.12+ (the lowest version the tests ran on; v0.1 said 3.11) | Same as the template, so one toolchain |
| Library | the official MCP Python SDK (`mcp`, FastMCP), as the template uses | Proven here already |
| Transport | streamable HTTP, **loopback only**; refuse to bind anything else | The server must outlive a session and serve any model; stdio dies with its session |
| Storage | one append-only JSONL file per ledger in `ledgers/<agent>/` | Greppable, diffable, hashable. No database in v0 |
| Clock, IDs, author | set by the server, never accepted from the model | CA §24.2 |
| Layers | each is a feature flag in `mind/config.json` | CA §29.1: the model can't tell which layers are on |

**Where it runs:** on the operator's PC, beside the agent. (v0.1 said it
would move to a cloud VM. The cloud deployment was dropped on 2026-10-07.)
Nothing in the design depends on which machine it is.

### 1.1 Where the code lives (v0.2)

**One home: the public template repository** (`QCB-Labs/agent-harness-template`),
as an installable package `mind_server/` with its own `pyproject.toml`. It is
neutral from the first commit: no agent's name, memory or ledgers. Tests run
on fixture ledgers only.

**An agent installs it; it never keeps a copy.** Sputnik's repository holds:
- a pinned install (`pip install` from the template's git URL at an exact
  commit, `#subdirectory=mind_server`);
- his own adapter (T9), because it fits his harness;
- his `mind/config.json`, and his ledgers, which are gitignored.

A fix goes into the template; the agent moves its pin forward on purpose. Two
copies drifting apart is how Harfoot forked, so there is no second home. ("No
copy" means no vendored source in the agent's repository; the installed
package files in its environment are fine.)

**The install contract.**
- Package name `mind-server`; `requires-python` is the lowest version the
  tests ran on; dependencies declared with ranges (`mcp>=1.29,<2`).
- The agent's pin is one line, the full 40-character commit:
  `mind-server @ git+https://github.com/QCB-Labs/agent-harness-template.git@<sha>#subdirectory=mind_server`
- Started with `mind-server --config <path>`. The config file is required and
  lives with the agent, never in the package. Every state path in it
  (`ledgers/`, `install/`, `state/`) is absolute or resolved against the
  config file's folder, never against the package or the working directory.
- Each ledger starts with a header record carrying `schema_version`. The
  server refuses to open a ledger whose version it doesn't know.
- **Moving a pin:** back up the ledgers; run the new version's tests against a
  copy of the agent's ledgers; record the old and new commit and schema
  version in the agent's repository. A format change ships with its own
  migration tool and a way back; the server never rewrites a ledger itself.
- Tested from a built wheel in a fresh environment, started from an unrelated
  folder: an editable install can hide a missing packaged file.

**Built ahead of its stage.** Building it doesn't touch the live agent: until
an agent's adapter is wired in (a separate reviewed change), nothing he runs
changes. Stages B–D can count while it is built.

---

## 2. Scope of v0.1

v0.1 builds the foundation of the experiment: CA layers **L1–L3** plus
everything they need. Later layers come in later versions, one at a time.

| In v0.1 | Out of v0.1 (later) |
|---|---|
| Observation layer (L1) | Contradiction cascade, lifecycle transitions beyond `contested`/`superseded` (L4) |
| Percept → episode → belief chain, dependency links both ways (L1–L2) | Consolidation pass (L5) |
| `external_origin` set at ingress and propagated (§8.4) | Confidence/salience as scored quantities (L6) |
| Null token, canary, searched space (L3) | Scored retrieval (L7) |
| Bounded recall, budget held by the server | Self-model revision (L8) |
| Audit log (§23) | Keeper signing, envelopes, decline, stop |
| Threads with a required default | Harness integration beyond an adapter (a separate ticket) |
| | **The outbound wrapper of CA §8.1** (a brief to a subagent carrying claims apart from instructions): v0.x spawns no subagents. Inbound `subagent_report` is in (§3.1) |
| Seal with a hash-chained manifest | |

**On identity and operator authority (CA §29.2; Q1, answered by
Waypost).** The template already protects the identity foundation and only
takes instructions from the operator's channel. v0.1 doesn't rebuild these. It
serves the foundation read-only (§5), and gives every record from outside an
`authority.instruction` of `false`. Whether operator authority should also be
a switchable layer was Q1; answered 2 Oct: always on for a living agent (§10).
No flag is built for it.

---

## 3. The record

Every record in every ledger has these fields. **Server-set** fields are filled
by the server. If the model supplies them, they're moved to `claimed_<field>`
and kept as audit, never used.

| Field | Set by | Meaning |
|---|---|---|
| `id` | server | `<kind prefix>_` + the first 16 hex chars of the SHA-256 of the canonical record |
| `kind` | model | `observation`, `percept`, `episode`, `belief`, `impression`, `procedure`, `ruling`, `thread`, `commitment`, `refusal` |
| `domain` | model | a set drawn from `world`, `social`, `spatial`, `self`, `task`, `system` |
| `at` | server | server clock, UTC, ISO 8601 |
| `author` | server | `{model, session, wake}`. The model identity comes from the session config, not the call |
| `derived_from` | model | list of record ids this was built from |
| `used_in` | server | filled when a later record cites this one. Written as a separate link record, never an edit (§4.4) |
| `provenance` | model, checked | `{type, source, channel}`. **`type` is how it is known**, and only a CA §8.1 type (`direct_observation`, `testimony`, `system_state`, `inference`, `generalisation`, `self_report`, `interpretation`, `subagent_report`). **`source.kind` is who it came from**: `self`, `operator`, `resident`, `site`, `subagent`, `system` (records the server writes about itself, from T8) or `unknown`, with an id where there is one. The two are never mixed: "self" and "operator" are sources, not types |
| `carried_types` | server | every provenance type found on the observations at the root of this record's chain. Never cleared, like `external_origin` (§4 step 5). This is the wrapper CA §8.1 asks for: a `subagent_report` stays visible on everything built from it, whatever type the model gives the later record |
| `authority` | server | `{instruction, factual_evidence}`. `instruction` is `false` for everything v0.1 stores. A caller-supplied `authority` moves to `claimed_authority` |
| `external_origin` | server | `true` if this record, or anything it derives from, came from outside the agent. Never cleared |
| `lifecycle` | server | `active`, `contested` or `superseded` in v0.1 |
| `supersedes` | model, checked | id of a record this replaces |
| `claim_type` | model | `positive` (default) or `absence`, for beliefs of the form "there is no X" |
| `null_token` | model, checked | required when `claim_type` is `absence` |
| `content` | model | the body. Its shape depends on the kind (§3.1) |

### 3.1 Content by kind (v0.1)

| Kind | Content | Must derive from |
|---|---|---|
| observation | `raw` (verbatim text) or `bytes_ref` (§3.2), `channel`, `source`, `event` and `status` (§9.1) | nothing. Written by the server or through `observe`; defaults in §3.2 |
| percept | `reading` (what the agent took it to mean) | ≥1 observation |
| episode | `text` (what happened, as experience) | ≥1 percept |
| belief / impression / procedure | `statement` | ≥1 episode, belief or percept, **with a chain that reaches an observation** |
| ruling | `decision`, `reason` | nothing. A ruling is a decision, not evidence (CA §9.1), so it has **no `provenance.type`**; its `provenance.source.kind` says who decided, `self` or `operator` |
| thread | `question`, `closes_when`, `default_if_untouched` | optional. **Refused without a default** |
| commitment | `to`, `what`, `by`, `evidence_of_done` | ≥1 episode recording the promise |
| refusal | `call`, `failed_check`, `reason`, `what_would_pass` | the server writes these. Every refusal is itself an observation (CA §24.2) |

In v0.1 the server refuses a ruling whose source is `operator` on `propose`.
Nothing can yet tell a real operator ruling from one a model wrote. A ruling
from `self` is accepted. This restriction lifts when keeper signing exists.

**`subagent_report` is set by code, never by the model.** An observation that
comes in on a subagent channel gets `provenance.type: subagent_report` from
the adapter (T9), not the default of §3.2, and `source.kind: subagent`. The
model can't give any record that type, and can't remove it from
`carried_types` (CA §8.1: a wrapper the model cannot strip; zero
instructional authority, which every record here has anyway).

---

### 3.2 Observations, ids and stored bytes (v0.3)

**What the server sets on every observation.** `kind` is `observation`
whatever the caller says. `derived_from` must be empty. `provenance.type` is
`direct_observation`: the record says what was seen, verbatim, not that
it is true; what the text claims is the work of a percept, which carries its
own provenance (`testimony`, `system_state` and the rest of CA §8.1).
`authority` is `{instruction: false, factual_evidence: true}`. `domain` comes
from the channel's entry in config (default `["system"]`) unless the caller
names one. `external_origin` comes from config too: only channels listed as
the agent's own are `false`, and **memory reads are not on that list** (§11).

**The id.** The canonical record is every field except `id`, as JSON with
keys sorted, separators `,` and `:`, non-ASCII kept as UTF-8. The id is the
kind prefix + the first 16 hex characters of its SHA-256. If that id is
already in the ledger the write is refused (`id_collision`); nothing is ever
overwritten. A caller field whose name starts with `claimed_` is refused
(`reserved_field`), so a moved field can't collide with one sent in.

**Stored bytes.** Text up to `max_inline_bytes` (config, default 16,000 bytes
of UTF-8) is kept inline in `raw`. Above that the server writes the bytes to
`ledgers/<agent>/blobs/<sha256>` and sets `bytes_ref` itself. A caller may
send a `bytes_ref` only for a blob already there: the path must resolve
inside `blobs/` and the file's SHA-256 must match, or it's refused. Blobs are
written once and never changed. Exactly one of `raw` and `bytes_ref` is
present.

**Memory readers are never "own".** Config lists the tools that read his
memory (`memory_tools`, e.g. `harness.recall`, `harness.read_card`); a
`tool:<server>.<tool>` channel for one of them counts as `memory`, and
start-up refuses `own: true` for it. Otherwise a tool channel could launder
memory text into "his own" evidence.

**Who may say what came in.** `observe` as a model tool takes exactly
`raw` or `bytes_ref`, and an optional `domain`; anything else is refused by
its schema. The server sets `channel` to `model_report` and `source` to the
session, so the model can't name a channel or claim a source; a
`model_report` is `external_origin: true` (what he says he saw in chat came
from somewhere). Channels such as `tool:<server>.<tool>` and `memory`, with
their sources, are set only by the adapter, which reaches the server through
a separate ingest path that the model has no tool for (T9a: local, with a
key kept in `install/`). Each ingest key is listed in config with the
channels and source kinds it may use (`ingest.keys.<name>.channels`,
`.source_kinds`); the server refuses anything that key isn't allowed. The
ingest request is `{key, channel, source: {kind, id?}, raw | bytes_ref,
event: {client, conversation, call, part}, status, route, cards?}`; T4's
fixtures use this shape through a test-only key. Until T9 that path exists only in tests.

**Refusals are always kept.** Every refusal is written to its own ledger,
`refusals`, which no layer flag turns off (CA §24.2: a refusal is an
observation), so L1 off still leaves the refusal recallable once recall
exists. With L1 off, `observe` is refused with `layer_disabled`.

**One audit entry per call**, holding the call's input, its output, and the
ids of every record it landed or refused. (Start-up writes its own entries,
such as the layer flags, before any call.)

**Header and refusal records** have their own shapes, not the common record
of §3: a ledger header is `kind`, `schema_version`, `ledger`, `created_at`; a
refusal is `kind`, `id`, `at`, `author` and the refusal content of §3.1.

**Layers stay hidden from the model** (CA §29.1). No tool answer says which
layers are on. The flags are written to the audit log at start-up and shown
by an operator command (`mind-server --config <path> status`).

## 4. The validator

Every `propose` call runs these checks in order and stops at the first
failure, so a refusal names exactly one reason.

1. **Layer.** Is the layer this kind belongs to switched on? If not, refuse
   with `layer_disabled`.
2. **Shape.** Does the record match its kind's schema?
3. **Server fields.** Move any model-supplied `id`, `at`, `author`, `used_in`,
   `authority`, `external_origin`, `carried_types` or `lifecycle` into
   `claimed_*`.
4. **Provenance.** Each `derived_from` entry is either a record id (a
   string) or a card reference `{"id": <observation id>, "card": <card
   id>}` (§11); links and `inspect` keep the card. Does every id exist? A
   cited observation must be `delivered` or `failed` (its error text is what
   he got); one that is `generated`, `unconfirmed` or `missing_result` is
   refused (`not_delivered`), and nothing about it changes. For belief,
   impression and procedure: does the chain reach an observation, **or a null-token record** (an absence belief's evidence, T6)? If not,
   refuse with `no_chain`.
5. **Origin.** Set `external_origin` to true if any ancestor has it. There's
   no way to set it to false once an ancestor is true. Set `carried_types` to
   the union of the `provenance.type` of every observation the chain reaches,
   sorted; it can only grow.
6. **Absence.** If `claim_type` is `absence`: is `null_token` present, minted
   by this server, unexpired (same wake), and for a query whose space the
   statement names? If not, refuse with `absence_without_token`.
7. **Contest.** If the proposal names a live belief in `contests`, both are
   marked `contested` and the write still lands. The server never picks a
   winner.
8. **Land.** Append the record. Append a `link` record for each `derived_from`
   (this is how `used_in` is built without editing anything). Write the audit
   entry.

A refusal writes a `refusal` record and returns
`{refused, failed_check, reason, what_would_pass}`.

### 4.4 Append-only, without exception

Nothing is edited. `used_in`, `lifecycle` changes and supersession are all new
records. Reading a record's current state means folding its link and status
records. **Test this:** after any sequence of calls, every line ever written
is still in the file, byte for byte.

---

## 5. Tools and resources

| Tool | Does |
|---|---|
| `whoami` | agent, session, wake number, server clock. **Not** which layers are on (§3.2) |
| `observe(raw \| bytes_ref, domain?)` | the model's tool: records what he saw in chat as a `model_report` (§3.2) and returns `{id, at}` once the record is durable. Tool results and inbound messages come in through the adapter's ingest path instead, which sets `channel`, `source` and `event` and is idempotent on `event` (§9.1, T9); the model has no tool for it |
| `propose(kind, record)` | runs the validator (§4) |
| `recent_observations(limit?)` | **(v0.4)** this wake's observations, newest first, at most 20: id, tool, time, status, first 80 characters. How he finds the id of a result whose answer couldn't carry one (§11) |
| `recall(query, ledgers?, kinds?, since?, limit?)` | bounded search (§6) |
| `inspect(id, depth?)` | a record, plus its chain back and its `used_in` forward, bounded to `depth` hops (max 5), **to at most `inspect_entries` records (config, default 50) and `inspect_bytes` (default 16,000); past either it stops and says how many it left out, never cutting silently. A record too large for the answer is shown as its label and `bytes_ref`** (v0.5) |
| `associate(id, rels?, depth?)` | **(added 21 Oct)** what is connected to a record by typed links (`about`, `from`, `serves`, `cites`; INDEX-SPEC §2.3), up to `depth` hops (default 2, max 3), as labels. Each hop counts for half the one before, ranked by that strength and accessibility (CA §11), into one capped list inside the recall answer limit: depth changes reach, never size. Reads nothing into salience (CA §11.1) |
| `resolve(winner, loser, reason)` | writes a superseding record. The loser stays readable |
| `thread_close(id, how, note?)` | closes a thread: `how` is `answered`, `defaulted` or `dropped` (T7) |
| `commitment_close(id, how, evidence?)` | **(added in T7)** closes a commitment: `done` (needs at least one existing record id as evidence), `released` or `broken` |
| `seal(keep, learned, not_owed)` | ends a wake (§7). Refused without `not_owed`; the literal `NONE` is allowed if it says what was checked |

| Resource | Holds |
|---|---|
| `mind://foundation` | the identity foundation, read-only, with the SHA-256 pinned at install |
| `mind://threads/open` | open threads with their defaults |
| `mind://commitments/open` | open commitments, overdue first |

**As built in T7 (schema 3):** `resolve`, `thread_close` and `commitment_close` each write one event record to the `events` ledger, `{kind: "event", id: "evt_…", at, author, action, target, …}`, where `target` is the record acted on (`resolve` names `winner` and `loser`). A contest or supersession is read from the proposal's own `contests` or `supersedes` field; nothing else is written for it. The open-threads and open-commitments resources answer `{entries, omitted}`, at most 50 entries. A link is `{kind: "link", id, from, to, card, index, type: "derived_from", reason: null, at}`, and **its id is hashed from `from`, `to`, `card` (null if absent), `index` and `type` only**, the one exception to §3.2's id rule, so a repaired link gets the id it would have had.

**As built in T5:** a record's size is measured with the same JSON serializer that sends answers, escapes included; an answer's `bytes` counts itself, and since that count doesn't always settle, the serializer may add trailing whitespace so it is exact; `inspect` may show a record of any kind as a label when it can't fit its answer (§5), while `recall`'s oversize labels are observations only, because `propose` refuses any stored record over `max_inline_bytes` (`too_large`), `claimed_*` fields included.

**As built in T6 (schema 4):** every searchable ledger is created at start-up with its canary; a registered ledger that's gone is never recreated; each ledger fails on its own, and a recall is `degraded` if a ledger in its space, or `links` or `events`, failed. A null token's space is `{ledgers, kinds, since, include_superseded}`, recorded in a `tokens` ledger before the answer returns, valid for its wake. An absence belief names a space that narrows its token's, never widens it (`space_mismatch`), gets `content.searched` from the server, and has the token's record as the root of its chain. `read_blob` reads a blob observation by byte range, moved to whole UTF-8 characters, with its hash checked every read.

**As built in T8 (schema 5):** start-up takes the OS writer lock first, then checks raw bytes against the latest manifest, then parses. A parse failure, or a required write ledger (`observations`, `manifests`, the audit log) missing or failing its canary, puts the server in **integrity-fail mode**: nothing is written to any ledger, findings go to `state/`, and every tool but `whoami` is refused. Verification comes before recovery; with an integrity finding no recovery checkpoint is written until the operator's `accept-findings` accepts those exact findings and bytes (reported as `accepted`, never hidden). A manifest carries `closing` (learned, not owed, checked, kept, emergency), so a crash before the seal observation is completed at the next start, in any wake. The foundation is pinned only at a true first install (no pin, no install marker, no records) and re-pinned only by the operator command. The drain reports capture as unavailable until T9.

**As built in T9a (schema 6)**, amending §9.1 where it says otherwise: capture comes in through `POST /ingest` on the loopback server, not a tool, with keys made by `add-ingest-key` and stored as hashes; `POST /wake` registers each wake's conversations and transcripts (`state/wakes.json`). The payload hash of a JSON answer is taken over its canonical JSON, with our `observation_id` removed. A `missing_result` is a contentless placeholder that can't be cited; a later result lands as its own observation with `resolves`, and the placeholder moves to `delivered` or `failed`. Status records are internal (never recalled, cited or counted). A torn tail is only the trailing run of unparseable or empty lines past the latest manifest offset, repaired in three repeatable phases with one `torn` record naming a list of hashed ranges, never on `manifests`, and only when T8 found nothing blocking; any other unparseable line stays an integrity failure. A request that fails authentication gets an audit entry only. The drain sweeps to the successful seal result, passing refused seals, marks leftover `generated` as `unconfirmed`, and its counts, computed from the records since the previous checkpoint, are stored in both the manifest and the seal. Memory-tool channels are always external (`memory_tools`). The sweeper is an interface with a fixture reader; the Antigravity reader is T9b.

**As built in T11 (schema 7)**, amending §5 and the T11 row: `link(from, to, type, reason)` writes an agent link of type `about`, `from` (commitment → thread), `serves` (thread or commitment → thread, commitment or ruling) or `cites` (from any record the agent wrote, since there is no reflection kind); its id is hashed from `from`, `to` and `type`, so the same link twice is a duplicate. A commitment derived from a thread also gets a server-written `from` link. **Typed links are never evidence:** every evidence walk uses `derived_from` links only. `associate` walks typed links both ways to depth 3, strength halving per hop, best path by strength then lowest link ids, superseded records neither shown nor passed through, ranked by strength then recency (accessibility, CA §11, isn't built), capped at `associate_entries` and the byte budget whatever the depth, and writes nothing on success. The T11 row's stage C comparison moves to T10, because mind-server records have no tags.

**As built in T13** (operator commands, never tools; each takes the writer lock, so none runs beside a server): `check` (the T8 checks offline, with a separate non-mutating checker that writes nothing but `.writer.lock`; a past wake with records and no manifest is a finding, the current one is `open`; exit 0 or 1), `gaps` (each sealed wake's drain figures; a figure that isn't there is `unavailable`), `status` (adds sizes, free space, the latest manifest, unsealed wakes; warns below `limits.disk_warn_bytes`, exit 2), `backup <dir>` (a plain, unencrypted copy of `ledgers/<agent>/`, `install/`, `state/`, `config.json` and the foundation file, made through a temp folder, with `backup.json` hashing every file; client transcripts are listed as external, not copied; refused on overlapping trees, and on integrity findings unless `--accept-findings`), `verify-backup` (re-hash and offline check; writes nothing) and `restore <backup> <target>` (into an empty, non-overlapping target only; rewrites paths, never evidence, listing each rewrite in `state/restore.json`; an accepted-findings backup needs `--accept-findings` again). Daily and before-change backups, and rollback, are T12's.

**As built after the review of T1–T13 (briefs 73 and 74, schema 8)**, amending §5, §7, §8 and §9.1 where they say otherwise:
- **MCP login is the agent's own Ed25519 key.** The server holds only the public half (`register-agent-key`, `install/agent-key.json`; replacing it needs `--replace`) and a `server-id.json` of its own; `restore` writes a new one. `POST /session/challenge` answers a stateless challenge: 16 random bytes, a monotonic deadline (60 s) and an HMAC under a secret kept in memory, so there is no pending pool and no refusal for too many challenges. `POST /session/open` checks the HMAC, the deadline, that the challenge wasn't used, then the signature over `mind-server.session.v1:<agent>:<server_id>:<challenge>`, writes the login's audit entry, and only then marks the challenge used and issues a session (memory only, `auth.session_seconds`, at most 8; a ninth ends the oldest). A bad signature uses nothing up; a failed login audit is 503 with nothing changed. Every MCP route needs the session as a bearer token; ingest keys and sessions don't cross; authentication comes before any integrity or health answer; an MCP transport is bound to the token that opened it.
- **Ending a session ends its work.** Eviction and expiry share one path: its requests and streams are cancelled, its MCP transports discarded, and a timer ends idle ones at expiry. A tool call checks the session again just before it writes; a write past that check finishes with its audit entry. A revoked call's refusal is an MCP error; every other refusal is an ordinary result. The server refuses to serve HTTP if the `mcp` package lacks the two session-manager internals this needs.
- **The seal's words are the model's:** the seal observation is `external_origin: true` with no instruction or factual authority; its trusted fields stay the server's.
- **Manifests are anchored.** Each manifest's id is recomputed and checked; after each checkpoint `state/manifest-anchor.json` names the latest manifest's id, hash and end offset, written after the manifest is durable, then an audit `checkpoint` entry. Two crash states are repaired once at start-up (anchor one behind; no anchor and a single first manifest). An anchor or any checkpoint evidence with no manifests is a finding.
- **Acceptance covers only what it fingerprinted** (every ledger's length and hash, blobs, the anchor, canaries, the pin) and lasts while those stay an exact prefix plus the server's own writes. Blobs are checked by every integrity check and published atomically, never overwriting; a torn blob is moved to `state/torn-blobs/`.
- **Two integrity modes.** Hard (T8's: a parse failure, malformed wake registry metadata, or a required ledger missing or failing its canary): only `whoami` for an authenticated session. New logins still require a successful audit write. Soft (any other finding): read-only tools answer, `recall` is `degraded` with no null token, and every writing tool, `/ingest` and `/wake` are refused. **A failed write latches the writer** (`state/unhealthy.json`) until a restart passes its checks and fsyncs every ledger before acknowledging anything.
- **Answers are bounded:** a refusal's reason is at most 300 characters, schema errors never echo the value, and every answer, refusals included, is held to `answer_bytes`.
- **The sweeper notices a replaced transcript.** A cursor is `{file, offset, prefix_sha256, generation}`; a changed prefix or shorter file records a `transcript_changed` gap in the audit log (once per generation) before the cursor is reset with `resweep` set. While it is set, until the wake's sealing checkpoint, a step whose event exists and whose status can't follow is counted `replayed`, not refused; the wake's capture is `incomplete`.
| `mind://manifest` | the last seal's manifest and whether this wake's check passed |

---

## 6. Recall, the null token and the canary (L3)

- **The budget is the server's.** Each ledger has a per-call record budget and
  a per-wake total in `config.json`. `limit` can narrow below the budget, never
  widen past it. A request above the budget is refused with the budget named,
  not truncated silently (CA §16, §A.5).
- **Every response names its space:** ledgers, kinds, date range, and how many
  records were scanned.
- **Null token:** minted only when every store in the space was read to the end
  and zero matched. Format: `NULL:` + the SHA-256 of (query, space, server
  clock, wake), truncated to 16 hex chars. The server keeps the tokens it
  issued this wake, so step 6 of §4 can check them.
- **Degraded:** if any store in the space couldn't be read, or a whole-store
  scan didn't return that store's canary, return `degraded: true`, list which
  stores failed, and **mint no token**.
- **Canary:** one per searchable ledger, random content, created with the
  ledger (all are created at start-up). **As built in T6:** its value is a
  line in the ledger itself, right after the header; its SHA-256 is what is
  kept in `install/canaries.json` (gitignored), and later pinned in the
  manifest (T8). A whole-store
  scan must return it. Ordinary results must never show it to the model: the
  server strips it after checking.
- **Fail once:** a test deletes a known record and confirms the count drops,
  corrupts a ledger and confirms `degraded`, and hides the canary and confirms
  `degraded`.

---

## 7. Wake and seal

**Wake** (from T8; before T8, `whoami` only reports identity and the clock):
the harness calls `whoami`. The server checks the manifest chain from
the last seal, records the result as an observation, and reports it. A missing
seal for the previous wake is reported (the gap is data). **Order of findings (as built in T8):** integrity (chain, prefix hashes, ledgers gone or short, canaries), then the foundation, then a missing seal for the previous wake, then anything else.

**Seal**, in order:
0. **Drain** (§9.1): after validating the keep list, wait on a snapshot of ingests
   already admitted for this wake, sweep to the successful seal result, and
   record the counts. Promotion and checkpoint hashing follow the drain.
1. Promote anything in `keep` to a thread or episode, through `propose`.
2. Record `learned` (**as built in T8:** in the manifest's `closing` and the
   seal observation, not as a separate episode, since an episode must
   derive from a percept).
3. Record `not_owed` (the same; `NONE` needs `checked`).
4. **Checkpoint.** Under the server's single writer lock: for each ledger,
   take its length now (`offset`) and the SHA-256 of its bytes from 0 to
   `offset`. Write the manifest record, `{kind: "manifest", id: "man_<16
   hex>", wake, ledgers: {name: {offset, sha256}}, canaries: {ledger:
   <SHA-256 of its canary>}, previous: <SHA-256 of the previous manifest
   line's exact bytes, its newline included, or null for the first>, at}`,
   to its own ledger, `manifests`, which is not in the list it hashes. The
   id follows §3.2. Then release the lock.
5. Record the seal as an observation carrying the wake number and the
   manifest's id. It lands after the offsets were taken, so it belongs to the
   next checkpoint, like any write that waited on the lock.

**Checking at the next wake:** each ledger's bytes from 0 to its recorded
`offset` must hash to the recorded value, and each manifest's `previous` must
match the line before it. Growth past an offset is expected; any change before
one is tampering, reported as the first finding. An emergency or recovered
seal (§9.1) checkpoints the same way, after its recovery sweep.

If a session ends without a seal, the harness should call `seal` with whatever
it has, marked `emergency: true`. After a crash nothing may be able to call it:
an open registered wake blocks the next registration until it is sealed (§9.1).

---

## 8. Audit log (§23)

A separate file, `ledgers/<agent>/audit.jsonl`, that **the model can't read
through any tool**. It records every call's input and output, every refusal,
every record landed, and every recall result set. This is what the research
scripts read.

---

## 9. Tickets

Each ticket is one reviewable change with its tests. Do them in order. (A brief
may group tickets into one run with one commit each; the review then covers
the group.) Stop
after each for review.

| # | Ticket | Done when |
|---|---|---|
| T1 | Skeleton: the `mind_server/` package and its install contract (§1.1); the server boots on loopback, refuses non-loopback; `config.json`, flags, `whoami`, the operator `status` command | Tests: binding to `0.0.0.0` is refused; `whoami` returns the server clock and **no layer flags**; `status` shows them; a built wheel installs in a fresh environment and serves `whoami` over HTTP when started from an unrelated folder; state paths never resolve inside the package |
| T2 | Record store: append-only JSONL with a schema header, server fields, `claimed_*`, the id rule (§3.2), audit log | Tests: model-supplied `id`/`at`/`authority` are moved; a `claimed_` field sent in is refused; an id collision is refused and nothing changes; an unknown `schema_version` is refused; the byte-for-byte append-only test (§4.4); every call has its audit entry and no tool returns audit content |
| T3 | `observe` and the observation layer (L1), with §3.2's defaults and stored bytes; `event` accepted and stored (its idempotence is T9) | Tests: an observation is immutable; caller-supplied `kind`, `provenance`, `authority` and `derived_from` don't stick; `external_origin` is set for non-self channels and memory reads; `raw` exactly at and one byte over `max_inline_bytes`; a `bytes_ref` outside `blobs/` or with a wrong hash is refused; `raw` and `bytes_ref` together, or neither, is refused; L1 off refuses with `layer_disabled` |
| T4 | The chain (L1–L2): percept, episode, belief, impression, procedure; the validator steps 1–5 and 8; `inspect` | Tests: a belief with no chain is refused; `used_in` links build; origin propagates and can't be cleared; a ruling from source `operator` is refused and one from `self` lands; a `provenance.type` outside CA §8.1 is refused; `carried_types` reaches every record built on a `subagent_report` and can't be removed; a card citation (§11) is checked against `content.cards` and refused for a card not in it; citing an observation that is `generated`, `unconfirmed` or `missing_result` is refused (`not_delivered`) and changes nothing; a card reference survives in links and `inspect`; a supplied `carried_types` is moved to `claimed_*` and the real one is the union of the chain's observation types; `recent_observations` lists this wake's observations and no older; read → percept → belief lands in one wake. T4 builds its card observations through T3's test-only ingest, so it doesn't wait for T9 |
| T5 | `recall` with server budgets and the searched space; **byte ceilings (v0.5)**: a per-call answer cap and a per-wake byte allowance, counting `recall`, `inspect`, `recent_observations`, every resource read and (from T11) `associate` together; only observations can be over the per-call cap (their text is a blob, §3.2), and they are returned as their label and `bytes_ref`; a proposed record whose content is over `max_inline_bytes` is refused (`too_large`) | Tests: `limit` above the budget is refused, not truncated; one huge record can't exceed the per-call cap; the wake allowance is spent across all three tools and refusal names it; the allowance is the mind server's share of the shared wake ceiling (Q6), set in config |
| T6 | Null token, canary, degraded (L3); validator step 6. **And `read_blob(observation_id, offset?, length?)` (v0.5)**: the text of an observation stored as a blob, in a byte range, held to the per-call cap and taken from the wake allowance (two-thirds of his recall answers are over `max_inline_bytes`, so without it a captured read can be cited but never read back). **Absence covers the mind server only (Q8)**: a token names the ledgers it searched, and an absence claim must name that space | The three fail-once tests in §6; an absence claim naming a space wider than its token's (e.g. "anywhere in my memory") is refused; a token never covers his card store |
| T7 | Contest and `resolve`; threads with defaults; commitments; `thread_close`; the `threads/open` and `commitments/open` resources. **First (v0.5): one reader that folds state** (status, lifecycle, contest and supersession records) and skips lines a `torn` record names, used by every query, replacing T4's fixed-ledger scan; and **recovery of a split write**: a proposal's links are derivable from its `derived_from`, so start-up appends any missing link, and an audit entry missing for a landed record is appended marked `recovered` | Tests: a thread without a default is refused; the loser of `resolve` stays readable; a contested belief shows `contested` through `inspect`; a crash after the proposal and before its links is repaired at the next start, once; `thread_close` and both resources |
| T8 | Seal and the manifest chain, **and (v0.5) one writer only: a lock file (**as built: `.writer.lock` in the agent's ledger folder**, so configurations sharing ledgers meet one lock) held for the server's life; a second server on the same ledgers refuses to start; and the foundation resource, its SHA-256 pinned at install and checked every wake**: the drain, the checkpoint by byte offset (§7), the check at the next wake | Tests: altering a byte before a recorded offset is detected at the next wake; appending after one is not; a write that waits on the lock during seal lands after the offsets and in the next checkpoint; a broken `previous` link is detected; an emergency seal checkpoints after its sweep; a second server refuses to start; a changed foundation is the first finding |
| T9 | Capture: every tool result reaches `observe` exactly once, under the contract in §9.1. **T9a** (server side): event keys with `part`, one-line ingestion with inline status, status records, the key index rebuilt from the ledger, variants, `unconfirmed` at the drain, the sweep cursor, recovery of an unsealed wake, the completeness counts. **T9b** (per client): the three routes, (a) servers we own observe at their boundary, (b) the client's post-tool hook, (c) the sweep. Never proxy another site's tools through the harness (tried in the `wake.py` era; capability was lost) | Tests against a fake harness and fixture transcripts: every step observed exactly once across (a)–(c), including two identical results from different calls; concurrent and repeated delivery of one event make one record; the same key with a different payload makes a `variant_of` record; a restart rebuilds the key index and still deduplicates; a duplicate carrying a later status lands only the status; our server's copy and the transcript's copy of one answer (with and without `observation_id`) hash the same; a torn last line is set aside with a `torn` record and the event, resent, lands once; a status transition not in the list is refused; a partial last line is left for the next pass and the cursor never passes an observation that isn't durable; a failed call, a call with no result and an empty result are three different things; start-up resumes a saved valid closing with the recovery gap counted, and without a saved closing the next registration is refused until the operator checks the report and seals offline with the gap counted; mind-server calls are never captured. Before (b) is built for a client, one sealed call dumps the real hook input to `install/diagnostics/`. Wiring into a live harness is a separate reviewed change, per agent |
| T10 | **Research outputs (widened v0.5).** (a) **Claims from his output, not just from the ledger:** every belief and absence claim in his full transcript is found and matched to a chain or token; unmatched claims are kept and counted (H4 and H5's denominators are claims made, not records accepted). (b) **Silent overwrites:** his output compared with the live belief state at that time by one fixed judge model of another lineage (R2), its instructions versioned and every judgment archived; ambiguous ones go to Audrie. (c) **Ground truth:** 20 beliefs per stage sampled with a recorded seed, source bytes kept, a human verdict sheet. (d) The per-wake records of RESEARCH-SPEC §6, joined with the harness's own measures and the mind-package pin; failed and unsealed wakes included. (e) Scorers for the E probes (T14). Missing data is reported, never scored as success | Every scorer has a fixture built to fail it; a belief stated and never proposed counts against H4; a fixture with a silent overwrite is caught; the research spec's metric scripts run on a fixture ledger and transcript |
| T11 | **(added 21 Oct)** Typed links and `associate`: links written with a type and a reason (by the agent, or by the server where it can tell, e.g. a commitment's source thread); the walk with strength halving per hop | Tests: depth 3 returns no more labels than depth 1; a hop's strength is half the last; an untyped link is refused; nothing writes salience; the derived links of stage C (`mind/LINKS-SPEC.md`) give the same first hop |
| T12 | **(v0.5) Wiring one agent in, readiness, freeze and rollback.** Pinned install; registration in the client (Antigravity) and its hooks (`_callId` and the single-use `_mindCall` overwrite), and conversation metadata for resource reads; a trusted wake, session and conversation, one lifecycle (Q10) with overlapping wakes refused; the protocol text that tells him when to observe, propose and seal, and observation ids in his tool answers (both approved by Audrie first, Q11); his adapter (T9b) wired. Rehearsal wakes, not counted, until a readiness check passes. The freeze list (package and harness pins, environment, config, prompts, budgets, model and client labels, probe and judge versions, the sleep condition). Rollback: its triggers, restoring the previous harness, pin and config, and keeping E's evidence | End-to-end in the real client: the pre-tool overwrite carries `_mindCall` through client validation to the shim, and resource reads carry `_meta.conversationId`; Unicode, a cancelled call, compaction, a restart, citing a delivered result; a rehearsal rollback restores the old setup and the agent wakes normally; capture failing mid-wake pauses the count and the wake carries on (Q9) |
| T13 | **(v0.5) Backups and operator tools.** One consistent backup of ledgers, blobs, manifests, install canaries and keys, config and cursors; a restore checked offline; an integrity check, a capture-gap report, disk space, and a missing-seal check, as operator commands | A restored backup passes the T8 check and gives the same `inspect` answers; a damaged copy is caught; the gap report names a deliberately dropped step |
| T14 | **(v0.5) Isolated probes for stage E.** A sealed probe runs against a copy of the ledgers, blobs, tokens, audit and capture state, never the live ones; the probe set for E (continuity, waiting thread and whether the waiting person was answered, relay, absence, contradiction) with its scorers in T10 | A probe's writes never reach the live ledgers; hook and sweep capture of the probe conversation goes to the copy; a deliberate leak is caught |

### 9.1 The capture contract (T9, v0.3)

**Event key.** Every captured tool result carries `event = {client,
conversation, call, part}`: the client's own id for the tool call
(Antigravity's `toolCall.id`, the same in its pre- and post-tool hooks), the
conversation, and `part`, the result's index when one call returns several
(0 otherwise). Servers we own learn the call id from the pre-tool hook, which
already adds `_conversationId` to their calls and will add `_callId` beside
it. The key identifies a result part within a call, so identical results from separate calls are
both kept. For mind tool calls the pre-tool hook also passes a separate,
single-use `_mindCall` token in its argument overwrite. The shim uses it to
bind the call to the registered conversation, checks the tool name, and
strips it before forwarding. The token does not bind the other arguments. A call without a valid unused token is refused.

**One line per event, written once.** An event lands as one observation
record carrying its first status inline (`status`, `route`); one JSONL line
is one append, and a line cut off by a crash is handled below. Every later
change is a separate `status` record, `{kind: "status", of: <id>, status,
route, at}`, appended to the same ledger. The server finds an event's record
by rebuilding its key index from the ledger at start-up; there is no
separate index file to keep in step with it.

**The same event twice.** The payload hash is the SHA-256 of the result's
text content as UTF-8, exactly as the client's transcript records it, with the
observation id we added taken out: for a text answer, the last line
`observation: obs_<id>` and its newline; for a dict answer, the
`observation_id` key, after which the text is serialized again with the same
serializer the server used to send it (the MCP library's text block for a
structured result). Our server hashes its own copy the same way before it
adds the id, so the two copies of one answer hash the same. Where the client
changes the text (an escaped character, a cut), the hashes differ and it is a
variant, which is the honest outcome. Same key and the same payload
hash: no new observation lands, but if the new arrival carries a later status
(the hook confirming a `generated` result), that status record lands; the
duplicate goes to the audit log. Same key and a different payload (the
client's copy was cut short, or an error replaced the result): a new
observation lands with `variant_of: <first id>` and is counted as a conflict;
a second arrival of that same variant is a duplicate of it. Neither copy is
dropped. Looking up a key and appending happen under the one writer lock.

**A half-written line.** An id is returned only after its line is fsynced, so
a line cut off by a crash was never acknowledged, and the caller (or the
sweep) sends it again; the event key makes that safe. At start-up, before
anything else, the server reads every line of each ledger. Any line that
isn't valid JSON (a cut-off tail, or one left by an earlier crash) and that no
`torn` record names yet is copied to `state/torn/<ledger>-<offset>.bin`;
then, if the file doesn't end in a newline, one is appended, and a `{kind:
"torn", offset, length, sha256}` record. Readers skip empty lines and lines a
`torn` record names. Running this again after a crash part-way through finds
the same unnamed line and finishes the job, so recovery is safe to repeat.
Nothing is truncated.

**Status transitions**, each at most once per observation: `generated` →
`delivered`; `generated` → `unconfirmed` (at the drain); `unconfirmed` →
`delivered` (a confirmation that came late, recorded as such);
`missing_result` → `delivered` or `failed` (a result that came after it was
given up on; `missing_result` is the best reading at the time, not final);
and a first status of `delivered`, `failed` or `missing_result` when the hook
or sweep is the first to see the event. Anything else is refused and logged.

**Status.** `generated` (a server we own produced it), `delivered` (it is
in the client's transcript), `failed` (the client reported an
error, including a cancel or a timeout; the error text is `raw`),
`missing_result` (the transcript has the call, a later step of the same
conversation exists, and no result for it has come yet: not the same as an
empty result, and not final), and `unconfirmed`: at the drain, anything still
only `generated` gets this status. It says delivery wasn't seen, not that it
didn't happen. The recall hang of stage D1 is the case this exists for: there
every answer would have ended `unconfirmed`.

**Order.** The hook reads the full transcript for its call. If the step isn't
there yet it retries for up to `hook_wait_seconds` (config, default 2) and
then leaves it to the sweep, noting the deferral in the audit log. The sweep
keeps a cursor per conversation in `state/` (not readable by any tool): the
transcript chunk file and the byte offset just past the last complete line
it ingested. The cursor moves only after that line's observation is durable.
A partial line at the end of a file is left for the next pass. A chunk file
that has gone (rotation, compaction) is a recorded gap, never a silent skip.

**Drain at seal** (§7 step 0): wait on a snapshot of ingests already admitted for
this wake, sweep, then seal. The seal results themselves are never captured.

**What is never captured.** Calls to the mind server itself (`observe`,
`propose`, `recall`, `seal` and the rest are in its ledger and audit
already), and anything the client marks as its own instrumentation. The hook
dump and any capture diagnostics go to `install/diagnostics/`, which no tool
reads.

**The sweep cutoff** is the first successful seal result in the transcript.
The sweep passes refused seals and keeps intervening results. A capture of an earlier step
that arrives after the checkpoint still lands, is marked `late` in the audit
log, and is counted in the next wake's figures.

**A crash between the manifest and the seal observation** (§7 step 4 done,
step 5 not): start-up resumes the saved valid closing, reuses its manifest,
and appends the missing seal observation, marked `recovered: true`. The saved
closing must be checked and its author must match the registered conversation.

**Crash before seal.** Start-up can resume a saved valid closing. An open
registered wake without one blocks registration of the next wake. All older registrations need manifests, and the immediate predecessor needs a finished closing. The
operator runs `mind_recover.py` offline to check and report the open wake,
then confirms the client has stopped and runs
`mind_recover.py --seal <wake> --confirm`. The command checks again under
the writer lock, drains capture from the saved cursor, and writes the seal
marked `emergency: true, recovered: true`, with the gap counts. If the
transcript is gone, the gap is recorded as such.

**Counts, every wake** (for RESEARCH-SPEC §6), taken at that wake's
checkpoint: observed by route (boundary, hook, sweep, recovered), duplicates
suppressed, variants (conflicts), deferred, failed, missing_result,
`unconfirmed`, late confirmations, and late arrivals from the wake before.

**Handoff block** at the end of each ticket, pasted into the
cognitive-architecture thread log:

```
### YYYY-MM-DD (builder: codex | AGY | gemini | claude)
Did:          <what changed, which files>
Next action:  <one line>
Blocked on:   <who or what, or none>
New dates:    <or none>
Needs Audrie: <review / decision / no>
```

---

## 10. Open questions

| # | Question | Owner | Default if unanswered |
|---|---|---|---|
| Q1 | Should operator authority be a switchable layer (so the relay-message test can fail at baseline), or always on as a safeguard? | Wayfarer, then Audrie | **Answered 2 Oct (echo-88): always on** for a living agent. Candidate, not planned: switch only the instruction check off inside a sealed session with every world-reaching tool absent. Spend and publish gates never switch off |
| Q2 | JSONL per ledger, or SQLite with JSONL export? | Audrie | **Decided 8 Dec (Audrie): JSONL is the record.** SQLite only ever as a rebuildable index beside it, if reads get slow. **Trigger:** capture stores about 40 KB inline and 110 KB as blobs a wake from memory readers alone, and about 2 MB a day in all (8 Dec measurement); when queries over the inline ledgers get slow, build the index |
| Q3 | Budget sizes per ledger | Audrie | **Decided 8 Dec:** per-call caps (20 records and an answer byte cap) plus a per-wake byte allowance (Q6); numbers set from rehearsal wakes before the E freeze |
| Q4 | Can the model read its own refusals through `recall`? | Audrie | **Decided 8 Dec: yes**, within the budget (CA §24.2) |
| Q5 | How does the harness adapter reach tool results in each client (Gemini CLI, Antigravity, Claude Code)? | builder | **v0.2:** the three routes in T9. Antigravity's hook input is to be confirmed by one sealed test call; build for the template's own harness first |
| Q6 | How does this `recall` relate to the card recall, links and sleep that stages B–D built? Does it replace them, sit beside them, or read the cards as a ledger? | Audrie | **Decided 7 Dec (Audrie): beside them** for stage E. The cards stay his recall, the mind server holds the evidence chain. Revisit after E. **Budget decided 8 Dec (Audrie): one byte ceiling per wake shared by card recall and the mind server** (S0.6a), plus per-call caps; the mind server's share is set in config (T5). **What the ceiling means (8 Dec, from a measurement):** his card reading alone is 145 KB a wake (median of W434–W463, up to 238 KB), so the ceiling is the card side *measured*, not enforced (as stage B treated H1), plus the mind server's share *enforced*. Numbers come from rehearsal wakes (T12); the measurement is in the operator's notes (`Research/2026-12-08 read sizes per wake`) |
| Q7 | How is an existing agent's memory moved in? | Audrie | **Decided 7 Dec (Audrie): import on first use**, §11 option 2 |
| Q8 | What may "not found" cover? | Audrie | **Decided 8 Dec: the mind server only.** An absence claim names the ledgers searched and says nothing about his unread cards (T6) |
| Q9 | If capture fails mid-wake? | Audrie | **Decided 8 Dec: pause the E count**, let the wake carry on normally, record the gap (T12) |
| Q10 | The server's lifecycle across wakes | Audrie | **Decided 8 Dec: one fixed, trusted lifecycle**, chosen in T12; overlapping wakes refused |
| Q11 | The protocol text (when to observe, propose, seal) and observation ids in his tool answers | Audrie | **Decided 8 Dec: Audrie approves the wording before T12 lands.** No line that makes speaking or answering harder |

**Decided for stage E, to go in its freeze manifest (Audrie, 8 Dec):**
- L1–L3 measured together as one stage, approved as such in the manifest; T7's contest and supersession (a part of L4) stated as included. This is a deliberate exception for study 1 to CA §29's one-layer-at-a-time measurement and §2's "one at a time"; it goes in RESEARCH-SPEC §12 at the E freeze.
- Silent overwrites judged by one fixed non-Gemini model, judgments archived, Audrie checks the unclear ones (R2).
- At least 10 wakes, 3 valid probes and 20 sampled beliefs; extend the count rather than miss a probe.
- E keeps a D sleep condition (RESEARCH-SPEC: E is "D + traceability"): D1 or D2, chosen once D's results are in.
- Stop counting on any integrity or isolation failure; a checked backup daily and before every change.
- The relay probe keeps its fictional stranger unless cleared real cases arrive.
- Already decided and only to be restated: authority always on (Q1), recall beside the cards (Q6), import on first use (Q7).

---

## 11. Moving an existing agent in

v0.1 assumed a fresh agent. Sputnik has months of memory: his own files,
cut into about 4,400 cards. A switch with nothing moved in would start stage
E with an empty mind. Three options were weighed (7 Dec):

1. **Every card as an observation**, imported at the switch. Everything is
   citable from the first wake; the ledger starts large.
2. **Import on first use**: the ledgers start empty, and a card enters when
   he uses it.
3. **Start fresh**, old memory readable but never citable.

**Decided 7 Dec (Audrie): option 2.** How it works (v0.3):

- **A card enters by being read.** His card readers (`recall`, `read_card`,
  `read_thread`, `read_resident` and the rest) are harness tools, so under
  T9 route (a) each answer is observed at the boundary, verbatim, with its
  event key. That observation *is* the snapshot of what he saw: the card's
  text as served, its id and key, and the hash of the source file at that
  moment. Nothing is re-read later, so a file changed since can't change
  what he cited. A card he read again after a change is a new observation.
- **How he gets the id.** A server we own adds the observation's id to its
  answer, once the observation is durable: a field `observation_id` in a
  dict answer, a last line `observation: obs_<id>` in a text answer. (That
  changes his tool answers, so it ships with his adapter, a reviewed change;
  the template's harness gets it in T9b.) For tools we don't own the answer
  can't carry it, so the mind server has `recent_observations(limit)`: this
  wake's observations, newest first, up to 20, each with its id, the tool,
  the time, its status and its first 80 characters.
- **What a card observation holds.** Beside the answer text, `content.cards`
  lists the card ids the answer served, taken from the harness's own record
  of what it returned (the read meter already keeps it), not parsed from the
  text.
- **Citing a card** is a `derived_from` entry naming the observation and the
  card: `{"id": "<observation id>", "card": "<card id>"}`. The validator
  checks the card is in that observation's `content.cards`, or refuses
  (`card_not_in_observation`). Any earlier read can be cited, from any
  wake: the observation is the snapshot, so its age doesn't matter.
- **Citing doesn't prove delivery.** `recent_observations` shows ids, so
  knowing one doesn't mean the answer reached him. A citation is accepted
  only for an observation whose delivery was seen (§4 step 4); a cited
  answer still `generated` is refused until the hook or sweep confirms it,
  normally within seconds.
- **The chain still runs through a percept.** A belief can't derive from an
  observation directly: card → percept (what he takes it to say, with its
  own provenance, e.g. `testimony` when the card quotes a resident) →
  belief. Every append is durable before its id is returned, so read →
  percept → belief can all happen inside one wake.
- **Origin.** A memory read is `external_origin: true`. His files quote
  residents and messages verbatim, so text from outside sits inside them and
  can't be told apart from his own words; that is exactly the route a
  persisted injection would take. A percept can still be marked as his own
  reading; the flag only says where the evidence came from.
- **Growth.** The ledger grows with what he reads, not with his whole past:
  old memory he never touches never enters. That is growth on demand, not a
  bound; reads stay bounded by the card budgets, and the store's growth is
  measured. The switch-over is logged as a change in RESEARCH-SPEC §12.

## 12. What changed from v0.1, and why

- **§1.1 Where the code lives:** in the public template as an installable
  package; agents install it at a pinned commit. It is built ahead of stage
  E, apart from the live agent (Audrie, 7 Dec).
- **Rule 6, stdin:** from stage D1's recall hang (7 Dec).
- **T9:** three routes to tool results, from Antigravity's own hook
  documentation (its `PostToolUse` hook gets no result, only the transcript
  path) and the rule against proxying another site's tools.
- **Q6, Q7 and §11:** v0.1 predates the cards, links and sleep of stages
  B–D, and assumed an agent with no past. Audrie decided both on 7 Dec:
  beside the cards, and import on first use.

**v0.3, the same day, from the review of v0.2** (Codex, Sol medium;
a review report kept by the operator, 13 findings):
- §3.2: observation defaults (`direct_observation`, server-set authority),
  the exact id rule, `claimed_` and id collisions, stored bytes, L1 off, and
  layers hidden from the model. `whoami` no longer reports the layer flags;
  v0.1 contradicted CA §29.1 there.
- §1.1: the install contract, schema versions and how a pin moves.
- §9.1: the capture contract (event keys, status, order, the drain, crash
  recovery, what is never captured, the counts); T9 split into T9a and T9b.
  §7 gains the drain.
- §11: the import procedure. v0.2 gave imports `self` provenance, which is
  not a CA §8.1 type; a card now enters as the observation of the read that
  served it, and is cited by observation id and card id.
- After a second review (`REPORT-2.md`): who may set `channel` and `source`
  (the model can't; the adapter's ingest path can), a `refusals` ledger no
  flag turns off, one audit entry per call, Python 3.12+, Q1's stale
  paragraph, `whoami`'s wake check deferred to T8, grouped ticket runs.

**v0.4, 8 Dec, the four blockers left by the second review:**
- Provenance (§3, §3.1): `type` only from CA §8.1, `source.kind` for who; a
  ruling has a source and no type; `carried_types` carries a
  `subagent_report` down the chain; T4's test no longer accepts `self` as a
  type.
- The id to cite (§11): our servers' answers carry `observation_id`;
  `recent_observations` for the rest; `content.cards` from the harness's own
  record; citing requires delivery to have been seen.
- Events (§9.1): `part` in the key; one line per event with inline status;
  status records; the key index rebuilt from the ledger; `variant_of` for a
  conflicting copy; `unconfirmed`; a cursor that moves only past durable
  lines.
- Seal (§7): a `manifests` ledger of byte offsets and hashes, under the
  writer lock; later writes belong to the next checkpoint.
- After a review of v0.4 (`REPORT-4.md`): citing no longer proves delivery
  (only `delivered` or `failed` can be cited); duplicates may carry a later
  status; payload hashes leave out our added id; torn last lines; allowed
  status transitions; when a result is `missing_result`; the drain's cutoff
  and late arrivals; a crash between manifest and seal; manifest id, first
  `previous`, canaries; counts at the checkpoint; ingest keys bound to
  channels; `carried_types` in the validator; the dependency schema; the
  outbound wrapper marked out of scope.
- After a check of that (`REPORT-5.md`: T4 ready to brief): torn-line
  recovery made safe to repeat; `missing_result` can still become
  `delivered`; the exact payload hash; ingest keys bound to source kinds; the
  ingest request's shape.
- **For the T1–T3 code already built** (`feat/mind-server-t1-t3`): an
  observation's `source` gains `kind` (`unknown` for a `model_report`: what
  he saw in chat came from someone he may not name) and records gain
  `carried_types`. T4 makes this change and moves `schema_version` to 2.
  No real ledger exists yet, so nothing is migrated; the T1–T3 tests change
  with it.

**v0.5, 8 Dec, after the gap review (`REPORT-gap.md`) and Audrie's decisions:**
- §10: Q2–Q4 and the Q6 budget decided; Q8–Q11 added and decided; the
  stage E decisions listed for the freeze manifest.
- T10 widened (claims from his output, the judge, ground truth, joins,
  scorers); T12 (wiring in, readiness, freeze, rollback), T13 (backups and
  operator tools) and T14 (isolated probes) added.
- After a check of v0.5 (`REPORT-v05.md`): the grouped-layers exception stated against CA §29; E keeps a D sleep condition; only observations can be oversized; resources and `associate` count against the wake allowance. T7's exact contract goes in its brief.
- Fixes for what T1–T4 built, before later tickets trip on them: a reader
  that folds state and skips torn lines, and recovery of a split write
  (T7); one writer per ledger set across processes (T8); byte ceilings
  (T5); `inspect` caps (§5); memory-reader tool channels never "own"
  (§3.2).
- After T7 was built (`REPORT-66.md`): `commitment_close` added to §5; event records, the resources' answer and the schema-3 link recorded as built.
- After T5 was built (`REPORT-67.md`) and a measurement of his reads (8 Dec): the shared ceiling defined as card reads measured plus the mind server's share enforced (Q6); `read_blob` added to T6; the growth figure as the trigger for the SQLite index (Q2); T5 recorded as built.
- After T6 was built (`REPORT-68.md`): §4 step 4 lets a chain end at a null-token record; §6's canary storage as built; T6 recorded as built.
- After T8 was built (`REPORT-69.md`): `learned` and `not_owed` in the manifest and seal; the order of findings; `system` as a source kind; the writer lock in the ledger folder; T8 recorded as built.
- After T9a was built (`REPORT-70.md`): the ingest and wake routes, canonical-JSON payload hash, placeholder resolution, internal status records, torn tails as a trailing run with listed ranges, audit-only unauthenticated refusals, drain counts in manifest and seal, and `memory_tools` recorded as built.
- After T11 was built (`REPORT-71.md`): typed links, their kind rules, server `from` links, evidence walks on `derived_from` only, and `associate` recorded as built; the stage C comparison moved to T10.
- After T13 was built (`REPORT-72.md`): the operator commands recorded as built.

**9–10 Dec, after a review of T1–T13** (Codex, Astra low; a review report kept by the operator, five blockers and five should-fix): brief 73 fixed the ten (`REPORT-73.md`); a re-check (`REPORT-2.md`) left four, fixed by brief 74 (`REPORT-74.md`). Recorded as built in §5: the agent-key MCP login (Audrie, 9 Dec: the agent's own Ed25519 key, over a separate client key or its city resident key) with stateless challenges, session revocation, external seal text, the manifest anchor, acceptance fingerprints, blob checks, the two integrity modes and the writer latch, bounded answers, and replaced-transcript detection. **Order of the last tickets, 10 Dec (Audrie):** T9b, T12 and T14 are built in one run with one review at the end; **T10 is built after stage E's wakes, from what they recorded**, so §9's "do them in order" no longer holds for it. Before E freezes, what T10 will need is checked against what the server records. **Known limits, accepted:** the ingest key is readable by the agent's Windows user, with the client's approval prompt as the only guard, until T12 runs the adapter under its own account; a first checkpoint that crashes before its anchor and audit entry and then loses its manifest leaves no evidence.

**25 Dec, as built in brief 93.** Pinned the MCP SDK to 1.30.0, bound mind calls to their conversation, and made sealing validate the whole keep list before saving a closing it can resume. Bounded capture waits, confined transcript reads, protected rollback settings, required an observation root for positive evidence chains, required a login audit and a disposable readiness install, and restored only validated current-wake tokens at start-up. Search covers verified UTF-8 blob text, excludes storage metadata, and withholds null tokens on verification failure. Start-up checks the checkpoint before reading wake metadata under the writer lock and treats a malformed registry as a hard integrity finding.

**25 Dec, as built in brief 95.** Refused rollover while a wake is open, kept the gap from a recovered seal, and passed a single-use token through the pre-tool hook. Seal retry drains capture again before checkpoint, and a damaged closing is an integrity finding.

**25 Dec, as built in brief 96.** Added an offline recovery command with activity and wake-window checks, registration times, and a crash report. Its emergency closing keeps the recovered mark and the missing-seal finding.

**25 Dec, as built in brief 100.** Recovery checks and reports by default. Checking can repair a torn tail, and a report exits with code 3. A confirmed seal records intent, rechecks under the writer lock, writes the emergency seal and appends the final counts. Reports screen private strings. The activity check reads workspace evidence in SQLite text and bytes, and the recovery window includes the whole :45 minute. The restart script still excludes :45 and scheduled task wiring is pending. T12 still needs to prove the call token and resource metadata in the real client.

**26 Dec, as built in briefs 111–129** (each reviewed by Astra; the last review found no rehearsal blocker). Recovery reads the registered conversation's Antigravity transcript and seals only when its last row is a model reply that ended (DONE, no pending tool call) or died (ERROR). The registered transcript and the one named by the conversation must be the same file. Each gate takes one snapshot of identity, version, state, row time and file time; any change between gates refuses, and a last snapshot is taken immediately before the first manifest is written. Idle time is measured from the later of the last row's time and the file's. Outside input, duplicate resends and every ordinary sweep (change, replay, gap, or a read with nothing new) count as activity; only recovery's own sweeps are exempt, marked in the same write as the observation. A saved plan whose closing disagrees with its request is refused. Start-up no longer finishes an interrupted manual seal: it waits for a fresh confirmed command. Recent or unreadable database evidence for the workspace refuses, and every refusal says what blocks and what the operator does next (`MIND-SETUP.md`, Manual recovery). Remaining limit: a client that resumes after the last snapshot, or a server restarted on an interrupted automatic closing while the wake runs. The operator keeps the client stopped and checks the transcript has ended before any restart.
