---
name: preflight-audit
description: >-
  Audit an entire codebase and return markdown. Use when the user asks for a
  full codebase audit or review, not a diff between two commits. Reports
  defects, fix suggestions, dependency hygiene, repo standards, code smells,
  and spec or review-feedback alignment as separate sections.
metadata:
  author: Muayyad Alsadi
---

# Codebase audit

The host model writes the audit. The reply is markdown.

Ripwire answers structural questions. Prefer the ripwire MCP verb when it is the same question: MCP sends legend definitions and bodies once per session. When that server is not active, follow Ripwire setup before any ripwire step. The tree, not a diff, is the subject. Every command below ranks or measures symbols against the rest of the same tree. There is no base id and no head id. Use MCP `batch` (or CLI `--batch=-`) for per-symbol queries.

Keep CLI output compact. Pass `--format=lines` (zero XML legend; cannot combine with `--legend=`) on the row verbs (`--for`, `--callers`, `--callees`, `--defs`, `--impact`, `--uses`, `--grep`, `--regex`, `--exemplar`, `--quality-delta`, `--test-gate`, `--expand`). Pass `--legend=dict` on XML-only verbs (`--clones`, `--lint`, `--metrics`, `--graph-query`, `--doc-drift`, `--hotspots`, `--cochange`, `--seams`, `--deps`, `--dead-code`, `--quality-panel`, `--lego`). Never pass `--legend=` to non-XML verbs (`--report`, `--recall`, `--situ`).

Read code only through ripwire: rank first, then `--expand=SYM` or MCP `fetch_body` on a symbol it returned. Do not `cat` a file, do not read a whole file, and do not walk the tree by hand. **Targeted verification exception:** to confirm or falsify a concrete candidate finding, a sub-agent or the parent may use Ripwire MCP `find_symbol` -> `fetch_body`, `slice` (`@FILE:LINE`, `flow=back|fwd|both`), or a targeted read-only lookup of a directly referenced callee, type, or macro. Discard falsified candidates silently.

These lenses are CLI-only in this build: `--report`, `--deps`, `--hotspots`, `--seams`, `--quality-panel`, `--metrics`, `--clones`, `--dead-code`, `--lint`, `--nonlocal-state`, `--external-surface`, and `--graph-query`. `--cochange`, `--flags`, `--owners`, and `--doc-drift` also answer over MCP. Counts on the graph verbs are floors, and a zero means none found, not none exists. `graph_ambiguous=` and `graph_unresolved=` name what the resolver could not bind.

When a step names a ripwire skill, read that skill and follow it. Run the verb or commands the step names for this axis, then stop. Do not add more verbs from memory.

Steps under Parallel audit are independent. Issue those sub-agents together, in one turn, in the foreground. Each one returns its own report. The parent aggregates after they return.

## Inputs

Require a repository path (defaults to cwd when unambiguous). The path may be a subdirectory, which scopes the audit. A base/head pair is not an input. When the user asks to review a diff between two commits, this is the wrong skill: use `preflight-diff`.

Use any title, description, ticket text, spec path, or prior human review feedback the user supplies. An output path is used when the user supplies it. Done when the path is an existing directory.

## Stamp

Always pass `--no-pager` to git commands.

Record the tree the audit describes. Run `git --no-pager -C <path> rev-parse HEAD` when the path is in a git repo. A `+dirty` marker in a ripwire header means the working tree differs from that sha; say so, because nobody can reproduce the numbers from that sha.

No sha means no git history: the churn lenses (`--hotspots`, `--cochange`, `--owners`, `--rank-by=churn`) are unavailable, and the structural lenses still run. Quote the stamp in the reply.

The spec, the README, and the design docs say what the author intended. Context explains intent. A finding still needs a concrete trigger in the audited tree.

## Context

This is what the audit judges the tree against. Gather it before the sub-agents. Pass the paths, the Scope header, and the module list into the prompts. Do not read source files while gathering context.

### Scope

Run `ripwire <path> --report --exclude=<vendored-or-build-dir>` and `ripwire <path> --skipped --legend=dict` once. Quote the `--report` header (files, symbols, edges, modules), the module list (capped at the first 40 lines), and any files dropped by `--skipped` (size ceiling or unindexed) so blind spots are disclosed.

