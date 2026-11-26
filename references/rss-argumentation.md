# RSS argumentation: from robot behavior to design necessity

Use these primary papers to study technical exposition, not to reproduce an individual's voice. For current voice and organization, start with the newest relevant publications: MINT and Vec-QMDP (RSS 2026) or PO-PDDL (NeurIPS 2026), followed by Tru-POMDP (NeurIPS 2025); see the [recent paper notes](style-models.md). The earlier studies below supply specific arguments to consult when the newer set does not cover a writing decision. Use the conference year rather than a later proceedings upload date when ranking conference papers. Collaboration and author order do not establish who drafted a passage. Verify roles via [Cai's publication list](https://cindycia.github.io/publications/), not surname position.

| Anchor | Passage to inspect | Editorial move to reuse |
| --- | --- | --- |
| [LeTS-Drive, RSS 2019](https://www.roboticsproceedings.org/rss15/p18.pdf), Cai first author | Introduction, from the vehicle getting stuck to the restriction on following a prescribed path | Describe a failure the reader could recognize in a video. Identify the behavior that would resolve it, then the assumption preventing that behavior. This makes the case for changing an assumption without dismissing the method that made it. |
| [HyP-DESPOT, RSS 2018](https://roboticsproceedings.org/rss14/p04.pdf), Cai first author | Introduction and Fig. 1: irregular traversal across paths versus repeated simulations at the leaves | Divide the explanation where the work itself changes. For each part, name the operation and the resource suited to it. The figure and the prose should describe the same decomposition, not two different lists of modules. |
| [LEADER, CoRL 2022](https://proceedings.mlr.press/v205/danesh23a/danesh23a.pdf), Cai co-first and [corresponding author](https://cindycia.github.io/publications/cai-2022-leader-corl/) | Introduction and §2.2: sampling makes search practical but can omit consequential behaviors; the closest alternative biases samples with an expert distribution | Preserve the baseline's useful mechanism. Locate the residual problem precisely: which piece of information still has to be supplied, by whom, and under what conditions? State what the new method supplies instead. |

## Applying the moves to a draft

**Introduction.** Start from a demand on the robot, not praise for a technology. Narrow a broad goal with one instance only if it exposes a decision the robot otherwise cannot make. Then move from what current methods accomplish to the specific condition under which that accomplishment is insufficient. Stop once the reader can anticipate the capability needed; put module details later.

**Method.** When two stages cooperate, explain the handoff in their verbs. The first stage *produces* something identifiable; the second *uses* it to make a particular decision. An inventory of modules or a sequence of “we then …” statements is not a substitute for the dependency.

**Results.** Return to the opening difficulty. If the difficulty is manual reset effort, execution success alone cannot resolve it. If the claim is reuse rather than faster execution, compare acquisition effort at comparable task coverage. Label the comparison as a proposed test until data exist.

**Sentence rhythm.** State the main assertion early; let the next sentence qualify the assumption or explain the mechanism. Repeat a precise technical noun at the handoff rather than substituting a vague synonym. Use a contrast word only when the statements actually conflict. Read the passage without “novel,” “powerful,” and “effective”: the design distinction should survive.

### Original editing example: one paragraph, three jobs

Weak: “Our system combines imagination and online planning to enable flexible execution.”

Stronger, if the described mechanism is documented:
```tex
Practicing a placement in simulation does not determine where the receiving tray will be when the robot executes the request.
The skill therefore represents the placement relative to the tray rather than as a fixed robot trajectory.
At execution time, the robot locates the tray and computes a trajectory for its observed pose.
```

The first sentence identifies what cannot be decided in advance; the second names what can be reused; the third resolves the original uncertainty. This explains a design without claiming a measured transfer gain. Use original wording appropriate to the manuscript; do not turn this example into stock prose.
