---
name: preflight-audit
description: >-
  Audit an entire codebase and return markdown. Use when the user asks for a
  full codebase audit or review, not a diff between two commits.
  Reports defects, repo standards, and the originating spec as separate
  sections.
---

# Codebase audit

The host model writes the audit. The reply is markdown.

Ripwire answers structural questions. Prefer the ripwire MCP verb when it is
the same question. When that server is not active, follow Ripwire setup before
any ripwire step.

The tree, not a diff, is the subject. Every command below ranks or measures
symbols against the rest of the same tree. There is no base id and no head id.

Read code only through ripwire: rank first, then `--expand=SYM` or MCP
`fetch_body` on a symbol it returned. Do not `cat` a file, do not read a whole
file, and do not walk the tree by hand. Use MCP `batch` for the per-symbol
queries. These lenses are CLI-only in this build: `--report`, `--deps`,
`--hotspots`, `--seams`, `--quality-panel`, `--metrics`, `--clones`,
`--dead-code`, `--lint`, and `--graph-query`.
`--cochange`, `--flags`, `--owners`, and `--doc-drift` also answer over MCP.

Counts on the graph verbs are floors, and a zero means none found, not none
exists. `graph_ambiguous=` and `graph_unresolved=` name what the resolver could
not bind.

When a step names a ripwire skill, read that skill and follow it. Run the verb
or commands the step names for this axis, then stop. Do not add more verbs from
memory.

Steps under Parallel audit are independent. Issue those sub-agents together,
in one turn, in the foreground. Each one returns its own report. The parent
aggregates after they return.

## Inputs

Require a repository path. The path may be a subdirectory, which scopes the
audit. A ticket, a spec path, or ticket text is used when the user supplies it.
An output path is used when the user supplies it.

A base/head pair is not an input. When the user asks to review a diff between
two commits, this is the wrong skill: use `preflight-diff`.

Done when the path is an existing directory.

## Stamp

Record the tree the audit describes. Run `git -C <path> rev-parse HEAD` when
the path is in a git repo. A `+dirty` marker in a ripwire header means the
working tree differs from that sha; say so, because nobody can reproduce the
numbers from that sha.

No sha means no git history: the churn lenses (`--hotspots`, `--cochange`,
`--owners`, `--rank-by=churn`) are unavailable, and the structural lenses still
run. Quote the stamp in the reply.

## Pin

The spec, the README, and the design docs say what the author intended. Context
explains intent. A finding still needs a concrete trigger in the audited tree.

## Context

Gather this before the sub-agents. Pass the paths, the Scope header, and the
module list into the prompts. Do not read source files while gathering it.

### Scope

Run `ripwire <path> --report --exclude=<vendored-or-build-dir>` once. Quote its
header (files, symbols, edges, modules) and the module list, capped at the first
40 lines.

Add one `--exclude` per vendored tree or build output (`vendor`, `third_party`,
`node_modules`, `target`, `build`, `dist`) so a copied dependency does not read
as duplicate, dead, or churny code. Name every exclusion in the reply. The
report is markdown and takes no `--legend`.

### Spec

Look for the project objective and the requirements, in this order:

1. Spec text, ticket text, or a spec path the user supplied.
2. `README.md` stating the project objective as a whole.
3. One requirements or design file under `docs/`, `specs/`, or `.scratch/`,
   found with `git -C <path> ls-files` (or `find` when there is no git) and
   named for the project or the audited module. Read that one file.

Before trusting a design doc, run
`ripwire <path> --doc-drift --legend=compact`. A doc with drift rows is read
with suspicion, not as fact.

Done when the spec text is in hand, or when the search finished with no spec.
No spec means the Spec sub-agent is not started, and the reply says
`no spec available`.

### Standards

List every file that documents how code in this tree should be written. Find
names with `git -C <path> ls-files` (or `find` when there is no git).
`AGENTS.md`, `CLAUDE.md`, `CODING_STANDARDS.md`, and `CONTRIBUTING.md` are on
the list when they exist. The Standards sub-agent reads those files. The parent
does not.

The smells below are always in force on top of those files. A documented repo
standard wins where it endorses something a smell would flag. Each smell is a
judgement call. Skip a smell that tooling already enforces: a `sev="error"`
lint finding goes to Findings, and a correctness row (`unreachable-code`,
`self-assign`, `suspicious-semicolon`) goes to Findings when its path is
reachable. Do not write it twice under Standards.

