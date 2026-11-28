# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project status

Diffcone is a static-first, function-level change-impact engine for Python. It maps changes in application code to affected tests and benchmarks (pytest and ASV are the first runner integrations).

Milestone 1 (`diffcone plan` over two committed revisions with a target manifest), milestone 2 (static pytest/ASV discovery) and milestone 3 (`INDEX`/`WORKTREE` snapshots) are implemented. `internal/diffcone_coding_agent_handoff.md` is the original spec; `internal/design.md` documents the rules as implemented; `internal/evaluation.md` records corpus results on real repositories (re-run it when changing selection rules); `internal/audit.md` records the audit rounds, run with the `audit` skill (`.claude/skills/audit/`: phases, reviewer and fixer briefs, and the scripts that rebuild the evaluation environments); `AGENTS.md` holds the scope boundaries. `internal/roadmap.md` carries a design sketch (mechanism, trade-off, done-when) for every planned item; write or update the sketch there before implementing something new, and drop items once they ship. Stdlib only, no runtime dependencies.

## Commands

```bash
uv sync
uv run diffcone plan --repo . --base <rev> --head <rev> \
    --discover pytest --discover asv [--targets targets.json] \
    --source-root src --source-root . --format json|text
uv run diffcone discover --repo . --rev HEAD --discover pytest -o targets.json
uv run diffcone run --base main --head WORKTREE --discover pytest --command "uv run pytest" [--dry-run] -- -x
uv run diffcone validate --base main --head HEAD --discover pytest --command "uv run pytest" [--coverage]
uv run diffcone corpus --range main~10..main --discover pytest --command "uv run pytest" --coverage
uv run diffcone collect --command "uv run pytest" [--rev REV] [--reverse-check] [--env-var NAME] -- -n 8  # record evidence (3.12+)
uv run diffcone plan --base main --head WORKTREE --discover pytest --evidence auto  # plan on it
uv run diffcone run --base main --head HEAD --discover pytest --command "uv run pytest" --evidence auto --collect -- -n 8  # run, advance the store
uv run diffcone evidence                        # list evidence stores
uv run diffcone prune --keep HEAD               # shrink the cache to what planning at HEAD reads
uv run diffcone check --plan plan.json --full full.xml [--baseline base.xml] [--run testmon=t.xml]  # plan vs a full run's JUnit
uv run diffcone report --dir runs [--format markdown|json]  # over downloaded CI artifacts (actions/report)
uv run python scripts/census.py run --work /tmp/census -o census.json  # plan-only census
uv run python scripts/census.py report census.json
uv run python scripts/collection_check.py --repo DIR --command CMD  # discovery vs real collection
uv run python scripts/collection_check.py --runner asv --execute --repo DIR --command PYTHON  # + the --bench pattern
uv run python scripts/fixture_check.py --repo DIR --command CMD  # discovered fixture deps vs pytest's closures
uv run python scripts/cause_precision.py --repo DIR --command CMD --commit SHA  # is a cause worth it
uv run pytest -n 4                              # all tests, 4 workers (pytest-xdist)
uv run pytest tests/test_scenarios.py -k alias  # one scenario
uv run ruff check src tests scripts && uv run ruff format --check src tests scripts
uv run ty check                                 # types (src, tests, scripts; pinned in the dev group)
uv run --group docs zensical serve              # the docs site (zensical.toml); build --strict fails on a broken link
uv run python scripts/docs_cli.py               # regenerate docs/reference/cli.md after changing an option
```

Exit codes: 0 complete, 1 degraded (analysis errors forced select-all), 2 no plan, 3 discovery may be short of what the runner collects (`run` refuses without `--allow-incomplete-discovery`). 1 over-selects, 3 may under-run; 3 wins when both apply.

Module names come from the longest matching source root: with roots `src` and `.`, `src/calc/ops.py` is `calc.ops` and `tests/test_x.py` is `tests.test_x`. Do not document commands or manifests in README or here that are not actually wired up and verified.

## Code layout

