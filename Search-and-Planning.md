# Search and Planning

The core algorithm has three stages:

1. Forward-chaining expert-system reasoning.
2. STRIPS-style symbolic planning.
3. A* search, compared with uniform-cost search.

## Facts and rules

Answers are converted to tuple facts. Static facts describe which habits relate to which reliance patterns and which support step fixes each pattern.

| Rule | Purpose |
| --- | --- |
| R1 | Flags sycophancy when unchecked answers are high and the chatbot usually agrees |
| R2 | Flags over-reliance when unchecked answers are high and daily use is at least four hours |
| R3 | Flags isolation for low person-to-person discussion and chatbot use for decisions |
| R4 | Flags late-night drift for at least one hour of late-night chatbot use |
| R5 | Marks habits as at risk when they feed a flagged pattern |
| R6 | Adds the support step required for every flagged pattern |

Forward chaining starts from the static facts and derived facts, then fires rules until no new facts are produced.

## Planning state

A state contains:

- Current half-hour usage blocks for each habit.
- The habit that received a big cut in the previous week, or no habit.
- Support steps already set up.

An action represents one week. Actions are setup weeks or small/big cuts.

## Preconditions and effects

- A cut cannot move usage below the target.
- A habit cannot receive consecutive big cuts.
- A big cut for an at-risk habit requires that habit's support steps first.
- Setup actions add support steps.
- Once support is in place for an at-risk habit, that habit becomes one difficulty point easier to cut.

## Search

A* orders nodes by accumulated cost plus a heuristic estimate. The heuristic charges for remaining blocks at the cheapest rate a habit could eventually reach and charges each missing support step one setup-week cost.

Uniform-cost search uses the same problem with no heuristic. Both implementations run both searches for comparison, while A* selects the reported plan.
