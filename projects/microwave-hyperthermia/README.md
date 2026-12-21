# Microwave Hyperthermia Optimization

I worked on antenna tuning for focused electromagnetic energy in simulation. My work combined two studies at Istanbul Technical University.

## Thesis comparison

For our senior design team project, I developed the physics-informed neural operator (PINO), evaluated its antenna predictions against particle swarm optimization (PSO), and wrote the PINO thesis sections. The thesis comparison covered 5,869 simulated target locations.

![Shared-scale target-to-background ratio maps for PINO and PSO over 5,869 simulated locations](thesis-pino-pso.png)

*Thesis Figure 4.7. Both maps show the target-to-background ratio for the same simulated phantom.*

| Method | Mean target-to-background ratio ↑ | Mean hotspot-to-target quotient ↓ |
| --- | ---: | ---: |
| Single PINO model | 6.30 | 1.14 |
| 50-model PINO strategy | 8.33 | 0.82 |
| PSO | 8.96 | 0.79 |

The 50-model strategy improved both summary metrics over a single PINO model. PSO performed best on both metrics in this simulation.

## ASYU 2026

With the guidance and support of my advisors and co-authors, I contributed to the comparative analysis of PSO variants under four- and eight-antenna configurations and presented the study as first author. We evaluated how swarm update rules affected convergence and energy focusing in simulation.

Melis Bayındır, Cemanur Aydınalp, Gülşah Yıldız, and Muhammed İsmail Pençe. *Comparative Study of Particle Swarm Optimization Variants for Optimizing Antenna Feeding Parameters in Microwave Hyperthermia Treatment*. 2026 Innovations in Intelligent Systems and Applications Conference (ASYU), IEEE, pp. 1–6. [IEEE Xplore paper and DOI](https://doi.org/10.1109/ASYU71790.2026.11772328).
