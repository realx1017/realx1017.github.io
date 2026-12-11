---
title: "🐳 로컬 Docker 환경에서 OpenTelemetry와 Grafana LGTM 스택 구축하기"
description: "OTel Collector와 Grafana LGTM(Mimir, Loki, Tempo, Prometheus) 스택을 연동하고, Python/Java 앱의 Observability(Trace, Metric, Log)를 RED 지표 및 컨테이너 리소스 대시보드로 통합 시각화하는 과정 분석"
pubDate: "2026-07-31"
heroImage: "../../../assets/hero_otel_lgtm.jpg"
categories: ["DevOps", "Observability", "Docker", "OpenTelemetry"]
---

마이크로서비스 아키텍처(MSA) 환경이 고도화됨에 따라 여러 독립된 서비스 간의 호출 관계를 추적하고, 장애 발생 시 원인을 빠르게 규명하는 가시성(Observability) 체계가 핵심 과제로 부상했습니다. 이를 해결하기 위해 벤더 중립적 데이터 수집 표준인 <strong>OpenTelemetry(OTel)</strong>와 Grafana Labs의 오픈소스 가시성 스택인 <strong>LGTM(Loki, Grafana, Tempo, Mimir/Prometheus)</strong>의 연동 조합이 업계 표준으로 자리 잡고 있습니다.

본 글에서는 로컬 Docker 환경에서 각 컴포넌트를 독립적으로 분리 구축하고, <strong>Python(수동 계측)</strong>과 **Java(자동 계측)** 애플리케이션의 **Trace · Metric · Log** 데이터를 수집하여 **RED 지표** 및 **컨테이너 리소스 대시보드**로 통합 시각화하는 전체 아키텍처와 실무 적용 방안을 다룹니다.

---

## 1. 아키텍처 개요 및 설계 원칙

구축할 로컬 Observability 스택은 애플리케이션이 백엔드 저장소에 직접 데이터를 전송하지 않고, 중간의 **OTel Collector**를 경유하도록 설계되었습니다.

```
┌─────────────┐     ┌──────────────────┐     ┌──────────────────────────────────┐
│ Python App  │────▶│                  │────▶│  Tempo    (트레이스 저장 :3200)   │
│ (port 8080) │     │  OTel Collector  │────▶│  Mimir    (메트릭 저장 :9009)     │
│ team=backend│     │  (port 4317/4318)│────▶│  Loki     (로그 저장 :3100)       │
└─────────────┘     │                  │     └──────────────────────────────────┘
                    │  • 배치 처리      │              │
┌─────────────┐     │  • 속성 주입      │              ▼
│  Java App   │────▶│  • 필터링        │     ┌──────────────────────────────────┐
│ (port 8081) │     └──────────────────┘     │  Grafana  (대시보드 :3000)        │
│team=platform│                              └──────────────────────────────────┘
└─────────────┘                                        ▲
       │ /call-java (분산 트레이스)                      │
       └───────────────────────────────────────────────┼──────────────────┐
                                                       │                  │
┌─────────────┐     ┌──────────────────┐     ┌────────┴─────────────────┐ │
│   Docker    │────▶│    cAdvisor      │────▶│  Prometheus (scrape)     │ │
│ Containers  │     │  (port 8088)     │     │  (port 9090)             │ │
└─────────────┘     └──────────────────┘     └──────────────────────────┘ │
                                                                          │
  * Tempo metrics_generator (spanmetrics) ────────────────────────────────┘
```

### 데이터 흐름 및 컴포넌트 역할

