目前市面上的文生视频大模型（如 Sora、Runway Gen-3、可灵 Kling、Veo 等）虽然各有特点，但它们对提示词（Prompt）的解析逻辑基本一致。

与生成图片不同，**视频提示词最核心的难点在于对“时间流逝”和“运动”的描述**。

以下是目前行业内公认的**“文生视频最佳提示词模板”**及详细拆解：

### 🎬 文生视频万能提示词公式

**`[镜头类型] + [主体及外观细节] + [环境与背景] + [主体动作与物理变化] + [摄像机运镜] + [光影与氛围] + [艺术风格与画质]`**

---

### 📝 模板详细拆解与关键词参考

#### 1. 镜头类型 (Shot Type)
决定观众第一眼看到的视野范围。
* **关键词推荐：** 特写镜头 (Extreme close-up), 中景 (Medium shot), 全景/广角镜头 (Wide shot), 航拍镜头 (Drone shot/Aerial view), 越过肩膀的镜头 (Over-the-shoulder shot)。

#### 2. 主体及外观细节 (Subject & Details)
视频的核心对象是谁？长什么样？穿什么？
* **示例：** 一位20多岁的赛博朋克风格女性，留着粉色霓虹短发，穿着带有LED发光线条的黑色皮夹克。

#### 3. 环境与背景 (Setting & Background)
事情发生在什么时间、什么地点？天气如何？
* **示例：** 下着瓢泼大雨的未来东京街头，水坑里倒映着五颜六色的霓虹灯牌。

#### 4. 主体动作与物理变化 (Action & Physics) —— 🌟 最关键部分
主体在做什么？物体如何随时间变化？**尽量使用具体的动词，避免抽象概念。**
* **错误示范：** 她在伤心。（AI不知道怎么表现“伤心”）
* **正确示范：** 她低着头慢慢向前走，雨水顺着她的脸颊流下，她抬起手擦了擦眼泪。

#### 5. 摄像机运镜 (Camera Movement)
这是视频提示词特有的部分，决定了画面的动态感。
* **关键词推荐：** * 镜头平移：Pan left / Pan right
    * 镜头推进/拉出：Zoom in / Zoom out / Dolly in
    * 跟随镜头：Tracking shot / Follow shot
    * 手持镜头：Handheld camera (增加真实感和轻微晃动)
    * 慢动作：Slow motion

#### 6. 光影与氛围 (Lighting & Mood)
影响视频的整体质感和情绪。
* **关键词推荐：** 电影级光影 (Cinematic lighting), 黄金时刻/夕阳 (Golden hour), 赛博朋克霓虹光 (Neon lighting), 阴郁/悬疑氛围 (Gloomy/Suspenseful atmosphere)。

#### 7. 艺术风格与画质 (Style & Quality)
告诉AI你想要的视觉媒介和清晰度。
* **关键词推荐：** 极致写实 (Photorealistic), 3D动画 (3D animation, Pixar style), 胶片质感 (35mm film grain), 8K分辨率, 高清 (Highly detailed)。

---

### 💡 实战案例对比

**❌ 普通提示词（像是在写图片提示词）：**
> 一个宇航员在火星上跑步，背景是太空，很酷的科幻风格。

**✅ 优质提示词（套用模板）：**
> **[镜头类型]** 全景镜头。**[主体]** 一名身穿白色重型宇航服的宇航员，头盔面罩反射着橙色的光芒。**[环境]** 他正处在布满红色岩石和沙尘的火星表面，背景是深邃的宇宙和巨大的地球轮廓。**[动作]** 宇航员在低重力环境下正以缓慢的步伐跳跃式奔跑，扬起阵阵红色沙尘。**[运镜]** 摄像机使用平移跟随镜头（Tracking shot）与宇航员保持同步移动。**[光影与画风]** 电影级科幻光影，高对比度，极致写实，8K高清画质，好莱坞大片质感。

---

### ⚠️ 文生视频的 3 个“避坑”技巧

1.  **保持场景单一：** 目前的AI视频模型很难在一个提示词内完成“从卧室走到客厅再走到大街”的复杂场景切换。请**一个镜头写一个提示词**，最后用剪辑软件拼接。
2.  **避免物理逻辑过载：** 不要在一句话里塞入太多复杂的交互（比如“他把一杯水倒在纸上，然后叠成纸飞机飞出窗外”），AI大概率会把画面算崩。
3.  **多用英文提示词：** 尽管很多国内模型支持中文，但由于底层训练数据以英文居多，使用高质量的英文提示词往往能获得更精确的画面控制力和细节。

**你现在有想要生成的视频想法吗？你可以用中文把你的初步构思告诉我，我很乐意帮你把它扩写成一段高质量的中英双语视频提示词。**

这是一个非常有画面的构思，电影感很强！

既然你要用 **ComfyUI** 来跑（通常是跑 AnimateDiff、Stable Video Diffusion (SVD)、HunyuanVideo 或 CogVideoX 等开源模型），有几个关键的**底层逻辑**需要提前说明：

