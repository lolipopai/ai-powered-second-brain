# 🧠 ai-powered-second-brain-cn

> **Cognitive OS: Your Personal Cognitive Operating System**
>
> An intelligent cognitive system built on Obsidian + ChatGPT, making AI your external brain

This project is designed for Chinese users, with an English international version coming soon: `ai-powered-second-brain` (stay tuned)

---

## 🧠 Cognitive OS: Redefining Personal Knowledge Management

> **This is not a template project, but a complete Cognitive Operating System (Cognitive OS)**
>
> Just as computers need operating systems to manage hardware and software, your mind also needs an operating system to manage knowledge, memory, and cognitive processes.

### 🎯 Core Philosophy of Cognitive OS

**Cognitive OS = Your Brain + Obsidian (Memory Container) + ChatGPT (External Brain) + PRD (System Configuration)**

- 🧠 **External Brain**: Treat ChatGPT as your external cognitive processor, providing thought collision, creative inspiration, and logical analysis
- 💾 **Memory Container**: Obsidian serves as your long-term memory storage, structurally preserving all cognitive assets
- ⚙️ **System Configuration**: PRD.md acts as the operating system's configuration file, defining your cognitive architecture
- 🔄 **Cognitive Loop**: Realizes the complete cognitive cycle of "Input → Process → Store → Output → Feedback"

### 🚀 Core Features of Cognitive OS

- 🪄 **Zero-Template, One-Command**: Use Cursor's single command `/generate-obsidian-vault` to dynamically generate complete cognitive architecture
- 🚀 **Rule-Driven Generation**: Avoid manual template maintenance, all cognitive structures can be generated in real-time by AI based on your needs
- 🧩 **Self-Portrait System**: Build a complete personal cognitive model as the foundation for all thinking activities
- 🔁 **Continuous Evolution**: The system continuously optimizes and expands as you grow

---

## 🧭 Project Directory Structure

```
ai-powered-second-brain-cn/
├── README.md                # Chinese project description and usage guide
├── README_EN.md             # English version (this file)
├── prd.md                   # Product requirements document (for GPT use)
├── personal_profile_summary_template.md          # Personal profile summary template for ChatGPT
├── chatgpt-workflow.md      # Workflow documentation + Mermaid diagrams
├── .cursor/
│   └── rules/
│       └── generate-obsidian-vault.rule  # Rule-driven generator
├── personal-vault-template/ # (Optional) Static templates, can be unused
│   ├── 00-索引.md
│   ├── 01-basic-information.md
│   ├── ...
├── LICENSE
└── og-image.png             # GitHub social preview image
```

---

## 📌 Project Overview

This project aims to help Chinese users:

- Build structured personal profile systems using Obsidian
- Summarize profile summaries for ChatGPT collaboration
- Obtain personalized advice (goal planning, writing feedback, self-reflection)
- Construct collaborative loops between Obsidian and ChatGPT for continuous self-growth

---

## 🌟 Cognitive OS vs Traditional Knowledge Management

### 🆚 Fundamental Differences from Traditional Projects

| Traditional Knowledge Management | Cognitive OS Operating System |
| -------------------------------- | ----------------------------- |
| 📝 Static template collections   | 🧠 Dynamic cognitive systems  |
| 🔧 Tool-oriented                 | 🎯 Cognition-oriented         |
| 📚 Knowledge storage             | 🔄 Cognitive loops            |
| 🤖 AI as a tool                  | 🧠 AI as external brain       |
| 📋 Manual maintenance            | ⚙️ Auto-generation            |

### 🚀 Unique Advantages of Cognitive OS

- 🎯 **Cognition-Oriented Design**: Focus on enhancing cognitive abilities rather than simple information storage
- 🔁 **Complete Cognitive Loop**: Realize the complete cycle of "Perception → Thinking → Memory → Action → Feedback"
- 🧠 **AI External Brain**: ChatGPT becomes your external cognitive processor, not just a simple Q&A tool
- 🪄 **Zero-Template Automation**: AI automatically generates complete cognitive architecture through PRD configuration
- 🧰 **System-Level Integration**: Obsidian + ChatGPT + PRD form a complete cognitive operating system

