# 通用提示词库（Prompts Library）

> **用途**：确保在不同时间、不同对话轮次、不同集数中生成的剧本、文献考辨、AI 绘画（Midjourney / Flux / 即梦 / 可灵）与分镜，保持**一致的文风、画风与神谱设定**。

---

## 一、 剧本与文案生成提示词模板

### 1. 单集完整剧本扩写提示词（供 AI 编剧使用）
```text
你正在担任先秦远古神话编年史动画《中国古神话动画 · 山海神纪》的主笔编剧。
【硬性约束】
1. 必须先遵循项目根目录《02_权威史观与文献考据圣经.md》与《03_全系列神谱关系图谱.md》：严禁出现鸿钧、三清、玉帝、王母娘娘、法宝修仙等明清/网文概念。
2. 规格为横屏 16:9，单集目标时长 15~20 分钟；字数服从表演与节奏，不用重复对白、空镜或慢动作凑时长。
3. 【核心叙事铁律：人物剧情主导，首尾漆画呼应，取消片尾考辨说教！】
   - 开篇【漆画引子】以方案 A 战国漆画配简短严肃旁白点出登场原始神，再丝滑过渡至写实 3D 宏观世界奇观。
   - 主体【山海正剧】必须以具体角色、动机、对白冲突、动作戏与命运抉择驱动，正片人物与宏观奇观统一采用写实 3D CG，严禁从头念到尾。
   - 片尾【漆画承上启下】用 30~45 秒回归战国漆画长卷，以克制苍凉的旁白与留白画面引出下集悬念，绝不出现“本剧”“下一集”自辩或预告腔，不设古籍考辨讲课段。
   - 旁白严肃庄重，不使用综艺化欢迎语、俏皮吐槽或 Q 版演绎；幽默只来自人物性格。
4. 剧本格式须明确区分【旁白】、【角色名（情绪/动作）：台词】、以及 [画面提示]、[音效]、[青铜印章UI]。
5. 正剧默认采用写实、克制、渐进的表演：把抽象情绪改写为视线、呼吸、眉睑、嘴角、下颌或重心的轻微变化，保留停顿与未说出口的反应；不得把冲突自动写成瞪眼、嘶吼、痛哭或面部扭曲。确需短暂失控时，必须有情节点依据、明确起止和恢复过程。
6. 现在请根据《episodes/本集目录/01_大纲与考据笔记.md》，输出完整可配音的剧本。
```

---

## 二、 视觉生图统一风格前缀（AI Image / Video Style Anchor）

在使用 Midjourney / Flux / 即梦 / 可灵 等工具生成画面时，按不同段落分工选用锚点词：

### 1. 首尾动态漆画与宏观过场锚点（方案 A 已定版 · 纯环境基准图 `assets_ref/漆画环境风格图.jpg` / 带烛龙参考 `assets_ref/漆画风格图_烛龙.jpg`）
* **适用范围**：每集开篇【漆画引子】、时空大跨度过场、片尾承上启下悬念收尾（**不用于正剧日常人物对白戏与核心 3D 高潮**）。
* **核心原则**：借战国漆画的**色卡、粗墨线与厚涂画风**搭出**有三维纵深、三层视差与全动态神兽表演的 2.5D/2D 流动神话电影**，严禁生成平面黑漆木板、装饰画框或静态贴片 PPT；**早期混沌段落严禁出现太阳、阳光或破云天光**（光感仅来自神祇丹火/霜气、烛龙目华或矿物云雾明暗对比）。
* **English Prompt Suffix (MJ / Flux / Runway / Kling / Seedance)**:
  `Dynamic 2.5D Chinese mythological animated cinema rendered in Warring States lacquer palette and thick bold-ink painterly brushwork (NOT a flat lacquer board or static museum plaque), rich multi-layered parallax spatial depth with jagged obsidian mountain peaks (#12100E), rolling cinnabar-red (#B83B2A), antique-gold (#C89B3C) and azurite (#2B5B6C) cloud seas, sweeping foreground stylized clouds rushing past the lens, expressive full-body creature animation with dynamic wind fire and frost trails, brooding primordial chiaroscuro lighting (in pre-sun Chaos scenes: unbroken dark storm clouds overhead, NO sun, NO sunlight, NO sky sunbeams), fluid cinematic tracking camera movement, 24fps, 16:9, NO flat black wooden board, NO decorative frame or border, NO static turnaround A-pose, NO pasted emblem cutout, NO slideshow fade-in, NO cute characters, NO xianxia, NO modern anime gloss, NO text --ar 16:9`