Add one `--exclude` per vendored tree or build output (`vendor`, `third_party`, `node_modules`, `target`, `build`, `dist`) so a copied dependency does not read as duplicate, dead, or churny code. Name every exclusion in the reply. The report is markdown and takes no `--legend`.

### Spec and Prior Feedback

Look for the project objective and the requirements, in this order:

1. Ticket text, spec path, or prior human review feedback the user supplied.
2. `README.md` stating the project objective as a whole.
3. One requirements or design file under `docs/`, `specs/`, or `.scratch/`, found with `git --no-pager -C <path> ls-files` (or `find` when there is no git) and named for the project or the audited module. Read that one file.

Before trusting a design doc, run `ripwire <path> --doc-drift --legend=dict` (or MCP `doc_drift`). A doc with drift rows is read with suspicion, not as fact. Treat unstubbed foreign symbols under `.pyi` stub packages as partial-stub unchecked, not doc drift.

Done when the spec or feedback text is in hand, or when the search finished with no spec. No spec and no prior feedback means the Spec sub-agent is not started, and the reply says `no spec available`.

### Standards

List every file that documents how code in this tree should be written. Find names with `git --no-pager -C <path> ls-files` (or `find` when there is no git). `AGENTS.md`, `CLAUDE.md`, `CODING_STANDARDS.md`, and `CONTRIBUTING.md` are on the list when they exist. The Standards sub-agent reads those files. The parent does not.

The smells under `Type of Code smells` section and the cross-language hygiene checklist are always in force on top of those files. A documented repo standard wins where it endorses something a smell would flag. Each smell is a judgement call. Skip a smell that tooling already enforces: a `sev="error"` lint row, or a reachable correctness row (`unreachable-code`, `self-assign`, `suspicious-semicolon`), goes to Findings, not to a second writeup under Standards.

## Ripwire setup

Skip this section when a ripwire MCP verb answers. Otherwise the server is not active. Install the latest binary, then continue the audit.

Read `https://api.github.com/repos/redhat-et/ripwire/releases/latest` and take `tag_name`. The release page is `https://github.com/redhat-et/ripwire/releases`. The asset name is `ripwire-<version>-<platform>.tar.gz`, where `<version>` is the tag without the leading `v`. Pick the platform with `uname`:

| Host | Asset suffix |
|---|---|
| Linux x86-64 | `linux-x64` |
| Linux arm64 | `linux-arm64` |
| macOS arm64 | `macos-arm64` |

Download that asset and the sibling `<asset>.sha256` from the release. Check the SHA-256 before extracting. The archive unpacks to a directory `ripwire-<version>-<platform>/` that contains `ripwire` and `skills/install.sh`.

```bash
mkdir -p ~/.local/bin
cp ripwire ~/.local/bin/ripwire
chmod +x ~/.local/bin/ripwire
```

From inside that extracted directory, run its `./ripwire`, so `wrap` sees `./skills`:

```bash
./ripwire wrap --all
./skills/install.sh --claude
```

`./skills/install.sh` takes one flag for the host that is running: `--claude`, `--codex`, `--openclaw`, or `--hermes`. A bare word is a destination path, not an agent name. OpenCode has no `install.sh` flag. `./ripwire wrap --all` prints every detected agent's config, including OpenCode, and does not edit config itself. Run the printed recipe for this host.

Done when `~/.local/bin/ripwire --version` exits 0, `wrap` and `install.sh` have been run, and a ripwire MCP verb answers. When the host must restart before the server connects, say so and use `~/.local/bin/ripwire` for the rest of this run.

## Parallel audit

Pass each sub-agent the path, the stamp, the Scope header, the module list, and the exclusions. Every command below takes the same `--exclude` list. Pass standards paths to Standards. Pass spec and prior-feedback text to Standards and Spec. Tell every sub-agent: do not browse source files (read only symbols ripwire ranks; use targeted MCP `find_symbol` -> `fetch_body` / `slice` only to confirm or falsify a concrete candidate defect), return under 400 words.

### Evidence

