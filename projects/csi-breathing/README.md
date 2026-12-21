# Contactless Respiration Sensing with Wi-Fi CSI

I built an experimental respiration-sensing pipeline with two ESP32-S3 boards. It estimates breathing rate from Wi-Fi channel state information and uses two logistic classifiers to detect respiration and distinguish regular and irregular patterns.

I configured the hardware, collected labeled recordings, implemented the preprocessing and live monitor, and compared how the evaluation protocol affected classifier scores.

## Recorded evaluation

Randomly splitting overlapping windows inflated classifier scores. I held out entire recordings and selected features inside each training fold. The experiment used 23 recordings from one participant in one room, with instructed pace as the rate reference.

![Macro-F1 under random-window splits and held-out-recording evaluation](figures/leakage.png)

| Task | Result |
| --- | ---: |
| Rate estimation, paced recordings | 0.72 breaths/min mean absolute error |
| Respiration detection | 0.633 macro-F1 |
| Regular vs. irregular, conditional on breathing | 0.635 macro-F1 |
| End-to-end three-way classification | 0.49 macro-F1 |

[Recorded metrics (JSON)](results/metrics.json) · [Evaluation protocol and scope](https://github.com/melisbyndr/CSI-Breathing-Datasets/blob/main/docs/evaluation-notes.md)

## Synthetic replay

The 44-second replay uses 64 synthetic subcarriers and a target rate of 12 breaths/min. The last three windows return 12.0 breaths/min. The classifier labels the later windows irregular even though the underlying synthetic signal has a constant rate.

![Recorded output from the synthetic CSI replay](figures/replay-output.png)

[Replay instructions and Python implementation](https://github.com/melisbyndr/CSI-Breathing-Datasets#run-the-replay-demo) · [Sample format and provenance](data/README.md)
