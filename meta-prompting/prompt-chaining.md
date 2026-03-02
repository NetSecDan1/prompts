# Prompt Chaining Patterns

**Use Case:** Complex tasks that require multiple AI steps, where the output of one prompt feeds into the next.
**Techniques:** Pipeline prompting, map-reduce patterns, critique-and-revise loops, verification chains

---

## The Critique-Revise Loop

A two-prompt chain that dramatically improves output quality:

### Prompt 1 — Generate
```
[Your normal prompt to generate the content]
```

### Prompt 2 — Critique
```
Here is a [type of content] that was just written:

[PASTE OUTPUT FROM PROMPT 1]

Critique it harshly. Specifically:
- What is weak, vague, or unconvincing?
- What assumptions are wrong or unjustified?
- What is missing that it should include?
- What should be cut because it adds noise?
- What's the single biggest improvement that would make this dramatically better?

Do NOT rewrite it yet — just critique.
```

### Prompt 3 — Revise
```
Here is the original content:
[PASTE PROMPT 1 OUTPUT]

Here is the critique:
[PASTE PROMPT 2 OUTPUT]

Now rewrite the content incorporating all valid criticisms. The revised version should be significantly better than the original.
```

---

## The Research-Then-Write Chain

### Prompt 1 — Research
```
I'm about to write [content type] about [topic].

Before I write, help me research:
1. Key facts and statistics I should know
2. Common arguments on all sides
3. The most important expert perspectives
4. Common mistakes or misconceptions to avoid
5. The 3 most insightful things I could say that most people don't say

Output this as structured notes, not prose.
```

### Prompt 2 — Outline
```
Here are my research notes:
[PASTE PROMPT 1 OUTPUT]

Create an outline for [content type]. For each section:
- Heading
- Main point to make
- 1-2 specific pieces of evidence or examples to use
- Transition to next section

Don't write the content yet — just the skeleton.
```

### Prompt 3 — Draft
```
Here is my research:
[PASTE PROMPT 1 OUTPUT]

Here is my outline:
[PASTE PROMPT 2 OUTPUT]

Now write the full draft. Use the outline as a guide but write with flow and voice. Don't just fill in the blanks — write something genuinely good.
```

### Prompt 4 — Polish
```
Here is my draft:
[PASTE PROMPT 3 OUTPUT]

Polish this for:
- Stronger opening sentence
- Tighter sentences (cut filler words)
- Better transitions between sections
- More specific examples where it's vague
- A stronger conclusion

Show the polished version, not tracked changes.
```

---

## The Plan-Execute-Verify Chain (For Code)

### Prompt 1 — Plan
```
I need to implement: [feature]

Before writing any code:
1. Describe your implementation approach
2. List what files you'll create/modify
3. Identify edge cases you'll handle
4. Flag any concerns or questions

Wait for my approval before proceeding.
```

### Prompt 2 — Implement
```
Plan approved. Implement it. [PASTE PLAN FROM PROMPT 1 for context]
```

### Prompt 3 — Self-Review
```
You just implemented: [feature]

Here's the code:
[PASTE IMPLEMENTATION]

Review it as if you're a different engineer. Check for:
- Bugs or logical errors
- Security issues
- Performance problems
- Missing error handling
- Edge cases not covered

List all issues found, then suggest fixes.
```

### Prompt 4 — Fix
```
Fix all issues identified in this review:
[PASTE REVIEW FROM PROMPT 3]

Show only the changed code with context.
```

---

## The Argument-Steelman-Synthesis Chain

### Prompt 1 — My Argument
```
Help me make the strongest possible case FOR: [position]
```

### Prompt 2 — Opposition
```
Now make the strongest possible case AGAINST: [position]
(Use [PASTE PROMPT 1 OUTPUT] to specifically rebut my arguments)
```

### Prompt 3 — Synthesis
```
You've now seen the strongest arguments on both sides:
FOR: [PASTE PROMPT 1]
AGAINST: [PASTE PROMPT 2]

Synthesize: What's the nuanced, sophisticated view that integrates the strongest insights from both sides? What does someone who has truly understood both arguments believe?
```

---

## The Document Processor Chain (For Long Content)

### Prompt 1 — Extract
```
Read this document: [PASTE DOCUMENT]

Extract:
- Main claims (with page/paragraph references)
- Supporting evidence for each claim
- Assumptions the argument relies on
- Counter-arguments the author acknowledges
- What the author leaves unaddressed
```

### Prompt 2 — Evaluate
```
Here are the extracted claims and evidence:
[PASTE PROMPT 1 OUTPUT]

Evaluate each claim:
- How well-supported is it?
- What counter-evidence exists?
- What would make you more or less confident in it?
```

### Prompt 3 — Synthesize
```
Given this analysis: [PASTE PROMPTS 1+2]

What should I conclude from this document? What should I believe, doubt, or investigate further?
```

---

**Tips:**
- Save intermediate outputs — you'll often want to branch from an earlier step
- For code: the plan step prevents the most painful mistakes
- The critique-revise loop adds ~40% quality improvement for most writing tasks
- Build these chains into templates for tasks you do repeatedly