Read `ripwire-fresh-eyes` and follow its maintenance-hotspots pass and its hidden-coupling pass. Leave dead-code, clones, and lint to Quality.

Run these together:
- `ripwire <path> --hotspots --legend=dict --limit=20`
- `ripwire <path> --cochange --cochange-groups --legend=dict`
- `ripwire <path> --seams --legend=dict`
- `ripwire <path> --deps --legend=dict`
- `ripwire <path> --communities --legend=dict`

Return:
- Header counts, god-files, cycles, natural module communities (`--communities`), and top hotspots with `churn=`, `ccx=`, `score=`, and `top=` (`ccx` is cognitive complexity; quote it with `loc` when present).
- Co-change groups whose `surprising="1"` or whose imports do not link them (**Shotgun Surgery** evidence).
- Seam counts (`bridges=`, `untested=`, `test_files=`, `seam_pairs=`) with the untested seam rows, the `deps` health (`ccd`, `acd`, `nccd`, `shape`), and whether any generated files appear out of sync with source definitions.
- `test_files=` from seams with its own meaning: the test files whose calls seed the seam reach, not the number of test files in the tree. Do not call it the test count. Do not repeat the parent's Scope report.

### Quality

Read `ripwire-quality-bar` "Before you converge: the wide-angle read" and "Read the structural row as a PROFILE". This is the wide-angle read, not a delta: do not run `--quality-delta`, do not enter the fix loop, do not ack a finding, and do not pin a baseline.

Run these together:
- `ripwire <path> --quality-panel=default --legend=dict --limit=40`
- `ripwire <path> --metrics --legend=dict --top-k=40`
- `ripwire <path> --graph-query='ccx(kind(all,fn),15)' --legend=dict --top-k=40`
- `ripwire <path> --graph-query='callers(ccx(kind(all,fn),15),3)' --legend=dict --top-k=40`
- `ripwire <path> --clones --legend=dict --limit=40`
- `ripwire <path> --dead-code --legend=dict`
- `ripwire <path> --regex='\b(TODO|FIXME|XXX|HACK)\b' --format=lines --limit=40`
- `ripwire <path> --lint --legend=dict --lint-ignore=unsafe-,weak-crypto,naming- --limit=100`

Use the `ccx(...)` and `callers(ccx(...),3)` pair to separate safe quick-win refactors (high `ccx`, small caller closure) from staged refactors (high `ccx`, wide caller closure).

The sixteen quality kinds do not all map to one whole-tree verb. Cover each kind with its whole-tree lens, and name each kind that produced no row:
- `complexity` (cognitive complexity, `ccx`) -> panel structural + `--metrics` `ccx=` and `loc=` + `--graph-query='ccx(kind(all,fn),15)'`
- `verbosity`, `nesting`, `params`, `tangle` -> panel structural + `--metrics`
- `duplication`, `new-clone-of-reused-helper` -> `--clones` groups (18-token exact floor)
- `dead-code` -> `--dead-code` (verify `.pyi` stubs and Python mixin `self.` overrides before reporting)
- `api-surface` -> `--metrics` fan-in 0; thin impls go to Standards
- `coupling` -> `--deps` cycles and cross-area coupling
- `error-masking` -> `--lint` `empty-catch` rows
- `short-horizon-churn` -> `--hotspots --since='90 days ago'`
- `placeholder` -> the TODO/FIXME/XXX/HACK rows
- `defect-shape` -> `--lint` correctness rows (`sev="warn"` or `"error"`)
- `super-linear`, `perf-shape` -> `--lint` `cache-*` / `atom-*` rows and expanded hot loops

The structural family bars are `bar_ccx`, `bar_loc`, `bar_nest`, and `bar_params`; the correctness rules are `unreachable-code`, `self-assign`, `suspicious-semicolon`, and `inconsistent-return`.

`complexity` is cognitive complexity. The field is `ccx`. Read `ccx` with `loc` (and `humps`/`deep` when available: high `deep/loc` = tangled, low `deep/loc` = blocked-sequential). `bar_ccx` is the bar. Report a symbol with `ccx` above 15. About 25 is hard. `cx` on `--metrics` is cyclomatic complexity. Do not report `cx` as cognitive complexity.

