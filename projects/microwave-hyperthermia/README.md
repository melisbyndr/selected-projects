# Microwave hyperthermia with eight antennas

How much focusing quality do we give up if a neural network predicts antenna settings instead of running a new optimization for every target?

For our senior design project at Istanbul Technical University, I developed a physics-informed neural operator (PINO), compared it with particle swarm optimization (PSO), and wrote the PINO sections of our team thesis. I also presented a [separate study of PSO variants](#asyu-2026) as first author at ASYU 2026.

## Thesis comparison

Across **5,869 simulated target locations**, PSO concentrated energy most effectively. Selecting among 50 trained PINO models reduced GPU evaluation time from **153 to 34 minutes** for the full sweep. Mean target-to-background ratio fell from 8.96 to 8.33. Training those models took about 29 GPU hours up front.

![Target-to-background ratio across the simulated phantom for 50-model PINO on the left and PSO on the right](thesis-pino-pso.png)

*Thesis Figure 4.7. Each point represents a possible target center in the same simulated tissue model. The shared color scale lets you compare how well the two methods focused energy at each location.*

### From a target location to 15 antenna settings

1. **Represent the target.** I varied the target position while keeping tissue properties and the simulated electromagnetic fields of the eight antennas fixed. A spatial map encoded the requested location alongside the field and tissue data.
2. **Predict the settings.** A Fourier neural operator encoded the spatial inputs. A fully connected network converted those features into eight amplitudes and seven relative phases.
3. **Train through the physics.** I combined the antenna fields using the predicted settings and computed the specific absorption rate (SAR), the power absorbed per unit mass. The training loss rewarded concentration in the target and penalized hotspots outside it.

I evaluated each candidate with two ratios. **TBR** divides mean SAR in the target by mean SAR in surrounding tissue. Higher is better. **HTQ** divides mean SAR in the highest-absorbing 1% of surrounding tissue by mean target SAR. Lower is better.

### What did the extra models buy?

I trained the same architecture with different random initializations. For each target, I scored the candidate settings and kept the one with the highest TBR, breaking ties with lower HTQ. The selected model could change from one location to the next.

| Method | Mean TBR ↑ | Lowest TBR ↑ | Mean HTQ ↓ | GPU time for full sweep |
| --- | ---: | ---: | ---: | ---: |
| 1 PINO model | 6.30 | 0.21 | 1.14 | 40 s |
| 10 PINO models | 8.00 | 5.43 | 0.83 | 397 s |
| 25 PINO models | 8.23 | 5.74 | 0.83 | — |
| 40 PINO models | 8.30 | 6.00 | 0.82 | — |
| 50 PINO models | 8.33 | 6.02 | 0.82 | 2,027 s |
| PSO | 8.96 | 6.19 | 0.79 | 9,176 s |

**The biggest change was at the weakest locations.** Moving from one model to ten raised the minimum TBR from 0.21 to 5.43. Those ten models captured 84% of the mean TBR improvement from one to fifty. Moving from ten to fifty added 0.33 to mean TBR and took about five times as long to evaluate.

For repeated sweeps on this phantom, I would start with ten models and inspect the lowest-scoring locations before spending more compute. For a single sweep from scratch, training all fifty models would take longer than running PSO directly.

*Source — Istanbul Technical University senior design thesis, June 2026, §3.4 and Tables 4.8–4.10. GPU times exclude training and are specific to the thesis setup (NVIDIA GeForce GTX 1650 Ti). Dashes indicate unreported timings. The sweep measures simulated energy absorption in one phantom. It does not establish performance in other anatomies or clinical outcomes.*

## ASYU 2026

[**First-author conference paper · IEEE Xplore**](https://doi.org/10.1109/ASYU71790.2026.11772328)

The thesis used PSO as a benchmark. In this study, we examined the optimizer itself. How do different rules for updating particle positions and velocities affect convergence and energy focusing when the array has four or eight antennas?

With guidance from my advisors and co-authors, I contributed to the comparative analysis and presented our findings at ASYU 2026. The PINO results above come from the team thesis.

Melis Bayındır, Cemanur Aydınalp, Gülşah Yıldız, and Muhammed İsmail Pençe. *Comparative Study of Particle Swarm Optimization Variants for Optimizing Antenna Feeding Parameters in Microwave Hyperthermia Treatment*. 2026 Innovations in Intelligent Systems and Applications Conference (ASYU), IEEE, pp. 1–6. [IEEE Xplore paper and DOI](https://doi.org/10.1109/ASYU71790.2026.11772328).
