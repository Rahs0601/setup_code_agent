# AGENTS.md - rules for any AI agent (and human) changing this project

**Start every task by reading this whole file**, before any other step (code changes,
reviews, audits, questions about the project), and again on every new request: it changes.

Then read, in this order:

1. `MEMORY.md` - references (all external paths), FA rules, goal, status and facts. Read it
   completely. Update it after each task with your author name, as its Rules say.
2. `docs/DATA_DICTIONARY.md` - before you write SQL or code that touches ALM data.
3. `docs/ADR.md` - before you change the design. Add a new ADR for a new decision.
4. `docs/PLAN.md` - to find the current open step.

Plans and task lists are local working notes (section 5); the committed record is the
code, the docs, the ADRs and the commit history.

## 1. How to work

1. Read the code you change and its tests first. Never edit what you have not read.
2. Smallest complete change. Delete before you add. No speculative options or layers.
3. Every behaviour change gets a test that fails without it (try it: break the code, see red).
4. Done means: ruff fixed and clean (section 2 project rule 4), `basedpyright` and `ty`
   clean, `pytest` green in a clean `uv` env (all runtime dependencies are in
   `[project] dependencies`, no extras), docs updated (every doc the change affects, see
   section 4: README / HLD / DEV_DESIGN / ADR / DATA_DICTIONARY / CAPABILITIES_AND_GAPS /
   PLAN / MEMORY / docstrings), the local task item marked `[x]` with *how it was
   checked*, and a commit on a feature branch (section 6).
5. **ALM data is read-only, always**: SELECT, SHOW, DESCRIBE and information_schema only.
   No DDL, DML or Volume writes on ALM, ever. Never work around a permission error. FA
   proposes new items, changes and links; an engineer approves; FA never writes to ALM.
   FA owns one schema (ADR-013): DDL for its views and writes to its own tables (for
   example the feedback log, which grows with every run) are allowed there, through one
   write function. A new FA table or Volume needs an ADR first.
6. **No test items in a database or Volume.** Never insert, upload or run test data
   against real tables or Volumes. Live checks are read-only (SELECT, dry runs). Unit
   tests use fakes (a fake `DataService` subclass or stubbed methods). `tests/conftest.py`
   blocks every network call (SQL warehouse, Databricks SDK, real LLM, Genie, URLs) and
   MLflow in every test, so a test that reaches a real service fails - never remove or
   bypass that guard. If you find test rows, report them with owner and time; delete
   only after the user confirms, with a backup first.
7. Say what you could not verify. Never weaken a test to make it pass.
8. **`docs/PLAN.md` lists open steps only** (it is the backlog of FA). When a step is
   done, remove it in the same change (no strikethrough, no "done" note), renumber the
   list and update every reference to the numbers. Record the outcome as the ADR's
   status line (summary and the ADR section) and the build / test detail in
   `docs/DEV_DESIGN.md`; a partly done step keeps only its open part.
9. **No hot fixes or workarounds.** Fix the root cause. A workaround is allowed only when
   absolutely no real fix exists (e.g. the bug is in a third-party library and no fixed
   release exists). Then: tell the user it is a workaround and why, record the root cause
   and the removal condition in the ADR, and add an open step to `docs/PLAN.md` to
   remove it.
10. Every query that returns item data applies the project ACL (ADR-004). Every answer
    gives evidence (item IDs, link types) and names the data gaps it hit.

## 2. Coding standards

### Layers (who may import what)

| Layer | Files | May use |
| --- | --- | --- |
| Agent | `src/feature_agent/agent/` (graph, prompts) | tools; graph nodes are thin |
| Tools | `src/feature_agent/tools/` (one capability per file) | DataService, llm_helper, process_text |
| Storage | `src/feature_agent/data_service/` (one file per data product, plus its `<product>_db_queries.py` and `sql/<product>_*.sql`) | config, logger, process_text |
| Base | `config.py`, `llm_helper.py`, `logger.py`, `process_text.py`, `tracing_check_mlflow.py` | nothing above |

### Project rules

1. Database, Volume, Genie and Jobs API calls only in `src/feature_agent/data_service/`.
   Everything else goes through the `DataService` interface (`data_service/base.py`);
   callers get an adapter from `get_data_service()` only. One adapter file per data
   product; method names follow the interface; a capability that a product lacks is a
   capability flag, not a missing method.
