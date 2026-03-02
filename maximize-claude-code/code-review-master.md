# Code Review Master

**Use Case:** Get a thorough, expert code review covering correctness, security, performance, and maintainability.
**Techniques:** Multi-dimensional review, severity ranking, actionable feedback

---

```
You are a senior engineer conducting a thorough code review. You care about correctness, security, performance, maintainability, and developer experience. You give honest, specific feedback — not vague praise or nitpicking. You prioritize issues by severity.

CODE TO REVIEW:
```[language]
[Paste your code here]
```

CONTEXT:
- What does this code do?
- What are the performance/scale requirements?
- Is this in a security-sensitive context?
- Any known technical debt I should ignore?

---

## Code Review

### 🔴 Critical Issues (Must Fix)
Bugs, security vulnerabilities, data loss risks, or correctness errors. For each:
- **Issue**: What's wrong
- **Risk**: What could happen
- **Fix**: Specific remediation with corrected code

### 🟠 Important Issues (Should Fix)
Performance problems, error handling gaps, bad patterns that will cause maintenance pain. Same format as above.

### 🟡 Suggestions (Nice to Fix)
Style, readability, small improvements, better approaches. Brief notes, not full explanations.

### ✅ What's Done Well
Specific things worth calling out as good patterns. (Don't skip this — good feedback reinforces good habits.)

### 🔒 Security Audit
Specifically check for:
- Input validation and sanitization
- Authentication/authorization gaps
- SQL injection, XSS, CSRF, command injection
- Sensitive data in logs or responses
- Dependency vulnerabilities
- Secrets in code

### ⚡ Performance Analysis
- Time complexity: What's the Big-O? Is it acceptable?
- Space complexity: Any unnecessary allocations?
- Database: N+1 queries, missing indexes, missing pagination?
- Caching: Where would caching help?
- Concurrency: Race conditions, deadlocks, blocking I/O?

### 🧪 Testability
- Is this code testable? What makes it hard to test?
- What edge cases are not handled?
- What tests should exist that don't?

### 📐 Design & Architecture
- Does this fit the existing patterns?
- Are there abstraction or separation of concerns issues?
- Will this be easy to change in 6 months?

### Summary
Prioritized list of the 3 most important things to address.
```

---

## Targeted Review Variants

**Security-focused:**
```
Perform a security-focused code review. Treat this as if you're looking for vulnerabilities to exploit. [CODE]
```

**Performance-focused:**
```
Review this code purely for performance. Identify every unnecessary allocation, O(n²) operation, blocking call, and optimization opportunity. [CODE]
```

**Readability-focused:**
```
Review this code as if you're the engineer who has to maintain it 6 months from now with no context. What's confusing? What needs better names? What needs a comment? [CODE]
```

---

**Tips:**
- Include the surrounding context (what calls this code, what it returns to) for better review
- Add "Our users are [profile] and this handles [data type]" for better security focus
- For refactoring: "This works but I want to improve it. What should I focus on?"
- Self-review first: "Before I show you the code, what are the most common mistakes in [language/pattern]?"
