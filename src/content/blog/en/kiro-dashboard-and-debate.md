---
title: "📊 Kiro Agent Ecosystem Tools: Technical Analysis of kiro-dashboard & kiro-debate"
description: "Exploring the architecture and capabilities of kiro-dashboard (real-time monitoring for Kiro CLI agents/skills/MCP) and kiro-debate (multi-agent debate arena powered by AWS Bedrock)."
pubDate: "2026-08-05"
heroImage: "../../../assets/blog-placeholder-1.jpg"
categories: ["AI", "Agent", "Architecture"]
---

To extend and effectively manage the Kiro CLI ecosystem, two key auxiliary tools were developed: **kiro-dashboard** and **kiro-debate**. 

This article explores their architecture, design principles, and how they contribute to monitoring system state and orchestrating multi-agent collaboration.

---

## 1. kiro-dashboard: Kiro CLI Monitoring Dashboard

`kiro-dashboard` is a web application designed to monitor the real-time status of **agents**, **skills**, and **MCP (Model Context Protocol)** servers running within the Kiro CLI environment.

```mermaid
graph TD
    subgraph Kiro Dashboard Architecture
        Client[Web Browser] <-->|HTTP / WS| Server[server.js - Node.js Server]
        Server <-->|File Read / Event Watch| KiroState[~/.kiro & Log Storage]
        Server --> UI[Static Dashboard App /public]
    end
```

### Key Capabilities & Architecture
1. **Zero External Dependencies**: Built entirely using native Node.js modules (`http`, `fs`, `path`), ensuring zero npm overhead and lightweight performance.
2. **Real-time Status Monitoring**:
   - Displays active subagent lifecycles and states (Running, Idle, Errored).
   - Shows registered skills and bound MCP server connections.
   - Visualizes audit trail history logs for auditing and debugging.

---

## 2. kiro-debate: AI Debate Arena Powered by AWS Bedrock

`kiro-debate` is an **AI Debate Arena** where two autonomous AI agents discuss and critique complex topics in real-time.

```mermaid
graph TD
    subgraph AI Debate Arena Loop
        AgentA[Agent A - Proponent] -->|Argument| Bedrock[AWS Bedrock Runtime API]
        Bedrock -->|Response| AgentB[Agent B - Opponent]
        AgentB -->|Rebuttal| Bedrock
        Bedrock -->|Event Stream| WebUI[Real-time Arena UI]
    end
```

### Key Capabilities & Architecture
1. **AWS Bedrock SDK Integration**:
   - Interfaces directly with `@aws-sdk/client-bedrock-runtime` to leverage foundational models (e.g., Claude, Llama) for multi-perspective analysis.
2. **Debate Session Persistence**:
   - Debate transcripts and round-by-round arguments are persisted as JSON files (`data/*.json`).
   - Serves as a cross-verification tool for technical decision-making before applying infrastructure changes.

---

## 3. Summary & Operational Impact

| Component | Primary Purpose | Tech Stack | Key Characteristic |
| :--- | :--- | :--- | :--- |
| **kiro-dashboard** | Centralized visibility for Kiro CLI | Node.js Vanilla HTTP | Zero-dependency, lightweight monitoring |
| **kiro-debate** | Multi-agent cross-verification arena | AWS Bedrock, Node.js | Real-time AI debate session recording |

By combining centralized state visibility with `kiro-dashboard` and multi-perspective cross-verification with `kiro-debate`, we achieve a robust framework for managing autonomous AI agent systems safely.
