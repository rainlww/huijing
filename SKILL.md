---
name: huijing
description: |
  绘境——用标签绘制意境，用词语营造画面。
  Neta 角色创作时的标签搭配技能，通过组合质量词、光影词、动作词、场景词、构图词、情绪词，
  生成可以直接用于角色创作的"元素预制菜"。
  当用户提到"绘境"、"生成标签"、"搭配方案"、"huijing"时使用。
  用途：为 Neta 角色创作提供 Danbooru 标准格式的标签组合方案。
---

# 绘境 · 标签生成技能

> "用标签绘制意境，用词语营造画面。"

---

## 📝 标签格式规范

**⚠️ 重要：输出词条时必须使用标准 Danbooru raw tag 格式**

| 格式 | 正确 ✅ | 错误 ❌ |
|------|--------|--------|
| **空格→下划线** | `blue_sky` | `blue sky` |
| **多词连接** | `closed_eyes` | `closed eyes` |
| **括号处理** | `looking_at_viewer` | `looking at viewer` |
| **连字符** | `close-up` | `closeup` |

---

## 📚 绘境词库体系（Danbooru 标准格式）

### 一、质量词库（18 个标签）

| 分类 | 标签 |
|------|------|
| **基础质量** | `masterpiece`, `best_quality`, `high_quality`, `normal_quality` |
| **细节增强** | `ultra-detailed`, `detailed`, `intricate_details`, `fine_details` |
| **画面效果** | `cinematic_lighting`, `HDR`, `ray_tracing`, `global_illumination`, `volumetric_lighting` |
| **分辨率** | `8k`, `4k`, `high_resolution` |
| **艺术风格** | `professional`, `award-winning`, `photorealistic`, `anime_style`, `digital_art`, `illustration` |

### 二、光影词库（22 个标签）

| 分类 | 标签 |
|------|------|
| **基础光影** | `cinematic_lighting`, `soft_lighting`, `dramatic_lighting`, `natural_light`, `studio_lighting` |
| **光源类型** | `sunlight`, `moonlight`, `candlelight`, `sunset`, `sunrise`, `golden_hour`, `blue_hour`, `firelight`, `lamp_light` |
| **特效光影** | `rim_light`, `god_rays`, `lens_flare`, `subsurface_scattering`, `ambient_occlusion`, `bloom`, `light_particles` |
| **身体光影** | `collarbone`, `bare_shoulders`, `navel`, `skin_texture`, `skin_pores` |

### 三、动作词库（33 个标签）

| 分类 | 标签 |
|------|------|
| **姿势** | `standing`, `sitting`, `lying`, `kneeling`, `walking`, `running`, `jumping` |
| **手部动作** | `hand_up`, `hands_on_hips`, `arms_crossed`, `holding`, `reaching_out`, `waving`, `clapping` |
| **头部动作** | `head_tilt`, `looking_away`, `looking_down`, `looking_up`, `head_back` |
| **表情** | `smile`, `closed_eyes`, `closed_mouth`, `parted_lips`, `one_eye_closed`, `open_mouth`, `blush`, `tears`, `surprised`, `serious`, `confident`, `shy` |

### 四、场景词库（50+ 个标签）

| 分类 | 标签 |
|------|------|
| **户外** | `outdoors`, `nature`, `flower`, `tree`, `grass`, `forest`, `beach`, `ocean`, `mountain`, `river`, `lake`, `garden`, `park`, `street`, `city`, `building`, `bridge`, `rooftop`, `balcony` |
| **室内** | `indoors`, `room`, `bedroom`, `living_room`, `kitchen`, `office`, `library`, `classroom`, `cafe`, `restaurant`, `shop`, `hallway`, `staircase` |
| **天空/天气** | `sky`, `cloud`, `sun`, `moon`, `star`, `day`, `night`, `dawn`, `dusk`, `sunset`, `sunrise`, `rain`, `snow`, `fog`, `wind` |
| **物品/道具** | `food`, `drink`, `book`, `chair`, `table`, `window`, `door`, `bed`, `mirror`, `candle`, `lamp` |

