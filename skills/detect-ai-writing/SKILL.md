---
name: detect-ai-writing
description: Audit text, drafts, articles, or comments for patterns and indicators typical of AI chatbots and Large Language Models (LLMs), based on Wikipedia's "Signs of AI writing" (WP:AISIGNS) field guide. Use when asked to check text for AI tells, audit a draft for LLM-generated prose, or identify AI formatting/citation artifacts.
---

# AI Writing & Formatting Audit (`detect-ai-writing`)

## Overview & Core Principles
This skill evaluates text against empirically observed writing, structural, and formatting conventions typical of Large Language Models (LLMs) such as ChatGPT, Claude, Gemini, and Grok.

- **Descriptive, Not Prescriptive:** Patterns identified here are *indicators* of potential AI involvement, not conclusive proof. Because LLMs are trained on human writing, human authors—especially non-native speakers, technical writers, or editors following style guides—can naturally exhibit some of these traits.
- **Look Beyond Surface Tells:** Surface tells (e.g., vocabulary quirks, Markdown residue) often point to deeper substantive issues such as hallucinated references, original synthesis, puffery, or vague attributions.
- **Filter Out False Positives:** Avoid flagging text based solely on ineffective indicators (see Section 5).

---

## Evaluation Workflow

When auditing a piece of text, systematically scan across four signal tiers—from unambiguous artifacts to subtle linguistic patterns—while applying false-positive filters.

### Tier 1: Unambiguous & High-Confidence Artifacts
Check first for technical, structural, or conversational leaks that rarely occur in organic human editing:

1. **Chatbot Communication Leaks (`WP:COLLABCOMM`):**
   - Conversational preambles or sign-offs left in the text (e.g., *"Certainly!"*, *"Of course!"*, *"I hope this helps"*, *"Here is a Wikipedia-style article..."*, *"Would you like me to..."*, *"Let me know if you need..."*).
   - Customer-service-style phrasing in talk/review comments (e.g., *"I have carefully reviewed..."*, *"apologize for any inconvenience..."*).
2. **Placeholder & Template Residue (`WP:AIPLACEHOLDER`):**
   - Unfilled fill-in-the-blank templates (e.g., `[Entertainer's Name]`, `[Year]`, `INSERT_SOURCE_URL_HERE`, `https://example.com/source1`).
   - Placeholder dates in citations (e.g., `access-date=2025-XX-XX` or `2026-xx-xx`).
   - Pre-placed or contradictory maintenance tags (e.g., submitting a new draft that already contains `{{AfC submission|d}}`).
   - AI-generated reviewer notes or submission statements defending notability directly inside the draft.
