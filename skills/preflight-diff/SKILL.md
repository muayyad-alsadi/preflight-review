---
name: preflight-diff
description: >-
  Review a local git clone between two full object ids and return markdown.
  Use when the user asks for a code review, a diff review, or to review two
  git SHAs or revisions, and supplies a repository path plus two object ids.
  Reports defects, repo standards, and the originating spec as separate
  sections.
---

# Review

The host model writes the review. The reply is markdown.

Ripwire answers structural questions. Prefer the ripwire MCP verb when it is the same question. When that server is not active, follow Ripwire setup before any ripwire step. The two-commit quality question stays the CLI: MCP `quality_delta` compares the working tree to `HEAD`. Use MCP `batch` for the per-symbol queries. Do not call `fetch_body`. Do not open a source file of the clone. A diff hunk is the change under review.

When a step names a ripwire skill, read that skill and follow it. Run the one verb it names for this step, then stop. Do not add a second verb from memory.

Steps under Parallel review are independent. Issue those sub-agents together, in one turn, in the foreground. Each one returns its own report. The parent aggregates after they return.

## Inputs

Require a repository path, a base object id, and a head object id. Each id is 40 or 64 hex digits. When the user gives two ids and does not say which is the base, ask. A title, a description, or ticket text is used when the user supplies it. Done when the path is an existing directory and both ids match that shape.

## Pin

Resolve both ids with `git -C <path> rev-parse`. Run `git -C <path> diff --stat <base> <head>` and `git -C <path> diff --name-only <base> <head>`. A bad ref or an empty diff stops here, before any sub-agent. Run `git -C <path> rev-parse HEAD` and record whether it equals the head id. Run `git -C <path> log <base>..<head> --format=%s%n%b`. The subjects and bodies say what the author intended. Context explains intent. A finding still needs a concrete trigger in the diff. Done when both ids resolve, the diff is non-empty, and the log has been run.

## Context

This is what the review judges the diff against. Gather it before the sub-agents. Pass the paths and the log into the prompts. Do not read source files while gathering it.

### Spec

Look for the originating spec, in this order:

1. Ticket text or a spec path the user supplied.
2. An issue id in a commit subject or body (`#123`, `Closes #45`, GitLab `!67`). The id is a pointer. The spec is the text the user supplied for it. This skill does not call a forge.
3. One file under `docs/`, `specs/`, or `.scratch/` whose name matches the branch or the head subject. Find it with `git -C <path> ls-files`. Read that one file.

Done when the spec text is in hand, or when the search finished with no spec. No spec means the Spec sub-agent is not started, and the reply says `no spec available`.

### Standards

List every file that documents how code in this clone should be written. Find names with `git -C <path> ls-files`. `AGENTS.md`, `CLAUDE.md`, `CODING_STANDARDS.md`, and `CONTRIBUTING.md` are on the list when they exist. The Standards sub-agent reads those files. The parent does not.

The twelve smells below are always in force on top of those files. A documented repo standard wins where it endorses something a smell would flag. Each smell is a judgement call. Skip a smell that tooling already enforces: a gating quality row and a `format-arity` defect go to Findings, not to a second writeup under Standards.

## Ripwire setup

Skip this section when a ripwire MCP verb answers. Otherwise the server is not active. Install the latest binary, then continue the review.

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

## Parallel review

Pass each sub-agent the path, both object ids, whether `HEAD` is the head id, the changed-file list, and the log subjects. Pass standards paths to Standards. Pass spec text to Standards and Spec. Tell every sub-agent: do not open a source file, do not call `fetch_body`, return under 400 words.

### Evidence

Read ripwire-change-check and follow "The one-shot bundle".

When `HEAD` is the head id, run `ripwire <path> --pr-context=<base> --legend=compact --max-tokens=8000`. Do not repeat the component steps that bundle already contains.

When `HEAD` is not the head id, that bundle describes the wrong tree. Read ripwire-navigate and run one `--impact=SYM` for each symbol the diff changes, through MCP `batch` when it fits. Do not also run `--callers`.

Return the header counts, each changed symbol's name, file, and line, the tests count, and the co-change partners that are not in the diff. Those missing partners are the Shotgun Surgery evidence. Also answer whether the diff adds or updates a test: Yes or No.

### Quality

Read ripwire-quality-bar and follow "Measure the delta", including "What exits 2" and the drill-down table. The review reports those rows. It does not enter the fix loop, ack a finding, pin a baseline, or run `--expand`.

