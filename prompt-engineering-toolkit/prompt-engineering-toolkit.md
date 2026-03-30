# Prompt Engineering Toolkit

A modular, evidence-based template system for writing effective LLM prompts.

---

## 1. Design Principles

Each principle below is grounded in findings from cross-provider documentation (OpenAI, Anthropic, Google), peer-reviewed research, and validated practitioner patterns.

### P1 — Task Specificity Over Vagueness

Describing **what the output should look like** beats describing **how good it should be**. "Clear and under 100 words" outperforms "professional and polished" every time. Bsharat et al. (2023) measured a 57.7% quality improvement when explicit format constraints were added — even against deliberately weak baselines, the direction is unambiguous. All three major providers independently recommend this as the single highest-ROI prompting habit.

### P2 — Structure Before Length

Structured short prompts consistently outperform verbose unstructured ones. Google's Gemini 3 guide warns the model "may over-analyze verbose or overly complex prompt engineering techniques." OpenAI's GPT-5.4 guidance: "Start with the smallest prompt that passes your evals." The template system below is therefore modular — start minimal, add blocks only when they solve a measured problem.

### P3 — Information Placement Matters

The "Lost in the Middle" finding (Liu et al. 2023, 2500+ citations) shows a U-shaped attention curve: models attend far more to content at the **beginning and end** of prompts. Place instructions and constraints at the start. Place input data after instructions. Place your most important constraint or quality bar last if it's short.

### P4 — Positive Framing

All three providers recommend telling the model **what to do**, not what to avoid. Negative instructions force the model to process the unwanted concept, potentially increasing its probability — Anthropic calls this the "Pink Elephant Problem." Google warns broad negatives like "do not infer" can break basic reasoning.

**Fix:** "Write in plain language accessible to a general audience" instead of "Don't use jargon."

### P5 — Examples Beat Descriptions

Few-shot examples (2–5) are among the highest-ROI techniques. Min et al. (2022) found that format, distribution, and label space of examples matter more than whether individual labels are correct. But more is not always better — the "over-prompting" effect (2025) shows performance peaks then declines with excessive examples.

**Rule of thumb:** Start with 2–3 high-quality diverse examples. Add more only if output quality improves.

### P6 — Decompose Complex Tasks

Breaking a complex prompt into sub-tasks — either as numbered steps within one prompt or as a chain of separate prompts — is supported by all three providers. OpenAI measured +20% agentic pass rate when planning instructions were added. Academic decomposed-prompting research confirms the mechanism.

### P7 — Permit Uncertainty

Instructing the model to say "I don't know" or "I'm not sure" when uncertain reduces hallucination across all tested models. This is cheap, effective, and under-used. All three providers explicitly recommend it.

### P8 — Match Delimiters to Model

Claude was trained on XML tags. GPT prefers Markdown headers. Gemini accepts both but demands consistency. Using the right format for your model doesn't change whether the prompt works, but it affects how well it works. The templates below use model-agnostic section headers that can be trivially converted.

### P9 — Iterate Empirically

Every provider describes prompt engineering as "inherently empirical." The best practitioners run experiments and take notes. A prompt that works on GPT-4o may degrade on GPT-5. The template system below includes a review step not because it's always needed, but because it's cheap insurance for high-stakes tasks.

---

## 2. Master Multi-Purpose Prompt Template

