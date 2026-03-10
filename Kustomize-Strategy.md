# 매니페스트 관리 (Helm)

## 개요

본 문서는 애플리케이션 매니페스트 관리 방식과 Helm Chart 구조를 기록합니다. 초기 Kustomize 구조에서 Helm으로 전환한 배경, Chart 설계 원칙, values 계층 구조를 포함합니다.

---

## Kustomize → Helm 전환

### 전환 배경

초기에는 Google Online Boutique 공식 저장소의 Kustomize base를 그대로 사용하고, overlays/dev에서 이미지 태그만 갱신하는 방식으로 운영했습니다. 운영 과정에서 세 가지 한계가 명확해졌습니다.

| 한계 | 내용 |
|------|------|
| 조건부 리소스 불가 | 특정 서비스를 비활성화하려면 base 파일 자체를 삭제하거나 kustomization.yaml에서 제외해야 함. `enabled: false` 같은 플래그 방식이 불가능 |
| 환경별 분리 한계 | overlays 구조로는 값 하나를 오버라이드하기 위해 전체 리소스를 복사해야 하는 경우가 발생 |
| 반복 코드 | 10개 서비스에 대해 동일한 구조의 Deployment, Service, HPA를 개별 파일로 관리하면서 변경 시 다수 파일을 동시에 수정해야 함 |

Helm은 `range` 루프와 `values.yaml` 계층 구조로 세 가지 문제를 모두 해결합니다.

### 전환 전후 비교

| 항목 | Kustomize | Helm |
|------|-----------|------|
| 서비스 활성화 제어 | 파일 단위 포함/제외 | `enabled: true/false` 플래그 |
| 환경별 분리 | overlays 디렉터리 복사 | values-dev.yaml 오버라이드 |
| 공통 설정 관리 | 각 파일에 개별 작성 | helpers.tpl 공통 함수 |
| 이미지 태그 갱신 | kustomization.yaml `newTag` | values.yaml `image.tag` |
| 신규 서비스 추가 | 새 YAML 파일 + kustomization.yaml 수정 | values.yaml에 항목 추가만으로 완료 |

---

## Chart 구조
```
boutique-chart/
├── Chart.yaml
├── values.yaml              # 전체 기본값 (10개 서비스 정의)
├── values-dev.yaml          # dev 환경 오버라이드
├── values-prod.yaml         # prod 환경 오버라이드
├── argocd-application.yaml  # Argo CD Application 매니페스트
└── templates/
    ├── _helpers.tpl         # 공통 헬퍼 함수
    ├── deployment.yaml      # 전체 서비스 Deployment (range 루프)
    ├── service.yaml         # 전체 서비스 Service (range 루프)
    ├── serviceaccount.yaml  # 전체 서비스 SA (range 루프)
    ├── hpa.yaml             # HPA (enabled: true 서비스만)
    ├── ingress.yaml         # Ingress
    └── network-policy.yaml  # NetworkPolicy
```

### range 루프 기반 단일 템플릿

10개 서비스를 개별 파일로 관리하지 않고, 단일 템플릿에서 `range`로 순회하여 리소스를 생성합니다.
```yaml
# deployment.yaml
{{- range $svcName, $svc := .Values.services }}
{{- if $svc.enabled }}
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ $svcName }}
  namespace: {{ $.Values.global.namespace }}
...
{{- end }}
{{- end }}
```

`enabled: false`로 설정된 서비스는 루프에서 건너뛰므로 클러스터에 리소스가 생성되지 않습니다. 현재 adservice, emailservice, recommendationservice가 비활성화 상태입니다.

### helpers.tpl 공통 함수

보안 컨텍스트, 토폴로지 분산 제약, 프로브 설정 등 모든 서비스에 공통으로 적용되는 설정을 `_helpers.tpl`에 함수로 정의합니다. Deployment 템플릿은 이 함수를 호출하는 방식으로 일관성을 유지합니다.
```yaml
# deployment.yaml 내 사용 예시
{{- include "boutique.podSecurityContext" $ | nindent 6 }}
{{- include "boutique.containerSecurityContext" $ | nindent 10 }}
{{- include "boutique.topologySpreadConstraints" ... | nindent 6 }}
```

