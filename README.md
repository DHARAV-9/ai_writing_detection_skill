# ai_writing_detection_skill
An Agent Skill (SKILL.md) to help AI assistants detect AI-generated text patterns and improve human tone.
# AI Writing Detection Skill (`detect-ai-writing`)

An [Agent Skill](https://agentskills.io) (`SKILL.md`) that equips AI coding assistants and LLM agents (such as GitHub Copilot, Claude Code, Cursor, and VS Code) to audit text, drafts, articles, and comments for indicators of AI-generated prose.

Built on empirical patterns documented in Wikipedia's **[Signs of AI writing](https://wikipedia.org)** (`WP:AISIGNS`) field guide, this skill goes beyond surface-level vocabulary checks to catch structural tells, rhetorical framing, citation anomalies, and formatting residue—while filtering out common false positives.

# What It Evaluates

The skill organizes detection into five structured tiers:

1. Tier 1: Unambiguous & High-Confidence Artifacts** — Chatbot conversational leaks (`WP:COLLABCOMM`), unfilled placeholders (`WP:AIPLACEHOLDER`), raw Markdown/UI residue, UTM tracking tags, and hallucinated or broken references (`WP:AIFICTREF`).
2. Tier 2: Content Framing & Rhetorical Patterns** — Undue emphasis on legacy/significance (`WP:AILEGACY`), vague claims of shaping discussions, hedging disclaimers, superficial `-ing` participial analyses (`WP:SUPERFICIAL`), and formulaic outlines (`WP:FACESCHALLENGES`).
3. Tier 3: Lexical & Syntactic Signatures** — High-density AI vocabulary clusters across model generations (`WP:AIVOCAB`), avoidance of simple *"is/has"* verbs (`WP:AINOCOPULA`), negative parallelisms (`WP:AIPARALLEL`), compulsive triplets (`WP:RO3`), and punctuation extremes (`WP:AIDASH`).
4. Tier 4: Human Writing Counter-Indicators** — Checks for organic human patterns (`WP:HUMANSIGNS`) such as plain verbs, casual qualifiers, and pre-November 2022 provenance.
5. Tier 5: False-Positive Guardrails** — Prevents flagging text based solely on clean grammar, isolated transition words, or unreliable third-party AI detector scores.

# Repository Structure

text
ai-writing-detection-skill/
├── README.md
└── skills/
    └── detect-ai-writing/
        └── SKILL.md


#Installation

# Using the Skills CLI
Run the following command in your terminal to install the skill directly into your AI agent environment:

```bash
npx skills add DHARAV-9/ai-writing-detection-skill --skill detect-ai-writing
```

# Manual Installation
1. Copy the `skills/detect-ai-writing/` folder into your project or global skills directory:
   - *Project-level:** `.github/skills/detect-ai-writing/` or `.claude/skills/detect-ai-writing/`
   - *Global (User-level):* `~/.claude/skills/detect-ai-writing/` or `~/.copilot/skills/detect-ai-writing/`
2. Ensure the file is named `SKILL.md` (uppercase).

# Usage Examples

Once installed, ask your AI assistant to audit any piece of writing:

- *"Use `detect-ai-writing` to audit this draft article for LLM tells."*
- *"Check these pull request comments for AI-generated phrasing or formatting artifacts."*
- *"Review this text for signs of AI writing and suggest concrete human edits."*

# Sample Output Structure
The skill produces a structured, objective report containing:
1. *Overall Assessment** (`Low`, `Moderate`, `High`, or `Near-Certain` likelihood with summary)
2. *Detected Indicators** (grouped by tier with exact quotes and explanations)
3. *Human Counter-Indicators & Nuance** (to prevent false positives)
4. *Actionable Recommendations** (concrete edits to fix underlying prose or citation issues)

# Attribution & License

- Evaluation framework adapted from the community-maintained [Wikipedia:Signs of AI writing](https://wikipedia.org) guide (CC BY-SA 4.0).
- Repository licensed under **MIT** (or CC BY-SA 4.0).
