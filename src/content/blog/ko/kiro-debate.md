---
title: "⚔️ Kiro Debate 분석: AWS Bedrock 기반 멀티 에이전트 실시간 토론 아레나"
description: "두 AI 에이전트 간의 실시간 토론을 구동하는 kiro-debate의 구조, AWS Bedrock API 연동 기법 및 토론 데이터 세션 관리 분석"
pubDate: "2026-08-05"
heroImage: "../../../assets/blog-placeholder-2.jpg"
categories: ["AI", "Agent", "Bedrock"]
---

복잡한 기술 아키텍처 선택이나 인프라 설계 의사결정을 내릴 때, 단일 AI 모델의 답변에 의존하는 대신 서로 다른 패러다임과 입장을 가진 **두 AI 에이전트가 교차 검증(Cross-Verification)**하며 토론을 벌이는 접근 방식이 매우 효과적입니다.

본 포스트에서는 AWS Bedrock 기반 멀티 에이전트 토론 시스템인 **kiro-debate (AI Debate Arena)**의 아키텍처 및 세션 관리 구조를 분석합니다.

---

## 1. kiro-debate 핵심 목적 및 특징

`kiro-debate`는 두 개의 AI 에이전트가 주제에 따라 입론(Argument), 반론(Rebuttal), 최종 발언(Summary)을 교대로 주고받으며 논리를 다듬는 **AI Debate Arena** 플랫폼입니다.

- **AWS Bedrock Runtime 연동**: Bedrock SDK(`@aws-sdk/client-bedrock-runtime`)를 통해 Claude 및 Llama 모델 기반 추론 수행
- **멀티 에이전트 인터랙션**: 에이전트 A와 B가 서로의 이치/주장을 인풋 받아 실시간으로 피드백을 주고받는 토론 루프 구동
- **세션 데이터 보존**: 토론 데이터(JSON)를 파싱 및 영구 저장하여 인프라/기술 의사결정의 검토 근거로 활용

---

## 2. 토론 루프 아키텍처 (Debate Arena Loop)

```mermaid
graph TD
    subgraph AI Debate Arena Architecture
        Server[server.js - Debate Controller] -->|Request Argument| AgentA[Agent A - 찬성/논증]
        AgentA -->|Bedrock API Call| Bedrock[AWS Bedrock Runtime]
        Bedrock -->|Argument Result| Server
        Server -->|Pass Context & Request Rebuttal| AgentB[Agent B - 반론/비판]
        AgentB -->|Bedrock API Call| Bedrock
        Bedrock -->|Rebuttal Result| Server
        Server -->|Persist Log| JSONData[data/msf*.json]
        Server -->|Stream UI Updates| WebUI[Arena Web UI]
    end
```

---

## 3. 세션 영속화 및 데이터 구조 (`data/*.json`)

`kiro-debate`는 진행된 모든 토론 세션을 `data/` 디렉토리에 고유 식별자(ID)와 함께 저장합니다.

```json
{
  "sessionId": "msfpiw7qqgh4",
  "topic": "IaC 구현 시 OpenTofu vs CloudFormation 도입 비교",
  "rounds": [
    {
      "round": 1,
      "speaker": "Agent A (OpenTofu)",
      "content": "멀티 클라우드 유연성과 풍부한 생태계 커뮤니티가 강점입니다."
    },
    {
      "round": 1,
      "speaker": "Agent B (CloudFormation)",
      "content": "AWS 네이티브 통합과 서드파티 관리 부담 최소화가 더 우수합니다."
    }
  ]
}
```

이와 같이 교차 토론된 결과물은 향후 기술 로드맵 설정 및 시스템 리스크 검토 시 높은 신뢰도의 분석 자료로 활용할 수 있습니다.
