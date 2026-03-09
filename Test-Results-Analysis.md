# 결과 및 분석

## 테스트 환경 요약

| 항목 | 값 |
|---|---|
| 클러스터 구성 | Control Plane 1 + Worker 2 |
| 활성 서비스 수 | 8개 (adservice, emailservice, recommendationservice 비활성) |
| 초기 파드 수 | 서비스별 1개 |
| 총 테스트 시간 | 4분 30초 |

---

## k6 최종 결과 요약

```
checks_total.......: 7713   28.566446/s
checks_succeeded...: 94.76% 7309 out of 7713
checks_failed......: 5.23%  404 out of 7713

http_req_duration..: avg=1.57s  min=22.68µs  med=297.45ms  max=1m0s
                     p(90)=2.14s  p(95)=3.02s
http_req_failed....: 4.53%  411 out of 9061
http_reqs..........: 9061   33.559/s
iterations.........: 2862   10.599918/s
vus_max............: 150
```

| 지표 | 결과 | 임계값 | 판정 |
|---|---|---|---|
| `http_req_duration p(95)` | 3.02s | < 3000ms | **FAIL** (20ms 초과) |
| `http_req_failed rate` | 4.53% | < 5% | **PASS** |
| 총 요청 수 | 9,061건 | - | - |
| 평균 응답 시간 | 1.57s | - | - |
| 중앙값 응답 시간 | 297ms | - | - |

p(95) 임계값을 **20ms 차이**로 아슬아슬하게 통과하지 못했다. 중앙값이 297ms로 대부분의 요청은 빠르게 처리됐으나, 결제 경로의 타임아웃이 분포의 상위 꼬리를 끌어올렸다.

---

## 시나리오별 성공률

| 시나리오 | 성공 | 실패 | 성공률 |
|---|---|---|---|
| [홈] GET / | 2,848 | 69 | 97.6% |
| [상품조회] GET /product/{id} | 2,833 | 47 | 98.4% |
| [장바구니추가] POST /cart | 814 | 15 | 98.2% |
| [장바구니조회] GET /cart | 814 | 10 | 98.8% |
| [결제] POST /checkout | 0 | 263 | **0%** |

결제를 제외한 모든 경로는 97~98% 이상의 높은 성공률을 기록했다. 결제 실패 0%는 단순한 응답 지연이 아니라 구조적 원인이다.

---

## HPA 스케일 이벤트

### 스케일아웃 순서 및 최대 파드 수

`kubectl get hpa -n boutique -w` 로그를 기준으로 재구성했다.

| 서비스 | 첫 스케일아웃 CPU | 최대 CPU | 최대 파드 수 | 비고 |
|---|---|---|---|---|
| currencyservice | 55% → 135% | 425% | 5 (상한 도달) | 가장 먼저 반응, 피크 내내 상한 유지 |
| frontend | 44% → 94% | 302% | 5 (상한 도달) | 두 번째 반응 |
| productcatalogservice | 25% → 115% | 390% | 3 (상한 도달) | 상한 도달 후 CPU 345%까지 지속 |
| cartservice | 24% → 106% | 242% | 5 (상한 도달) | 스케일 후에도 CPU 200%대 유지 |
| shippingservice | 60% → 90% | 115% | 3 (상한 도달) | 비교적 늦게 트리거 |
| checkoutservice | 35% | 35% | 1 (미트리거) | 50% 미도달, 스케일 없음 |
| paymentservice | 10% | 10% | 1 (미트리거) | 결제 자체가 실패해 부하 미도달 |

currencyservice, frontend, productcatalogservice, cartservice 4개 서비스가 모두 HPA 상한에 도달했다. 상한에 도달한 이후에도 CPU가 계속 올라간 것은 파드를 더 늘리고 싶어도 늘릴 수 없는 상태였음을 의미한다.

### 스케일다운

피크 종료 후 약 60초 경과 시점에 일괄 스케일다운이 발생했다. `scaleDownStabilizationWindow: 60s` 설정대로 동작했다.

---

## Worker2 응답 불능 분석

테스트 중 worker2 노드가 응답 불능 상태가 됐다. Grafana Node Exporter 대시보드에서 15:20 이후 worker2의 모든 지표가 N/A로 전환됐고, `kubectl top nodes` 결과에서도 `<unknown>` 상태가 확인됐다.

```
NAME          CPU(cores)   CPU%        MEMORY(bytes)   MEMORY%
k8s-master    226m         5%          2833Mi          74%
k8s-worker1   111m         5%          1584Mi          36%
k8s-worker2   <unknown>    <unknown>   <unknown>       <unknown>
```

