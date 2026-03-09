# 성능 테스트

## 개요

이 테스트는 단순한 부하 측정이 아니라, 이커머스 플랫폼에서 실제로 발생하는 트래픽 패턴(세일 이벤트로 인한 급격한 폭증)을 재현하고, HPA와 Ingress-NGINX가 그 상황에서 어떻게 반응하는지를 관찰하기 위해 설계됐다.

| 항목 | 값 |
|---|---|
| 도구 | k6 |
| 대상 | `https://boutique.com` (MetalLB VIP 경유) |
| 실행 위치 | 관리 서버 (Rocky Linux 9) |
| 인증서 | 자체 서명 인증서 (`insecureSkipTLSVerify: true`) |
| 총 테스트 시간 | 약 4분 (1m + 30s + 2m + 30s) |

---

## 부하 시나리오 설계

### 단계별 구성

```
VUs
150 |          ┌──────────────────────┐
    |         /                        \
 10 |────────/                          \────────
    |
    |←  1m →|← 30s →|←     2m      →|← 30s →|
       정상    폭증       피크 유지       안정화
```

```javascript
stages: [
  { duration: '1m',  target: 10  },  // 평상시 트래픽
  { duration: '30s', target: 150 },  // 세일 시작 - 급격한 폭증
  { duration: '2m',  target: 150 },  // 피크 유지 (HPA 스케일아웃 관찰)
  { duration: '30s', target: 10  },  // 안정화 (스케일다운 관찰)
]
```

각 단계를 이렇게 설계한 이유는 다음과 같다.

**1단계 (1m, 10 VUs)** — 파드가 완전히 준비된 상태에서의 기준값(baseline)을 측정한다. 이 구간의 지연시간과 에러율이 이후 피크 구간과 비교 기준이 된다.

**2단계 (30s, 150 VUs)** — 10 VU에서 150 VU로 30초 만에 올린다. 15배 폭증이다. 세일 오픈처럼 갑작스러운 유입을 재현한다. HPA는 CPU 메트릭을 수집하고 스케일 결정을 내리기까지 최소 15~30초가 걸리므로, 이 구간에서는 기존 파드가 그대로 트래픽을 받는다.

**3단계 (2m, 150 VUs)** — HPA 스케일아웃이 실제로 일어나는 구간이다. `scaleDownStabilizationWindow: 60s` 설정과 맞물려, 파드가 추가된 이후 응답 지연이 줄어드는 추이를 Grafana에서 관찰한다.

**4단계 (30s, 10 VUs)** — 피크가 끝난 뒤 HPA가 스케일다운하기까지의 시간을 관찰한다. `stabilizationWindowSeconds: 60`으로 설정되어 있으므로 즉시 축소되지 않고 최소 60초는 유지된다.

---

## 임계값 (Thresholds)

```javascript
thresholds: {
  http_req_duration: ['p(95)<3000'],  // 95%가 3초 이내 응답
  http_req_failed:   ['rate<0.05'],   // 에러율 5% 미만
}
```

**`p(95) < 3000ms`로 설정한 이유**

평균(mean) 대신 p95를 기준으로 삼은 것은 느린 소수의 요청이 평균에 묻히는 것을 방지하기 위해서다. 결제(checkout) 경로는 checkoutservice가 cartservice, currencyservice, paymentservice, shippingservice, productcatalogservice를 직렬로 호출하는 구조다. 서비스가 6개 직렬로 엮이면 각 서비스가 300ms씩만 걸려도 누적 1.8초다. 3000ms는 이 구조적 오버헤드를 감안한 현실적인 기준이다.

**`rate < 0.05`로 설정한 이유**

에러율 0%를 목표로 설정하면 일시적인 503이나 네트워크 순단에도 테스트 전체가 실패 처리된다. 5%는 "서비스가 동작 중이며 대부분의 사용자가 정상적으로 이용 가능한 상태"를 판정하는 실용적인 기준이다.

---

## 사용자 행동 시나리오

실제 이커머스 전환 깔때기(funnel)를 반영한 세 가지 행동 유형을 정의하고 확률 분포로 실행한다.

```
전체 VU
  ├── 70% → browseOnly   (구경꾼)
  ├── 20% → addToCart    (구매 고려)
  └── 10% → checkout     (실구매자)
```

```javascript
export default function () {
  const rand = Math.random() * 100;
  if (rand < 70)       browseOnly();
  else if (rand < 90)  addToCart();
  else                 checkout();
}
```

### 각 시나리오의 서비스 호출 연쇄

