# Treasure Hunt: Monte Carlo with the Incremental Mean

First-visit Monte Carlo control on a 6x6 slippery grid: `Q(s,a) <- Q(s,a) + (G - Q(s,a)) / N(s,a)`,
epsilon-greedy (1.0 to 0.05), gamma 0.95, 3000 episodes.

**Result:** average reward from -39 to +8.3; the greedy agent reaches the treasure in 87% of 500 test games.

![Learned policy](plots/policy_map.png)

Files: notebook, presentation, `plots/`, `results_output.txt`.