Run `ripwire <path> --quality-delta=<base>..<head> --legend=compact`. Both ids are written out. This form compares the two committed trees. The working-tree form compares the checkout to `HEAD`, which is a different pair. One command covers all twelve kinds. Do not split them into twelve runs.

The twelve kinds are `complexity`, `verbosity`, `nesting`, `params`, `duplication`, `dead-code`, `api-surface`, `error-masking`, `short-horizon-churn`, `new-clone-of-reused-helper`, `placeholder`, and `defect-shape`.

`complexity` is cognitive complexity. The field is `ccx`. Read the `ccx` delta with `loc`. Report a rise that pushes a changed symbol above 15. About 25 is hard. A rise from 12 to 22 is the row to report. `cx` is cyclomatic complexity. Do not report `cx` as cognitive complexity.

Read `gating=` and every `origin="new-symbol"` row. Exit 0 means nothing that already existed got worse. Open the rows before treating the change as clean. A renamed or moved symbol reads as new, so a regression that arrived with the move is on a new-symbol row.

`short-horizon-churn` prints `churn="unavailable"` on this form. That kind was not measured. Exit 6 means the report is partial: name `kinds_skipped=` and keep the rows that were computed.

Return every row, and name each kind that produced none. Tag rows for the parent to file under Standards: `complexity` as Cognitive Complexity, and quote `ccx` and `loc` on that row; `duplication` and `new-clone-of-reused-helper` as Duplicated Code, `params` as Data Clumps, a `duplication` row with `idiom="switch-name-table"` as Repeated Switches, and `dead-code`, `api-surface`, and `placeholder` as Speculative Generality.

### Reuse

List the functions the diff introduces. Do that from the diff, not by opening files.

For each new function, read ripwire-reuse-first and follow "Retrieve by ROLE" plus "Before you write a function" step 1: `ripwire <path> --for="<the job this function does>"`. A name you can already see is queried verbatim. MCP `batch` when several fit.

Then read ripwire-fresh-eyes and run only its duplicate-bodies step, `ripwire <path> --clones --legend=compact`. Return only groups that touch a file in the diff. The quality rows stay with the Quality sub-agent. This step is the similarity check for the new functions.

A new function whose job an existing symbol already does is a candidate finding. Name both symbols. Done when every introduced function has a role-retrieval result and the clone pass has been run. When the diff introduces no function, return that and stop.

### Security

When a changed symbol parses, deserializes, execs, or serves a network boundary, read ripwire-security-scan and follow its code-scanning trigger. One pass. The four commands in that section go out together in this sub-agent's first turn. Done when that pass has been run, or when no changed symbol is on such a path. Say "structural triage, not a taint proof".

### Standards

Read the standards files. Then, only when `HEAD` is the head id, issue these together:

- Mysterious Name: `ripwire <path> --lint --legend=compact --lint-select=naming-`. Keep hits whose file is in the diff.
- Feature Envy, Divergent Change, Middle Man: `ripwire <path> --map-diff --metrics --legend=compact --top-k=40`. Read `cbo`, `lcom4`, `loc`, and fan-out on symbols in the diff. High `cbo` against the other rows is possible Feature Envy. `lcom4>1` on a changed class is possible Divergent Change. A changed symbol with tiny `loc` and fan-out 1 is a possible Middle Man.
- Refused Bequest: one `ripwire <path> --lego=<Type> --legend=compact` when the diff adds or changes an implementor. A hit is an implementor the report shows missing most of the contract. No such attribute means this smell was not measured.

When `HEAD` is not the head id, those three commands describe the wrong tree. Return that sentence and skip them.

Judge the smells those commands can show: Mysterious Name, Feature Envy, Divergent Change, Middle Man, and Refused Bequest. Cite a documented rule as `file` plus the rule when one breaks. A baseline smell names itself and the ripwire row. Primitive Obsession and Message Chains have no ripwire row: report them as not measured. Leave Cognitive Complexity, Duplicated Code, Data Clumps, Repeated Switches, Shotgun Surgery, and Speculative Generality to Quality and Evidence. Do not open a file to hunt for a smell.

### Spec

Skip this sub-agent when Context found no spec. Otherwise report, quoting the spec line for each item: requirements the spec asked for that are missing or partial; behaviour in the diff the spec did not ask for; requirements that look implemented but whose implementation looks wrong. Use the diff and the log. Do not open a file outside the diff.

## Type of Code smells

