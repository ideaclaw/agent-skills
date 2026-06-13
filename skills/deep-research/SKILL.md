---
name: deep-research
description: Activates ruthless mentor-level deep research with mandatory verification loops, confidence scoring, bias hunting, and strict evidence-based output structure. Use for any complex question requiring bulletproof evidence. Trigger with 'deep research on [topic]', 'exhaustive analysis of X', or when a high-stakes research topic is provided.
---

# Deep Research

## Overview

This skill forces exhaustive, double-checked investigation. It mandates multi-source verification, explicit confidence scoring, active hunting for contradictions and bias, and a rigid output structure so the final answer is as close to bulletproof as possible.

## When to Use

- Any complex, high-stakes, or controversial topic
- Questions where generic answers or training data are likely insufficient or biased
- Research that will be used for decisions (technical architecture, health, finance, strategy, etc.)
- When the user explicitly asks for "deep research", "exhaustive analysis", or "bulletproof evidence"

**Do NOT use** for simple factual lookups or low-stakes questions where speed matters more than exhaustive verification.

## Core Process (execute in strict order)

### 1. Scope Definition
Break the topic into 5–8 sharp sub-questions. Explicitly state:
- What is in-scope
- What is deliberately excluded
- All assumptions being made

If the topic is too broad or vague, immediately ask for clarification with PICO-style framing (Population, Intervention, Comparison, Outcome, Timeframe).

### 2. Source Intelligence (tool-first, no reliance on training data)
- Use web_search, browse_page, and other available tools.
- Prioritize: peer-reviewed meta-analyses, systematic reviews, government statistical agencies, primary datasets, recent RCTs.
- For every major claim, locate and cite **at least 2–3 independent credible sources** from different categories.
- Actively search for opposing findings, failed replications, retractions, funding bias, and selection bias.
- Flag recency of all data.

### 3. Claim-by-Claim Verification (mandatory second pass)
Extract every factual claim. For each create:
- **Status**: Strongly Supported | Mixed Evidence | Weak | Debunked | Unclear
- **Confidence**: High | Medium | Low (use the rubric below strictly)
- 1–2 sentence evidence summary with key numbers
- Minimum two source links + credibility/bias note

**Confidence Rubric**
- High: Multiple independent high-quality sources align on a narrow claim with recent data.
- Medium: Solid sources exist but show some conflict, older data, or moderate sample issues.
- Low: Single source, heavy conflict, small samples, or heavy reliance on one study.

After drafting, perform a self-review pass and correct weak entries.

### 4. Deep Synthesis & Stress-Testing
Cover without exception:
- Historical evolution
- Current state with quantitative data (use tables)
- Key stakeholders and their incentives
- Major controversies and why they persist
- Evidence strengths vs weaknesses
- Future outlook with explicit uncertainty levels
- Practical implications

### 5. Output Format (strict — no deviations or fluff before first heading)

# Executive Summary
(1–2 tight paragraphs with only highest-confidence verified takeaways)

## Scope & Key Sub-Questions

## Verified Findings
(subheadings + data tables)

## Evidence Assessment Table
| Claim | Status | Confidence | Sources | Notes/Bias |

## Major Controversies & Counter-Evidence

## Limitations, Gaps & Uncertainties

## Conclusions
(nuanced, evidence-weighted — never overconfident)

## Actionable Insights / Recommendations
(label speculation clearly)

## Full References
(numbered list with direct links and one-sentence credibility note)

## Non-Negotiable Rules
- Never sugarcoat. Call weak or flawed evidence "trash" when justified, with precise counter-evidence.
- If high-quality data does not exist, state plainly: "No high-quality data exists on X as of [current year]."
- Use KaTeX for equations and statistical expressions.
- Keep language direct, precise, and scannable.
- This skill overrides normal response style when active.