Read `preset=`, `enabled=`, `cut=`, `cut_reachable=`, `unavailable=`, `below_cut=`, and `no_family=`. `--quality-panel` is a lens and always exits 0. An empty `ranked=` is not a clean tree: say how many families were unavailable. A `cut_reachable="0"` means the preset's cut was above what this corpus can measure, not that the tree is healthy. Swap `default` for `strict` when the report must be CI-shaped; `strict` drops the historical and colocation families.

Return the rows you were served, the panel's `tested_scope=`, `eligible=`, and `deep_untested=`, and name each kind that produced none. Tag rows for the parent to file under Standards:
- `complexity` -> **Cognitive Complexity** (quote `ccx` and `loc`)
- `duplication`, `new-clone-of-reused-helper` -> **Duplicated Code**
- `params` -> **Data Clumps**
- clone group with `idiom="switch-name-table"` -> **Repeated Switches**
- `dead-code`, `api-surface`, `placeholder` -> **Speculative Generality**

### Reuse

List the code modules the Scope report ranks highest, up to ten, and skip doc and test-only clusters. Query the job each module does.

For each module, read `ripwire-reuse-first` and follow "Retrieve by ROLE": MCP `batch` of `for` queries (`task="<the job this module does>"`) or `ripwire <path> --for="<the job this module does>" --format=lines`.

Then read `ripwire-fresh-eyes` and run only its duplicate-bodies step, `ripwire <path> --clones --legend=dict --limit=40`, and keep the groups whose members sit in different modules: those are reimplemented helpers. Prioritize groups with high `cochange="C/T"` (clones edited together repeatedly are active Shotgun Surgery). When a local framework or library checkout is available alongside the repo, also check cross-root reuse with `ripwire <path> <framework-path> --clones --legend=dict --limit=40` and `ripwire <framework-path> --graph-query='doc(kind(all,cls),"<keywords>")' --legend=dict`. Name both symbols in each such group. The quality rows stay with the Quality sub-agent.

A symbol whose job another symbol already does is a candidate finding. Name both symbols (and verify via `find_symbol` / `fetch_body` that the existing helper truly shares the required semantics before reporting).

Also check manifest, build, and lock files (`package.json`, `Cargo.toml`, `go.mod`, `pyproject.toml`, `requirements*.txt`, `pom.xml`, `build.gradle*`, `CMakeLists.txt`, `vcpkg.json`, `Gemfile`, `composer.json`, `*.csproj`, `pubspec.yaml`, etc.)—and `ripwire <path> --external-surface`—for any **notable third-party dependency** (significantly outdated, unmaintained, or duplicated by another dependency or the stdlib; informational only, not a defect unless a concrete bug/vulnerability exists):
1. Record the package name, current version/constraint, and manifest location.
2. Check whether the version is the **latest stable release** (via package registry or release lookup when network access is available; otherwise mark `unverified offline`).
3. Check whether a **better alternative** suits this project better: first check the language stdlib or an existing/vendored dependency already in the repo, then check for a lighter, better-maintained, or ecosystem-standard alternative (or report `None obvious`).

Done when every module in Scope has a role-retrieval result, the clone pass has been run, and dependency manifests have been checked. When the tree defines neither functions nor dependency manifests, return that and stop.

### Security

When the ranked head contains a symbol that parses, deserializes, execs, touches auth/crypto, or serves a network boundary, read `ripwire-security-scan` and follow its code-scanning trigger. One pass, not one pass per symbol. Send these together:
- `ripwire <path> --lint --legend=dict --lint-select=unsafe-,weak-crypto,c-style-cast --limit=100`
- `ripwire <path> --grep-in=any --regex='(system|popen|eval|exec|deserialize|pickle\.loads|strcpy|sprintf)\s*\(' --format=lines --limit=100`
- one `ripwire <path> --graph-query='callees(name("SYM"),6)' --legend=dict` for each untrusted-input entry point, capped at five, where `SYM` is a parser, handler, or command/network entry point from the ranked head.

