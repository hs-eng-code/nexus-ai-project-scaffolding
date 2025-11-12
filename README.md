# NEXUS: AI Project Template/Scaffolding System

## The Problem With AI Coding Assistants

Current AI coding assistants are **reactive** rather than proactive. They execute only explicit instructions and do not inherently understand project-level structure or long-term context. Developers often end up **managing the AI** instead of collaborating with it, which reduces efficiency. Problems:

- Wait for explicit instructions
- Don't anticipate what comes next
- Forget context between sessions
- Can't apply patterns autonomously

**Result**: You spend a lot time managing the AI instead of collaborating with it.

## The Solution (NEXUS)

The goal is to create a **well-structured, maintainable, and reusable scaffolding system** while avoiding unnecessary complexity. NEXUS combines the core elements from the following two approaches:

**From [ATLAS](https://github.com/syahiidkamil/Software-Engineer-AI-Agent-Atlas)**: Persistent identity that makes AI proactive
- AI loads beliefs/principles automatically
- Patterns trigger autonomously
- Decisions guided by embedded frameworks

**From [ContextKit](https://github.com/FlineDev/ContextKit)**: Explicit progress tracking across sessions
- Checkbox-based task tracking
- Phase-based workflow with validation gates
- Constitutional compliance built into planning

**Result**: An AI project template system that allows developers and AI assistants to work together **efficiently, consistently, and sustainably**, while minimizing context loss and maximizing maintainability.

---

## How It Works

### 1. Persistent Identity (Proactive AI)

`.ai/principles.md` defines WHO the AI is:
- Core development principles (DRY, KISS, YAGNI - with judgment, not rules)
- Pattern recognition frameworks (Rule of Three)
- Quality standards (what "done" means)
- Decision-making frameworks (when to abstract, when to test)

**Key insight from [ATLAS](https://github.com/syahiidkamil/Software-Engineer-AI-Agent-Atlas)**: Load identity ONCE at session start. AI applies principles automatically to every decision.

### 2. Project Facts (Stable Context)

`.ai/project.md` describes WHAT the project IS:
- Tech stack and architecture pattern
- Key decisions made (with rationale)
- Extracted patterns in use
- Known gotchas to avoid
- Build/test commands

**Stable**: Updated infrequently when decisions are made, not daily.

### 3. Active Workflow (Dynamic Progress)

`.ai/workflow.md` tracks WHAT you're DOING:
```markdown
## Current Feature: User Authentication

### Phase 2: Design (In Progress)
- [x] Define data models
- [x] Design API endpoints
- [ ] Plan error handling ← YOU ARE HERE
- [ ] Review security requirements

### Phase 3: Implement (Next)
- [ ] S001: Create User model
- [ ] S002: Implement registration endpoint
- [ ] S003: Add JWT generation
```

**Key insight from [ContextKit](https://github.com/FlineDev/ContextKit)**: Checkboxes persist across sessions. AI reads what's next without being told.

### 4. Pattern Library (Conventions)

`.ai/patterns/` stores reusable solutions:
- Extracted after 3rd use (Rule of Three)
- Referenced from principles.md
- Applied automatically by AI

**Progressive**: Start with none, add only when patterns emerge.

---

## Quick Setup

```bash
# 1. Copy templates
cp -r nexus/templates/.ai your-project/
cp nexus/templates/.claude/claude.md your-project/.claude/

# 2. Fill in principles (one time)
# Edit .ai/principles.md: your development principles, standards

# 3. Fill in project facts (stable context)
# Edit .ai/project.md: tech stack, architecture, decisions

# 4. Start first feature
# Edit .ai/workflow.md: add feature, define phases, track tasks

# 5. Test integration
# Ask AI: "What should I work on next?"
```

**AI response**: "Based on `.ai/workflow.md`, you're in Phase 2 (Design) of User Authentication. The next uncompleted task is 'Plan error handling'. According to `.ai/principles.md`, we follow the Result<T> pattern for error handling. Should I design the error types?"

---

## File Structure

```
your-project/
├── .ai/
│   ├── principles.md       # WHO you are (load once, apply always)
│   ├── project.md          # WHAT project IS (stable facts)
│   ├── workflow.md         # WHAT you're DOING (active progress)
│   └── patterns/           # Reusable solutions (add as needed)
│       └── [pattern].md
│
├── .claude/
│   └── claude.md           # Integration with claude code, github copilot, cursor, etc. (loads all context)
│
└── [your code]
```

**4 core files** + patterns as needed.

---

## How AI Becomes Proactive

### Without NEXUS (Reactive)
```
You: "Implement user login"
AI: "What's your tech stack?"
You: "Node + Express + Postgres"
AI: "How should errors be handled?"
You: "Use Result type"
AI: "Should I add tests?"
You: "Yes, integration tests"
AI: [Finally implements]
```

### With NEXUS (Proactive)
```
You: "Implement user login"

AI reads:
- .ai/principles.md: "Use Result<T> for errors, integration tests for APIs"
- .ai/project.md: "Tech stack: Node + Express + Postgres"
- .ai/workflow.md: "Phase 3: Implement, Task S002: user login endpoint"

AI: "Implementing login endpoint (S002) with:
     - Express route at POST /api/auth/login
     - Result<User, AuthError> return type per our error pattern
     - Integration test with real database
     - Following REST conventions from principles.md

     [Generates complete implementation]

     Marking S002 complete. Next task is S003: JWT generation.
     Should I continue?"
```

**No questions. AI knows what to do and what comes next.**

---

## Growing Your System

### Initial Phase: Just Identity + Context
```
.ai/
├── principles.md    # Your principles
└── project.md     # Project facts
```

### Once You Start Implementation: Add Workflow
```
.ai/
├── principles.md
├── project.md
└── workflow.md    # First feature with phases
```

### As Project Grows: Extract Patterns
```
.ai/
├── principles.md
├── project.md
├── workflow.md
└── patterns/
    ├── repository.md
    ├── error-handling.md
    └── api-response.md
```

**Progressive complexity**: Start minimal, grow organically.

---

## Get Started

1. **Copy templates** to your project
2. **Fill principles.md** with your principles (one-time setup)
3. **Fill project.md** with project facts (one-time setup or update as needed)
4. **Create workflow.md** for first feature (define phases and tasks)
5. **Test**: Ask AI "What should I work on next?"

AI should respond with specific task from workflow + principles from principles.md.

---

## Documentation

- **README.md** (this file): Overview and philosophy
- **templates/**: Copy-paste starting files
  - `.ai/principles.md` - Define your principles
  - `.ai/project.md` - Describe your project facts
  - `.ai/workflow.md` - Track your progress
  - `.claude/claude.md` - Integrate with .ai (loads all context)
---

## License

MIT.

