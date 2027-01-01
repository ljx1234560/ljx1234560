![李家祥 · Jiaxiang Li · 北京邮电大学 · 三维视觉、视频生成与立体显示](./assets/navigation.svg)

我是北京邮电大学未来学院 2024 级本科生，就读于计算机科学与技术专业（元班）。我的研究兴趣是**三维视觉、视频生成与立体显示**。

## 近期研究

当人转动头部、改变视角时，怎样让画面依然有自然、连贯的立体感？我从视频生成和显示两个角度研究这个问题。

- **全景视频的双目立体生成**　作为项目第一负责人，我主要承担数据采集、模型搭建和实验设计。项目获北京邮电大学「未来学者计划」资助。
- **折叠屏裸眼 3D**　我搭建了实时交互原型，并设计观看实验，研究屏幕形态如何影响人的深度感知。

## 星轨 StarTrack · 室内 AR 导航

**图书馆里，几排书架看起来几乎一样，手机怎么知道你在哪条过道？**

我负责**搭建[定位后端](https://github.com/ljx1234560/StarTrack-ARIndoorNav/blob/main/backend_server/full_backend_pipeline.py#L164-L214)、采集 Wi-Fi 指纹**，并参与改进视觉融合模型。我们先用 Wi-Fi 指纹圈定大致区域，再用 HLoc 匹配参考图像，估计手机的位置和朝向，最后在实景中画出指路的 AR 箭头。

- 限定检索区域后，候选图像从约 **9,600 张**减少到约 **110 张**，Top-10 召回率从 **82.5%** 提高到 **96.7%**。
- 在 820 张有真值位姿的图像上，视觉定位的平均平移误差为 **0.389 米**。

**国家级大创项目**已结题。团队作品获 2026 年中国高校计算机大赛网络技术挑战赛**华北赛区省级二等奖**。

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