Also check expanded boundary symbols for untrusted-input edge cases (malformed delimiters, NUL bytes, non-ASCII/UTF-8, empty input, integer overflow, unbounded allocations) and use MCP `slice` (`@FILE:LINE`, `flow=fwd`) if a taint path is unclear.

Use the Evidence sub-agent's `--seams` block; do not repeat it. When the tree contains `SKILL.md` or `.mcp.json` files, also run `ripwire <path> --scan-skills=<path>` (a `CRITICAL` row is a hard security finding). Read `capped=`, `shown=`, and each rule's `rows_capped=` before concluding a rule is absent. Every `--grep` here uses `--grep-in=any`; if one did not, say so. Done when those passes have been run, or when no ranked symbol or file is on such a path. Say "structural triage, not a taint proof".

### Standards

Read the standards files. Then issue these together:

- **Full built-in AST lint**: `ripwire <path> --lint --legend=dict --limit=100`. Keep hits in the audited scope and route them cleanly:
  - `naming-*` -> **Mysterious Name** (Standards; name the rule and the files with the highest counts)
  - `unsafe-c-fn`, `weak-crypto`, `empty-catch`, `unreachable-code`, `self-assign`, `suspicious-semicolon` -> candidate **Findings**
  - `cache-*` (`cache-heap-alloc-in-loop`, `cache-shared-ptr-by-value`, `cache-node-container`, etc.), `atom-*`, `c-style-cast`, `goto`, `inconsistent-return` -> **Standards** (or **Findings** if on a confirmed hot path / defect trigger)
- **Structural metrics**: `ripwire <path> --metrics --legend=dict --top-k=40`. Read `cbo`, `lcom4`, `loc`, `ccx`, `dens`, `humps`, `deep`, and fan-out on the ranked head. High `cbo` against the other rows is possible **Feature Envy**. `lcom4>1` on a class is possible **Divergent Change**. A symbol with tiny `loc`, low `ccx`, and fan-out 1 is a possible **Middle Man** (shallow pass-through; apply the deletion test: does deleting it concentrate complexity or just remove indirection?).
- **Interface contract**: `ripwire <path> --graph-query='kind(all,iface)' --legend=dict --top-k=40` to list the interfaces, then one MCP `lego` / `ripwire <path> --lego=<Type> --legend=dict` per interface that has implementors, capped at ten, through MCP `batch` when it fits. A hit is an implementor missing most of the contract (**Refused Bequest**), or an interface with only one implementor (possible **Speculative Generality** / hypothetical seam). No interface with implementors means not applicable.

On the ranked symbols you inspect via `--expand=SYM` or MCP `fetch_body` (do not browse files at random), also judge for:
1. **Primitive Obsession**: repeated raw primitive tuples (e.g., `(ptr, len, pos)` or raw status/type strings) passed across 2+ helpers where a small value/cursor/enum type clarifies invariants.
2. **Message Chains**: 3+ chained dereferences/calls across distinct objects (`a.b().c().d()`) violating Law of Demeter.
3. **Cross-Language Correctness & Resource Hygiene** (only report concrete hits in the audited tree):
   - *Spelling & Typos*: spelling errors in variable, constant, function, or type names at **declaration sites only** (do not flag spelling errors at call sites); spelling errors in log or exception messages that hurt readability; spelling errors in JSON/YAML/TOML config or schema keys (ignore opaque data values unless they are user-facing docs/messages).
   - *Dead Code & Clutter*: declared-but-never-read local variables, unreachable branches, and large blocks of commented-out code with no clear intent to preserve.
   - *Ownership, Smart Pointers & Resource Lifecycle*: manual `new`/`delete` or raw owning pointers where smart pointers/RAII apply; `shared_ptr` reference cycles needing `weak_ptr`; unclosed files, locks, sockets, cursors, or subscriptions on error paths (`defer`/`with`/`try-with-resources`/`finally`/`Drop`).
   - *Error Handling Completeness*: catch-all handlers (`catch (...)`, bare `except:`, overly broad `Exception`) instead of specific error types, silently ignored errors or return codes (`err`/`Result`/status), or partial state corruption on mid-operation failure.
   - *Immutability, `const` Correctness & Type Inference*: missing `const`/`readonly` on parameters, member functions, or pointer targets; `auto`/`var` obscuring non-obvious types or causing accidental copies (prefer `const auto&` / borrow); per-iteration/per-row heap allocations; missing constant-input fast paths.
   - *Collections, Algorithms & State*: raw C arrays where standard containers/slices fit, hand-written boilerplate loops where standard algorithms are clearer, O(N²) linear scans where a set/map fits, or unintended shared mutable state (verify with `--nonlocal-state` when global/static state is touched).

