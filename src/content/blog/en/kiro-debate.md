---
title: "⚔️ Kiro Debate Update (2026-08-06): Multi-Agent Persona & Feature Improvements"
description: "Detailed analysis of the August 6, 2026 kiro-debate update: Collaborative debate personas, output/token optimizations, incremental judge summaries, and UI/bug fixes."
pubDate: "2026-08-06"
heroImage: "../../../assets/blog-placeholder-2.jpg"
categories: ["AI", "Agent", "Bedrock"]
---

Instead of relying on a single AI model for complex technical decisions, **kiro-debate (AI Debate Arena)** enables two AI agents with distinct perspectives to cross-verify arguments.

This post analyzes the **August 6, 2026 update**, focusing on persona improvements, token limit optimizations, incremental judge summaries, and UI bug fixes.

---

## 1. Persona & Prompt Enhancements

The latest release focuses on finding **optimal solutions collaboratively** rather than competitive arguing.

### Senior Expert Personas & Collaborative Style
- **Senior Expert Persona**: Agents bring 10+ years of domain experience, grounding arguments in empirical data, failure cases, and trade-offs.
- **Collaborative Progression**: Agents acknowledge valid points from the opponent before presenting counterarguments or compromise solutions.
- **Fact-Checking Guardrails**: If input data contradicts model knowledge, agents explicitly flag it (`⚠️ Fact check required:`).

```mermaid
graph TD
    subgraph Collaborative Debate Flow
        AgentA[Agent A - Senior Field / Data Perspective] -->|Acknowledge & Counter| AgentB[Agent B - Analytical / Risk Perspective]
        AgentB -->|Propose Compromise & Rebut| AgentA
        AgentA & AgentB -->|Focus on New Points| User[User Intervention]
        User -->|No Repetition & New Scope| Judge[Neutral Judge - Incremental Summary]
    end
```

---

## 2. August 6, 2026 Detailed Changelog

### Feature Updates
| Feature | Update Description |
| :--- | :--- |
| **LLM Model** | Haiku 4.5 → **Sonnet 4.6** (Bedrock) / Nemotron 3 Super 120B |
| **Output Length** | 500 chars → 800 chars → **400 chars max** (2-3 concise claims) |
| **Max Tokens** | **1,200 (Debater) / 2,000 (Judge)** |
| **Repetition Guard** | Injects previous context into system prompt; explicitly bans repetition |
| **Context Ingestion** | Injected into both system and first user prompts; bans generic answers |
| **Incremental Judge** | Summarizes **only newly added points** after user intervention |
| **UI Enhancements** | LLM model badge in header, setup collapse, sidebar toggle (`◀`), smart auto-scroll |

### Bug Fixes
| Issue | Root Cause | Fix |
| :--- | :--- | :--- |
| **Start button unresponsive** | Leftover `currentDebate` skipped new debate logic | Always trigger new debate if no `userIntervention` |
| **Role swapping on resume** | Missing explicit role definition in intervention prompt | Added "You are in '${role}' position" reminder |
| **Repetition on resume** | No previous context in system prompt | Injected summary & instructed to answer new scope only |
| **Context not cleared** | `newDebate()` omitted context textarea reset | Added `document.getElementById('context').value = ''` |

---

## 3. Final Debater Prompt Rules

```
Rules:
- Do not repeat previously stated arguments.
- If user input is provided, focus exclusively on the new scope.
- Be concise: 2-3 key claims, 1-2 sentences each. No verbose intros or unnecessary examples.
- Acknowledge valid points from the opponent in a single line before counter-arguing.
- Explicitly cite specific conditions (headcount, budget, timeline) from 'Current Context'. Avoid generic statements.
- If provided info contradicts your knowledge, flag it with "⚠️ Fact check required:" before proceeding.
- Response in Korean, under 400 characters.
```

Through these prompt personas and UI/bug fixes, `kiro-debate` delivers highly efficient, data-backed technical decision support.
