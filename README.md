# Preflight review

These skills review code with the ripwire code graph.
Install them, then ask your coding agent to run one skill.

You need a local git clone. The agent reads that clone on your machine.

Here is a [sample review output](https://gist.github.com/muayyad-alsadi/bceb7bca84169ed231e2f7583391aae2) on a real-world case (duckdb PR).

## Install

You need Node.js 22.20 or later.

```bash
npx skills add muayyad-alsadi/preflight-review
```

Run that command in the project you want to review.
Add `-g` to install the skills for every project on your machine.

## Run a skill

Open the agent chat. Type `/` and choose the skill name.

| Skill | Use it when |
| --- | --- |
| `preflight-diff` | You want a fast review of the change between two commits or in the working tree. |
| `preflight-audit` | You want a fast audit of the whole source tree. |
| `preflight-deep-diff` | You want a deep diff review (runs `preflight-diff` plus ABI/layout, DMM, safety proof, field affinity, comment coherence, naming consistency, and cross-root framework reuse in one run). |
| `preflight-deep-audit` | You want a deep codebase audit (runs `preflight-audit` plus deepening opportunities, arch rules, field affinity, comment coherence, naming consistency, flags, stray branches, tool health, and cross-root framework reuse in one run). |
| `preflight-diagram` | You want synchronized `diagram.md` (Mermaid) and `diagram.html` diagrams covering as-is architecture and diagnostic/refactoring opportunities (supports full, as-is-only, or refactoring-only runs). |
| `preflight-plan` | You want to review a `PLAN.md`, `DESIGN.md`, or RFC against the live codebase (symbol reality, blast radius, shared state, parallel-lane collisions, and reuse) before coding. |
| `preflight-release` | You want a multi-PR, stacked-branch, or tag-to-tag release readiness check (merge conflicts, stranded branches, ABI/layout, feature flags, DMM trend, and doc drift). |
| `preflight-rules` | You want to audit `AGENTS.md`, `CLAUDE.md`, `.cursor/rules/**`, and `SKILL.md` for untrusted instructions, stale code refs, redundant prose, and rules to promote into `--arch` or lint checks. |
| `preflight-upgrade` | You want to preflight a dependency upgrade, framework migration, or vendored-library removal using multi-root ripwire analysis. |
| `preflight-teach` | You want a plain-English onboarding guide for one subsystem combining call-graph traces, progressive Mermaid diagrams, and design-doc rationale (`how` + `why`). |
| `preflight-refactor` | You explicitly want to execute a safe, behavior-preserving refactor (pins tests first, subtracts dead code, migrates callers atomically, and proves reader load dropped). |
| `preflight-pr` | You want to write a concise, evidence-backed PR body with a visual summary, before/after evidence, and ripwire-verified merge danger. |

Run only one skill per task. A deep skill already runs its base skill and returns one merged report.

You can also write a normal request and name the skill in that request.

The reply is markdown. It keeps Findings, Standards, and Spec in
separate sections.

## Review two commits

Use `preflight-diff`. Give the agent three facts:

- the path of the repository
- the base commit
- the head commit

Each commit id is 40 or 64 hex digits. Get the full id with:

```bash
git rev-parse main
git rev-parse HEAD
```

Say which id is the base.

```text
/preflight-diff
Review /home/me/app.
Base: <full id from git rev-parse main>
Head: <full id from git rev-parse HEAD>
```

You can add ticket text or a spec path. You can also give a file path
for the report.

## Audit the whole tree

Use `preflight-audit`. Give the repository path.
A subdirectory limits the audit to that directory.

```text
/preflight-audit
Audit /home/me/app.
```

This skill does not take two commits. For a diff, use `preflight-diff`.

You can add ticket text or a spec path. You can also give a file path
for the report.

## How does it work?

These skills run on top of the [ripwire](https://github.com/redhat-et/ripwire) code graph engine.

Instead of burning context tokens walking files and grepping by hand, the deterministic `ripwire` CLI does the heavy lifting locally: indexing symbols, computing call graphs, blast radius, cognitive complexity deltas, clone groups, dependency cycles, and Mermaid module graphs in milliseconds. The coding agent reads only the compact ranked rows and exact symbol ranges it needs to reason about defects, standards, specs, and architecture.

## Credits

These skills draw inspiration from:

- [Matt Pocock's engineering skills](https://github.com/mattpocock/skills) (`code-review`, `codebase-design`, and `improve-codebase-architecture`)
- [Jad Madi's skills](https://github.com/jadmadi/skills) (`codebase-artifact`)
