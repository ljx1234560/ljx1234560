![Jiangxia Li · 北京邮电大学 · 视觉定位与三维视觉](./assets/navigation.svg)

我在北京邮电大学学习，关注**视觉定位与三维视觉**。我喜欢从日常场景里找研究问题。

## StarTrack · 室内 AR 导航

**图书馆里，几排书架看起来几乎一样，手机怎么知道你在哪条过道？**

我和队友用 Wi-Fi 指纹圈定大致区域，再用 HLoc 匹配该区域的参考图像，估计手机的位置和朝向。输入目的地后，手机就能在实景中画出指路的 AR 箭头。

- 限定检索区域后，候选图像从约 **9,600 张**减少到约 **110 张**，Top-10 召回率从 **82.5%** 提高到 **96.7%**。
- 在 820 张有真值位姿的图像上，视觉定位的平均平移误差为 **0.389 米**。
- 团队项目入选**国家级大学生创新创业训练计划**，获 2026 年中国高校计算机大赛网络技术挑战赛**华北赛区省级二等奖**。

[▶ 77 秒实机演示](https://github.com/ljx1234560/StarTrack-ARIndoorNav/blob/main/demo/StarTrack-navigation-demo.mp4)　·　[系统架构](https://github.com/ljx1234560/StarTrack-ARIndoorNav/blob/main/ARCHITECTURE.md)　·　[代码与实验结果](https://github.com/ljx1234560/StarTrack-ARIndoorNav#核心实验结果)

## 代码与实验

### [NeRF](https://github.com/ljx1234560/nerf-pytorch/commit/0b11f0d49cc2ddb50a0771a55e9041a205b08b45) · 从 PyTorch 到 Jittor

我把 [nerf-pytorch](https://github.com/yenchenlin/nerf-pytorch) 的部分模块移植到 Jittor。顺着一条相机射线，可以从[位置编码与采样](https://github.com/ljx1234560/nerf-pytorch/blob/master/j_run_nerf_helpers.py)一路读到[体渲染](https://github.com/ljx1234560/nerf-pytorch/blob/master/j_run_nerf1.py)，看模型怎样算出新视角下一个像素的颜色。

### [VelaPet](https://github.com/ljx1234560/huangshan-ulp-device) · 手腕上的电子宠物

我参与了手表端语音播放和[低功耗蓝牙通信](https://github.com/ljx1234560/huangshan-ulp-device/commit/f7616a47e04e9eeefd71c6388c9734eeb295a2fa)的联调，让网页可以在语音交互时读取手表的运动数据和电池电压。

<details>
<summary>为什么要给一句问候补上 1,188 字节的静音？</summary>

「你好呀，伏伏在这儿！」这段录音有 56,412 字节，手表的播放接口每次读取 1,600 字节。读完 35 块后，还剩 412 字节，接口会跳过这段不足一块的音频。

在发送端补上 1,188 字节的静音，最后一块就能完整播放，原始录音也不用改。[查看实机测试记录](https://github.com/ljx1234560/huangshan-ulp-device/blob/main/docs/watch-voice-trial-2026-12-22.md)

</details>