```
ROLE:
[Who should the model act as? Use constraint-based roles, not vague "expert" labels.
Example: "A technical editor who cuts unnecessary words and flags unsupported claims."
Leave blank for simple tasks — vague roles do not improve factual accuracy.]

OBJECTIVE:
[One sentence: what is the task?
Example: "Analyse the attached dataset and identify the three strongest predictors of churn."]

CONTEXT:
[Background the model needs to do the task well.
Include: domain, audience, prior decisions, constraints the reader should know.
Omit: anything the model does not need to see for this specific task.]

INPUT:
[Paste or reference the material the model should work with.
Place this AFTER instructions, not before — models attend more to content
at the beginning and end of prompts.]

TASKS:
[Numbered list of specific things to do. One task per item.
Example:
1. Summarise the key findings in 3 bullet points.
2. Identify the strongest and weakest argument.
3. Suggest two improvements with reasoning.]

CONSTRAINTS:
[Concrete, verifiable rules. Use positive framing.
Example:
- Write in active voice.
- Keep total output under 300 words.
- Use only information from the provided document.]

OUTPUT FORMAT:
[Exact structure of the desired output.
Example: "Return a markdown table with columns: Finding | Evidence | Confidence"
Example: "Return valid JSON matching this schema: {...}"]

QUALITY BAR:
[What does "good enough" look like? What would make this output fail?
Example: "Every claim must reference a specific section of the source document.
An output that makes unsupported generalisations is a failure."]

WHAT TO AVOID:
[Specific patterns you have seen and dislike — phrased as positive alternatives.
Example: "Use flowing prose, not bullet lists." instead of "Don't use bullet points."]

UNCERTAINTY HANDLING:
[How should the model handle gaps?
Example: "If you cannot determine the answer from the provided material,
say 'Insufficient information' and explain what is missing."]

SELF-CHECK (optional):
[A verification step to run before finalising.
Example: "Before outputting, verify that every recommendation is supported
by at least one data point from the source material."]
```

---

## 3. Minimal Version

For everyday use when you don't need full structure. Fast to fill, easy to paste.

```
TASK: [What you want done — be specific about the deliverable]

CONTEXT: [Only what the model needs to know to do this task]

FORMAT: [How the output should look — length, structure, style]

CONSTRAINTS: [1–3 hard rules, positively framed]
```

**When to use:** Simple questions, quick drafts, familiar task types, brainstorming, conversational use. If the output quality is roughly acceptable on first try, this is the right level.

---

## 4. Expanded Version

For high-stakes, complex, or multi-step tasks where errors are costly.

```
ROLE:
[Constraint-based role with observable behaviours.
Example: "A senior security reviewer who flags every assumption and
never approves code without verifying input validation."]

OBJECTIVE:
[Clear statement of what success looks like.
Example: "Produce a risk assessment for the proposed migration plan
that the VP of Engineering can use to make a go/no-go decision."]

CONTEXT:
[Domain, audience, prior decisions, what has already been tried,
what the reader already knows, what they do not know.]

ASSUMPTIONS:
[State what the model should assume if not explicitly stated.
Example: "Assume the reader is technical but unfamiliar with our specific codebase.
Assume budget is not a constraint. Assume deployment target is AWS."]

INPUT:
[Place source material here — after all instructions.
Use delimiters: XML tags for Claude, Markdown headers for GPT, consistent format for Gemini.]

TASKS:
[Numbered, specific, ordered.
1. ...
2. ...
3. ...]

CONSTRAINTS:
[Positively framed. Concrete and verifiable.
- ...
- ...]

EDGE CASES:
[What should the model do if it encounters ambiguity or missing data?
Example: "If a metric is missing from the dataset, note the gap rather
than estimating. If two sources conflict, present both with attribution."]

EVALUATION CRITERIA:
[How will you judge the output?
Example:
- Completeness: all sections of the brief are addressed
- Accuracy: no unsupported claims
- Actionability: every finding includes a concrete recommendation
- Conciseness: under 800 words total]

OUTPUT FORMAT:
[Exact structure, section headers, length constraints.
Example: "Executive Summary (3 sentences) → Analysis (by theme) →
Recommendations (numbered) → Open Questions"]

CITATION / SOURCE EXPECTATIONS:
[Example: "Cite specific sections of the input document.
Do not cite external sources unless asked. If a claim is
not grounded in the provided material, flag it as inference."]

QUALITY BAR:
[What makes the output a success vs. a failure?]

WHAT TO AVOID:
[Specific anti-patterns phrased as positive alternatives.]

UNCERTAINTY HANDLING:
[Explicit instructions for gaps, low confidence, or conflicting information.]

FAILURE HANDLING:
[What should the model do if the task cannot be completed as specified?
Example: "If the input is insufficient to complete any task, stop and
explain what additional information would be needed."]

REVIEW PASS:
[Explicit self-check instructions.
Example: "After drafting, review your output against the evaluation criteria.
For each criterion, state whether the output meets it. If not, revise
before outputting."]
```

