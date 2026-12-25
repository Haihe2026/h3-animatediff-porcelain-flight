# One bird, two materials · 一只鸟，两种质感

These are original, untested directions for a separate reference-to-video workflow. Use [before.png](before.png) as a single reference. Keep [after.png](after.png) aside to judge the ending. The offline player contains no prompt box or inference engine.

The [adapter author](https://huggingface.co/kentskooking/MiniMax-H3-AnimateDiff-LoRAs) lists **admv2** as the trigger for the H3 Ref2VA variant. Use the appropriate upstream setup if you already have access. The shot timings are creative targets. No parameter values or reproduction guarantees are implied.

### A · Keep the camera still

> admv2 A morning kitchen in a single continuous shot. Hold the porcelain cup, the citrus and the window still. At first the little blue swallow is flat beneath a streak of reflected light. Its wing opens like a folding fan, lifting from the glaze one feather at a time. A handful of cobalt flecks follows the tail, leaving the painted branch intact. The bird turns over the tea and folds both wings as its feet touch the near rim. Hold for a breath. There is exactly one swallow in the scene.

### B · Follow the change of material

> admv2 Begin close enough to see the cobalt brush marks on the cup. Follow the gold ring around the bird’s eye as the wet-looking blue becomes iridescent feathers. Track the swallow past the handle, bank with it over the tea and settle on the empty space between the two painted flowers. Keep the rim circular in perspective and the handle attached. End with the swallow perched above its old place.

### 练习 A · 固定镜头

> admv2 清晨的厨房，一个连续镜头。固定瓷杯、橘子和窗户。蓝燕起初是瓷釉反光下的一幅画。翅膀像折扇打开，飞羽一根根离开杯身。几滴钴蓝跟着尾羽升起，留下完整的花枝。燕子在茶汤上方转身，双脚触到近侧杯沿时收起两翼。停留片刻。整个画面始终只有一只燕子。

### 练习 B · 跟随材质变化

> admv2 从瓷杯的钴蓝笔触开始，跟住燕子的金色眼圈。湿润的釉色渐渐变成有光泽的羽毛。跟着它掠过杯柄，在茶汤上空转弯，最后停在两朵青花之间空出来的位置。保持杯口透视稳定，杯柄始终与杯身相连。结尾让燕子停在原先图案的上方。

以上提示词用于另行配置的参考图生视频工作流，未做模型实测。用 [before.png](before.png) 作参考，保留 [after.png](after.png) 核对结尾。逐项检查花枝间有没有第二只鸟，转身时翼尖能否分清，落脚时爪子有没有穿过杯沿。
