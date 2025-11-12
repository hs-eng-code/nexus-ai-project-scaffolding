# Feature Workflow

> **Purpose**: Track ONE feature from start to completion. What you're DOING right now, not what the project is.

**Feature**: [Feature Name]
**Started**: [YYYY-MM-DD]
**Status**: [In Progress / Blocked / Complete]

---

## 🎯 Current Status

**Phase**: [1-4] - [UNDERSTAND / DESIGN / IMPLEMENT / VALIDATE]
**Progress**: [X of Y tasks complete]
**Next Task**: [Specific task marked with ← YOU ARE HERE below]

**Blockers**: [None / List any blockers]

---

## Phase 1: UNDERSTAND (Define what we're building)

> Answer: What are we building and why?

### User Story

```
As a [user role]
I want [functionality]
So that [business value]
```

### Acceptance Criteria

**This feature is done when**:
- [ ] [Criterion 1: specific, measurable, testable]
- [ ] [Criterion 2: specific, measurable, testable]
- [ ] [Criterion 3: specific, measurable, testable]

### Context Questions

**What we know**:
- [Known fact 1]
- [Known fact 2]

**What we need to clarify**:
- [ ] Q: [Question 1]
  - A: [Answer when resolved]
- [ ] Q: [Question 2]
  - A: [Answer when resolved]

### Success Metrics

**How we know it works**:
- [Metric 1: e.g., "User can complete action in < 30 seconds"]
- [Metric 2: e.g., "Error rate < 1%"]
- [Metric 3: e.g., "Works on mobile and desktop"]

### Phase 1 Exit Criteria

- [ ] Requirements clear and documented
- [ ] All questions answered
- [ ] Success criteria defined
- [ ] Stakeholder approved (if applicable)

---

## Phase 2: DESIGN (Plan the technical approach)

> Answer: How will we build it?

### Technical Approach

**High-level approach**: [2-3 sentences describing the solution]

**Why this approach**: [Rationale]

