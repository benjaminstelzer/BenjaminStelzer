# Benjamin Stelzer

I build Agent Skills for Codex and Claude Code. Most started with a problem
I kept running into on my own projects.

## Why I build these Skills

I work at [dynamitec](https://www.dynamitec.de/). I've seen agents write a
second version of a function that was already there and forget why we
made a decision a week earlier.

My particular favorite is “All tests passed.” That can be entirely true
even if none of them covered the bug I asked the agent to fix.

That's where Scoville Code started. I want the agent to understand the
existing code, fix the problem where it occurs and tell me how it checked
the result. I also want to know what it couldn't check.

For a small fix, that's often enough. If the change affects what people see
or do on a page, I use Scoville UI as well.

## How I work on longer projects

I use Plan to record what we're trying to do, what we've decided and how
we'll know when the work is done. In Codex, Workflow takes the Plan one
Step at a time. The agent in my chat writes the code and runs the checks.
It can ask a read-only Explorer to look into a question. A fresh Reviewer
checks each change, and the review also covers the Work Item as a whole.

The agent in my chat makes any corrections, records progress in the Plan
and commits the accepted changes to Git. I've had projects run for days
with very little input from me. One reason that works is that a reviewer
can catch a mistake before the next Step builds on it.

## Scoville Suite

For **Codex desktop**, use [Scoville Suite for Codex Mainloop](https://github.com/benjaminstelzer/scoville-suite-for-codex-mainloop).
For **Claude Code and other Agent Skills hosts**, use [Scoville Suite](https://github.com/benjaminstelzer/scoville-suite).
Both editions include these seven Skills.

- [Code](https://github.com/benjaminstelzer/scoville-code) helps an agent implement a change, track down a bug or review a patch.
- [Plan](https://github.com/benjaminstelzer/scoville-plan) keeps decisions and progress in the repository so you can pick up where you left off.
- [UI](https://github.com/benjaminstelzer/scoville-ui) checks how an interface looks and works, including WordPress admin pages that a plugin adds.
- [Handoff](https://github.com/benjaminstelzer/scoville-handoff) gives you a prompt to continue unfinished work in another chat.
- [Project Context Cleanup](https://github.com/benjaminstelzer/scoville-suite/tree/main/packages/scoville-project-context-cleanup) helps you revise project instructions without losing the conditions and exceptions that matter.
- [Skillwriter](https://github.com/benjaminstelzer/scoville-skillwriter) helps you write and review Skills and reusable prompts.
- [Clear Prose](https://github.com/benjaminstelzer/scoville-clear-prose) helps models write German and English that you can follow on the first reading.

The Codex edition adds three more.

- [Workflow](https://github.com/benjaminstelzer/scoville-suite-for-codex-mainloop/tree/main/packages/scoville-workflow-for-codex) runs the Steps in your Plan and assigns independent reviews.
- [Ask](https://github.com/benjaminstelzer/scoville-ask-for-codex) gets a second opinion from the Codex or Claude advisers you choose. They can read the code but have no permission to change it.
- [Setup](https://github.com/benjaminstelzer/scoville-suite-for-codex-mainloop/tree/main/packages/scoville-setup) shows and saves your choices of models and reasoning levels. If you're moving from an earlier Codex suite, ask Setup to clean up the old settings. It keeps your personal settings.

Workflow, Setup and Project Context Cleanup come only with their respective
suites. You can also install any of the other Skills on its own.

## WordPress Skills

[Fluid Base for Divi](https://github.com/benjaminstelzer/fluid-base-for-divi-skill)
helps an agent trace a font size or a gap back to the setting that controls it.
That matters when you want to change one module and leave the others alone.

## Applications

[Scoville Plan Viewer](https://github.com/benjaminstelzer/scoville-plan-viewer/releases/latest)
lets you read Plans, follow progress and look up Decisions across local
projects. It leaves your files alone. You can update it independently of
the Plan Skill.

## How I test the Skills

Before I add a Skill, I check whether one of the others already does the
job. Then I try cases where the agent should use it, cases where it should
leave it alone and cases that need several Skills.

I also go back through entire project conversations. A safeguard can sound
quite reasonable in one answer. Across a few weeks of work,
you can see how often the agent repeats a check that rarely tells you
anything new.

I turn those cases into tests and compare runs before and after a change.
Did the agent catch the original problem? Did it break something else?
How often did it repeat a search or fill the chat with output nobody needed?

My baseline for targeted tests is `gpt-6.2-sol` and Claude Opus 5.5 at medium
reasoning effort. I look at what the agent actually did, whether it stayed
within its permissions and whether the next person could use the result.
Shorter instructions are easy enough to write. Getting an agent to follow
them is a different matter.