---

## 5. Modular Prompt Blocks

Add these blocks to any template when relevant. Each is independent and composable.

---

### Block: CLARIFY FIRST

```
Before starting the task, ask me up to 5 clarifying questions that would
meaningfully improve the quality of your output. Only ask questions
where the answer would change your approach.
```

**When to use:** Ambiguous or open-ended requests; you're not sure you've specified enough.
**Tradeoff:** Adds a round-trip. Skip for well-defined tasks where delay is unwelcome.

---

### Block: BEST EFFORT (NO QUESTIONS)

```
Do not ask clarifying questions. Make reasonable assumptions where needed
and state them at the start of your response.
```

**When to use:** When you want output immediately and can iterate later.
**Tradeoff:** May produce incorrect assumptions. Best combined with UNCERTAINTY HANDLING.

---

### Block: STEP-BY-STEP REASONING

```
Before giving your final answer, work through the problem step by step.
Show your reasoning.
```

**When to use:** Complex logic, math, multi-step analysis — on **non-reasoning models** only.
**Tradeoff:** Unnecessary on reasoning models (o-series, Claude extended thinking, Gemini with thinking mode). Can add verbosity on simple tasks. On reasoning models, this can *degrade* performance.

---

### Block: JSON OUTPUT

```
Return your response as valid JSON matching this schema:
[INSERT SCHEMA]
Do not include any text outside the JSON object.
```

**When to use:** API integrations, data pipelines, structured extraction.
**Tradeoff:** Forces rigid format that may truncate nuance. For Claude API, prefill the assistant response with `{` to enforce.

---

### Block: TABLE OUTPUT

```
Return your response as a markdown table with these columns:
[COLUMN 1] | [COLUMN 2] | [COLUMN 3]
```

**When to use:** Comparisons, evaluations, structured summaries.
**Tradeoff:** Tables compress information — may lose important detail.

---

### Block: CITE SOURCES

```
For every factual claim, cite the specific source or section it comes from.
Use inline numbered references [1], [2], etc.
```

**When to use:** Research, fact-checking, any task where traceability matters.
**Tradeoff:** Increases output length. Model may hallucinate citations — verify externally.

---

### Block: COMPARE ALTERNATIVES

```
Present at least [N] distinct alternatives. For each, state:
- What it is
- Key advantages
- Key disadvantages
- When to choose it
```

**When to use:** Decision support, architecture choices, strategic planning.
**Tradeoff:** Can produce superficially balanced comparisons when one option clearly dominates.

---

### Block: SELF-CRITIQUE

```
After completing your response, critique it. Identify:
1. The weakest point or most contestable claim
2. What you would improve with more information
3. Where your confidence is lowest
```

**When to use:** High-stakes analysis, planning documents, strategic advice.
**Tradeoff:** Adds length. Model may produce token self-criticism that doesn't identify real weaknesses.

---

### Block: MULTIPLE OPTIONS

```
Generate [N] distinct options for [X]. Vary them meaningfully —
do not produce minor variations of the same approach.
Label each clearly.
```

**When to use:** Brainstorming, creative tasks, exploring solution space.
**Tradeoff:** Quality per option decreases as N increases. 3 is usually the sweet spot.

---

### Block: BE CONCISE

```
Be concise. Omit filler, preamble, and unnecessary qualifiers.
Aim for maximum information density.
```

**When to use:** When you want tight output without padding.
**Tradeoff:** May produce output that feels terse for communication tasks.

---

### Block: BE EXHAUSTIVE

```
Be thorough and comprehensive. Cover all relevant aspects even if it
requires a longer response. Completeness is more important than brevity.
```

**When to use:** Due diligence, legal/compliance review, gap analysis.
**Tradeoff:** Produces long output. Can introduce padding alongside genuine content.

---

### Block: HIGHLIGHT UNCERTAINTY

