# 🚀 Ship Faster with GitHub Copilot
### From Ticket to PR in Minutes

---

## 📋 What We'll Cover Today

1. Inline Completions — ghost text that writes code as you type
2. Copilot Chat — conversational assistant with commands
3. Custom Instructions — teach Copilot your team's rules
4. Prompt Files — reusable, shareable prompt templates
5. Skills — on-demand domain expertise, loaded automatically
6. Custom Agents — specialized AI roles (planner vs implementer)
7. Full Workflow — Jira ticket to pull request, end-to-end

---

## 1. Inline Completions

### The Problem

> You're building a new model class. You know it needs 7 fields, proper types, default values, and SQLAlchemy annotations. You've written this boilerplate a hundred times — but you still spend 5 minutes typing it out, checking the docs for `mapped_column` syntax, and fixing typos.

**The real cost isn't just time — it's context switching.** Every time you pause to remember syntax, you lose focus on the actual design decision.

### What It Is

As you type, Copilot shows "ghost text" — predicted code that you can accept or dismiss. It reads context from:
- The current file (what you've written so far)
- Open editor tabs
- Project-level instruction files (`copilot-instructions.md`)

### How It Works

```mermaid
sequenceDiagram
    actor User as User
    participant VSCode as VS Code
    participant Copilot as Copilot

    User->>VSCode: Starts typing (code/comment)
    VSCode->>Copilot: Sends context (open tabs, instructions)
    Copilot-->>VSCode: Returns ghost text prediction
    
    alt Accept
        User->>VSCode: Presses Tab
    else Reject
        User->>VSCode: Presses Esc / Keeps typing
    else Cycle Alternatives
        User->>VSCode: Presses Alt + ] / Alt + [
    end
```

### Key Shortcuts

| Shortcut | Action |
|----------|--------|
| `Tab` | Accept full suggestion |
| `Ctrl + →` | Accept word by word |
| `Alt + ]` / `Alt + [` | Next / previous alternative |
| `Ctrl + Enter` | Open completions panel (see all alternatives) |
| `Esc` | Dismiss |

### What Makes It Smart

- If your file is named `models.py`, it suggests database model patterns
- If `copilot-instructions.md` says "Todo has fields: id, title, description, is_completed, priority, created_at, updated_at" — it uses those fields
- If you have `schemas.py` open in another tab, it reads that for context

### Best For

- Boilerplate (imports, config, repetitive CRUD)
- Following patterns already present in the file
- Quick implementation when you know what you want

### Not Ideal For

- Complex architectural decisions
- Understanding unfamiliar code
- Multi-file coordinated changes

---

### ▶ DEMO 1 — Inline Completions: Database Model & Schemas

---

## 2. Copilot Chat

### The Problem

> You join a new project. There's a 200-line `pyproject.toml` with cryptic ruff rules, a service layer you've never seen before, and a bug report that says "the PUT endpoint returns 500 on partial updates."

**Traditional approach:** Open browser tabs for ruff docs, SQLAlchemy docs, and FastAPI docs. Read source files top-to-bottom. Ask a teammate on Slack and wait 30 minutes for a reply.

**What you actually need:** A conversation partner that already knows your codebase.

### What It Is

A conversational AI sidebar in VS Code. You type natural language, it responds with explanations, code, or fixes. Unlike inline completions, you can have a back-and-forth conversation.

### The Chat Ecosystem: Commands & Context

```mermaid
graph LR
    subgraph References [Context In]
        A["#file:path<br><small>Exact file content</small>"] --> Chat(("💬 Copilot Chat"))
        B["#selection<br><small>Highlighted code</small>"] --> Chat
        C["@workspace<br><small>All files search</small>"] --> Chat
    end
    
    subgraph Actions [Output Commands]
        Chat --> D["/explain<br><small>Understand code</small>"]
        Chat --> E["/fix<br><small>Resolve errors</small>"]
        Chat --> F["/tests<br><small>Generate tests</small>"]
        Chat --> G["/doc<br><small>Write docstrings</small>"]
    end

    classDef core fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#333;
    class Chat core;
```

### How Context References Change Quality

Without context:
> "Create a database setup" → generic SQLAlchemy boilerplate

With context:
> "Create a database setup #file:src/models.py #file:.github/instructions/fastapi.instructions.md" → project-specific setup that imports YOUR Base class and follows YOUR conventions

### Best For

- Understanding unfamiliar code (`/explain`)
- Quick fixes and error resolution (`/fix`)
- Generating individual files from description
- Learning APIs and patterns
- Debugging with full context

### Not Ideal For

- Tasks you repeat daily (use prompt files instead)
- Multi-file orchestrated changes (use agents instead)
- Simple line completions (inline is faster)

---

### ▶ DEMO 2 — Copilot Chat: Explain, Generate, Fix, Test

---

## 3. Custom Instructions

### The Problem

> Developer A asks Copilot to build a router — gets a 100-line handler with raw SQL queries inline. Developer B asks the same thing — gets a clean layered architecture with service delegation. Developer C gets something in between. All three pass code review with different feedback.

**The root cause:** Copilot doesn't know your team's conventions unless you tell it. And if you rely on each developer remembering to add context every time, consistency is impossible.

**What if Copilot just _knew_ the rules — automatically, every time, for everyone?**

### What It Is

Markdown files that define rules Copilot MUST follow. They load automatically — no action required per prompt. Think of them as "team preferences" that Copilot reads before every interaction.

### How Instructions Apply to Your Code

```mermaid
graph TD
    User["👤 User asks Copilot"] --> Engine{"Copilot Engine"}
    
    subgraph Global [Global Rules]
        Engine -->|"Always Loads"| Base["copilot-instructions.md<br><small>Architecture, Domain Rules</small>"]
    end
    
    subgraph Scoped [File-Scoped Rules via applyTo]
        Engine -->|"Editing .py?"| Py["python.instructions.md"]
        Engine -->|"Editing tests?"| Test["tests.instructions.md"]
        Engine -->|"Editing router.py?"| Fast["fastapi.instructions.md"]
    end
    
    classDef default fill:#f9f9f9,stroke:#333,color:#333;
    classDef trigger fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#333;
    class Engine trigger;
```

### Instructions in This Project

| File | Applies To | What It Enforces |
|------|-----------|-----------------|
| `copilot-instructions.md` | Everything | Architecture, domain fields, quality tools |
| `python.instructions.md` | `**/*.py` | Type hints, async rules, logging, docstrings |
| `fastapi.instructions.md` | `router/schemas/service.py` | Thin handlers, Pydantic patterns, REST conventions |
| `docstring.instructions.md` | `**/*.py` | Google-style docstrings format |
| `tests.instructions.md` | `tests/**/*.py` | AAA pattern, DB isolation, naming |
| `doc.instructions.md` | Manual | README, PR descriptions |

### Why This Matters

- **Without instructions:** Every developer gets different Copilot output depending on how they phrase their prompt
- **With instructions:** Everyone gets consistent, standards-compliant code regardless of prompt phrasing
- **Version controlled:** Instructions evolve with the codebase
- **Zero friction:** They load automatically — developers don't need to remember anything

---

### ▶ DEMO 3 — Custom Instructions: Before vs After

---

## 4. Prompt Files

### The Problem

> Every sprint, your team picks up 5 Jira tickets. Each developer writes their own Copilot prompt to analyze the ticket, generate tests, or fix lint errors. Some developers write great prompts and get great output. Others write vague prompts and get vague results. Knowledge about "the right prompt" lives in people's heads — not in the repo.

**When someone goes on vacation, their prompt expertise goes with them.** And when a new developer joins, they start from zero.

### What It Is

Reusable prompt templates (`.prompt.md` files) stored in `.github/prompts/`. Instead of typing the same complex prompt every time, you save it as a file and invoke it from the Command Palette.

### Anatomy of a Prompt File

```yaml
---
name: my-prompt-name         # Appears in Command Palette
description: What it does    # Subtitle shown during selection
agent: agent                 # Optional: enables file editing mode
---

The actual prompt text goes here.

You can use {{input}} as a placeholder — the user fills this in when invoking.

You can reference files: #file:path/to/something.py
```

### Key Concepts

| Concept | Meaning |
|---------|---------|
| `name` | How you find it in Command Palette |
| `description` | Helps you pick the right prompt |
| `agent: agent` | Prompt can create/edit files (otherwise read-only) |
| `{{input}}` | Placeholder for user-provided content |

### Prompts in This Project

| Prompt | Purpose | Has Agent Mode? |
|--------|---------|-----------------|
| `analyze-jira-ticket` | Break ticket into implementation plan | No |
| `implement-todo-ticket` | Implement a feature end-to-end | Yes |
| `generate-tests` | Write pytest tests (happy + unhappy paths) | Yes |
| `fix-precommit` | Fix all lint/format/type errors | Yes |
| `prepare-pr` | Generate structured PR description | No |
| `workflow` | Orchestrate full dev cycle | Yes |

### How to Invoke

1. `Ctrl+Shift+P` → type "Chat: Use Prompt"
2. Select the prompt from the list
3. Fill in `{{input}}` if required
4. Copilot executes with the full prompt as context

### Why This Matters

- **Consistency:** Same prompt = same quality output every time
- **Onboarding:** New developers don't need to learn prompt engineering
- **Shareable:** Committed to git, reviewed in PRs like code
- **Composable:** Prompts can reference instruction files for extra context

---

### ▶ DEMO 4 — Prompt Files: Analyze Ticket & Fix Pre-commit

---

## 5. Skills

### The Problem

> You're in the middle of a PR review. Review comments have landed and you need to summarize the feedback, suggest fixes, and create the PR itself — all from within VS Code. You paste the GitHub URL into Chat, but Copilot just reads the URL as text. It doesn't know _how_ to interact with GitHub PR workflows.

**The gap:** Some tasks aren't just about generating code — they require domain-specific _procedures_ bundled with specialist knowledge. A prompt can't bundle scripts. Instructions don't load on demand. Agents don't package reusable assets.

**What if Copilot could import domain expertise on demand — like loading a library only when you need it?**

### What It Is

Skills are **folders** containing a `SKILL.md` file plus optional bundled assets (scripts, reference docs, templates). They package complete, multi-step workflows that Copilot loads **only when relevant** — not on every request.

```
.github/skills/<skill-name>/
├── SKILL.md           ← Required: description + procedure
├── scripts/           ← Executable helpers
├── references/        ← Domain docs loaded as needed
└── assets/            ← Templates, boilerplate
```

### How Copilot Loads Skills — Progressive Loading

This is what makes Skills fundamentally different from all other Copilot customizations:

```mermaid
flowchart LR
    A["👤 User Request"] --> B{"Step 1: Discovery<br>~100 tokens"}
    B -->|"Description matches?"| C{"Step 2: Load SKILL.md<br><5000 tokens"}
    B -->|"Not relevant"| X["❌ Skipped entirely"]
    C -->|"Assets referenced?"| D{"Step 3: Load assets<br>on-demand only"}
    C -->|"No assets needed"| E["✅ Workflow runs"]
    D --> E

    classDef active fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#333;
    classDef skip fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#333;
    classDef decision fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#333;
    class E active;
    class X skip;
    class B,C,D decision;
```

| Stage | What Loads | Cost |
|-------|-----------|------|
| **1. Discovery** | Only `name` + `description` | ~100 tokens |
| **2. Instructions** | Full `SKILL.md` body when description matches | <5000 tokens |
| **3. Resources** | Scripts and reference files only when referenced | On-demand |

**The key insight:** Most requests skip skills entirely. When one matches, only what's needed is loaded — it never bloats every interaction.

### Anatomy of a Skill File

```yaml
---
name: skill-name              # Must match the folder name
description: 'What it does and when to use it. Max 1024 chars.
              USE FOR: trigger phrases. DO NOT USE FOR: anti-patterns.'
argument-hint: 'Optional hint for slash command invocation'
user-invocable: true          # true = also appears as /skill-name slash command
---

# Skill Name

## When to Use
- Specific trigger conditions

## Procedure
1. Step one
2. Step two — can reference bundled assets: [run script](./scripts/run.sh)
3. Step three
```

### Three Sources of Skills

Unlike instructions, prompts, and agents — skills can come from **three different places**:

```mermaid
graph TD
    subgraph Project ["📁 Project Skills (.github/skills/)"]
        P1["Your own team skills<br><small>Custom workflows for your codebase</small>"]
    end
    subgraph Extensions ["🔌 Extension-Provided Skills"]
        E1["GitHub PR Extension<br><small>create-pull-request<br>address-pr-comments<br>summarize-issue-pr</small>"]
    end
    subgraph BuiltIn ["⚙️ Built-in Copilot Skills"]
        B1["troubleshoot<br><small>Debug agent behavior via JSONL logs</small>"]
        B2["agent-customization<br><small>Create/fix .instructions.md, .agent.md files</small>"]
    end

    Project --> Copilot(("🤖 Copilot Agent"))
    Extensions --> Copilot
    BuiltIn --> Copilot

    classDef core fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#333;
    class Copilot core;
```

### Skills in This Project

| Skill | Source | Invoked When |
|-------|--------|--------------|
| `review-todo-implementation` | **This repo** (`.github/skills/`) | "Is this PR-ready?", "Review my endpoint", `/review-todo-implementation` |
| `troubleshoot` | Built-in Copilot | "Why did Copilot ignore my instructions?" |
| `agent-customization` | Built-in Copilot | "Create a new agent / fix my instructions file" |
| `create-pull-request` | GitHub PR extension | "Open a PR from this branch" |
| `address-pr-comments` | GitHub PR extension | "Fix the review comments on this PR" |
| `summarize-github-issue-pr-notification` | GitHub PR extension | "Summarize this PR / issue" |

### Skills vs Everything Else

| Feature | Loads When? | Bundles Assets? | Slash Command? | Source |
|---------|-------------|-----------------|----------------|--------|
| Instructions | Always (via `applyTo`) | No | No | Project / User |
| Prompts | Explicit (`Ctrl+Shift+P`) | No | Yes (`/prompt`) | Project / User |
| **Skills** | **Auto-detect or `/skill`** | **Yes** | **Yes (`/skill`)** | **Project / Extensions / Built-in** |
| Agents | Explicit (`@agent`) | No | No | Project / User |

### Why This Matters

- **Auto-loading:** Copilot decides when a skill is relevant — you don't have to remember to invoke it
- **Bundled assets:** Scripts and templates travel with the workflow — not scattered across the repo
- **Extension ecosystem:** Third-party skills (GitHub, Jira) extend Copilot's capabilities without you writing anything
- **Efficient:** Progressive loading means unused skills cost almost nothing

---

### ▶ DEMO 5 — Skills: Review Todo Implementation (Project-Authored Skill)

---

## 6. Custom Agents

### The Problem

> You ask Copilot to "implement this ticket." It creates 6 files, skips tests, uses the wrong architecture, and breaks your existing code. You spend 20 minutes undoing damage and re-prompting with more constraints.

**A general-purpose assistant tries to do everything — and does nothing perfectly.** In a real team, you don't ask the same person to plan the architecture AND write the code AND review the PR. You have roles. You have separation of concerns.

**What if your AI assistant had the same structure?**

### What It Is

Specialized Copilot personas defined in `.agent.md` files. Each agent has a specific role, set of rules, and constraints. You invoke them with `@agent-name` in Chat.

### How They Differ from Regular Chat

| Aspect | Regular Chat | Custom Agent |
|--------|--------------|--------------|
| Behavior | General-purpose | Role-specific |
| Rules | None beyond instructions | Explicit constraints in agent file |
| Identity | Generic assistant | "You are a senior FastAPI engineer" |
| Post-steps | None | "Run pytest, then pre-commit" |
| Guardrails | None | "Do not edit files" (planner) |

### Anatomy of an Agent File

```yaml
---
name: agent-name
description: One-line summary of the agent's role.
---

You are a [role].

Your job is to [primary responsibility].

Rules:
- What it must do
- What it must NOT do
- What it should do after completing

After completing, always [post-step instructions].
```

### Agents in This Project

**`@planner` — The Technical Lead**
- Analyzes requirements
- Produces implementation plans
- Identifies assumptions and risks
- Suggests test scenarios
- **NEVER edits files** — pure thinking

**`@fastapi-implementer` — The Senior Engineer**
- Reads all instruction files before writing code
- Implements using the layered architecture
- Writes tests alongside implementation
- Runs `pytest` + `pre-commit` and fixes failures
- Suggests PR creation when done

### Why Two Agents?

Same principle as engineering teams:

```mermaid
flowchart LR
    A("🧠 @planner<br>The Tech Lead") -->|"1. Think Before You Code"| B["Identifies risks, plans API,<br>writes test scenarios"]
    B -->|"Passes Plan To"| C("🤖 @fastapi-implementer<br>The Senior Engineer")
    C -->|"2. Execute With Discipline"| D["Writes code, tests,<br>lints, fixes issues"]
    
    classDef logic fill:#fff3e0,stroke:#0277bd,stroke-width:2px,color:#333;
    classDef action fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#333;
    class A logic;
    class C action;
```

**Key Benefit:** Separation prevents accidents — the planner CAN'T accidentally modify your code.

### When to Use Which

| Situation | Agent |
|-----------|-------|
| New ticket, unclear scope | `@planner` |
| Plan approved, ready to code | `@fastapi-implementer` |
| Quick question about approach | Regular Chat |
| Need code in one file | Regular Chat or Inline |

---

### ▶ DEMO 6 — Custom Agents: Plan Then Implement

---

## 7. Full Workflow — Ticket to PR

### The Problem

> A ticket lands in your sprint: "Add CRUD endpoints for Todos." You estimate 2–3 hours. By the time you've read requirements, planned the approach, written code, written tests, fixed lint errors, and drafted a PR description — the afternoon is gone. And you still might get review comments about inconsistent patterns.

**Every step in that chain is necessary, but most of it is mechanical.** The creative work is in the _decisions_, not in the typing.

**What if you could reduce the mechanical work to near-zero — and focus only on reviewing the output?**

### The Complete Pipeline

This is how all the features connect into a single development workflow:

```mermaid
flowchart TD
    A["🎫 JIRA TICKET<br/>'Add CRUD endpoints for Todos'"] -->|"Reads Requirements"| B("🧠 @planner agent")
    B -->|"Produces plan, no code changes"| C("🤖 @fastapi-implementer agent")
    C -->|"Writes code, tests, lints, fixes"| D("📝 prepare-pr prompt")
    D -->|"Generates PR description & Checklists"| E["🚀 git push + PR created<br/>CI runs, ready for review"]

    classDef default fill:#f9f9f9,stroke:#333,stroke-width:2px,color:#333;
    classDef agent fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#333;
    class B,C agent;
```

### What Gets Created

| File | Layer | Purpose |
|------|-------|---------|
| `src/database.py` | Infrastructure | SQLAlchemy engine + session + `get_db` |
| `src/todos/models.py` | Data | Todo SQLAlchemy ORM model |
| `src/todos/schemas.py` | Validation | Pydantic request/response models |
| `src/todos/exceptions.py` | Errors | Domain exception classes (`TodoNotFound`) |
| `src/todos/repository.py` | Persistence | SQL queries — no business logic |
| `src/todos/service.py` | Business Logic | Orchestration + raises domain exceptions |
| `src/todos/router.py` | API | Thin HTTP handlers, delegates to service |
| `src/main.py` | App | FastAPI initialization + router registration |
| `tests/conftest.py` | Test Infra | Fixtures + isolated SQLite DB |
| `tests/todos/test_router.py` | Tests | Full coverage (happy + unhappy paths) |

### The Result

> Empty `src/` and `tests/` folders → fully tested, linted, documented PR — shipped.

---

### ▶ DEMO 7 — Full Workflow: Ticket to PR Live

---

## Recap

| Feature | What It Does | Team Benefit |
|---------|--------------|--------------|
| Inline Completions | Suggests code as you type | Write faster |
| Copilot Chat | Conversational Q&A + commands | Understand + fix instantly |
| Custom Instructions | Auto-loaded rules for Copilot | Consistent output across team |
| Prompt Files | Reusable prompt templates | Standardized workflows |
| Skills | On-demand domain expertise with bundled assets | Extend Copilot without writing prompts |
| Custom Agents | Role-specific AI personas | Structured planning + execution |
| Full Workflow | All features combined | Ticket → PR in minutes |

### The Multiplier Effect

```mermaid
flowchart LR
    subgraph Without[Without Copilot: ~2.5 Hours]
        direction LR
        W1("Read Ticket<br>10m") --> W2("Plan Approach<br>20m") --> W3("Write Code<br>60m") --> W4("Write Tests<br>30m") --> W5("Fix Lint<br>15m") --> W6("PR Desc<br>10m")
    end

    subgraph With[With Copilot Workflow: ~15 Mins]
        direction LR
        C1("Read Ticket<br>2m") --> C2("@planner<br>3m") --> C3("@implementer<br>8m") --> C4("fix-precommit<br>1m") --> C5("prepare-pr<br>1m")
    end
    
    classDef slow fill:#ffebee,stroke:#e65100,stroke-width:2px,color:#333;
    classDef fast fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#333;
    class W1,W2,W3,W4,W5,W6 slow;
    class C1,C2,C3,C4,C5 fast;
```

---

## 🎤 Q&A and Open Discussion

- 🛠️ How could these agents fit into your current workflow?
- ✨ Which feature are you most excited to try out?
- ❓ Any challenges or concerns you see?

---

## 📚 Resources

- [GitHub Copilot Docs](https://docs.github.com/en/copilot)
- [VS Code Copilot Customization](https://code.visualstudio.com/docs/copilot/copilot-customization)
- This repo: `thite-amol/todos` — clone and try it yourself!