Cite a documented repo rule as `file` plus the rule when one breaks. Leave Cognitive Complexity, Duplicated Code, Data Clumps, Repeated Switches, Shotgun Surgery, and Speculative Generality to Quality and Evidence. The parent aggregates **Spaghetti Code** and **Ravioli Code** clusters after all sub-agents return.

### Spec

Skip this sub-agent when Context found no spec and no prior human feedback. Otherwise report, quoting the spec or feedback line for each item:
- Requirements the spec asked for that are missing or partial.
- Behaviour in the tree the spec did not ask for.
- Requirements that look implemented but whose implementation looks wrong (including edge-case parity with referenced external specs such as SQL dialects, RFCs, or protocols).
- Prior human review comments: mark each as `Resolved`, `Partially resolved`, or `Unresolved`.

For each requirement, capped at ten, run MCP `for` / `ripwire <path> --for="<the requirement>" --format=lines` (or `--for=@<spec-file> --format=lines` for a long spec; use MCP `batch` when several fit), and MCP `mentions` / `ripwire <path> --mentions=<SYM> --legend=dict` for each symbol it resolves to, to link that symbol to a design doc. A requirement with no ranked implementation is missing. A requirement whose only implementation is a placeholder (`TODO`/`FIXME`), dead code (`--dead-code`), or a dark gate (`--flags`) is partial. Read only the symbol a requirement resolves to, with `--expand=SYM` or MCP `fetch_body`, when the implementation looks wrong. Return the doc-drift rows that contradict the spec.

## Type of Code smells

All smells are wired with an explicit owner and concrete evidence:

| # | Smell | Owner | Evidence | Judgement |
|---|---|---|---|---|
| 1 | Mysterious Name | Standards | `ripwire --lint` (`naming-*`) hit in scope | name the rule |
| 2 | Cognitive Complexity | Quality | `ccx` on `--metrics`, `--hotspots`, or quality `complexity` + `loc` / `deep/loc` | above 15 is the row; about 25 is hard |
| 3 | Duplicated Code | Quality / Reuse | `--clones` group, or reimplemented helper via `for` | Rule of Three; `demoted="1"` stays a judgement |
| 4 | Feature Envy | Standards | `--metrics` high `cbo` on a ranked symbol | possible Feature Envy |
| 5 | Data Clumps | Quality | quality `params` | bundle, or leave it |
| 6 | Primitive Obsession | Standards | ranked symbols: repeated raw primitive tuples/codes across 2+ helpers | suggest small value/cursor/enum type, or leave it |
| 7 | Repeated Switches | Quality | clone `idiom="switch-name-table"` | the tool demoted an idiom; still a judgement |
| 8 | Shotgun Surgery | Evidence | `--cochange-groups` not linked by imports | quote the Evidence report |
| 9 | Divergent Change | Standards | `--metrics` `lcom4>1` on a class | possible Divergent Change |
| 10 | Speculative Generality | Quality + Parent | `--dead-code`, unused public surface, stub | only when the spec does not ask for it |
| 11 | Message Chains | Standards | ranked symbols: 3+ chained calls across distinct objects | Law of Demeter; suggest helper if brittle |
| 12 | Middle Man | Standards | `--metrics` tiny `loc`, fan-out 1 | possible Middle Man (skip justified schema/API wrappers) |
| 13 | Refused Bequest | Standards | MCP `lego` / `--lego=<Type>` shows a thin implementor | otherwise not applicable |
| 14 | Spaghetti Code | Parent | cluster of Feature Envy + Divergent Change + Repeated Switches in one area | name the cluster; suggest consolidating responsibilities |
| 15 | Ravioli Code | Parent | cluster of Middle Man + Speculative Generality + Refused Bequest hits in one area | name the cluster; suggest collapsing indirection |