---

## ⚙️ Collaboration Guide with Cursor

You can quickly generate complete personal profile structures through the following two methods:

### ✅ Recommended Method: Auto-Generate Using Rule Files

> **How to use:**

1. Open [Cursor](https://cursor.sh) and create a new project
2. Place `prd.md` in the project
3. Open the command palette and enter:

```
/gov: GenerateObsidianVault
```

4. Cursor will read `prd.md` according to the rules and automatically generate the complete `personal-vault-template/` folder

> ✨ This method eliminates all template maintenance work. Update PRD once, and the Vault structure is instantly rebuilt.

---

### ✍️ Alternative Method: Use Static Templates

If you prefer manual filling, you can:

1. Clone this repository or download the zip
2. Import the `personal-vault-template/` folder into Obsidian as a new Vault
3. Fill in your content page by page according to the templates
4. Maintain your core profile summary in `画像摘要模板.md`
5. Paste the summary to ChatGPT (recommended to add to Custom Instructions)

---

## 🧩 Workflow Overview (Including Cursor Auto-Generation)

This project consists of three major phases, forming a complete Cognitive Operating System (**Cognitive OS**):

### 🛠️ A. Initialization Phase (Structure Generation)

```mermaid
flowchart TD
 A1[Fork / Download repository] --> A2[Open Cursor editor]
 A2 --> A3[Modify prd.md: Define your profile structure]
 A3 --> A4[Run command /generate-obsidian-vault]
 A4 --> A5[Cursor automatically generates Markdown pages]
 A5 --> A6[Import to Obsidian, start filling content]

 classDef cursor fill:#10a37f,color:#fff,stroke:#000,stroke-width:2px;
 class A2,A3,A4,A5 cursor
```

---

### 🤖 B. ChatGPT Collaboration Phase (Generate Dialogue)

```mermaid
flowchart TD
    B1[Fill profile pages] --> B2[Organize summary outline]
    B2 --> B3[Paste to ChatGPT / Custom Instructions]
    B3 --> B4[Get advice, feedback, thought collision]
    B4 --> B5[Record results back to Obsidian: diary/goals/tasks]

    classDef chatgpt fill:#10a37f,color:#fff,stroke:#000,stroke-width:2px;
    class B3,B4 chatgpt
```

---

### 🔁 C. Growth Loop Phase (Self-Evolution)

```mermaid
flowchart TD
    C1[Regularly review profile content] --> C2[Update prd.md or pages]
    C2 --> C3[Re-run generation command]
    C3 --> C4[Continue collaboration: generate → dialogue → update → grow]

    classDef evolve fill:#facc15,color:#000,stroke:#000,stroke-width:2px;
    class C1,C2,C3,C4 evolve
```

---

📌 These three phases constitute your **Cognitive System Core Loop**:

> Cursor manages structure (input container)
> Obsidian carries content (knowledge storage)
> ChatGPT provides feedback (cognitive dialogue device)

This is exactly what we call **Cognitive OS: An efficient feedback system formed by Self + Tools + AI**.

---

## 🔧 Recommended Obsidian Plugins (Optional)

| Plugin                                                                | Purpose                                            |
| --------------------------------------------------------------------- | -------------------------------------------------- |
| [Templater](https://github.com/SilentVoid13/Templater)                | Quick field structure insertion                    |
| [Dataview](https://github.com/blacksmithgu/obsidian-dataview)         | Dynamic display of profile aggregation information |
| [Periodic Notes](https://github.com/liamcain/obsidian-periodic-notes) | Weekly/monthly review integration                  |
| [Excalidraw](https://github.com/zsviczian/obsidian-excalidraw-plugin) | Visual expression of self-understanding            |

---

## 📃 License

MIT License © 2025 [LolipopAI]

---

If you like this project, please give it a ⭐️ star and share it with your friends!

If you're willing to contribute to the English version, please follow the upcoming international repository: **ai-powered-second-brain** 🙌
