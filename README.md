# Detecting partial discharge in power transformers

**Honours thesis · University of Wollongong · May 2026**  
MATLAB · Simulink · Signal processing · Sensor fusion

Can two sensing methods give a steadier indication of electrical discharge activity when one signal is noisy? I built three Simulink models to compare optical, ultrasonic and hybrid detection in a simulated **33 kV transformer**.

## Experiment

I used the same simulated 20 pC discharge source for all three configurations. I first compared the responses under clean conditions, then introduced noise into the sensing paths.

```mermaid
flowchart TD
  A[Simulated discharge source] --> B[Optical fibre model]
  A --> C[Ultrasonic model]
  B --> D[Filter and extract optical envelope]
  C --> E[Filter and extract acoustic envelope]
  D --> F[Weighted sum]
  E --> F
  F --> G[Low-pass smoothing]
  G --> H[Threshold decision]
```

## What the signals showed

All three models detected the simulated discharge under clean conditions. Adding noise revealed a difference between seeing individual bursts and detecting sustained activity.

| Output | Observation |
| --- | --- |
| Optical | The pulses remained distinct with the modelled optical noise. This was the cleaner individual channel. |
| Ultrasonic | Filtering suppressed vibration at 100, 200 and 300 Hz. Broadband noise still affected the envelope. |
| Hybrid | Combining the two envelopes, smoothing the result and applying a threshold produced a steady indication of activity over the 0.1 s observation window. |

## Interpreting the result

The smoother had a 5 ms time constant. At a 1 kHz pulse repetition rate, pulses arrive 1 ms apart. The output therefore combined several events into a sustained indication. That is useful for flagging ongoing activity, but it loses the timing of individual pulses.

A steady output alone cannot establish accuracy. I would next test intervals with no discharge, vary the noise level and measure missed detections and false alarms against known event times.

This case study describes simulation results. Physical transformer testing remains future work.
