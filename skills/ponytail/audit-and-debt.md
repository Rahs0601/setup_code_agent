Adapted from https://github.com/DietrichGebert/ponytail (MIT License)

# Ponytail Audit and Shortcut Debt

Report only. Change no code.

---

## Part 1: Whole-repo Audit

Audit the whole repo like the senior developer who just inherited it and will be paged when it breaks. Order of importance: correct, safe, holds under load, tested, fast, lean.

### 1. Map first

- Audit what the user names: a folder, a package, or the whole repo. Nothing named: the whole repo.
- Read the README, deploy and build config, dependency list, entry points and tests.
- Find the expected load and state which load you assumed.
- Trace the main flows end to end: input, storage, output.
- In a big repo, go deep where a mistake costs the most. Say which parts you did not read.

### 2. Look for

1. **Bug:** wrong result, crash, missed edge case, callers that disagree with return values, the same rule applied differently in two places.
2. **Risk:** security holes (injection, weak randomness, secrets in code, missing checks on input), data loss (errors swallowed, wrong write order, no transaction).
3. **Scale:** check-then-write races, repeated work across processes, unbounded memory, a query per item, O(n^2) on big input, per-process state that must be shared.
4. **Missing test:** risky logic (a branch, a parser, money, security, data writes) with no test that fails when it breaks.
5. **Speed:** big slowdowns are problems; small wins are suggestions.
6. **Lean:**
   - `delete`: dead code, unused options, flags and config, speculative features
   - `reuse`: two helpers doing the same thing (keep one, name the path)
   - `stdlib / native`: the standard library or platform already does it
   - `yagni`: interface with one implementation, factory with one product, wrapper that only passes calls through
   - `merge`: near-copies that must change together
   - `split`: one function or class doing several unrelated jobs

### 3. Check before you report

- Every finding needs a concrete case.
- Before calling code unused, grep the whole tree including tests, fixtures, config and dynamic references.
- A shortcut marked with `shortcut:` (or older `ponytail:`) naming its limit is a decision, not a finding, unless expected load already crosses it.
- Propose the smallest fix that works. Prefer fixes that delete code.
- No style taste, no "consider", no vague worries.

### 4. Output

Start with `What this repo does:` in two or three sentences, and the load you assumed.

Group findings (skip empty groups):
- **Must fix:** bug, security, data loss, breaks at expected load.
- **Should fix:** risky code without a test, real slowness, duplication, mixed jobs, unnecessary code.
- **Nice to have:** small speed-ups, shorter forms.

Number findings across all groups (at most 20; if smaller ones were left out, say how many). Each finding has:
- **What this is:**
- **Problem:**
- **Fix:**
- **If we skip it:**

End with:
- `Verdict:` one line: healthy, or what to fix first.
- `Lean: -<N> lines, -<M> dependencies possible.` when lean findings exist.
- `Not checked:` the parts you did not read or could not run.

---

## Part 2: Shortcut Debt Scan

Every deliberate ponytail shortcut is marked with a `shortcut:` comment naming its limit and upgrade path (older code may say `ponytail:`).

### Scan

Run:

```sh
git grep -nE '(#|//) ?(shortcut|ponytail):'
```

Skip hits that are not a deferral (for example, a note about a keyboard shortcut).

### Output

One row per marker, grouped by file:

`<file>:<line>, <what was simplified>. ceiling: <the limit named>. upgrade: <the trigger to revisit>.`

Flag rot risk: any marker with no upgrade path or trigger gets a `no-trigger` tag.

End with `<N> markers, <M> with no trigger.` If nothing is found: `No shortcut debt. Clean ledger.`

### Boundaries

Reads and reports only, changes nothing.
