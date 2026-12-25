# Porcelain Flight

A swallow is missing from the china. Look for two little feet on the gold rim.

![A painted swallow lifts off a porcelain cup, turns in the steam and settles on its rim.](preview.gif)

[Watch the eight-second short](demo.mp4) · [Download the offline player](https://github.com/Haihe2026/h3-animatediff-porcelain-flight/archive/refs/heads/main.zip) · [中文说明](README.zh-CN.md)

### Catch the moment the paint lifts

1. Unzip the download and open **index.html** in a recent browser. Press **Play** to see the full shot.
2. Pick **Lift**, then switch **Keep bird painted** on and off. The camera, steam and branches stay at the same moment. Only the bird and the effects tied to its movement change.
3. Leave the box unchecked. Use **−1** and **+1** to inspect the turn near frame 93. Follow the gold eye ring, blue wing bars and forked tail through the change of direction.
4. Choose **Landing** and look for the empty branch. **Save PNG** exports whatever is on screen at 1600 × 900.

The player is a self-contained Canvas drawing. It works offline without an account, dependencies or an API key. We animated each flight feather around a moving wrist, changed the color of the glaze as the bird rose and drew the tabletop once to keep the background stable. The silent [MP4](demo.mp4) has 192 frames at 24 fps. Use it for timing. The GIF is a smaller preview.

### Make a matched pair

Pause at **Lift**. Save a PNG with the checkbox enabled and a second one with it disabled. Place the two images in [Teruns Before & After Studio](https://teruns.com/before-after-studio?utm_source=github&utm_medium=porcelain_flight&utm_campaign=before-after-studio&utm_content=before-after-studio), choose **Side by side** and fit each image before exporting. Inspect the painted flowers to see what stayed put. The web tool makes the still comparison. The offline file creates the moving shot.

For a quick story comparison, use [the opening](before.png) and [the landing](after.png). The camera moves between these two moments. For an extra pose, see [the turn](example.png).

[Try the reference briefs](prompts.md) · [Browse the motion collection](https://github.com/Haihe2026/awesome-ai-motion-examples)

### Why this shot

The [MiniMax H3 AnimateDiff V2 Ref2VA adapter](https://huggingface.co/kentskooking/MiniMax-H3-AnimateDiff-LoRAs/commit/b25e0e912b239cc10438ad2d887180ae54ab4453) prompted a practical question. Can a drawing change material and start moving while the object carrying it stays recognizable? A fixed cup, a painted branch and one bird make duplication and drift easy to spot.

This film was drawn in JavaScript. No model was run. The repository contains no model weights, generated samples from the author or inference service. The [author’s model card](https://huggingface.co/kentskooking/MiniMax-H3-AnimateDiff-LoRAs) pairs the Ref2VA adapter with H3 Ref2VA and describes its tuning as experimental. Follow the upstream terms for any separate model work. The [MIT license](LICENSE) covers our original scene, player, film, stills and text.