| 데이터 흐름 / 경로 | 전송 프로토콜 / 방식 | 설명 및 역할 |
|------------------|--------------------|-------------|
| **앱 ➔ OTel Collector ➔ Tempo** | OTLP gRPC (:4317) | 애플리케이션 분산 트레이스 수집 및 Tempo 저장 |
| **앱 ➔ OTel Collector ➔ Mimir** | Prometheus Remote Write (:9009) | 앱 커스텀 메트릭을 Mimir TSDB에 장기 저장 |
| **앱 ➔ OTel Collector ➔ Loki** | OTLP HTTP (:3100) | 애플리케이션 로그 데이터를 Loki에 전송 |
| **Docker ➔ cAdvisor ➔ Prometheus** | Scrape HTTP (:8088 ➔ :9090) | 컨테이너 CPU, Memory, Network, Disk 리소스 수집 |
| **Tempo ➔ Mimir** | Remote Write | Tempo `metrics_generator`가 트레이스로부터 span metrics 생성 후 Mimir로 전송 |

### Mimir vs Prometheus 역할 분리

실무 환경에서는 저장하는 메트릭의 특성에 따라 백엔드를 분리하는 것이 관리 효율성을 극대화합니다.
* **Mimir**: 애플리케이션 커스텀 메트릭 및 Tempo가 생성한 `spanmetrics`, `service_graph` 메트릭을 수신하는 전용 TSDB 저장소로 활용합니다.
* **Prometheus**: cAdvisor가 노출하는 Docker 컨테이너 레벨 리소스 메트릭을 periodic scrape하는 전용 수집기로 활용합니다.

### 5가지 핵심 설계 원칙

1. **컴포넌트 개별 분리**: All-in-one 단일 이미지 대신 각 백엔드(Mimir, Loki, Tempo, Grafana)를 독립 컨테이너로 배포하여 프로덕션과 동일한 모듈형 구조를 확보합니다.
2. **OTel Collector 중간 경유**: 데이터 라우팅, 배치 버퍼링, 보안 속성 주입, 필터링 logic을 Collector에 위임하여 앱 코드와의 의존성을 분리합니다.
3. **OpenTelemetry 표준 준수**: 벤더 특정 SDK 대신 OTLP 표준 프로토콜로 통일하여 백엔드 교체 시 애플리케이션 코드 수정을 최소화합니다.
4. **cAdvisor 실무 패턴**: 프로덕션 Kubernetes(kubelet cAdvisor)와 동일한 컨테이너 모니터링 방식을 로컬 Docker 환경에 적용합니다.
5. **Trace-Log-Metric 상호 연동**: Grafana 데이터소스 provisioning을 통해 Tempo 트레이스 스팬에서 Loki 로그 및 Mimir 메트릭으로 원클릭 탐색이 가능합니다.

---

## 2. OTel Collector 파이프라인 구성

OTel Collector(`otel-collector-config.yaml`)는 데이터 수신(`receivers`), 가공(`processors`), 전송(`exporters`), 파이프라인 조합(`service`)으로 구성됩니다.

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  # 성능 최적화를 위한 배치 버퍼링
  batch:
    timeout: 5s
    send_batch_size: 1024

  # 공통 비즈니스 메타데이터 자동 주입
  attributes:
    actions:
      - key: env
        value: local
        action: upsert
      - key: team
        value: devops
        action: insert

  # 헬스체크 트레이스 노이즈 차단
  filter:
    traces:
      span:
        - 'attributes["http.target"] == "/healthz"'

exporters:
  # 트레이스 데이터 → Tempo (OTLP gRPC)
  otlp/tempo:
    endpoint: tempo:4317
    tls:
      insecure: true

  # 메트릭 데이터 → Mimir (Prometheus Remote Write API)
  prometheusremotewrite:
    endpoint: http://mimir:9009/api/v1/push

  # 로그 데이터 → Loki (OTLP HTTP API)
  otlphttp/loki:
    endpoint: http://loki:3100/otlp

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch, attributes, filter]
      exporters: [otlp/tempo]
    metrics:
      receivers: [otlp]
      processors: [batch, attributes]
      exporters: [prometheusremotewrite]
    logs:
      receivers: [otlp]
      processors: [batch, attributes]
      exporters: [otlphttp/loki]