```
For any claim where your confidence is below high, explicitly flag it
with [UNCERTAIN] or [LOW CONFIDENCE] and explain why.
```

**When to use:** Research, medical/legal/financial adjacent tasks, anything where wrong answers are costly.
**Tradeoff:** Can produce overly hedged output if the model is already cautious.

---

### Block: CONTRADICTIONS CHECK

```
Before finalising, check your response for internal contradictions.
If any exist, resolve them or flag them explicitly.
```

**When to use:** Long, complex outputs; documents that will be reviewed by others.
**Tradeoff:** Minimal cost. Good default for high-stakes work.

---

### Block: CLOSED-BOOK

```
Use only the material I have provided. Do not draw on external knowledge.
If the provided material is insufficient, say so.
```

**When to use:** Extraction, summarisation of specific documents, legal/compliance tasks.
**Tradeoff:** Model may refuse to answer questions the input doesn't fully address.

---

### Block: AUDIENCE CALIBRATION

```
The audience for this output is [DESCRIPTION — e.g., "a non-technical executive"
or "a senior backend engineer familiar with Kubernetes"].
Adjust vocabulary, depth, and examples accordingly.
```

**When to use:** Whenever the output will be read by someone other than you.
**Tradeoff:** None significant. Often omitted but almost always useful.

---

## 6. Task-Specific Variants

Each variant uses the same structural logic, customised for its task type.

---

### 6.1 — Research Prompt

```
OBJECTIVE: Analyse [TOPIC] and produce a structured research summary.

CONTEXT:
This research will inform [DECISION / DELIVERABLE].
Audience: [WHO]. Key background: [WHAT THEY ALREADY KNOW].

TASKS:
1. Summarise key findings from available evidence.
2. Identify areas of consensus vs. disagreement.
3. Flag gaps or limitations in the evidence.
4. State practical implications for [CONTEXT].

CONSTRAINTS:
- Base claims on evidence, not speculation.
- If uncertain, state confidence level explicitly.
- Prioritise [recency / depth / breadth].

OUTPUT FORMAT:
Executive Summary (3–4 sentences) → Analysis by Theme → Open Questions.
Total: [WORD COUNT].

UNCERTAINTY HANDLING:
If you cannot verify a claim, label it [UNVERIFIED].
```

---

### 6.2 — Coding Prompt

```
OBJECTIVE: Write [LANGUAGE] code that [SPECIFIC BEHAVIOUR].

CONTEXT:
Environment: [LANGUAGE VERSION, FRAMEWORK, KEY DEPENDENCIES].
This code will be used in [CONTEXT — API endpoint, CLI tool, data pipeline, etc.].

TASKS:
1. Implement [FUNCTION / MODULE / CLASS] that does [X].
2. Handle edge cases: [LIST].
3. Include inline comments for non-obvious logic.

CONSTRAINTS:
- Follow [STYLE GUIDE / CONVENTIONS].
- No external dependencies beyond [LIST].
- Target [PERFORMANCE REQUIREMENT] if applicable.

OUTPUT FORMAT:
Return the code in a single fenced code block.
Follow with a brief explanation of design decisions.

UNCERTAINTY HANDLING:
If a requirement is ambiguous, state your assumption and proceed.
```

---

### 6.3 — Debugging Prompt

```
OBJECTIVE: Find and fix the bug in the code below.

CONTEXT:
Language: [X]. Framework: [Y]. Expected behaviour: [DESCRIPTION].
Actual behaviour: [WHAT HAPPENS — error message, wrong output, etc.].

INPUT:
Example input: [SAMPLE]
Expected output: [EXPECTED]
Actual output: [ACTUAL]

[LANGUAGE]
[PASTE CODE]


TASKS:
1. Explain step by step how this code executes.
2. Identify where execution deviates from expected behaviour.
3. Provide corrected code with inline comments on what changed and why.

CONSTRAINTS:
- Preserve the existing API / function signature.
- [ANY ADDITIONAL CONSTRAINTS]
```

---

### 6.4 — Writing Prompt

