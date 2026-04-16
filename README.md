# 🧠 AI-Powered Second Brain

> **Describe yourself in `prd.md` → run one command → get a full personalized Obsidian vault**
>
> An AI-powered generator that builds your personal Cognitive Operating System — a complete Obsidian vault tailored to you, ready for AI collaboration and self-growth.

[![Obsidian](https://img.shields.io/badge/Obsidian-7C3AED?style=for-the-badge&logo=obsidian&logoColor=white)](https://obsidian.md/)
[![Markdown](https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white)](https://www.markdownguide.org/)
[![AI](https://img.shields.io/badge/AI-Collaboration-00A67E?style=for-the-badge)](https://www.anthropic.com/claude-code)

## 🎯 What is This?

This is an **AI-powered vault generator** that creates a complete Cognitive Operating System (Cognitive OS) personalized to you. Define who you are in a `prd.md` spec, run a single command in Cursor, and get a fully structured Obsidian vault — profile pages, review templates, AI collaboration prompts, and all.

> **⚠️ What this is NOT:** This is not a generic notes app or a static template you fill in by hand. It is a *generator* — your `prd.md` drives the output.

### 🧠 Core Philosophy

**Cognitive OS = Your Brain + Obsidian (Memory Container) + AI (External Brain) + Structured Profile (System Configuration)**

- 🧠 **External Brain**: Treat AI as your external cognitive processor
- 💾 **Memory Container**: Obsidian serves as your long-term memory storage
- ⚙️ **System Configuration**: Structured profile defines your cognitive architecture
- 🔄 **Cognitive Loop**: Complete cycle of "Input → Process → Store → Output → Feedback"

## ✨ Key Features

### 🪄 Zero-Template, One-Command Generation
- Use Cursor's `/gov: GenerateObsidianVault` command to dynamically generate complete cognitive architecture
- Rule-driven generation based on your PRD configuration
- No manual template maintenance required

### 🏗️ Complete Personal Profile System
- **10 structured profile pages** covering all aspects of personal development
- **Bidirectional linking** for knowledge connections
- **Comprehensive templates** with guiding questions
- **Tag-based organization** for easy navigation

### 🤖 AI Collaboration Ready
- **Claude Code direct vault access** — Claude reads and writes vault files natively from the terminal
- **AI profile summary template** for Claude Code and ChatGPT integration
- **Structured data** for personalized AI interactions
- **Context-rich information** for effective AI collaboration
- **Growth tracking** for AI-assisted development

### 📈 Growth & Development Focused
- **Regular review templates** (daily, weekly, monthly, quarterly)
- **Progress tracking** across all life areas
- **Reflection prompts** for deeper insights
- **Goal management** with SMART framework

## 🚀 Quick Start

1. Open [Cursor](https://cursor.sh) and create a new project
2. Place your `prd.md` in the project (customize it to describe yourself)
3. Run the command: `/gov: GenerateObsidianVault`
4. Cursor automatically generates the complete vault structure
5. Open the generated `obsidian-vault/` folder in Obsidian — done!

<details>
<summary>Alternative: Manual Setup (use the included vault as-is)</summary>

1. Clone this repository
2. Import the `obsidian-vault/` folder into Obsidian
3. Follow the `SETUP-GUIDE.md` for complete instructions
4. Start filling out your profile systematically

</details>

## 📁 Repository Structure

```
ai-powered-second-brain/
├── README.md                           # This file
├── prd.md                             # Product requirements document
├── obsidian-vault/                    # Complete Obsidian vault
│   ├── README.md                      # Vault overview
│   ├── SETUP-GUIDE.md                 # Setup instructions
│   ├── ai-profile-summary-template.md # AI collaboration template
│   └── personal-profile/              # 10 profile pages
│       ├── 00-index.md               # Navigation hub
│       ├── 01-basic-information.md   # Personal details
│       ├── 02-education-work-experience.md # Background & experience
│       ├── 03-interests-hobbies.md   # Personal interests
│       ├── 04-skills-tools.md        # Skills inventory
│       ├── 05-goals-vision.md        # Goals & aspirations
│       ├── 06-habits-routine.md      # Daily patterns
│       ├── 07-personality-values.md  # Core beliefs
│       ├── 08-personal-preferences.md # Work style
│       └── 09-diary-connections.md   # Growth tracking
```

## 🎯 Profile Pages Overview

| Page | Purpose | Key Features |
|------|---------|--------------|
| **00-index** | Navigation hub | Quick access to all sections |
| **01-basic-info** | Personal foundation | Contact, background, identity |
| **02-education-work-experience** | Professional background | Education, experience, achievements |
| **03-interests-hobbies** | Personal passions | Activities, interests, lifestyle |
| **04-skills-tools** | Capabilities inventory | Technical & soft skills |
| **05-goals-vision** | Future direction | Short & long-term objectives |
| **06-habits-routine** | Daily patterns | Routines, habits, productivity |
| **07-personality-values** | Core beliefs | Values, personality, principles |
| **08-preferences** | Work style | Communication, collaboration |
| **09-diary-connections** | Growth tracking | Reflections, progress, insights |

## 🔧 Recommended Obsidian Plugins

| Plugin | Purpose | Essential |
|--------|---------|-----------|
| [Dataview](https://github.com/blacksmithgu/obsidian-dataview) | Dynamic content and progress tracking | ✅ |
| [Templater](https://github.com/SilentVoid13/Templater) | Quick template insertion | ✅ |
| [Calendar](https://github.com/liamcain/obsidian-calendar-plugin) | Daily notes and tracking | ✅ |
| [Periodic Notes](https://github.com/liamcain/obsidian-periodic-notes) | Daily/weekly/monthly reviews | ⭐ |
| [Excalidraw](https://github.com/zsviczian/obsidian-excalidraw-plugin) | Visual thinking and diagrams | ⭐ |
| [Kanban](https://github.com/mgmeyers/obsidian-kanban) | Goal and task management | ⭐ |

## 🤝 AI Collaboration Workflow

### 1. Profile Development
- Fill out your profile pages systematically
- Add specific examples and details
- Use internal links to connect related information

### 2. AI Summary Creation
- Use the AI profile summary template
- Customize based on your specific needs
- Update regularly as your profile evolves

### 3. AI Integration

#### Method: Claude Code Direct Vault Access (Recommended)
Claude Code can work directly on your vault folder via the terminal — no copy-pasting required:
```bash
cd ~/your-obsidian-vault   # replace with your actual vault path
claude
# Claude Code can now directly read/write all vault files
```
**Install:** [Claude Code documentation](https://docs.anthropic.com/en/docs/claude-code/overview) — CLI install, setup, and first run.

- When you run Claude Code from your vault directory, it can read and update multiple files there (like any local CLI tool; session limits apply).
- It can read, write, and reorganize files in that folder based on your prompts and tool permissions.
- Run multi-file refactors (e.g., updating all profile pages at once).
- Treat your vault path as sensitive: anything under that folder may be readable when the tool accesses your files.

#### Alternative: ChatGPT Custom Instructions
- Copy your profile summary and add it to ChatGPT Custom Instructions
- Share relevant sections for specific AI interactions

#### General
- Document AI insights in your diary

### 4. Continuous Growth
- Regular profile reviews and updates
- Track progress and insights
- Evolve your cognitive architecture

## 🌟 Why This Approach?

### 🆚 vs Traditional Knowledge Management

| Traditional KM | Cognitive OS |
|----------------|--------------|
| 📝 Static templates | 🧠 Dynamic cognitive systems |
| 🔧 Tool-oriented | 🎯 Cognition-oriented |
| 📚 Knowledge storage | 🔄 Cognitive loops |
| 🤖 AI as a tool | 🧠 AI as external brain |
| 📋 Manual maintenance | ⚙️ Auto-generation |

### 🚀 Unique Advantages

- **Cognition-Oriented Design**: Focus on enhancing cognitive abilities
- **Complete Cognitive Loop**: "Perception → Thinking → Memory → Action → Feedback"
- **AI External Brain**: Claude Code (or ChatGPT) becomes your external cognitive processor
- **Zero-Template Automation**: AI generates complete cognitive architecture
- **System-Level Integration**: Obsidian + AI + PRD form a complete system

## 📈 Use Cases

### 🎯 Personal Development
- **Self-reflection** and growth tracking
- **Goal setting** and achievement
- **Skill development** planning
- **Life balance** optimization

### 💼 Professional Growth
- **Career planning** and development
- **Skill gap analysis** and development
- **Professional networking** optimization
- **Work-life integration**

### 🤖 AI Collaboration
- **Personalized AI interactions** with full context
- **Career advice** and planning
- **Skill development** recommendations
- **Goal achievement** strategies

### 📚 Knowledge Management
- **Systematic information** organization
- **Knowledge connections** and insights
- **Learning tracking** and optimization
- **Personal knowledge** base building

## 🔄 Maintenance & Updates

### Regular Reviews
- **Daily**: Quick reflections and planning
- **Weekly**: Goal progress and adjustments
- **Monthly**: Comprehensive profile review
- **Quarterly**: Deep assessment and planning

### Update Triggers
- **Career changes**: Update work experience and goals
- **Skill development**: Update skills and learning sections
- **Life changes**: Update personal information
- **New insights**: Update personality and values

## 📐 Vault Design Patterns

Real-world architectural patterns for building and evolving your vault:

| Pattern | Description |
|---|---|
| [Raw + Clean Two-Layer Architecture](docs/vault-design-patterns.md#pattern-1-raw--clean-two-layer-architecture) | Separate unfiltered capture (Journals) from structured knowledge (Clean/) |
| [Progressive Vault Optimization](docs/vault-design-patterns.md#pattern-2-progressive-vault-optimization) | Evolve your vault incrementally without big-bang migrations |

→ [Read all patterns](docs/vault-design-patterns.md)

## 🤝 Contributing

This project is designed to be personalized and adapted to individual needs. Contributions that improve the system for everyone are welcome:

1. **Fork** the repository
2. **Create** a feature branch
3. **Make** your improvements
4. **Submit** a pull request

## 📄 License

MIT License © 2026 LolipopAI - See [LICENSE](LICENSE) file for details.

This project is open source and available under the MIT License, allowing you to use, modify, and distribute the code freely while maintaining attribution to LolipopAI.

## 🙏 Acknowledgments

- **Obsidian** for the amazing knowledge management platform
- **Cursor** for the AI-powered development environment
- **Anthropic** for Claude Code and AI collaboration capabilities
- **OpenAI** for ChatGPT integration
- **The Obsidian community** for inspiration and plugins

## 🌟 Star History

[![Star History Chart](https://api.star-history.com/svg?repos=your-username/ai-powered-second-brain&type=Date)](https://star-history.com/#your-username/ai-powered-second-brain&Date)

---

## 🚀 Get Started Today

Ready to build your AI-powered second brain? 

1. **Star this repository** ⭐
2. **Edit `prd.md`** to describe yourself
3. **Run the generator** in Cursor
4. **Open your new vault** in Obsidian 🧠

**Transform how you think, learn, and grow with AI collaboration.**

---

*This project represents a new paradigm in personal knowledge management - where your mind, tools, and AI work together as a unified cognitive operating system.*

#ai #obsidian #personal-development #knowledge-management #productivity #second-brain #cognitive-os