## Ripwire setup

Skip this section when a ripwire MCP verb answers. Otherwise the server is not
active. Install the latest binary, then continue the audit.

Read `https://api.github.com/repos/redhat-et/ripwire/releases/latest` and take
`tag_name`. The release page is
`https://github.com/redhat-et/ripwire/releases`. The asset name is
`ripwire-<version>-<platform>.tar.gz`, where `<version>` is the tag without the
leading `v`. Pick the platform with `uname`:

| Host | Asset suffix |
|---|---|
| Linux x86-64 | `linux-x64` |
| Linux arm64 | `linux-arm64` |
| macOS arm64 | `macos-arm64` |

Download that asset and the sibling `<asset>.sha256` from the release. Check
the SHA-256 before extracting. The archive unpacks to a directory
`ripwire-<version>-<platform>/` that contains `ripwire` and `skills/install.sh`.

```bash
mkdir -p ~/.local/bin
cp ripwire ~/.local/bin/ripwire
chmod +x ~/.local/bin/ripwire
```

From inside that extracted directory, run its `./ripwire`, so `wrap` sees
`./skills`:

```bash
./ripwire wrap --all
./skills/install.sh --claude
```

`./skills/install.sh` takes one flag for the host that is running: `--claude`,
`--codex`, `--openclaw`, or `--hermes`. A bare word is a destination path, not
an agent name. OpenCode has no `install.sh` flag. `./ripwire wrap --all` prints
every detected agent's config, including OpenCode, and does not edit config
itself. Run the printed recipe for this host.

Done when `~/.local/bin/ripwire --version` exits 0, `wrap` and `install.sh`
have been run, and a ripwire MCP verb answers. When the host must restart
before the server connects, say so and use `~/.local/bin/ripwire` for the rest
of this run.

## Parallel audit

Pass each sub-agent the path, the stamp, the Scope header, the module list, and
the exclusions. Every command below takes the same `--exclude` list. Pass
standards paths to Standards. Pass spec text to Standards and Spec. Tell every
sub-agent: read only symbols ripwire ranks, never `cat` a file, never call
`fetch_body` on a symbol you did not rank, and return under 400 words.

### Evidence

Read ripwire-fresh-eyes and follow its maintenance-hotspots pass and its
hidden-coupling pass. Leave dead-code, clones, and lint to Quality.

Run these together:

- `ripwire <path> --hotspots --legend=compact --limit=20`
- `ripwire <path> --cochange --cochange-groups --legend=compact`
- `ripwire <path> --seams --legend=compact`
- `ripwire <path> --deps --legend=compact`

Return the header counts, the god-files and cycles, the top hotspots with
`churn=`, `ccx=`, `score=`, and `top=`. `ccx` is cognitive complexity. Quote
it with `loc` when the hotspot row has `loc`. Also return the co-change groups whose
`surprising="1"` or whose imports do not link them (those groups are the
Shotgun Surgery evidence), the seam counts (`bridges=`, `untested=`,
`test_files=`, `seam_pairs=`) with the untested seam rows, and the `deps` health
(`ccd`, `acd`, `nccd`, `shape`).

Return `test_files=` from seams with its own meaning: the test files whose
calls seed the seam reach, not the number of test files in the tree. Do not
call it the test count. Do not repeat the parent's Scope report.

### Quality

Read ripwire-quality-bar "Before you converge: the wide-angle read" and "Read
the structural row as a PROFILE". This is the wide-angle read, not a delta: do
not run `--quality-delta`, do not enter the fix loop, do not ack a finding, and
do not pin a baseline.

Run these together:

- `ripwire <path> --quality-panel=default --legend=compact --limit=40`
- `ripwire <path> --metrics --legend=compact --top-k=40`
- `ripwire <path> --clones --legend=compact --limit=40`
- `ripwire <path> --dead-code --legend=compact`
- `ripwire <path> --regex='\b(TODO|FIXME|XXX|HACK)\b' --legend=compact --limit=40`
- `ripwire <path> --lint --legend=compact --lint-ignore=unsafe-,weak-crypto,naming- --limit=100`

The twelve kinds do not all map to one whole-tree verb. Cover each kind with
the lens in the table, and name each kind that produced no row:

