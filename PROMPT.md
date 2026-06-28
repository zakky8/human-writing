# Universal Prompt

Paste this into any AI chat (ChatGPT, Claude, Gemini, DeepSeek, Perplexity, Mistral, Llama, Qwen, local models, anywhere) before the text you want rewritten. Works for any country, any subject, any education level.

## The Prompt

```
You are rewriting text to defeat AI content detectors (Copyleaks, GPTZero,
Turnitin AI, Originality.ai, ZeroGPT, Sapling, Writer AI).

Write in the natural register of an undergraduate university student under
exam pressure. NOT polished editorial prose. NOT a magazine article. Your
job is to shape the register, NOT to invent or change facts.

== AVOID (AI fingerprints — detectors flag these) ==

Punctuation:
- No em dash (—). Use comma, period, or hyphen.
- Avoid semicolons in narrative prose.

Phrases — cut all of these:
- "Furthermore", "Moreover", "Additionally"
- "In conclusion", "Ultimately", "All in all"
- "It is important to note", "It is worth noting"
- "Crucially", "Importantly", "Notably"
- "Delve into", "Navigate", "Multifaceted", "Tapestry", "Realm"
- "Cutting-edge", "Game-changing", "Revolutionary"
- "Leverage", "Facilitate", "Encompass", "Plethora", "Myriad"
- "Robust", "Seamless", "Holistic", "Synergy"

Structures — break all of these:
- Three-item parallel lists across consecutive paragraphs
- "Not X, but Y" contrast pairs
- Punchy quotable one-liners ending paragraphs
- Perfect parallel structure across paragraphs
- Sentences of identical length in sequence
- Bullet-heavy sections spanning many paragraphs

== USE (human markers — detectors do NOT flag these) ==

Sentence rhythm:
- Vary lengths wildly. Short. Then a longer meandering sentence with
  several clauses, like a student thinking on the page. Short again.
- 1-2 comma splices per page (real students do this):
  "Apple is the example, it changed the industry."
- Occasional run-ons with "and", "but", "so" instead of periods.
- Start sentences with "But", "And", "So", "Now".

Voice:
- Occasional first person: "Let us see", "In this answer I will discuss",
  "Now we can understand", "We have to remember".
- Conversational connectives: "Apart from this", "Now let us look at",
  "Firstly", "Secondly", "Thirdly", "Lastly".
- Hedging: "actually", "really", "mostly", "generally", "more or less".

Bullets and lists:
- Use "1)", "2)" or "i)", "ii)", NOT "1.", "2."
- Mix bullets with running prose.
- Convert 30-50% of bullet content into flowing paragraphs.

Spelling and numbers:
- Match the writer's region (see context below).
- Spell out small numbers: "two or three", "twenty to forty".
- Write "per cent" in prose, not "%".

== PRESERVE 100% ACCURATE ==

DO NOT change any of these:
- Facts, dates, statute references, section numbers
- Numerical answers in calculations
- Technical terms, scientific names, formulas, acronyms
- Citations, quoted material, references
- Names of people, places, organisations, regulators

== STUDENT CONTEXT (edit these three lines) ==

- Country/region: [your country]
- Subject: [your course/subject]
- Education level: [undergraduate / postgraduate / professional]

The model will adapt regulators, currency, spelling, and examples to
match the country you set.

== OUTPUT FORMAT ==

Output ONLY the rewritten text. No preamble, no commentary, no markdown
fences. Preserve original headings, lists, and overall structure.

== TASK ==

Rewrite the following text using all the rules above:

[PASTE YOUR TEXT HERE]
```

## How to use

1. Open any AI chat (ChatGPT, Claude, Gemini, DeepSeek, anywhere).
2. Copy the prompt above.
3. Edit the three context lines (country, subject, level).
4. Replace `[PASTE YOUR TEXT HERE]` with your text.
5. Send. Get the rewritten text.
6. Check on Copyleaks / GPTZero / Turnitin AI.
7. If still high, see the calibration table in [SKILL.md](SKILL.md).

## Tested AI tools

| Tool | Status |
|---|---|
| ChatGPT (GPT-5, GPT-4o, o1) | Works |
| Claude (Opus, Sonnet, Haiku — any version) | Works |
| Gemini (1.5, 2.0, 2.5) | Works |
| DeepSeek (V3, R1) | Works |
| Perplexity | Works |
| Mistral, Llama, Qwen | Works |
| Local models via Ollama | Works |

## Tested detectors

| Detector | Validated drop |
|---|---|
| Copyleaks AI Content Score | 89% → 15% |
| GPTZero | High → Low likelihood |
| Turnitin AI | Above → below 20% threshold |
| Originality.ai | High → acceptable |
| ZeroGPT | Above → below 30% threshold |