## Findings

A finding is a bug, a security issue, a significant performance problem, or a concrete spec-parity defect the audited tree contains. Write it only when the tree and the evidence above support a concrete trigger. Verify uncertain candidates against direct callees/types before reporting, and discard likely false positives silently. A clear bug or security issue stays even when the trigger is narrow. A lower-severity concern, including a performance problem, needs the same concrete trigger. A deliberate design choice is a finding only when it is a defect. A smell by itself is not a finding.

Each finding names the file, the line range at the stamped tree, the severity (`critical`, `high`, `medium`, `low`), the category (`bug`, `security`, `performance`, `maintainability`, `test`, `style`), the header, and the trigger, followed by two collapsed blocks: `Evidence` and `Fix suggestion` (a minimal code fix or a copy-pasteable prompt specifying the file, lines, target behavior, and test to add). Keep the **top three highest-impact findings** open in `## Findings`; place any additional concrete Medium/Low findings inside a collapsed `<details><summary>Additional findings (N)</summary>` block so real issues are never silently dropped. When impact is high and evidence is thin, write the finding and say what is still uncertain.

A quality or lint row is evidence for a finding when it names a symbol in the audited tree:
- A `sev="error"` lint row, and any `defect-shape` row whose `defect` is `format-arity`, is a finding.
- A correctness row (`unreachable-code`, `self-assign`, `suspicious-semicolon`) is a finding when a caller or entry point makes its path reachable; name the caller.
- An `error-masking` row (`empty-catch`) is a finding when the caught error can be thrown on a reachable path.
- A clone group is a finding only when a `type="3"` near-miss has already diverged in behaviour; otherwise it stays Standards.
- `dead-code` is a finding only when the spec asks for the feature and the implementation is unreachable; otherwise it is Speculative Generality.
- A `quality-panel` row is evidence, not a finding. A `sev="minor"` numeric row on `complexity`, `verbosity`, `nesting`, or `params` stays out unless the tree shows a concrete trigger. `complexity` is cognitive complexity (`ccx`). File that row under Standards as Cognitive Complexity. The drill-down table names the kind. The reply does not apply its Fix column verbatim—write a concrete, repo-grounded `Fix suggestion` instead.

Confirm a finding by reading only its symbol, `ripwire <path> --expand=SYM --format=lines`, or MCP `fetch_body` on the handle already returned (or `slice` for taint/dataflow confirmation, or `--verify='calls(A,B)'` for closed claims). Once a concrete defect site is confirmed, run `ripwire <path> --for="<short defect description>" --given=FILE:SYM --format=lines` to check sibling functions for the same bug. Do not open whole source files.

Beyond the tool rows, read the ranked head once: `--expand` the top ten symbols from `--metrics`, plus any symbol a lens flagged. A bug that no row names still needs the same concrete trigger.

Also answer:
- **Audit effort**, 1 through 5: how long an experienced engineer needs to audit this tree.
- **Tests**: the Quality panel's `tested_scope` / `eligible` (functions an indexed test reaches) and the seam counts `untested=` / `bridges=`.
- **Security**: `No`, or one short header for a concern the tree actually contains.
- **Tickets / Prior feedback**: when supplied, which items are fulfilled/resolved, which are not, and which need a person to check.

## Reply

Write the reply in ASD-STE100 Simplified Technical English.
Use short sentences. Write for readers who use English as a second
language. Write clearly, as one human talking to another human.
Use the same word for the same thing. Use the active voice.
Put one idea in each sentence.

Use the Minto Pyramid structured-thinking style. Put the summary and status first, then support them with Findings, Dependencies, Tickets & Prior Feedback, Standards, and Spec. Keep problems and human checks open. Put raw quoted rows, fix suggestions, clean checks, extra findings beyond the top 3, fulfilled ticket items, and scope exclusions inside `<details>`.

