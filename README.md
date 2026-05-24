# copy-design

A Claude Code skill that crawls any website and generates a comprehensive `DESIGN.md` — a complete design system document with colors, typography, spacing, shadows, and component specs.

## What It Does

Give it a URL, get back a production-quality design system document:

```
/copy-design https://wanderlustapp.io
```

The skill will:
1. Crawl the site with Playwright (headless browser)
2. Extract CSS custom properties, computed styles, colors, fonts, shadows
3. Take desktop + mobile screenshots for visual analysis
4. Generate a hybrid YAML + markdown DESIGN.md

## Output Format

The generated `DESIGN.md` has two parts:

**YAML Frontmatter** — Machine-parseable design tokens:
```yaml
---
colors:
  primary: "#cc785c"
  canvas: "#faf9f5"
typography:
  display-xl:
    fontFamily: "Copernicus, serif"
    fontSize: 64px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
---
```

**Markdown Sections** — Human-readable design documentation:
- Overview & brand atmosphere
- Colors (organized by role)
- Typography hierarchy
- Layout & spacing
- Components (buttons, cards, inputs, nav)
- Do's and Don'ts
- Responsive behavior

## Installation

### Claude Code (recommended)

```bash
# Install to your global skills directory
git clone https://github.com/mengazaa/copy-design.git ~/.claude/skills/copy-design
```

Or download the zip and extract to `~/.claude/skills/copy-design/`.

### Prerequisites

- Claude Code CLI
- Python 3 with Playwright:
  ```bash
  pip install playwright
  playwright install chromium
  ```

## Usage

In Claude Code, just say:
- `/copy-design https://example.com`
- "Copy the design from linear.app"
- "Extract design tokens from this website"

### Options

The skill will ask you:
1. **URL** — which site to crawl
2. **Pages** — homepage only (default) or additional pages
3. **Save path** — where to save (default: `./{domain}-DESIGN.md`)

## Why DESIGN.md?

A DESIGN.md file lets you:
- **Replicate any website's look** by feeding the tokens to AI code generation
- **Maintain design consistency** across a project with a single reference file
- **Learn from great designs** by studying their token systems
- **Hand off to developers** with exact values, not vague descriptions

## License

MIT
