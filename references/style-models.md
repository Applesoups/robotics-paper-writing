# Four writing moves and when to use them

These notes describe choices in the supplied papers, not universal prescriptions. The sample sentences are original illustrations, not quotations or evidence of RoboEden results.

### 1. Concrete task → missing information → formal problem

In [Tru-POMDP, §§1, 3, 5](https://proceedings.neurips.cc/paper_files/paper/2025/file/4fb6b4482e4e24a33a3de5b01a011eb0-Paper-Conference.pdf), a household request exposes two distinct unknowns: what the person wants and which objects are present but hidden. Formal uncertainty follows from the decisions the robot faces. The experiments return to those difficulties as explicit questions. Use this move when the example explains *why the formulation is needed*, not for narrative color.

Original example: “An instruction to clear the counter specifies the desired surface state but not where each item belongs. The robot must distinguish uncertainty about the destination from uncertainty about whether the last placement succeeded.”

### 2. Useful distinction → design constraint → discriminating test

[Mimic Intent, Not Just Trajectories (MINT), §I, Fig. 1, and the one-shot transfer comparison](https://arxiv.org/pdf/2602.08602) distinguishes what a behavior accomplishes from how a particular motion realizes it. The authors link this distinction to a constraint on the representation and probe it by transferring an intent token. When presenting an abstraction, explain which variation it is meant to preserve or discard; then say which intervention would test that claim. A visualization alone need not establish transfer.

Original example: “Moving a tray changes the reach trajectory but not the placement goal. To test whether the skill separates those quantities, vary the tray pose while keeping the requested placement fixed.” This states a proposed test, not a result.

### 3. Formal object → construction procedure → online consumer

[PO-PDDL, §§3–6](https://arxiv.org/abs/2606.15654) first specifies the planning representation, then explains how evidence from demonstrations yields its components, and finally puts the learned domain to work in belief-space planning. This order separates *what was acquired* from *what uses it*. Use it when a system has both a development stage and an execution stage; do not imply that every component is trained.

Original LaTeX example: two source lines, one rendered paragraph.

```tex
During development, the system records the geometric conditions under which each skill succeeded.
At execution time, the planner uses those records to select a skill whose conditions match the current observation.
```

### 4. Bottleneck → specific mechanism → comparison at the right scale

[Vec-QMDP, §I and the computational throughput and multithreading studies](https://arxiv.org/abs/2602.08334) traces a planning bottleneck to how search executes on hardware. Its evaluation distinguishes tree-building throughput from end-to-end latency and tests thread-level parallelism while retaining the vectorized kernels. Use this move for efficiency claims. Match the measurement to the part that changed, and name what is held fixed.

Original revision: Replace “Scheduling makes the robot more efficient” with “We compare development schedules on the same task set and measure the simulation trials required to obtain the same verified skill coverage.” Trials measure acquisition effort, not execution latency. Report either only if measured.

## Quick calibration

If a paragraph reads like four paper summaries, remove the paper names temporarily. If no substantive claim remains, rewrite around the common assumption and attach the citations afterward. If a method paragraph reads like a list of modules, trace one artifact between two modules instead. If a results paragraph still sounds convincing with the baseline or test condition removed, its wording is probably too generic.
