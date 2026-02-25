# AGENTS.md

This file provides guidance to AI coding agents working with this repository.

## Repository Overview

A collection of skills for AI agents focused on ecommerce creative generation — landing pages, ad creatives, and marketing assets.

## Skill Structure

```
skills/
  {skill-name}/
    SKILL.md              # Required: skill definition and instructions
    references/           # Static best practices and patterns
    context/              # Living knowledge base — populated by the user
      brand.md            # Brand voice, colors, guidelines
      products.md         # Product info, pricing, USPs
      copy-bank.md        # Approved copy, headlines, angles
      assets.md           # Image URLs, asset inventory
      documents/          # Raw inputs (transcripts, competitor pages, etc.)
    scripts/              # Helper scripts (optional)
```

### How It Works

- **references/** — Static knowledge the agent uses for structural best practices (LP patterns, conversion rules). Authored by the skill creator.
- **context/** — Living input directory populated by the user. The agent reads from here before generating any output to ensure brand consistency and quality.
- **SKILL.md** — Instructions telling the agent what to do, when to read context, and how to produce output.

### Creating Context

When adding brand knowledge, product info, or raw documents:

1. Place structured info in the appropriate `context/*.md` file
2. Drop raw inputs (transcripts, scraped pages) into `context/documents/`
3. The agent will synthesize from all context files before generating

### Naming Conventions

- **Skill directory**: `kebab-case`
- **SKILL.md**: Always uppercase, always this exact filename
- **Context files**: `kebab-case.md`
- **Scripts**: `kebab-case.sh`
