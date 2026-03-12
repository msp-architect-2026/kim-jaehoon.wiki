# 트러블슈팅 인덱스

> 이 페이지는 프로젝트 전체에서 발생한 장애 기록의 목차입니다.  
> 단순 설정 실수가 아닌, **구조적 이해가 필요했던 이슈**만 선별하여 기록합니다.  
> 각 항목의 상세 내용은 [장애 복구 보고서](Troubleshooting-Archive)에서 확인할 수 있습니다.

---

## 이슈 목록

| ID | 제목 | 발생 Phase | 핵심 원인 |
|---|---|---|---|
| [TS-01](#ts-01) | MetalLB IP 고갈 — `frontend-external` VIP 선점 | Phase 3→4 | upstream 매니페스트의 LoadBalancer 타입을 검토 없이 사용 |
| [TS-02](#ts-02) | ImagePullBackOff — Kustomize `images[].name` 슬래시 오염 | Phase 4→5 | `UPSTREAM_REGISTRY` 변수로 인한 이미지 이름 불일치 |
| [TS-03](#ts-03) | MetalLB L2 VIP 외부 접속 불가 — Stale ARP Cache | Phase 4 운영 | 노드 장애 후 클라이언트 ARP 캐시 미갱신 |
| [TS-04](#ts-04) | Argo CD `copyutil` CrashLoopBackOff — 비멱등성 InitContainer | Phase 3 운영 | 노드 재시작 후 이미 존재하는 파일에 `cp` 실패 |
| [TS-05](#ts-05) | Alloy metrics 수집 거부 — HTTP→HTTPS TLS handshake 에러 | Phase 6 | Ingress TLS 전환 후 Alloy scrape scheme 미수정 |

---

## 이슈 요약

### TS-01
**MetalLB IP 고갈 — `frontend-external` VIP 선점**

upstream Google Online Boutique 매니페스트의 `frontend-external` 서비스가 `LoadBalancer` 타입으로 정의되어 있어,
MetalLB IP Pool을 Ingress-Nginx와 나눠 써야 하는 상황이 발생했다.
온프레미스 환경에서 upstream 오픈소스 매니페스트는 클라우드 환경을 전제로 작성되어 있음을 간과한 결과다.

→ [상세 보기](Troubleshooting-Archive#ts-01)

---

### TS-02
**ImagePullBackOff — Kustomize `images[].name` 슬래시 오염**

`UPSTREAM_REGISTRY` 변수가 빈 문자열이 아닐 때 `images[].name`에 슬래시가 추가되어
Kustomize가 base YAML의 이미지 이름과 다른 객체로 인식, 이미지 치환이 동작하지 않았다.
Kustomize `images[].name`은 base YAML의 이미지 이름과 문자 하나까지 정확히 일치해야 한다.

→ [상세 보기](Troubleshooting-Archive#ts-02)

---

### TS-03
**MetalLB L2 VIP 외부 접속 불가 — Stale ARP Cache**

워커 노드 장애로 MetalLB VIP 리더가 교체된 후, 외부 클라이언트가 이전 노드의 MAC 주소를
ARP 캐시에 유지하여 새 노드로 트래픽이 전달되지 않았다.
클러스터 내부에서는 정상이었으나 외부 브라우저에서만 접속 불가 증상이 나타났다.

→ [상세 보기](Troubleshooting-Archive#ts-03)

---

### TS-04
**Argo CD `copyutil` CrashLoopBackOff — 비멱등성 InitContainer**

노드 장애 후 동일 노드에서 파드가 재스케줄링될 때,
`copyutil` InitContainer의 `cp` 명령이 이미 존재하는 파일에 실패하며 CrashLoop가 발생했다.
Kubernetes InitContainer는 항상 "이미 수행된 상태"를 전제한 멱등성 설계가 필요하다.

→ [상세 보기](Troubleshooting-Archive#ts-04)

---

### TS-05
**Alloy metrics 수집 거부 — HTTP→HTTPS TLS handshake 에러**

Ingress에 HTTPS를 적용한 후 Alloy scrape 설정의 `scheme`이 여전히 `http`로 남아있어
TLS handshake 에러가 발생했다.
인프라 변경 시 연관 컴포넌트 전체를 함께 검토하지 않은 것이 원인이다.

→ [상세 보기](Troubleshooting-Archive#ts-05)

---

## 제외된 이슈

아래 이슈들은 단순 설정 실수로 구조적 학습 가치가 낮아 이 기록에서 제외했다.
회고의 Problem 항목에서 간략히 언급한다.

| 이슈 | 원인 |
|---|---|
| Docker 소켓 권한 에러 | docker 그룹 미가입 |
| 이미지 push denied | 레지스트리 경로 오타 |
| GitLab API 토큰 권한 부족 | Guest Role 설정 오류 |
| GitLab 502 Bad Gateway | 설치 스크립트 중복 실행 |
| HTTPS 클라이언트 → HTTP 레지스트리 에러 | insecure-registries 미설정 |

---

*마지막 업데이트: 2026-03*
