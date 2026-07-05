# Design memo: Comunica, asynciterator, and (fused) ES async iterables

**Audience:** Comunica / asynciterator maintainers.
**Status:** design memo for discussion — no code change proposed here beyond what is already
open as a draft PR.
**Basis:** four measurement campaigns plus two working prototypes, July 2026. All numbers are
from Node v25.1.0 on Apple M1 (arm64, macOS), asynciterator 3.10.0, medians of 7 in-process
reps after 2 warmups unless noted. Every number below is reproducible from the benchmark
scripts referenced inline; the underlying reports are
[`SYNTHESIS.md`](SYNTHESIS.md), [`asynciterator-gap-FINDINGS.md`](asynciterator-gap-FINDINGS.md),
[`async-iterables-FINDINGS.md`](async-iterables-FINDINGS.md),
[`parallel-iteration-FINDINGS.md`](parallel-iteration-FINDINGS.md),
[`beyond-5x-parallel-RESEARCH.md`](beyond-5x-parallel-RESEARCH.md),
[`prior-art-survey.md`](prior-art-survey.md), and the prototypes in
[`batched-prototype/`](batched-prototype/README.md) and `parallel-prototype/`.

---

## 1. TL;DR / recommendation

1. **Do not do a 1:1 rewrite of operator internals onto async generators.** Measured: a
   10-stage/100k-item map/filter pipeline is **~6.5× slower** as chained async generators than
   asynciterator's flow mode (120.8 ms vs 18.7 ms), and the gap is *spec-mandated*, not a V8
   quality issue. No engine work fixes it (§2).
2. **A native-ES move is nonetheless viable — but only if it re-implements asynciterator's own
   core idea natively.** asynciterator is fast because operator chains compose *synchronously*
   inside `read()` and asynchrony is reserved for state transitions. An ES design that keeps
   that shape — an **operator compiler that fuses each run of pure operators into one async
   generator** — recovers **~5×** of the naive gap at zero latency cost, and is
   consumer-observably identical (§3.1). This is the primary lever.
3. **Batching** (vectorized operators, `AsyncIterable<Bindings[]>`) amortizes the residual
   per-item microtask turn: **~2.2–2.6× end-to-end** over asynciterator flow mode on a
   Comunica-shaped workload — *if and only if* the batch size stays at the I/O unit. Over-batch
   and `take(k)`/first-result flips to a measured **4× loss** (§3.2).