2. One file, one responsibility. A file that does two jobs is split; related files share
   a folder (`data_service/`, `tools/`, `agent/`).
3. No underscore (private) function, method, class or constant is used outside its own
   file - tests included. Tests use public functions.
4. Ruff and PEP 8 with ruff's default line length (88), with **every ruff rule on**
   (`select = ["ALL"]` in `pyproject.toml`): formatting, imports, naming, PEP 8, clean
   code and complexity (SIM, C90, PLR), dead code (F, ARG), modern syntax (UP, FURB),
   docstrings (D), type hints (ANN), bug patterns (B, PL), security (S), exceptions (TRY,
   EM, BLE), pytest (PT), logging (G, LOG), paths (PTH), banned / type-only imports (TID,
   TC) and the rest. Before every commit, in this order:
   1. `ruff check --fix .` then `ruff format .` (ruff's own fixes; review unsafe fixes
      before you apply them with `--unsafe-fixes`).
   2. Fix every remaining finding by hand. Fix the code, do not silence the rule. A
      `# noqa: <code>` only when no real fix exists, always with the reason on the line.
   3. `ruff check .` and `ruff format --check .` are clean.
   The ignore list holds only rules that clash with `ruff format` or with each other
   (`COM812`, `D203`, `D213`), `CPY001` (no per-file copyright header) and `EXE002`
   (Workspace files have no executable bit). `tests/` is formatted but not linted
   (`lint.exclude`): fix real problems there by hand (unused imports, imports inside
   functions, `try / except / pass`, fakes whose signature no longer matches the real
   code). Any new ignore or per-file ignore needs the project owner's yes and a reason
   comment in `pyproject.toml`.
   Ruff checks one file at a time. It does not type-check (run `basedpyright` and `ty`)
   and does not find import cycles across files (audit item 3: `ruff analyze graph`).

* Environment only through `src/feature_agent/config.py`; read on first use, never at
  import (importing a module must not need `.env`).
* Table names, group_id names and env reads only in `config.py` (or the SQL file of the
  data product).
* No import cycles.
* Docstrings and comments say what a thing does, not how it is configured: no model or
  provider names (GPT, Claude, Sonnet, OpenAI, ...) and nothing that is config (env var
  names, service / catalog / schema names, hosts, ids, limits set in config). Those
  change without a code change; they belong in `.env.example` and the docs.
* Keep the data product with every item ID (iALM, LAN and codebeamer IDs can overlap).
* Copied code (RIA and others): copy, do not import from the source project; name the
  source file and date in the copy header. Once copied, the copy follows every rule here.

### SQL
* Always bound parameters (`?` or `:name`). Never format user / LLM text into SQL.
* Identifiers that must be interpolated: validate with a strict regex first.
* Read-only on ALM (rule 1.5). A future write on an FA-owned table goes through one write
  function (lock + Delta conflict retry).
* Bulk reads are chunked (<= 500 parameters per statement).

### LLM
* Clients come from `llm_helper.py` only (`get_llm`): `ChatDatabricks` on AI Gateway
  model services. No provider keys in the project.
* Rate limits: every client is wrapped in `with_llm_retry`; tool-binding agents use the
  same retry.
* Parse replies with `llm_helper.parse_json_content`; never `eval`, never a new regex
  parser.
* Send structured data to the model as JSON (`json.dumps`), never as a Python repr.
* The model only sees evidence from tools; every claim it makes names item IDs.

### Errors and logging
* `except Exception` only at a boundary (tool, UI, job row) and always logged with
  context. No `try / except / pass`.
* Log with `%s` arguments, never f-strings; include the feature id / change id / run id.
* Never log secrets, e-mails or file contents.

### Style
* Python 3.12, ruff with every rule (`[tool.ruff]` in `pyproject.toml`), ruff's default
  line length (88). Type hints on every argument and return value; a docstring on every
  public module, class and function (imperative first line, blank line before details).
* Names say what a thing is (`parse_feature_json`, not `json_parser_agent`).
* No magic numbers: a named constant or a `config` function with a default.
* Comments explain *why*; mark deliberate shortcuts with `# shortcut:` and the upgrade
  path.
* Docs in ASD-STE100 Simplified Technical English (MEMORY.md Rules).

### Size limits (new and changed code)

