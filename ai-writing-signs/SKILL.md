---
name: ai-writing-signs
description: Use when asked to detect, audit, humanize or rewrite text so it avoids common AI-writing tells (puffery, AI vocabulary, negative parallelism, rule of three, Markdown leaks, fake citations).
---

# AI writing signs

A field guide distilled from Wikipedia's "Signs of AI writing" (WP:AISIGNS). Two modes: **audit** (flag tells in a text) and **rewrite** (remove them). Default to rewrite if the user supplies text and asks to "fix", "humanize" or "clean up"; default to audit if they ask "is this AI?" or "what's wrong with this?".

## Ground rules
- These are signs, not proof. Humans use every one of them. Never state that text "is AI-generated"; say it "shows N signs" and name them.
- Weigh signs by strength: unambiguous leaks (chatbot chatter, placeholders, `utm_source=chatgpt.com`, `oaicite`, Markdown in wikitext, invented DOIs) > clusters of AI vocabulary + puffery > single stylistic quirks (em dashes, a lone "Additionally").
- Do not rely on perfect grammar, formal tone, "bland" prose, or unsourced claims as evidence; the guide lists these as ineffective.
- Fixing surface tells is not enough. In rewrite mode, replace vague claims with specific facts; if no specific fact exists, cut the sentence rather than rephrase it.
- Text written before 30 Nov 2022 cannot be AI-generated.
- Vocabulary drifts by model era; check against the era list below, not just one list.

## Audit output
List findings grouped by category, quoting the offending phrase, ranked strongest first, then a one-line verdict ("strong / moderate / weak signs") and the deeper problems to check (unsupported claims, fabricated sources, promotional intent).

## Rewrite method
1. Find the specific fact behind each inflated sentence; state it plainly.
2. Use "is/has" instead of "serves as/boasts".
3. Name the source and what it actually says; drop vague "experts say".
4. Break rule-of-three lists to the real number of items.
5. Vary sentence length naturally; do not swap em dashes for a monotone of commas and periods.
6. Keep the author's facts; never invent details to make text "concrete".

## Catalogue of signs

### Content
1. **Undue emphasis on significance/legacy/trends**: "stands as," "is a testament to," "pivotal/crucial role," "underscores its importance," "evolving landscape," "indelible mark," "deeply rooted," "marks a shift". Applied even to trivial topics; sometimes preceded by a hedge that the subject is minor. In biology: inflated ecosystem ties and conservation talk with no real status.
2. **"Has shaped conversations/debates about…"** often with a triple list.
3. **Undue emphasis on notability/media coverage**: listing outlet types ("independent coverage," "regional media," "trade publications") to prove importance; echoing policy wording; misattributing its own analysis to sources.
4. **Undue emphasis on identification by primary/tertiary sources**: "records list him as…," "his CV identifies…", especially for trivial facts.
5. **Online-presence filler**: "maintains an active social media/digital presence."
6. **Superficial analysis**: trailing "-ing" clauses (highlighting, underscoring, reflecting, fostering, ensuring, contributing to) and "valuable insights", "resonate with"; possibly pinned on a named source that never said it.
7. **Vague connection**: "associated with," "in connection with" instead of stating the real relationship.
8. **Vague attribution / overgeneralization**: "experts argue," "observers note," "industry reports", one or two sources presented as many, non-exhaustive "such as" lists with no basis.
9. **Formulaic challenges/outlook section**: "Despite its… faces challenges… Despite these challenges…", "Future Outlook".
10. **"Awards and recognition"** / other "X and Y" headings.

### Language and grammar
11. **AI vocabulary**: additionally (sentence-initial), align with, boasts, bolstered, crucial, deep dive, delve, emphasizing, enduring, enhance, fostering, garner, highlight (verb), interplay, intricate/intricacies, key, landscape (abstract), meticulous(ly), pivotal, robust, showcase, tapestry (abstract), testament, underscore (verb), valuable, vibrant. One or two is coincidence; a dense cluster is a strong tell. Era hints: 2023 to mid-2024 (delve, tapestry, intricate, meticulous, testament); mid-2024 to mid-2025 (align with, enhance, fostering, showcasing, pivotal); mid-2025 to mid-2026 (emphasizing, highlighting, showcasing + notability/coverage phrasing); mid-2026 on (challenge, clearer, dependable, echoed, leverage, matters, multifaceted, practical, prioritize, quietly, steady, universally; short 8 to 20 word sentences). Grok: causal, empirical, correlate, underscore. A word being overused does not make its synonyms suspect; mind literal senses (e.g. a literal underscore).
12. **Copula avoidance**: "serves as / stands as / marks / represents / features / offers / boasts / maintains" for "is/has"; "refers to" in lead sentences; "began his career as" for "was".
13. **No concrete comparisons** (the "penguin" test): vague "remarkably small," "multifaceted" instead of a direct familiar comparison.
14. **Negative parallelism**: "not only X but also Y", "it's not X, it's Y", "no X, no Y, just Z", and the reversed "Y rather than X".
15. **Titles treated as proper nouns** in leads ("Historic churches of X refers to…").
16. **Rule of three**: triple adjectives/phrases to look comprehensive; stronger where nobody would bother (edit summaries, comments).

