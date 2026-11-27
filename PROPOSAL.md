# Capstone Proposal: Track A (Research)

**Student:** Irtza Hassan (Reg. No. 580314) | **Date:** 27 November 2026 | **Repository:** [GitHub link to be added]

## 1. Benchmark paper
H. van Seijen, H. van Hasselt, S. Whiteson and M. Wiering, "A Theoretical and Empirical Analysis of Expected Sarsa," *Proc. IEEE Symposium on Adaptive Dynamic Programming and Reinforcement Learning (ADPRL)*, 2009, pp. 177-184. DOI: 10.1109/ADPRL.2009.4927542.
Venue: IEEE ADPRL 2009. The paper was given in the AI course and approved for this project by the course instructor. Code/data: the paper gives no public code; I will implement all three agents myself in Python.

## 2. Result to reproduce
**Figure 4** of the paper: deterministic windy grid world (7x10 grid, epsilon-greedy with epsilon = 0.1). It shows the average return over the first n = 100 episodes as a function of the learning rate alpha (0.1 to 1.0) for Sarsa, Q-learning and Expected Sarsa, averaged over 10,000 runs. The paper reports that Expected Sarsa and Q-learning perform essentially equally with optimal alpha = 1, that Sarsa's optimal alpha is lower, and that at their optimal alphas the return difference between Expected Sarsa (-45.0) and Sarsa (-58.3) is 13.3 in favour of Expected Sarsa. I will reproduce this curve and this difference.

## 3. Research question
The paper tests only two levels of environment stochasticity on the windy grid world (0% in Fig. 4 and 20% in Fig. 5) and states that the advantage of Expected Sarsa over Sarsa shrinks when the environment is more stochastic (Hypothesis 2). **Research question:** how does the gap in best-alpha average return between Expected Sarsa and Sarsa (first 100 episodes, epsilon = 0.1) change as the probability of a random move rises from 0% to 50% in steps of 10%, and does it shrink steadily as Hypothesis 2 predicts? The 0% and 20% points also check my reproduction against the paper (gaps of 13.3 and 4.6).

## 4. Data and compute
No dataset is needed: I implement the environment and agents in Python (NumPy, Matplotlib). Runs on a laptop CPU or Google Colab. Many independent runs are vectorised with NumPy; if 10,000 runs per setting is too slow, I will use fewer runs and report standard errors.

## 5. Plan
- **By 4 Dec:** windy grid world, Sarsa, Q-learning and Expected Sarsa implemented with pytest tests; Figure 4 reproduced and compared with the paper's values.
- **By 18 Dec:** noise sweep (0% to 50%), results table and plot, 4-6 page IEEE paper, Python skills profile link in the README.
- **Fallback:** if the reproduction does not match, I report the difference and explain it; if the sweep is too slow, I use 0%, 20% and 40% only, or reproduce the cliff walking result (Figure 2) instead.
