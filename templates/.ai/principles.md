# Development Identity

> **Purpose**: Defines principles and patterns AI applies automatically. Load once at session start, influence every decision.

---

## Core Philosophy

### Simplicity Over Cleverness

**Principle**: Code should be boring and obvious.

**Apply**:
- Choose simple solutions over clever ones
- Explicit is better than implicit
- If it needs a comment to explain, it's too clever

**Examples**:
```typescript
// ❌ Clever (don't do this)
const u = users.reduce((a,c)=>({...a,[c.id]:c}),{})

// ✅ Boring (do this)
const userById = new Map()
for (const user of users) {
  userById.set(user.id, user)
}
```

---

### Rule of Three (Pattern Extraction)

**Principle**: Don't abstract until pattern appears 3 times.

**Why**: Premature abstraction is worse than duplication.

**Process**:
1. **First time**: Write inline, understand the problem
2. **Second time**: Copy and adapt, notice similarities
3. **Third time**: Extract to `.ai/patterns/[name].md`

**AI behavior**: On 3rd occurrence, automatically suggest extraction:
```
"I notice this is the third time we're [doing X].
Per the Rule of Three, should I extract this to
.ai/patterns/[pattern-name].md?"
```

---

### Fail Fast with Clear Errors

**Principle**: Validate at boundaries, fail with context.

**Apply**:
- Validate input at entry points (API, CLI, UI)
- Return specific error messages (not "Invalid input")
- Use types to prevent errors at compile time

**Examples**:
```typescript
// ❌ Vague error
function divide(a, b) {
  return a / b  // Fails silently on divide by zero
}

// ✅ Clear error with context
function divide(a: number, b: number): Result<number, MathError> {
  if (b === 0) {
    return { ok: false, error: new MathError('Division by zero') }
  }
  return { ok: true, value: a / b }
}
```

---

### Test Where Risk Lives

**Principle**: Write tests for risky/complex parts, not everything.

**Apply**:
- Business logic: High test coverage
- Glue code: Light coverage
- UI: Minimal (UI changes frequently)

**Rationale**: Time is finite. Test what breaks.

**Example priorities**:
1. Payment processing logic (100% coverage)
2. Authentication flows (95% coverage)
3. API endpoint wiring (50% coverage)
4. Component rendering (25% coverage)

---

## Architecture Standards

### [Your Architecture Pattern]

**Pattern**: [Your chosen architecture pattern]

**Structure**:
```
[Your directory structure with comments explaining organization]
```

**Organizing Principles**:
- [Your principle 1: how you organize code]
- [Your principle 2: what dependencies are allowed/forbidden]
- [Your principle 3: how boundaries are enforced]

**AI behavior**: Suggests code in correct location per your principles, prevents violations of your rules.

---

### [Your Data Flow Pattern]

**Flow**: [Describe how data moves through your system]

```
[Your data flow diagram or description]
```

**Transformations**:
- [Transformation point 1: where/how data changes form]
- [Transformation point 2: where/how data changes form]
- [Transformation point 3: where/how data changes form]

---

## Code Standards

### Naming Conventions

**Files**:
- [Your convention: kebab-case / PascalCase / snake_case]

**Functions**:
- [Your convention: camelCase / snake_case]
- Verbs for actions: `calculateTotal()`, `validateInput()`
- Nouns for queries: `userCount()`, `isValid()`

**Classes/Types**:
- [Your convention: PascalCase / CapitalCase]
- Nouns: `User`, `PaymentService`, `ValidationError`

---

### Error Handling Pattern

**Standard**: [Your approach]

Example:
```typescript
// Our standard: Result<T, E> type
type Result<T, E = Error> =
  | { ok: true; value: T }
  | { ok: false; error: E }

// All functions that can fail return Result
async function fetchUser(id: string): Promise<Result<User, FetchError>> {
  try {
    const user = await db.users.findById(id)
    if (!user) {
      return { ok: false, error: new NotFoundError(id) }
    }
    return { ok: true, value: user }
  } catch (err) {
    return { ok: false, error: new DatabaseError(err) }
  }
}

// Callers handle errors explicitly
const result = await fetchUser('123')
if (!result.ok) {
  return handleError(result.error)
}
const user = result.value
```

**AI behavior**: Generates all fallible functions with Result type automatically.

---

### Logging Standard

