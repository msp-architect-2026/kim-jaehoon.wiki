# 🚀 Application Architecture

**목적:** Google Online Boutique 기반 마이크로서비스 애플리케이션의 구성, 서비스 간 통신, 배포 단위, 운영 관점의 설계 원칙을 정의합니다.

---

## 1. Summary

- **대상 애플리케이션:** Google Online Boutique (MSA 데모)
- **배포 환경:** On-Prem Kubernetes (kubeadm) + Argo CD (GitOps)
- **핵심 목표:**
  - 마이크로서비스 구조 이해
  - CI/CD + GitOps 기반 불변 배포
  - 운영 관측성(로그/메트릭) 확보
- **관련 문서:**
  - [Architecture Index](ArchitectureIndex)
  - [Infrastructure Architecture](Infrastructure-Architecture)
  - [Operations Runbook](OperationsRunbook)
  - [Troubleshooting Log](TroubleshootingLog)

---

## 2. Design Principles

### 2-1) Service Separation
- 기능 단위로 서비스 분리
- 서비스별 독립 배포 가능
- 장애 격리(Fault Isolation) 용이

### 2-2) Immutable Delivery
- 이미지 태그는 `latest` 대신 **commit SHA** 사용
- 배포 상태는 `gitops-repo`에서 선언적으로 관리
- 변경 이력 추적 및 롤백 가능

### 2-3) Operational Visibility
- 서비스 상태는 Kubernetes 리소스 상태로 확인
- 로그/메트릭을 통해 장애 원인 추적 가능하도록 설계
- Ingress/애플리케이션 계층에서 요청 흐름 추적 가능하도록 구성

---

## 3. Application Composition

### 3-1) 주요 구성 요소 (개념)
- **Frontend**
  - 사용자 요청 진입점 (웹 UI)
  - 내부 API/서비스 호출 집약
- **Backend Microservices**
  - 상품/장바구니/결제/배송/추천 등 도메인 기능 제공
  - 서비스 간 gRPC/HTTP 기반 통신
- **Supporting Components**
  - Redis 등 캐시/상태 저장소 (서비스별 사용)
  - Ingress를 통한 외부 요청 라우팅

> 실제 서비스 목록/역할은 팀 구현 범위에 맞춰 상세화합니다.

---

## 4. Service Boundaries

### 4-1) Frontend Service
**역할**
- 사용자 UI 렌더링
- 내부 서비스 호출 오케스트레이션
- 요청/응답 집계

**운영 관점 포인트**
- 외부 접근 가능(Ingress 대상)
- 오류 시 사용자 체감 영향이 가장 큼
- 배포 검증 우선순위 높음

---

### 4-2) Domain Services (예시 그룹)
**역할**
- 각 비즈니스 기능(상품, 장바구니, 주문/결제 등) 처리
- 독립 스케일링/배포 가능

**운영 관점 포인트**
- 개별 서비스 장애가 전체 흐름에 미치는 영향 확인 필요
- 서비스별 로그 확인 절차 표준화 필요
- 의존 서비스 연결 실패 시 CrashLoop/Timeout 패턴 발생 가능

---

### 4-3) Data / Cache Dependencies
**역할**
- 세션/캐시/상태 저장
- 서비스 응답 성능 보조

**운영 관점 포인트**
- 연결 실패 시 애플리케이션 오류로 전이될 수 있음
- readiness/liveness probe와 함께 상태 점검 필요

---

## 5. Communication Model

### 5-1) North-South Traffic (외부 ↔ 클러스터)
1. 사용자 요청
2. Ingress-NGINX 진입
3. Frontend Service 라우팅
4. Frontend Pod 처리 및 내부 서비스 호출
5. 응답 반환

### 5-2) East-West Traffic (서비스 간)
- Frontend ↔ Backend 서비스
- Backend ↔ Backend 서비스 (필요 시)
- Kubernetes Service DNS 기반 통신
- 프로토콜(gRPC/HTTP)은 구현에 맞게 문서화

### 5-3) Failure Scenarios
- 특정 서비스 응답 지연/실패
- 의존 서비스 미가동
- 잘못된 이미지 태그/환경변수로 인한 Pod 기동 실패
- 서비스는 정상이나 Ingress 규칙 오류로 외부 접근 실패

---

## 6. Deployment Model

### 6-1) Packaging & Image Strategy
- 서비스별 컨테이너 이미지 빌드
- GitLab Registry에 저장
- 태그 전략: `:<commit_sha>` (권장)