서비스별로 `securityContext`를 직접 정의한 경우(frontend)에는 공통 함수 대신 해당 값을 우선 적용합니다.

---

## values 계층 구조

### 2단계 오버라이드

Argo CD는 두 개의 values 파일을 순서대로 병합하여 적용합니다.
```yaml
# argocd-application.yaml
helm:
  valueFiles:
    - values.yaml       # 1. 전체 기본값
    - values-dev.yaml   # 2. 환경별 오버라이드 (우선 적용)
```

`values-dev.yaml`에는 변경이 필요한 값만 작성합니다. 나머지는 `values.yaml`의 기본값을 그대로 사용합니다.
```yaml
# values-dev.yaml
global:
  registry: "192.168.x.x:5050/root/app-repo"
  namespace: boutique

topologySpreadConstraints:
  enabled: true
  whenUnsatisfiable: ScheduleAnyway  # 노드 부족해도 배포 허용
```

### image.tag CI 자동 갱신

CI 파이프라인은 빌드 완료 후 `values.yaml`의 `image.tag`를 `CI_COMMIT_SHORT_SHA`로 갱신합니다.
```yaml
# values.yaml — CI 갱신 대상
services:
  frontend:
    image:
      name: frontend
      tag: 8f0fcd7a   ← CI가 자동 업데이트
```

`yq`를 사용하여 해당 서비스의 `tag` 필드만 정밀하게 수정합니다. 다른 서비스나 설정값에는 영향을 주지 않습니다.

---

## HPA 설계

### 활성화 기준

HPA는 트래픽과 직접적인 관계가 있는 서비스에만 활성화합니다.

| 서비스 | HPA | maxReplicas | 근거 |
|--------|-----|-------------|------|
| frontend | O | 5 | 모든 요청의 진입점 |
| cartservice | O | 5 | frontend + checkoutservice 모두 호출 |
| checkoutservice | O | 3 | 6개 서비스 직렬 호출, 병목 가능성 |
| currencyservice | O | 5 | frontend + checkoutservice 모두 호출 |
| paymentservice | O | 3 | checkout 트래픽에 비례 |
| productcatalogservice | O | 3 | frontend + checkout 모두 호출 |
| shippingservice | O | 3 | checkout 트래픽에 비례 |
| redis-cart | X | — | StatefulSet 성격, 스케일 아웃 부적합 |

### scaleDown 안정화

트래픽 급감 시 Pod이 즉시 줄어드는 것을 방지하기 위해 scaleDown 안정화 윈도우를 설정합니다.
```yaml
hpa:
  scaleDownStabilizationWindow: 60   # 전역 기본값 (초)

behavior:
  scaleDown:
    stabilizationWindowSeconds: 60
    policies:
      - type: Percent
        value: 100
        periodSeconds: 15
```

60초 동안 스케일 다운 권고를 누적하여 가장 보수적인 값을 적용합니다. 일시적 트래픽 감소로 인한 불필요한 축소를 방지합니다.

### maxReplicas와 노드 한계

Worker Node가 2대이고 `podAntiAffinity` 없이 `topologySpreadConstraints`를 사용하므로, 이론적으로는 Pod이 한 노드에 몰릴 수 있습니다. maxReplicas는 워커 노드 수와 서비스별 호출 빈도를 고려하여 보수적으로 설정했습니다.

---

## 서비스 활성화 구성

| 서비스 | 활성화 | 비활성화 이유 |
|--------|--------|-------------|
| frontend | O | — |
| cartservice | O | — |
| checkoutservice | O | — |
| currencyservice | O | — |
| paymentservice | O | — |
| productcatalogservice | O | — |
| shippingservice | O | — |
| redis-cart | O | — |
| adservice | X | 핵심 구매 플로우와 무관 |
| emailservice | X | checkout 비동기 호출, 실패해도 결제 완료 |
| recommendationservice | X | 없어도 구매 가능 |

비활성화된 서비스는 `values.yaml`에 정의는 유지하되 `enabled: false`로 설정합니다. 필요 시 값 하나만 변경하여 즉시 활성화할 수 있습니다.