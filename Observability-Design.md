# 통합 모니터링 (Metrics / Logs)

## 개요

이 프로젝트의 관측성(Observability) 스택은 **메트릭**과 **로그**를 단일 파이프라인으로 수집하여
외부 관리 서버에서 통합 시각화·알람을 제공하는 구조로 설계되었다.

수집 에이전트(Grafana Alloy)는 Kubernetes 클러스터 내부에서 DaemonSet으로 동작하고,
수집된 데이터는 클러스터 외부의 관리 서버(Rocky Linux 9)로 push된다.
관리 서버는 Docker Compose로 Prometheus, Loki, Grafana, Alertmanager를 운영한다.

이 구조를 선택한 이유는 **클러스터 장애 시에도 관측 데이터가 보존**되어야 하기 때문이다.
관측 스택이 클러스터 안에 있으면 클러스터가 죽는 순간 로그와 메트릭도 함께 사라진다.

---

## 전체 아키텍처

```
┌─────────────────────────────────────────────────┐
│               Kubernetes Cluster                 │
│                                                  │
│  ┌─────────────┐   ┌──────────────────────────┐ │
│  │ boutique NS │   │      monitoring NS        │ │
│  │ (앱 파드들)  │   │  Alloy DaemonSet          │ │
│  │             │◄──│  kube-state-metrics       │ │
│  │             │   │  node-exporter            │ │
│  └─────────────┘   └────────────┬─────────────┘ │
│                                  │               │
└──────────────────────────────────┼───────────────┘
                                   │ remote_write (메트릭)
                                   │ push (로그)
                    ┌──────────────▼──────────────┐
                    │     관리 서버 (Docker Compose) │
                    │                              │
                    │  Prometheus  :9090           │
                    │  Loki        :3100           │
                    │  Grafana     :3000           │
                    │  Alertmanager:9093           │
                    └──────────────────────────────┘
                                   │
                                   ▼
                              Slack 알람
```

---

## 컴포넌트 구성

### 관리 서버 — Docker Compose

관리 서버는 클러스터와 분리된 독립 서버(Rocky Linux 9)에서 운영된다.
모든 관측 컴포넌트는 Docker Compose로 관리하여 단일 명령으로 기동/중지가 가능하다.

| 컴포넌트 | 포트 | 역할 |
|---|---|---|
| Prometheus | 9090 | 메트릭 저장소, PromQL, 알람 규칙 평가 |
| Loki | 3100 | 로그 저장소, LogQL |
| Grafana | 3000 | 통합 시각화 (Prometheus + Loki 동시 조회) |
| Alertmanager | 9093 | 알람 라우팅 → Slack 전송 |

Prometheus는 `--web.enable-remote-write-receiver` 플래그로 기동하여
Alloy의 remote_write 요청을 수신한다.

<details>
<summary>docker-compose.yml 핵심 설정</summary>

```yaml
services:
  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - /home/monitoring/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
      - /home/monitoring/prometheus/rules.yml:/etc/prometheus/rules.yml
      - /home/monitoring/prometheus/data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--web.enable-remote-write-receiver'

  alertmanager:
    image: prom/alertmanager:latest
    ports:
      - "9093:9093"
    volumes:
      - /home/monitoring/alertmanager/alertmanager.yml:/etc/alertmanager/alertmanager.yml

  loki:
    image: grafana/loki:latest
    ports:
      - "3100:3100"

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    depends_on:
      - prometheus
      - loki
      - alertmanager
```

</details>

---

### 클러스터 — Grafana Alloy

Alloy는 Kubernetes 클러스터 내부에서 DaemonSet으로 동작하는 수집 에이전트다.
각 노드에 1개씩 배포되어 해당 노드의 파드 메트릭과 로그를 수집한다.

Argo CD Application으로 Helm 배포되며, `alloy-values.yaml`로 설정을 관리한다.

**수집 대상**

