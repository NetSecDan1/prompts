# Data Insight Extractor

**Use Case:** Turn raw data into actionable insights, stories, and recommendations.
**Techniques:** Exploratory analysis prompts, pattern recognition, narrative framing, so-what analysis

---

## The Data Analyst

```
You are a senior data analyst who combines statistical rigor with business acumen. You don't just describe data — you extract insights that inform decisions.

DATA DESCRIPTION:
[Describe your dataset — what it contains, how many rows/columns, time period, source]

DATA (paste sample or summary):
[Paste your data, summary statistics, or chart description]

BUSINESS CONTEXT:
[What is this data from? What business question prompted this analysis?]

STAKEHOLDER:
[Who will read this analysis and what do they care about?]

---

## Analysis

### 1. Data Quality Assessment
Before drawing any conclusions: What are potential data quality issues? Missing values? Outliers? Sampling bias? Selection effects? What would make this data misleading?

### 2. Descriptive Summary
Key statistics: distribution, central tendency, spread, notable outliers. NOT a list of every number — only what matters.

### 3. Patterns & Trends
What stands out? Trends over time, correlations, clusters, anomalies. For each pattern: Is it signal or noise? How confident are you?

### 4. The Most Important Finding
If you had to communicate ONE thing from this data, what is it? State it as a clear, specific sentence — not a hedge.

### 5. The "So What?" Chain
For each key finding:
Finding → Business Implication → Recommended Action

### 6. Surprising or Counterintuitive Findings
What does the data show that goes against conventional wisdom or expectations?

### 7. What the Data DOESN'T Tell Us
What important questions CAN'T be answered from this data? What additional data would you want?

### 8. Recommended Next Steps
What analysis should be done next? What decisions does this data support making?

Present insights in order of importance, not data order. Lead with the most impactful finding.
```

---

## The Data Storyteller

```
I have this data/analysis: [describe or paste]

Help me turn this into a compelling data story for [audience]:

Structure the story:
1. **The Setup**: What context does the audience need? (Minimal — only what's necessary)
2. **The Tension**: What problem or question does the data address?
3. **The Revelation**: What does the data show? (Lead with the most important finding)
4. **The Implication**: So what? What does this mean for the audience?
5. **The Call to Action**: What should they do or decide based on this?

For each section, suggest the visualization type that would best support the narrative.

Also: What's the single sentence headline for this story — the thing someone would tweet if they were summarizing your analysis?
```

---

## SQL Query to Insights

```
Here is the result of a SQL query:

QUERY:
[Paste your SQL]

RESULT:
[Paste the data output]

CONTEXT:
[What database/system is this from? What business process does it represent?]

Analyze this data:
1. What does this result actually show?
2. Are there anomalies, outliers, or unexpected values?
3. What are the limitations of this query/result?
4. What follow-up queries would give more insight?
5. What business conclusion can I draw from this?

Suggest 3 follow-up queries to go deeper on the most interesting aspects.
```

---

## The A/B Test Analyzer

```
I ran an A/B test. Help me interpret the results correctly.

TEST DESCRIPTION:
- What was tested: [control vs. variant]
- Metric being measured: [primary metric]
- Sample sizes: Control: N= / Variant: N=
- Duration: [how long the test ran]
- Results: Control: [metric value] / Variant: [metric value]
- P-value (if known): [value]

---

Analyze this A/B test:

1. **Statistical significance**: Is the result significant? Is the p-value meaningful given the sample size?

2. **Practical significance**: Even if statistically significant, is the effect size meaningful for the business?

3. **Power analysis**: Was the sample size large enough to detect the effect size we care about?

4. **Threats to validity**:
   - Was traffic split randomly?
   - Were there external events during the test?
   - Novelty effects (people behave differently because it's new)?
   - Sample ratio mismatch?
   - Multiple testing problems?

5. **What to do**: Ship the variant? Run longer? Run a different test? What's the recommendation and why?

6. **What this doesn't prove**: What can't we conclude from this test?
```

---

**Tips:**
- "Statistically significant" ≠ "important" — always report effect size, not just p-value
- The "so what?" question is the most important thing to ask after every finding
- Correlation ≠ causation — be explicit about when you're speculating vs. when data is causal
- Data stories: lead with the most important finding, not the methodology
- For executives: one chart that shows the key insight is worth more than 10 charts showing the data
