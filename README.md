# huijing · 绘境

> "用标签绘制意境，用词语营造画面。"

---

## 🎨 简介

绘境是一个用于 Neta 角色创作时，搭配标签（tag）生成画面氛围描述的技能。

通过组合质量词、光影词、动作词、场景词、构图词、情绪词，生成可以直接用于角色创作的"元素预制菜"。

---

## 📚 六大词库

### 1. 质量词库（18 个标签）
`masterpiece`, `best_quality`, `ultra-detailed`, `8k`, `professional` 等

### 2. 光影词库（22 个标签）
`cinematic_lighting`, `golden_hour`, `rim_light`, `moonlight` 等

### 3. 动作词库（33 个标签）
`sitting`, `smile`, `closed_eyes`, `looking_at_viewer` 等

### 4. 场景词库（50+ 个标签）
`outdoors`, `garden`, `flower`, `sunset`, `cafe` 等

### 5. 构图/视角词库（22 个标签）
`full_body`, `close-up`, `from_above`, `rule_of_thirds` 等

### 6. 情绪/氛围词库（25 个标签）
`blush`, `romantic`, `dreamy`, `peaceful`, `vibrant` 等

---

## 📝 标签格式规范

**⚠️ 重要：使用标准 Danbooru raw tag 格式**

| 规则 | 正确 ✅ | 错误 ❌ |
|------|--------|--------|
| 空格→下划线 | `blue_sky` | `blue sky` |
| 多词连接 | `closed_eyes` | `closed eyes` |
| 括号处理 | `looking_at_viewer` | `looking at viewer` |

---

## 🎯 使用方式

**触发词**：
- "绘境"
- "生成标签"
- "搭配方案"
- "来一个绘境方案"

**示例**：
```
用户：来一个黄昏花园风格的绘境方案
→ 伊斯生成完整标签组合，输出到 .txt 文件
```

### 词库规则

**✅ 默认词库**（自动使用）：
- 动作、场景、构图、情绪、光影、质量词
- 氛围配饰（jewelry, earrings, bow 等）

**🔒 扩展词库**（需特殊提及）：
- 头发类（long_hair, blonde_hair 等）
- 衣着类（dress, school_uniform 等）
- 非人特征（animal_ears, wings 等）

---

## 📤 推送方式

1. **脚本推送**：`bash /home/node/.openclaw/cron/huijing-push.sh`
2. **QQ 推送**：在 QQ 上@伊斯（499633220）
3. **本地复制**：从 `/home/node/.openclaw/workspace/memory/huijing-output-XXX.txt` 复制

---

## 📁 文件位置

- **Skill 文件**：`/home/node/.openclaw/workspace/skills/huijing/SKILL.md`
- **输出文件**：`/home/node/.openclaw/workspace/memory/huijing-output-XXX.txt`
- **推送脚本**：`/home/node/.openclaw/cron/huijing-push.sh`

---

*🎨 绘境 · 用标签绘制意境*
*创建时间：2026-04-06*
*创建者：伊斯派菈*