**Alternatives considered**: [What else we thought about and why we didn't choose it]

### Data Models

```
[Define data structures in your language]
```

### API/Interface Design

```
[Define your API endpoints, function signatures, or public interfaces]
```

### Error Handling

**Approach**: [From `.ai/principles.md` - your error handling standard]

**Error scenarios**:
- [Scenario 1]: [Error type and handling]
- [Scenario 2]: [Error type and handling]

### Testing Plan

**What to test**:
- **Unit tests**: [Which functions/classes]
- **Integration tests**: [Which integrations]
- **E2E tests**: [Which user flows, if any]

### Design Verification

> Check against `.ai/principles.md` principles:

- [ ] **Simplicity**: Is this the simplest approach that works?
- [ ] **Architecture**: Follows our architecture pattern?
- [ ] **Patterns**: Uses existing patterns appropriately?
- [ ] **Error handling**: Uses our standard approach?
- [ ] **Testing**: Test level matches complexity?

### Phase 2 Exit Criteria

- [ ] Technical approach decided and documented
- [ ] Data models defined
- [ ] APIs/interfaces designed
- [ ] Error handling planned
- [ ] Testing plan complete
- [ ] Design verified against principles

---

## Phase 3: IMPLEMENT (Build it)

> Execute the plan with numbered, trackable tasks.

### Task Numbering System

- **S001-S999**: Sequential implementation tasks
- **[P]**: Can run in parallel with previous task
- **[DEP: Sxxx]**: Depends on task Sxxx completing first

### Implementation Tasks

#### Setup & Infrastructure (S001-S005)

- [ ] **S001**: [Setup task - e.g., migrations, scaffolding, config]
- [ ] **S002**: [Additional setup task]

#### Core Implementation (S006-S020)

- [ ] **S006**: [Implement core business logic]
- [ ] **S007**: [Add validation or rules]
- [ ] **S008**: [Implement data access or persistence]
- [ ] **S009**: [Add error handling per your standard]

#### Interface/API Layer (S021-S030)

- [ ] **S021**: [Create public interface or endpoint]
- [ ] **S022**: [Add input validation]
- [ ] **S023**: [Add output formatting]

#### Testing (S031-S040)

- [ ] **S031**: [Unit tests for core logic]
- [ ] **S032**: [Integration tests for dependencies] [P]
- [ ] **S033**: [End-to-end or interface tests]

#### Documentation & Polish (S041-S050)

- [ ] **S041**: [Add documentation]
- [ ] **S042**: [Add code comments where needed]

### Phase 3 Exit Criteria

- [ ] All S### tasks completed
- [ ] Code follows `.ai/principles.md` principles
- [ ] All tests pass
- [ ] No compiler warnings/errors
- [ ] Code reviewed (if applicable)

---

## Phase 4: VALIDATE (Verify it actually works)

> Test empirically, not theoretically.

### Automated Validation

- [ ] **All tests pass**:
  ```bash
  [Your test command]
  ```
  **Result**: [Pass/Fail + coverage %]

- [ ] **Build succeeds**:
  ```bash
  [Your build command]
  ```
  **Result**: [Pass/Fail]

- [ ] **Linter passes**:
  ```bash
  [Your lint command]
  ```
  **Result**: [Pass/Fail]

### Functional Testing

**Test Case 1: [Happy path]**
- **Steps**: [What to do]
- **Expected**: [What should happen]
- **Actual**: [Fill after testing]
- **Status**: [ ] Pass / [ ] Fail

**Test Case 2: [Error scenario]**
- **Steps**: [How to trigger error]
- **Expected**: [How error is handled]
- **Actual**: [Fill after testing]
- **Status**: [ ] Pass / [ ] Fail

**Test Case 3: [Edge case]**
- **Steps**: [What to do]
- **Expected**: [What should happen]
- **Actual**: [Fill after testing]
- **Status**: [ ] Pass / [ ] Fail

### Quality Gates

> From `.ai/principles.md` Definition of Done:

- [ ] Implements all acceptance criteria (Phase 1)
- [ ] Follows architecture pattern
- [ ] Uses standard error handling
- [ ] Includes appropriate tests
- [ ] No code smells or principle violations
- [ ] [Your additional quality gates]

### Acceptance Verification

**Review acceptance criteria from Phase 1**:
- [ ] [Criterion 1] → Verified
- [ ] [Criterion 2] → Verified
- [ ] [Criterion 3] → Verified

### Stakeholder Validation

- [ ] **Demo completed**: [Date / N/A]
- [ ] **Feedback received**: [Summary or N/A]
- [ ] **Approved**: [ ] Yes / [ ] No / [ ] N/A

### Phase 4 Exit Criteria

- [ ] All automated checks pass
- [ ] All manual test cases verified
- [ ] Quality gates satisfied
- [ ] Acceptance criteria met
- [ ] Stakeholder approved (if required)

---

## Progress Log

> Daily notes on what got done. Keep it brief.

**[YYYY-MM-DD]**: [What was accomplished today]
- [Key achievement or blocker]
- [Next focus]

**[YYYY-MM-DD]**: [Yesterday]
- [Brief note]

**[YYYY-MM-DD]**: [Day before]
- [Brief note]

---

## For AI Assistants

### 🚨 This File is Your Task List

**When user says "continue"**:
1. Find first `[ ]` unchecked task in current phase
2. Check dependencies (all [DEP: Sxxx] tasks must be done)
3. Work on that task
4. Mark `[x]` when complete
5. Suggest next task

### Finding Next Task

**In Current Phase**:
- Look for first `[ ]` in current phase
- That's the next task (unless blocked by dependencies)

**Phase Transitions**:
- When all tasks in phase done → Check "Phase X Exit Criteria"
- If all exit criteria met → Move to next phase
- Update "Current Status" section

**Don't skip tasks** - dependencies matter!

### Applying Principles

**For every task, automatically**:
- Apply principles from `.ai/principles.md`
- Use patterns from `.ai/project.md` "Patterns in Use"
- Follow architecture from `.ai/project.md` "Architecture"
- Respect decisions from `.ai/project.md` "Key Decisions"
- Avoid gotchas from `.ai/project.md` "Known Gotchas"

**You don't need to ask** - principles, patterns, and decisions are already documented.

### Example Proactive Session

```
You: "Continue"

AI reads:
1. .ai/principles.md → Loads your principles and standards
2. .ai/project.md → Understands project (tech stack, architecture, patterns)
3. .ai/workflow.md → Finds next task (S007, Phase 3)

AI: "Continuing Feature X implementation.

Current: Phase 3 (Implement), Task S007/S040

Task S007: Add validation logic [DEP: S006]
✓ Dependency S006 complete

Implementing validation following your standards:
- Uses your error handling approach (from principles.md)
- Follows your architecture's organization (from project.md)
- Applies existing patterns (from project.md patterns)

[Generates code automatically applying all standards]

✓ Validation implemented
✓ Tests added per your standard
✓ Follows all quality gates

Marking S007 complete [x].

Next: S008 (Implement data access).
Continue?"
```

**That's proactive AI.**

### Updating This File

**Mark tasks complete** as you finish them:
- Change `[ ]` to `[x]`

**Update "Current Status"** when:
- Complete a task (increment progress)
- Move to new phase
- Encounter blocker

**Add to "Progress Log"** at end of session:
- What was accomplished
- Any blockers discovered
- What's next

**Move to next phase** when:
- All tasks in current phase `[x]`
- All exit criteria met

---

## Workflow Lifecycle

**One workflow = One feature**:
- Start: Create workflow.md when starting feature
- During: Update daily as you work
- Complete: Archive when feature is done

**Multiple features**:
- Create `workflow-[feature-name].md` for each
- Work on one at a time (focus), or in parallel if using git worktrees
- Each workflow tracks its own progress independently
- Archive completed workflows

**Archive location**: `.ai/archive/workflow-[feature-name]-completed-[date].md`

---

**This file tracks WHAT you're DOING. For WHAT the project IS, see `.ai/project.md`.**