| 대상 | 방식 | 목적지 |
|---|---|---|
| 파드 메트릭 (앱) | `prometheus.scrape` | Prometheus remote_write |
| 파드 로그 | `loki.source.file` | Loki push |
| node-exporter | `prometheus.scrape` | Prometheus remote_write |
| kube-state-metrics | `prometheus.scrape` | Prometheus remote_write |

**수집 흐름**

```
각 노드의 /var/log/pods/*  ──► loki.source.file ──► loki.write ──► Loki
각 파드 메트릭 endpoint    ──► prometheus.scrape ──► prometheus.remote_write ──► Prometheus
node-exporter             ──► prometheus.scrape ──► prometheus.remote_write ──► Prometheus
kube-state-metrics        ──► prometheus.scrape ──► prometheus.remote_write ──► Prometheus
```

<details>
<summary>alloy-values.yaml 핵심 설정</summary>

```yaml
alloy:
  configMap:
    content: |
      prometheus.remote_write "default" {
        endpoint {
          url = "http://<MANAGEMENT_SERVER_IP>:9090/api/v1/write"
        }
      }
      loki.write "default" {
        endpoint {
          url = "http://<MANAGEMENT_SERVER_IP>:3100/loki/api/v1/push"
        }
      }

      # 파드 메트릭 + 로그 수집
      discovery.kubernetes "pods" {
        role = "pod"
      }
      discovery.relabel "pods" {
        targets = discovery.kubernetes.pods.targets
        rule {
          source_labels = ["__meta_kubernetes_namespace"]
          target_label  = "namespace"
        }
        rule {
          source_labels = ["__meta_kubernetes_pod_name"]
          target_label  = "pod"
        }
        rule {
          source_labels = ["__meta_kubernetes_pod_uid", "__meta_kubernetes_pod_container_name"]
          separator     = "/"
          replacement   = "/var/log/pods/*$1/$2/*.log"
          target_label  = "__path__"
        }
      }
      prometheus.scrape "pods" {
        targets    = discovery.relabel.pods.output
        forward_to = [prometheus.remote_write.default.receiver]
      }
      loki.source.file "pods" {
        targets    = discovery.relabel.pods.output
        forward_to = [loki.write.default.receiver]
      }

      # kube-state-metrics 수집
      discovery.kubernetes "kube_state_metrics" {
        role = "pod"
        namespaces { names = ["monitoring"] }
        selectors {
          role  = "pod"
          label = "app.kubernetes.io/name=kube-state-metrics"
        }
      }
      discovery.relabel "kube_state_metrics" {
        targets = discovery.kubernetes.kube_state_metrics.targets
        rule {
          source_labels = ["__meta_kubernetes_pod_ip"]
          replacement   = "$1:8080"
          target_label  = "__address__"
        }
      }
      prometheus.scrape "kube_state_metrics" {
        targets    = discovery.relabel.kube_state_metrics.output
        forward_to = [prometheus.remote_write.default.receiver]
        job_name   = "kube-state-metrics"
      }

# 마스터 노드 toleration (컨트롤플레인 로그 수집용)
controller:
  tolerations:
    - key: "node-role.kubernetes.io/control-plane"
      operator: "Exists"
      effect: "NoSchedule"
```

</details>

---

### 컨트롤플레인 로그 수집

기본 DaemonSet은 워커 노드에만 배포된다.
마스터 노드의 `kube-apiserver`, `etcd`, `scheduler` 로그를 수집하려면
`controller.tolerations`에 `control-plane: NoSchedule` toleration을 추가해야 한다.

이 설정이 없으면 마스터 노드에 Alloy가 스케줄링되지 않아
컨트롤플레인 컴포넌트의 로그가 Loki에 수집되지 않는다.

---

## 알람 설계

### Alertmanager — Slack 연동

Alertmanager는 Prometheus의 알람 규칙이 발화하면 Slack Webhook으로 메시지를 전송한다.

