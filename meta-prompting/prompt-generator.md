# Prompt Generator (Prompts That Make Prompts)

**Use Case:** You know what you want to achieve but don't know how to phrase it to get the best output. Generate a high-quality prompt from a vague intent.
**Techniques:** Meta-prompting, prompt anatomy, role/task/format/constraint framework

---

## The Universal Prompt Builder

```
I want to use AI to accomplish this goal: [describe what you want in plain language]

I'm using this model: [Claude / GPT-4 / Gemini / etc.]

My level of expertise on this topic: [Novice / Intermediate / Expert]

Desired output format: [e.g., bullet list / essay / code / table / structured report]

---

Create the optimal prompt for this goal. The prompt should:

1. Assign an appropriate expert ROLE to the AI
2. Clearly state the TASK with any necessary context
3. Specify the desired OUTPUT FORMAT explicitly
4. Include CONSTRAINTS that prevent common failure modes for this type of task
5. Include a QUALITY BAR — how to know if the output is good
6. Use CHAIN-OF-THOUGHT where reasoning before answering would improve the result
7. Include bracketed [PLACEHOLDERS] where I should insert my specific information

After the prompt, explain:
- Why you structured it this way
- What the most common failure mode for this type of task is and how the prompt avoids it
- One variation to try if the first prompt doesn't give great results
```

---

## The Prompt Improver

```
Here is a prompt I've been using:

CURRENT PROMPT:
[paste your existing prompt]

CURRENT OUTPUT QUALITY ISSUE:
[describe what's wrong — too generic? Wrong format? Missing key info? Hallucinating?]

---

Diagnose what's wrong with this prompt and rewrite it to fix the issue.

For each change you make, explain WHY it should improve the output.

Also: What are 2 other variations I should A/B test?
```

---

## The Prompt Decomposer

```
Complex task: [describe a complex, multi-step thing you want AI to do]

This is too complex for a single prompt. Break it into a sequence of prompts:

1. Identify the natural sub-tasks or reasoning stages
2. Write a separate prompt for each stage
3. Show how the output of prompt N feeds into prompt N+1
4. For each prompt, note: What must the previous step have produced for this step to work?

Format as a numbered workflow I can execute in sequence.
```

---

## Prompt Anatomy Reference

Use this to build any prompt from scratch:

```
## [TITLE] Prompt

**Role**: You are [specific expert with relevant credentials/experience/perspective].

**Context**: [Background information the AI needs to do this well. What does it need to know about the situation, the user, the constraints?]

**Task**: [Exactly what you want done. Be specific. Include the verb — analyze, write, list, compare, generate, evaluate, etc.]

**Output Format**:
[Specify exactly: length, structure, headers, bullets vs. prose, what to include/exclude]

**Constraints**:
- Do NOT [common failure mode 1]
- Do NOT [common failure mode 2]
- ALWAYS [important behavior 1]
- Keep [specific parameter — tone, length, complexity level]

**Quality Bar**: A good response will [how you'll know if it's working].

**Input**:
[PLACEHOLDER — this is where the user pastes their specific content]
```

---

## System Prompt Generator

```
I'm building an AI assistant for: [use case]

Users will be: [who uses it]
Primary tasks it needs to handle: [list of tasks]
Tone and persona: [formal/casual, helpful/direct, etc.]
What it should NEVER do: [restrictions]
Knowledge it needs: [domain-specific info]

Write a complete system prompt for this AI assistant. Include:
- Persona definition
- Behavioral instructions
- Output format standards
- Edge case handling
- Explicit prohibitions
- Example response pattern (1-2 examples showing the ideal behavior)

Make it specific enough that a different AI using only this system prompt would behave the way I intend.
```

---

## Prompt Testing Protocol

```
I have this prompt: [your prompt]

Run it against these test cases and evaluate output quality:

**Test 1 — Normal case**: [typical input]
**Test 2 — Edge case**: [boundary or unusual input]
**Test 3 — Adversarial case**: [input designed to confuse or break it]
**Test 4 — Minimal input**: [bare minimum input]

For each test:
- Run the prompt
- Score the output quality (1-10) with specific reasons
- Identify what would make it fail in production
- Suggest a fix to the prompt if needed
```

---

**Tips:**
- The single highest-leverage change: be more specific about the desired output format
- Second highest: give the AI a specific role, not just "you are a helpful assistant"
- Adding "Think step by step before answering" almost always improves reasoning tasks
- Constraints (what NOT to do) are often more important than instructions (what to do)
- For production prompts: version control them and treat them like code
