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
