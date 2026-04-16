# Vault Design Patterns

> Practical architecture patterns derived from real-world AI-assisted vault usage.
> These complement the Cognitive OS philosophy with concrete structural decisions.

---

## Pattern 1: Raw + Clean Two-Layer Architecture

### Concept

Separate your vault into two distinct layers with different purposes:

| Layer | Folder | Purpose | How it grows |
|---|---|---|---|
| **Raw** | `Journals/` | Unfiltered, time-based capture | Append-only, never edited |
| **Clean** | `Clean/` | Structured, topic-based knowledge | Continuously updated |

```
vault/
├── Journals/          # Raw layer — daily notes, stream of thought
│   └── 2025/
│       └── 2025-W42/
│           ├── 2025-10-15.md
│           └── topic-notes.md
└── Clean/             # Clean layer — distilled, structured
    ├── Finance/
    ├── Family/
    ├── Business/
    └── Career/
```

### Why It Works

**Raw layer** = low friction capture. You never worry about structure when writing — just record.

**Clean layer** = high-signal retrieval. When you (or AI) need information, Clean files give direct, structured answers without reading through weeks of diary entries.

The two layers are connected via `[[wikilinks]]`: Clean files reference the Journal dates where the raw data lives.

```markdown
<!-- In Clean/Finance/WellsFargo.md -->
- [[2025-10-07]] — Opened checking account, bonus code XL25WB
- [[2025-11-20]] — Re-activated online access
```

### Rules

- **Raw layer**: Never edit past entries. Always append.
- **Clean layer**: Always a "living document" — update in place, no date-named files.
- **New structured notes always go to `Clean/`**, never inside `Journals/`.
- Use wikilinks to trace back to raw source when needed.

### AI Collaboration Benefit

When you ask AI to find information, it can go directly to `Clean/` for structured answers, and fall back to `Journals/` for raw context. This mirrors how a good assistant uses a filing system versus a diary.

---

## Pattern 2: Progressive Vault Optimization

### Concept

Never rebuild your vault from scratch. Instead, evolve it incrementally by identifying what already works and adding a clean layer alongside existing structure.

### The Three-Step Process

**Step 1 — Audit: identify what works**

Before reorganizing, honestly assess each existing folder:
- ✅ Keep as-is: high-usage, working well (e.g., `Journals/`, `Clippings/`)
- ⚠️ Simplify later: exists but messy (e.g., `Projects/`, `Family/`)
- ❌ Deprecate: redundant or unused

> Do not touch what works. Reorganizing functional systems creates churn with no benefit.

**Step 2 — Build the clean layer alongside (not instead of) existing structure**

Create `Clean/` as a new top-level folder. Start populating it with notes you are already creating — do not migrate everything at once.

```
Before:              After:
vault/               vault/
├── Family/          ├── Clean/          ← new
├── Projects/        ├── Journals/       ← unchanged
├── Journals/        ├── Clippings/      ← unchanged
└── Notes/           ├── Family/         ← simplified over time
                     ├── Projects/       ← simplified over time
                     └── Notes/          ← simplified over time
```

**Step 3 — Let old structure simplify naturally**

As `Clean/` accumulates well-structured notes, the old folders gradually become less necessary. Migrate or archive them on your own timeline — not all at once.

### Why It Works

- **Zero disruption**: Your existing workflow continues uninterrupted.
- **No big-bang migration**: You never face a weekend-long reorganization project.
- **Compound improvement**: Each new Clean note makes the vault slightly better.
- **Reversible**: If the new structure does not work, nothing was destroyed.

### Applied Example

| Phase | Action |
|---|---|
| Week 1 | Create `Clean/Finance/` — add first structured note from a journal search |
| Week 2 | Create `Clean/Business/` — distill project notes |
| Month 2 | Old `Family/Finance/` is now empty → delete it |
| Month 3 | `Projects/` simplified to just active projects |

The vault improves with every conversation, not through a single reorganization event.

---

## Combining Both Patterns

These two patterns work together as a complete system:

1. **Capture** freely in `Journals/` (Raw layer, no friction)
2. **Distill** key information into `Clean/` over time (Clean layer, structured)
3. **Evolve** the Clean structure progressively — add folders as topics emerge
4. **Simplify** old structure as Clean absorbs its content

The result is a vault that gets sharper with use rather than accumulating clutter.
