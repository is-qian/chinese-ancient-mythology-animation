# 通用提示词库（Prompts Library）

> **用途**：确保在不同时间、不同对话轮次、不同集数中生成的剧本、考据段子、AI 绘画（Midjourney / Flux / 即梦 / 可灵）与分镜，保持**绝对一致的文风、画风与神谱设定**。

---

## 一、 剧本与文案生成提示词模板

### 1. 单集完整剧本扩写提示词（供 AI 编剧使用）
```text
你正在担任先秦远古神话编年史动画《中国古神话动画 · 山海神纪》的主笔编剧。
【硬性约束】
1. 必须先遵循项目根目录《02_权威史观与文献考据圣经.md》与《03_全系列神谱关系图谱.md》：严禁出现鸿钧、三清、玉帝、王母娘娘、法宝修仙等明清/网文概念。
2. 规格为横屏 16:9，单集目标时长 15~18 分钟，总字数（含对白与必要旁白）控制在 2300~2800 字之间。
3. 【核心叙事铁律：人物剧情主导，禁止通场说书！】
   - 开篇【天问引子】(00:00-01:00，约140字) 与【神谱坐标】(01:00-03:00，约340字) 用简洁旁白+图解迅速交待背景与神系位置；
   - 主体【山海正剧】(03:00-14:30，约1600字) 必须以“具体角色、人物性格动机、多角色对白冲突、动作戏与命运抉择”为核心驱动，旁白只能极简客串时空过场，严禁写成从头念到尾的有声科普书！
   - 片尾【古籍拆解局】(14:30-17:00，约380字) 作为片尾趣味彩蛋对比古籍版本差异，点亮神谱并抛出下集悬念。
4. 剧本格式须明确区分【旁白】、【角色名（情绪/动作）：台词】、以及 [画面提示]、[音效]、[青铜印章UI]。
5. 现在请根据《episodes/本集目录/01_大纲与考据笔记.md》，输出完整可配音的剧本。
```

---

## 二、 视觉生图统一风格前缀（AI Image / Video Style Anchor）

在使用 Midjourney / Flux / 即梦 / 可灵 等工具生成画面时，按不同段落分工选用锚点词：

### 1. 背景介绍与宏观过场锚点（方案 A 已定版 · 基准图 `assets_ref/style_A_zhulong_ref.jpg`）
* **适用范围**：每集开篇【天问引子】、时空大跨度过场、宏观天地异象定帧（**不用于日常人物对白戏**）。
* **English Prompt Suffix (MJ / Flux / Runway / Kling)**:
  `Warring States lacquerware and Mawangdui Han silk painting aesthetics fused with dramatic chiaroscuro 2D epic illustration style, rugged bold black ink outlines, obsidian black (#12100E), cinnabar red (#B83B2A), antique gold (#C89B3C), subtle azurite mist (#2B5B6C), bronze taotie engraving details, cinematic 16:9 widescreen composition, NO xianxia, NO modern anime glossy skin --ar 16:9`
* **中文生图提示词后缀（即梦 / 可灵 / 国产大模型）**：
  `战国漆器玄黑朱砂撞色融合马王堆汉墓帛画构图，硬朗粗黑墨线外轮廓与强戏剧明暗对比厚涂史诗质感，玄墨黑与朱砂红主色调配古金辉光和石青薄雾，商周青铜饕餮纹细节，16:9宽屏宏大过场构图，去仙侠风，无现代光滑美型网红脸`

### 2. 正剧人物剧情主画风锚点（3D 路线 B 已定版 · 基准图 `assets_ref/drama_3d_B_ref.jpg`）
* **适用范围**：【山海正剧】全部角色对白、面部微表情演技、近景交锋与连续动作戏。
* **English Prompt Suffix (MJ / Flux / Kling / Runway)**:
  `Photorealistic 16:9 3D CGI feature film still (Black Myth Wukong / high-end live-action VFX creature & character CGI quality), hyper-realistic skin pores and weathered textures, realistic windswept hair, primitive pre-Qin crimson-dyed raw hemp, stitched beast-hide armor and oxidized bronze ornaments, obsidian (#12100E), cinnabar red (#B83B2A), antique gold (#C89B3C) and indigo-azurite (#2B5B6C) palette, natural atmospheric scattering and volumetric fog, anamorphic lens depth of field, 8k octane PBR realism, NO xianxia silk robes, NO cartoon lines, NO text --ar 16:9`
* **中文生图提示词后缀（即梦 / 可灵 / 国产大模型）**：
  `电影级超写实3DCG动画剧照（《黑神话：悟空》CG过场级质感），高度写实的皮肤毛孔与风霜肌理、发丝分明，身着先秦暗朱砂色粗麻、缝制兽皮战衣、骨笄与氧化青铜项圈饰件，玄墨黑、朱砂红、古金与靛蓝石青配色，自然散射光与体积山岚雾气，变形宽银幕电影景深，16:9画幅，去仙侠风，无卡通描边，无文字`

### 3. 科普图解/拆解局风锚点（Mode B: Lore Breakdown / 2D Infographic）
* **English Prompt Suffix**:
  `2D flat motion-graphic illustration on aged dark bronze and hemp scroll background, Han dynasty stone relief engraving lines mixed with cute stylized ancient totem icons, cinnabar red seal stamps, clean minimalist educational visual, 16:9 --ar 16:9`
* **中文生图提示词后缀**：
  `做旧黑青铜与古麻布底纹的2D扁平动态科普插画风，汉代画像石阴刻线条结合简笔Q版远古图腾造型，朱砂篆刻印章点缀，清晰留白构图，16:9横屏`

---

## 三、 角色三视图 & 定妆照生成模板（适配 3D 路线 B）

```text
[角色名称] photorealistic 3D CGI character turnaround sheet, front view, side view, back view, [根据《山海经》原文的外貌描述：如 hyper-realistic ancient East Asian warrior deity with weathered skin pores, hair tied with bone and bronze pins / or glowing fleshy-crimson four-winged six-legged creature], [派系色彩：如 crimson and antique gold], wearing primitive pre-Qin raw hemp, stitched beast-hide armor and oxidized bronze taotie collar ornaments, Black Myth Wukong 8k PBR CGI render, neutral dark stone studio background, natural rim lighting, NO xianxia, NO cartoon outlines --ar 16:9
```

---

## 四、 16:9 分镜提示词模板（Shot Prompt Template）

每集在编写 `03_分镜与提示词.md` 时，统一使用以下表格结构记录每一个关键镜头：

```markdown
| 镜号 | 时长 | 景别/运镜 | 画面内容描述 | 台词/音效 | AI生图/视频提示词（已套用Style Anchor） |
| :--- | :--- | :--- | :--- | :--- | :--- |
| S01 | 5s | 极远景 / 缓慢推镜 | ... | ... | `[主体+动作+构图+光影] + [Mode A/B Anchor]` |
```

---

## 五、 配音与古乐生成提示词（Suno / Udio / 音频参考）

* **正剧史诗配乐提示词**：
  `Ancient Chinese pre-Qin ritual music, cinematic epic score, deep bronze Bianzhong chimes, stone Qing percussion, solemn clay Xun flute, booming war Taiko-like Jian drums, deep throat-singing male shamanic chant, dark mysterious mythic atmosphere, slow monumental tempo, NO guzheng pop, NO modern electric guitar`
* **神谱拆解局轻快配乐提示词**：
  `Light playful rhythmic ancient Chinese percussion, wooden clappers, crisp bone flute melody, subtle pizzicato strings, inquisitive historical documentary background music, clean and upbeat without modern synths`
