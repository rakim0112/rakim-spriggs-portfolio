# CS 499 — Enhancement Two: Algorithms and Data Structures
**Rakim Spriggs | Southern New Hampshire University**  
**Artifact: CS-370 Pirate Intelligent Agent**

## Artifact description
The CS-370 Pirate Intelligent Agent trains an agent to navigate an 8-by-8 maze toward treasure using a deep Q-learning approach. The original notebook combines environment observations, legal-action selection, reward feedback, experience replay, a neural network, a target network, and a training loop. Course starter code supplied the environment and support framework; my work focused on the training process and its evaluation.

## Enhancements and design trade-offs
The enhanced training logic supports baseline geometric exploration and an alternative linear epsilon schedule, explicit initial exploration, random seeds, and structured training metrics. The gradient function is bound to the supplied model and a fresh optimizer is created for each run. I replaced unbounded game-result history with a deque holding the recent 32 outcomes and separate lifetime counters. This changes result-history storage from O(E) across E games to O(W) for a fixed window W. Recording a result is O(1), while calculating the recent rate is O(W). Positive-integer validation and a configurable maximum episode-step count also prevent invalid settings and unbounded episodes. A step-cap termination is counted as an unsuccessful terminal outcome, which must remain consistent in comparisons.

## Testing and evaluation
I reran the package's 20 automated checks; all 20 passed. They cover benchmark schedule behavior, notebook syntax and control flow, option validation, bounded episodes, rolling-window metrics, lifetime totals, and optimizer/model closure binding. Some notebook tests use test doubles for missing model and environment dependencies; they do not execute TensorFlow gradients or prove learning convergence.

The independent tabular Q-learning benchmark ran five fixed seeds for each schedule, with 600 training games per run. Both schedules achieved 100% greedy evaluation success across 50 non-goal starting cells. Mean training success was 90.90% for the baseline schedule and 82.93% for the linear schedule. These results apply to the separate tabular benchmark, not the deep Q-network, and do not show that linear decay is superior.

## Skills, outcomes, and reflection
This artifact most directly demonstrates algorithm design and evaluation, including the trade-offs between exploration, exploitation, runtime limits, and memory use. It also demonstrates technical communication through explicit metrics, reproducible test instructions, provenance records, and clear limits on claims. The work reinforced that a configurable algorithm is not automatically a better algorithm; performance must be measured under controlled conditions.

## Remaining execution limitation
The recovered package does not contain the original `TreasureMaze.py`, `GameExperience.py`, or original requirements file. The tested runtime lacks TensorFlow, Keras, matplotlib, and notebook execution dependencies. The original and enhanced notebooks are preserved, but neither has been fully executed as a DQN experiment in the recovered environment. The 20 passing checks and tabular results must not be presented as DQN training results. To complete full neural-network validation, obtain the authorized original course support files and recreate the course runtime, then execute baseline and enhanced notebooks in fresh kernels with matched seeds, maze, model initialization, training budget, replay settings, target refresh, and step cap.