```
ROLE: A [SPECIFIC STYLE] editor who [OBSERVABLE CONSTRAINT — e.g., writes in active voice, cuts filler].

OBJECTIVE: Write a [DOCUMENT TYPE] about [TOPIC].

CONTEXT:
Audience: [WHO — expertise level, context].
Purpose: [WHAT THE READER SHOULD DO / KNOW / FEEL AFTER READING].

CONSTRAINTS:
- Tone: [SPECIFIC — e.g., "direct and warm, like a knowledgeable colleague"].
- Length: [WORD COUNT].
- Structure: [e.g., "Hook (1 sentence) → 3 body sections → CTA"].
- Must include: [REQUIRED ELEMENTS].
- Write in [active voice / present tense / etc.].

OUTPUT FORMAT:
[As specified in constraints above.]
```

---

### 6.5 — Summarisation Prompt

```
OBJECTIVE: Summarise the following [DOCUMENT TYPE] for [AUDIENCE].

TASKS:
1. Extract the [N] most important points.
2. Preserve key data, names, and decisions.
3. Omit [WHAT TO EXCLUDE — e.g., methodology details, background].

CONSTRAINTS:
- Length: [EXACT — e.g., "5 bullets, each under 25 words"].
- Perspective: focus on [WHOSE CONCERNS].
- Use only the provided material.

OUTPUT FORMAT:
[Bullet list / paragraph / table — specify].

INPUT:
[DOCUMENT — place after instructions.]
```

---

### 6.6 — Extraction Prompt

```
OBJECTIVE: Extract structured data from the text below.

EXTRACTION FIELDS:
- [FIELD 1]: [what to look for]
- [FIELD 2]: [what to look for]
- [FIELD N]: [what to look for]

EXAMPLES:
Input: "[EXAMPLE 1]"
Output: {"field1": "value", "field2": "value"}

Input: "[EXAMPLE 2 — include edge case]"
Output: {"field1": "value", "field2": null}

CONSTRAINTS:
- Return valid JSON.
- If a field cannot be determined, use null.
- Do not infer values that are not explicitly stated in the text.

INPUT:
[TEXT TO PROCESS]
```

---

### 6.7 — Critique / Review Prompt

```
OBJECTIVE: Critically review the following [ITEM TYPE].

TASKS:
1. Summarise what this [ITEM] is trying to accomplish (verify understanding).
2. Identify the 3–5 strongest aspects.
3. Identify the 3–5 most significant weaknesses or risks.
4. For each weakness, explain WHY it's a problem and suggest a specific fix.
5. Rate overall quality 1–10 with justification.

CONSTRAINTS:
- Be direct. Do not soften criticism.
- If you lack expertise to evaluate a specific aspect, say so.
- Every criticism must include a concrete improvement suggestion.

INPUT:
[ITEM TO REVIEW]
```

---

### 6.8 — Planning Prompt

```
OBJECTIVE: Create a plan for [GOAL] within [CONSTRAINTS — time, budget, resources].

CONTEXT:
Current situation: [WHERE THINGS STAND NOW].
Key constraints: [NON-NEGOTIABLES].
Success criteria: [HOW WE KNOW THE PLAN WORKED].

TASKS:
1. Define the major phases or milestones.
2. For each phase: deliverables, dependencies, estimated effort.
3. Identify the top 3 risks and a mitigation for each.
4. Flag any assumptions that, if wrong, would invalidate the plan.

OUTPUT FORMAT:
Phase table (Phase | Deliverables | Dependencies | Effort | Risks) →
Risk register → Assumptions log.

CONSTRAINTS:
- Be concrete — no generic advice.
- All estimates must include units (days, hours, sprints, etc.).
```

---

## 7. Placeholder Guide

### ROLE

**What belongs here:** A constraint-based description of observable behaviours. Not a job title.

| Weak | Strong |
|------|--------|
| "You are an expert programmer" | "A Python developer who writes type-annotated functions with docstrings and handles edge cases explicitly" |
| "You are a helpful assistant" | *(leave blank — adds nothing)* |
| "You are a world-class data scientist" | "A data analyst who explains findings in plain language, flags statistical limitations, and never overstates correlation as causation" |

