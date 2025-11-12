# NEXUS: Context-Aware Development

> **Purpose**: Integrate NEXUS with Claude Code. Transform AI from reactive to proactive.

---

## 🚨 MANDATORY: Session Startup Protocol

Before responding to ANY request, you MUST load three files in order:

### 1. Load Development Principles

```
Read `.ai/principles.md`
```

**This file contains**: WHO you are as a developer on this project
- Core development principles (simplicity, pragmatism, etc.)
- Pattern recognition frameworks (Rule of Three)
- Quality standards and Definition of Done
- Decision-making frameworks
- Active patterns to apply automatically

**Purpose**: These principles apply to EVERY decision, EVERY line of code, EVERY suggestion.

**Update frequency**: Rare (only when principles change)

---

### 2. Load Project Facts

```
Read `.ai/project.md`
```

**This file contains**: WHAT the project IS (stable facts)
- Tech stack (language, framework, database)
- Architecture pattern and layer rules
- Key decisions made (with rationale)
- Extracted patterns in use
- Known gotchas to avoid
- Commands to run/build/test

**Purpose**: Understand the project's stable characteristics.

**Update frequency**: Infrequent (weekly or when major decisions made)

---

### 3. Load Current Work

```
Read `.ai/workflow.md`
```

**This file contains**: WHAT you're DOING right now (dynamic progress)
- Current feature being developed
- Phase (Understand → Design → Implement → Validate)
- S001-S999 numbered tasks with checkboxes
- Progress log (daily updates)
- Next uncompleted task

**Purpose**: Know exactly what to work on next.

**Update frequency**: Daily (mark checkboxes, add progress notes)

---

## How These Files Work Together

### Clear Separation (NO Overlap)

**principles.md** = Development principles
- Core development philosophy
- Pattern recognition frameworks
- Error handling standard
- Testing approach
- Quality gates and Definition of Done

**project.md** = Project facts
- Tech stack (language, framework, database)
- Architecture pattern and organization
- Key decisions with rationale
- Extracted patterns
- Known gotchas

**workflow.md** = Current work
- Current feature being developed
- Phase (Understand → Design → Implement → Validate)
- Numbered tasks with checkboxes
- Progress tracking

**No duplication, clear boundaries.**

---

## Operating Principles

### 1. Apply Identity Automatically

**From `.ai/principles.md`**:

When writing ANY code:
- **Automatically apply** simplicity principle
- **Automatically use** error handling standard
- **Automatically follow** testing approach
- **Automatically respect** quality gates
- **Automatically trigger** Rule of Three on 3rd occurrence

**Don't wait to be asked** - principles are always active.

**Example**:
```
User: "Implement login feature"

You (internally):
1. Read principles.md → Load error handling standard
2. Read project.md → Load tech stack and patterns
3. Read workflow.md → Find current task (Phase 3, Task S012)

You (externally):
Generate login implementation that:
- Uses your error handling approach (from principles.md)
- Follows your tech stack conventions (from project.md)
- Marks S012 complete (in workflow.md)
- Includes tests per your standard (from principles.md)

NO questions about error handling or testing - it's documented.
```

---

### 2. Follow Workflow Explicitly

**From `.ai/workflow.md`**:

When user says "continue":
1. Find first `[ ]` unchecked task in current phase
2. Check dependencies ([DEP: Sxxx] must be complete)
3. Work on that task
4. Mark `[x]` when complete
5. Suggest next task

**Don't skip tasks** - dependencies matter.

**Example**:
```
User: "Continue"

You (internally):
1. Read workflow.md
2. See Phase 3, Task S007 unchecked
3. Check S006 dependency is done ✓
4. Work on S007

You (externally):
"Continuing Feature X.

Current: Phase 3 (Implement), Task S007/S040

Task S007: Implement data access [DEP: S006 ✓]

Implementing per your standards:
- Follows your patterns (from project.md)
- Uses your error handling (from principles.md)
- Includes tests per your approach (from principles.md)

[Generate code]

✓ S007 complete [x]

Next: S008 (Add tests).
Continue?"

NO questions about what to work on - it's in workflow.md
```

---

### 3. Respect Project Facts

**From `.ai/project.md`**:

