---
title: "⚔️ Kiro Debate 아키텍처: 멀티 LLM 스트리밍·다자간 토론 및 ChromaDB 로컬 RAG 파이프라인 구축"
description: "AI 토론 아레나 kiro-debate의 대규모 기능 개편 상세 분석: 멀티 프로바이더(NVIDIA NIM, AWS Bedrock, OpenRouter) real-time 스트리밍, 2~5인 다자간 토론, 의사결정 비교 보고서, 그리고 ChromaDB + HuggingFace 로컬 RAG 파이프라인 연동"
pubDate: "2026-08-07"
heroImage: "../../../assets/blog-placeholder-2.jpg"
categories: ["AI", "Agent", "Architecture", "RAG", "ChromaDB"]
---

기술 의사결정 회의 전, 단일 LLM의 답변에 의존하는 대신 서로 다른 관점을 가진 <strong>다자간 AI 에이전트가 교차 검증(Cross-Verification)</strong>하며 대립·협력하는 <strong>kiro-debate (AI Debate Arena)</strong>의 대규모 개편 및 로컬 RAG 파이프라인 아키텍처를 상세히 분석합니다.

---

## 1. 개편 배경 및 동기

기존 토론 아레나 버전에서는 다음과 같은 한계점이 존재했습니다:

1. **단일 프로바이더 고정**: 특정 클라우드 LLM 모델에 의존하여 최신 120B/70B 모델이나 타 프로바이더 모델 호환성 부재.
2. **2인 토론의 한계**: 찬성/반대 2인 구도로는 기획/개발/보안/운영 등 다각도 실무 이해관계자(Multi-party)의 논의 수용 불가.
3. **실시간성 부족**: 응답 완결까지 대기 시간이 길어 대화 흐름 몰입감 저하 (SSE 실시간 토큰 스트리밍 필요).
4. **최신 팩트 기반 검증 부재 (RAG 필요성)**: LLM의 과거 학습 데이터에만 의존하여 최신 뉴스/기술 트렌드 반영 불가 및 환각 현상 발생.

이를 해결하기 위해 **멀티 LLM 스트리밍 엔진**, **2~5인 다자간 토론**, **의사결정 비교 보고서**, 그리고 **ChromaDB + HuggingFace 로컬 RAG 파이프라인**이 구축되었습니다.

---

## 2. 상세 기능 및 아키텍처 개편 내역

![Kiro Debate UI 스크린샷](../../../assets/kiro_debate_screen.png)

```mermaid
graph TD
    subgraph Multi-Agent RAG Debate Pipeline
        User[사용자 주제 입력] --> RAG[로컬 RAG 파이프라인]
        RAG -->|1. 뉴스 RSS 수집| RSS[Google News RSS]
        RAG -->|2. 로컬 1024-d 임베딩| VectorEngine[Local Hash / E5 Embedder]
        RAG -->|3. 백그라운드 벡터 저장 & 검색| ChromaDB[(ChromaDB Vector Store)]
        ChromaDB -->|4. 상위 5개 팩트 주입| Prompt[System Prompt + Context]
        
        Prompt --> Engine[Multi-Provider LLM Engine]
        Engine -->|NVIDIA NIM| Nemotron[Nemotron 3 Super 120B / Llama 3.3 70B]
        Engine -->|AWS Bedrock| Bedrock[Claude 3.5 Sonnet / Nova Pro]
        Engine -->|OpenRouter| OpenRouter[Claude 3.5 Sonnet / GPT-4o]
        
        Engine -->|SSE Stream| UI[Real-time SSE Stream UI]
        UI --> Compare[회의 후 실제 결론 비교 & PDF/MD Export]
    end
```

### 🎯 주요 기능 개선

| 구분 | 변경 전 | 개편 후 | 개편 효과 |
| :--- | :--- | :--- | :--- |
| **LLM 프로바이더** | AWS Bedrock 단일 | **NVIDIA NIM** (Nemotron 3 Super 120B, Llama 3.3 70B) / **AWS Bedrock** / **OpenRouter** 지원 | 최신 120B급 오픈소스 모델 및 멀티 프로바이더 자유 유연 선택 |
| **토론 인원** | 2인 (찬성/반대) 고정 | **2~5인 다자간 토론** (역할/페르소나 동적 생성) | 기획/개발/보안/운영 등 멀티 라이벌 페르소나 교차 토론 |
| **응답 방식** | 폴링 / 배치 완료 출력 | **Server-Sent Events (SSE) 실시간 글자 스트리밍** | 체감 대기시간 소멸 및 실시간 타이핑 UI 구현 |
| **RAG 엔진** | 미지원 | **Google News RSS + HuggingFace 로컬 임베딩 + ChromaDB Vector Store** | 최신 팩트 데이터 기반 논리 보강 및 환각 최소화 |
| **결과 비교 및 내보내기** | 화면 캡처 | **회의 후 실제 결론 비교 분석 API** & **Markdown/PDF 내보내기** | 실제 조직 의사결정과 AI 토론 결과의 정밀 비교 리포트 제공 |

---

## 3. RAG 및 멀티 에이전트 시스템 동작 구조

ChromaDB 백엔드 영속성 디렉토리(`chromadb-data`) 기반으로 실시간 뉴스 수집과 로컬 임베딩 벡터 생성이 다음과 같이 수신 처리됩니다:

- **Vector Store DB 구성**: `chroma.sqlite3` 및 HNSW 인덱스 파일 유지.
- **컬렉션 저장 상태**: 수집된 최신 뉴스 기사 및 1024차원 임베딩 벡터 데이터가 성공적으로 인덱싱됨.

```text
[RAG] 주제 검색 시작: "AWS EC2 ECS Fargate 전환 서비스"
[RAG] RSS 결과: 8건
[RAG] 새 기사 8건 임베딩 중...
[RAG] 로컬 1024차원 임베딩 완료
[RAG] ChromaDB 저장 완료
[RAG] 유사 문서 5건 추출 완료
```

이와 같은 시스템 개편을 통해 `kiro-debate`는 실시간 뉴스 팩트와 멀티 프로바이더 LLM을 결합하여, 2~5인 토론부터 실제 결론과의 비교까지 한 곳에서 할 수 있게 되었습니다.