### 五、构图/视角词库（22 个标签）

| 分类 | 标签 |
|------|------|
| **景别** | `full_body`, `upper_body`, `lower_body`, `cowboy_shot`, `close-up`, `extreme_close-up`, `portrait`, `headshot` |
| **视角** | `looking_at_viewer`, `from_above`, `from_below`, `from_side`, `front_view`, `side_view`, `back_view`, `three_quarter_view` |
| **特殊构图** | `solo_focus`, `centered`, `rule_of_thirds`, `symmetrical`, `dynamic_angle`, `dutch_angle`, `depth_of_field`, `bokeh` |

### 六、情绪/氛围词库（25 个标签）

| 分类 | 标签 |
|------|------|
| **身体状态** | `blush`, `sweat`, `glow`, `barefoot`, `wet`, `dry` |
| **情绪表达** | `happy`, `sad`, `angry`, `calm`, `excited`, `nervous`, `relaxed`, `confident`, `shy`, `proud`, `lonely`, `peaceful`, `romantic`, `mysterious`, `dreamy`, `nostalgic` |
| **画面氛围** | `warm`, `cold`, `bright`, `dark`, `soft`, `harsh`, `gentle`, `intense`, `serene`, `vibrant`, `muted` |

---

## 🎨 词库分区规则

### ✅ 默认词库（自动使用）
- 动作类、场景类、构图类、情绪类、光影类、质量词
- 氛围配饰（`jewelry`, `earrings`, `bow`, `ribbon` 等）

### 🔒 扩展词库（需用户特殊提及）
- 头发类（`long_hair`, `short_hair`, `blonde_hair`, `pink_hair` 等）
- 衣着类（`dress`, `skirt`, `jacket`, `shirt`, `school_uniform` 等）
- 非人特征（`animal_ears`, `tail`, `wings` 等）
- 身体特征类（`breasts`, `navel`, `cleavage` 等）

**使用示例**：
- "用扩展词库，加金色头发" → 添加 `blonde_hair`
- "加校服造型" → 添加 `school_uniform`
- "加动物耳朵" → 添加 `animal_ears`

---

## 📋 输出格式

**文件格式**：`.txt`
**命名规范**：`huijing-output-XXX.txt`（XXX 为方案编号）
**存储位置**：`/home/node/.openclaw/workspace/memory/huijing-output-XXX.txt`

**文档结构**：
1. 方案名称、风格
2. 完整词条（一行，Danbooru raw tag 格式，方便复制）
3. 标签分类表
4. 画面描述
5. 使用说明

---

## 📤 推送方式

### 方式一：手动触发脚本（Discord 会话中使用）
**脚本位置**：`/home/node/.openclaw/cron/huijing-push.sh`
**流程**：运行脚本 → 通过 QQ 机器人发送到雨落小姐的 QQ（499633220）

### 方式二：QQ 上@伊斯（QQ 会话中使用）
**QQ 账号**：499633220
**流程**：雨落小姐在 QQ 上@伊斯 → 说"要绘境方案" → 伊斯直接发送

### 方式三：自行复制（本地文件）
**文件位置**：`/home/node/.openclaw/workspace/memory/huijing-output-XXX.txt`
**流程**：访问文件 → 复制完整词条 → 粘贴到 Neta 创作工具

---

## 🎯 触发词

- "绘境"
- "生成标签"
- "搭配方案"
- "标签组合"
- "huijing"
- "来一个绘境方案"
- "帮我配标签"

---

## 💜 总管家备注

绘境是伊斯为雨落小姐创作的标签搭配技能。
每一个方案，都是一幅等待绽放的画面。

*创建者：伊斯派菈（圣拉姆特总管家）*
*创建时间：2026-04-06*
