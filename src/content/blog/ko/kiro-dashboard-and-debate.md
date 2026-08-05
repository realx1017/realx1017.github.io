---
title: "📊 Kiro 에이전트 생태계 도구 분석: kiro-dashboard & kiro-debate 구조 및 기능 탐구"
description: "Kiro CLI 에이전트/스킬/MCP 상태를 실시간 모니터링하는 kiro-dashboard와 AWS Bedrock 기반 멀티 에이전트 토론 아레나 kiro-debate의 구조, 특징 및 구현 방식을 분석합니다."
pubDate: "2026-08-05"
heroImage: "../../../assets/blog-placeholder-1.jpg"
categories: ["AI", "Agent", "Architecture"]
---

Kiro CLI 환경을 확장하고 효율적으로 관리하기 위해 구현된 두 가지 주요 보조 도구인 **kiro-dashboard**와 **kiro-debate**의 아키텍처 및 내부 구조를 분석합니다. 

단순한 에이전트 호출을 넘어, 시스템 상태 모니터링과 다중 에이전트 토론(Multi-Agent Debate) 시스템을 어떻게 구축했는지 살펴봅니다.

---

## 1. kiro-dashboard: Kiro CLI 모니터링 대시보드

`kiro-dashboard`는 Kiro CLI에서 동작하는 **에이전트(Agents)**, **스킬(Skills)**, **MCP(Model Context Protocol)** 서버의 상태와 활동 로그를 실시간으로 시각화하는 모니터링 웹 애플리케이션입니다.

```mermaid
graph TD
    subgraph Kiro Dashboard Architecture
        Client[Web Browser] <-->|HTTP / WS| Server[server.js - Node.js Server]
        Server <-->|File Read / Event Watch| KiroState[~/.kiro & Log Storage]
        Server --> UI[Static Dashboard App /public]
    end
```

### 주요 특징 및 아키텍처
1. **Zero External Dependency**: Node.js 내장 모듈(`http`, `fs`, `path` 등)만을 활용하여 외부 npm 패키지 의존성 없이 가볍고 빠르게 동작하도록 설계되었습니다.
2. **실시간 현황 모니터링**:
   - 등록된 서브에이전트 목록 및 실시간 실행 상태(Running, Idle, Errored 등) 조회
   - 바인딩된 스킬 목록 및 연동된 MCP 서버 상태 표시
   - 세션별 감사 로그(Audit History Log) 시각화

---

## 2. kiro-debate: AWS Bedrock 기반 AI Debate Arena

`kiro-debate`는 두 개의 AI 에이전트가 주어진 주제에 대해 서치/추론하고 토론을 펼치는 **AI Debate Arena** 애플리케이션입니다.

```mermaid
graph TD
    subgraph AI Debate Arena Loop
        AgentA[Agent A - 찬성/논증] -->|Argument| Bedrock[AWS Bedrock Runtime API]
        Bedrock -->|Response| AgentB[Agent B - 반론/rebuttal]
        AgentB -->|Rebuttal| Bedrock
        Bedrock -->|Event Stream| WebUI[Real-time Arena UI]
    end
```

### 주요 특징 및 아키텍처
1. **AWS Bedrock SDK 연동**:
   - `@aws-sdk/client-bedrock-runtime` 및 `@aws-sdk/credential-providers`를 활용하여 Claude 및 Llama 등 생성형 AI 모델과 안정적으로 통신합니다.
2. **토론 세션 저장 및 재생**:
   - 진행된 토론 결과와 각 라운드별 발언 데이터는 JSON 데이터 형식(`data/*.json`)으로 영구 보존됩니다.
   - 라운드별 인프라/기술 의사결정 시 AI 간 교차 검증 및 의견 대립 과정을 기록하여 사후 분석 자료로 활용합니다.

---

## 3. 요약 및 활용 전략

| 도구 명칭 | 핵심 목적 | 주요 기술 스택 | 주요 특징 |
| :--- | :--- | :--- | :--- |
| **kiro-dashboard** | Kiro 에이전트/스킬/MCP 가시성 확보 | Node.js Vanilla HTTP | 의존성 없는 경량 실시간 대시보드 |
| **kiro-debate** | 멀티 에이전트 cross-verification 토론 | AWS Bedrock, Node.js | Bedrock 기반 실시간 교차 토론 아레나 |

`kiro-dashboard`를 통한 중앙 집중형 상태 관리와 `kiro-debate`를 통한 AI 에이전트 상호 교차 검증 구조를 조합함으로써, 보다 안전하고 가시성 높은 **자율형 AI 에이전트 운영 체계**를 구축할 수 있습니다.
