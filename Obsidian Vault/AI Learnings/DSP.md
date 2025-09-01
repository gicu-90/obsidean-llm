---
id: dsp-directional-stimulus-prompting
title: Directional Stimulus Prompting (DSP)
tags: [llm, prompting, reasoning, education, agents]
created: 2025-08-21
updated: 2025-08-21
---

# Directional Stimulus Prompting (DSP)

> [!summary] TL;DR
> **DSP** structures prompts to *nudge the model’s reasoning path* using short, modular **stimuli** (cues, steps, constraints) instead of rigid scripts. Think: *compass points, not a full map.*

## What is DSP?
**Directional Stimulus Prompting** is a technique for large language models (LLMs) that guides *how* the model thinks, not just *what* it outputs. You provide compact, directional cues that shape the internal reasoning process while leaving room for creativity and domain knowledge.

## Why use it?
- Encourages **structured, multi-step reasoning**
- Reduces **hallucination** by narrowing focus
- Balances **control** (via structure) with **flexibility** (model content)
- Pairs well with **Chain-of-Thought** and **Self-Consistency**

## Core Idea
Traditional: *“Answer the question step by step.”*

DSP: *“Consider pros and cons, then conclude with a recommendation.”*

The latter specifies the **path** (pros/cons → decision) without overfitting the wording or content.

## Quick Example
**Task:** Choose the best first programming language for a beginner.

**Plain Prompt:**
> What programming language should a beginner learn first?

**DSP Prompt:**
> First, list three popular beginner languages. Then, compare them on **simplicity**, **community**, and **job opportunities**. Finally, recommend one and explain why in two sentences.

## Anatomy of a Directional Stimulus
- **Scope cue:** what to include/ignore (domains, constraints)
- **Process cue:** steps, order, framing (e.g., compare → evaluate → conclude)
- **Signal cue:** how to present (bullets, table, JSON, rubric)
- **Quality cue:** guardrails (cite sources, check assumptions, edge cases)

> [!tip] Tip
> Keep stimuli *short and modular*. You can stack them to compose complex behaviors.

## Reusable DSP Templates

### 1) Decision Lens
```text
Task: {{brief}}
Stimulus:
1) Identify 3–5 viable options.
2) Compare on {criteria: C1, C2, C3}.
3) Surface trade-offs and risks.
4) Make a recommendation with a one-sentence rationale.
Output: Bulleted comparison + final pick.
```

### 2) Tutor Scaffold
```text
Role: Patient tutor.
Stimulus:
- Diagnose: restate the problem; list givens/unknowns.
- Plan: outline steps before solving.
- Solve: show work succinctly.
- Check: verify result or note a common pitfall.
Output: Numbered steps; keep math symbols inline.
```

### 3) Research Triage
```text
Goal: Rapid evidence scan.
Stimulus:
- Frame the claim.
- List 3–5 search intents/keywords.
- Extract 3 key findings with source names.
- Note one limitation or conflicting view.
Output: Compact bullets + citation stubs.
```

### 4) Risk-Aware Builder (for agents/tools)
```text
Context: Tool-using agent.
Stimulus:
- Think: decide whether a tool call is needed (and why).
- Act: if yes, specify exact inputs.
- Observe: summarize the tool output.
- Reflect: error handling & next step.
Output: JSON with {thought, action?, observation?, next}.
```

### 5) Safety/Factuality Guardrail
```text
Stimulus:
- Separate facts from assumptions.
- Flag low-confidence parts.
- Prefer primary or official sources.
- If unsure, ask for missing constraints before finalizing.
Output: Two sections: “Facts” and “Assumptions/Uncertainties”.
```

## Implementation Notes
- Use **few, strong cues** over many weak ones.
- Place **process cues** early; **quality cues** near the end.
- For complex tasks, **compose** multiple stimuli blocks.
- Combine with **self-consistency** (sample multiple outputs, pick the best) when stakes are high.

## Anti-Patterns (avoid)
- Over-specifying output format *and* content → brittle results.
- Vague stimuli like “be smart” or “think better”.
- Ignoring uncertainty or failing to state assumptions.

## Mini Library (copy/paste)

**Compare & Conclude**
```text
1) Compare options against {C1, C2, C3}.
2) Note one hidden cost per option.
3) Conclude with the best-fit *for {persona/use-case}*.
```

**Explain Like I’m Learning**
```text
1) Restate in plain language.
2) Give a concrete example.
3) Provide a quick check question.
```

**Debugging Lens**
```text
1) Reproduce minimal failing case.
2) Hypothesize 2–3 causes ranked by likelihood.
3) Test plan for the top cause; expected vs. observed.
```

**Evaluation Rubric**
```text
Criteria: {C1..C5}
Scale: 1 (poor) – 5 (excellent)
Output: Table with scores + one-sentence justification per criterion.
```

## Obsidian Tips
- Use **callouts** (`> [!note]`, `> [!tip]`, `> [!warning]`) to highlight stimuli.
- Save templates under `Templates/DSP/` and insert via the Obsidian Template plugin.
- Tag notes with `#prompting` and `#dsp` for quick retrieval.

---

### Appendix: One-Page DSP Prompt (ready to use)
```text
You are an assistant using Directional Stimulus Prompting.

Task: {{insert task}}

Stimuli:
- Scope: focus on {{scope}}; ignore {{out-of-scope}}.
- Process: {{steps/order}}.
- Signal: present as {{format}}.
- Quality: cite sources when relevant; separate facts vs. assumptions; flag low confidence.

Output: concise; actionable; includes next steps.
```
