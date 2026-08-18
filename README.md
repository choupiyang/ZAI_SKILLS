

# ZAI_SKILLS - Claude Code Skills Collection

A comprehensive collection of 48+ Claude Code skills for AI-powered development, content creation, and automation.

## 🚀 Quick Start

### Install a Skill

```bash
# Clone this repository to your skills directory
git clone https://github.com/choupiyang/ZAI_SKILLS.git ~/.claude/skills/ZAI_SKILLS
# Or copy individual skills to ~/.claude/skills/
```

### Available Skills

### 🤖 AI Core Skills

| Skill | Description | Command |
|-------|-------------|---------|
| **LLM** | Chat completions with z-ai-web-dev-sdk, multi-turn conversations | `/LLM` |
| **VLM** | Vision-based AI chat with image/video understanding | `/VLM` |
| **ASR** | Speech-to-text transcription | `/ASR` |
| **TTS** | Text-to-speech with multiple voices | `/TTS` |
| **image-generation** | AI image creation from prompts | `/image-generation` |
| **image-edit** | AI image editing and modification | `/image-edit` |
| **image-understand** | Static image analysis and OCR | `/image-understand` |
| **video-generation** | AI-powered video generation | `/video-generation` |
| **video-understand** | Video content analysis | `/video-understand` |

### 🌐 Web Skills

| Skill | Description | Command |
|-------|-------------|---------|
| **web-search** | Web search via z-ai functions | `/web-search` |
| **web-reader** | Page content extraction | `/web-reader` |
| **agent-browser** | Rust-based headless browser automation | `/agent-browser` |
| **web-shader-extractor** | Extract WebGL/Canvas/Shader code | `/web-shader-extractor` |
| **multi-search-engine** | 8 Chinese search engines | `/multi-search-engine` |
| **vercel-deploy** | One-command deployment to Vercel | `/vercel-deploy` |
| **ai-news-collectors** | AI news aggregation and trending | `/ai-news-collectors` |

### 📄 Document Skills

| Skill | Description | Command |
|-------|-------------|---------|
| **pdf** | PDF toolkit with 4 production lines | `/pdf` |
| **docx** | Word document creation and editing | `/docx` |
| **ppt** | PowerPoint presentation creation | `/ppt` |
| **xlsx** | Spreadsheet work with openpyxl/pandas | `/xlsx` |

### ✍️ Content Creation

| Skill | Description | Command |
|-------|-------------|---------|
| **blog-writer** | Blog posts in writer's voice | `/blog-writer` |
| **seo-content-writer** | SEO-optimized content with CORE-EEAT | `/seo-content-writer` |
| **content-strategy** | Content marketing strategy | `/content-strategy` |
| **podcast-generate** | Generate podcast scripts + audio | `/podcast-generate` |
| **charts** | Data visualization (matplotlib, ECharts) | `/charts` |
| **writing-plans** | Implementation planning | `/writing-plans` |

### 🔍 Research & Analysis

| Skill | Description | Command |
|-------|-------------|---------|
| **finance** | Finance API for market data, stocks, news | `/finance` |
| **stock-analysis-skill** | Stock analysis with position tracking | `/stock-analysis-skill` |
| **market-research-reports** | 50+ page LaTeX reports with visuals | `/market-research-reports` |
| **aminer-open-academic** | AMiner API for academic data | `/aminer-open-academic` |
| **qingyan-research** | Deep web research with HTML report | `/qingyan-research` |
| **contentanalysis** | Content extraction routing | `/contentanalysis` |

### 🎯 Specialized Skills

| Skill | Description | Command |
|-------|-------------|---------|
| **dream-interpreter** | Dream analysis (Zhou Gong, Freud, cyber) | `/dream-interpreter` |
| **get-fortune-analysis** | Annual fortune telling with bazi | `/get-fortune-analysis` |
| **gift-evaluator** | Chinese New Year gift analysis | `/gift-evaluator` |
| **interview-designer** | Evidence-based interview prep | `/interview-designer` |
| **ui-ux-pro-max** | UI/UX design guidance | `/ui-ux-pro-max` |
| **visual-design-foundations** | Typography, color, spacing systems | `/visual-design-foundations` |
| **storyboard-manager** | Creative writing workflow | `/storyboard-manager` |
| **marketing-mode** | 23 marketing skills | `/marketing-mode` |
| **mindfulness-meditation** | Guided meditation with streaks | `/mindfulness-meditation` |
| **auto-target-tracker** | Auto goal progress from images | `/auto-target-tracker` |

### 🛠️ Utility Skills

| Skill | Description | Command |
|-------|-------------|---------|
| **skill-creator** | Create/improve skills with eval-driven iteration | `/skill-creator` |
| **skill-vetter** | Security vetting for new skills | `/skill-vetter` |
| **skill-finder-cn** | Chinese skill discovery on ClawHub | `/skill-finder-cn` |
| **coding-agent** | Coding workflow with planning | `/coding-agent` |
| **fullstack-dev** | Next.js 16 + TypeScript + Tailwind scaffold | `/fullstack-dev` |

## 📦 Installation

1. **Clone to skills directory:**
```bash
git clone https://github.com/choupiyang/ZAI_SKILLS.git ~/.claude/skills/ZAI_SKILLS
```

2. **Or copy individual skills:**
```bash
cp -r ~/.claude/skills/ZAI_SKILLS/LLM ~/.claude/skills/
```

3. **Restart Claude Code** to load the new skills.

## 🏗️ Skill Structure

Each skill follows a standard structure:

```
skill-name/
├── SKILL.md          # Main skill definition with YAML frontmatter
├── LICENSE.txt       # License file
├── scripts/          # TypeScript/JavaScript implementation
├── references/       # Reference documentation
└── scenes/           # Scene-specific logic (for complex skills)
```

## 📝 SKILL.md Format

```markdown
---
name: skill-name
description: "Brief description of the skill"
---

# Skill Documentation

## Quick Setup
## Workflow
## Code Examples
```

## 🔗 Related

- [ClawHub Skills](https://clawhub.ai/skills) - Community skill marketplace
- [Claude Code Documentation](https://docs.claude.com/claude-code)

## 📄 License

Proprietary. See individual skill LICENSE.txt files for terms.

## 👤 Author

Maintained by @choupiyang

---

**Total Skills:** 48 core + 5 additional = **53 skills**
