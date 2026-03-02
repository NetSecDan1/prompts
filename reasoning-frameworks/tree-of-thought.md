# Tree-of-Thought (ToT) Prompting

**Use Case:** Complex problems that require exploration of multiple solution paths, backtracking, and selecting the best path. Better than CoT for problems with many possible approaches.
**Techniques:** Branching exploration, path evaluation, pruning, backtracking

---

## Classic Tree-of-Thought

```
[Complex problem]

Imagine three different world-class experts are tackling this problem together. Each expert:
1. Shares their initial approach (1 paragraph)
2. Evaluates each approach as a group, scoring each 1-10 with reasons
3. The group selects the most promising approach and develops it further
4. At each development step, experts may backtrack if a path seems unpromising

Expert A is [type of thinker, e.g., "a pragmatic engineer focused on simplicity"]
Expert B is [type of thinker, e.g., "a creative thinker who challenges assumptions"]
Expert C is [type of thinker, e.g., "a risk analyst focused on failure modes"]

Run this collaborative process through 3 rounds of exploration before converging on a final recommendation.
```

---

## Structured ToT — Decision Tree Format

```
I need to make a decision about: [decision]

Build a decision tree:

ROOT: [The core decision]
├── OPTION A: [First major approach]
│   ├── Sub-option A1: [variant]
│   │   ├── Pros: ...
│   │   ├── Cons: ...
│   │   └── Verdict: Explore / Prune
│   └── Sub-option A2: [variant]
│       ├── Pros: ...
│       ├── Cons: ...
│       └── Verdict: Explore / Prune
├── OPTION B: [Second major approach]
│   └── [same structure]
└── OPTION C: [Third major approach]
    └── [same structure]

After building the tree:
1. Prune clearly inferior branches
2. Develop the remaining branches 1 level deeper
3. Select the best leaf node and explain why
```

---

## ToT for Creative Problems

```
[Creative challenge — write a story, design a system, invent a solution]

Generate 5 different starting approaches (seeds). For each seed:
- State the core idea in one sentence
- Develop it 3 steps further
- Evaluate its potential (1-10) and explain

After evaluating all seeds:
- Eliminate the bottom 2-3
- Combine the best elements of the remaining seeds into a superior hybrid approach
- Develop the hybrid approach fully
```

---

## ToT for Code Architecture

```
I need to design [system/feature].

Generate 3 different architectural approaches:

**Approach 1 — [adjective, e.g., "Simplest possible"]**
- Core design
- Key trade-offs
- When this is right

**Approach 2 — [adjective, e.g., "Most scalable"]**
- Core design
- Key trade-offs
- When this is right

**Approach 3 — [adjective, e.g., "Most flexible"]**
- Core design
- Key trade-offs
- When this is right

Given my constraints [list constraints], evaluate each approach and recommend one. Explain your reasoning. If two approaches are close, suggest how to decide between them.
```

---

## Adversarial ToT (Find Hidden Failure Modes)

```
I'm going to implement [solution]. Before I do:

Generate 4 different scenarios where this solution fails:
- Scenario 1: Normal failure (most likely)
- Scenario 2: Edge case failure (unusual input or state)
- Scenario 3: Scale failure (works at small scale, fails at large)
- Scenario 4: Unexpected interaction failure (fails due to external system or human behavior)

For each scenario:
- Describe how the failure unfolds
- Assess likelihood (1-10)
- Propose a mitigation

Now revise the original solution to address the most important failure modes.
```

---

**Tips:**
- ToT is slower than CoT but dramatically better for hard problems with non-obvious answers
- "Prune" branches explicitly — this prevents the AI from going deep on bad paths
- The "expert panel" format is the most natural interface for ToT
- For coding: ToT for architecture decisions, CoT for implementation steps
