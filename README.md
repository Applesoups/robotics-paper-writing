# Robotics Paper Writing — RSS 2027

This branch adapts the general writing skill to **RSS 2027 Stage 1**. Start with the [conference requirements and editing checklist](references/rss-2027-stage-1.md), then use [SKILL.md](SKILL.md) for drafting and revision. For venue-independent guidance, use the [main branch](https://github.com/Applesoups/robotics-paper-writing/tree/main).

A Markdown skill for drafting and revising English robotics papers in LaTeX. It helps a writer connect what a robot must do to a specific design choice, then distinguish what the design is intended to achieve from what the experiments actually show.

## Use the skill

Point your writing assistant to [SKILL.md](SKILL.md), identify the manuscript section, and say whether you want a draft, a revision, or a verbatim transfer from an approved outline. No build or installation step is required to read the skill.

Example request:

> Use this skill to revise the opening paragraph of my introduction. Keep the central claim, cut repeated motivation, and show me the revision before editing the manuscript.

In LaTeX, one logical paragraph stays one rendered paragraph. Put each argumentative step on its own source line without inserting a blank line between steps.

## Where the guidance comes from

The starting set comprises four recent papers coauthored by Panpan Cai. Three earlier papers where she is first or co-first author provide additional comparisons. Recent work carries more weight; among closely matched papers, the selection favors RSS and verified first or corresponding authorship. See [Cai's publication list](https://cindycia.github.io/publications/) for venue and authorship context. The notes study how published arguments work; they do not attribute a particular passage to an individual author or imply endorsement.

| Paper | Venue | What to look for |
| --- | --- | --- |
| [Mimic Intent, Not Just Trajectories](https://arxiv.org/abs/2602.08602) | RSS 2026 | How a distinction between intent and execution becomes a design choice and a transfer test. |
| [Vec-QMDP: Vectorized POMDP Planning on CPUs for Real-Time Autonomous Driving](https://arxiv.org/abs/2602.08334) | RSS 2026 | How to distinguish the throughput of one component from end-to-end latency. |
| [PO-PDDL: Learning Symbolic POMDPs from Visual Demonstrations for Robot Planning Under Uncertainty](https://arxiv.org/abs/2606.15654) | NeurIPS 2026 | How to separate a learned representation, its construction, and its use by a planner. |
| [Tru-POMDP: Task Planning Under Uncertainty via Tree of Hypotheses and Open-Ended POMDPs](https://proceedings.neurips.cc/paper_files/paper/2025/file/4fb6b4482e4e24a33a3de5b01a011eb0-Paper-Conference.pdf) | NeurIPS 2025 | How a household request exposes the uncertainty a formal model must capture. |
| [LEADER: Learning Attention over Driving Behaviors for Planning under Uncertainty](https://proceedings.mlr.press/v205/danesh23a.html) | CoRL 2022 | How to acknowledge the closest method's strength before isolating the assumption that remains. |
| [LeTS-Drive: Driving in a Crowd by Learning from Tree Search](https://www.roboticsproceedings.org/rss15/p18.html) | RSS 2019 | How a visible robot failure motivates relaxing a planning constraint. |
| [HyP-DESPOT: A Hybrid Parallel Algorithm for Online Planning under Uncertainty](https://roboticsproceedings.org/rss14/p04.pdf) | RSS 2018 | How to explain a system by matching each operation to the resource that performs it. |

The [recent-paper notes](references/style-models.md) and [RSS argumentation guide](references/rss-argumentation.md) identify passages to read and give original editing examples. The papers are linked, not redistributed. A paper used here to study writing is not automatically a citation for a scientific claim in your manuscript.

## Add papers in your own fork

**To add papers or change the reference mix, fork this repository and make the changes in your own fork.** This keeps the original collection curated and lets your version reflect your subject and venue.

1. Add a row to the table in your fork with a primary-source link and the verified venue and year.
2. Under `references/`, note the specific passage, what writing decision it illustrates, and when that choice would be useful. Write an original example rather than copying the passage.
3. Update `SKILL.md` only if the new source changes the guidance. Point your writing assistant at your fork's copy.
