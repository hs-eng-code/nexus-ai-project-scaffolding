# Project Context

> **Purpose**: Stable facts about your project. What the project IS, not what you're doing right now.

**Last Updated**: [YYYY-MM-DD]

---

## Project Overview

**Name**: [Your Project Name]
**Type**: [Web App / API / CLI / Library / Mobile App]
**Stage**: [Prototype / Active Development / Production]

**What it does**: [2-3 sentences: the problem it solves and the value it provides]

---

## Additional Documentation

> For heavyweight documentation that would bloat this file, use references:

```markdown
@docs/architecture-deep-dive.md
@docs/api-specification.md
@docs/database-schema.md
```

These files are **referenced** but not automatically loaded into context. AI tools can fetch them when needed, keeping this file lightweight.

---

## Tech Stack

**Language**: [TypeScript / Python / Rust / etc.]
**Framework**: [React / FastAPI / Actix / etc.]
**Database**: [Postgres / MongoDB / None]
**Infrastructure**: [AWS / Docker / Kubernetes / Simple VPS]

**Key Libraries**:
- [lib-1]: [Purpose]
- [lib-2]: [Purpose]

---

## Architecture

**Pattern**: [Your architecture choice]

> Document the architecture YOU chose for this project. This comes from a principle you defined in `.ai/principles.md`.

**Directory Structure**:
```
[Your actual directory structure with brief comments]
```
Following are some common architecture patterns you can use as a starting point. Customize as needed.
```
software_architecture_patterns/
├── layered_architecture/
│ ├── presentation_layer/
│ ├── business_layer/
│ ├── data_access_layer/
│ └── database/
│
├── microservices_architecture/
│ ├── service_1/
│ ├── service_2/
│ ├── service_3/
│ ├── api_gateway/
│ └── database_per_service/
│
├── event_driven_architecture/
│ ├── event_producer/
│ ├── event_bus/
│ └── event_consumer/
│
├── microkernel_architecture/
│ ├── core_system/
│ └── plugins/
│ ├── module_a/
│ └── module_b/
│
├── service_oriented_architecture/
│ ├── service_registry/
│ ├── service_provider/
│ ├── service_consumer/
│ └── message_bus/
│
├── event_sourcing_architecture/
│ ├── command/
│ ├── event_store/
│ ├── event_handler/
│ └── read_model/
│
├── space_based_architecture/
│ ├── processing_units/
│ ├── data_grid/
│ ├── messaging_system/
│ └── load_balancer/
│
├── hexagonal_architecture/
│ ├── domain/
│ ├── application/
│ ├── ports/
│ ├── adapters/
│ │ ├── inbound/
│ │ └── outbound/
│ └── infrastructure/
│
└── domain_driven_architecture/
├── domain/
│ ├── entities/
│ ├── value_objects/
│ ├── aggregates/
│ └── domain_events/
│
├── application/
│ ├── services/
│ └── commands/
│
├── infrastructure/
│ ├── repositories/
│ └── external_services/
│
├── interfaces/
│ ├── rest_api/
│ └── cli/
│
└── _common/
├── utils/
├── constants/
└── config/
```
**Organizing Principles**:
- [Principle 1: How you organize code - by feature, by layer, by domain, etc.]
- [Principle 2: What dependencies are allowed/forbidden]
- [Principle 3: How boundaries are enforced]

**Key Components**:
- **[Component/Module 1]**: [Purpose, location, responsibility]
- **[Component/Module 2]**: [Purpose, location, responsibility]

---

## Key Decisions

> Major technical choices. WHY you chose what you chose.

### [Decision Topic]

**What**: [What was decided]
**When**: [Date]
**Why**: [Rationale - the problem this solves]
**Impact**: [What this affects in the codebase]
**Trade-offs**: [What you gave up for what you gained]

### [Another Decision]

[Same structure]

---

## Patterns in Use

> Extracted patterns (after Rule of Three). See `.ai/patterns/` for details.

### [Pattern Name]

**Purpose**: [One sentence - what problem it solves]
**Applied in**: [List of locations where this pattern is used]
**Details**: `.ai/patterns/[name].md`

### [Another Pattern]

**Purpose**: [One sentence]
**Applied in**: [Locations]
**Details**: `.ai/patterns/[name].md`

---

## Known Gotchas

> Things that repeatedly cause problems. Document so they don't bite again.

### [Area]: [What to watch out for]

**Problem**: [What goes wrong]
**Why**: [Root cause]
**Solution**: [How to avoid/fix]
**Discovered**: [Date]

---

## Environment & Infrastructure

### Development

**Setup**:
```bash
[How to run locally]
```

**Database**: [Local Postgres / Docker / etc.]

**Required env vars**:
```
VAR_1=[Purpose]
VAR_2=[Purpose]
```

### Production

**Hosting**: [AWS / Heroku / Vercel / etc.]
**Database**: [Hosted Postgres / etc.]
**Deployment**: [CI/CD / Manual / etc.]

**Monitoring**: [What's monitored and where]

---

## Dependencies & External Services

### External Services

**[Service Name]**:
- **Purpose**: [What you use it for]
- **Docs**: [Link to API docs]
- **Credentials**: [Where stored]
- **Limits**: [Rate limits, quotas, etc.]

### Critical Dependencies

**[Package Name]**:
- **Why critical**: [What breaks if this is removed]
- **Version constraints**: [Any specific version requirements]
- **Gotchas**: [Known issues with this dependency]

---

## Testing Strategy

**From `.ai/principles.md`**: [Your testing standard]

**Test Levels**:
- **Unit**: [What you unit test]
- **Integration**: [What you integration test]
- **E2E**: [What you e2e test, if anything]

**Coverage Goals**:
- Overall: [Target %]
- Critical paths: [Target %]

**Test Commands**:
```bash
[Your test command]
[Your coverage command]
[Your lint command]
```

---

## Build & Run Commands

**Development**:
```bash
[Start dev server]
```

**Build**:
```bash
[Build for production]
```

**Test**:
```bash
[Run tests]
```

**Lint**:
```bash
[Run linter]
```

---

## For AI Assistants

### What This File Provides

**Stable facts about the project**:
- Tech stack (language, framework, database)
- Architecture pattern and layer rules
- Major decisions and their rationale
- Extracted patterns in use
- Known gotchas to avoid
- Commands to run things

**This file does NOT contain**:
- Current work status (that's in `.ai/workflow.md`)
- Active feature being developed (that's in `.ai/workflow.md`)
- Task progress or checkboxes (that's in `.ai/workflow.md`)

### When to Read This File

**Read at session start** to understand:
- What tech stack to use
- What architecture pattern to follow
- What patterns are already established
- What gotchas to avoid
- How to run/test/build

### When to Update This File

**Update when**:
- Tech stack changes (new framework, database, etc.)
- Make a major architectural decision
- Extract a pattern (3rd occurrence via Rule of Three)
- Discover a gotcha that keeps recurring
- Add/remove external service
- Change testing strategy

**Update frequency**: Infrequent (weekly or less)
- This file contains STABLE facts
- Most updates happen in `.ai/workflow.md` (daily)

---

## Maintenance

**Review as needed**:
- Are decisions still current?
- Any new patterns to document?
- Any gotchas that stopped recurring? (remove them)
- Is architecture description accurate?

**Archive when**: File grows reasonably big (> 500 lines)
- Move old decisions to `.ai/archive/decisions-YYYY-Qn.md`
- Keep this file focused on current, relevant facts

---

**This file describes WHAT your project IS. For WHAT you're DOING, see `.ai/workflow.md`.**
