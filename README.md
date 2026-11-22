# dsh-g-memory

Cross-session **semantic memory** for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness).

**Found a bug or want a feature → [Issues](https://github.com/Gladess1102/dsh-g-memory/issues).** Include the DSH version, the plugin version, and `stats --export` output if the problem is retrieval — it carries the counts without your text.

DSH already ships an FTS5 full-text index over session history. That finds sessions
whose *titles* or exact tokens match. It cannot answer "what did we decide about the
retry policy three weeks ago". This plugin adds the missing layer: a local,
semantic index of what happened across your sessions, queried on demand.

Retrieval runs entirely on your machine: the only network call is to a **local**
embedding server. Optional LLM synthesis is **off unless you name an endpoint**
(see [Network and privacy](#network-and-privacy)).

---

## What it remembers

| Source | Kept? | Why |
|---|---|---|
| `user/message` (human turns) | ✅ | The actual conversation. Runtime injections (`source.kind = plugin`, e.g. prompt snapshots and reminders) are filtered out — they are not memory and would otherwise dominate the index. |
| `assistant/message` (durable prose) | ✅ | What was concluded, explained or decided. |
| Streaming fragment events (`chunk` families) | ❌ | 84.6% of all events in a typical log; no independent meaning. |
| `tool/result` — measurements, errors, command output | ✅ | **The most fact-dense content in the log.** On the development corpus the strings `5.95`, `-0.000033` and `512 token` appeared **zero** times in conversation prose and *only* in tool output. Without these, the memory can recall "what we discussed" but never "what we measured". |
| `tool/result` — file reads, blob JSON | ❌ | Re-readable on demand, and they crowd out real memories. |
| `tool/call` — a call that **names a file** (`write`, `edit`, …) | ✅ | **The only record of a file's history.** The disk keeps the latest state, so what was overwritten or deleted exists nowhere else. Measured on this corpus: 1,004 such calls holding 2.45 MiB, of which **6.7%** of sampled windows were findable anywhere in the index and **71% of the calls were findable nowhere** — the memory could not answer "which file did we put that in". After indexing them: **97.1%** and **1%**. |
| `tool/call` — shell commands, `run_code` bodies | ❌ | Measured at +4.0 MiB and +6.9 MiB of mostly re-runnable noise. A file write is a durable artefact; a scratch computation is not. |

Chunks are cut at **sentence boundaries** (800 chars for prose, 1200 for tool
output, 120-char overlap). This is not cosmetic: fixed-width cutting separated
values from the labels that explain them, and sentence-aligned cutting is what
lets the retrieval arms complement each other.

## Retrieval

Two arms, fused with Reciprocal Rank Fusion:

- **vector** — 768-d embeddings from **EmbeddingGemma 2** (the current default:
  `embed.model: embeddinggemma-2`, `embed.url: http://127.0.0.1:11439`),
  int8-quantised, cosine over every unit. It wants a role-specific instruction in
  front of the text, which is why `embed.queryPrefix` / `embed.docPrefix` exist:
  the caller states whether it is embedding a query or a document and the prefix
  is applied once, at the wire. Measured on this corpus (28 labelled cases, 99-way
  pool): R@1 24/28 bare, **26/28 with the model card's prompts**, against 25/28 for
  the model it replaces. EmbeddingGemma-300M and BGE-M3 (1024-d) both still work
  by configuration; an index is only valid in the space that produced it, so a
  model change means a full rebuild.
  An index is only valid in the space that produced it, so a model change
  invalidates reuse and is refused rather than mixed.
- **lexical** — adjacent-character **bigram** tokenisation over CJK plus whole
  Latin words, idf-weighted

Measured on this machine's corpus with 8 labelled Chinese queries (**measured on
the earlier BGE-M3 index — the shape of the result, not the exact figures, is what
carries over**):

| Arm | top-1 | top-3 | top-20 |
|---|---|---|---|
| vector | 4/8 | 5/8 | 7/8 |
| lexical (bigram) | 5/8 | 6/8 | 7/8 |
| **RRF fusion** | 4/8 | 6/8 | **8/8** |

Two findings worth knowing:

1. **CJK needs bigram tokenisation.** With naive substring matching the lexical
   arm scored 4/8; bigrams took it to 5/8 — *better than the vector arm*. DSH's
   built-in FTS5 uses `unicode61`, which treats a whole CJK run as one token and
   has the same blind spot.
2. **The retriever is tuned for recall, not precision.** The best top-1 across
   the three arms is 5/8 (62.5%) — the lexical arm — so no arm is reliable at
   rank 1, while the fused top-20 is 8/8. Getting the right unit *into the
   candidate pool* is this layer's job; choosing the answer is the consumer's.

### When a result arrives late

The automatic path is split in two on purpose: the inbox event starts embedding,
retrieval and synthesis in the background, and `pre-step` reads whatever is ready
without ever awaiting it. The pipeline takes 2.2-11 s (the reranker and the deep
pool dominate; the embedding itself is about 10 ms) while a plain
question-and-answer turn has exactly one step to consume from.

That used to mean a recall which finished *after* its turn's last step was thrown
away by the next message — recorded as `late-drop`, and gone. A tool loop hid it,
because its later steps eventually consume. A finished-but-unconsumed result is now
carried into the next turn instead: one turn of staleness, no added latency. The
carry-over is offered only while the next turn's own recall is still running, is
never injected into a turn that was already decided against, expires with the
result TTL, and is logged (`late-drop` with `why: carried-to-next-turn`, then
`inject` with `why: carried`).

The TTL is **5 minutes** (raised from 2 on 2026-11-03). The number comes from this
deployment: of the 29 results that expired in three days, 28 were followed by a new
turn in the same session, and the median gap was 7 minutes — so at two minutes the
work was thrown away and the next turn immediately repeated it. Five minutes
catches about half of that without ever reaching for a result the conversation has
moved past; the freshness of the *memory* was never the constraint (a card does not
spoil), the relevance of the *query* is.

### The index layer: memory in every system prompt

Everything above reaches the model through a *waterfall*: a recall has to be judged
worth doing, retrieved, gated and then injected before a step. That is four things
going right on one turn, and they do not always — measured 2026-10-25, **65% of
sessions (54 of 83) never injected a single memory**, and the resident layer could
show at most two cards out of 267.

The index layer is the one channel that does not depend on any of that. A bounded
block of one-line entries — id prefix, first line of the summary — is appended to
the **assembled system prompt on every step**, so the model opens each turn knowing
which memories exist. It is a map, not an answer: nothing is claimed to be relevant,
the text still arrives only through `memory_recall`, and the block says so in its
own header. The trade is the same one dsh-auto-memory's author argues for (DSH
discussion 7790): the index is always present, the body is fetched on demand.

- Budgeted: `maxChars` (**1600**) total, `maxCards` (40) entries, each summary cut
  to `lineChars` (72). A line is added whole or not at all — a block that ended
  mid-line would read as a truncated fact. Measured on a 289-card store
  (2026-11-03): **17 entries in 1524 characters**, after the header was cut from 221 to 68 characters
  and the month tail (10 characters on every line) was dropped. The footer states
  `(17 shown; 289 total, the rest by asking.)` — it says the index is incomplete,
  which is the difference between "you have nine memories" and "you have nine of
  288".
- The budget costs about 150 tokens on **every** model step (an active day here is
  1,073 steps), which measured out at a few yuan a month and zero bytes of storage.
  What it does *not* cost is memory: the index block is rendered per request, while
  the 82 MB load and the 296 MB inverted file belong to the index itself and are
  unchanged by this number.
- Ordered by *last touched* — the later of "written" and "read" — not by write
  time. Newest-first alone put nine entries from two projects on screen while the
  store's most-read card (7 reads) never appeared, because it was old.
- Only *current* memories appear: `superseded`, `retired` and `expired` cards are
  left out. A summary is neutralised and `<` is escaped, like every other memory
  surface, because a card is user content and could otherwise forge a tag.
- Zero-read cards older than `staleAfterDays` (90) drop out of the index but stay
  recallable — a visibility rule, not a deletion. See [Forgetting](#forgetting).
- Read by mtime cache: the store is a 550 KB NDJSON file, so it is re-read only
  when it changes (`stat` per step is the steady-state cost). A missing or
  unreadable store removes the section; it never breaks prompt assembly.
- Turn it off with `indexLayer: { enabled: false }` or
  `DSH_G_MEMORY_INDEX_LAYER=off`.

## Storage

int8 quantisation is effectively lossless here: mean cosine distortion
`-0.000033`, max `0.003191`, top-1 agreement with float32 `5/5`. zstd then
compresses int8 noticeably better than float32 (1.51× vs 1.19× at 2,897 units;
about 2.0× at the current index size, because it is dominated by 1 KB vectors
rather than by text).

| Representation | 10,823 units |
|---|---|
| int8 codes + scales | 23.7 MiB (`index.ndjson`) |
| **int8 + zstd-19** | **9.09 MiB** (`index.ndjson.zstd`) |
| on disk, both | **32.8 MiB** |

**What is stored is chunk text, not just pointers.** The index holds the
extracted chunks themselves — 6.7 M characters at the size above, being 800- and
1200-char slices of user messages, assistant prose and selected tool output. So
the index is a partial copy of your conversations and should be treated as
sensitive: it is written `0600` inside a `0700` directory for that reason.

`index.ndjson` (uncompressed) is written as a fallback for when the `zstd` CLI is
unavailable; `readIndex` prefers the compressed copy. Delete the uncompressed
one to reclaim two thirds of the space — it is rebuilt on the next `build`.

**A changed extractor re-reads the logs once, by design.** The live index keeps a
per-session watermark and only reads events after it, which is what makes it cheap;
that also means a rule which newly admits an event type would never see the older
events again. So the extractor revision (`EXTRACTOR_VERSION` in
`lib/session-source.mjs`) is recorded in **its own file** beside the index, and a
mismatch makes the next pass re-read every log from event zero. Its own file
matters: the watermark file is read-modify-written by whatever process is running,
including one started before this concept existed — measured while an older host was
still alive, a revision stored there was stripped every ~30 s, so every pass saw an
unknown revision and re-read all 107 logs (3.1 s each, silently). It is a re-read, not a re-embed: units are
deduplicated by content hash, so only genuinely new text costs a vector. Measured
when the authoring rule landed: 105 logs re-read over 6 bounded passes, 185 s,
+1,995 units of which 1,752 were authoring calls.

That dedup is by **text**, and the role is not part of the hash — so a role stored
wrongly used to be permanent: every later re-read matched on the hash and skipped the
unit. (Observed for real: an index read back by a version whose role whitelist did
not yet know `action` came back with those units relabelled `tool`.) A re-read now
corrects a mismatched role in place and counts it separately, so the pass writes the
index even when it added no text. Measured on a copy of that washed live store: one
pass corrected 1,799 roles in 8.3 s.

## Requirements

- Node.js >= 20 (`toWellFormed`, `AbortSignal.timeout`).
- The **`zstd` CLI on `PATH`**, or `DSH_G_MEMORY_ZSTD` pointing at one. This is a
  hard requirement, not an optimisation: DSH writes session logs as a sequence of
  independently flushed zstd frames, which `node:zlib` refuses, so indexing
  cannot read them without it. Note that stock macOS does **not** ship `zstd`
  (`brew install zstd`).
- An OpenAI-compatible `/v1/embeddings` endpoint for building the index and for
  every query. `llama-server` with an embedding model works; see `DSH_G_MEMORY_EMBED_URL`.

## Install

This package is a **Host-only bundle**: it registers one model-callable tool and
declares no `dsh.client` block, because it has no browser half. Its
`package.json` carries `dsh.bundle.patch`, so the insert row that mounts the
plugin travels *with the package* rather than being hand-written into each
profile.

On DSH 0.1.6 and later, install it through the Plugin Manager, which performs
package installation and bundle selection and can also unload it at runtime.
`install_bundle` takes an absolute path to a package directory; the call needs
`danger-full-access` (or approval), because it runs a package install.

```
plugin_manager { action: install_bundle, target: "/absolute/path/to/dsh-g-memory" }
```

From the shell, the equivalent for a published package is:

```bash
npm install -g dsh-g-memory        # or: npm install dsh-g-memory  (per project)
dsh-g-memory selfcheck             # is the embedding endpoint reachable?
dsh-g-memory build                 # build the index from $DSH_HOME/sessions
```

Then check the mount, which needs no restart:

```bash
dsh-g-memory plugincheck
```

If you installed into a profile rather than globally, the binary lives beside the
package and the profile directory is your working directory:

```bash
cd ~/.dsh/profiles/web
node node_modules/dsh-g-memory/bin/dsh-g-memory.mjs build
```

Where the artefacts live, in order of preference:

- **Plugin Manager** (`install_bundle`) — the supported path on DSH 0.1.6+.
- **Release zip** — tags up to `0.15.0` attach a source archive
  (`dsh-g-memory-<version>.zip`). `0.15.1` and later publish only to npm and the
  plugin manager, with no attached asset, so the release download counter covers the
  older tags only; it is still the one usage signal here that is not a clone count.
- **npm** — the package name is `dsh-g-memory`; `npm install -g dsh-g-memory`
  works, as does `npm install dsh-g-memory` per project.

Publishing mechanics (2FA, trusted publishing, what to do if the account is
suspended): [docs/PUBLISHING.md](docs/PUBLISHING.md).

Installing a **new** bundle activates through HMR, so no restart is needed.
Replacing an already-installed package does need one, to load a fresh module
generation.

To remove it: `plugin_manager { action: remove_bundle, target: "dsh-g-memory" }`.
Nothing else is left behind — the index directory holds two files (the compressed
index and an uncompressed fallback) and can be deleted on its own.

### Export shape (why there is no `export default`)

A Host plugin must export `name`, `apply`, and an `inject` list naming every
service it reads. This package exports exactly those three and **no default**,
for two reasons that are easy to get wrong and invisible when you do:

- The Loader resolves a plugin module as `exports.default ?? exports`, so a
  default export discards every named export — `inject` included.
- Without a declared `inject`, a service is simply absent while `apply()` runs:
  the Loader derives each fiber's start from its declared dependencies. The
  plugin then returns early and the fiber still reports `active`, so the
  capability vanishes with nothing logged and nothing failing.

`scripts/test-loader-contract.mjs` drives the real Cordis through both rules, in
both load orders, so neither mistake can ship again. Both are documented in
`docs/SECURITY-REVIEW.md`.

### Reranking (recommended)

Fusion is tuned for recall — on a real 12k-unit index, fused **recall@20 is 8/8
while top-1 is only 4/8**. The answer is nearly always in the candidate pool;
the *ranking* is what fails. A cross-encoder fixes exactly that, because it
scores a (query, document) pair together rather than comparing two independently
produced vectors.

Run any llama.cpp reranker (for example `bge-reranker-v2-m3`) and point the
plugin at it:

```bash
llama-server -m bge-reranker-v2-m3-Q8_0.gguf --rerank --port 11436 -c 2048
export DSH_G_MEMORY_RERANK_URL=http://127.0.0.1:11436
```

Measured effect: **top-1 4/8 → 7/8, top-3 6/8 → 8/8, no case regressed.**

The reranker also supplies the score the relevance gate reads, and that is not a
detail — it is what stops the synthesiser being handed irrelevant fragments. The
fused RRF score cannot do that job: measured over 8 answerable and 8 deliberately
unanswerable queries, the two sets occupy one overlapping band (top-1 RRF
0.0159–0.0315 against 0.0145–0.0298), because a query hitting a single arm at a
low rank lands near the `1/61` floor however irrelevant it is. The cross-encoder
scores them at medians of 5.64 and −4.41 instead. Gating on it took unanswerable
queries reaching the synthesiser from 8/8 to 2/8 while keeping all 8 answerable
ones. `DSH_G_MEMORY_RERANK_MIN_SCORE` (default `0`) moves that gate.

Two further behaviours worth knowing: any failure falls back to the fused order,
so a reranker that is down makes recall worse, never broken — and without a
reranker configured the gate falls back to `rrfFloor()`, the same conservative
threshold automatic recall uses.

### Reasoning is off by default

Synthesis condenses three fragments; it does not reason. Thinking costs real
time and tokens here, and measured on MiniCPM5-2B it also *hurt accuracy* — the
same cases went from a false negative and an empty completion to 24/24 correct
with thinking disabled, at 1.4 s and 15 output tokens instead of 3.9 s and 59.
Set `DSH_G_MEMORY_LLM_THINKING=on` if your endpoint rejects the extra field.

## Forgetting

A memory system that can only add becomes more wrong the more it remembers: a
corrected fact sits beside its correction with equal confidence, and nothing can be
withdrawn. Three states handle that, all derived rather than stored where possible:

| state | how it arises | what retrieval does |
|---|---|---|
| `expired` | the card's `expires` date has passed | left out of injection; labelled when asked for |
| `superseded` | a newer card named it in `supersedes` | left out of injection; labelled `superseded by <id>` |
| `retired` | `memory_forget` withdrew it | left out of injection; kept as evidence |
| `stale` | never read and untouched for `indexLayer.staleAfterDays` (90) | hidden from the index layer; still recallable by asking |

`readCount` / `lastReadAt` are written whenever a card is actually injected (both
the retrieved block and the resident working set), batched once a minute — the only
evidence this store has about whether a memory is still earning a line. The
staleness rule is deliberately weak: "unread" means "never reached a model", not
"not useful", which is why the window is three months and why the card is hidden
rather than removed.

`memory_note` accepts `supersedes` (an id, an id prefix, or a distinctive fragment of
the summary) and `expires` (`YYYY-MM-DD`). When a new memory closely resembles an
existing one and no `supersedes` was given, the result reports the near-matches as
`overlaps` — the system *offers* a replacement, it never guesses one, because two
memories that merely resemble each other are not a correction and an automatic
supersede would be unrecoverable.

`memory_forget` withdraws a memory by id or by query. Retiring is the default and
keeps the card as evidence; `hard: true` removes it from the store entirely.

None of the three states arises by itself: they appear once a `memory_note` actually
carries `expires` or `supersedes`, or once `memory_forget` is called. A store of
hand-written notes therefore shows every card as active, which is the honest reading —
the rules themselves are covered by `scripts/test-governance.mjs`.

Cards also come from sessions, not only from `memory_note`: after a session has been
idle and enough material has accumulated, the consolidation pass distils it into one
card. That pass is **off by default** because it spends model calls — enable it with
`consolidate: { enabled: true }` in the composition (or `DSH_G_MEMORY_CONSOLIDATE=on`),
and give it the endpoint through `synthesis: { baseUrl, model }`. A switched-off pass
records a single `consolidate-skip` line in the decision log, because a feature that
reports nothing is indistinguishable from one that finds nothing to do.

Injection sees only current memories. Explicit recall sees everything, labelled — a
corrected fact arrives with its correction visible rather than masquerading as the
latest word. Every transition is written to the decision log.

## Manual recall

Memory is reachable three ways, and they are independent:

| How | Who starts it | Reaches the model? |
|---|---|---|
| `memory_recall` tool | the model decides | yes, as the tool result |
| `memory_read` tool | the model decides | yes, as the tool result |
| Automatic recall | the plugin, on each user message | yes, as framed context |
| **`/recall <query>`** | **you** | **yes — shown to you and injected on the next step** |

`/recall` exists because the other two are both guesses about when memory is
wanted. Typing it is not a guess:

```
/recall what did we decide about the embedding batch size
```

The result is returned to the conversation and, at the same time, armed for the
model's next step — so the memory reaches the model rather than only being
printed for you. It is consumed exactly once, like automatic recall, so a manual
recall colours one turn and does not linger.

Two deliberate behaviours: the command ignores `DSH_G_MEMORY_AUTO` (an explicit
request is not speculation), but it does respect the `DSH_G_MEMORY_ENABLED` kill
switch. And it is registered only when the profile has the commands service; a
profile without it still gets the tool and automatic recall.

### Reading past the preview

A recall result is capped: `previewChars` (400 by default) of each entry, plus the
session and sequence it came from. That is enough to decide *this is the
conversation*, not enough to answer from it — and before `memory_read` the only
way to read the rest was to open the zstd-framed session log by hand.

```
memory_recall("seedvr2 超分 512 1024 内存")
  → { found: 2, memories: [{ preview: "…", session: "session-184a3f64-…", seq: 2039, score: 7.45 }] }

memory_read(session="session-184a3f64-…", seq=2039, before=1, after=1)
  → the three entries around it, full text, with the untrusted notice
```

The split is the same one claude-mem drives with a search → timeline → details
skill: the cheap call finds the place, the second call reads it, and detail is
paid for only when it is needed.

Two things it can address:

| Argument | Reads |
|---|---|
| `session` (+ optional `seq`, `before`, `after`) | a transcript window from the index |
| `card` | one durable card in full — the layer a preview truncates and whose "session" is only its origin note |

A `seq` that no longer exists snaps to the nearest entry rather than failing: an
exact unit can be merged or dropped by a reindex, and refusing over one missing
integer would make the tool useless after any rebuild.

### Filtering by tag

`memory_recall` takes `tags`:

```
memory_recall("架构 检索", tags=["dsh-g-memory"])
```

Transcript units carry no tags, so giving tags searches **the durable card layer
alone** — that is the point of the filter, not a limitation to work around. It is
the same idea as Letta's tagged archival memory: when the topic is known but the
wording is not, tags are a better key than a similarity score.

### Seeing the tools in a PTC profile

DSH 0.2 has two tool modes, and in the Program-Tool-Call one the request's `tools`
array contains **only `run_code`**. That is the design, not a broken mount: under
`mode: 'ptc'` the native tool schemas are omitted from the request by the host
itself, and `memory_recall` / `memory_read` / `memory_note` / `memory_forget` are
handed to the model as SDK bindings inside a `run_code` program instead. Verified
here against both modes — a native-profile session carries all four in the `tools` array, and
PTC sessions call them through `run_code` dispatch (8 successes, 0 errors).

So a missing name in a PTC session's `tools` array is **not** evidence that the
plugin failed to mount. Check the SDK declarations in the system prompt, or run
`plugincheck`.

### Calling memory from another agent

The CLI is the cross-tool door. Any local agent that can run a shell command can
query the same index the harness uses, without mounting the plugin:

```bash
node ~/.dsh/local-keep/dsh-g-memory/bin/dsh-g-memory.mjs recall "上次我们怎么处理 X 的" --top 3 --json
```

`--json` prints one object on stdout and nothing else:

```json
{ "query": "…",
  "index": { "dir": "…", "units": 41934, "dim": 768, "model": "embeddinggemma-2" },
  "results": [ { "score": 0.0164, "role": "assistant", "session": "…", "seq": 42, "time": 1792, "text": "…" } ] }
```

Two things make it usable outside the harness:

- **it adopts the index's recorded task prefixes** (`docPrefix` / `queryPrefix`) when the
  environment does not set them, so a bare shell does not silently compare text against a
  different embedding space;
- it needs only the embedding endpoint (`DSH_G_MEMORY_EMBED_URL`, default
  `http://127.0.0.1:11439`) reachable — no harness, no session, no profile.

This is deliberately one-way: another agent can read, but writing still goes through
`memory_note` (or the cards file) so provenance and governance stay in one place.

## Network and privacy

| What | Where it goes | When |
|---|---|---|
| Chunk text for embedding | `DSH_G_MEMORY_EMBED_URL` (default `http://127.0.0.1:11439`) | Every `build`, and every query |
| Query + top candidates for synthesis | `DSH_G_MEMORY_LLM_URL` | Only if you set that variable |
| The turn's own messages, redacted, for the judge | the chat judge endpoint (`DSH_G_MEMORY_JUDGE_CHAT_URL`) | On every turn the judge is asked, including a session's first one — resident cards are offered alongside it rather than instead of it |

Two consequences worth stating plainly:

- **Synthesis is opt-in and has no default endpoint.** With `DSH_G_MEMORY_LLM_URL`
  unset there is no synthesis at all, and the plugin tells you so rather than
  guessing at a URL. Nothing about your sessions leaves the machine unless you
  name a destination for it.
- **Pointing `DSH_G_MEMORY_EMBED_URL` at a remote host sends it everything.**
  The embedding endpoint receives raw, unredacted chunk text — redaction applies
  to the synthesis path only, because that is the path designed to cross a trust
  boundary. Treat the embedding endpoint as a trust boundary too.

When synthesis *is* configured, the query and the candidate text are redacted
before they are sent (private keys — a PEM block is kept whole by the chunker so
the `BEGIN`/`END` pair survives, cloud and provider tokens including
`sk_live_…`/`rk_live_…`, `NAME=value` assignments for anything named like a secret,
emails, home paths and non-loopback IPs). Redaction is a denylist and therefore incomplete: the control that matters
is that synthesis does not run unless you asked for it.

## Configuration

All optional; defaults suit a single-machine setup.

| Variable | Default | Purpose |
|---|---|---|
| `DSH_G_MEMORY_ENABLED` | `on` | Master kill switch. `off` disables both tool and auto-recall. |
| `DSH_G_MEMORY_AUTO` | `on` | Automatic recall. `off` keeps only the explicit tool. |
| `DSH_G_MEMORY_JUDGE` | `off` | Judgement layer: `off`, `rules`, `chat` or `jev`. Decides whether a turn wants memory at all, **before** retrieval runs; a turn it skips never reaches the gate. `DSH_G_MEMORY_AUTO_MIN_SCORE` used to be documented here and had no consumer — the automatic path stopped reading a fused-score floor when the policy gate replaced it. |
| `DSH_G_MEMORY_JUDGE_THRESHOLD` | `0.5` | Below this confidence a non-explicit verdict does not fire. |
| `DSH_G_MEMORY_JUDGE_TIMEOUT_MS` | `8000` | Decision timeout. Every judge failure degrades to "do not retrieve", never to "retrieve everything". |
| `DSH_G_MEMORY_JUDGE_CHAT_URL` / `_MODEL` / `_KEY_NAME` / `_SESSION` | the opencode-go gateway / `deepseek-flash` / `OPENCODE_GO_API_KEY` / `dsh-g-memory` | The `chat` backend. The key name is resolved from the environment first and then from `$DSH_HOME/.credentials.yaml` — a host that starts a plugin with a fixed `--env` list will not have it in the environment, and a judge that answers 401 degrades to "do not retrieve" silently. |
| `DSH_G_MEMORY_RESIDENT` | `off` | Resident cards: the working set a session starts with, ranked by names the opening message and the workspace share — never by retrieval score. The workspace is the session's own creation cwd, not the host process's working directory. On the opening turn a card block is offered immediately and retrieval still runs; whichever finds more settles the turn, and the cards are used alone only when retrieval finds nothing. |
| `DSH_G_MEMORY_RESIDENT_LIMIT` | `2` | Cards per session. |
| `DSH_G_MEMORY_RESIDENT_MIN_SCORE` | `0.5` | Below this a card has no deterministic reason to be there. |
| `DSH_G_MEMORY_RESIDENT_ENTRY_CHARS` / `_MAX_CHARS` | `320` / `1600` | Per-card and whole-block budgets. The injection frame alone is 792 characters, so a card that does not fit is trimmed rather than dropped. |
| `DSH_G_MEMORY_MIN_CONTENT_CHARS` | `60` | Shortest entry worth injecting, **in Latin-character equivalents**: one CJK character counts two, so `60` is about 30 Chinese characters. Below it the entry is a fragment and is dropped rather than trimmed. Entries from a `user` turn skip this length rule alone — a short instruction is context, not an answer — but still face every shape rule (`json`, `tool-fragment`, `path-only`, `log-dump`, `too-long`). |
| `DSH_G_MEMORY_MAX_ENTRY_CHARS` | `1200` | Longest entry worth injecting, counted in **raw** characters (not weighted, and not exempt for `user` turns). An oversized entry is dropped whole rather than clipped, because a memory cut mid-sentence reads as complete. |
| `DSH_G_MEMORY_EMBED_URL` | `http://127.0.0.1:11439` | Embedding endpoint. |
| `DSH_G_MEMORY_EMBED_MODEL` | `embed-gemma` | Model name sent to the endpoint. |
| `DSH_G_MEMORY_EMBED_QUERY_PREFIX` | *(empty)* | Instruction prepended to every **query** before it is embedded. EmbeddingGemma 2 wants `task: question answering | query: ` (or `task: search result | query: `); leave empty for a model that wants no prefix. |
| `DSH_G_MEMORY_EMBED_DOC_PREFIX` | *(empty)* | Instruction prepended to every **document** (index units, card summaries). EmbeddingGemma 2 wants `title: none | text: ` when the chunk has no title. |
| `DSH_G_MEMORY_LLM_URL` | *(unset)* | Synthesis chat endpoint; unset disables synthesis. |
| `DSH_G_MEMORY_LLM_MODEL` | `deepseek-v4-flash` | Synthesis model. |
| `DSH_G_MEMORY_SYNTHESIS` | `on` | Set `off` to skip synthesis entirely. |
| `DSH_G_MEMORY_CACHE_ENTRIES` | `256` | Synthesis cache size. |
| `DSH_G_MEMORY_CACHE_TTL_MS` | `86400000` | Cache entry lifetime. |
| `DSH_G_MEMORY_ZSTD` | `zstd` | Path to the zstd binary. |
| `DSH_G_MEMORY_INDEX_DIR` | `$DSH_HOME/dsh-g-memory/index` | Where the index lives. |
| `DSH_G_MEMORY_MAX_LOG_BYTES` | `268435456` | Refuse to decompress a session log past this size. |
| `DSH_G_MEMORY_MAX_INDEX_BYTES` | `536870912` | Same ceiling for the index. |
| `DSH_G_MEMORY_AUTO_CANDIDATES` | `8` | Candidate pool depth handed to synthesis. |
| `DSH_G_MEMORY_EXACT` | `on` | Exact arm (VCP 2.0's second stack): quoted phrases, dates, tags and file paths are matched literally and fused as a third RRF arm. `off` restores the two-arm behaviour. |
| `DSH_G_MEMORY_TIMELINE_BOOST` | `0.15` | Month-tier nudge (VCP 2.0's VCPTimeLine): a fused hit from a month whose digest matches the query is multiplied by `1 + n`. `0` disables it. |
| `DSH_G_MEMORY_SYNTHESIS_MAX_CHARS` | `1200` | Synthesis output cap. |
| `DSH_G_MEMORY_LLM_TIMEOUT_MS` | `60000` | Synthesis request timeout. |
| `DSH_G_MEMORY_LLM_KEY_NAME` | `OPENCODE_GO_API_KEY` | Credential to look up for a non-loopback endpoint (env, else `$DSH_HOME/.credentials.yaml`). |
| `DSH_G_MEMORY_LLM_HEADERS` | *(unset)* | Extra request headers as JSON. opencode-go answers `400 MissingSessionID` without `x-opencode-session`. |
| `DSH_G_MEMORY_AUTO_STATS` | `$DSH_HOME/dsh-g-memory/auto-recall-stats.jsonl` | Path to a JSONL decision log: one line per gate, injection, skip and failed recall. `scripts/telemetry-report.mjs` reads it. On by default — this variable moves the file, it does not switch telemetry on. The log is rotated to `<path>.1` once it passes 8 MB (one previous generation is kept), because one line per model step from every host grows without bound. |
| `DSH_G_MEMORY_RERANK_KEY` | — | Bearer token for the reranker, if it needs one. |
| `DSH_G_MEMORY_RERANK_PATH` | `/v1/rerank` | Reranker route, for servers that do not use the default. |
| `DSH_G_MEMORY_RERANK_TIMEOUT_MS` | `30000` | Rerank request timeout. |
| `DSH_G_MEMORY_CARDS` | `$DSH_HOME/dsh-g-memory/cards.ndjson` | Card store path. |
| `DSH_G_MEMORY_INDEX_LAYER` | `on` | The one-line memory index in every system prompt. `off` removes the channel entirely (no section, no reads). |
| `DSH_G_MEMORY_INDEX_LAYER_MAX_CHARS` / `_MAX_CARDS` / `_LINE_CHARS` | `1600` / `40` / `72` | Budget of the index block, number of entries, and how much of a summary one entry shows. |
| `DSH_G_MEMORY_INDEX_LAYER_STALE_DAYS` | `90` | Zero-read cards older than this are hidden from the index. `0` disables the rule. |
| `DSH_G_MEMORY_CARD_MIRROR` | `on` | `off` disables the human-readable `cards/MEMORY.md` mirror, for reading as well as writing. |

Every knob below can also be set per deployment in the composition
(`config.policy`), which takes precedence over the environment:

| Variable | Default | Purpose |
|---|---|---|
| `DSH_G_MEMORY_GATE` | `0` | Final-score floor for the long-term tier, on the cross-encoder's scale (relevant pairs score positive). |
| `DSH_G_MEMORY_MARGIN_GATE` | `0` (off) | Head-margin floor for the automatic path: inject nothing when `score[0] − score[2]` falls below it. Measured on this corpus (134 answerable, 8 unanswerable): AUC 0.786, and at `1.18` the negatives admitted fall 8/8 → 2/8 while **24% of answerable turns lose their memory**. Off by default because eight negatives is thin evidence. |
| `DSH_G_MEMORY_RECENT_DAYS` | `0` | Age still counted as the recent tier. `0` disables the tier, because VCP's recent layer is a small separate window, not "anything from today" — applied by age over one index it exempts nearly everything. |
| `DSH_G_MEMORY_RECENT_GATE` | `-Infinity` | Floor for the recent tier. |
| `DSH_G_MEMORY_MID_DAYS` | `7` | Age still counted as the mid tier. |
| `DSH_G_MEMORY_MID_GATE` | `-1` | Floor for the mid tier. |
| `DSH_G_MEMORY_DECAY_DAYS` | `0` (off) | `::TimeDecay` period. Off by default: VCP warns it does not suit permanent settings. |
| `DSH_G_MEMORY_DECAY_FACTOR` | `0.5` | Score multiplier removed per decay period. |
| `DSH_G_MEMORY_K_MULTIPLIER` | `1` | Dynamic K — a multiplier on the requested entry count, not a fixed number. |
| `DSH_G_MEMORY_BRIEF_SCORE` | `2` | Score at or above which a candidate gets the full preview. |
| `DSH_G_MEMORY_BRIEF_CHARS` | `200` | Preview size for a marginal candidate. |
| `DSH_G_MEMORY_FULL_CHARS` | `400` | Preview size for a confident one. |
| `DSH_G_MEMORY_MAX_ENTRIES` | `3` | Hard cap on injected entries. |
| `DSH_G_MEMORY_MAX_TOTAL_CHARS` | `1200` | Hard cap on the **whole injected block**, frame included. |
| `DSH_G_MEMORY_RECALL_MODE` | `hybrid` | `context` (inject only), `tools` (tool only) or `hybrid`. |
| `DSH_G_MEMORY_CONSOLIDATE` | `off` | Enables the self-cycling consolidation pass. Same switch as `consolidate.enabled` in a composition, which is the way to set it in a deployment; a composition value wins over the environment. |
| `DSH_G_MEMORY_CONSOLIDATE_HOURS` | `24` | Minimum interval between consolidation runs. |
| `DSH_G_MEMORY_CONSOLIDATE_MIN_TURNS` | `5` | Material gate: turns a session needs before it is worth distilling. |
| `DSH_G_MEMORY_CONSOLIDATE_IDLE_MS` | `600000` | Idle time that counts as "this session finished". |

## CLI

```bash
node bin/dsh-g-memory.mjs plugincheck      # verify the mount WITHOUT restarting DSH
node bin/dsh-g-memory.mjs selfcheck        # verify the embedding endpoint
node bin/dsh-g-memory.mjs build            # build the index from session logs
node bin/dsh-g-memory.mjs build --no-tool  # conversation only (smaller index)
node bin/dsh-g-memory.mjs build --no-tool-calls   # skip what write/edit wrote
node bin/dsh-g-memory.mjs stats            # composition and on-disk size
node bin/dsh-g-memory.mjs stats --export   # aggregate usage summary, safe to paste publicly
node bin/dsh-g-memory.mjs recall "when did we fix the title server?"
node scripts/workspace-key.mjs               # which session directory this workspace maps to
```

`workspace-key` answers "are this project's conversations grouped, and does the memory
index see them?" It prints the directory DSH stores a workspace's sessions in, how many
are there, and how many of those the index holds units for. The rule is transcribed from
the harness (`dsh-session-persistence-jsonl`'s `projectKey`) and was verified against this
machine: the derived key equalled the real directory name for 10 of 10 sessions with a
readable log header.

### `plugincheck` — run this after changing the tool definition

A plugin that fails while loading costs **only its own tool**. Nothing else
breaks, no message appears in the conversation, and the harness looks perfectly
healthy — the tool is just quietly absent from the list. Nothing in the model's
view hints that memory exists and is broken.

The usual cause is a tool schema the registry rejects. The Harness accepts a
deliberately small JSON Schema subset — `type`, `oneOf`, `properties`,
`required`, `additionalProperties`, `items`, `enum`, `const`, plus `description`
/ `title` / `default` / `examples` — and throws from `register()` on anything
else. `minimum` and `maximum` are **not** in it, which is why the `limit`
parameter carries an `enum` instead.

`plugincheck` loads `lib/index.js` through a fake registry that applies the
registry's real preconditions, using the Harness's own `assertSupportedJsonSchema`
when a checkout is reachable. It exits non-zero on a definition the real registry
would reject, so the failure surfaces in a second instead of after a restart spent
wondering why the tool never appeared.

```bash
node bin/dsh-g-memory.mjs plugincheck
# plugin       dsh-g-memory
# tool         memory_recall (timeout 60000ms)
# result       OK — the registry accepts this definition
```

`DSH_CHECKOUT` overrides the checkout path it looks for the validator in.

### What leaves the machine: nothing

The plugin has no telemetry and no update check. Everything it writes stays in
`$DSH_HOME/dsh-g-memory/` — the index, the cards, and a decision log
(`auto-recall-stats.jsonl`, rotated at 8 MB) that records one line per gate
decision so a failed recall can be diagnosed without replaying transcripts.

That log is *not* anonymous: it holds the capped query text, session ids and the
working directory. It is a local file at mode 0600, and it is never sent
anywhere.

When a report needs numbers, `stats --export` reads that log and prints an
aggregate table — event counts, gate pass rate, injection count and size, error
count, distinct sessions. It is built as a whitelist: query text, paths, session
ids and free-text reasons are never copied into the output, and
`scripts/test-stats-export.mjs` feeds it a log full of fake secrets and asserts
none of them appear. Copy the table into an issue yourself; nothing is uploaded.

```bash
node bin/dsh-g-memory.mjs stats --export --file /path/to/auto-recall-stats.jsonl
```

Environment:

| Variable | Default | Purpose |
|---|---|---|
| `DSH_G_MEMORY_EMBED_URL` | `http://127.0.0.1:11439` | embedding endpoint |
| `DSH_G_MEMORY_EMBED_MODEL` | `embed-gemma` | model name sent to the endpoint |
| `DSH_G_MEMORY_EMBED_QUERY_PREFIX` | *(empty)* | prepended to query text (e.g. `task: question answering | query: `) |
| `DSH_G_MEMORY_EMBED_DOC_PREFIX` | *(empty)* | prepended to document text (e.g. `title: none | text: `) |
| `DSH_G_MEMORY_EMBED_TIMEOUT_MS` | `120000` | per-request timeout |
| `DSH_G_MEMORY_EMBED_KEY` | — | bearer token, if the endpoint needs one |
| `DSH_G_MEMORY_ZSTD` | `zstd` | path to the zstd binary |
| `DSH_G_MEMORY_RERANK_MAX_CHARS` | `300` | how much of each document the cross-encoder reads; `0` sends the whole document |
| `DSH_G_MEMORY_LIVE` | `on` | keep the index current from session events without a manual build |
| `DSH_G_MEMORY_LIVE_DEBOUNCE_MS` | `30000` | how often the debounced worker wakes up |
| `DSH_G_MEMORY_LIVE_QUIET_MS` | `90000` | a session must be quiet this long before it is indexed |
| `DSH_G_MEMORY_LIVE_MAX_UNITS` | `400` | units embedded per pass |
| `DSH_G_MEMORY_LIVE_BUDGET_MS` | `20000` | wall-clock budget per pass |
| `DSH_G_MEMORY_CARD_MIN_SIMILARITY` | `0.35` | how similar a card must be to be admitted when no reranker is configured; `0` disables the rule |
| `DSH_G_MEMORY_SYNTHESIS_MARGIN` | `0.2` | synthesise only when the top-two score gap is below this — i.e. when the entries must be assembled; `0` never synthesises and returns verbatim entries |

## Evaluation

Two labelled case sets, with different jobs:

```bash
npm run eval:calibration   # the regression gate: 22 cases, 100% required, index layer only
npm run eval:challenge     # the measured frontier: currently empty (nothing known to fail)
```

The gate passes `--no-cards` on purpose. Scoring both layers is the honest measure of
what the product searches, but the card store is machine-local data that drifts with
use, and a gate must be reproducible: with cards in the pool, a unit-layer regression
can be masked by a card that happens to hold the answer (measured on the earlier
20-case set: 9 of them were also answerable from a card). `npm run eval` keeps both
layers visible; the gate keeps the index layer accountable.

Labelled cases are scored against **both** layers the product searches: index units
and durable cards (`cardEntries`, the same pre-filter and retirement rule the live
paths use). Scoring units alone measured a pool neither path builds — `memory_recall`
and automatic recall put cards and units into one pool and rerank them together — and
cards, being distilled summaries, can hold an answer in one sentence. `--no-cards`
reproduces the old number. Measured when the layer was added: calibration 20/20 either
way and the challenge set 0/2 either way, so no case is card-only today; the change
makes the check measure the right pool rather than moving the score.

`scripts/cases.calibration.json` is a gate — a curated set where every case must pass,
checked against the local index through the real retrieval path. `scripts/cases.challenge.json`
holds cases the system does **not** pass yet, across dimensions the gate does not cover
(multi-fact composition, temporal ordering, and recall of the governance layer itself).
They are kept as a tracked score rather than folded into the gate: a permanently red
gate stops being read, and the point of these cases is to name the weakness precisely.

**It is currently empty, and that is a result.** Its two governance cases were marked
`UNANSWERABLE BY DESIGN` because their answers exist only in tool *arguments* — the
files the agent wrote — which the index did not read at all. The authoring extractor
closed that gap (measured 2/2), so both were promoted into the gate, where they now
guard the coverage they used to measure the lack of.

A third file, `scripts/cases-personal.local.json`, is deliberately **not** in the
repository: its cases quote the machine owner's own notes, and an evaluation does not
need to ship them to be useful.

## Tests

```bash
npm test            # the full chain: 14 stages, 262 checks, no network, no models
npm run test:strict # same, but every skip counts as a failure (release check)
```

The suite is hermetic — stub endpoints, fixture indexes, temp directories — with two
deliberate exceptions: the JSON-schema validator and the Cordis loader are driven for
real, because a mock registry once hid the most likely way this plugin breaks (the
tool silently missing after a restart). Those two need a DSH installation and fail
without one, rather than passing quietly.

CI installs exactly what they load — `@deepseek-ai/dsh-tools` and `@deepseek-ai/cordis`,
about 11 seconds — and points `DSH_CHECKOUT` at it, so the same stages run there on
Node 20 and 22. The full `@deepseek-ai/dsh` application package is 506 MB, so it is not
installed; nothing in the suite needs it.

## License

MIT. This implementation is original work; it borrows *ideas* from several
agent-memory systems (recall-oriented candidate fusion via reciprocal rank
fusion, evidence-preserving synthesis prompts, explicit emptiness over padding)
but contains no third-party code.

It has no runtime dependencies at all, including on the Harness itself: the Host
half reads the `tools` service off `ctx` and never imports a `@deepseek-ai/*`
package. That is deliberate — a bundled dependency would pin this plugin to one
DSH build. `scripts/test-plugin.mjs` and `bin/dsh-g-memory.mjs plugincheck` reach
into a checkout only when one is present, to validate against its schema rules,
and degrade to a weaker check when it is not.