4. **Parallelism is orthogonal and mostly about I/O overlap, not cores.** The immediately
   shippable piece needs no migration at all: an in-order **`ParallelTransformIterator`** for
   asynciterator (draft: [jeswr/AsyncIterator#8](https://github.com/jeswr/AsyncIterator/pull/8))
   gives ~4× at concurrency 4 and ~8× at 8 on I/O-bound transforms, ~2.5× even at
   concurrency 1 on a hot path. True multicore helps **only** CPU-bound work, and for
   binding-sized items **only** with a dictionary-encoded columnar SharedArrayBuffer layout —
   object-shaped bindings on workers *lose outright* (0.16×) (§3.3).
5. **Migration path:** adopt the parallel transform iterator now (keep asynciterator); build a
   fusing operator compiler and page-aligned batching as the medium-term architecture; treat
   columnar-SAB multicore as a long-horizon experiment gated on data-model work and two Stage-2
   TC39 proposals (§4).
6. A native move also **fixes a real correctness gap**: asynciterator's `Symbol.asyncIterator`
   bridge implements neither `return()` nor `throw()`, so `for await` + `break` leaks the
   source today (§6).

Nothing here dismisses asynciterator's design. The measurements say the opposite: its
sync-core/async-boundary architecture is the *reason* it beats the naive native approach by
6.5×, and the winning ES design is that same idea expressed in the native protocol.

---

## 2. The honest baseline: a naive async-generator rewrite regresses ~6.5×

The natural translation — every operator becomes an `async function*`, stages compose with
`for await` — was benchmarked head-to-head against asynciterator on an identical pipeline
(integer source → N alternating map/filter stages → count sink, M = 100k;
`pipeline-bench.js`, `promise-count.js`):

| implementation (N=10 stages) | wall (ms) | promises per item·stage |
|---|---|---|
| ES async generators, per item | **120.8** | 4.4 |
| asynciterator flow mode | **18.7** | ~0 (3 promises *total*) |
| asynciterator consumed via `for await` | 24.1 | 0.2 (O(M), stage-independent) |

Why this is not fixable:

- The ES async-iteration protocol mandates **≥1 microtask turn per item per stage boundary**.
  Turn count is spec-observable (any concurrently scheduled microtask can count the
  interleavings), so no conforming engine may resume synchronously. Awaiting an
  already-resolved promise costs ~38 ns on this box; at N=10 stages the *semantic floor* alone
  (~380 ns/item) already exceeds asynciterator's ~187 ns/item **total**.
- V8 is not the bottleneck. Reading V8 tip-of-tree (15.2) against Node's V8 14.1: the
  meaningful non-spec overheads (await closure allocation, wrapper promises, reaction jobs)
  have **already been claimed** upstream (`AsyncResumeTask`, non-thenable fast paths — "saves
  ~3 heap allocations per yield") and will reach Node with V8 15.x. None of them change tick
  counts. Perfect engine work takes the 6.5× gap to a best case of **~2× — still a
  regression** — against an asynciterator baseline that is itself improving (the jeswr fork
  PR series #2–#7 cuts asynciterator's own hot paths 2–16× per scenario, ~10–20% Comunica
  end-to-end on a WatDiv smoke test). Details:
  [`async-iterables-FINDINGS.md`](async-iterables-FINDINGS.md) §5–6,
  [`asynciterator-gap-FINDINGS.md`](asynciterator-gap-FINDINGS.md) §2, §4.

So the question is not "asynciterator vs async generators" — the naive form of that contest
is settled in asynciterator's favour. The question is whether asynciterator's *architecture*
can be expressed natively with the same (or better) economics. It can, via three orthogonal
levers.

---

## 3. The three orthogonal levers

### 3.1 Fusion (sync-core / async-boundary) — the primary lever, ~5×, latency-free

**What it is.** Collapse a run of *pure, synchronous* operators (map, filter, project, the
binding-rename/extend family) into **one** async generator that applies the composed function
per item, instead of N chained generators each paying its own turn. This is exactly what
asynciterator's `MappingIterator` does inside `read()` (and what fork PR #4 extends with
`_chainMaps`); an ES "operator compiler" reproduces it natively: at pipeline construction
time, walk the logical plan, and for each maximal run of pure operators emit a single fused
generator. A genuine `await` (real I/O) is a hard fusion boundary.

**Measured** (`batched-prototype/fusion-bench.js`, 100k items, per-item granularity;
ticks/item counted by an independent self-rescheduling microtask chain):

| N stages | naive ticks/item | fused ticks/item | naive wall | fused wall | speedup | TTFR |
|---|---|---|---|---|---|---|
| 3 | 8 | 4 | 45.3 ms | 22.1 ms | 2.0× | improves |
| 5 | 12 | 4 | 65.7 ms | 21.9 ms | 3.0× | improves |
| 10 | **22** | **4** | 120.3 ms | 24.0 ms | **5.0×** | improves |

Fused tick cost is **constant in N** (~4: source yield + fused yield); the per-*stage*
multiplier disappears entirely, and time-to-first-result has **zero cost** (it actually
improves, since intermediate generator hops vanish).

**Observability** (17 assertions in `batched-prototype/test.js` + `fusion-test.js`): fused vs
naive are byte-identical on values, order, completion, error value *at the same item
position*, source pull counts on early exit, and exactly one item per consumer await. The
single observable difference is internal microtask-turn count, visible only to an
independently scheduled microtask chain (12 vs 4 turns/item at N=5). **asynciterator already
makes exactly this trade** — its stage chain is synchronous inside `read()` — so this is not a
new semantic risk for Comunica; it is the existing semantics, carried over.

**The boundary rule matters.** A negative test fuses across a *real* per-item await: data
stays identical, but external macrotasks are starved between items (`[1,1,1,1]` →
`[0,0,0,0]` observed turns). Only pure-sync segments fuse; every genuine suspension ends a
fusion run. This keeps the transformation mechanical and auditable.

**Cost:** an operator-compiler layer (plan-time, not per-item), and a purity annotation on
operators. Comunica's actor/mediator architecture already knows which of its operators are
pure by construction, so the annotation burden is one flag per operator actor.

### 3.2 Batching (vectorized operators) — ~2.2–2.6× end-to-end, but batch at the I/O unit

**What it is.** Change the inter-operator contract from `AsyncIterator<Bindings>` to
`AsyncIterable<Bindings[]>`: one microtask turn per *batch*, stages loop synchronously within
a batch. This amortizes the one residual per-item turn that fusion cannot remove
(fused+batched: 0.004 ticks/item).

**Measured on a Comunica-shaped workload** (`batched-prototype/bench.js`: 100k paged
`{s,p,o}` bindings, 1000/page, 8 stages with allocating maps as an extend/project would,
33,333 results, latency 0 = warm local store):

| case | wall | vs asynciterator flow mode |
|---|---|---|
| naive async generators | 76.7 ms | 0.17× |
| asynciterator (flow mode) | 12.7 ms | 1.00× |
| batched B=1 | 75.9 ms | 0.17× |
| batched B=16 | 12.1 ms | 1.05× (crossover) |
| batched B=256 | 5.8 ms | 2.20× |
| **batched B=1000 (= page size)** | **5.0 ms** | **2.57×** |
| batched B=4096 | 5.7 ms | 2.25× |

Honesty about the multiple: on *protocol overhead alone* the batched pipeline is ~6.7×
(micro-shape re-run: 22.8 ms vs 3.4 ms) and ~13× above the shared source-materialization
floor (~4.3 ms of binding-object construction paid by every implementation). The visible
end-to-end multiple, **2.2–2.6×**, is bounded by real per-item work — and when I/O dominates
(1 ms/page), everything converges to ~1.1–1.2×. Protocol overhead matters exactly when data
is cheap to produce.

**The latency trap — this is the operative design rule.** From the same runs:

| scenario | asynciterator | batched B=page | batched B=4096 |
|---|---|---|---|
| TTFR, latency 0 | 0.036 ms | 0.058 ms | **0.243 ms (~7× worse)** |
| TTFR, 1 ms/page | 1.22 ms | 1.27 ms | **6.25 ms (5 pages buffered)** |
| `take(100)`, latency 0 | 0.18 ms | 0.05 ms (3.6× win) | 0.22 ms (0.8×) |
| `take(100)`, 1 ms/page | 1.51 ms | 1.26 ms | **6.19 ms — a 4× LOSS** |

Batching *up to* the I/O granularity is free — the page arrives as a unit anyway, so
B ≤ pageSize adds no latency and still wins early-`take` by 3.5–4.6×. Batching *past* it buys
throughput with first-result latency and buffering, and flips LIMIT-k queries into
regressions. **Rule: batch at the natural I/O unit (quad-pattern page, HTTP response chunk,
join partition); grow past it only for consume-everything workloads, ideally adaptively
(first batch small, then geometric — the standard vectorized-engine trick).** For a SPARQL
engine whose users care about streaming first results, this is not a footnote; it is the
difference between a win and a visible regression on `LIMIT 10`.

**Cost:** this is the expensive lever — a breaking operator-contract change (major version,
whole actor ecosystem), and per-batch rather than per-item backpressure granularity.
Operators needing item-level interleaving (fair union merge, LIMIT-1 short-circuit) need
explicit flush handling. Fusion (§3.1) does *not* require this and should not be held hostage
to it.

### 3.3 Parallelism — I/O overlap now; multicore only via columnar shared memory

Three distinct mechanisms with very different economics
([`parallel-iteration-FINDINGS.md`](parallel-iteration-FINDINGS.md),
[`beyond-5x-parallel-RESEARCH.md`](beyond-5x-parallel-RESEARCH.md)):

**(a) In-thread bounded prefetch — 1.39×, safe, already the ecosystem default.** Per-stage
read-ahead (measured 1.39× on an I/O pipeline) is exactly what asynciterator already does
(`maxBufferSize` 4, `autoStart`), what Node streams do (HWM 16), and what Web Streams do. The
only deviation is ≤ buffer-size wasted pulls on early exit — a producer that cannot tolerate
that is already broken in this ecosystem. Nothing to decide here; keep it.

**(b) In-thread ordered parallel transform — 4×/8× on I/O, zero migration cost.** Probed
against the dist Comunica actually uses: asynciterator serializes async transforms even with
a full buffer (8 items × 10 ms with `maxBufferSize: 8` took 90 ms, max 1 transform in
flight). That is concrete unexploited headroom, and it needs no architectural change. The
draft **`ParallelTransformIterator`** ([jeswr/AsyncIterator#8](https://github.com/jeswr/AsyncIterator/pull/8),
exposed as `iterator.parallelMap(map, { concurrency })`) runs up to C mappings concurrently
while emitting **in source order**, with error-at-position, bounded read-ahead
(≤ `maxBufferSize + concurrency`), and `destroy()` voiding in-flight work. Measured
(`perf/ParallelTransformIterator-perf.js` in that branch):

| pipeline | time |
|---|---|
| 64 items × 10 ms, sequential `transform` | 705 ms |
| `parallelMap` concurrency 4 | 176 ms (**~4.0×**) |
| `parallelMap` concurrency 8 | 88 ms (**~8.0×**) |
| 1M items no latency, sequential `transform` | 626 ms |
| `parallelMap` concurrency 1 | 252 ms (**~2.5×** — sync drain loop vs task-per-item) |

The one semantic relaxation is that the mapper runs speculatively (it may be invoked for
items never emitted, and its side effects complete out of order) — so it must be
side-effect-free, same contract as RxJS `mergeMap` or `p-map`. Critically for Comunica: **the
engine's own operators (bind-join HTTP requests, link-traversal dereferences, per-binding
service calls) are pure by construction from the engine's point of view**, so the engine can
auto-apply this internally and expose strict semantics at the boundary; opt-in is only forced
where user callbacks enter the pipeline. Hard bound: this overlaps *waiting* only — a
busy-CPU pipeline measured exactly **1.00×**. And it is not free on hot paths: the in-thread
ordered-parallel wrapper costs ~2× on a zero-latency loop, so wrap only stages that actually
await I/O.

**(c) True multicore — only for CPU-bound work, and object-shaped bindings lose.** Measured
worker_threads economics (`parallel-prototype/bench-transfer.js`, `bench-crossover.js`,
`bench-columnar.js`; M1 = 4 performance + 4 efficiency cores):

- The per-item tax is the message-port protocol, not serialization: **postMessage roundtrip
  ~11.6 µs/item** for a `{s,p,o}` binding (structuredClone of the same binding is only
  0.8 µs). Batching amortizes it to ~1.4 µs/item at batch 64, ~1.0 µs at 1024.
- **Crossover:** per-item clone transfer breaks even at **~10–18 µs of compute per item**;
  batched clone at **~1.5–2 µs/item**. Below roughly **1 µs of work per item, multicore loses
  at every worker count** — a trivially transformed `{s,p,o}` binding (~0.14 µs of work)
  peaks at **0.16×**, i.e. a 6× *slowdown*, and adding cores adds transfer, not throughput.
  This is Comunica's most common shape. Where it does pay: a heavy per-item transform reached
  **9.2×** vs the fused single thread (batched clone, 8 workers, ~5.6 µs/item of work).
- **The only multicore path for binding streams is zero-copy:** dictionary-encode terms to
  u32 IDs, store `s`/`p`/`o` as `Uint32Array` columns over SharedArrayBuffers, and send
  workers `[lo,hi)` **range tasks** (three integers, never the data). Measured on 2M triples,
  checksum-verified: **4.77× vs the optimally-fused single-thread columnar loop**, **38× vs a
  fused per-item async pipeline**, and **153× vs the naive 4-stage async pipeline** — for
  *light* per-item work, the exact regime where the clone path loses. Shared memory removes
  the transfer term from the crossover equation entirely; scaling is near-linear on the 4
  P-cores. For contrast, the same bindings pushed as cloned objects cost ~5–6 µs/item *no
  matter the compute*. Comunica already has dictionaries in several stores; the missing
  prerequisite is a **columnar binding representation** — a data-model change that is bigger
  than any iterator API, which is why this is the long-horizon lever, not the first one.

---

## 4. Recommended architecture and migration path

Incremental, lowest-risk first; each step pays for itself independently and none blocks the
next.

**Now — no migration, keep asynciterator.**
- Land/adopt the in-order **`ParallelTransformIterator`**
  ([jeswr/AsyncIterator#8](https://github.com/jeswr/AsyncIterator/pull/8)) and apply it to
  Comunica's I/O-bound transform actors (bind-join requests, link traversal, SERVICE):
  4×/8× on I/O overlap, 2.5× even at concurrency 1 on hot paths, 100% coverage, no semantic
  change at the pipeline boundary.
- Continue the asynciterator hot-path series (jeswr fork PRs #2–#7: hidden-class stability,
  shared job queue, fused sync transforms, flow flag, setProperty allocation — measured
  ~10–20% Comunica end-to-end). These narrow the gap a future migration must clear, which is
  the right direction: the migration case should rest on architecture, not on a stale
  baseline.

**Medium term — the fusing operator compiler, then page-aligned batching.**
- Introduce a plan-time **operator compiler** that fuses each maximal run of pure operators
  into one async pass (§3.1: ~5× on tick-heavy pipelines, zero latency cost,
  consumer-observably identical). This is the step that makes native ES iteration *viable*:
  it carries asynciterator's sync-core idea into the native protocol, and it is where the
  `return()`/`throw()` correctness fix (§6) arrives for free. It can be introduced behind the
  existing iterator interface and rolled out actor-by-actor.
- Where profiles show consume-everything pipelines dominating, adopt **batched operator
  contracts at the I/O unit** (§3.2: 2.2–2.6× end-to-end, crossover B≈16, best at B=page).
  Keep batches at or below the I/O unit by default; grow adaptively only for throughput-bound
  queries. This is the breaking change — schedule it with a major version, and do not couple
  fusion to it.

**Long term / experimental — columnar multicore.**
- **Dictionary-encoded columnar bindings in SharedArrayBuffer + range-task workers** for
  genuinely CPU-bound stages (canonicalization-style hashing, regex/geo/date SPARQL
  functions, bulk aggregation): the only real multicore path for binding streams (4.8× vs the
  best single thread, 38–153× vs per-item async pipelines). Prerequisite: the columnar
  binding representation itself.
- Standards dependencies to track, all additive: **module expressions** (TC39 Stage 2) for
  shipping pure mappers to workers without separate files; **shared structs** (Stage 2) for
  the ergonomic zero-copy tier above raw SABs; and a **fused-composition allowance in the
  async-iterator-helpers spec text** so that spec-controlled helper chains may legally
  compose synchronously — the issue draft is at
  [`tc39-fused-composition-ISSUE.md`](tc39-fused-composition-ISSUE.md) (precedent:
  ecma262 #1250, which took `await` from 3 ticks to 1). None of these block the medium-term
  plan; they make the long-term tier ergonomic.

---

## 5. What NOT to do

- **A naive async-generator swap of operator internals.** Measured ~6.5× regression,
  spec-floored, not fixable by V8 (best engine-side case still ~2× slower than asynciterator
  3.10.0, ~4–6× slower than the fork's post-#7 numbers). §2.
- **Object-shaped bindings on worker threads.** 0.16× on the common tiny-binding/cheap-
  operator shape; the ~11.6 µs/item port protocol and ~5–6 µs/item clone floor dwarf
  sub-microsecond per-binding work at any worker count. §3.3(c).
- **Over-batching.** Past the I/O unit, TTFR degrades ~5–7× and `take(100)` flips to a
  measured 4× loss (B=4096, 1 ms/page). Batch size is a latency knob, not just a throughput
  knob. §3.2.
- **Hand-rolled SharedArrayBuffer streaming rings.** Our streaming SPSC-ring prototype
  deadlocked via Atomics lost-wakeup on final partial batches at large n — one such bug was
  found and fixed, and at least one more remains. Correct, backpressured, ordered zero-copy
  streaming across agents is genuinely hard at the memory-model level; use
  correct-by-construction pre-partitioned range tasks (viable whenever a column's length is
  known), and treat streaming shared-memory channels as something that must arrive as a
  *provided primitive*, not per-project code.
  ([`beyond-5x-parallel-RESEARCH.md`](beyond-5x-parallel-RESEARCH.md) §4.)
- **Wrapping zero-latency stages in parallel/prefetch machinery.** The ordered-parallel
  wrapper costs ~2× on hot synchronous-ish loops; apply it only where a stage genuinely
  awaits I/O. §3.3(b).

---

## 6. A correctness note: the ES bridge is weaker than ES semantics

Probed on the dist Comunica uses (asynciterator v3.9.0, `asynciterator-probe.js`): the
`Symbol.asyncIterator` adapter implements **neither `return()` nor `throw()`**. Consequences
today:

- `for await (… of iterator) { … break; }` leaves the source open and running
  (`source.done === false` after the break) — the JSDoc itself warns about uncaught-error
  leaks on partial consumption.
- Only one pending `next()` is supported (a second concurrent call clobbers the first
  resolver), where ES async generators queue concurrent `next()`s per spec.
- Errors travel out-of-band as events and can jump ahead of buffered items (`tryResolve`
  checks `pendingError` first), so position-ordered error delivery — which native ES
  iterables guarantee — is already not guaranteed across an asynciterator pipeline.

Two implications. First, any "must not change observable behaviour" bar for a migration has
to say *which* contract it means — the native-ES contract is in some respects **stronger**
than what Comunica relies on today, which gives the migration semantic headroom (the fusion
and batching prototypes were verified against the strong contract: `return()` propagation on
break, error-at-position, exact source pull counts). Second, a native move is not only a
performance play: it *fixes* early-termination resource cleanup (`LIMIT` queries closing
upstream HTTP work promptly) rather than merely preserving the status quo. In the interim,
implementing `return()` on the existing bridge would be a worthwhile standalone fix.

---

## 7. Summary table

| Lever | Measured | Cost | When |
|---|---|---|---|
| Naive async-generator swap | **0.15×** (6.5× regression) | — | never |
| Fusion (pure-operator runs → one async pass) | **~5×** on tick-heavy pipelines; TTFR improves | operator compiler + purity flags; non-breaking | medium term, the primary lever |
| Batching at the I/O unit | **2.2–2.6×** end-to-end (crossover B≈16; ~13× on pipeline overhead above the source floor) | breaking operator contract; latency if over-batched (take(k): 4× loss at B=4096) | medium term, consume-everything paths |
| Bounded prefetch | 1.39× on I/O pipelines | none (ecosystem default) | already in place |
| ParallelTransformIterator (PR #8) | **4× @ C=4, 8× @ C=8** on I/O; 2.5× hot path @ C=1 | pure-mapper contract; keep off zero-latency stages | now |
| Workers, object bindings | **0.16×** (loss) | — | never for tiny bindings |
| Workers, columnar SAB range tasks | **4.8×** vs best single thread; 38–153× vs per-item async | columnar data model; Stage-2 TC39 deps for ergonomics | long term, CPU-bound stages only |

The through-line: asynciterator got the architecture right — synchronous composition inside,
asynchrony at the boundary. The proposal here is to keep that idea, express it in the native
protocol via fusion, amortize what the protocol still charges via I/O-unit batching, overlap
I/O via the in-order parallel transform (available today, no migration), and reserve
multicore for the one representation where it actually pays.