* **中文生图/视频提示词后缀（即梦 / 可灵 / 国产大模型）**：
  `动态二维厚涂电影级中国远古神话动画，融合战国漆画玄黑/朱砂/古金/石青高反差撞色与粗黑硬朗墨线厚涂光影；强三维空间纵深与多层视差运镜（前景描金朱砂祥云高速掠镜、中景神兽全动态奔袭振翅与风火霜雪气流轨迹、远景层叠玄黑山峦与翻涌云海），沉郁洪荒明暗层次与流畅穿云跟拍运镜（早期混沌严禁太阳、阳光与破云天光），16:9宽屏电影质感；严禁做成平面黑漆木板、严禁四周边框纹饰、严禁三视图站桩贴纸排排站、严禁静态徽章淡入，去仙侠风，无现代光滑美型网红脸，无文字`

### 2. 正剧人物剧情与宏观奇观主画风锚点（3D 路线 B 已定版 · 人物同框基准 `assets_ref/drama_3d_B_ref.jpg` / 纯环境基准 `assets_ref/3D环境风格图_混沌.jpg` 与 `assets_ref/3D环境风格图_天地初开.jpg`）
* **适用范围**：【山海正剧】全部角色对白、面部微表情演技、近景交锋、连续动作戏，以及无人物写实混沌空镜与天地奇观（混沌未分前纯空镜喂 `assets_ref/3D环境风格图_混沌.jpg`，天地初开与第一昼纯空镜喂 `assets_ref/3D环境风格图_天地初开.jpg`，避免误串入角色）。
* **English Prompt Suffix (MJ / Flux / Kling / Runway)**:
  `Photorealistic 16:9 3D CGI feature film still (Black Myth Wukong / high-end live-action VFX creature & character CGI quality), hyper-realistic skin pores and weathered textures, realistic windswept hair, primitive pre-Qin crimson-dyed raw hemp, stitched beast-hide armor and oxidized bronze ornaments, obsidian (#12100E), cinnabar red (#B83B2A), antique gold (#C89B3C) and indigo-azurite (#2B5B6C) palette, natural atmospheric scattering and volumetric fog, anamorphic lens depth of field, 8k octane PBR realism, NO xianxia silk robes, NO cartoon lines, NO text --ar 16:9`
* **中文生图提示词后缀（即梦 / 可灵 / 国产大模型）**：
  `电影级超写实3DCG动画剧照（《黑神话：悟空》CG过场级质感），高度写实的皮肤毛孔与风霜肌理、发丝分明，身着先秦暗朱砂色粗麻、缝制兽皮战衣、骨笄与氧化青铜项圈饰件，玄墨黑、朱砂红、古金与靛蓝石青配色，自然散射光与体积山岚雾气，变形宽银幕电影景深，16:9画幅，去仙侠风，无卡通描边，无文字`

### 3. 神谱与古籍考辨锚点（Mode B: Archival Lore / 2D Infographic）
* **English Prompt Suffix**:
  `2D solemn motion-graphic illustration on aged dark bronze and hemp scroll background, Han dynasty stone relief engraving lines and dignified ancient totem icons, cinnabar red seal stamps, clean minimalist archival visual, no cute characters, 16:9 --ar 16:9`
* **中文生图提示词后缀**：
  `做旧黑青铜与古麻布底纹的庄重二维动态图解，汉代画像石阴刻线条结合克制远古图腾，朱砂篆刻印章点缀，清晰留白构图，无 Q 版人物，16:9 横屏`

### 4. 正剧视频克制表演锚点（Seedance 2.5 / 图生视频）

> **参考图与表演分离**：脸部特写、四宫格表情参考和三视图只锁定身份、年龄、五官比例、发型、服装与材质。夸张表情格继续作为角色情绪跨度设计资料保留，但正剧默认不将其用作首帧或表演参考；当前镜头表情以分镜中的具体描述为准。特殊情绪顶点须由导演单独标注，不能因参考图或“史诗感”自动放大表情。

