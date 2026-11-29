# de-ai-web-design

Claude Code skill (plugin) that audits a finished web page for generic AI-generated design tells and copy clichés and removes them, keeping the site's existing look, layout, brand and SEO unchanged.

## Install

### npx (recommended)

Requires [Node.js](https://nodejs.org). Run in a terminal:

```
npx skills add klincaaa/de-ai-web-design
```

Install for all projects (user-level) instead of the current one:

```
npx skills add klincaaa/de-ai-web-design -g
```

### Claude Code (plugin)

Inside Claude Code, run:

```
/plugin marketplace add klincaaa/de-ai-web-design
/plugin install de-ai-web-design@de-ai-web-design
```

Or from a terminal:

```
claude plugin marketplace add klincaaa/de-ai-web-design
claude plugin install de-ai-web-design@de-ai-web-design
```

### Skill only (one command)

macOS / Linux:

```bash
mkdir -p ~/.claude/skills/de-ai-web-design && curl -fsSL https://raw.githubusercontent.com/klincaaa/de-ai-web-design/main/skills/de-ai-web-design/SKILL.md -o ~/.claude/skills/de-ai-web-design/SKILL.md
```

Windows (PowerShell):

```powershell
$d="$HOME\.claude\skills\de-ai-web-design"; New-Item -ItemType Directory -Force $d | Out-Null; Invoke-WebRequest https://raw.githubusercontent.com/klincaaa/de-ai-web-design/main/skills/de-ai-web-design/SKILL.md -OutFile "$d\SKILL.md"
```

## Usage

Ask Claude to "de-AI" a page, or run `/de-ai-web-design`.

## Structure

```
.claude-plugin/plugin.json
.claude-plugin/marketplace.json
skills/de-ai-web-design/SKILL.md
```
