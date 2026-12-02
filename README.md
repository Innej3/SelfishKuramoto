# Selfish-Kuramoto
A small simulation project exploring what happens when oscillators in a Kuramoto network are allowed to choose their own coupling strength using reinforcement learning (REINFORCE).

FILES:
- Kuramoto1.py - this is where all the analysis is done
- Kuramoto2.py - generating the GIF

## Model
$$\dot\theta_i = \omega_i + \frac{K_i}{k_i}\sum_j A_{ij}\sin(\theta_j-\theta_i)$$

- NETWORK: 400 oscillators arranges in a Watts-Strogatz small-world graph (k=10, p=0.1)
- Each oscillator i learns its own preferred coupling strength $\mu_i$
- Oscillators get rewarded for staying aligned with their local neighbors, but paying attention costs energy( $c\cdot K_i$).


## Results
 

<img width="1087" height="838" alt="image" src="https://github.com/user-attachments/assets/8e0f2415-1b9f-4486-9583-a005f1652b01" />

**Panel a:** <br>
Solid grey line is the baseline where all the agents share a uniform K, showing sharp
synchronization transition around k = 3.
At low cost: the learned points sit above and to the left of gray line achieving high
synchroniztion with lowe average coupling than the uniform baseline.

**Panel b:** <br>
Compares three curves with circular markers: a grey social planner curve(uniform K) an
organe curve('selfish, start strong) and a blue curve("selfish, stat weak)
By start strong we mean having high $\mu$, so pays more attention to neighbors

At c=0.02 and c=0.05 the strong-start selfish agents slightly overperforms the uniform
planner whereas weak-start agents fall into a lower-welfare coordination trap at c=0.05

**Panel c:** <br>
tracks global synchronization r over learning parameters. At c=0.05 the system is bistable-the solid orange line maintains high sync around r=0.8 while the solid blue line remains incogerent near r=0.1-0.3.

**Panel d:** <br>
Compares the synced equilibrium from a strong start(orange dots) against the incoherent
equilirium from a weak start.

Runs ending synchronized (r > 0.5), out of 6:
 
| cost c | weak start | strong start |
|---|---|---|
| 0.02 | 5/6 | 6/6 |
| **0.05** | **0/6** | **4/6** |
| 0.10 | 0/6 | 0/6 |
| 0.20 | 0/6 | 0/6 |
 
1. **Bistability at intermediate cost.** At c = 0.05 the starting state decides whether the network synchronizes. Cheaper, it always syncs; costlier, it never does.
2. **A coordination trap.** Weak-start agents at c = 0.05 keep paying for coupling (K ≈ 1.9) but never synchronize (r ≈ 0.18), because coupling only pays off when neighbours couple too.
3. **Free riders.** When synchronized, oscillators near the mean frequency stop coupling (K ≈ 0), while fast and slow outliers pay a lot to stay locked, giving a V shape in K against ω.
4. **Cost of selfishness.** Selfish agents divide coupling efficiently but choose too little of it. They match the best uniform coupling when coupling is cheap and fall further behind as cost rises: at c = 0.2 they earn nothing, where uniform coupling still earns a positive payoff.




## SAMPLE-ANIMATION
when c=0.02, we observe that with time, the nodes form an arc, while some nodes dont (they dont get coupled), so 
they do their own thing. The arc nodes become full coupled i.e they all have the same phase $\theta$


<img src="selfish_kuramot.gif" alt="Demo GIF" width="600" />

- Related: Yin, Mehta, Meyn & Shanbhag, "Synchronization of coupled oscillators is a game", *IEEE TAC* (2012).
- Limitations: 6 seeds, one network type, and a uniform (not fully optimal) benchmark.