### Style and formatting
17. Title Case headings; overuse of **bold** (or stray asterisks); inline-header vertical lists ("**Term**: explanation"); wrong heading levels (H1 repeating the title or several H1s); emoji at the start of headings/list items; curly quotes/apostrophes where straight are expected; em dashes used formulaically, usually spaced (older models; newest models suppress them, which yields uniform commas/periods and loss of punctuation variety).
18. Hourglass structure and evenly sized paragraphs; section summaries ("In summary / In conclusion / Overall") restating the point.
19. Overuse of elegant variation: synonyms swapped in to avoid repeating a word.
20. Underuse of human syntax: simple "is/has" phrases, plain words (wrote, moved, used, tried, died), superlatives ("the first", "the only"), qualifiers/intensifiers (very, perhaps, tends to), and short wordy phrases ("in order to").

### Communication meant for the user
21. Chatbot talk left in: "Certainly!", "Of course!", "I hope this helps", "Would you like…", "let me know", "here is a…", "You're absolutely right!", preambles such as "Claude responded:".
22. **Hedging disclaimers about sources** (mid-2026+): "should be treated as X rather than Y", "the available information does not establish…", "not widely documented", "based on available information", "should not be confused with…"; 2024 to 2025 style: speculative "not publicly available" and "maintains a low profile"; 2023 to 2024 style: "it's important to note".
23. Fill-in-the-blank placeholders: "[Name]", "(Add URL here)", "Evidence to be supplied", `2025-XX-XX` dates, `INSERT_SOURCE_URL`, `example.com/source1`.
24. Instructions to the editor/reader in HTML comments or notes ("verify before publishing", "delete this section", "submission notes").
25. Knowledge-cutoff statements ("as of my last knowledge update") and prompt refusals ("as an AI language model", "I'm sorry"); abrupt cut-offs mid-text.

### Markup leaks
26. Markdown where it does not belong (`**`, `#`, `---`, `[text](url)` reversed or wrong, triple-backtick fences, "wikitext" labels); exposed internals like `contentReference[oaicite:1]`; nonexistent categories/templates; ↩ characters on footnotes.

### Citations
27. Several broken links in a new page; complete citations linking only to a site's homepage (sometimes with a stray trailing underscore); invalid ISBN checksums; DOIs that resolve to unrelated papers; plausible book citations with no page numbers or URL, or pages that do not support the claim; unusual reference-reuse syntax; named references defined but never used; `utm_source=chatgpt.com|openai|copilot.com`, `referrer=grok.com`; outdated access-dates (older models).

### Comments and discussion
28. Misquoted or invented policy shortcuts; maintenance banners transcluded on every mention; long titled sections; downplaying LLM use; asking critics to say what to fix; dismissing provenance questions; clerk/customer-service tone ("carefully reviewed", "apologies for any inconvenience", "please point them out and I will try to resolve them"); passive-aggressive or intention-attacking replies; forgetting the topic of the thread.

### Edit summaries and process language
29. Rigid template summaries; canned compliance assurances ("ensured… adheres to Wikipedia guidelines", "neutral/encyclopedic tone", "verifiability", "clarity, flow"); mentions of what was "preserved/retained/avoided"; over-emphasis on "sourced/verified/independent/peer-reviewed"; itemized parameter/template names and raw markup; "addressed reviewer feedback"; process narration ("after reviewing the available sources", "upon closer analysis"); summary-shaped headings ("Why the reception was mixed", "Key contributions and lasting impact").

### Miscellaneous (context-dependent)
30. Sudden jump to flawless or differently styled writing in one author's history; reviewer "submission statements" in drafts; pre-declined or implausible maintenance templates; canned user pages ("About Me / Let's Connect!" with emoji); mass benign-looking edits to game permissions (use only in one direction, never accuse on this alone); biased or Western-skewed content, hallucinations in low-resource languages; model-specific idiolects (ChatGPT and Grok stress broader context; Gemini and Claude are terser).

### Older-model (historical) tells
Promotional travel-guide prose ("nestled", "in the heart of", "breathtaking", "renowned", "diverse array", "commitment to"), cutoff disclaimers, "In conclusion" endings, refusals, em-dash heaviness, abrupt truncation. Still useful for finding old undetected text.

## Weak or misleading indicators (do not cite alone)
Perfect grammar; mixed casual/formal register; plain "robotic" tone; fancy or academic prose; a single transition word like "Additionally"; unsourced content; correct wikitext; odd stray HTML tags (often tool bugs).

## Source
Based on Wikipedia:Signs of AI writing (community advice page, WikiProject AI Cleanup). It is Wikipedia-focused; some signs (citation, edit-summary, wikitext) apply only there.
