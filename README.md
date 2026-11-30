# Benjamin Stelzer

I build Agent Skills for coding agents, aimed at changes that hold up and that
you can actually check. The Scoville Suite starts from the engineering rules
in Scoville Code and adds Skills for interfaces, planning, review,
coordination and writing.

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

Plan records the goal, decisions, Steps and acceptance criteria. In Codex,
Scoville Suite for Codex Mainloop keeps planning, implementation and checks in
the current chat.
Read-only Explorers investigate questions. Fresh independent Reviewers inspect
changed Steps and the complete Work Item. Their findings lead to one bounded
correction. Accepted progress and versionable changes go into Plan and Git.
Code supplies the engineering rules, and UI adds interface and rendered checks.

A small fix may only need Code, or Code and UI. For longer tasks I use Plan to
track the work and Workflow to run it one Step at a time.

## Scoville Suite

Choose [Scoville Suite for Codex Mainloop](https://github.com/benjaminstelzer/scoville-suite-for-codex-mainloop)
for Codex, or [Scoville Suite](https://github.com/benjaminstelzer/scoville-suite)
for Claude Code and other Agent Skills hosts. Both include Code, Plan, UI,
Handoff, Project Context Cleanup, Skillwriter and Clear Prose. Mainloop adds
Workflow, Ask and Setup. It is the maintained Codex edition. Moving from
earlier copies happens only when you ask for it and preserves personal
settings.

- [Workflow for Codex](https://github.com/benjaminstelzer/scoville-suite-for-codex-mainloop/tree/main/packages/scoville-workflow-for-codex)
  runs one Step at a time in the current chat, exactly as the Plan states it,
  with read-only Explorers and fresh independent Reviewers.
- [Code](https://github.com/benjaminstelzer/scoville-code)
  guides implementation, diagnosis and review, with checks that match what a
  mistake would actually cost.
- [Plan](https://github.com/benjaminstelzer/scoville-plan)
  keeps goals, tasks, decisions and progress available from one session to
  the next.
- [UI](https://github.com/benjaminstelzer/scoville-ui)
  covers interface structure, wording, interaction and rendered checks,
  including plugin-owned WordPress admin pages.
- [Handoff](https://github.com/benjaminstelzer/scoville-handoff)
  turns unfinished work into a continuation prompt for requested transfers.
- [Ask for Codex](https://github.com/benjaminstelzer/scoville-ask-for-codex)
  gets independent read-only advice from configured Codex or Claude advisers.
- [Setup](https://github.com/benjaminstelzer/scoville-suite-for-codex-mainloop/tree/main/packages/scoville-setup)
  shows and saves the project's three pairs of model and reasoning level for
  Workflow and, when you ask, cleans up settings from an earlier Codex suite.
- [Project Context Cleanup](https://github.com/benjaminstelzer/scoville-suite/tree/main/packages/scoville-project-context-cleanup)
  handles requested edits to project rules and to the text in `PROJECT_INDEX.md`
  while preserving meaning, scope and which Skill owns which record.
- [Skillwriter](https://github.com/benjaminstelzer/scoville-skillwriter)
  writes and reviews Skills and reusable prompts for current frontier models.
- [Clear Prose](https://github.com/benjaminstelzer/scoville-clear-prose)
  writes German and English text that you follow on the first reading.

Code, Plan, UI, Handoff, Ask, Skillwriter and Clear Prose are also available on
their own.
Workflow, Setup and Project Context Cleanup come through their suites.

## Applications

- [Plan Viewer](https://github.com/benjaminstelzer/scoville-plan-viewer/releases/latest)
  provides a read-only desktop view of local Plans, progress and Decisions across
  projects. Builds and updates are independent of the Scoville Plan Skill.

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

I use `gpt-6.2-sol` and Claude Opus 5.5 at medium reasoning effort as the
baseline for targeted model tests.
The cases check actual actions, preserved boundaries and whether the result
helps its next recipient. Source review and shorter text alone do not establish
that a model follows the instructions.
