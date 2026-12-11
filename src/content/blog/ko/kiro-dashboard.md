---
title: "📊 Kiro Dashboard 분석: Kiro CLI 에이전트·스킬·MCP 가시성 확보 및 모니터링 체계"
description: "Kiro CLI 에이전트, 스킬, MCP 서버의 상태 및 실행 로그를 실시간으로 시각화하는 kiro-dashboard의 architecture와 Zero-Dependency 구현 분석"
pubDate: "2026-08-05"
heroImage: "../../../assets/kiro_dashboard_preview.png"
categories: ["AI", "Agent", "Monitoring"]
---

Kiro CLI 기반 자율형 에이전트를 안정적으로 운영하기 위해서는 각 에이전트의 현재 동작 상태와 등록된 스킬, 바인딩된 MCP(Model Context Protocol) 서버에 대한 가시성 확보가 필수적입니다.

본 포스트에서는 Kiro CLI 모니터링 전용 웹 대시보드인 **kiro-dashboard**의 구조와 핵심 구현 원리를 상세히 분석합니다.

---

## 1. kiro-dashboard 핵심 목적

`kiro-dashboard`는 Kiro CLI 내부 상태 정보(`~/.kiro` 및 런타임 저장소)를 파싱하여 개발자 및 운영자에게 실시간 대시보드를 제공하는 경량 웹 애플리케이션입니다.

- **에이전트 런타임 상태 모니터링**: 서브에이전트의 `Running`, `Idle`, `Waiting`, `Errored` 상태 추적
- **스킬 & MCP 바인딩 시각화**: 활성화된 스킬 목록과 MCP 서버 헬스체크 현황 파악
- **감사 로그(Audit Trail) 추적**: 에이전트 수행 이력 및 변경 로그 시각화

---

## 2. 시스템 아키텍처 (Zero-Dependency)

`kiro-dashboard`는 외부 npm 모듈 의존성(Express, React 등) 없이 <strong>Node.js 순수 내장 라이브러리(`http`, `fs`, `path`)</strong>로 구축되어, `npm install` 없이 Node.js만 있으면 실행할 수 있습니다.

```mermaid
graph TD
    subgraph Kiro Dashboard Architecture
        Browser[Client Dashboard UI /public] <-->|HTTP / Polling| Server[server.js - Node HTTP Server]
        Server <-->|File System Read| KiroConfig[~/.kiro / Config & State]
        Server <-->|Parse Audit Logs| AuditLog[ticket/*/history.log]
    end
```

### 아키텍처 특징
1. **Lightweight HTTP Server**: Node.js `http.createServer()` 기반으로 라우팅 및 API 엔드포인트 수신
2. **Dynamic State Parsing**: 로컬 파일 시스템의 에이전트 설정 파일 및 실행 이력 로그를 실시간 읽어 JSON API로 제공
3. **Pure Vanilla UI**: `/public` 디렉토리의 HTML/CSS/JS 조합으로 무거운 번들링 작업 없이 즉시 렌더링

---

## 3. 주요 기능 및 사용성

- **종합 현황 대시보드 요약 카드**: 현재 활성화된 에이전트 수, 로딩된 스킬 수, MCP 연결 수 한눈에 확인
- **에이전트 상세 모달**: 개별 서브에이전트의 상세 프롬프트 및 할당 권한 점검
- **로그 탐색기**: 에이전트가 실행한 커맨드와 발생한 오류 트레이스를 직관적으로 확인

![Kiro Dashboard Preview](../../../assets/kiro_dashboard_preview.png)

`kiro-dashboard`를 활용하면 백그라운드에서 동작하는 AI 에이전트의 작업 과정을 투명하게 관찰할 수 있어, 의도치 않은 동작이나 리소스 낭비를 효과적으로 제어할 수 있습니다.