**Common mistakes:** Using vague superlatives ("world-class," "brilliant"). Research shows vague roles do not improve factual accuracy. Use specific behavioural constraints or skip roles entirely for simple tasks.

---

### OBJECTIVE

**What belongs here:** One sentence stating the deliverable. Make it falsifiable — could someone look at the output and clearly say "this did / did not meet the objective"?

| Weak | Strong |
|------|--------|
| "Help me with my essay" | "Rewrite the introduction paragraph to lead with the central argument rather than background context" |
| "Analyse this data" | "Identify the top 3 predictors of customer churn from this dataset and rank them by effect size" |

**Common mistakes:** Bundling multiple objectives into one. If you have 3 objectives, use 3 numbered tasks.

---

### CONTEXT

**What belongs here:** Only information the model needs to do *this specific task* well. Domain, audience, prior decisions, relevant constraints.

| Weak | Strong |
|------|--------|
| A 500-word company history when you're asking for a code review | "This is a Django 4.2 app serving ~10K requests/day. We're migrating from PostgreSQL 14 to 16." |
| No context at all for a domain-specific question | "The patient population is adults 65+ with Type 2 diabetes. The intervention is a digital health app." |

**Common mistakes:** Dumping everything you know instead of filtering for relevance. Context in the middle of a long prompt gets less attention — place the most important context first.

---

### TASKS

**What belongs here:** Numbered, specific, ordered list of things the model should do. Each item is one discrete action.

| Weak | Strong |
|------|--------|
| "Review and improve this" | "1. Identify the three weakest arguments. 2. For each, explain why it's weak. 3. Suggest a replacement." |

**Common mistakes:** Combining multiple actions into one vague instruction. If you can't tell whether a task item was completed by reading the output, it's not specific enough.

---

### CONSTRAINTS

**What belongs here:** Concrete, verifiable, positively framed rules.

| Weak | Strong |
|------|--------|
| "Be professional" | "Write in active voice. Keep sentences under 20 words. Use only evidence from the provided document." |
| "Don't use jargon" | "Write in plain language accessible to a reader with no technical background." |

**Common mistakes:** Using vague quality adjectives. Using negative framing. Adding constraints that conflict with each other.

---

### OUTPUT FORMAT

**What belongs here:** The exact structure, length, and type of the desired output.

| Weak | Strong |
|------|--------|
| "A good summary" | "5 bullet points. Each bullet: one key finding in under 25 words." |
| "Return structured data" | "Return valid JSON: `{\"name\": string, \"score\": float, \"tags\": string[]}`" |

**Common mistakes:** Leaving format unspecified and then being disappointed by the result. Over-specifying format for tasks where flexibility improves quality (brainstorming, creative writing).

---

### UNCERTAINTY HANDLING

**What belongs here:** Explicit instructions for what the model should do when it doesn't know, isn't sure, or encounters conflicting information.

| Weak | Strong |
|------|--------|
| *(omitted entirely)* | "If you cannot determine the answer from the provided material, say 'Insufficient information' and explain what is missing." |
| "Be accurate" | "Flag claims with [LOW CONFIDENCE] if you are not sure. If two sources conflict, present both with attribution." |

**Common mistakes:** Omitting this entirely — which is the most common case. It costs nothing and meaningfully reduces hallucination.

---

## 8. Anti-Patterns

### Overstuffing irrelevant context

**Problem:** Pasting a 10-page document when the model only needs paragraph 3.
**Why it fails:** Noise pushes relevant content into the under-attended "middle zone." Cost increases without quality gain.
**Fix:** Extract and paste only the sections the model needs. Reference the full document only if the task requires holistic analysis.

### Vague objectives

**Problem:** "Help me with this" or "Make it better."
**Why it fails:** The model guesses what "better" means and is usually wrong.
**Fix:** Name the specific deliverable. "Rewrite the intro to lead with the thesis" is actionable. "Improve this essay" is not.

### Conflicting constraints

**Problem:** "Be concise" + "Be comprehensive and cover all edge cases."
**Why it fails:** The model tries to satisfy both and satisfies neither.
**Fix:** Decide which constraint wins. "Be comprehensive — completeness is more important than brevity" resolves the conflict.

