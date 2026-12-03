# Selfish-Kuramoto
A small simulation project exploring what happens when oscillators in a Kuramoto network are allowed to choose their own coupling strength using reinforcement learning (REINFORCE).

FILES:
- Kuramoto1 - this is where all the analysis is done
- Kuramoto2 - generating the GIF

## Model
$$\dot\theta_i = \omega_i + \frac{K_i}{k_i}\sum_j A_{ij}\sin(\theta_j-\theta_i)$$

- NETWORK: 400 oscillators arranges in a Watts-Strogatz small-world graph (k=10, p=0.1)
- Each oscillator i learns its own preferred coupling strength $\mu_i$
- Oscillators get rewarded for staying aligned with their local neighbors, but paying attention costs energy( $c\cdot K_i$).


## Results
 

<img width="1087" height="838" alt="image" src="https://github.com/user-attachments/assets/8e0f2415-1b9f-4486-9583-a005f1652b01" />

**Panel a:** <br>
The grey line is the uniform-K baseline (everyone shares one K), with a sharp synchronization transition around K ≈ 3. At low cost (c = 0.02), the learned points sit above and to the left of the grey line: higher synchronization at lower average coupling than the uniform baseline, because the learned couplings are spread unevenly to the oscillators that need them.
 
**Panel b:** <br>
Mean payoff against cost for the best uniform K (grey), selfish agents starting strong ($\mu_0 = 5$, orange) and selfish agents starting weak ($\mu_0 = 1$, blue). Median over seeds, band = min–max.
 
| cost c | best uniform K | selfish, strong start | selfish, weak start |
|---|---|---|---|
| 0.02 | ≈ 0.85 | 0.854 | 0.684 |
| 0.05 | ≈ 0.70 | 0.669 | 0.373 |
| 0.10 | ≈ 0.51 | 0.263 | 0.110 |
| 0.20 | ≈ 0.17 | 0.005 | 0.003 |
 
*(Uniform values read from the figure.)* Strong-start selfish agents match the uniform benchmark at c = 0.02 (within the seed band), fall slightly short at c = 0.05, and fall well behind at higher cost. Weak-start agents fall into a lower-welfare coordination trap at c = 0.05.
 
**Panel c:** <br>
Global synchronization r over generations (seed 0). At c = 0.05 the two starts end in different states: the strong start holds r ≈ 0.8 (with a brief dip to 0.6 near generation 500), while the weak start stays incoherent at r ≈ 0.1–0.3. At c = 0.1 even the strong start unravels within about 80 generations.
 
**Panel d:** <br>
Chosen coupling against natural frequency at c = 0.05 (seed 0). The strong start (orange) settles into a clean V: oscillators near the mean frequency choose K ≈ 0, and fast and slow ones pay more. The weak start (blue) is a scattered cloud: many oscillators have given up (K = 0), and many pay for coupling without ever locking.
 
**The V matches the best response.** A locked oscillator in a local field of strength $r_i$ trails the cluster by a phase lag $\phi_i$ with $\sin\phi_i = \omega_i/(K_i r_i)$, so its alignment is $a_i = \sqrt{r_i^2 - \omega_i^2/K_i^2}$. Maximizing $a_i - cK_i$ gives
 
$$\frac{\omega_i^2/K_i^3}{\sqrt{r_i^2 - \omega_i^2/K_i^2}} = c$$
 
For c = 0.05 and r = 0.8:
 
| ω | 0.5 | 1 | 1.5 | 2 | 2.5 |
|---|---|---|---|---|---|
| optimal K | 1.88 | 3.02 | 3.99 | 4.88 | 5.71 |
 
These match the orange points in panel d. The learners converge to the analytic best response, and the V is curved (roughly $K^* \propto |\omega|^{2/3}$) with a sharp point at ω = 0.
 
Runs ending synchronized (r > 0.5), out of 6:
 
| cost c | weak start | strong start |
|---|---|---|
| 0.02 | 5/6 | 6/6 |
| **0.05** | **0/6** | **4/6** |
| 0.10 | 0/6 | 0/6 |
| 0.20 | 0/6 | 0/6 |
 
1. **Starting state matters at intermediate cost.** At c = 0.05 the starting coupling decides whether the network synchronizes (0/6 against 4/6, two-sided Fisher exact p ≈ 0.06). Cheaper, it almost always syncs; costlier, it never does.
2. **A coordination trap.** Coupling only pays off when your neighbours are already coherent, so each agent's best coupling rises with its neighbours' (strategic complementarity). Weak-start agents at c = 0.05 keep paying for coupling (K ≈ 1.9) but never synchronize (r ≈ 0.18), because no single agent can create a coherent cluster alone.
3. **Who pays.** When synchronized, oscillators near the mean frequency barely need coupling to stay locked and choose K ≈ 0, while fast and slow outliers pay a lot. The resulting V follows the best-response curve above.
4. **Cost of selfishness.** An oscillator's coupling also raises its neighbours' alignment with it, a benefit it does not count. Selfish agents therefore spread coupling efficiently but choose too little of it overall. They match the best uniform coupling when coupling is cheap and fall further behind as cost rises: at c = 0.2 they earn nothing, where uniform coupling still earns a positive payoff.




## SAMPLE-ANIMATION
when c=0.02, we observe that with time, the nodes form an arc, while some nodes dont (they dont get coupled), so 
they do their own thing. The arc nodes become full coupled i.e they all have the same phase $\theta$


<img src="selfish_kuramot.gif" alt="Demo GIF" width="600" />

- Related: Yin, Mehta, Meyn & Shanbhag, "Synchronization of coupled oscillators is a game", *IEEE TAC* (2012).
- Limitations: 6 seeds, one network type, and a uniform (not fully optimal) benchmark.