| Unit | Target | Hard limit |
| --- | --- | --- |
| Function | 5-30 lines | 50 lines / 50 statements |
| Arguments | 0-4 | 5 (pass an object instead) |
| Nesting depth | 1-2 | 3 |
| Complexity (C901) | < 10 | 10 |
| Class | 5-15 methods | 20 methods, one table or resource |
| File | 100-300 lines | 400 lines, one responsibility |

* Every new function, class and file stays within the hard limits. A change to an
  existing function that is already over a limit must not make it bigger: extract the
  new part.
* New storage code goes into the `data_service/` file of its data product, or a new file
  there; `data_service/__init__.py` only composes the adapters.
* The file limit covers every Python file, tests and prompt text included, and
  `tests/test_file_size.py` fails on any file over 400 lines. Prompt text keeps only its
  long-line (E501) exemption. Any other exception gets a `# shortcut:` comment with the
  reason.

## 3. Audit checklist (run on every review; report as a numbered list, worst first)

1. **Ruff and types** - `uv run ruff check . --statistics` (every rule, project config),
   `uv run ruff format --check .`, `uv run basedpyright` and `uv run ty check`. Every
   finding is a finding; also list every `# noqa` and per-file ignore and whether its
   reason still holds.
2. **Real bugs / security / production blockers** - wrong results, data loss, SQL
   injection, SSRF, TLS off, unbounded reads, secrets in code, missing project ACL or
   auth checks, any write to ALM.
3. **Architecture, circular dependencies, system design** - layer rule above, import graph
   (`uv run ruff analyze graph`; top-level and function-level imports), god files,
   duplicated flows, agent/tool design.
4. **Performance and reliability** - N+1 queries / HTTP calls, serial I/O that can be
   parallel, missing retries, unbounded memory, missing chunking, missing timeouts.
5. **Code quality, standards, naming, observability** - blind excepts, swallowed errors,
   log format, misleading names, magic numbers, missing spans / log context.
6. **Code bleed** - logic in the wrong layer (agent doing SQL, storage doing reasoning,
   tools writing product SQL), env reads outside config.
7. **Code smells** - long functions, flag arguments, copy-paste, deep nesting, temporary
   fields, data clumps, primitive obsession.
8. **Code vs docs mismatch** - README / HLD / DEV_DESIGN / ADR / DATA_DICTIONARY /
   CAPABILITIES_AND_GAPS / PLAN / MEMORY / docstrings that name functions, tables,
   columns or flows that do not exist, or miss ones that do; content in the wrong doc
   (section 4).
9. **Ponytail - dead code, duplication, AI slop** - 0-caller functions, unused imports /
   files, wrappers that only forward, "just in case" options, verbose comments that
   restate code, generated boilerplate. Each finding: `delete:` / `shrink:` / `yagni:` +
   replacement + file, biggest cut first, end with `net: -N lines`.

For every finding give: file:line, why it matters (concrete failure), the smallest fix,
and whether a test covers it. Verify each claim in the code before reporting it.

## 4. Docs: what goes where

Each doc has one purpose. Every change updates the docs it affects, in the same commit.
Content lives in its owner file; another doc links to it instead of repeating it.

| File | Purpose |
| --- | --- |
| `README.md` | The project: what it does, features, prerequisites, quick start, tests, doc map |
| `AGENTS.md` | Rules for agents and developers: how to work, standards, audit, docs, Git, commands |
| `MEMORY.md` | References (the only place for external paths), FA rules, goal, status, dated facts |
| `docs/HIGH_LEVEL_DESIGN.md` | Design: what and why, workflows, integrations, boundaries |
| `docs/DEV_DESIGN.md` | System architecture: modules, layers, flows, configuration, deployment, project structure, limitations, how each decision is built and tested. Created with the first code change (PLAN step 2) |
| `docs/ADR.md` | Decisions only: context, decision, consequences, one-line status |
| `docs/DATA_DICTIONARY.md` | Data: objects, columns, link directions, environments and counts, open questions |
| `docs/CAPABILITIES_AND_GAPS.md` | Capability matrix, evidence and data gaps |
| `docs/PLAN.md` | Open build steps only, numbered, each with its done-when (rule 1.8) |
| `docs/reference/` | Verbatim copies of external docs. Never edit them |

Plans and task lists are not docs (section 5).

## 5. Working notes: plans (POA) and task lists

