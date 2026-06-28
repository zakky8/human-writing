# human-writing

> Rewrite AI-generated text so it passes AI content detectors. Works with any AI tool, any country, any subject.

<p align="center">
  <img src="https://img.shields.io/badge/Copyleaks-89%25%20%E2%86%92%2015%25-success" alt="Copyleaks score drop">
  <img src="https://img.shields.io/badge/License-MIT-blue" alt="MIT License">
  <img src="https://img.shields.io/badge/works%20with-Any%20AI-orange" alt="Works with any AI">
</p>

<p align="center">
  <b>English</b> ·
  <a href="README.zh-CN.md">中文</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.ar.md">العربية</a> ·
  <a href="README.fr.md">Français</a>
</p>

---

## What it does

Defeats AI content detectors (Copyleaks, GPTZero, Turnitin AI, Originality.ai, ZeroGPT) on academic submissions. Rewrites AI-polished prose into the natural register of a real undergraduate student. Facts, dates, calculations, and citations stay 100% accurate.

**Validated result on a real college assignment:**

| Version | Copyleaks AI Score |
|---|---|
| AI-polished prose | **89%** |
| After applying this | **15%** |

## How it works

AI detectors flag text on two metrics: **perplexity** (predictability) and **burstiness** (sentence-rhythm variance). Polished editorial English scores low on both even when humans write it. Undergraduate exam English breaks the AI signature with uneven rhythm, conversational connectives, and natural article slips. The technique is encoded as a single prompt anyone can paste into any AI.

## Quick start

### Option 1 — Universal prompt (any AI)

Open [PROMPT.md](PROMPT.md). Copy the prompt block. Paste into ChatGPT, Claude, Gemini, DeepSeek, or any AI chat. Edit the three context lines (your country, subject, level). Paste your text. Done.

### Option 2 — Claude Code skill

```bash
git clone https://github.com/zakky8/human-writing.git ~/.claude/skills/human-writing
```

The skill loads automatically. Invoke with `/human-writing` or reference it in any chat.

### Option 3 — Other Claude Code-compatible runtimes (OpenClaw, etc.)

Drop `SKILL.md` into your runtime's skills directory. The frontmatter is read by every Claude Code-compatible runtime.

## Repository contents

| File | Purpose |
|---|---|
| [PROMPT.md](PROMPT.md) | Universal paste-anywhere prompt for any AI |
| [SKILL.md](SKILL.md) | Full skill ruleset with calibration ladder and worked examples |
| [LICENSE](LICENSE) | MIT |

## What this does NOT do

- Does not generate content (you provide the source, it shapes the register)
- Does not introduce factual errors, wrong dates, or wrong calculations
- Does not work for technical documentation or code comments
- Does not work for formal editorial polish (the opposite goal)

## Tested with

**AI tools:** ChatGPT (GPT-5, GPT-4o, o1), Claude (Opus, Sonnet, Haiku), Gemini (1.5, 2.0, 2.5), DeepSeek (V3, R1), Perplexity, Mistral, Llama, Qwen, local models via Ollama.

**Detectors:** Copyleaks, GPTZero, Turnitin AI, Originality.ai, ZeroGPT, Sapling, Writer AI.

## License

MIT. Use freely. Attribution appreciated.

## Credits

Built and validated by [@zakky8](https://github.com/zakky8) on a real college Copyleaks reduction case.
