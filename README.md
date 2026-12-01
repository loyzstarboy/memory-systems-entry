# memory-systems-entry

A memory retrieval system for memeval — [Memory Systems Challenge on make.fun](https://make.fun/bounty/u-keen-tapir-59-memory-systems-challenge-beat-the-3eae6ed7).

[![make.fun](https://make.fun/badge/u-keen-tapir-59-memory-systems-challenge-beat-the-3eae6ed7.svg)](https://make.fun/bounty/u-keen-tapir-59-memory-systems-challenge-beat-the-3eae6ed7)
[![rank](https://make.fun/badge/u-keen-tapir-59-memory-systems-challenge-beat-the-3eae6ed7/loyzstarboy/memory-systems-entry/rank.svg)](https://make.fun/bounty/u-keen-tapir-59-memory-systems-challenge-beat-the-3eae6ed7)
[![reward](https://make.fun/badge/u-keen-tapir-59-memory-systems-challenge-beat-the-3eae6ed7/loyzstarboy/memory-systems-entry/reward.svg)](https://make.fun/bounty/u-keen-tapir-59-memory-systems-challenge-beat-the-3eae6ed7)

## What it does

`main.ts` answers one retrieval case per run (Node 22, standard library
only, no network): it reads `/input/<id>.in` (`{events, request}`) and
writes `/output/<id>.out` (a JSON array of at most `top_k` event ids,
ranked best first, or `[]` when nothing supports the query).

A case passes when the answer names at least one gold id (memeval's
`hit` at 10), or is `[]` when the gold set is empty (memeval's
`empty_result_correct`). The hidden suite is 30 cases worth 100 points
(22 with evidence, 73 points; 8 without, 27 points). memeval's own
baselines score 27 (`null`), 25 (`recent`) and 65 (`bm25`) on it.

## Method

1. **Eligibility filter (the gold rule).** An event can be evidence only
   when it is the asking user's own, not superseded/archived, not
   resolved, not an open question, not pinned, its scope is not
   `user:universal`, and its scope shares a domain with the query's
   scope (no scope = every scope). Verified on all 77 public dev cases:
   every gold id is eligible, zero exceptions. Pinned facts, open
   questions, universal preferences and superseded beliefs are removed
   before ranking instead of down-weighted.
2. **Ranking over the eligible events.** BM25 (k1=1.2, b=0.75) on the
   content, plus a name field (`canonical_name` + `aliases`, +3.0 per
   exact token) for alias resolution (`GHA` → GitHub Actions,
   `k8s` → Kubernetes, `ReactJS` → React), with fuzzy tiers underneath:
   substring (+1.8 name / +0.8 content), edit-distance-1 or one
   adjacent transposition (+1.2 name / +0.5 content), and a small
   residence synonym tier (`live` ↔ `moved`/`based`/`reside`) for
   relation questions.
3. **Empty decision.** A blank query answers `[]`. Otherwise the top-10
   is returned only when the best eligible score reaches 3.0, or one of
   three narrow rescues fires: a single-token query whose token
   fuzzy-matches a name; a location question whose top event names a
   place; a top event matching exactly one query token through a fuzzy
   name hit sharing a ≥3-letter prefix (a typo of a real name — the
   prefix bar keeps counter-signals such as `mango` vs `mongo` out).

## Measured on the public dev set (77 cases, 100 points)

| system | points | cases passed |
| --- | --- | --- |
| memeval `bm25` (no filter, no threshold) | 60 | 46/77 |
| + eligibility filter + threshold | 78 | 62/77 |
| + alias field + fuzzy tiers | 93 | 71/77 |
| **this entry (+ numbered-alias discount)** | **99** | **76/77** |

Remaining dev failure is a single deliberate boundary case (dev-069,
1 point: a lexically strong distractor labelled non-evidence). dev-007
was fixed by the numbered-alias discount (a name token coming only
from an alias that also names a number, e.g. "chapter 7", earns the
substring tier instead of the exact-name bonus). Every further rescue
tried for dev-069 traded the point for one or more empty cases, so
none was kept. Each run takes well under
0.1 s per case locally (cap is 0.9 s).

## Run

```sh
node main.ts
```

Reads `/input/<id>.in` (or `$MAKEFUN_INPUT_DIR`), writes
`/output/<id>.out` (or `$MAKEFUN_OUTPUT_DIR`). Node 22 or later, no
dependencies. Deterministic: ties break by event id, no clock, no
randomness, no network.

## Files

- `main.ts` — the whole system

## License

MIT — see [LICENSE](LICENSE).

---
Built for the [Memory Systems Challenge on make.fun](https://make.fun/bounty/u-keen-tapir-59-memory-systems-challenge-beat-the-3eae6ed7?ref=pf7ed7hz).