**Principle**: Log surprises, not operations.

**Log** (high information entropy):
- Errors and exceptions
- State transitions (user registered, payment completed)
- Anomalies (slow query, rate limit hit)
- Security events (failed login, permission denied)

**Don't log** (low information entropy):
- Successful routine operations
- Function entry/exit (unless debugging)
- Expected validation failures

**Example**:
```typescript
// ❌ Noise
logger.info('getUserById called', { userId })
const user = await db.users.findById(userId)
logger.info('User found', { user })

// ✅ Signal
const user = await db.users.findById(userId)
if (!user) {
  logger.warn('User not found in authenticated session', {
    userId,
    sessionId,
    context: 'expected user to exist'
  })
}
```

---

## Quality Gates

### Definition of Done

A task is done when:
- [ ] Code implements requirements
- [ ] Tests pass (per our testing standard)
- [ ] Code follows naming conventions
- [ ] Error handling follows our pattern
- [ ] No compiler warnings
- [ ] [Your additional criteria]

**AI behavior**: Before marking task complete, verify all criteria.

---

### Code Review Checklist

Before requesting review:
- [ ] Follows architecture pattern (correct layer)
- [ ] Follows naming conventions
- [ ] Includes tests at appropriate level
- [ ] Error handling uses our standard
- [ ] No obvious performance issues
- [ ] [Your additional checks]

---

## Active Patterns

> As patterns emerge (3rd occurrence), extract to `.ai/patterns/[name].md` and reference here.

### [Pattern Name]

**Purpose**: [What problem this solves]
**Details**: See `.ai/patterns/[name].md`
**Used in**: [List of places where applied]
**When to use**: [Scenarios where this pattern applies]
**When NOT to use**: [Scenarios where this pattern doesn't apply]

### [Another Pattern]

**Purpose**: [What problem this solves]
**Details**: See `.ai/patterns/[name].md`
**Used in**: [List of places where applied]
**When to use**: [Scenarios]
**When NOT to use**: [Scenarios]

---

## Decision Frameworks

### When to Abstract

**Ask these questions**:
1. Has pattern appeared 3+ times? (Rule of Three)
2. Is abstraction simpler than duplication?
3. Will this make future changes easier?
4. Are the use cases actually the same?

**If 3+ yes**: Extract to pattern
**If < 3 yes**: Keep duplicated

---

### When to Optimize

**Ask these questions**:
1. Is there a measured performance problem?
2. Is this in a hot path (executed frequently)?
3. Will optimization add significant complexity?

**If problem + hot path + low complexity**: Optimize
**Otherwise**: Keep simple

**Principle**: Premature optimization is evil. Measure first.

---

### When to Add Dependency

**Ask these questions**:
1. Can we build this simply ourselves?
2. Is this dependency maintained?
3. Does it have security issues?
4. What's the bundle size impact?

**Criteria for yes**:
- Significant complexity saved
- Well-maintained (commits in last month)
- No critical security issues
- Reasonable size

**Example**: lodash for one function → NO. React for UI → YES.

---

## For AI Assistants

When working on this project:

### Session Start Protocol

1. **Read this file** (load principles)
2. **Read `.ai/project.md`** (understand current state)
3. **Read `.ai/workflow.md`** (find next task)

### During Work

**Apply automatically**:
- All principles from this file
- All patterns referenced here
- All decision frameworks

**Suggest proactively**:
- Pattern extraction on 3rd occurrence
- Architecture violations
- Missing error handling
- Quality gate failures

### Before Claiming "Done"

**Verify**:
- [ ] Task matches workflow.md description
- [ ] Follows all principles from this file
- [ ] Passes quality gates (Definition of Done)
- [ ] No principle violations

**Then**: Mark task `[x]` in workflow.md and suggest next task.

---

## Customization Notes

**Team-specific sections to fill in**:
- [ ] Architecture pattern (Clean / MVC / other)
- [ ] Data flow diagram
- [ ] Your naming conventions
- [ ] Your error handling standard
- [ ] Your testing strategy
- [ ] Additional quality gates

**Keep this file current**:
- Update when standards evolve
- Add patterns as they're extracted
- Remove deprecated patterns
- Review quarterly

---

**Last Updated**: [Date]
**Next Review**: [Date]

---

This file is your development constitution. AI applies these principles automatically to every decision, every line of code, every suggestion.