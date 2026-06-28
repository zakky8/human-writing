# human-writing

> Reescribe texto generado por IA para que pase los detectores de contenido IA. Funciona con cualquier herramienta de IA, cualquier país, cualquier asignatura.

<p align="center">
  <img src="https://img.shields.io/badge/Copyleaks-89%25%20%E2%86%92%2015%25-success" alt="Caída del puntaje de Copyleaks">
  <img src="https://img.shields.io/badge/License-MIT-blue" alt="Licencia MIT">
  <img src="https://img.shields.io/badge/works%20with-Any%20AI-orange" alt="Compatible con cualquier IA">
</p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">中文</a> ·
  <b>Español</b> ·
  <a href="README.ar.md">العربية</a> ·
  <a href="README.fr.md">Français</a>
</p>

---

## Qué hace

Vence a los detectores de contenido IA (Copyleaks, GPTZero, Turnitin AI, Originality.ai, ZeroGPT) en trabajos académicos. Reescribe la prosa pulida de la IA en el registro natural de un estudiante universitario real. Los hechos, fechas, cálculos y citas se mantienen 100% precisos.

**Resultado validado en un trabajo universitario real:**

| Versión | Puntaje de IA en Copyleaks |
|---|---|
| Prosa pulida por IA | **89%** |
| Después de aplicar esto | **15%** |

## Cómo funciona

Los detectores de IA evalúan el texto según dos métricas: **perplejidad** (qué tan predecible es) y **ráfaga** (la variación en el ritmo de las oraciones). El inglés editorial pulido obtiene puntaje bajo en ambas, incluso cuando lo escriben humanos. El inglés de un estudiante universitario en condiciones de examen rompe la firma de IA con ritmo irregular, conectores conversacionales y omisiones naturales de artículos. La técnica está codificada en un solo prompt que cualquiera puede pegar en cualquier IA.

## Inicio rápido

### Opción 1 — Prompt universal (cualquier IA)

Abre [PROMPT.md](PROMPT.md). Copia el bloque del prompt. Pégalo en ChatGPT, Claude, Gemini, DeepSeek o cualquier chat de IA. Edita las tres líneas de contexto (tu país, asignatura, nivel). Pega tu texto. Listo.

### Opción 2 — Skill de Claude Code

```bash
git clone https://github.com/zakky8/human-writing.git ~/.claude/skills/human-writing
```

La skill carga automáticamente. Invócala con `/human-writing` o haz referencia a ella en cualquier conversación.

### Opción 3 — Otros runtimes compatibles con Claude Code (OpenClaw, etc.)

Coloca `SKILL.md` en el directorio de skills de tu runtime. El frontmatter es leído por todo runtime compatible con Claude Code.

## Contenido del repositorio

| Archivo | Propósito |
|---|---|
| [PROMPT.md](PROMPT.md) | Prompt universal pegable en cualquier IA |
| [SKILL.md](SKILL.md) | Reglas completas con escalera de calibración y ejemplos |
| [LICENSE](LICENSE) | MIT |

## Lo que NO hace

- No genera contenido (tú aportas el texto, esto da forma al registro)
- No introduce errores de hechos, fechas equivocadas ni cálculos erróneos
- No funciona para documentación técnica ni comentarios de código
- No sirve para pulido editorial formal (es el objetivo opuesto)

## Herramientas de IA probadas

ChatGPT (GPT-5, GPT-4o, o1), Claude (Opus, Sonnet, Haiku), Gemini (1.5, 2.0, 2.5), DeepSeek (V3, R1), Perplexity, Mistral, Llama, Qwen, modelos locales vía Ollama.

## Detectores probados

Copyleaks, GPTZero, Turnitin AI, Originality.ai, ZeroGPT, Sapling, Writer AI.

## Licencia

MIT. Úsalo libremente. Se agradece la atribución.

## Créditos

Construido y validado por [@zakky8](https://github.com/zakky8) en un caso real de reducción de puntaje de Copyleaks en la universidad.