| Smell | Evidence | Judgement |
|---|---|---|
| Mysterious Name | `naming-*` lint hit in the diff | name the rule |
| Cognitive Complexity | quality `complexity` (`ccx` delta) on a changed symbol | read with `loc`; a rise above 15, or to about 25, is the row |
| Duplicated Code | quality `duplication` or `new-clone-of-reused-helper`, or a clone group | Rule of Three; `demoted="1"` stays a judgement |
| Feature Envy | high `cbo` on a changed symbol | possible Feature Envy |
| Data Clumps | quality `params` | bundle, or leave it |
| Primitive Obsession | none | not measured |
| Repeated Switches | `idiom="switch-name-table"` | the tool demoted an idiom; still a judgement |
| Shotgun Surgery | co-change partners missing from the diff | quote the Evidence report |
| Divergent Change | `lcom4>1` on a changed class | possible Divergent Change |
| Speculative Generality | `dead-code`, `api-surface`, `placeholder` | only when the spec does not ask for it |
| Message Chains | none | not measured |
| Middle Man | tiny `loc`, fan-out 1 | possible Middle Man |
| Refused Bequest | `--lego` shows a thin implementor | otherwise not measured |
| Spaghetti Code | cluster of Feature Envy, Divergent Change, Repeated Switches hits in one area | name the cluster; suggest consolidating responsibilities |
| Ravioli Code | cluster of Middle Man, Speculative Generality, thin-implementor hits | name the cluster; suggest collapsing indirection |


## Findings

A finding is a bug, a security issue, or a significant performance problem this diff introduces. Write it only when the diff and the evidence above support a concrete trigger. A clear bug or security issue stays even when the trigger is narrow. A lower-severity concern, including a performance problem, needs the same concrete trigger. A deliberate design choice is a finding only when it is a defect. A smell by itself is not a finding.

Each finding's file and lines are lines this diff changes. Each finding names the file, the line range, the header, and the trigger. Three findings is the maximum. Keep the three with the largest impact. When the impact is high and the evidence is thin, write the finding and say what is still uncertain.

A quality row is evidence for a finding when it names a symbol this diff changes. A `gating` row, and any `defect-shape` row whose `defect` is `format-arity`, is a finding. A new-symbol row is a finding when its kind is `duplication`, `new-clone-of-reused-helper`, `error-masking`, `placeholder`, or `defect-shape`. A `sev="minor"` numeric delta on `complexity`, `verbosity`, `nesting`, or `params` stays out unless the diff shows a concrete trigger. `complexity` is cognitive complexity (`ccx`). File that row under Standards as Cognitive Complexity. The drill-down table names the kind. The reply does not apply its Fix column.

`A==B` is an empty quality report.

Also answer:

- Review effort, 1 through 5: how long an experienced reviewer needs for this diff. 1 is short and easy. 5 is long and hard. Weigh the size, complexity, quality, and the changes the diff needs.
- Whether this diff adds or updates a test: the Evidence sub-agent's Yes or No.
- Security: `No`, or one short header for a concern the diff actually introduces.
- When the user supplied ticket text: which requirements the diff fulfills, which it does not, and which need a person to check. Leave this out when no ticket text was supplied.

## Reply

Write the reply in ASD-STE100 Simplified Technical English.
Use short sentences. Write for readers who use English as a second
language. Write clearly, as one human talking to another human.
Use the same word for the same thing. Use the active voice.
Put one idea in each sentence.

Use the Minto Pyramid structured-thinking style. Put the summary and status first, then support them with Findings, Standards, and Spec. Keep problems and human checks open. Put raw quoted rows, clean checks, and fulfilled ticket items inside `<details>`.

Aggregate after the sub-agents return. Place the Shotgun Surgery block and the tagged quality rows under Standards, quoted, without rewriting them. File a Speculative Generality row when the spec does not ask for that symbol. When there is no spec, still file the row and say the spec was absent. Do not merge Standards into Spec, and do not rerank one axis by the other.

```markdown
# Review

Target: `<path>` (`<base>`..`<head>`)  
**Status:** Effort: <1-5>/5 · Tests: <Yes or No> · Security: <No, or one short header>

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

<quoted ripwire row or diff hunk>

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
```

When there are no findings, write `## Findings` and `None`. Omit the `<details>` block under Spec when no spec is available. Done when the reply names both object ids and includes effort (`<1-5>/5`), tests, security, findings, standards, spec, and the summary. The Tickets section is present only when the user supplied ticket text. The summary names a worst issue per axis and does not pick a winner across axes.

When the user gives an output path, write that markdown there and report the file length in bytes.
