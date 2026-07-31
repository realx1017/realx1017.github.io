---
title: "🐳 로컬 Docker 환경에서 OpenTelemetry와 Grafana LGTM 스택 구축하기"
description: "OTel Collector와 Grafana LGTM(Loki, Grafana, Tempo, Prometheus) 스택을 연동하고, Python/Java 앱의 Observability(Trace, Metric, Log)를 RED 지표 대시보드로 통합 시각화하는 과정 분석"
pubDate: "2026-07-31"
heroImage: "../../../assets/hero_otel_lgtm.jpg"
categories: ["DevOps", "Observability", "Docker", "OpenTelemetry"]
---

마이크로서비스 아키텍처(MSA) 환경이 고도화됨에 따라 여러 서비스 간의 호출 관계와 장애의 전파 경로를 추적하는 일이 매우 중요해졌습니다. 이를 해결하기 위해 표준 가시성(Observability) 프레임워크인 **OpenTelemetry(OTel)**와 Grafana Labs의 오픈소스 모니터링 스택인 **LGTM(Loki, Grafana, Tempo, Mimir/Prometheus)**의 조합이 업계 표준으로 자리 잡고 있습니다.

본 글에서는 로컬 Docker 환경에서 OTel Collector와 LGTM 스택을 구축하고, 직접 계측(Python) 및 자동 계측(Java) 방식을 적용하여 분산 트레이스, 메트릭, 로그 데이터를 수집 및 연동하는 실무적인 아키텍처를 공유합니다.

---

## 1. 아키텍처 개요

구축할 아키텍처는 개별 애플리케이션이 원격 저장소에 가시성 데이터를 직접 보내지 않고, 중간의 **OTel Collector**를 경유하도록 설계되었습니다.

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────────────────────┐
│ Python App  │────▶│                  │     │            LGTM             │
│ (port 8080) │     │  OTel Collector  │────▶│  Tempo · Loki · Prometheus  │
│ team=backend│     │  (port 4317/4318)│     │                             │
└─────────────┘     │                  │     │         Grafana (:3000)     │
                    │  • 배치 처리      │     └─────────────────────────────┘
┌─────────────┐     │  • 속성 주입      │
│  Java App   │────▶│  • 필터링        │
│ (port 8081) │     │                  │
│team=platform│     └──────────────────┘
└─────────────┘
       │
       └── /call-java 으로 서비스간 호출 (분산 트레이스)
```

### OTel Collector를 경유하는 이유 (설계 원칙)
1. **유연한 백엔드 교체**: 애플리케이션 코드를 수정하지 않고 Collector의 설정만 변경하여 Datadog, AWS X-Ray, New Relic 등 다양한 백엔드로 데이터를 라우팅할 수 있습니다.
2. **부하 완화 및 배치 처리**: Telemetry 데이터를 로컬에서 버퍼링하여 대량의 요청을 배치 단위로 묶어 전송하므로 네트워크 자원을 효율적으로 관리합니다.
3. **중앙 집중식 속성 제어**: 개별 애플리케이션 단에서 비즈니스 메타데이터(예: `env`, `team`)를 하드코딩하지 않고, Collector 프로세서 단에서 전역 속성을 일괄 주입할 수 있습니다.

---

## 2. OTel Collector 파이프라인 구성

OTel Collector의 설정 파일(`otel-collector-config.yaml`)은 `receivers`, `processors`, `exporters`, `service`의 4가지 주요 섹션으로 구성됩니다.

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch: # 성능 최적화를 위한 배치 처리
  
  attributes: # 전역 메타데이터 주입
    actions:
      - key: env
        value: local
        action: upsert
      - key: team
        value: devops
        action: upsert

  filter: # 노이즈 차단을 위한 헬스체크 트레이스 제거
    traces:
      span:
        - 'attributes["http.target"] == "/healthz"'

exporters:
  otlp/tempo:
    endpoint: tempo:4317
    tls:
      insecure: true
  prometheus:
    endpoint: 0.0.0.0:8889
  otlp/loki:
    endpoint: http://loki:3100/loki/api/v1/push

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [attributes, filter, batch]
      exporters: [otlp/tempo]
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [prometheus]
    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp/loki]
```

---

## 3. 애플리케이션 계측(Instrumentation) 기법

가시성 데이터를 수집하는 방식은 애플리케이션 코드에 OTel 라이브러리를 녹여내는 **직접 계측(Manual)**과, 소스 코드 수정 없이 런타임에 에이전트를 주입하는 **자동 계측(Automatic)**으로 나뉩니다.

### ① Python Flask 앱 (OTel SDK 직접 계측)
Python 환경에서는 SDK 패키지를 임포트하여 코드에서 명시적으로 Trace, Metric, Logger를 초기화하고 필요한 스팬(Span)을 생성합니다.

```python
import os
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter

# Trace 공급자 설정 및 Collector 연결
otlp_endpoint = os.environ.get("OTEL_EXPORTER_OTLP_ENDPOINT", "http://otel-collector:4317")
provider = TracerProvider()
processor = BatchSpanProcessor(OTLPSpanExporter(endpoint=otlp_endpoint, insecure=True))
provider.add_span_processor(processor)
trace.set_tracer_provider(provider)

tracer = trace.get_tracer(__name__)

# 세밀한 트레이스 정보 생성을 위한 커스텀 스팬 계측
with tracer.start_as_current_span("roll_dice_operation") as span:
    span.set_attribute("dice.result", result)
```
* **장점**: 비즈니스 로직에 필요한 정밀한 비즈니스 키(주문번호, 회원 아이디 등)를 스팬 속성으로 직접 정의할 수 있어 디버깅 효율이 극대화됩니다.