```

---

## 3. 애플리케이션 계측 기법: 수동 계측 vs 자동 계측

가시성 데이터를 수집하는 방식은 앱 코드에 SDK를 명시적으로 도입하는 <strong>수동 계측(Manual)</strong>과, 런타임 바이트코드를 조작하는 <strong>자동 계측(Automatic)</strong>으로 구분됩니다.

### ① Python Flask 앱 (OTel SDK 수동 계측)

Python 환경에서는 `opentelemetry-sdk` 패키지를 이용하여 코드 내에서 TracerProvider, MeterProvider, LoggerProvider를 각각 초기화하고 명시적으로 스팬과 메트릭을 수집합니다.

```python
import os
import logging
from flask import Flask, jsonify
from opentelemetry import trace, metrics
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter
from opentelemetry.exporter.otlp.proto.grpc.metric_exporter import OTLPMetricExporter
from opentelemetry.exporter.otlp.proto.grpc._log_exporter import OTLPLogExporter
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.sdk.metrics import MeterProvider
from opentelemetry.sdk.metrics.export import PeriodicExportingMetricReader
from opentelemetry.sdk.resources import Resource
from opentelemetry.instrumentation.flask import FlaskInstrumentor
from opentelemetry.instrumentation.requests import RequestsInstrumentor

otlp_endpoint = os.environ.get("OTEL_EXPORTER_OTLP_ENDPOINT", "http://otel-collector:4317")
resource = Resource.create({"service.name": "python-test-app", "service.version": "1.0.0"})

# 1. Traces 초기화
tracer_provider = TracerProvider(resource=resource)
tracer_provider.add_span_processor(BatchSpanProcessor(OTLPSpanExporter(endpoint=otlp_endpoint, insecure=True)))
trace.set_tracer_provider(tracer_provider)
tracer = trace.get_tracer(__name__)

# 2. Metrics 초기화
metric_reader = PeriodicExportingMetricReader(OTLPMetricExporter(endpoint=otlp_endpoint, insecure=True), export_interval_millis=5000)
meter_provider = MeterProvider(resource=resource, metric_readers=[metric_reader])
metrics.set_meter_provider(meter_provider)
meter = metrics.get_meter(__name__)
request_counter = meter.create_counter("app.request.count", description="Total requests")

# 3. Flask & Requests 자동 계측 연동 (분산 트레이스 헤더 전파)
app = Flask(__name__)
FlaskInstrumentor().instrument_app(app)
RequestsInstrumentor().instrument()

@app.route("/rolldice")
def roll_dice():
    with tracer.start_as_current_span("roll") as span:
        result = random.randint(1, 6)
        span.set_attribute("roll.value", result)
        request_counter.add(1, {"endpoint": "/rolldice"})
        return jsonify({"result": result})

@app.route("/call-java")
def call_java():
    """Python ➔ Java 분산 트레이스 호출"""
    with tracer.start_as_current_span("call-java-order-service") as span:
        # RequestsInstrumentor가 traceparent HTTP 헤더를 자동 주입 (W3C Trace Context)
        resp = requests.get("http://java-app:8081/order", timeout=5)
        span.set_attribute("java.response.status", resp.status_code)
        return jsonify({"python": "ok", "java_response": resp.json()})
```

### ② Java HTTP 서버 앱 (OTel Java Agent 자동 계측)

Java 진영에서는 애플리케이션 **코드 수정 없이** Dockerfile 패키징 레이어에서 `opentelemetry-javaagent.jar`를 다운로드 받아 실행 옵션으로 부여합니다.

```dockerfile
FROM openjdk:17-alpine
WORKDIR /app
COPY App.class /app/

# OTel Java Agent 다운로드
ADD https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases/latest/download/opentelemetry-javaagent.jar /app/opentelemetry-javaagent.jar

