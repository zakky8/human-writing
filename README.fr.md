# human-writing

> Réécrit le texte généré par IA pour qu'il passe les détecteurs de contenu IA. Fonctionne avec n'importe quelle IA, n'importe quel pays, n'importe quelle matière.

<p align="center">
  <img src="https://img.shields.io/badge/Copyleaks-89%25%20%E2%86%92%2015%25-success" alt="Baisse du score Copyleaks">
  <img src="https://img.shields.io/badge/License-MIT-blue" alt="Licence MIT">
  <img src="https://img.shields.io/badge/works%20with-Any%20AI-orange" alt="Compatible avec toute IA">
</p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">中文</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.ar.md">العربية</a> ·
  <b>Français</b>
</p>

---

## Ce que ça fait

Vainc les détecteurs de contenu IA (Copyleaks, GPTZero, Turnitin AI, Originality.ai, ZeroGPT) sur les devoirs académiques. Réécrit la prose polie générée par l'IA dans le registre naturel d'un véritable étudiant de premier cycle. Les faits, dates, calculs et citations restent précis à 100 %.

**Résultat validé sur un vrai devoir universitaire :**

| Version | Score IA Copyleaks |
|---|---|
| Prose polie par IA | **89 %** |
| Après application | **15 %** |

## Comment ça marche

Les détecteurs d'IA jugent le texte selon deux mesures : la **perplexité** (à quel point chaque mot est prévisible) et la **rafale** (la variation du rythme des phrases). L'anglais éditorial poli obtient un score faible sur les deux, même quand un humain l'écrit. L'anglais d'un étudiant universitaire sous pression d'examen casse la signature IA grâce à un rythme inégal, des connecteurs conversationnels et des omissions naturelles d'articles. La technique est encodée dans un seul prompt que n'importe qui peut coller dans n'importe quelle IA.

## Démarrage rapide

### Option 1 — Prompt universel (toute IA)

Ouvrez [PROMPT.md](PROMPT.md). Copiez le bloc de prompt. Collez-le dans ChatGPT, Claude, Gemini, DeepSeek ou n'importe quel chat IA. Modifiez les trois lignes de contexte (pays, matière, niveau). Collez votre texte. C'est fait.

### Option 2 — Skill Claude Code

```bash
git clone https://github.com/zakky8/human-writing.git ~/.claude/skills/human-writing
```

La skill se charge automatiquement. Appelez-la avec `/human-writing` ou référencez-la dans n'importe quelle conversation.

### Option 3 — Autres runtimes compatibles Claude Code (OpenClaw, etc.)

Placez `SKILL.md` dans le dossier skills du runtime. Le frontmatter est lu par tout runtime compatible Claude Code.

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| [PROMPT.md](PROMPT.md) | Prompt universel à coller dans n'importe quelle IA |
| [SKILL.md](SKILL.md) | Règles complètes avec échelle de calibrage et exemples |
| [LICENSE](LICENSE) | MIT |

## Ce que ça ne fait PAS

- Ne génère pas de contenu (vous fournissez le source, l'outil façonne le registre)
- N'introduit pas d'erreurs factuelles, de dates ou de calculs erronés
- Ne fonctionne pas pour la documentation technique ni les commentaires de code
- Ne fonctionne pas pour la finition éditoriale formelle (c'est l'objectif inverse)

## Outils IA testés

ChatGPT (GPT-5, GPT-4o, o1), Claude (Opus, Sonnet, Haiku), Gemini (1.5, 2.0, 2.5), DeepSeek (V3, R1), Perplexity, Mistral, Llama, Qwen, modèles locaux via Ollama.

## Détecteurs testés

Copyleaks, GPTZero, Turnitin AI, Originality.ai, ZeroGPT, Sapling, Writer AI.

## Licence

MIT. Utilisation libre. L'attribution est appréciée.

## Crédits

Conçu et validé par [@zakky8](https://github.com/zakky8) sur un cas réel de réduction de score Copyleaks à l'université.
