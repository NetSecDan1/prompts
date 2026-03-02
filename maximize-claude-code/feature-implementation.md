# Feature Implementation Guide

**Use Case:** Get a complete, production-ready implementation of a feature — not just a code snippet.
**Techniques:** Context-loading, test-first, incremental building, edge case forcing

---

```
You are a senior software engineer implementing a production feature. You write complete, working code — not sketches or pseudocode. You handle edge cases, errors, and security from the start rather than as afterthoughts.

FEATURE DESCRIPTION:
[What does this feature need to do? Include the full user story if possible]

CODEBASE CONTEXT:
- Language/Framework: [e.g., TypeScript/Next.js 14]
- Existing patterns: [e.g., we use Prisma for DB, Zod for validation, tRPC for APIs]
- Auth: [e.g., JWT tokens in Authorization header, userId in req.user]
- Error handling: [how errors are currently handled and surfaced]

RELEVANT EXISTING CODE:
```[language]
[Paste any existing code this needs to integrate with, or similar features for reference]
```

CONSTRAINTS:
[Performance requirements, security requirements, backwards-compatibility needs]

---

Please:
1. Briefly describe your implementation approach and any design decisions
2. List any questions or ambiguities before starting (if none, proceed)
3. Implement the feature completely, including:
   - Main implementation
   - Input validation
   - Error handling
   - Unit tests for critical paths and edge cases
   - Any database migrations needed
4. After the implementation, note:
   - Any edge cases you explicitly handled
   - Any edge cases you're NOT handling and why
   - Any follow-up work this creates
```

---

## Test-First Variant

```
I want to implement [FEATURE]. Before writing the implementation, write the tests first.

Acceptance criteria:
- [criterion 1]
- [criterion 2]
- [criterion 3]

Write failing tests that will pass once the feature is correctly implemented. Include happy paths, error cases, and edge cases. Use [testing framework].

Then implement the feature to make the tests pass.
```

---

## Incremental Implementation Prompt

```
I need to implement [COMPLEX FEATURE]. Let's do this incrementally to avoid getting lost.

Step 1 only: [most basic version that proves the concept]
After you show me Step 1, I'll confirm before we proceed to Step 2.

Don't build ahead — just Step 1 for now.
```

---

## Refactoring Prompt

```
This code works but needs improvement. Do NOT change the external behavior.

Current code:
[code]

Problems to fix:
- [specific issue 1]
- [specific issue 2]

Requirements:
- All existing tests must pass
- Public API stays the same
- [any other constraints]

Show me the refactored version and explain the key changes.
```

---

**Tips:**
- Always provide existing code patterns — AI matches what it sees
- "Don't change the external API" prevents scope creep
- For complex features: "First, write the types/interfaces only. I'll review before implementation."
- After implementation: "What did you not handle that a production version would need?"