# JVM 옵션으로 에이전트 주입
ENTRYPOINT ["java", "-javaagent:/app/opentelemetry-javaagent.jar", "App"]
```

**Java Agent가 제공하는 주요 기능:**
* HTTP/gRPC 요청 수신 및 외부 호출 시 트레이스 생성
* JVM 메모리(Heap/Non-Heap), GC 발생 횟수/지연시간, 스레드 수 자동 측정
* W3C Trace Context (`traceparent`) 헤더 추출 및 분산 트레이스 연속성 유지
* 앱 로그 출력 시 `trace_id` 및 `span_id` 자동 주입

---

## 4. RED 지표 및 Tempo Span Metrics 연동

### RED 지표 개요
마이크로서비스 모니터링의 기본 축인 **RED 지표**는 다음과 같습니다:
* **Rate**: 초당 요청 수 (RPS)
* **Error Rate**: 전체 요청 대비 에러 비율 (%)
* **Duration**: 응답 속도 백분위 분포 (p50, p95, p99 Latency)

### Tempo `metrics_generator`의 역할
애플리케이션에서 별도의 메트릭 수집 코드 없이도, Tempo 저장소의 `metrics_generator` 설정을 활성화하면 수신된 트레이스 스팬 데이터를 실시간 분석하여 **Span Metrics** 및 **Service Graph** 메트릭을 자동 생성합니다.

```yaml
# tempo-config.yaml
metrics_generator:
  registry:
    external_labels:
      source: tempo
  storage:
    path: /var/tempo/wal/generator
    remote_write:
      - url: http://mimir:9009/api/v1/push # 생성된 메트릭을 Mimir로 전송
```

생성된 대표 메트릭:
* `traces_spanmetrics_calls_total`: 서비스/엔드포인트별 요청 수
* `traces_spanmetrics_latency_bucket`: 히스토그램 기반 지연시간 분포
* `traces_service_graph_request_total`: 서비스 간 호출 관계 및 토폴로지 메트릭

---

## 5. Grafana 통합 대시보드 구성

자동 등록(Provisioning)된 Grafana 대시보드(`service-red-overview.json`)는 4개의 핵심 섹션으로 구성됩니다.

| 섹션 | 데이터소스 | 주요 포함 패널 |
|------|-----------|---------------|
| 🚦 **RED Metrics** | Mimir | Total Request Rate (RPS), Error Rate (%), Latency Distribution (p50/p95/p99) |
| 📊 **Endpoint Details** | Mimir | Endpoint별 RPS, Endpoint별 Duration, Error count, Service Dependencies |
| 🖥️ **Container Metrics** | Prometheus | cAdvisor 기반 CPU Usage, Memory Usage, Network I/O, Disk I/O |
| 🔍 **Topology & Logs** | Tempo + Loki | Service Topology Map, Error Logs Split View, All Application Logs |

### cAdvisor 모니터링 특이사항 (macOS Docker Desktop)
cAdvisor(:8088)를 통해 컨테이너 리소스를 추적할 때, Linux OS와 달리 macOS Docker Desktop 환경에서는 컨테이너 `name` 라벨 대신 `id="/docker/<container_id>"` 경로 라벨만 제공되는 특성이 있습니다. 대시보드 PromQL 작성 시 이를 감안하여 `id` 및 `name` 필터링을 적용해야 합니다.

```promql
# 컨테이너 Memory 사용량 조회 예시
sum(container_memory_working_set_bytes{id=~"/docker/.*"}) by (id)
```

---

## 6. Trace ➔ Log 원클릭 연동 (`tracesToLogsV2`)

장애 디버깅 시 가장 유용한 기능은 **트레이스 스팬을 보다가 클릭 한 번으로 해당 순간의 로그를 조회**하는 연동입니다.

Grafana 데이터소스 설정(`datasources.yaml`)에 `tracesToLogsV2` 블록을 구성하면 자동 적용됩니다.

```yaml
# datasources.yaml
apiVersion: 1
datasources:
  - name: Tempo
    type: tempo
    access: proxy
    uid: tempo
    url: http://tempo:3200
    jsonData:
      lokiSearch:
        datasourceUid: loki
      tracesToLogsV2:
        datasourceUid: loki
        spanStartTimeShift: "-1m"
        spanEndTimeShift: "1m"
        filterByTraceID: true
        filterBySpanID: false
        tags:
          - key: "service.name"
            value: "service_name"
