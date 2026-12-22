# Contactless breathing detection with Wi-Fi CSI

[Python implementation](https://github.com/melisbyndr/CSI-Breathing-Datasets) · [Research brief (PDF)](https://github.com/melisbyndr/CSI-Breathing-Datasets/blob/main/docs/csi-research-brief.pdf) · [Run the demo](https://github.com/melisbyndr/CSI-Breathing-Datasets#run-the-replay-demo) · [Tests](https://github.com/melisbyndr/CSI-Breathing-Datasets/blob/main/tests/test_pipeline.py)

I built a contactless breathing monitor with two ESP32-S3 boards at Istanbul Technical University. The hardest part was deciding whether a periodic Wi-Fi signal came from breathing at all. In two five-minute recordings of an empty room, the detector flagged **1 of 57 windows** in one recording and **56 of 57** in the other.

![False alarms across three empty-room recordings, ranging from 2% to 98% of windows](figures/empty-room.png)

Each bar comes from a separate test fold. Consecutive windows share samples, so a sustained error can produce many false alarms. The [recording-level results](https://github.com/melisbyndr/CSI-Breathing-Datasets/blob/main/results/per_recording_accuracy.csv) show how often this happened. They cannot tell us what caused it.

## From Wi-Fi packets to a breathing estimate

I configured the transmitter and receiver, collected 23 labeled recordings, built the live monitor and trained two logistic regression classifiers. The experiment covered one participant in one room, including paced and irregular breathing, body movement and empty-room controls.

| Step | What the system does |
| --- | --- |
| [Capture](https://github.com/melisbyndr/CSI-Breathing-Datasets/blob/main/src/csi_resp/realtime.py) | The receiver reports channel state information (CSI) for each packet. I convert the complex values into amplitude traces across 192 Wi-Fi subcarriers. |
| [Signal processing](https://github.com/melisbyndr/CSI-Breathing-Datasets/blob/main/src/csi_resp/features.py) | Rank the subcarriers in each window, average the top ten, remove the mean and filter the signal to 0.1–0.5 Hz (6–30 breaths/min). |
| [Rate estimation](https://github.com/melisbyndr/CSI-Breathing-Datasets/blob/main/src/csi_resp/features.py) | Find the dominant frequency in the breathing band and convert it to breaths per minute. |
| [Classification](https://github.com/melisbyndr/CSI-Breathing-Datasets/blob/main/src/csi_resp/modeling.py) | Use time, frequency and multichannel features to detect breathing. If detected, a second classifier labels the pattern regular or irregular. |

## Recorded evaluation

### How much did overlapping windows inflate the score?

I split the recordings into 674 overlapping 15-second windows. A random split let the model see parts of the same signal during training and testing. With the same full feature set, respiration detection fell from **0.832 to 0.633 macro-F1** when I held out one complete recording at a time.

![Random-window and held-out-recording macro-F1 for the two classification stages](figures/leakage.png)

For the final evaluation I repeated feature selection inside each training fold. The first stage still scored 0.633, with a wide 95% confidence interval of 0.429–0.773 when resampling recordings.

| Decision | Macro-F1 |
| --- | ---: |
| Breathing vs. motion or empty room | 0.633 |
| Regular vs. irregular on known breathing windows | 0.635 |
| Full pipeline choosing among no breathing, regular and irregular | 0.492 |

The last row includes errors from both stages. Holding out recordings tests variation between sessions in this setup. Performance with a new person or room remains unknown.

[Evaluation code](https://github.com/melisbyndr/CSI-Breathing-Datasets/blob/main/src/csi_resp/evaluate.py) · [Protocol notes](https://github.com/melisbyndr/CSI-Breathing-Datasets/blob/main/docs/evaluation-notes.md) · [Metrics and confidence intervals](results/metrics.json)

### How long should the monitor listen?

Across seven paced recordings, increasing the window from 15 to 30 seconds reduced mean absolute error from **2.57 to 0.72 breaths/min**. Doubling it again to 60 seconds brought the error down to 0.57. For this experiment, 30 seconds captured most of the improvement.

![Breathing-rate errors by instructed pace for 15, 30 and 60 second windows](figures/bpm_error.png)

The 30-second result covers 126 overlapping windows. I compared estimates with the instructed pace (8–20 breaths/min). There was no synchronized reference sensor to measure the participant’s actual rate.

## Synthetic replay

[Install the Python package](https://github.com/melisbyndr/CSI-Breathing-Datasets#run-the-replay-demo), then run the following command without either ESP32 board.

```bash
python -m csi_resp replay
```

The [44-second sample](data/README.md) simulates a steady 12 breaths/min across 64 subcarriers. The final three estimates match that rate, yet the classifier reports **irregular**. The frequency estimate and pattern classifier answer different questions. This demo exercises both on synthetic input. Reproducing the recorded scores requires the original recordings.

![Replay output with a 12.0 breaths/min estimate and an irregular label](figures/replay-output.png)

## Next experiment

I would compare the strength and persistence of spectral peaks in the three empty-room recordings against paced breathing. I would then test whether rejecting weak peaks reduces false alarms without losing slow breathing, choosing the threshold only on training recordings.
