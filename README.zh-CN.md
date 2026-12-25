# 瓷上飞燕

杯身少了一只燕子。看看金边上，是谁留下了两只小脚？

![瓷杯上的蓝燕从花枝旁起飞，在茶雾中转身，停在杯沿。](preview.gif)

[看八秒短片](demo.mp4) · [下载离线播放器](https://github.com/Haihe2026/h3-animatediff-porcelain-flight/archive/refs/heads/main.zip) · [English](README.md)

### 画里的燕子什么时候离开了瓷杯？

1. 解压后用新版浏览器打开 **index.html**，点 **Play** 看完整镜头。
2. 点 **Lift** 暂停在离杯的瞬间。勾选再取消 **Keep bird painted**。镜头、茶雾和花枝都停在同一时刻，只有燕子及其运动带来的细节发生变化。
3. 保持未勾选，拖到第 93 帧附近，按 **−1** 和 **+1** 逐帧查看。转身时留意金色眼圈、蓝色翼斑和分叉的尾羽。
4. 点 **Landing** 找到空下来的花枝。**Save PNG** 将当前画面保存为 1600 × 900 的图片。

播放器用 Canvas 绘制，无需联网、登录、安装依赖或提供密钥。飞羽围绕腕部逐根展开，蓝釉的色泽随燕子离开杯身而改变。桌面只绘制一次，让布纹和瓷器保持稳定。[无声 MP4](demo.mp4) 每秒 24 帧，共 192 帧。请用原片观察节奏，GIF 仅为缩小预览。

### 做一组同机位对照图

点 **Lift**，勾选和取消勾选各保存一张 PNG。在 [Teruns 双图工作室](https://teruns.com/before-after-studio?utm_source=github&utm_medium=porcelain_flight&utm_campaign=before-after-studio&utm_content=before-after-studio) 放入两图，选择 **Side by side**，调至完整显示后导出。对照花枝与杯边的位置，看看哪些细节保持不动。网页工具负责静帧排版，动画由离线播放器绘制。

也可直接用[开场](before.png)和[落脚](after.png)比较故事前后，这两帧之间有运镜。另附[转向过程](example.png)。

[参考图与提示词练习](prompts.md) · [继续试做其他动态作品](https://github.com/Haihe2026/awesome-ai-motion-examples)

### 创作背景

[MiniMax H3 AnimateDiff V2 的 Ref2VA 适配权重](https://huggingface.co/kentskooking/MiniMax-H3-AnimateDiff-LoRAs/commit/b25e0e912b239cc10438ad2d887180ae54ab4453)让我们想到一个问题。图案改变材质、离开器物后，原来的器物还能不能认出来？用一只杯子、一根花枝和一只鸟，就能看出有没有留下重复的图案，或者让杯身也发生变形。

影片由 Teruns 使用 JavaScript 原创绘制，未运行模型，也未包含第三方模型权重、作者样片或推理服务。[作者的模型卡](https://huggingface.co/kentskooking/MiniMax-H3-AnimateDiff-LoRAs)说明此适配版搭配 H3 Ref2VA 使用，具体参数仍在测试。单独使用模型时请遵循上游条款。这里的原创场景、播放器、短片、剧照和文档采用 [MIT 许可](LICENSE)。