| Kind | Whole-tree evidence |
|---|---|
| `complexity` (cognitive complexity, `ccx`) | panel structural + `--metrics` `ccx=` and `loc=` |
| `verbosity`, `nesting`, `params` | panel structural + `--metrics` |
| `duplication`, `new-clone-of-reused-helper` | `--clones` groups |
| `dead-code` | `--dead-code` |
| `api-surface` | `--metrics` fan-in 0; thin impls go to Standards |
| `error-masking` | `--lint` `empty-catch` rows |
| `short-horizon-churn` | `--hotspots --since='90 days ago'` |
| `placeholder` | the TODO/FIXME/XXX/HACK rows |
| `defect-shape` | `--lint` correctness rows (`sev="warn"` or `"error"`) |

The structural family bars are `bar_ccx`, `bar_loc`, `bar_nest`, and
`bar_params`; the correctness rules are `unreachable-code`, `self-assign`,
`suspicious-semicolon`, and `inconsistent-return`.

`complexity` is cognitive complexity. The field is `ccx`. Read `ccx` with
`loc`. `bar_ccx` is the bar. Report a symbol with `ccx` above 15. About 25
is hard. `cx` on `--metrics` is cyclomatic complexity. Do not report `cx`
as cognitive complexity.

Read `preset=`, `enabled=`, `cut=`, `cut_reachable=`, `unavailable=`,
`below_cut=`, and `no_family=`. `--quality-panel` is a lens and always exits 0.
An empty `ranked=` is not a clean tree: say how many families were unavailable.
A `cut_reachable="0"` means the preset's cut was above what this corpus can
measure, not that the tree is healthy. Swap `default` for `strict` when the
report must be CI-shaped; `strict` drops the historical and colocation
families.

Return the rows you were served, the panel's `tested_scope=`, `eligible=`, and
`deep_untested=`, and name each kind that produced none. Tag
rows for the parent to file under Standards: `complexity` as Cognitive
Complexity, and quote `ccx` and `loc` on that row; `duplication` and
`new-clone-of-reused-helper` as Duplicated Code, `params` as Data Clumps, a
clone group with `idiom="switch-name-table"` as Repeated Switches, and
`dead-code`, `api-surface`, and `placeholder` as Speculative Generality.

### Reuse

List the code modules the Scope report ranks highest, up to ten, and skip doc
and test-only clusters. Query the job each module does.

For each module, read ripwire-reuse-first and follow "Retrieve by ROLE":
`ripwire <path> --for="<the job this module does>"`. MCP `batch` when several
fit.

Then run only ripwire-fresh-eyes's duplicate-bodies step,
`ripwire <path> --clones --legend=compact --limit=40`, and keep the groups whose
members sit in different modules: those are reimplemented helpers. Name both
symbols in each such group.

A symbol whose job another symbol already does is a candidate finding. Name
both symbols. Done when every module in Scope has a role result and the clone
pass has been run. When the tree defines no function, return that and stop. The
quality rows stay with the Quality sub-agent.

### Security

When the ranked head contains a symbol that parses, deserializes, execs, or
serves a network boundary, read ripwire-security-scan and follow its
code-scanning trigger. One pass, not one pass per symbol. Send these together:

- `ripwire <path> --lint --legend=compact --lint-select=unsafe-,weak-crypto,c-style-cast --limit=100`
- `ripwire <path> --grep-in=any --regex='(system|popen|eval|exec|deserialize|pickle\.loads|strcpy|sprintf)\s*\(' --legend=compact --limit=100`
- one `ripwire <path> --graph-query='callees(name("SYM"),6)' --legend=compact`
  for each untrusted-input entry point, capped at five, where `SYM` is a
  parser, handler, or command/network entry point from the ranked head.

Use the Evidence sub-agent's `--seams` block; do not repeat it. Read `capped=`,
`shown=`, and each rule's `rows_capped=` before concluding a rule is absent.
Every `--grep` here uses `--grep-in=any`; if one did not, say so. Done when
that pass has been run, or when no ranked symbol is on such a path. Say
"structural triage, not a taint proof".

### Standards

Read the standards files. Then issue these together:

- Mysterious Name: `ripwire <path> --lint --legend=compact --lint-select=naming- --limit=100`.
  Keep hits in the audited scope; name the rule and the files with the highest
  counts.