```yaml
# alertmanager.yml
global:
  slack_api_url: 'https://hooks.slack.com/services/<SLACK_WEBHOOK_TOKEN>'

route:
  group_by: ['alertname', 'namespace']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 1h
  receiver: 'slack'

receivers:
  - name: 'slack'
    slack_configs:
      - channel: '#alerts'
        title: '{{ .GroupLabels.alertname }}'
        text: '{{ range .Alerts }}{{ .Annotations.description }}{{ end }}'
        send_resolved: true
```

> **주의:** Slack 채널명에 한글 등 non-ASCII 문자가 포함되면 Webhook 전송이 실패한다.
> 채널명은 영문 소문자와 하이픈만 사용한다.

---

### kube-state-metrics 레이블 충돌 문제

kube-state-metrics가 `monitoring` 네임스페이스에서 실행될 때
`namespace` 레이블이 `monitoring`으로 덮어써진다.

실제 파드가 속한 네임스페이스는 `exported_namespace` 레이블로 확인해야 한다.

```promql
# 잘못된 쿼리 — namespace가 monitoring으로 고정됨
kube_pod_status_ready{namespace="boutique"}

# 올바른 쿼리
kube_pod_status_ready{exported_namespace="boutique"}
```

알람 규칙과 Grafana 대시보드 쿼리 작성 시 반드시 `exported_namespace`를 사용한다.

---

## 리소스 설계 — PriorityClass

관측 스택의 Alloy는 PriorityClass 최하위(`boutique-observable`, value: 10)로 설정된다.

이는 의도적인 트레이드오프다. OOM 압박이 발생하면 앱 파드보다 관측 에이전트가 먼저 Evict된다.
관측 공백이 생기는 구간은 `kubectl logs --previous`로 엔지니어가 수동 분석한다.

```
Eviction 우선순위 (낮은 쪽이 먼저 제거)
  boutique-observable  (10)  ← Alloy, kube-state-metrics
  boutique-infrastructure (100) ← Argo CD
  boutique-standard    (500) ← shippingservice
  boutique-critical   (1000) ← frontend, cartservice, checkoutservice, paymentservice
```

이 설계의 전제는 **"소비자 구매 플로우가 관측보다 우선"** 이다.
관측이 잠깐 죽어도 서비스는 살아있어야 한다.

---

## NetworkPolicy 연동

`boutique` 네임스페이스의 모든 파드는 기본 차단 정책으로 보호된다.
Alloy가 메트릭을 수집하려면 `monitoring` 네임스페이스에서의 Ingress 트래픽을 명시적으로 허용해야 한다.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: monitoring-ingress-policy
  namespace: boutique
spec:
  podSelector: {}
  policyTypes: [Ingress]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: monitoring
```

이 정책이 없으면 Alloy의 scrape 요청이 NetworkPolicy에 의해 차단되어
앱 파드의 메트릭이 수집되지 않는다.

---

## 트러블슈팅 연결

관측성 스택 구축 과정에서 발생한 주요 장애는 트러블슈팅 아카이브에서 확인할 수 있다.

| 이슈 | 원인 요약 | 링크 |
|---|---|---|
| Alloy metrics 수집 거부 — TLS handshake 에러 | Ingress HTTPS 전환 후 Alloy scrape scheme을 http → https로 업데이트하지 않음 | [TS-05](Troubleshooting-Archive#ts-05) |

---

## 향후 계획

**LLM 기반 장애 분석기 (incident-analyzer)**

Alertmanager Webhook을 수신하여 해당 시간대의 Prometheus 메트릭과 Loki 로그를 자동 수집하고,
LLM API를 통해 장애 원인을 분석한 뒤 Slack으로 전달하는 파이프라인을 설계해두었다.

```
Alertmanager Webhook
  → 해당 시간대 메트릭/로그 수집 (PromQL + LogQL)
  → LLM API 호출 ("무슨 문제인지 분석해줘")
  → 분석 결과 Slack 전송
```

현재는 설계 단계이며 Phase 6 이후 구현 예정이다.

---

*마지막 업데이트: 2026-03*
