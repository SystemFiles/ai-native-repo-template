---
status: proposed
date: 2026-12-28
decision-makers: Ben Sykes
---

# Keep implementation plans in `docs/plans`, each paired with a diagram

## Context and Problem Statement

Agents plan work and wait for approval, but a plan has no fixed place. It
stays in chat, or ends up in an ADR that can't change once accepted. Where do
plans live, and how do they serve both the agent building the work and the
human approving it?

## Decision Drivers

* An agent in a new session can pick up the work from the repo alone
* A human can grasp the change and its phases without reading agent detail
* ADRs hold decisions, not build order
* Few files per plan, with one clear owner for each fact

## Considered Options

* Markdown plan paired with an HTML diagram
* Markdown plan only
* A set of spec, task, and proof files per feature
* Plans in chat and PR descriptions

## Decision Outcome

Chosen option: "Markdown plan paired with an HTML diagram", because agents and
humans need different views of the same plan, and two linked files are the
least that gives both.

* **When:** only when the human asks for a plan, or asks to plan a feature or
  capability.
* **Files:** `docs/plans/<N>-<name>.md` for agents and
  `docs/diagrams/<N>-<name>.html` for humans, each linking to the other. `N`
  is the next unused integer, starting at 1, without zero-padding.
* **Plan:** technical enough that two people would build the same design, with
  no commands, full manifests, or values that code will own. It covers the
  goal, current state, design, slices, risks and rollback, and scope. Each
  slice names its PR, commits, dependencies, and checks.
* **Decisions:** a plan links to ADRs and never makes an ADR-level decision.
* **Approval:** only the human approves a plan, and says so explicitly. Agents
  ask, and never infer approval from an open or merged PR.
* **Status:** the plan's front matter has `status`: `not-done` or `done`. Once
  `done`, the plan and its diagram never change. Later work gets a new plan.
* **Changes:** a plan doesn't track which pieces are finished. During the
  work, its content changes only when the work deviates from it.
* **Diagram:** one self-contained HTML file with no external dependencies and
  no design system. It starts with the goals and adds detail as the reader
  scrolls, including the change and its phases.
* **Sync:** a change to either file updates both in the same commit, and that
  commit contains nothing else. The diagram can simplify the plan but adds
  nothing to it. Only `status` is plan-only.

### Consequences

* Good, because plans are versioned and reviewed like code
* Good, because ADRs don't need to carry implementation steps
* Bad, because the two files can drift; only the agent rules and review catch
  it
* Bad, because GitHub shows HTML as source, so diagrams are opened locally
* Bad, because finished plans stay searchable and can mislead a reader who
  skips the status

### Confirmation

The `write-plan` skill creates both files, and `AGENTS.md` carries the
approval and sync rules. Plan reviews check that the pair agrees.

## Pros and Cons of the Options

### Markdown plan paired with an HTML diagram

* Good, because each reader gets a format that suits them
* Good, because HTML can show the change visually and interactively
* Bad, because every edit touches two files

### Markdown plan only

* Good, because there is nothing to keep in sync
* Good, because GitHub renders it, including Mermaid
* Bad, because one file has to serve both readers, and Mermaid gives little
  control over layout

### A set of spec, task, and proof files per feature

* Good, because slices with proof make progress easy to check
* Bad, because each feature needs several documents plus proof files

### Plans in chat and PR descriptions

* Good, because it costs nothing
* Bad, because the plan is lost to the next session and can't be reviewed as a
  whole

## More Information

Adapted from a private repo that uses this convention. Its first plan is
written but not yet built, so expect changes. The `write-plan` skill holds the
workflow and the plan template. It is vendored from
[SystemFiles/skills](https://github.com/SystemFiles/skills) after this ADR is
accepted.
