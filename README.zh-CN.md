**[English](README.md) · [中文](README.zh-CN.md)**

# Infrared-Attack

**视频：** [中文讲解 4K](docs/media/infrared-zh.mp4) · [English narration 4K](docs/media/infrared-en.mp4)

**Physically Real-time Infrared Attack against Optical Flow Estimation Networks** 的演示录像与 4K 讲解。

用一束调制过的红外光对准摄像头。由于光流估计器会把这种闪烁当成运动，几十瓦的红外光就足以实时破坏光流场，
既不需要改网络，也不需要碰视频管线。下面几段录像对比了受到攻击与未受攻击时的估计结果。

## 内容

```
demo/               物理装置上的实录
  without_attack.mp4
  best_attack_performance.mp4
  demo.mp4
docs/media/         两支 4K 讲解视频
```

代码将随论文一并发布。