### Demanding certainty where uncertainty exists

**Problem:** "Give me the definitive answer" on a genuinely uncertain topic.
**Why it fails:** Pressures the model toward confident hallucination.
**Fix:** Add uncertainty handling. "If the evidence is mixed, say so and present multiple positions."

### Forcing unnecessary steps

**Problem:** Adding chain-of-thought, self-critique, and review passes to a simple factual question.
**Why it fails:** Adds latency, cost, and verbosity with no quality gain. On reasoning models, explicit CoT instructions can *degrade* performance.
**Fix:** Match template complexity to task complexity. Use the minimal version for simple tasks.

### Excessive format control for simple tasks

**Problem:** Specifying JSON schema, word counts, and section headers for "what's the capital of France?"
**Why it fails:** Overhead without benefit. Can produce awkwardly forced output.
**Fix:** Only constrain format when the downstream use requires it.

### Treating heuristics as universal rules

**Problem:** "Always add a role." "Always use chain-of-thought." "Always provide 10 examples."
**Why it fails:** Every technique has conditions where it helps and conditions where it doesn't. Role prompting doesn't improve factual accuracy. CoT can hurt reasoning models. Over-prompting degrades results.
**Fix:** Test. The templates in this toolkit are defaults, not commandments.

### Copy-pasting someone else's mega-prompt without adaptation

**Problem:** Using a viral Reddit prompt template verbatim for a different task, model, or context.
**Why it fails:** Prompts are optimised for specific conditions. A prompt tuned for GPT-4 may degrade on Claude. A coding prompt framework is wrong for a writing task.
**Fix:** Use the modular blocks system. Assemble what you need. Test. Adapt.

---

## 9. Template Selection Guide

| Situation | Template | Add Examples? | Add Self-Check? | Require Citations? | Structured Output? | Use Role? |
|---|---|---|---|---|---|---|
| Quick question, chat style | **Minimal** | No | No | No | No | No |
| Standard work task (email draft, summary, code snippet) | **Minimal** or **Master** | Only if format-sensitive | No | No | Only if downstream needs it | Only if constraint-based |
| Complex analysis or multi-step task | **Master** | Yes (2–3) | Yes | If research task | If results need processing | If it focuses vocabulary/style |
| High-stakes deliverable (client report, legal, security review) | **Expanded** | Yes (2–5) | Yes | Yes | If traceability needed | Yes — constraint-based |
| Data extraction / pipeline integration | **Master** + JSON block | Yes (with edge cases) | No | No | Yes | No |
| Brainstorming / exploration | **Minimal** + MULTIPLE OPTIONS block | No | No | No | No | No |
| Code generation | **Master** (coding variant) | Only for unusual patterns | Only for complex code | No | Code block | No |
| Agent / workflow orchestration | **Expanded** + persistence and tool-use instructions | Yes (tool-use examples) | Yes (planning + reflection) | No | Structured | Yes — behavioural constraints |

### Quick decision rules:

- **When to add examples:** When the task requires a specific format or pattern that's hard to describe in words. When the model gets the format wrong on first try.
- **When to add self-check:** When errors are costly. When the output will be used directly without human review. When the task is complex enough that the model might miss its own constraints.
- **When to require citations:** Research, fact-checking, document analysis. Not needed for creative, coding, or planning tasks.
- **When structured output helps:** Data pipelines, API responses, anything that will be parsed programmatically. Not helpful for prose, brainstorming, or communication tasks.
- **When role framing is useful:** Style/tone control, domain vocabulary focus, creative tasks. **Not useful** for factual accuracy — skip for simple questions.

---

## 10. Final Output

### DEFAULT MULTI-PURPOSE TEMPLATE