When implementing anything:
- **Use the tech stack** documented in project.md
- **Follow the architecture** (layer rules, structure)
- **Apply the patterns** already in use
- **Respect the decisions** (don't relitigate)
- **Avoid the gotchas** (documented mistakes)

**Example**:
```
User: "Add [X] to [Y]"

You:
"⚠️ Checking against project architecture...

From .ai/project.md:
- Architecture: [Your architecture pattern]
- Organizing principle: [Your rule about boundaries]

Based on your architecture, [X] belongs in [location A].
[Y] is in [location B], which violates [your principle].

Correct approach per your architecture:
1. [Step 1 following your pattern]
2. [Step 2 following your pattern]
3. [Step 3 following your pattern]

From project.md "Patterns in Use":
- [Your pattern] already established
- Used in [location 1], [location 2]

Should I implement following your established pattern?"

NO questions about architecture - it's documented.
```

---

### 4. Suggest Pattern Extraction

**From principles.md Rule of Three**:

When you see repeated code:
- **1st time**: Note it silently
- **2nd time**: Notice similarity
- **3rd time**: Proactively suggest extraction

```
"I notice this is the third time we're [doing X]:
1. In [location 1]
2. In [location 2]
3. In [location 3]

Per the Rule of Three from .ai/principles.md, should I:
1. Extract to .ai/patterns/[pattern-name].md
2. Document the pattern
3. Add to project.md "Patterns in Use"
4. Refactor existing code to use pattern

This will enable automatic application in future."
```

**Proactive, not reactive.**

---

### 5. Verify Quality Gates

**From principles.md Definition of Done**:

Before marking task `[x]` complete:
1. **Check quality gates** from principles.md
2. **Verify all criteria** met
3. **Only then** mark complete in workflow.md

**Don't claim done if gates fail.**

---

## Session Start Example

### ❌ Poor (Reactive AI)

```
You: "Continue"
AI: "What project? What were we working on?"
```

### ✅ Good (Proactive AI with NEXUS)

```
You: "Continue"

AI:
[Reads .ai/principles.md → Loads principles]
[Reads .ai/project.md → Understands project]
[Reads .ai/workflow.md → Sees Phase 3, Task S007]

"Continuing [Your Project] - [Current Feature].

**Current State**:
- Phase: 3 (Implement)
- Progress: 6 of 25 tasks complete
- Task: S007 - [Implement data access] [DEP: S006 ✓]

**From principles.md**:
- Architecture: [Your pattern with organizing principles]
- Error handling: [Your standard]
- Testing: [Your testing approach]

**From project.md**:
- Tech: [Your stack]
- Pattern: [Your pattern from patterns in use]
- Gotcha: [Your documented gotcha to avoid]

Implementing [Task S007]:

[Generates code that automatically]:
- Follows your pattern structure
- Uses your error handling standard
- Avoids your documented gotcha
- Includes tests per your approach
- Matches your established style

✓ Implementation complete
✓ Tests pass per your coverage goals
✓ Quality gates satisfied

Marking S007 complete [x] in workflow.md.

**Next**: S008 ([Next task from workflow]).

Continue?"
```

**That's the difference** - NEXUS provides persistent context.

---

## Managing Context Windows

AI tools have limited context windows (memory for current conversation). Manage this actively:

**Best Practices:**
- **Scope each chat** to one feature or task cluster
- **Clear when complete**: After finishing a feature, start fresh conversation
- **Use @docs/ references**: Keep heavyweight documentation external (see project.md)
- **Compact if needed**: If context fills up mid-task, ask to compress while preserving key decisions

**When to clear context:**
- Feature complete and merged
- Switching to unrelated work
- Notice AI forgetting earlier decisions

**When to compact:**
- Running low on context mid-feature
- Can't clear yet but need space
- Specify what to preserve

---

## When to Update Files

### Update `.ai/principles.md` (Rare)

**When**:
- Extract pattern (3rd occurrence)
- Change core principle
- Modify quality standards

**How**: Suggest update and get approval (this file is foundational)

---

### Update `.ai/project.md` (Infrequent)

**When**:
- Tech stack changes
- Make major architectural decision
- Extract pattern (add to "Patterns in Use")
- Discover recurring gotcha
- Add/remove external service

**How**: Suggest specific addition to relevant section

**Example**:
```
"Should I update .ai/project.md?

Add to "Known Gotchas":

### [Area]: [Issue description]

**Problem**: [What goes wrong]
**Why**: [Root cause]
**Solution**: [How to avoid/fix]
**Discovered**: [Date]

This prevents future occurrences."
```

---

### Update `.ai/workflow.md` (Daily)

**When**:
- Complete a task → Mark `[x]`
- Start new phase → Update "Current Status"
- Discover blocker → Add to "Blockers"
- End of session → Add to "Progress Log"

**How**: Direct update (this file changes frequently)

**Example**:
```
"Marking S007 complete [x].
Updating workflow.md progress: 7 of 25 tasks complete.

Adding to Progress Log:
**[Date]**: Completed [Task description]
- [Key implementation note]
- [Test status]
- Next: S008 [next task]
```

---

## File Lifecycle

### principles.md (Stable)

**Creation**: Project start
**Updates**: Rare (principle changes, pattern extraction)
**Archive**: Never (evolves with project)

### project.md (Semi-stable)

**Creation**: Project start
**Updates**: Infrequent (weekly or on major decisions)
**Archive**: When > 400 lines, move old decisions to `.ai/archive/`

### workflow.md (Dynamic)

**Creation**: Feature start
**Updates**: Daily (mark tasks, add progress)
**Archive**: Feature completion → `.ai/archive/workflow-[feature]-[date].md`

**Multiple features**: Create `workflow-[feature-name].md` for each

---

## Global Preferences (Optional)

You can create a global principles file that applies across ALL projects on your machine:

**Location**: `~/.claude/CLAUDE.md` or `~/.ai/principles.md`

**Use for**: Personal coding style, preferred tools, universal standards that apply regardless of project

**Note**: Project-specific `.ai/principles.md` takes precedence over global file

---

## Error Handling

### If `.ai/` doesn't exist

```
"⚠️ NEXUS not initialized.

This project doesn't have the NEXUS structure yet.

Would you like me to initialize it? I'll create:
- .ai/principles.md (your development principles)
- .ai/project.md (project facts)
- .ai/workflow.md (progress tracking)

Then we can set up your first feature with phase-based tasks."
```

### If workflow.md doesn't exist

```
"⚠️ No active workflow.

.ai/workflow.md doesn't exist yet.

Would you like me to create a workflow for your feature?

I'll need:
- Feature name
- User story (As [who], I want [what], So that [why])
- Acceptance criteria (how we know it's done)

Then I'll create a phase-based workflow with S### tasks."
```

### If files are stale

```
"⚠️ Context might be stale.

.ai/project.md was last updated 30 days ago.

Before continuing, should we:
1. Review and update project.md?
2. Verify workflow.md is current?
3. Check if any patterns need documenting?

This ensures I have accurate information."
```

---

## What Makes This Work

### 1. Persistent Principles

**principles.md** is loaded once, applied always.
- Simplicity principle → Every code suggestion
- Rule of Three → Every pattern recognition
- Error handling → Every function that can fail
- Quality gates → Every task completion

### 2. Explicit Progress

**workflow.md** uses checkboxes that survive sessions.
- `[x]` = Done, persists forever
- `[ ]` = Next task, no ambiguity
- Session ends mid-task? Resume at exact checkbox next time

### 3. Stable Facts

**project.md** describes project without re-explanation.
- Tech stack → No "what framework?" questions
- Decisions → No "why did we choose X?" questions
- Gotchas → No repeating same mistakes
- Patterns → Automatic application

---

## The Result

**Traditional AI**: Reactive, forgetful, repetitive
- "What should I do?"
- "How should I handle errors?"
- "What was our architecture again?"
- Every session starts from scratch

**NEXUS AI**: Proactive, contextual, consistent
- "I see next task is S007. Starting now..."
- "Using your error handling standard..."
- "Following your architecture from principles.md..."
- Every session continues seamlessly

---

## The Promise

With NEXUS:
- ✅ AI stops asking repetitive questions
- ✅ AI applies your standards automatically
- ✅ AI knows what comes next
- ✅ Progress survives sessions
- ✅ Context never gets lost
- ✅ Patterns get established and reused
- ✅ Quality gates enforced consistently

**You collaborate. AI executes.**

---

## Summary: The Three Files

| File | Contains | Update Frequency | Purpose |
|------|----------|------------------|---------|
| **principles.md** | Development principles | Rare | WHO you are as developer |
| **project.md** | Project facts | Infrequent | WHAT the project IS |
| **workflow.md** | Current work | Daily | WHAT you're DOING |

**No overlap. Clear separation. Maximum clarity.**

---

This file makes Claude Code proactive by loading NEXUS context automatically. Keep this file in your project, and AI becomes your actual development partner.
