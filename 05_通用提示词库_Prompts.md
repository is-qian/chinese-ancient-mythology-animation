# 通用提示词库（Prompts Library）

> **用途**：确保在不同时间、不同对话轮次、不同集数中生成的剧本、考据段子、AI 绘画（Midjourney / Flux / 即梦 / 可灵）与分镜，保持**绝对一致的文风、画风与神谱设定**。

---

## 一、 剧本与文案生成提示词模板

### 1. 单集完整剧本扩写提示词（供 AI 编剧使用）
```text
你正在担任先秦远古神话编年史动画《山海神纪》的主笔编剧。
【硬性约束】
1. 必须先遵循项目根目录《02_权威史观与文献考据圣经.md》与《03_全系列神谱关系图谱.md》：严禁出现鸿钧、三清、玉帝、王母娘娘、法宝修仙等明清/网文概念。
2. 规格为横屏 16:9，单集目标时长 15~18 分钟，总旁白+台词控制在 2300~2800 字之间。
3. 严格按四段式输出：
   - 【天问引子】(00:00-01:30，约180字)：用《天问》或《山海经》原句冷开场；
   - 【神谱坐标】(01:30-04:00，约450字)：用清晰有趣的语言交代派系关系并排雷常见误区；
   - 【山海正剧】(04:00-14:00，约1400字)：分幕戏剧化演绎，标注[画面提示]、[音效]、[印章UI]；
   - 【古籍拆解局】(14:00-17:30，约450字)：对比不同古籍矛盾记载或文物考据，点亮神谱并抛出下集悬念。
4. 现在请根据《episodes/本集目录/01_大纲与考据笔记.md》，输出完整可配音的剧本。
```

---

## 二、 视觉生图统一风格前缀（AI Image / Video Style Anchor）

在使用 Midjourney / Flux / 即梦 / 可灵 等工具生成**正剧画面**或**神谱图解**时，必须复制以下基础锚点词：

### 1. 正剧史诗风锚点（Mode A: Epic Mythic Animation）
* **English Prompt Suffix (MJ / Flux / Runway / Kling)**:
  `Ancient pre-Qin Chinese mythology animation film style, inspired by Mawangdui Han dynasty silk painting and Warring States lacquerware, bronze-age taotie engraving textures, dramatic chiaroscuro lighting, rich obsidian black, cinnabar red, mineral azurite blue and antique gold palette, monumental cosmic scale, rugged 2D hand-painted cel shading, cinematic 16:9 widescreen composition, NO xianxia, NO modern anime glossy skin --ar 16:9`
* **中文生图提示词后缀（即梦 / 可灵 / 国产大模型）**：
  `先秦远古神话史诗动画电影质感，融合马王堆汉墓帛画神韵、战国漆器玄黑朱砂撞色与商周青铜饕餮纹肌理，硬朗手绘厚涂2D动画光影，矿物石青与鎏金点缀，宏大原始图腾压迫感，16:9宽屏电影构图，去仙侠风，无现代光滑美型网红脸`

### 2. 科普图解/拆解局风锚点（Mode B: Lore Breakdown / 2D Infographic）
* **English Prompt Suffix**:
  `2D flat motion-graphic illustration on aged dark bronze and hemp scroll background, Han dynasty stone relief engraving lines mixed with cute stylized ancient totem icons, cinnabar red seal stamps, clean minimalist educational visual, 16:9 --ar 16:9`
* **中文生图提示词后缀**：
  `做旧黑青铜与古麻布底纹的2D扁平动态科普插画风，汉代画像石阴刻线条结合简笔Q版远古图腾造型，朱砂篆刻印章点缀，清晰留白构图，16:9横屏`

---

## 三、 角色三视图 & 定妆照生成模板

```text
[角色名称] character design sheet, front view, side view, back view, [根据《山海经》原文的外貌描述：如 human face with massive serpent body, glowing crimson scales, bronze ritual ornaments], [派系色彩：如 obsidian black and cinnabar red], wearing primitive pre-Qin hemp and beast-fur armor with bronze taotie motifs, solemn ancient deity aura, rough hand-painted 2D animation concept art, neutral dark parchment background --ar 16:9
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
