# Ecommerce Creative Skills

A collection of AI agent skills for generating high-quality ecommerce creatives — landing pages, ad images, and marketing assets.

## Available Skills

### ecommerce-creative

Generate conversion-optimized landing pages for ecommerce brands. The agent reads from a living context directory (brand info, products, copy, assets) and applies proven LP patterns to produce ready-to-deploy pages.

**Use when:**
- "Generate a landing page for [product]"
- "Create an LP for this ad angle"
- "Build a product page"
- "Make a landing page from this brief"

**Context inputs:**
- Brand identity (voice, colors, fonts, guidelines)
- Product catalog (info, pricing, USPs, testimonials)
- Copy bank (approved headlines, CTAs, ad angles)
- Asset inventory (image URLs, usage guidelines)
- Raw documents (youtube transcripts, competitor pages)

**Output:**
- Standalone HTML landing page
- Mobile responsive
- Optimized for conversion

## Installation

```bash
# Claude Code
cp -r skills/ecommerce-creative ~/.claude/skills/

# OpenClaw
cp -r skills/ecommerce-creative ~/.agents/skills/
```

## Skill Structure

Each skill contains:
- `SKILL.md` — Instructions for the agent
- `references/` — Static best practices and patterns
- `context/` — Living knowledge base (user-populated)
- `scripts/` — Helper scripts (optional)

## License

MIT