### ② Java HTTP 서버 앱 (OTel Java Agent 자동 계측)
Java 진영에서는 코드를 전혀 수정하지 않고 패키징 단계 혹은 컨테이너 이미지 레이어에 `opentelemetry-javaagent.jar`를 추가하는 방식을 채택합니다.

```dockerfile
# Dockerfile
FROM openjdk:17-alpine
WORKDIR /app
COPY App.class /app/

# OTel Java Agent 다운로드 및 임베드
ADD https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases/latest/download/opentelemetry-javaagent.jar /app/opentelemetry-javaagent.jar

ENTRYPOINT ["java", "-javaagent:/app/opentelemetry-javaagent.jar", "App"]
```
* **장점**: 코드 분석이나 수정의 코스트가 전혀 발생하지 않으며, Spring Boot, Tomcat, gRPC 등 범용 프레임워크의 HTTP 호출이나 DB 쿼리를 JVM 레벨에서 완벽하게 추적합니다.

---

## 4. LGTM의 핵심 가치: Trace ➡️ Log 유동적 연동

장애 탐지 및 디버깅 시에 가장 큰 고충은 **"특정 요청에 대한 트레이스 스팬"과 "그 당시에 기록된 로그"를 매칭**하는 과정입니다. LGTM 스택에서는 Grafana의 데이터소스 설정을 활용하여 이 간극을 제거합니다.

```bash
# Tempo 데이터소스에 tracesToLogsV2 설정 연동 API 호출 예시
curl -s -X PUT "http://localhost:3000/api/datasources/uid/tempo" \
  -H "Content-Type: application/json" -u admin:admin \
  -d '{
    "uid": "tempo",
    "name": "Tempo",
    "type": "tempo",
    "url": "http://localhost:3200",
    "jsonData": {
      "lokiSearch": { "datasourceUid": "loki" },
      "tracesToLogsV2": {
        "datasourceUid": "loki",
        "spanStartTimeShift": "-1m",
        "spanEndTimeShift": "1m",
        "filterByTraceID": true,
        "filterBySpanID": false,
        "tags": [{ "key": "service.name", "value": "service_name" }]
      }
    }
  }'
```

이 연동이 적용되면 다음과 같은 워크플로우가 열립니다:
1. Grafana **Tempo** UI에서 응답 시간이 긴 지연 트레이스를 발견하고 특정 스팬을 선택합니다.
2. 스팬 정보 우측에 활성화된 **로그(Document icon)** 버튼을 클릭합니다.
3. Grafana가 자동으로 **Loki**를 쿼리하여, 해당 스팬의 `trace_id`와 일치하는 동일 시간 범위 내의 애플리케이션 표준 에러 로그들을 스플릿 뷰(Split View)로 띄워 줍니다.

---

## 5. 모니터링 및 경보(Alerting) 설계

가시성 데이터를 모았다면 프로덕션 레벨에서는 효율적인 알림 규칙(Alert Rules)을 설계해야 합니다. 모든 서비스에 각각 Alert Rule을 생성하는 대신, Prometheus 메트릭의 Label을 영리하게 활용한 **단 하나의 통합 Rule**로 모든 마이크로서비스를 자동 대응하도록 설계합니다.

### 1개 규칙으로 n개의 서비스 자동 커버하기
```plaintext
# 5분 기준 서비스별 HTTP 요청 에러율 계산식
sum(rate(traces_spanmetrics_calls_total{status_code="STATUS_CODE_ERROR"}[5m])) by (service)
/ sum(rate(traces_spanmetrics_calls_total[5m])) by (service) * 100
```
이 쿼리문은 `by (service)` 조건으로 개별 서비스 단위를 그룹핑하여 연산하므로, 새로운 서비스가 파이프라인에 추가되어 데이터를 밀어넣기만 하면 별도의 Grafana Alert Rule 수정 없이 경보 감시 대상에 자동으로 포함됩니다.

---

## 6. 프로덕션 운영을 위한 로드맵

로컬 Docker 샌드박스에서 검증을 마친 아키텍처를 프로덕션 환경으로 올리기 위해 아래의 단계를 이어나갈 수 있습니다.

* **IaC(Terraform/OpenTofu) 도입**: Grafana 데이터소스 구성 및 RED 지표 대시보드를 수동으로 구성하지 않고 인프라 코드로 관리하여 재현성을 보장합니다.
* **Mimir/Loki의 Object Storage 이중화**: 프로덕션의 고용량 메트릭과 로그 데이터 저장을 위해 로컬 볼륨을 지양하고 AWS S3 등의 분산 오브젝트 스토리지를 영구 백엔드로 연동합니다.
* **On-Call 시스템 연동**: 알람의 심각도(Severity)에 따라 단순 `warning`은 Slack 경보로, `critical`은 SNS/Lambda 및 Amazon Connect 연동을 통해 시스템 장애 발송 전화를 수신받도록 라우팅 폴리시(Notification Policy)를 분기합니다.

OpenTelemetry와 LGTM 스택은 마이크로서비스 가시성을 위한 가장 강력한 날개입니다. 로컬 샌드박스 테스트부터 시작하여, 분산된 시스템 속에서도 명확한 장애 원인을 일분일초 만에 짚어낼 수 있는 견고한 가시성 환경을 다져나가시길 바랍니다.
