# Reward Hacking in a Small Gridworld

Mini project, Week 2. Status: Planned. Budget: about 5 hours.

## Question

[Draft: can a tabular RL agent be shown to maximise a proxy reward while failing the intended objective, and how does the gap change as the proxy gets closer to the true objective?]

## Before coding

- What's the intended objective? What's the proxy reward, and exactly how is it misspecified?
- What result would show reward hacking, as opposed to an agent that hasn't finished learning?
- Which real cases does this mirror? (Read: Amodei et al. 2016, *Concrete Problems in AI Safety*; Krakovna et al. specification gaming examples.)

## Plan

1. Environment (plain Python or Gymnasium), deterministic, small.
2. Tabular Q-learning agent. Write the update rule yourself.
3. Train on proxy reward; measure both proxy and true return.
4. Vary the misspecification; plot the gap.
5. Several seeds; report mean and spread.

## Results

None yet.

## Limitations

## References