3. **Markup & Formatting Bugs:**
   - Raw Markdown syntax mixed into non-Markdown environments (e.g., `**bold**` asterisks, `#` headings, `[text](url)` links, `---` dividers, or triple backtick ```` ```wikitext ```` wrappers).
   - Exposed internal citation/UI tokens (e.g., `contentReference[oaicite:1]`, footnote return arrows `↩`).
   - Tracking parameters appended to source URLs (`?utm_source=chatgpt.com`, `?utm_source=openai`, `?utm_source=copilot.com`, `?referrer=grok.com`).
4. **Citation & Reference Anomalies (`WP:AIFICTREF`):**
   - Hallucinated or dead external URLs absent from web archives.
   - Invalid ISBN checksums or DOIs that fail to resolve or lead to completely unrelated papers.
   - List-defined references (`<references>`) declared at the bottom but never cited inline, or broken reference reuse syntax.
   - Book citations lacking page numbers or citing real books for claims that do not appear in the text.

---

### Tier 2: Content Framing & Rhetorical Patterns
Evaluate how the text frames significance, sources, and relationships:

1. **Undue Emphasis on Significance & Legacy (`WP:AILEGACY`):**
   - Puffing up mundane details by tying them to sweeping historical or cultural trends.
   - *Tells:* *"stands/serves as a testament/reminder"*, *"plays a crucial/pivotal/vital/key role"*, *"underscores/highlights its importance"*, *"reflects broader trends"*, *"symbolizing its enduring legacy"*, *"setting the stage for"*, *"evolving landscape"*, *"indelible mark"*, *"deeply rooted"*, *"forms part of the wider..."*.
2. **Claims of Shaping Broader Discussions (`WP:ITSHAPESDISCUSSIONS`):**
   - Situating a subject amid vague public debates or philosophical reflections.
   - *Tells:* *"has shaped conversations/discussions/debate about..."*, *"prompted broader reflection on..."*, *"raising philosophical questions about X, Y, and Z"*.
3. **Over-Emphasis on Notability & Source Identification (`WP:AIATTR`, `WP:AIIDENTIFY`):**
   - Hitting the reader over the head with meta-descriptions of sources rather than summarizing facts (e.g., *"extensively documented across major national and regional media networks..."*, *"independent coverage"*).
   - Stilted reliance on primary/tertiary records (e.g., *"Databases/records/filings identify [Subject] as..."*, *"His institutional curriculum vitae also lists..."*).
   - Formulaic notes on social media (e.g., *"maintains an active/strong digital presence"*).
4. **Hedging Disclaimers & Corrective Framings (`WP:AIDISCLAIMER`):**
   - Filling knowledge gaps by announcing that details are scarce or private (e.g., *"While specific details are limited/not publicly available..."*, *"maintains a low profile"*).
   - Mid-2026+ corrective framings: *"should be treated/presented as [symbolic/speculative] rather than [definitive]"*, *"available information does not by itself establish..."*, or unprompted *"should not be confused with..."* disclaimers.
5. **Vague Expressions of Connection (`WP:AICONNECT`):**
   - Avoiding direct verbs in favor of vague association (e.g., writing *"was associated with leadership of ExampleCorp"* or *"connected with science education"* instead of *"was CEO of"* or *"taught science"*).
6. **Superficial Participial Analyses (`WP:SUPERFICIAL`):**
   - Tacking `-ing` clauses onto the end of factual sentences to inject unattributed interpretation (e.g., *"...highlighting the label's marketing strategy"*, *"...fostering a vibrant community"*, *"...ensuring long-term resilience"*).
7. **Formulaic Structures & Outlines (`WP:FACESCHALLENGES`):**
   - Rigidly templated sections such as **"Awards and recognition"** or **"Challenges and future prospects"**.
   - Paragraphs following the exact arc: *"Despite its [positive traits], [Subject] faces several challenges... However, ongoing initiatives aim to..."*
   - Inline-header vertical bullet lists (`- **Feature Name**: Description...`) and emoji-prefixed headings.

---

### Tier 3: Lexical & Syntactic Signatures
Scan for statistical word preferences and sentence structures characteristic of LLMs:

1. **High-Density "AI Vocabulary" (`WP:AIVOCAB`):**
   - A single instance may be coincidental, but clustering multiple terms from this lexicon is a strong signal:
     - *Classic/2023–2025 Cluster:* `delve`, `tapestry`, `testament`, `vibrant`, `intricate`/`intricacies`, `pivotal`, `crucial`, `underscore` (verb), `showcase`, `foster`/`fostering`, `garner`, `bolstered`, `interplay`, `landscape` (abstract), `meticulously`, `enduring`, `boasts`, `align with`, `enhance`, `highlighting`, `emphasizing`, `Additionally` (sentence-initial).
     - *2026+ Cluster:* `multifaceted`, `leverage`, `prioritize`, `clearer`, `dependable`, `echoed`, `quietly`, `steady`, `universally`, `practical`, `matters` (paired with uniform, clipped 8–20 word sentences).
     - *Model-Specific Quirks:* Grok frequently overuses pseudo-scientific terms (`causal`, `empirical`, `correlate`, `underscore`).
2. **Avoidance of Simple Copulatives (`WP:AINOCOPULA`):**
   - Replacing simple *"is"*, *"are"*, or *"has"* with inflated verbs: *"serves as"*, *"stands as"*, *"functions as"*, *"operates as"*, *"marks"*, *"represents"*, *"boasts"*, *"features"*, *"offers"*, or *"refers to"* (especially in opening definitions of non-proper-noun topics).
3. **Negative Parallelisms (`WP:AIPARALLEL`):**
   - Overuse of rhetorical contrasts to sound insightful:
     - *"Not only X, but also Y"* / *"It is not just X, it's Y"*
     - *"Not X, but Y"* / *"No X, no Y, just Z"*
     - *"Y rather than X"* (particularly common in newer models).
4. **Compulsive Rule of Three (`WP:RO3`):**
   - Grouping adjectives, nouns, or clauses into rhythmic triplets (*"authenticity, consent, and dignity"*; *"modern aesthetics, contemporary values, and digital animation"*), especially in low-effort contexts like edit summaries.
5. **Punctuation Extremes (`WP:AIDASH`):**
   - *2022–Mid-2026 Models:* Overuse of em dashes (`—`), especially spaced em dashes (` — `), to punch up clauses.
   - *Late-2026+ Models:* Complete absence of em dashes, semicolons, or parentheses, resulting in monotonous reliance on short sentences with only periods and commas.
6. **Procedural Edit Summaries (`WP:AISUMMARY`):**
   - Edit summaries that read like a compliance checklist: citing adherence to guidelines (*"ensured neutral and encyclopedic tone"*), explicitly noting what was *not* changed (*"while preserving original structure and technical details"*), or emphasizing that *"sourced/verified content"* was added.

---

### Tier 4: Human Writing Counter-Indicators (`WP:HUMANSIGNS`)
Before concluding text is AI-generated, check for traits that LLMs statistically avoid:
- Simple *"is/has"* constructions (*"there is a"*, *"it has a"*).
- Plain verbs instead of stiff synonyms (*"wrote"* vs. *"authored"*, *"used"* vs. *"utilized"*, *"died"* vs. *"passed away"*).
- Direct superlatives or definitive claims (*"one of the best"*, *"is the only"*, *"was the first"*).
- Casual qualifiers and wordy human fillers (*"very"*, *"perhaps"*, *"tends to"*, *"the fact that"*, *"in order to"*).
- Text verified via page history to predate **November 30, 2022**.

---

### Tier 5: Ineffective Indicators (Do NOT Flag Alone)
Never use the following as standalone evidence of AI writing:
- **Perfect grammar or formal/academic tone** (skilled human writers write cleanly).
- **Mixed formal and casual registers** (common among technical specialists, neurodivergent writers, or multi-author wikis).
- **Isolated transition words** (e.g., a single *"Additionally"* or *"Consequently"*).
- **Unsourced text** (humans routinely omit citations; modern RAG-enabled chatbots usually include them).
- **VisualEditor/Translation tool glitches** (e.g., stray `<span>` tags or split italics like `''Title i''s`).
- **Automated AI detector scores** (tools like GPTZero/Pangram have non-trivial false-positive rates and are easily fooled by paraphrasing).

---

## Output Format

Present your audit in a structured, objective report:

1. **Overall Assessment:** State the likelihood level (**Low**, **Moderate**, **High**, or **Near-Certain** due to unambiguous artifacts) along with a brief 1–2 sentence summary explaining why.
2. **Detected Indicators (Grouped by Tier):**
   - List each identified pattern by name.
   - Quote the exact phrase(s) from the text.
   - Briefly explain why the pattern is notable and whether it points to deeper issues (e.g., synthesis, puffery, unverified claims).
3. **Human Counter-Indicators & Nuance:** Note any signs of organic human writing or alternative explanations (e.g., non-native English patterns, PR copy, or style-guide adherence) to prevent false positives.
4. **Actionable Recommendations:** Provide concrete steps to remediate the underlying issues (e.g., *"Replace participial editorializing with attributed facts"*, *"Verify whether the cited page supports the claim"*, *"Simplify copulative phrasing"*).