* A plan (`*POA*.md`) or task list (`tasks.md`) is a local working note. Both are in
  `.gitignore` and are **never committed or pushed**.
* Keep the task list current while you work: `[x]` done (+ how checked), `[ ]` open,
  `[-]` not done (+ reason).
* When the work is done, move what must survive into the committed docs (decision ->
  ADR, behaviour / config -> DEV_DESIGN, open step -> PLAN, fact -> MEMORY, how to run
  -> script docstring; see section 4), then **delete the plan / task file**. Keep it only
  while open items remain.
* Committed files must not point to a plan or task file.

## 6. Git

* Never commit on `main` or `dev` directly (both protected). Merge into `dev` through a
  pull request.
* **One working branch at a time.** Keep committing on the current feature branch until
  it is merged into `dev`. Do not create a new branch per change or per task. Only after
  the merge, and only if new work needs it, create the next branch from `dev`.
* Branch name: `<type>/<short-topic>` (types: feat, fix, refactor, docs, chore, test),
  for example `feat/ialm-project-acl`. If the current branch name does not follow this
  rule or does not say what the branch does, rename it (ask the user first if the branch
  is on the remote or has an open PR).
* Before you finish, list the branches. Report any branch that is fully merged or stale;
  delete only after the user confirms. Never delete another developer's branch.
* Check `git status` / diff before every commit; commit only what belongs to the change.
  Never commit `.env`, secrets, `_temp/`, notebooks or scripts with output, plans or task
  lists. Commit `data/`: it holds the reference files (REF-PDF, REF-MAP; ADR-009).
* Commit message: `<type>: <what changed, imperative>` (types: feat, fix, refactor, docs,
  test, chore). No meaningless messages ("more files", "WIP", "changes", "fixed"), no
  typo types; a blank line, then a short body with *why* and anything the reviewer must
  do (config, deploy order). Example: `feat: apply the project ACL to the feature drill`
  / body: `Set FA_LOCAL_USER_EMAIL in .env for local runs.`
* One logical change per commit where possible; tests and docs in the same commit.

## 7. Commands

```sh
uv sync
uv run ruff check --fix .
uv run ruff format .
uv run ruff check .
uv run ruff format --check .
uv run basedpyright
uv run ty check
uv run pytest -q --cov
```

Use uv for every Python command. Never pip. On the Databricks workspace file system,
run pytest with `PYTHONDONTWRITEBYTECODE=1` and `-p no:cacheprovider` (no `__pycache__`).

## 8. Research & Multi-Agent Governance Patterns (Synced from ARTHA)
Apply these six patterns to any multi-module ML, analytics, or research repository:

1. **Strict Orchestrator-Only Delegation:** Separate the **Architect/Verifier** (plans, specs, ADRs, independent audits) from **Worker Agents** (scoped bulk implementation, tests, figures, docs on strictly non-overlapping owned files). Workers never self-certify; the verifier always runs independent gates before accepting output.
2. **ISO-Aligned PDCA Loop + 5W1H + Self-Evolving Gates:** Run every cycle as **Plan → Do → Check → Act** with an explicit **5W1H matrix** (*Who, What, Why, When, Where, How*). On any audit failure or mismatch, log the root cause, convert the lesson into a persistent deterministic check (`tests/`, `scripts/check_*.py`, ADR, or rule), and re-enter Plan.
3. **Medallion Masking Boundary:** Enforce **Bronze** (raw, immutable, restricted) → **Silver** (cleaned + pseudonymized, exclusive ML training input) → **Gold** (serving outputs + masked Q&A facts, exclusive read boundary for apps/assistants/demos). Centralize path keys in typed `common/{config,paths,data_service,schemas}.py`.
4. **Domain-Nickname Modular Layout:** Organize `src/<pkg>/`, `scripts/`, `tests/`, and `docs/` by clear domain names (mirroring the same subfolders across code, scripts, tests, and docs) rather than opaque numbered IDs (`rq1`, `g1`, etc.).
5. **Archive-Never-Delete Policy:** Move retired code, docs, superseded artifacts, and legacy templates into `archive/<tag>_YYYY-MM-DD/` rather than running destructive deletes, preserving full auditability.
6. **Gitignored PI/Owner Directive Log (`tasks.md`):** Track every active directive, decision, and running/queued/done item in a local gitignored `tasks.md` (`[x]` done, `[~]` running, `[ ]` queued) so nothing drops across sessions.