```

### 워크플로우 탐색 순서
1. Grafana **Tempo** UI에서 지연이 발생한 트레이스 탐색 및 클릭
2. 타임라인 형태의 스팬 트리에서 에러/지연 스팬 선택
3. 스팬 우측의 **로그 아이콘(Document icon)** 클릭
4. Grafana **Loki**가 선택된 스팬의 `trace_id`와 동일 타임스탬프 범위(-1m ~ +1m)의 로그만 필터링하여 스플릿 뷰(Split View)로 렌더링

---

## 7. 장애 주입 실습 및 검증

로컬 환경 구축 후 아래 스크립트를 통해 정상 트래픽과 에러/지연 트래픽을 주입하여 대시보드의 연동을 검증할 수 있습니다.

```bash
# 1. 정상 요청 주입 (Python & Java)
for i in {1..10}; do
  curl -s http://localhost:8080/rolldice > /dev/null
  curl -s http://localhost:8081/order > /dev/null
done

# 2. 에러 및 지연 주입
for i in {1..20}; do
  curl -s http://localhost:8080/error > /dev/null
  curl -s http://localhost:8080/slow > /dev/null
  sleep 1
done

# 3. 분산 트레이스 주입 (Python ➔ Java 연동 호출)
for i in {1..5}; do
  curl -s http://localhost:8080/call-java > /dev/null
done
```

`GET /call-java` 호출 시 Python 서비스가 HTTP 클라이언트를 통해 Java 서비스 `/order`를 호출하면서 `traceparent` 헤더가 전달되어 Grafana Tempo 토폴로지 맵 상에 `python-test-app ➔ java-order-service` 간 호출 관계가 선명하게 표현됩니다.

---

## 8. 프로덕션(Production) 아키텍처 비교 & 발전 방향

본 로컬 Docker 환경은 검증용 샌드박스로서 프로덕션 환경으로 확장 시 다음과 같은 아키텍처 전환이 필요합니다.

| 항목 | 로컬 Docker 환경 | 프로덕션 (Production) 확장 |
|------|-------------------|--------------------------|
| **스토리지 백엔드** | Docker Named Volume | AWS S3, GCS 등 Object Storage (Mimir/Loki/Tempo 분산 저장) |
| **컨테이너 메트릭** | cAdvisor 단일 컨테이너 | Kubernetes kubelet 내장 cAdvisor |
| **Collector 배포 패턴** | 단일 Docker 컨테이너 | K8s DaemonSet (노드 단위) 또는 Pod Sidecar 패턴 |
| **고가용성 (HA)** | 단일 인스턴스 | 각 컴포넌트(Mimir/Loki/Tempo) 분산 클러스터링 및 Ring 구성 |
| **인프라 관리** | Docker Compose + Provisioning | Terraform / OpenTofu (IaC) 및 Helm Chart 관리 |
| **경보 연동 (Alerting)** | Grafana UI 내 설정 | Prometheus Alertmanager + Slack / PagerDuty / Amazon Connect |

---

## 9. 결론

OpenTelemetry와 Grafana LGTM 스택의 조합은 표준화된 데이터 수집과 유연한 백엔드 연동을 동시에 제공하는 강력한 가시성 솔루션입니다. 

로컬 Docker 샌드박스를 통해 **수동/자동 계측**, **Mimir/Prometheus 역할 분리**, **RED 지표 시각화**, **Trace ➔ Log 원클릭 디버깅** 구조를 이해하고 다져놓는다면, 프로덕션 대규모 마이크로서비스 환경에서도 순식간에 장애 원인을 짚어낼 수 있는 견고한 모니터링 체계를 갖출 수 있습니다.