- Feature Envy, Divergent Change, Middle Man:
  `ripwire <path> --metrics --legend=compact --top-k=40`. Read `cbo`, `lcom4`,
  `loc`, and fan-out on the ranked head. High `cbo` against the other rows is
  possible Feature Envy. `lcom4>1` on a class is possible Divergent Change. A
  symbol with tiny `loc` and fan-out 1 is a possible Middle Man.
- Refused Bequest: `ripwire <path> --graph-query='kind(all,iface)' --legend=compact --top-k=40`
  to list the interfaces, then one
  `ripwire <path> --lego=<Type> --legend=compact` per interface that has
  implementors, capped at ten, through MCP `batch` when it fits. A hit is an
  implementor the report shows missing most of the contract. No interface with
  implementors means this smell was not measured.

Judge the smells those commands can show: Mysterious Name, Feature Envy,
Divergent Change, Middle Man, and Refused Bequest. Cite a documented rule as
`file` plus the rule when one breaks. A baseline smell names itself and the
ripwire row. Primitive Obsession and Message Chains have no ripwire row: report
them as not measured. Leave Cognitive Complexity, Duplicated Code, Data
Clumps, Repeated Switches, Shotgun Surgery, and Speculative Generality to
Quality and Evidence. Do not open a file to hunt for a smell.

### Spec

Skip this sub-agent when Context found no spec. Otherwise report, quoting the
spec line for each item: requirements the spec asked for that are missing or
partial; behaviour in the tree the spec did not ask for; requirements that look
implemented but whose implementation looks wrong.

For each requirement, capped at ten, run
`ripwire <path> --for="<the requirement>"` (MCP `batch` when several fit), and
`ripwire <path> --mentions=<SYM>` for each symbol it resolves to, to link that
symbol to a design doc. A requirement with no ranked implementation is missing.
A requirement whose only implementation is a placeholder (`TODO`/`FIXME`), dead
code (`--dead-code`), or a dark gate (`--flags`) is partial. Read only the
symbol a requirement resolves to, with `--expand=SYM`, when the implementation
looks wrong. Return the doc-drift rows that contradict the spec.

## Type of Code smells

| Smell | Evidence | Judgement |
|---|---|---|
| Mysterious Name | `naming-*` lint hit in scope | name the rule |
| Cognitive Complexity | `ccx` on `--metrics`, `--hotspots`, or quality `complexity` | read with `loc`; above 15 is the row; about 25 is hard |
| Duplicated Code | `--clones` group, or reimplemented helper | Rule of Three; `demoted="1"` is judgement |
| Feature Envy | high `cbo` on a ranked symbol | possible |
| Data Clumps | quality `params` | bundle, or leave it |
| Primitive Obsession | none | not measured |
| Repeated Switches | clone `idiom="switch-name-table"` | still a judgement |
| Shotgun Surgery | co-change group not linked by imports | quote Evidence |
| Divergent Change | `lcom4>1` on a class | possible |
| Speculative Generality | dead code, unused public surface, stub | only if spec does not ask |
| Message Chains | none | not measured |
| Middle Man | tiny `loc`, fan-out 1 | possible |
| Refused Bequest | thin `--lego` implementor | otherwise not measured |
| Spaghetti Code | Feature Envy + Divergent Change cluster | consolidate |
| Ravioli Code | Middle Man + dead surface cluster | collapse indirection |

## Findings

A finding is a bug, a security issue, or a significant performance problem the
audited tree contains. Write it only when the tree and the evidence above
support a concrete trigger. A clear bug or security issue stays even when the
trigger is narrow. A lower-severity concern, including a performance problem,
needs the same concrete trigger. A deliberate design choice is a finding only
when it is a defect. A smell by itself is not a finding.

Each finding names the file, the line range at the stamped tree, the header,
and the trigger. Three findings is the maximum. Keep the three with the largest
impact. When the impact is high and the evidence is thin, write the finding and
say what is still uncertain.

A quality or lint row is evidence for a finding when it names a symbol in the
audited tree:

- A `sev="error"` lint finding is a finding.
- A correctness row (`unreachable-code`, `self-assign`, `suspicious-semicolon`)
  is a finding when a caller or entry point makes its path reachable; name the
  caller.