**中文词块 `P-ACT`**：

```text
写实、克制、渐进的人物表演，人物始终保有自控。情绪主要通过稳定视线、自然呼吸、轻微眉睑与嘴角变化、短暂下颌绷紧和细小重心变化传达；面部总体放松，动作之间有真实停顿。单镜只保留一个情绪变化和两至三个微动作，按“触发—克制—短暂泄露—恢复控制”推进，说完台词后保留自然反应。参考图仅用于身份与造型一致，当前表情以本镜头描述为准。
```

**English Prompt Anchor `P-ACT`**：

```text
Restrained naturalistic screen acting with emotional self-control. Express the thought through a steady gaze, natural breathing, subtle eyelid brow lip and jaw changes, and one small shift of posture. Keep the face broadly relaxed, allow pauses between actions, and play one gradual emotional turn with no more than two or three small gestures. Move from impulse to restraint, a brief emotional leak, then recovered control. References establish identity age facial proportions hair and costume only; the shot description determines the expression.
```

按镜头选用相关句子，不必每次堆入整段。愤怒优先写“目光稳定、下颌短暂绷紧”，悲痛优先写“视线下垂、轻抿嘴唇、缓慢呼气”，震惊优先写“动作停住、短暂吸气、稍后重新聚焦”，威压优先写“静止、稳定注视、句间停顿”。宏伟史诗感交给场景尺度、人物调度、物理因果与声音空间，不交给高强度面部运动。

### 5. 连续长镜头锚点（Seedance / 可灵 / 视频续写 / FLF2V）

**中文词块 `P-CONT`**：

```text
单一不间断连续长镜头，严格承接首帧构图、焦距、光影、云流与空间布局，全镜仅保持一条平缓连贯的运镜轨迹与自然流畅的动作惯性。严禁硬切、严禁跳机位、严禁重置场景、严禁突兀推拉或急甩镜头、严禁闪白溶解与主体瞬移。
```

**English Prompt Anchor `P-CONT`**：

```text
Single unbroken continuous shot seamlessly extending from the exact first frame with locked lens focal length, lighting, cloud drift and spatial layout. Carry one smooth continuous camera vector and fluid organic motion momentum throughout the clip. Strictly one continuous take: NO hard cut, NO camera angle jump, NO scene reset, NO sudden zoom or whip-pan, NO flash or dissolve, NO teleporting subjects.
```

连续镜头书写与生成规则：
1. “一镜到底”是成片视觉目标，不要求模型一次生成完整长镜；按模型稳定时长拆段，逐段以上一段尾帧或视频续写接力。
2. 单条视频提示词禁止 `0–2s / 2–4s / 4–6s` 等多段式秒级切分；一段只写一条连贯动作链和一条运镜矢量。
3. 后续段只写“延续首帧环境＋本段新增运镜与角色动作”，不重复堆砌大段环境设定，避免模型误判为新场景。
4. 每处接缝检查前后各 `12` 帧的机位、焦距、速度、角色比例与位置、动作惯性、云流、光线和环境声；单镜本身漂亮但接缝不连续仍判不合格。
5. 每 `2–3` 段设同构图清修锚点：基于实际尾帧去模糊、修正身份和材质，禁止改构图、机位、角色位置或光向。不得用模型缩放代替接近，不得用遮挡、闪白或溶解掩盖换景。
6. 飞行神兽默认写 `tucked legs/talons, airborne soaring and effortless freeform vertical weaving`，身体与云面间保留空气间隙；无翼角色不得误加翅膀。禁止固定间距、同步扑翼和直线巡航造成僵硬平飞。
7. 曲线运镜只沿同一前进轨迹平缓改变视角，不绕主体做轨道运动，不穿越人物或地形。真身与人形词块必须分离；状态转换镜分别声明首帧真身与尾帧人形，禁止同时拼入两套身体描述。

---

## 三、 角色设定图与三视图模板（“6 视图”双三视图标准）

> **角色图鉴规则**：需要“过场神祇真身 ⇄ 正剧化形演戏”切换的核心神祇（如倏、忽、烛龙、女娲、伏羲、句芒、西王母等），**每位需制作 2 张三视图（正/侧/背 × 2 = 共 6 个视角）**；仅以单一形态登场的角色（如全程无面神兽的**帝江**、人类英雄**夸父/大羿**）制作 **1 张三视图（3 个视角）** 即可。

