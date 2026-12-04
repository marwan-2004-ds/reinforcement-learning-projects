# Assignment 4 — Different Neural Architectures: *Vault Heist* (DQN)

| File | Content |
|---|---|
| `Vault_Heist_DQN_Architectures.ipynb` | Full implementation, executed with all outputs (game, 4 architectures, DQN, results, discussion) |
| `Vault_Heist_DQN_Architectures.pptx` | Presentation (15 slides, speaker notes included) |
| `plots/` | board, cumulative reward, training details, learned behaviour |

## The game
6×6 vault. The thief starts at (5,0), steals the **gem** at (0,0), then reaches the **exit** at (5,5) (blocked until the gem is held). A **guard** patrols a corridor on a fixed 6-step loop; being caught ends the game.
State = 6×6×6 tensor (thief, walls, guard moving right, guard moving left, target, has-gem). Actions: UP/DOWN/LEFT/RIGHT.
Rewards: −1 step, −2 bump, +15 gem, −30 caught, +50 exit. γ = 0.97, max 60 steps.

## Method
Deep Q-Network (replay buffer 20 000, target network synced every 200 updates, ε-greedy 1.0 → 0.05 over 600 episodes, Huber loss, Adam 1e-3), 1000 episodes.
Only the **neural architecture** changes: Shallow MLP (14 k params), Deep MLP (97 k), Dueling MLP (36 k), CNN (316 k). Each is trained with 5 seeds.

## Results
| Architecture | Avg reward (last 100) | Episodes to solve | Greedy test (5 seeds) | Train time |
|---|---|---|---|---|
| Shallow MLP | 49.0 | 602 | 5/5 | 5.9 s |
| Deep MLP | 45.3 | 552 | 4/5 | 10.1 s |
| Dueling MLP | 46.8 | 528 | 5/5 | 7.8 s |
| CNN | 49.3 | 577 | 5/5 | 65.7 s |

* Every architecture learns the optimal behaviour: steal the gem, escape in **15 steps** for **+51**.
* The cumulative reward falls while ε is high, reaches a minimum (CNN: episode ≈ 319, Shallow MLP: ≈ 477), then rises steadily.
* The CNN is the most consistent but ~10× slower; the Deep MLP was the least stable (one seed still caught in the greedy test).