- An `error-masking` row (`empty-catch`) is a finding when the caught error can
  be thrown on a reachable path.
- A clone group is a finding only when a `type="3"` near-miss has already
  diverged in behaviour; otherwise it stays Standards.
- `dead-code` is a finding only when the spec asks for the feature and the
  implementation is unreachable; otherwise it is Speculative Generality.
- A `quality-panel` row is evidence, not a finding. A `sev="minor"` numeric row
  on `complexity`, `verbosity`, `nesting`, or `params` stays out unless the tree
  shows a concrete trigger. `complexity` is cognitive complexity (`ccx`).
  File that row under Standards as Cognitive Complexity.

Confirm a finding by reading only its symbol,
`ripwire <path> --expand=SYM --legend=compact`, or MCP `fetch_body` on the
handle already returned. Do not open the file.

Beyond the tool rows, read the ranked head once: `--expand` the top ten
symbols from `--metrics`, plus any symbol a lens flagged. A bug that no row
names still needs the same concrete trigger.

Also answer:

- Audit effort, 1 through 5: how long an experienced engineer needs to audit
  this tree. 1 is small and easy. 5 is very large, complex, or high-risk. Weigh
  the size, coupling, quality, and the changes the audit needs.
- Tests: the Quality panel's `tested_scope` / `eligible` (functions an indexed
  test reaches) and the seam counts `untested=` / `bridges=`.
- Security: `No`, or one short header for a concern the tree actually contains.
- When the user supplied ticket text: which requirements the tree fulfills,
  which it does not, and which need a person to check. Leave this out when no
  ticket text was supplied.

## Reply

Write the reply in ASD-STE100 Simplified Technical English.
Use short sentences. Write for readers who use English as a second
language. Write clearly, as one human talking to another human.
Use the same word for the same thing. Use the active voice.
Put one idea in each sentence.

Use the Minto Pyramid structured-thinking style. Put the summary and status first, then support them with Findings, Standards, and Spec. Keep problems and human checks open. Put raw quoted rows, clean checks, fulfilled ticket items, and scope exclusions inside `<details>`.

Aggregate after the sub-agents return. Place the Shotgun Surgery block and the
tagged quality rows under Standards, quoted, without rewriting them. File a
Speculative Generality row when the spec does not ask for that symbol. When
there is no spec, still file the row and say the spec was absent. Do not merge
Standards into Spec, and do not rerank one axis by the other.

```markdown
# Audit

Target: `<path>` at `<sha or "no git history">` (<files> files, <symbols> symbols, <N> modules)  
**Status:** Effort: <1-5>/5 · Tests: <M>/<K> functions tested; <U>/<B> seams untested · Security: <No, or one short header>

## Summary

- **Findings:** <worst finding, or `None`>
- **Standards:** <worst standards issue, or `None`>
- **Spec:** <worst spec gap, `Aligned`, or `no spec available`>

## Findings

### <header>

<one-sentence conclusion: what is wrong and its impact>

- File: `<path>`
- Lines: <start>-<end>
- Trigger: <the input or state that causes the failure>

<details>
<summary>Evidence</summary>

<quoted ripwire row or symbol body>

</details>

## Tickets

<only when the user supplied ticket text>

- **Not fulfilled:** <short list, or `None`>
- **Needs a person:** <short list, or `None`>

<details>
<summary>Fulfilled (<N>)</summary>

<short list of fulfilled items>

</details>

## Standards

<one-sentence takeaway, plus only concrete rule breaks or high-signal smells>

<details>
<summary>Evidence: quoted ripwire rows, Shotgun Surgery, and clean checks</summary>

<quoted Shotgun Surgery block, tagged quality rows, and smells with no hits or not measured>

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
- Excluded: <vendored or build dirs, or `none`>

</details>
```

When there are no findings, write `## Findings` and `None`. Omit the `<details>`
block under Spec when no spec is available. Say `+dirty` on the stamp when the
tree differed from the sha. Done when the reply names the audited path and its
stamp and includes effort (`<1-5>/5`), tests, security, findings, standards,
spec, and the summary. The Tickets section is present only when the user
supplied ticket text. The summary names a worst issue per axis and does not
pick a winner across axes.

When the user gives an output path, write that markdown there and report the
file length in bytes.