<details>
<summary>browseOnly — 홈페이지 + 상품 조회 (70%)</summary>

```
GET /
  └── frontend
        └── productcatalogservice (상품 목록)
              └── currencyservice (가격 환산)

GET /product/{id}
  └── frontend
        ├── productcatalogservice (상품 상세)
        └── currencyservice
```

관여 서비스: `frontend`, `productcatalogservice`, `currencyservice`

전체 VU의 70%가 이 경로를 반복한다. 피크 시 105 VU가 frontend와 productcatalogservice에 집중되므로 이 두 서비스의 HPA 반응이 가장 먼저 나타난다.

</details>

<details>
<summary>addToCart — 장바구니 추가 (20%)</summary>

```
browseOnly() 수행 후 →

POST /cart
  └── frontend
        └── cartservice
              └── redis-cart (세션 저장)

GET /cart
  └── frontend
        └── cartservice
              └── redis-cart (세션 조회)
```

관여 서비스: `frontend`, `productcatalogservice`, `currencyservice`, `cartservice`, `redis-cart`

cartservice의 HPA가 이 구간에서 스케일아웃될 가능성이 높다. redis-cart는 HPA가 비활성화되어 있으므로 단일 파드가 모든 세션 요청을 처리한다.

</details>

<details>
<summary>checkout — 결제 완료 (10%)</summary>

```
addToCart() 수행 후 →

POST /setCurrency
  └── frontend → currencyservice

POST /checkout
  └── frontend
        └── checkoutservice (6개 서비스 직렬 호출)
              ├── cartservice       (장바구니 조회)
              ├── productcatalogservice (상품 정보)
              ├── currencyservice   (가격 환산)
              ├── shippingservice   (배송비 계산)
              ├── paymentservice    (결제 처리)
              └── emailservice      (주문 확인 메일, 비활성화)
```

관여 서비스: 위 모든 서비스

checkout 경로는 가장 많은 서비스를 직렬로 거친다. 피크 시 이 경로의 응답 지연이 가장 먼저 3000ms 임계값에 근접할 것으로 예측된다. emailservice는 `values.yaml`에서 `enabled: false`로 비활성화되어 있어 checkout 실패 여부에 영향을 주지 않는다(비동기 호출).

</details>

---

## HPA 스케일 예측

피크 구간(150 VU)에서 서비스별로 예상되는 HPA 동작이다.

| 서비스 | HPA | minReplicas | maxReplicas | 스케일 트리거 예측 |
|---|---|---|---|---|
| frontend | 활성 | 1 | 5 | 전체 트래픽 진입점, 가장 먼저 스케일 |
| productcatalogservice | 활성 | 1 | 3 | 100% 요청이 거침, 조기 스케일 가능 |
| cartservice | 활성 | 1 | 5 | 30% 요청, 중간 부하 |
| checkoutservice | 활성 | 1 | 3 | 10% 요청, 직렬 호출로 CPU 집중 |
| currencyservice | 활성 | 1 | 5 | browseOnly에도 관여, 부하 분산 필요 |
| paymentservice | 활성 | 1 | 3 | 10% 요청 |
| shippingservice | 활성 | 1 | 3 | 10% 요청 |
| redis-cart | 비활성 | 1 | - | 단일 파드, 병목 가능성 |

모든 HPA의 CPU 임계값은 `defaultCpuUtilization: 50`이다. 스케일다운 안정화 윈도우는 60초로 설정되어 있어 피크가 끝나도 즉시 축소되지 않는다.

---

## 실행 방법

### 사전 준비

```bash
# 1. hosts 등록 확인
grep boutique /etc/hosts
# 없으면:
echo "192.168.x.x boutique.com" | sudo tee -a /etc/hosts

# 2. k6 설치 (Rocky Linux 9)
sudo dnf install -y https://dl.k6.io/rpm/repo.rpm
sudo dnf install -y k6
```

### 테스트 실행

```bash
k6 run load-test.js
```

### Grafana 동시 모니터링 항목

테스트 실행 중 Grafana에서 아래 항목을 함께 관찰한다.

| 패널 | 확인 포인트 |
|---|---|
| Pod CPU Usage | HPA 스케일아웃 트리거 시점 |
| Pod Replica Count | 스케일아웃/다운 타이밍 |
| HTTP Request Duration (p95) | 임계값 3000ms 근접 여부 |
| HTTP Error Rate | 에러 집중 구간 |
| Ingress Request Rate | 초당 요청 수 변화 |
