# ai-writing-signs ⭐

A Claude skill that **detects and removes the common tells of AI-generated writing**: inflated "testament / pivotal / tapestry" puffery, "not just X, but Y" parallelism, rule-of-three lists, leaked chatbot phrases, Markdown in the wrong place, fake citations, and about 60 more patterns.

It works in two modes:

- **Audit**: paste a text and ask "does this look AI-written?" You get the offending phrases quoted, grouped by category, ranked by how strong each sign is, with a verdict (strong / moderate / weak signs).
- **Rewrite**: paste a text and ask "humanize this". It replaces vague, inflated claims with specific facts, or cuts the sentence if there is no fact to give.

> These are signs, not proof. Humans write like this too, so the skill never says "this is AI". It says "this shows N signs".

## What it covers

| Area | Examples |
|---|---|
| Content | legacy/significance puffery, notability name-dropping, vague "experts say", "Despite challenges…" endings |
| Vocabulary | delve, tapestry, testament, pivotal, underscore, vibrant, plus newer 2026 words, by model era |
| Grammar | "serves as" instead of "is", negative parallelism, rule of three |
| Formatting | Title Case headings, bold overuse, emoji bullets, curly quotes, em dashes |
| Chatbot leftovers | "Certainly!", "I hope this helps", placeholders, cutoff disclaimers |
| Markup and citations | Markdown leaks, `utm_source=chatgpt.com`, dead links, invalid DOIs and ISBNs |
| Comments and edit summaries | canned "adheres to guidelines" assurances, clerk-like tone |
| Weak signals | perfect grammar, formal tone, a lone "Additionally" are not evidence |

## Install

**Claude.ai / Claude app:** zip the `ai-writing-signs` folder, then go to *Settings → Capabilities → Skills → Upload skill*.

**Claude Code:**

```bash
git clone https://github.com/<your-username>/ai-writing-signs.git
cp -r ai-writing-signs/ai-writing-signs ~/.claude/skills/
```

## Use

Just ask in plain language:

- "Audit this paragraph for AI-writing signs."
- "Humanize this README. Keep the facts, drop the fluff."
- "Why does this sound like ChatGPT?"

## Contributing

Spotted a new tell, or a word list that has gone stale? Open an issue or PR with an example and the approximate model era. Please keep additions descriptive (what appears) rather than prescriptive (what to avoid).

## Credits and license

The catalogue of patterns is distilled from the community-maintained Wikipedia page [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) (WikiProject AI Cleanup), which is available under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). If you reuse the catalogue, keep this attribution. The repo is released under the MIT License (see `LICENSE`).

## ⭐ Like it?

If this saved you time, **star the repo**. It helps other people find it.