### 원인 추적

파드 스케일아웃 로그를 보면 worker2에 신규 파드가 집중 배정됐다.

```
# worker2에 배정된 스케일아웃 파드 (kubectl get pods -o wide 기준)
currencyservice-594cd59c9d-brlpp   k8s-worker2
currencyservice-594cd59c9d-s2szz   k8s-worker2
currencyservice-594cd59c9d-sm75z   k8s-worker2
frontend-7c545766dd-cqqg9          k8s-worker2
frontend-7c545766dd-vj74f          k8s-worker2
frontend-7c545766dd-wfhkd          k8s-worker2
productcatalogservice-76c8cc7-q5tq7  k8s-worker2
productcatalogservice-76c8cc7-r9h5h  k8s-worker2
```

worker2 Grafana CPU 그래프를 보면 15:20~15:22 사이에 CPU가 100%까지 치솟은 직후 지표 수집이 끊겼다. CPU 포화 상태에서 kubelet이 응답을 처리할 수 없게 된 것이다.

### 연쇄 장애 구조

```
스케일아웃 파드 → worker2 집중 배정
    │
    ▼
worker2 CPU 100% 포화
    │
    ▼
kubelet 응답 불능 (Node NotReady)
    │
    ├── worker2 위 파드 전체 응답 불능
    │       │
    │       ├── currencyservice 파드 3개 손실
    │       ├── frontend 파드 3개 손실
    │       └── productcatalogservice 파드 2개 손실
    │
    └── checkout 경로 직렬 호출 중 응답 대기 → 60초 타임아웃
            │
            ▼
        [결제] status 200 → 0%  (263건 전량 실패)
```

결제 성공률 0%의 직접 원인은 checkoutservice 자체의 문제가 아니다. checkoutservice가 호출하는 하위 서비스들(currencyservice, productcatalogservice 등)이 worker2 응답 불능으로 인해 접근 불가 상태가 됐고, 60초 타임아웃까지 대기한 요청들이 전량 실패한 것이다. k6 로그에서 `max=1m0s`가 기록된 것이 이를 뒷받침한다.

### worker2와 worker1 부하 비교 (Grafana)

| 항목 | worker1 | worker2 |
|---|---|---|
| CPU 피크 | ~70% (정상 범위) | ~100% (포화 후 응답 불능) |
| 메모리 | 안정적 | 스케일아웃 중 급증 후 지표 소실 |
| 피크 후 복구 | 정상 복구 | 지표 N/A 유지 |

worker1은 동일한 피크 구간에서 CPU 70%대를 기록하고 이후 정상 복구됐다. 동일 하드웨어임에도 결과가 달랐던 것은 스케일아웃 파드 배정이 worker2에 편중됐기 때문이다.

---

## 임계값 통과 여부 및 판정

| 임계값 | 기준 | 결과 | 판정 |
|---|---|---|---|
| `http_req_duration p(95)` | 3,000ms 미만 | 3,020ms | **FAIL** |
| `http_req_failed rate` | 5% 미만 | 4.53% | **PASS** |

---

## 종합 평가

### 확인된 부분

HPA는 설계대로 동작했다. currencyservice, frontend, productcatalogservice, cartservice, shippingservice 5개 서비스가 CPU 임계값 초과를 감지하고 자동으로 스케일아웃했다. 스케일다운도 `stabilizationWindowSeconds: 60s` 설정에 맞춰 피크 종료 60초 후 일괄 처리됐다. 결제를 제외한 경로의 성공률이 97~98%를 유지한 것은 HPA가 부하를 어느 정도 분산시켰다는 의미다.

### 실패 원인

워커 노드가 2대뿐인 온프레미스 환경에서 HPA 스케일아웃이 트리거되면 신규 파드가 특정 노드에 편중될 수 있다. 이번 테스트에서는 worker2에 스케일아웃 파드 8개가 집중 배정되면서 노드 자체가 CPU 포화 상태에 빠졌다. 이것이 p(95) 임계값 초과와 결제 0% 실패의 근본 원인이다. HPA 자체의 문제가 아니라 파드 분산 배치 설계의 문제다.

### 개선 방향

`values.yaml`의 `topologySpreadConstraints` 설정이 이미 적용되어 있으나 `whenUnsatisfiable: ScheduleAnyway`로 되어 있어 노드 자원이 부족해도 스케줄링을 강행한다. 파드 분산을 강제하려면 `DoNotSchedule`로 변경해야 하지만, 워커 2대 환경에서는 스케줄링 자체가 실패할 수 있다는 트레이드오프가 있다. 근본적인 해결은 워커 노드 증설이다.
