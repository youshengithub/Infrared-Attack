# Infrared-Attack

**[English](README.md) · [中文](README.zh-CN.md)**

Demo recordings and the 4K explainer for **Physically Real-time Infrared Attack against Optical Flow Estimation Networks**.

A modulated infrared light source is aimed at a camera. Because the optical flow estimator treats the induced
flicker as motion, a few dozen watts of IR light are enough to corrupt the flow field in real time, without
touching the network or the video pipeline. The recordings below contrast the estimated flow with and without
the attack.

**Video:** [中文讲解 4K](docs/media/infrared-zh.mp4) · [English narration 4K](docs/media/infrared-en.mp4)

## Contents

```
demo/               recordings from the physical setup
  without_attack.mp4
  best_attack_performance.mp4
  demo.mp4
docs/media/         the two 4K explainers
```

Code will be released with the paper.
