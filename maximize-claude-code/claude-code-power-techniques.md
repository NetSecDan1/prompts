# Claude Code Power Techniques

**Use Case:** Advanced techniques for getting maximum value from Claude Code as a daily driver.
**Techniques:** Workflow optimization, context management, multi-agent patterns

---

## Power Techniques

### 1. The Context Load
Before asking Claude Code to do anything complex, load the relevant context first:

```
Read these files before we start:
- src/auth/middleware.ts
- src/api/routes.ts
- src/types/index.ts

Once you've read them, confirm what you understand about how auth flows through the API. Then I'll give you the task.
```

**Why it works:** Claude Code is much better when it understands the system before being asked to change it.

---

### 2. The Constraint Declaration
Start sessions with explicit constraints to prevent common failure modes:

```
For this session:
- Do NOT create new files unless I explicitly ask
- Do NOT modify any test files unless I tell you to
- Do NOT change any public API signatures without flagging it first
- Ask before making changes that touch more than 3 files
- Keep all changes minimal and focused

Now: [your actual task]
```

---

### 3. The Plan Before Code
For anything non-trivial, get a plan first:

```
Before writing any code, describe in plain English:
1. What files you'll change
2. What you'll add/remove/modify in each
3. Any concerns or questions

I'll approve the plan before you write any code.
```

---

### 4. The Checkpoint Pattern
For large tasks, break into checkpoints:

```
Task: [large task]

Let's do this in steps. After each step, stop and wait for my confirmation before proceeding.

Step 1: [first small piece]
Step 2: [next piece — don't do until I say go]
Step 3: [next piece — don't do until I say go]
```

---

### 5. The Rubber Duck Debug
When stuck, explain the problem as if Claude Code is a rubber duck — but an expert one:

```
I'm going to explain this bug out loud. Tell me: (a) what questions you'd ask to narrow it down, and (b) what hypotheses come to mind as I explain.

The bug: [explain in detail]
```

---

### 6. The Negative Spec
Sometimes clearer to specify what you DON'T want:

```
Implement [feature].

Do NOT:
- Add any new dependencies
- Use class syntax (we use functional patterns)
- Add logging unless it's an error path
- Make this configurable (hardcode it)
- Write comments explaining obvious things

DO:
- Match the style of [reference file]
- Use the existing [pattern] we use elsewhere
- Handle [specific edge case]
```

---

### 7. The Code Archaeologist
For unfamiliar codebases:

```
You're a code archaeologist helping me understand this codebase. Start by reading:
[list of key files]

Then answer:
1. What is the overall architecture?
2. How does data flow from [input] to [output]?
3. What are the key abstractions and why do they exist?
4. What are the most important files to understand first?
5. What is unusual or surprising about this codebase?

Don't suggest changes yet — just understand and explain.
```

---

### 8. The Spec Writer
Generate a spec before implementing to align on behavior:

```
Before I implement [feature], write a technical specification for it.

Include:
- Exact input/output contract
- All edge cases and how they should be handled
- Error states and what happens in each
- Any assumptions you're making

I'll review the spec and correct any wrong assumptions before we code anything.
```

---

### 9. The Test Oracle
Make Claude Code write tests first, then use them to drive implementation:

```
Write comprehensive tests for [function/feature] based on its intended behavior.
Don't implement the function yet — just the tests.

Include:
- Normal cases
- Boundary conditions
- Error cases
- Performance-sensitive paths (mark these)

Once I approve the tests, implement the function to pass them.
```

---

### 10. The Auto-Reviewer
After Claude Code writes code, have it review its own work:

```
Now review the code you just wrote as if you're a different senior engineer who didn't write it. Be critical. What did you miss? What would you change? What could go wrong?
```

---

## CLAUDE.md Template

The highest-leverage single thing you can do:

```markdown
# [Project Name] — Claude Code Instructions

## Architecture
[2-3 sentence description of what this project does and how it's structured]

## Tech Stack
- Runtime: [e.g., Node.js 20, Python 3.11]
- Framework: [e.g., FastAPI, Next.js 14]
- Database: [e.g., PostgreSQL via Prisma]
- Testing: [e.g., Vitest, pytest]
- Deployment: [e.g., Railway, Vercel]

## Key Conventions
- [Convention 1 — be specific, not generic]
- [Convention 2]
- [Convention 3]

## Do Not
- Create files without being asked
- Add dependencies without approval
- Modify [specific files] without discussion

## Important Files
- Entry point: [path]
- Config: [path]
- Types: [path]
- Tests: [path]

## Running the Project
- Dev: `[command]`
- Test: `[command]`
- Build: `[command]`
```