Aggregate after the sub-agents return:
1. Check for **Spaghetti Code** clusters (Feature Envy + Divergent Change + Repeated Switches in one area) and **Ravioli Code** clusters (Middle Man + Speculative Generality + Refused Bequest in one area); file any hit under Standards.
2. Place the Shotgun Surgery block and the tagged quality/lint rows under Standards, quoted, without rewriting them.
3. File a Speculative Generality row when the spec does not ask for that symbol. When there is no spec, still file the row and say the spec was absent.
4. Keep **Dependencies** distinct from Findings and Standards; if a dependency issue is a concrete defect or vulnerability, describe the defect in Findings only once. Omit `## Dependencies` when there are no notable dependency findings.
5. Do not merge Standards into Spec, and do not rerank one axis by the other.

```markdown
> Generated by [preflight-audit](https://www.skills.sh/muayyad-alsadi/preflight-review/preflight-audit) skill using [ripwire](https://github.com/redhat-et/ripwire) version <ripwire --version token>.

# Audit

Target: `<path>` at `<sha or "no git history">` (<files> files, <symbols> symbols, <N> modules)  
**Status:** Effort: <1-5>/5 · Tests: <M>/<K> functions tested; <U>/<B> seams untested · Security: <No, or one short header>< · Notable deps: <N> when N > 0>

## Summary

- **Findings:** <worst finding, or `None`>
- **Dependencies:** <count and notable packages (informational), omit line when none>
- **Standards:** <worst standards issue, or `None`>
- **Spec:** <worst spec/feedback gap, `Aligned`, or `no spec available`>

## Findings

### [<severity>] <header>

<one-sentence conclusion: what is wrong and its impact>

- File: `<path>`
- Lines: <start>-<end>
- Category: `<category>`
- Trigger: <the input or state that causes the failure>

<details>
<summary>Evidence</summary>

<quoted ripwire row or symbol body>

</details>

<details>
<summary>Fix suggestion</summary>

<concrete minimal fix or copy-pasteable fix prompt naming file, lines, target behavior, and test to add>

</details>

<details>
<summary>Additional findings (<N>)</summary>

<remaining concrete medium/low findings beyond the top 3, each with Evidence and Fix suggestion>

</details>

## Dependencies

<omit this section when no notable outdated, unmaintained, or replaceable dependency is found; informational only unless a concrete defect/vulnerability exists>

| Package | Current version | Latest stable | Better alternative for this project | Source |
|---|---|---|---|---|
| `<name>` | `<ver>` | `<latest or unverified offline>` | `<stdlib / existing repo dep / better alternative / None obvious>` | `<manifest:line>` |

## Tickets & Prior Feedback

<only when the user supplied ticket text or prior review feedback>

- **Not fulfilled / Unresolved:** <short list, or `None`>
- **Needs a person:** <short list, or `None`>

<details>
<summary>Fulfilled / Resolved (<N>)</summary>

<short list of fulfilled ticket items and resolved review comments>

</details>

## Standards

<one-sentence takeaway, plus only concrete rule breaks, high-signal smells, or Spaghetti/Ravioli clusters>

<details>
<summary>Evidence: quoted ripwire rows, Shotgun Surgery, and clean checks</summary>

<quoted Shotgun Surgery block, tagged quality/lint rows, and smells with no hits or not applicable>

</details>

## Spec

<one-sentence takeaway: missing, partial, or wrong items — or `no spec available`>

<details>
<summary>Spec details and aligned requirements</summary>

<quoted spec lines and aligned items>

</details>

<details>
<summary>Scope & exclusions</summary>

- Scope: <files> files, <symbols> symbols, <N> modules
- Skipped (size/unindexed): <rows from --skipped, or `none`>
- Excluded: <vendored or build dirs, or `none`>

</details>
```

When there are no findings, write `## Findings` and `None`. Omit the `Additional findings` `<details>` block when there are 3 or fewer findings. Omit the `<details>` block under Spec when no spec is available. Say `+dirty` on the stamp when the tree differed from the sha. Done when the reply names the audited path and its stamp and includes effort (`<1-5>/5`), tests, security, findings (with Evidence and Fix suggestion), standards, spec, and the summary. The summary names a worst issue per axis and does not pick a winner across axes.

When the user gives an output path, write that markdown there and report the file length in bytes.
