# Chain-of-Thought Prompting

**Use Case:** Force rigorous step-by-step reasoning for complex problems where intuitive answers fail.
**Techniques:** CoT, zero-shot CoT, least-to-most prompting, self-consistency

---

## Basic Chain-of-Thought

```
[Your question or problem]

Think through this step by step. Show your reasoning for each step before giving a final answer.
```

---

## Zero-Shot CoT (Just Add "Let's think step by step")

```
[Complex question or math problem]

Let's think through this step by step before reaching a conclusion.
```

**Remarkably effective for:**
- Math word problems
- Logic puzzles
- Multi-step reasoning
- Causal analysis

---

## Structured CoT — For Complex Analysis

```
[Problem or question]

Work through this methodically:

Step 1 — Understand the problem
What exactly is being asked? What are the key variables? What do I know and what do I need to find?

Step 2 — Identify relevant knowledge
What principles, formulas, or frameworks apply here?

Step 3 — Work through the problem
Apply the relevant frameworks step by step, showing work.

Step 4 — Sanity check
Does this answer make intuitive sense? Are there any errors in the reasoning?

Step 5 — State the conclusion
Clear, direct answer.
```

---

## Least-to-Most Prompting (For Decomposable Problems)

```
I need to solve: [complex problem]

First, break this into simpler sub-problems that must be solved in order.

Then solve each sub-problem in sequence, using the result of each to inform the next.

Finally, combine the sub-solutions into an answer to the original problem.
```

---

## Self-Consistency CoT (Multiple Reasoning Paths)

```
[Complex question]

Approach this problem from THREE different angles:

**Path A**: [Approach 1 — e.g., algebraic/mathematical]
Work through this completely using this approach.

**Path B**: [Approach 2 — e.g., intuitive/visual]
Work through this completely using this different approach.

**Path C**: [Approach 3 — e.g., from first principles]
Work through this completely using this approach.

Now compare the results. If they agree, state the answer with high confidence. If they disagree, diagnose where the divergence is and which path is correct.
```

---

## Analogical Reasoning (CoT with Analogy)

```
[Problem]

Before tackling this directly, find an analogous situation that is:
1. Simpler and more familiar
2. Structurally similar to this problem
3. Solved (so we can learn from the solution)

Solve the analogous problem, then map the solution back to our original problem.
```

---

## When CoT Fails (Anti-Patterns)

Avoid these:
- "Show your work" without specifying what kind of reasoning (too vague)
- Asking for reasoning AFTER the answer (anchors the reasoning to justify the conclusion rather than reach it)
- Too many steps (>7 explicit steps degrades quality)

Use self-consistency when you need high confidence — multiple paths to the same answer is strong evidence of correctness.

---

**Tips:**
- For math: "Don't skip steps" is powerful
- For ambiguous problems: "If you need to make assumptions, state them explicitly"
- For high-stakes: "Check your work from a different angle before finalizing"
- Chain-of-thought is especially valuable when the intuitive/fast answer is likely to be wrong