### 6-2) GitOps Delivery Path
1. `app-repo` 코드 변경
2. GitLab CI 이미지 빌드 및 Registry push
3. CI가 `gitops-repo` 매니페스트 태그 업데이트
4. Argo CD가 변경 감지 후 Sync
5. Kubernetes 롤링 업데이트 수행

### 6-3) Environment Strategy (현재 기준)
- `dev` 환경 우선 운영
- `kustomize overlays/dev`에서 이미지 태그/환경값 관리
- 추후 `staging`, `prod` overlay 확장 가능

---

## 7. Kubernetes Resource Model

### 7-1) 기본 리소스
- `Deployment`
- `Service`
- `ConfigMap` / `Secret`
- `Ingress`
- `HorizontalPodAutoscaler` (추후 확장)

### 7-2) Namespace Strategy
- 애플리케이션 네임스페이스 예: `boutique`
- 플랫폼 컴포넌트와 분리 운영
  - `argocd`
  - `ingress-nginx`
  - `monitoring` (선택)

### 7-3) Image Pull Strategy
- 사설 Registry 인증용 `imagePullSecret` 사용
- ServiceAccount에 `imagePullSecrets` 연결
- 노드 런타임의 Registry 신뢰 설정(TLS/insecure)과 함께 관리

---

## 8. Configuration & Secrets

### 8-1) Configuration
- 환경별 설정은 `gitops-repo` overlay에서 관리
- 서비스 공통 설정과 개별 설정 분리
- 민감하지 않은 값은 `ConfigMap`, 민감정보는 `Secret`

### 8-2) Secrets
- GitLab PAT / Deploy Token / Registry 토큰 등은 문서에 직접 기록 금지
- Kubernetes Secret로 배포 및 참조
- `.env`, kubeconfig, 토큰 파일은 Git 추적 제외

### 8-3) Drift Prevention
- 수동 kubectl 수정 최소화
- 변경은 가능하면 `gitops-repo`를 통해 반영
- Argo CD diff/sync 상태로 선언 상태 일치 여부 확인

---

## 9. Observability Considerations

### 9-1) Metrics
- 서비스 상태/리소스 사용량 모니터링
- Pod restart, CPU/Memory 사용량 추적
- Ingress 요청 지표(5xx 등) 기반 알람 연계

### 9-2) Logs
- 서비스별 로그 수집 (Loki/Promtail)
- 장애 시 `kubectl logs` + 중앙 로그 함께 활용
- 오류 패턴을 [Troubleshooting Log](TroubleshootingLog)에 기록

### 9-3) Alerts
- 최소 알람 기준(초기)
  - 5xx 증가
  - CrashLoopBackOff / 재시작 증가
  - Node/Pod 리소스 압박
- Alertmanager → Slack 연동 (Phase 6)

---

## 10. Validation Checklist

### 10-1) Functional Validation
- [ ] Frontend UI 접속 가능
- [ ] 핵심 사용자 플로우 정상 동작
- [ ] 서비스 간 통신 오류 없음

### 10-2) Deployment Validation
- [ ] CI 성공 후 Registry 이미지 push 확인
- [ ] `gitops-repo` 태그 업데이트 커밋 확인
- [ ] Argo CD Sync 반영 확인
- [ ] Pod 롤링 업데이트 완료 확인

### 10-3) Operational Validation
- [ ] `kubectl get pods` 정상
- [ ] 애플리케이션 로그 확인 가능
- [ ] 장애 발생 시 원인 추적 가능 (events/logs/argo)

---

## 11. Risks & Notes

### 11-1) Known Risks
- 서비스 간 의존성으로 인한 연쇄 장애 가능성
- Registry pull 문제(TLS/insecure) 시 전체 배포 실패 가능
- 설정/시크릿 누락 시 Pod 기동 실패 가능

### 11-2) Notes
- 이 문서는 “애플리케이션 설계 관점” 문서이며,
  네트워크/인프라 상세 설정은 별도 문서에서 관리
- 실제 구현 범위에 맞춰 서비스 목록/다이어그램 추가 예정

---

## 12. References
- [Infrastructure Architecture](Infrastructure-Architecture)
- [Operations Runbook](OperationsRunbook)
- [Troubleshooting Log](TroubleshootingLog)
- [API](API)
- [Data Architecture](Data-Architecture)
- [User Interface](User-Interface)

---

**Status:** Draft  
**Last Updated:** YYYY-MM-DD  
**Owner:** MSP Architect 2026