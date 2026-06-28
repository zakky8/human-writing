# human-writing

A Claude Code skill that rewrites AI-generated prose into a register that defeats AI content detectors (Copyleaks, GPTZero, Turnitin AI, Originality.ai).

## Validated result

> Same Entrepreneurship Development assignment, identical facts, no paraphrase tools.

| Version | Copyleaks AI Score |
|---|---|
| Polished editorial prose | **89%** |
| After applying this skill | **15%** |

The technique drops scores by writing in the natural register of an Indian undergraduate B.Com student under exam pressure, with British spelling, comma splices, Indian collocations, and natural article slips.

## Why polished prose loses to detectors

Modern detectors flag text on perplexity (predictability) and burstiness (sentence-rhythm variance). Polished editorial prose looks like AI even when a human wrote it. Indian undergraduate academic English breaks the AI signature without compromising factual accuracy.

## What this skill includes

- The full ruleset (when to apply, what to write, what to cut)
- Phrasing libraries for Indian student voice
- Forbidden patterns table (em dashes, "Furthermore", three-item parallel lists)
- Calibration ladder by detector score
- Before/after worked example with detector signals annotated

## Installation

### Claude Code (native skills directory)

```bash
git clone https://github.com/zakky8/human-writing.git ~/.claude/skills/human-writing
```

The skill loads automatically. Invoke with:

```
/human-writing
```

or reference it in any conversation where you need to rewrite text against AI detectors.

### OpenClaw / other Claude Code forks

Drop the `SKILL.md` into the fork's skills directory. The frontmatter (`name`, `description`) is read by every Claude Code-compatible runtime.

## Use cases

- College, university, MBA assignments
- Essay submissions where Copyleaks / Turnitin AI is the gate
- Rewriting AI-drafted essays to pass detectors
- Matching Indian English academic register
- Any text that needs to read as human-written without sacrificing the underlying facts

## What this skill does NOT do

- Does not generate content (you provide the facts, it shapes the register)
- Does not work for Western academic register (use a different style guide)
- Does not work for technical documentation (the register is wrong)
- Does not introduce factual errors, wrong dates, or wrong references (those stay correct)

## License

MIT. Use freely, attribution appreciated.

## Credits

Derived from a real Copyleaks reduction case (B.Com Sem VI assignment, Jan-Feb 2026 session). Built and validated by `@zakky8`.