- `src/diffcone/snapshot.py` reads a commit from git objects (`ls-tree` + `cat-file --batch`), the staged `INDEX`, or the `WORKTREE` from disk (via `ls-files --exclude-standard`, plus ignored `.py` files outside ignored directories: `ignored_files`); snapshots also record non-regular file modes (`file_modes`), the `.py` files `diffcone.toml`'s `[index] exclude` keeps out of the analysis are read as other files (`read_snapshot`), and the snapshot `kind` and those patterns travel through the index into the report.
- `src/diffcone/cython.py` reads `.pyx`/`.pxd`/`.pxi` files at function level (a tolerant indentation reader) and, outside functions, as statements and the names they bind (Python's `tokenize`); stdlib only. `cython_changes` diffs them into changed function bodies, changed names and file-level changes; the index carries the result in `index.cython`. Only evidence mode uses it (roadmap items 7 and 8).
- `src/diffcone/indexer/` parses modules, assigns symbol identities, hashes bodies/definitions, resolves references into `Edge`s and records `UnresolvedReference`s. This is where the supported subset lives (the package docstring lists it). `Indexer` is layered, each layer a subclass of the one below so calls only go down: `state.py` (shared state), `symbols.py` (pass 1: definitions into symbols, cacheable per module), `resolver.py` (pass 2: class model and resolution), `dynamics.py` (bounds on dynamic references), `core.py` (the pipeline: `build`, parsing, cached facts, and the whole-index decisions after pass 2 that turn write records into `mutated_by` edges: `_result_writes`, `_instance_writes`, `_classes_holding_state`, `_immutable_variables`, `_external_state_edges` (project stores onto library modules and `os.environ`, to their readers), `_install_edges` (installs in `sys.modules`: `installs`/`installed` edges, `SourceIndex.installed_names`), `_log_callback_writes` (one `<log-callbacks>` pseudo-node per set of callbacks, `model.LOG_CALLBACKS`), the evidence-only receiver facts `_typed_calls`/`_shared_instances`, and `_escaped_classes`, the classes whose instances are handed to other code, joined over the holder facts until nothing changes: `SourceIndex.escaped_classes`); `references.py` is pass 2's AST walker (including the tracing of a write back to the module variables and classes it changes, `_rooted_write`, and `_flow`, what an expression handed on may be: a class, an instance, a holder), `uses.py` the pass-1 record of how a module uses the tables and modules it can name (what may change a literal table or write onto an external module) and what code installs in `sys.modules`, `facts.py` the per-module records and their cache codec (including the holder records `holds`/`holder_stores`/`holder_binds`: what attributes, module variables and returns may hold), `scopes.py` scopes and resolution nodes, `aliases.py` what each scope binds its names to (a name bound to a module, `m = ops`, read as the module; `name_sources`, the bindings that write tracing reads; `name_contents`, what a scope stores into the object a name holds), `lazy.py` lazily initialised constants (pass-1 candidates, decided over the whole index after pass 2: `SourceIndex.lazy_constants`), `literals.py` literal-string and binding analysis, and which values and class attributes nothing can change in place and whether a class holds state (`module_immutables`, `class_immutables`, `class_state`), `definitions.py` facts about definitions, `syntax.py` AST helpers and hashes shared with discovery, `writes.py` writes through a parameter or receiver (and what a constructor's arguments become, `_HeldSafety`; writes onto the class of an unknown object, `AnyClassOwners`, function code's kept as shared lists, `_Output.any_writes`, which `_value_writes` makes `EdgeSet` hubs; `ClassRecord`, the one record of every attribute a class is given anywhere, which every class-state rule reads; `variable_classes`, the classes a module variable may hold or be; a callee that writes makes its caller a writer, `_writers`; a method a library gives a class, called on it, `_apply_library_calls`; what the logging library calls back, `_LoggingModel`; writes through `*args`/`**kwargs` and through a fresh object holding a parameter, `held_param_writes`; a call's result as what the callee returns of its arguments, `RESULT_PARAM`/`_returning_calls`), `scripts.py` project code run by naming it in a string (both record in pass 2 and resolve after it), `process.py` the catalogue of writes to process-global state outside the source roots (`os.environ`, `sys.path`, configuring calls) behind `SourceIndex.process_writes`, `patches.py` which stores a test makes are undone when it ends (`monkeypatch`, `with mock.patch`, save-and-restore; used by `uses.py` and pass 2, and through `ModuleScope.undone` for the process writes `process.py` catalogues). The cache fingerprint covers every file of the package.
- `src/diffcone/classify.py` diffs two indexes into `SymbolChange`s (added, deleted, body_changed, definition_changed, annotations_changed, imports_added, dependencies_changed, dependencies_added, docstring_changed).
- `src/diffcone/planner.py` builds the union graph of both revisions, adds target nodes and conservative edges, runs the backward search with the propagation rules in its docstring, and produces `Decision`s with `Reason` paths and `Fallback`s. `RunnerConfig` is the runners' configuration that `[build] reads` never sets aside, shared with evidence planning.
- `src/diffcone/declarations.py` reads `diffcone.toml` (dependencies the project states that the analysis cannot see) from both revisions; edges and `always_run` only add, `[build] reads` (paths outside the roots the tests' build reads) is the one narrowing declaration and is guarded (a changed table selects everything, a stale pattern is an analysis error), and anything wrong with the file is an analysis error rather than a declaration that silently does nothing.
- `src/diffcone/report.py` renders JSON (`schema_version` 6) and text.
- `src/diffcone/model.py` holds the data structures the indexer, classifier and planner share (`SourceIndex`, `Symbol`, `Edge`, `UnresolvedReference`; `EdgeSet`, an index's edges with the `mutated_by` edges of writers sharing one set of states kept once, which iterates as the full set: a reader that skips through `EdgeSet.plain` must say why no hub edge can match it); `src/diffcone/manifest.py` defines `Target` and reads and writes target manifests (unknown keys are errors); `src/diffcone/cli.py` holds the commands and their exit codes.
- `src/diffcone/execution.py` is the only module that executes project code, and only from `run`/`validate`/`corpus`/`collect` (and `testing.py`'s `collect`); keep it that way.
- `actions/` holds the GitHub composite actions (record, run, check, report) for the CI setups in `docs/ci.md`, with the shell they share (`install.sh` installs diffcone, `recording.sh` finds the restored recording, `base.sh` finds the base a run plans from: the event's own, fetched in a shallow checkout). `run` and `record` write `context.json` into the results they upload; `src/diffcone/ci_report.py` (`diffcone report`, roadmap item 11) reads those files only (`python -m diffcone.ci_report ARCHIVE DIR`, `extract`, cuts each downloaded artifact to what the report reads, run per artifact by the report action), and `tests/test_ci_report.py` runs the actions' own context snippets so the two cannot drift.
- `src/diffcone/check.py` compares a plan (JSON) with JUnit XML from a full run and from selective runs (roadmap item 9); it reads files only and runs nothing.
- `src/diffcone/selection.py` is the pytest plugin `run`, `validate` and `corpus` load as `-p diffcone_select` to keep only the selected tests (pytest collects from its own starting points, since naming tests on the command line loads their conftests early). Like `collect.py`, it imports nothing of diffcone.
- Execution evidence (opt-in, roadmap item 5, `internal/evidence_design.md`):
  - `src/diffcone/collect.py` is the pytest plugin that records what each test executed. It is loaded into the project's process as `-p diffcone_collect` and imports nothing of diffcone; the linked `sitecustomize.py` imports it first (`DIFFCONE_COLLECT_MAIN`), before any `-p` plugin, and modules of the checkout imported earlier are recorded as `preloaded`.
  - `src/diffcone/child.py` records the Python processes a recorded test starts (roadmap item 15): linked beside the plugin as `diffcone_child` with a `sitecustomize.py` that starts it, stdlib only, importing nothing of diffcone. The plugin uses it for spawn accounting; `evidence.py` imports it as `diffcone.child` to resolve each spawn to the records its processes wrote (and `execution.py` for the link). It also defines the path markers `SCANNED` and `SHOWN` (lines `linecache` read, which seed nothing) that the recorder writes and `evidence_plan.py` reads. A system query pointed at the checkout (`pointed`) and `ninja` started other than by meson-python's editable loader (`unexempt`, `meson_rebuild`) flag the test.
  - `src/diffcone/evidence.py` folds raw records onto the index, advances a store to a later commit (`run --collect`), and reads and writes `.diffcone/evidence/<commit>-<env>.sqlite`; a store is used only for the pytest command line it was recorded with (`other_run`).
  - `src/diffcone/evidence_plan.py` turns changes into the symbols that would notice them, and escalates the rest through `plan_from_indexes(seeds=...)`.
- `src/diffcone/discovery/` turns the head snapshot into targets without importing project code: `pytest_static.py` (config, collection rules, fixture chain), `common.py` (parsing helpers both runners share, fixture-decorator aliases), `session_state.py` (what reaches every test beyond conftest hooks: plugin objects' `pytest_*` methods, and code run while collecting that writes process-global state) and `asv_static.py`. Each module's docstring is the authoritative list of what it models; keep it in sync with `internal/design.md`.
- `src/diffcone/testing.py` is the public scenario-test toolkit: `FixtureRepo` (throwaway git repo built from dicts, `commit`/`plan`/`git`/`try_git`), target constructors and plan assertion helpers. Tests import from `diffcone.testing`, never from other test files; `tests/conftest.py` only defines the `repo` fixture.

## What `diffcone plan` is

The deliverable is an **explainable selection plan**. The command does not execute or deselect targets, does not run project code (discovery included), and does not modify the working tree. It compares two snapshots: git revisions, `INDEX` (staged) or `WORKTREE` (on disk). The report must always state which kind was read (`analysis.<side>.kind`, `uncommitted_analyzed`); never let a working-tree analysis look like a committed one.

Targets are manifest records (`runner`, `runner_id`, `entry_symbol`, `lifecycle_dependencies`), hand-written or produced by static discovery. ASV setup functions and pytest fixtures are both expressed as lifecycle dependencies on the target. Discovery must document exactly which collection rules it reproduces and report, not guess, everything else; unknown fixtures become `fixture:<name>` so the planner selects conservatively.

## Architecture (keep these layers separate)

```
Git snapshot reader
  -> Source index and dependency resolver
  -> Change classifier
  -> Impact planner
  -> Human-readable and JSON reports
```

- The planner operates on explicit in-memory data structures and must not import pytest or ASV. The engine is runner-independent; runner names are just labels on targets.
- Persistent state is the cache under `.diffcone/cache/` (`src/diffcone/cache.py`) and, in evidence mode only, the stores under `.diffcone/evidence/` (`evidence.py`, `STORE_FORMAT`; a store of another format is refused). The cache holds: static discovery results per commit (`DiscoveryCache`, keyed by commit, roots, runner, options and a fingerprint of the discovery and indexer source; never for `WORKTREE`/`INDEX`), whole indexes per commit (keyed by commit, source roots, `INDEX_FORMAT` and a fingerprint of the indexer's source and Python version; never used for `WORKTREE`/`INDEX`) and per-module facts and resolution outputs in `modules.sqlite` (keyed by file content and an environment fingerprint; used for every snapshot kind). Each must yield a byte-identical plan to a miss: every indexer unit test and scenario fixture is also run cold- and warm-cached and compared. The hubs (`model.EdgeSet` in an index, `planner._Graph.hubs` in the planning graph: writers that write the same set of states share one record of them) are an optimisation the same way: `FixtureRepo.plan` plans every scenario again with every writer in a hub (`EDGE_HUB_MIN` and `_HUB_MIN` 1) and the any-class writes made one by one (`writes.ANY_WRITES_SHARED` False) and compares. Anything the indexer reads from other modules during resolution must be part of the environment fingerprint (`Indexer._environment_fingerprint` in `indexer/core.py`, `_facts_to_dict`'s `env` in `indexer/facts.py`), and every write in pass 2 must go through `self.out`. Bump `INDEX_FORMAT` when the index's meaning changes; the fingerprint covers ordinary edits.
- JSON report must distinguish: analyzed snapshots and scope, changed symbols, selected targets, unselected targets, dependency explanations, unresolved relationships, fallback decisions, analysis errors.

## Non-negotiable analysis rules (see internal/design.md for the precise propagation table)

- **Analyze both revisions.** Deleted functions, removed calls, and changed aliases must stay in consideration even if absent from the head graph.
- **Stable symbol identity.** Identity is the qualified symbol (module + function/method), never source location. Inserting blank lines above a function must not change its identity or count as a body change.
- **Body changes vs. broader changes.** Class structure and class bodies, decorators, defaults, removed or redirected imports/dependencies, and other definition-time changes invalidate every member (structural); pure additions of imports or dependencies are not structural. Changes that run at import (module bodies, variables, class bodies, definitions) reach every transitive importer through `imports` edges (the user chose this after measuring its cost; a plan may over-select but must never miss). This trade-off is documented in `internal/design.md`; do not silently move it in either direction.
- **Unknown != unaffected.** Unresolved relationships are represented explicitly. When impact cannot be bounded, select all supplied targets and report the fallback rule.
- **New or changed targets are always selected**, even with no dependency edges.
- **Every selection reason maps to a real dependency edge or an explicit fallback rule.** Never fabricate call paths.
- **An analysis error must not become a successful empty selection.**
- Method identity and method-call resolution are separate: recognizing `Class.method` as a symbol does not mean `obj.method()` calls are resolved. Dispatch is modelled only for `self`/`cls` receivers, as the MRO hit plus in-scope overrides; there is no type inference, no dispatch on receivers of unknown type, no branch- or argument-sensitive analysis, or ML ranking. Runtime tracing exists only in the opt-in evidence recorder, never in planning. Unsupported constructs stay visible in the output.

Supported subset: module-level functions and methods; direct statically resolvable calls/references; ordinary imports and imported-name aliases within configured source roots; transitive dependencies; manifest-declared target and lifecycle dependencies.

## Testing expectations

Acceptance tests use small git repository fixtures with before/after commits. Assert **exact target sets and reasons**, not just that the command succeeds. Every scenario should mix pytest-labeled and ASV-labeled targets to prove runner independence. The required scenarios are tabulated in the handoff doc (independent functions in one file, transitive consumers, aliased imports, shared setup change, deletion/redirect, new/changed target, unresolvable relationship, blank-line insertion).

Any change that **narrows** selection must come with a regression scenario.

Tests live by the behaviour they cover, never by the round or change that added them: `test_scenarios.py` (the handoff's required scenarios and general static planning), `test_planning_imports.py`, `test_planning_dynamic.py` (lookups, literal tables, text run as code, escapes), `test_planning_classes.py`, `test_planning_state.py` (module and process state, registries, patches, isolation), `test_planning_changes.py` (what counts as a change: order, docstrings, annotations, non-Python files, declarations, manifests); `test_discovery.py`; `test_evidence.py` (store and fold), `test_evidence_recorder.py` (what `collect.py`/`child.py` record), `test_evidence_scenarios.py` (planning from evidence), `test_cython.py`, `test_child.py`; `test_execution.py`, `test_cli.py`, `test_check.py`, `test_ci_report.py`; `test_worktree.py` (snapshots), `test_indexer.py`, `test_cache.py`, `test_docs.py`. A regression test named after an audit finding keeps its id (`test_r12_...`) to trace it to `internal/audit.md`.

## Docs to maintain

`README.md`, `internal/design.md`, `internal/roadmap.md`, and `AGENTS.md` are required by the milestone. Always separate implemented functionality from planned functionality.

There are two audiences. `docs/` is the user documentation site (Zensical, `zensical.toml`, published to GitHub Pages by `.github/workflows/docs.yml` and versioned with mike: `main` is `dev`, a tag `vX.Y.Z` is `X.Y` with the alias `latest`; link to pages under `/diffcone/latest/`). Write it for users: task-first, plain language, no internal history (roadmap items, spikes, measurements on particular projects). `internal/` holds the maintainers' records (design, evidence design, evaluation, roadmap, handoff notes, the pandas CI walkthrough); it is not published. The README is a short overview linking into the site. `docs/reference/cli.md` is generated from the parser (`scripts/docs_cli.py`), and `tests/test_docs.py` checks it and that every `diffcone ...` command in a bash or console block of the README and docs parses.