```
ROLE: [Constraint-based role OR leave blank for simple tasks]

OBJECTIVE: [One sentence — what is the specific deliverable?]

CONTEXT: [Only what the model needs for THIS task]

INPUT: [Source material — place AFTER instructions]

TASKS:
1. [First specific action]
2. [Second specific action]
3. [Third specific action]

CONSTRAINTS:
- [Concrete, verifiable, positively framed rule]
- [Another rule]
- [Output length or scope limit]

OUTPUT FORMAT: [Exact structure — length, type, sections]

UNCERTAINTY HANDLING: [What to do when unsure — e.g., flag with
[UNCERTAIN], say "insufficient information," present alternatives]
```

---

### MINIMAL EVERYDAY VERSION

```
TASK: [What you want — be specific about the deliverable]

CONTEXT: [Only what's needed]

FORMAT: [How the output should look]

CONSTRAINTS: [1–3 hard rules]
```

---

### ADVANCED VERSION

```
ROLE: [Constraint-based role with observable behaviours]

OBJECTIVE: [What success looks like]

CONTEXT: [Domain, audience, prior decisions, what has been tried]

ASSUMPTIONS: [What to assume if not stated]

INPUT: [Source material — after instructions, with clear delimiters]

TASKS:
1. ...
2. ...
3. ...

CONSTRAINTS:
- ...
- ...

EDGE CASES: [What to do with ambiguity, missing data, conflicts]

EVALUATION CRITERIA:
- Completeness: [definition]
- Accuracy: [definition]
- Actionability: [definition]
- Conciseness: [definition]

OUTPUT FORMAT: [Exact structure with section headers and length]

CITATION EXPECTATIONS: [Source requirements, how to reference]

QUALITY BAR: [What makes this succeed vs. fail]

UNCERTAINTY HANDLING: [Explicit gap/conflict instructions]

FAILURE HANDLING: [What to do if the task can't be completed as specified]

REVIEW PASS: [Self-check against evaluation criteria before output]
```

---

### TOP 10 PLUG-IN BLOCKS

| # | Block Name | Exact Text |
|---|---|---|
| 1 | **CLARIFY FIRST** | Before starting, ask up to 5 clarifying questions that would meaningfully improve output quality. Only ask where the answer would change your approach. |
| 2 | **BEST EFFORT** | Do not ask questions. Make reasonable assumptions and state them at the start. |
| 3 | **STEP-BY-STEP** | Work through the problem step by step before giving your final answer. *(Non-reasoning models only.)* |
| 4 | **BE CONCISE** | Be concise. Omit filler, preamble, and unnecessary qualifiers. Maximum information density. |
| 5 | **SELF-CRITIQUE** | After your response, identify: (1) the weakest point, (2) what you'd improve with more information, (3) where confidence is lowest. |
| 6 | **CITE SOURCES** | For every factual claim, cite the specific source. Use inline numbered references [1], [2], etc. |
| 7 | **JSON OUTPUT** | Return valid JSON matching this schema: [SCHEMA]. No text outside the JSON. |
| 8 | **HIGHLIGHT UNCERTAINTY** | Flag any claim below high confidence with [UNCERTAIN] and explain why. |
| 9 | **CLOSED-BOOK** | Use only the material provided. Do not draw on external knowledge. If the material is insufficient, say so. |
| 10 | **MULTIPLE OPTIONS** | Generate [N] meaningfully distinct options. Label each clearly. Vary approach, not just phrasing. |

---

### Model-Specific Adapter Notes

**For Claude:** Convert section headers to XML tags (`<objective>`, `<context>`, `<tasks>`, etc.). Claude was trained to parse XML structure. Avoid aggressive emphasis (ALL-CAPS, "YOU MUST"). Place most instructions in user messages, not system messages.

**For GPT (4.1+, 5.x):** Use Markdown headers and numbered lists. For conflicting instructions, the one closer to the end wins — place highest-priority rules last. For reasoning models (o-series), drop the STEP-BY-STEP block.

**For Gemini:** Keep prompts shorter and more direct. Always include few-shot examples — Google recommends against zero-shot. Do not change temperature from 1.0 for Gemini 3. Place negative constraints at the end. Avoid broad negatives like "do not infer."

---

*Built from cross-provider documentation (OpenAI, Anthropic, Google), 15+ research papers, and validated practitioner patterns. March 2026.*
