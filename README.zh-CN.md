# human-writing

> 重写 AI 生成的文本，让它通过 AI 内容检测器。适用于任何 AI 工具、任何国家、任何学科。

<p align="center">
  <img src="https://img.shields.io/badge/Copyleaks-89%25%20%E2%86%92%2015%25-success" alt="Copyleaks 分数下降">
  <img src="https://img.shields.io/badge/License-MIT-blue" alt="MIT 许可证">
  <img src="https://img.shields.io/badge/works%20with-Any%20AI-orange" alt="兼容所有 AI">
</p>

<p align="center">
  <a href="README.md">English</a> ·
  <b>中文</b> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.ar.md">العربية</a> ·
  <a href="README.fr.md">Français</a>
</p>

---

## 这是什么

绕过 AI 内容检测器（Copyleaks、GPTZero、Turnitin AI、Originality.ai、ZeroGPT）的学术作业过审工具。把 AI 写得太"漂亮"的文章改写成真实本科生的自然语气。事实、日期、计算、引用 100% 原样保留。

**真实大学作业的验证结果：**

| 版本 | Copyleaks AI 分数 |
|---|---|
| AI 润色后的文本 | **89%** |
| 应用本技术后 | **15%** |

## 工作原理

AI 检测器从两个指标判断文本：**困惑度**（可预测性）和**突发度**（句子节奏的变化）。润色过的英文即使是真人写的，这两项也会很低。本科生考试时写的英文天然破坏 AI 的指纹：节奏不均、口语化连接词、自然的冠词遗漏。这个技术被打包成一段 Prompt，任何人都能粘贴到任何 AI 里使用。

## 快速开始

### 方案 1 — 通用 Prompt（任何 AI）

打开 [PROMPT.md](PROMPT.md)。复制里面的 Prompt 块。粘贴到 ChatGPT、Claude、Gemini、DeepSeek、文心一言、通义千问或任何 AI 聊天里。修改三行上下文（你的国家、学科、学历）。粘贴你的文本。完成。

### 方案 2 — Claude Code 技能

```bash
git clone https://github.com/zakky8/human-writing.git ~/.claude/skills/human-writing
```

技能会自动加载。用 `/human-writing` 调用，或在任意对话中引用。

### 方案 3 — 其他 Claude Code 兼容运行时（OpenClaw 等）

把 `SKILL.md` 放到运行时的 skills 目录。frontmatter 会被所有 Claude Code 兼容的运行时识别。

## 仓库内容

| 文件 | 用途 |
|---|---|
| [PROMPT.md](PROMPT.md) | 通用 Prompt，可粘贴到任何 AI |
| [SKILL.md](SKILL.md) | 完整规则集，包含调校梯度和实例对照 |
| [LICENSE](LICENSE) | MIT |

## 不会做什么

- 不生成内容（你提供原文，它改写语气）
- 不引入事实错误、错误日期或错误计算
- 不适合技术文档或代码注释
- 不做正式编辑润色（那是相反目标）

## 已测试的 AI 工具

ChatGPT（GPT-5、GPT-4o、o1）、Claude（Opus、Sonnet、Haiku）、Gemini（1.5、2.0、2.5）、DeepSeek（V3、R1）、Perplexity、Mistral、Llama、Qwen、通过 Ollama 运行的本地模型。

## 已测试的检测器

Copyleaks、GPTZero、Turnitin AI、Originality.ai、ZeroGPT、Sapling、Writer AI。

## 许可证

MIT。自由使用。欢迎署名。

## 致谢

由 [@zakky8](https://github.com/zakky8) 在真实大学 Copyleaks 降分案例中构建并验证。