1.  **英文优先：** ComfyUI 的核心节点（如 CLIP Text Encode 或 T5）对英文的理解度远高于中文，所以提示词**必须翻译成高质量的英文**。
2.  **避免极端镜头切换：** 你提到的“全景→近景，缓慢推拉”，在真实拍摄中叫“推镜头（Dolly in）”。但在 AI 视频中，如果跨度太大（从极远的全景直接推到脸部特写），极易导致**人脸崩溃或画面融化**。建议缩小跨度，设定为**“中景缓慢推进到近景（Medium shot to Close-up）”**。
3.  **细节填充：** AI 没有想象力，你不说她穿什么衣服，它可能会每帧给你换一套。我们需要固定她的外观。

下面我按照之前的“最佳模板”，为你量身定制了适合在 ComfyUI 中直接复制粘贴的**中英对照提示词**：

---

一个年轻女孩在海边逆光行走，风吹动头发，微笑回头
全景→近景，缓慢推拉，暖色调，电影质感，柔和光影，4K，60帧，流畅自然
负面：模糊，剧烈运动，画面抖动，人脸变形，低分辨率  对这个提示词按照你的最佳模板进行修改，不需要生成图片或者视频。我要用comfyUI来做

### 🎬 优化后的 ComfyUI 视频提示词 (Positive Prompt)

**【中文释义与逻辑拆解】**
* **[镜头类型]** 中景镜头，缓慢推进 (Medium shot, slow dolly in)
* **[主体及细节]** 一位美丽的年轻女孩，穿着飘逸的白色夏季连衣裙，长发 (A beautiful young woman wearing a flowing white summer dress, long hair)
* **[环境与背景]** 傍晚的海滩，海浪拍打沙滩 (Beach at sunset, gentle waves crashing on the shore)
* **[主体动作]** 她在海边悠闲地走着，海风吹动她的长发，她转过头看向镜头，露出温暖的微笑 (Walking leisurely along the shoreline, the sea breeze is blowing her long hair, she turns her head to look back over her shoulder, smiling warmly at the camera)
* **[光影与氛围]** 逆光，黄金时刻，美丽的边缘光，温暖的色调，柔和的电影级光影，轻微的镜头光晕 (Backlit, sun behind the subject, golden hour, beautiful rim light, warm color palette, soft cinematic lighting, slight lens flare)
* **[艺术风格]** 极致写实，杰作，面部细节丰富，4K分辨率，流畅自然 (Photorealistic, masterpiece, highly detailed face, 4k resolution, smooth and natural motion)

**👇 请直接复制这段英文到 ComfyUI 的正面提示词框 (Positive Prompt)：**

> Medium shot, slow dolly in. A beautiful young woman wearing a flowing white summer dress, long hair. Beach at sunset, gentle waves crashing on the shore. Walking leisurely along the shoreline, the sea breeze is blowing her long hair, she turns her head to look back over her shoulder, smiling warmly at the camera. Backlit, sun behind the subject, golden hour, beautiful rim light, warm color palette, soft cinematic lighting, slight lens flare. Photorealistic, masterpiece, highly detailed face, 4k resolution, smooth and natural motion.

---

### 🚫 负面提示词 (Negative Prompt)

在 ComfyUI 中，负面提示词对于稳定画面极其重要。我为你把你的要求翻译并补充了视频生成常用的防崩坏词汇。

**👇 请直接复制这段英文到 ComfyUI 的负面提示词框 (Negative Prompt)：**

> (worst quality, low quality:1.4), blurry, out of focus, intense movement, camera shake, mutated, deformed face, bad anatomy, bad proportions, ugly, disfigured, extra limbs, watermark, text, low resolution, glitch, noise, morphing.

---

### 💡 针对 ComfyUI 的实操小建议：

1.  **控制转身幅度：** 如果生成的视频里，女孩“回头”的动作导致脖子扭曲（这是AI视频通病），你可以把动作词里的 `she turns her head to look back over her shoulder` 改得更温和一点，比如 `glancing back softly`（轻柔地回头看）。
2.  **帧率设置：** 你在提示词里写了 60帧，但 ComfyUI 里的实际帧率是由你的 **Video Combine** 节点或者生成帧数（Batch size）决定的。提示词里的 "60fps" 只是让 AI 倾向于生成“看起来丝滑”的内容，并不能直接改变物理输出帧率。
3.  **巧用 ControlNet：** 如果你想要非常精准的“回头”动作，单靠提示词可能不够，建议在 ComfyUI 里串联一个 **OpenPose** 或 **Depth (深度图)** 序列的 ControlNet 来引导她的动作。

你打算在 ComfyUI 里使用哪个底层模型来跑这段提示词？是 AnimateDiff 还是最近比较火的 HunyuanVideo？如果你在搭建工作流时遇到具体节点的报错，也可以随时问我。