# Claude Skills by Giorris

[![npm version](https://img.shields.io/npm/v/giorris-claude-skills.svg?style=flat-square)](https://www.npmjs.com/package/giorris-claude-skills)
[![npm downloads](https://img.shields.io/npm/dt/giorris-claude-skills.svg?style=flat-square)](https://www.npmjs.com/package/giorris-claude-skills)
[![GitHub license](https://img.shields.io/github/license/cris-achiardi/claude-skills.svg?style=flat-square)](https://github.com/cris-achiardi/claude-skills/blob/main/LICENSE)

Ready-to-use Claude skills for design workflows and spark creativity with AI.

## 📢 Latest Release

**Version 1.8.1** - Security fix for the Figma Component Generator

**Updated skill: figma-component-generator v1.1.0 → v1.1.1.** If you installed this skill before, please update it. Run this in each project where you installed it:

```bash
npx giorris-claude-skills@latest install figma-component-generator --force
```

- **Installed for all your projects?** Check `~/.claude/skills/figma-component-generator/` too. Claude uses that copy instead of the one in your project, so an old copy there keeps the problem. To update it, run the same command from your home folder, or delete the copy.
- **Installed with `/plugin`?** The command above doesn't change that copy. Update the plugin from the `/plugin` menu.

> Updating replaces the skill's whole folder in `.claude/skills/`. If you edited files there, such as `references/figma-typography.md` or `references/figma-icon-library.md`, save a copy first and put your values back afterwards.

- **What was wrong:** a component or layer name written to look like a command could run on your computer while the skill was generating a component. This mattered most with source code or Figma files from people you don't know.
- **What changed:** the skill now tells Claude never to put these names in a shell command. Component names that don't fit the expected pattern are skipped and listed in the report; other text is escaped.

See the [changelog](https://github.com/cris-achiardi/claude-skills/blob/main/CHANGELOG.md) for earlier releases.

**Updating Skills:**
```bash
# Update specific skill
npx giorris-claude-skills@latest install ai-component-metadata --force

# Update all skills
npx giorris-claude-skills@latest --all --force
```

Use the `--force` flag if skills don't automatically update to the latest version as skill version was added recently.

## 🚀 Quick Start

### NPX Installation (Recommended)

The easiest way to install skills is using npx:

```bash
# Interactive mode - select skills from a menu
npx giorris-claude-skills

# Install specific skill
npx giorris-claude-skills install ai-component-metadata

# Install all skills at once
npx giorris-claude-skills --all
```

### Via Claude Code Marketplace

```bash
# Add the marketplace
/plugin marketplace add github:cris-achiardi/claude-skills

# Install by name from marketplace
/plugin install ai-component-metadata@giorris-skills

# Or install directly from GitHub
/plugin install github:cris-achiardi/claude-skills/skills/ai-component-metadata
```

## 📦 Available Skills

### AI Component Metadata
**Category:** Design System
**Version:** 1.0.0

Generate AI-ready metadata for design system components to enable intelligent UI generation. Analyzes component structure and generates structured metadata that helps AI understand when and how to use components correctly.

**Install:**
```bash
npx giorris-claude-skills install ai-component-metadata
```

**Use Cases:**
- Building AI-consumable design systems
- Enabling intelligent UI generation
- Creating component metadata for Storybook
- Integrating with Figma MCP for complete context

**Learn more:** [View Documentation](./skills/ai-component-metadata/)

---

### AI DS Composer
**Category:** Design System
**Version:** 1.0.0

Strategic guide for consuming design system metadata to compose components intelligently. Teaches AI to reason through metadata hierarchically, prioritize component reuse, apply selection criteria, and flag gaps when existing components don't fit requirements.

**Install:**
```bash
/plugin install ai-ds-composer@giorris-skills
```

**Use Cases:**
- Intelligent UI component selection and composition
- Design system component reasoning and reuse
- Understanding hierarchical metadata structures
- Applying anti-pattern rules and selection criteria
- Flagging when custom components are needed

**Learn more:** [View Documentation](./skills/ai-ds-composer/)

---

### Codebase Index
**Category:** Development Tools
**Version:** 1.2.0

Automatically generate relationship and dependency maps for any component-based codebase (React, Vue, Svelte, Astro, Next.js, Angular, Solid). Auto-detects framework and supports TOON format for 30-60% token savings. Creates comprehensive JSON/TOON files mapping component usage, imports, npm dependencies, utilities, CSS, and data queries. Now with React component support for hybrid Astro projects and improved Windows compatibility.

**Install:**
```bash
npx giorris-claude-skills install codebase-index
```

**Use Cases:**
- Indexing codebases for AI context
- Mapping component relationships and dependencies
- Documenting architecture automatically
- Understanding unfamiliar projects quickly
- Reducing token usage in AI conversations (30-60% with TOON format)
- Generating up-to-date codebase documentation

**Learn more:** [View Documentation](./skills/codebase-index/)

---

### Figma Variables Generator
**Category:** Design System
**Version:** 1.1.0

Generate JSON files for creating Figma variable collections from text descriptions or design token data. Converts design tokens (colors, spacing, typography, etc.) into Figma variables format with support for multiple modes (Light/Dark), code syntax definitions, variable references/aliases, and hierarchical organization. Now with update preservation and JSON reformatting capabilities.

**✨ New in v1.1.0:**
- Fixed variable types to match Figma's actual API (4 types only: color, number, string, boolean)
- Update existing collections while preserving names and structure
- Reformat messy plugin-generated JSON for better readability
- Enhanced documentation with detailed examples

**Install:**
```bash
npx giorris-claude-skills install figma-variables-generator
```

**Use Cases:**
- Creating Figma variable collections from design tokens
- Converting existing design systems to Figma variables
- Updating existing variable collections without creating duplicates
- Reformatting messy plugin-generated JSON for readability
- Generating multi-mode color schemes (Light/Dark themes)
- Setting up design token systems with proper references
- Converting CSS/code tokens to Figma format
- Automating design system setup in Figma

**Learn more:** [View Documentation](./skills/figma-variables-generator/)

---

### Figma Component Generator
**Category:** Design System
**Version:** 1.1.1

Generate Figma component sets from source code using the figma-cli tool. Reads React/CSS/metadata source files and produces properly structured Figma components with variants, variable bindings, icon instances, and text styles.

**Key Features:**
- Automatic CSS token to Figma variable mapping
- Component classification (Visual / Layout wrapper / Compositional) with a clarity checkpoint for layout wrappers
- Atomic dependency resolution: reuse existing component sets via `createInstance()` instead of redrawing as raw frames
- Optional `figma-map.json` lookup table for fast direct-ID dependency resolution
- Floating overlay handling for popovers, dropdowns, tooltips (trigger + overlay split)
- Slots split into Pattern A (instance-filled) and Pattern B (frame-filled)
- Lucide icon library integration with per-variant recoloring
- Figma text style application (not hardcoded fonts)
- Modular rules for nested components, slots, sizing modes, atomic dependencies, floating overlays
- Project-specific configuration via template reference files

**Install:**
```bash
npx giorris-claude-skills install figma-component-generator
```

**Use Cases:**
- Generating Figma components from React/CSS source code
- Keeping Figma libraries in sync with code-based design systems
- Batch-creating component variants with proper variable bindings
- Building nested component architectures (sub-components + slots)

**Requires:** [figma-cli](https://github.com/silships/figma-cli) installed locally

**Learn more:** [View Documentation](./skills/figma-component-generator/)

---

### Spec Ideation Framework
**Category:** Workflow
**Version:** 1.0.0

Structured framework for working with AI to transform vague ideas into clear, documented specifications through conscious decision-making. Uses a three-phase process: Expansion, Contraction, and Documentation.

**Install:**
```bash
npx giorris-claude-skills install spec-ideation
```

**Use Cases:**
- Planning complex features or projects
- Making design decisions with AI assistance
- Creating specifications from rough ideas
- Structured problem-solving and ideation

**Learn more:** [View Documentation](./skills/spec-ideation/)

---

### Crazy 8's (Solo Version)
**Category:** Workflow
**Version:** 1.0.0

Solo rapid ideation method based on Google Design Sprint Crazy 8's exercise. Generates 8 distinct solution ideas in 8 minutes through rapid-fire ideation or sketch documentation. Includes creativity warm-up questions, built-in timer, optional creative constraints, and generates visual HTML/CSS prototypes.

**Install:**
```bash
npx giorris-claude-skills install crazy-8s
```

**Use Cases:**
- Rapid solo ideation for design challenges
- Exploring multiple solution directions quickly
- Pushing beyond first obvious ideas
- Generating variety before converging on solutions

**Learn more:** [View Documentation](./skills/crazy-8s/)

---

### Problem Mapping
**Category:** Workflow
**Version:** 1.0.0

Foundational problem framing for design sprints and product strategy. Based on Google Design Sprint "Understand" phase methodology. Creates structured problem map documents that establish shared understanding before ideation - defining problem statements, identifying users/stakeholders, setting success criteria, and documenting constraints.

**Install:**
```bash
npx giorris-claude-skills install problem-mapping
```

**Use Cases:**
- Framing design challenges before solution generation
- Establishing shared team understanding
- Documenting goals, constraints, and assumptions
- Foundation for HMW exercises and design sprints

**Learn more:** [View Documentation](./skills/problem-mapping/)

---

## 🌐 Browse Online

Visit **[giorris.dev/skills](https://www.giorris.dev/skills)** to:
- Browse skills with code previews
- View detailed documentation
- See usage examples
- Copy installation commands

## 🛠️ What are Claude Code Skills?

Skills are reusable prompts and workflows that extend Claude Code's capabilities. They help you:
- Standardize common workflows
- Share best practices across projects
- Enable specialized AI behaviors
- Build domain-specific AI assistants

Learn more about [Claude Code Skills](https://docs.claude.com/en/docs/claude-code/skills).

## 📖 Skill Structure

Each skill in this marketplace follows a consistent structure:

```
skills/
└── skill-name/
    ├── SKILL.md           # Main skill documentation
    ├── LICENSE.txt        # MIT License
    ├── references/        # Additional documentation
    │   └── EXAMPLES.md
    ├── assets/            # Templates and examples
    │   └── template.tsx
    └── scripts/           # Optional utility scripts
        └── helper.py
```

## 🤝 Contributing

While these skills are primarily maintained by Cristian Morales, suggestions and improvements are welcome!

### Reporting Issues
Found a bug or have a suggestion? [Open an issue](https://github.com/cris-achiardi/claude-skills/issues)

### Proposing Improvements
Have an idea to enhance a skill? Feel free to:
1. Fork the repository
2. Make your improvements
3. Submit a pull request with a clear description

## 📜 License

All skills in this marketplace are licensed under the MIT License. See individual skill directories for specific license files.

Copyright © 2025 Cristian Morales

## 🔗 Links

- **Website:** [giorris.dev](https://giorris.dev)
- **Skills Catalog:** [giorris.dev/skills](https://www.giorris.dev/skills)
- **GitHub:** [@cris-achiardi](https://github.com/cris-achiardi)
- **LinkedIn:** [Cristian Morales Achiardi](https://www.linkedin.com/in/cristian-morales-achiardi/)
- **YouTube:** [@giongiorris](https://www.youtube.com/@giongiorris)

## 💬 Support

- **Documentation:** [giorris.dev/skills](https://giorris.dev/skills)
- **Issues:** [GitHub Issues](https://github.com/cris-achiardi/claude-skills/issues)
- **Contact:** crmorales.achiardi@gmail.com

---

#### ⭐ Found this useful? Give us a heart to support the project!

[![Buy Me A Coffee](https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=&slug=giorris&button_colour=5146e6&font_colour=ffffff&font_family=Comic&outline_colour=ffffff&coffee_colour=FFDD00)](https://www.buymeacoffee.com/giorris)
