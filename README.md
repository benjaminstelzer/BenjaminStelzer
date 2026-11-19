# Benjamin Stelzer

I build Agent Skills for coding agents, aimed at changes that hold up and that
you can actually check. The Scoville Suite starts from the engineering rules
in Scoville Code and adds Skills for interfaces, planning, review and
coordination.

## Why I build these Skills

I work at [dynamitec](https://www.dynamitec.de/), and these Skills come out of
my own work with AI agents on real projects.

The same problems keep coming back: agents add structure before they
understand the existing code, forget decisions made earlier, or report results
they never checked.

Scoville Code handles the engineering side. A change has to solve the actual
problem, fit the codebase and come with evidence: what works and what is still
unchecked.

The other Skills grew out of the work around those changes. With Scoville
Workflow, agents now carry out planned tasks over several days while I barely
have to step in. Every piece is implemented and then reviewed, which helps
catch mistakes before later work builds on them. That makes it less likely
that autonomous changes drift away from the plan.

## How it fits together

Take a feature that touches both the backend and the interface. Plan records
the goal, decisions, tasks and acceptance criteria. When I ask Workflow to run
it in Codex, a coordinator hands clearly bounded pieces to worker chats. The
workers implement and test the changes following Code's engineering rules, and
UI adds the interface decisions and checks the rendered result.

Separate reviewers then look at the work. Findings go back for correction,
accepted progress is written into the Plan, and successor chats take over the
unfinished assignment and the open issues. Nobody has to reconstruct the
project from a long conversation.

```mermaid
flowchart TD
    P["Plan: goal, tasks and acceptance criteria"] --> C["Workflow coordinator"]
    C --> W["Worker: implement and test<br/>Code + UI where needed"]
    W --> R["Independent review<br/>when required"]
    R -->|Findings: new worker| W
    R -->|Required checks pass| A["Coordinator: accept work<br/>and update Plan"]
    A -->|Work remains| C
    A -->|Plan complete| D["Done"]
```

A small fix may only need Code, or Code and UI. Longer tasks add planning and
coordination on top, but the engineering foundation stays the same.

## Scoville Suite

If you work in Codex, use
[Scoville Suite for Codex](https://github.com/benjaminstelzer/scoville-suite-for-codex).
For Claude Code and other Agent Skills hosts, use
[Scoville Suite](https://github.com/benjaminstelzer/scoville-suite). Both
include Code, Plan, UI and Handoff. The Codex edition adds Workflow, Ask and
Setup. Workflow is Codex-only for now because Codex is my daily driver. A
Claude Code version is planned.

- [Workflow for Codex](https://github.com/benjaminstelzer/scoville-suite-for-codex/tree/main/members/scoville-workflow-for-codex)
  runs a repository Plan across workers, reviewers and successor chats.
- [Code](https://github.com/benjaminstelzer/scoville-code)
  guides implementation, diagnosis and review, with checks that match what a
  mistake would actually cost.
- [Plan](https://github.com/benjaminstelzer/scoville-plan)
  keeps goals, tasks, decisions and progress available from one session to
  the next.
- [UI](https://github.com/benjaminstelzer/scoville-ui)
  covers interface structure, wording and interaction and checks the rendered
  result, including plugin-owned WordPress admin pages.
- [Handoff](https://github.com/benjaminstelzer/scoville-handoff)
  turns unfinished work into a prompt another session can continue from, for
  transfers outside Workflow.
- [Ask for Codex](https://github.com/benjaminstelzer/scoville-ask-for-codex)
  brings in independent, read-only advice from the Codex or Claude advisers
  you configure.
- [Setup](https://github.com/benjaminstelzer/scoville-suite-for-codex/tree/main/members/scoville-setup)
  manages the project's model and Workflow settings.

Each Skill except Workflow and Setup is also available on its own.

## How I work

A new Skill starts with a problem that keeps coming back in my own projects.
First I check whether it belongs in an existing Skill, because a separate
Skill only makes sense with a clear responsibility of its own. Targeted tests
then probe the boundaries: when it should apply, when it should stay out and
when several Skills need to work together. The results sharpen both the
descriptions and the division of work.

To improve existing Skills, I run a lot of tests and read through complete
project conversations. Over months, that has shown patterns across
implementation, review and correction that you would never see in a single
answer: a plausible result that hides a missed requirement, or a safeguard
that grows into layers of checks costing more than the problem is worth.

Those findings turn into test cases and corrections to the instructions. I
compare the next runs with earlier results: did the original failure go away,
and did anything change elsewhere? Repeated searches, unnecessary checks and
oversized output count too, because they eat time and context the task needs.

I deliberately test with smaller models than the ones I use every day. The
instructions have to work without a stronger model filling in missing context
or resolving ambiguities. When those runs fail, they show where the wording,
scope or order still needs work.