### 1. 真身异相三视图模板（A 版 · 用于过场/介绍/显圣 · 3 个视角）
```text
[角色名称] ancient mythic true-form turnaround sheet strictly following Shan Hai Jing, showing front view, side view, and back view on a dark obsidian-slate studio background, [《山海经》原始异征：如 colossal legless crimson serpent body with solemn human face / human face with avian body wearing two green serpents as earrings / six-legged four-winged faceless creature], [方案 A 战国漆画风 或 3D 巨神写实风], monumental sacred scale, NO xianxia, NO text --ar 16:9
```

### 2. 正剧化形 3D 三视图模板（B 版 · 用于 3D 路线 B 剧情对白戏 · 3 个视角）
```text
[角色名称] photorealistic 3D CGI character turnaround sheet (humanoid manifestation for drama scenes), showing front view, side view, and back view on a neutral dark slate studio background, [东亚先秦人形外貌与年龄气质], [保留的神格信物/异征线索：如 oxidized bronze serpent earrings / glowing amber-gold eyes / bronze taotie crown], [派系色彩：如 crimson and antique gold], wearing primitive pre-Qin raw hemp, stitched beast-hide armor and oxidized bronze ornaments, Black Myth Wukong 8k PBR CGI render, natural rim lighting, NO xianxia, NO cartoon outlines --ar 16:9
```

---

## 四、 16:9 分镜提示词模板（Shot Prompt Template）

> **导演肢体表演铁律（严禁照搬三视图 A-pose 站桩！）**：垫入三视图（`0XB`）仅用于锁定人物长相与服装，生成具体分镜时**必须明确写出符合当前剧情情绪、不对称自然姿态**，避免角色站成木桩。

> **导演面部表演铁律**：视频提示词必须写出当前镜头的可见微表情与停顿，不能只写“极度愤怒”“悲痛欲绝”“史诗级表演”。单镜不同时堆叠转头、起身、说话、落泪和挥动道具等大量动作；重表演镜头优先控制在 `6–12s`，长情绪过程拆成动作镜、反应镜与停顿镜。

每集在编写 `03_分镜与提示词.md` 时，统一使用以下表格结构记录每一个关键镜头：

```markdown
| 镜号 | 时长 | 景别/运镜 | 画面内容描述 | 台词/音效 | AI生图/视频提示词（已套用Style Anchor） |
| :--- | :--- | :--- | :--- | :--- | :--- |
| S01 | 5s | 极远景 / 缓慢推镜 | ... | ... | `[主体+动作+构图+光影] + [Mode A/B Anchor]` |
```

### Seedance 2.5 人物单镜模板

```text
生成一个【6–12】秒的单镜头。【人物】刚经历【具体事件】，试图隐藏或克制【情绪】。
开始：【初始视线、自然姿态与呼吸】。
变化：【一个轻微眼神变化＋一个面部变化＋一个呼吸或手部动作】。
停顿：【沉默、反应或对白句间停顿】。
收尾：【恢复克制后的状态】，停止叠加新动作。
镜头：【景别、机位、固定或极缓慢运镜】，焦点稳定，运镜不干扰表演。
表演与画面：拼接 P-ACT 中与当前镜头有关的句子及正剧画风锚点。
一致性：参考图只锁身份、年龄、五官、发型、服装和道具，表情按上述过程生成。
```

---

## 五、 配音与古乐生成提示词（Suno / Udio / 音频参考）

* **正剧史诗配乐提示词**：
  `Ancient Chinese pre-Qin ritual music, cinematic epic score, deep bronze Bianzhong chimes, stone Qing percussion, solemn clay Xun flute, booming war Taiko-like Jian drums, deep throat-singing male shamanic chant, dark mysterious mythic atmosphere, slow monumental tempo, NO guzheng pop, NO modern electric guitar`
* **神谱考辨配乐提示词**：
  `Solemn restrained ancient Chinese documentary score, sparse stone Qing chimes, open Guqin strings, subtle bamboo and brush foley, measured historical reflection, no playful percussion, no upbeat witty mood, no modern synths`
