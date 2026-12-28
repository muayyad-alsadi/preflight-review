# AGENTS.md

Write in ASD-STE100 Simplified Technical English. Use short sentences.
Write for readers who use English as a second language.
Write clearly, as one human talking to another human.
Cut AI filler: no trailing `-ing` clauses that add no fact, no vague
attributions, no abstract metaphor nouns, and at most one hedge (`may`).
Name the mechanism, the `file:line`, or the tool number.

## This repository

This repository holds skills for a preflight code review.
The review uses the ripwire code graph.

| Skill | Path | Subject |
| --- | --- | --- |
| `preflight-diff` | `skills/preflight-diff/SKILL.md` | Fast diff review (two commits or working tree) |
| `preflight-audit` | `skills/preflight-audit/SKILL.md` | Fast full-tree audit |
| `preflight-deep-diff` | `skills/preflight-deep-diff/SKILL.md` | Full `preflight-diff` plus deep ABI, DMM, safety proof, semantics, and cross-root reuse |
| `preflight-deep-audit` | `skills/preflight-deep-audit/SKILL.md` | Full `preflight-audit` plus deepening opportunities, arch rules, hygiene, history, and cross-root reuse |
| `preflight-diagram` | `skills/preflight-diagram/SKILL.md` | Generate synchronized `diagram.md` (Mermaid) and `diagram.html` architecture diagrams from ripwire |
| `preflight-plan` | `skills/preflight-plan/SKILL.md` | Review a `PLAN.md`, `DESIGN.md`, or RFC against the live codebase before coding |
| `preflight-release` | `skills/preflight-release/SKILL.md` | Audit multi-PR, stacked-branch, or tag-to-tag release readiness |
| `preflight-rules` | `skills/preflight-rules/SKILL.md` | Audit `AGENTS.md`, `CLAUDE.md`, `.cursor/rules/**`, and `SKILL.md` against tooling and code |
| `preflight-upgrade` | `skills/preflight-upgrade/SKILL.md` | Multi-root preflight for dependency upgrades, framework migrations, and vendored-lib removal |
| `preflight-teach` | `skills/preflight-teach/SKILL.md` | Plain-English subsystem guide combining call-graph flow, progressive diagrams, and design-doc rationale |
| `preflight-refactor` | `skills/preflight-refactor/SKILL.md` | Behavior-preserving refactoring workflow (edits code: pin tests, subtract dead weight, atomic migrate, prove reader-load drop) |
| `preflight-pr` | `skills/preflight-pr/SKILL.md` | Write a concise, evidence-backed PR body (visual summary, before/after evidence, door and blast radius) |

Install with `npx skills add owner/repo`.

Read the skill that matches the request. Follow that skill.
A diff review and a full audit are different tasks. Do not mix them.
A deep skill runs its base skill first and merges both passes into one
reply. The user runs only the deep skill, never both skills in sequence.

## Choose the skill

Use `preflight-diff` when the user gives two commits, two object ids,
or a diff to review (or working-tree changes against `HEAD`).
Use `preflight-deep-diff` when the user asks for a deep diff review.

Use `preflight-audit` when the user asks for a full audit of the tree.
Use `preflight-deep-audit` when the user asks for a deep audit or
architecture deepening review. A full audit has no base id and no head id.

Use `preflight-diagram` when the user asks to diagram or visualize a
codebase as `diagram.md` and `diagram.html`.

Use `preflight-plan` when the user asks to review a plan, design doc, or
RFC against the live codebase before coding.
Use `preflight-release` when the user asks for release readiness or a
stacked-branch merge check.
Use `preflight-rules` when the user asks to audit `AGENTS.md`,
`CLAUDE.md`, rules, or `SKILL.md` files for drift and enforceability.
Use `preflight-upgrade` when the user asks to preflight a dependency
upgrade or framework migration.
Use `preflight-teach` when the user asks to explain how a subsystem works
and why it is built that way.
Use `preflight-refactor` only when the user explicitly asks to refactor
code (all other `preflight-*` skills are strictly read-only).
Use `preflight-pr` when the user asks to write a PR body or description
for a branch.

When the request names the wrong skill, switch to the skill that matches
the subject. Say which skill you use.

## Evidence

Ripwire answers structural questions. Use the ripwire tool when it asks
the same question.

Rank a symbol first. Then read that symbol. Do not read a whole source
file. Do not walk the tree by hand.

A count from ripwire is a floor. A zero means none found. It does not
mean none exists.

Quote the tool row that supports a statement. Do not rewrite a quoted
block.

## Findings, standards, and spec

Keep Findings, Standards, and Spec in separate sections.

A finding is a bug, a security issue, or a significant performance
problem. A finding needs a concrete trigger in the reviewed tree or in
the diff. A smell alone is not a finding.

Write at most three findings. Keep the three with the largest impact.
When the impact is high and the evidence is thin, write the finding and
say what is still uncertain.

A documented rule in the reviewed repository wins when it allows a
pattern that a smell would flag. Cite that rule as the file plus the
rule.

When no spec exists, write `no spec available`. Do not invent requirements.

## Reply

Use the reply template in the skill. The reply is markdown.

- Name the repository path.
- For a diff, name both object ids.
- For an audit, name the git stamp, or write `no git history`.
- Include effort, tests, security, findings, standards, spec, and
  the summary.
- The summary names the worst issue on each axis. It does not pick
  one winner across axes.
- Include Tickets only when the user supplied ticket text.
- When the user gives an output path, write the markdown there and
  report the file length in bytes.

Write every reply in the language style at the top of this file.
Use the same word for the same thing. Use the active voice.
Put one idea in each sentence. Name the file, the lines, and the
trigger.

## When you change these skills

The skill `name` matches the directory name: `preflight-diff`,
`preflight-audit`, `preflight-deep-diff`, `preflight-deep-audit`,
`preflight-diagram`, `preflight-plan`, `preflight-release`,
`preflight-rules`, `preflight-upgrade`, `preflight-teach`,
`preflight-refactor`, or `preflight-pr`.

Put a step in the skill that owns that step. Put a rule that applies
to both skills in this file.

Keep the completion line for each step. A reader must be able to tell
when the step is done.

Keep the reply template in the skill. Point to this file for the
language style. Do not copy the full procedure into this file.
