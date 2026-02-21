# 🚀 Phase 0 - Environment Foundation

> **목적:** GitOps/쿠버네티스 구축 전에 필요한 **네트워크, IP 정책, 시간 동기화, 기본 운영 조건**을 정리하고 검증한 결과를 기록합니다.

---

## 1. Scope

Phase 0에서는 아래 항목을 다룹니다.

- Mini PC / 로컬 PC / VM 간 네트워크 통신 확인
- 고정 IP 또는 DHCP 예약 정책 정의
- `/etc/hosts` 또는 사설 DNS 사용 여부 결정
- 시간 동기화(NTP/chrony) 확인
- 기본 리소스/OS 준비 상태 점검

> 💡 **Note:** 이 페이지는 “실제 구축/검증 결과”를 기록하는 문서이며, 상세 아키텍처 설계는 `Infrastructure Architecture`에서 관리합니다.

---

## 2. Target Topology (Summary)

### Nodes (Example)
| Role | Hostname | IP (Example) | Notes |
|---|---|---|---|
| Platform | mini-pc | 192.168.x.10 | GitLab / Registry / Runner |
| Control Plane | k8s-master | 192.168.x.11 | kubeadm control plane |
| Worker | k8s-worker1 | 192.168.x.12 | worker node |
| Worker | k8s-worker2 | 192.168.x.13 | worker node |

> 💡 **Note:** 실제 IP는 환경에 맞게 운영하며, 문서에는 내부망 상세정보를 과도하게 노출하지 않습니다.

---

## 3. Prerequisites

- [x] Mini PC 준비 완료
- [x] 로컬 PC 준비 완료
- [x] VM 3대 생성 완료
- [x] Ubuntu LTS 설치 (VM)
- [x] 동일 네트워크 대역 연결
- [x] 관리자 권한(`sudo`) 사용 가능

---

## 4. Configuration Decisions

### 4.1 IP Addressing Strategy
- **정책:** 고정 IP 또는 DHCP 예약 사용
- **이유:** kubeadm 클러스터 및 GitLab/Registry 접근 주소 안정성 확보

### 4.2 Name Resolution
- **정책:** 초기 단계에서는 `/etc/hosts` 기반 사용 (사설 DNS는 선택)
- **예시 이름:** `gitlab.local`, `registry.local`
- **비고:** 환경 변경이 잦으면 hosts 대신 DNS 또는 고정 도메인 전략 검토

### 4.3 Time Synchronization
- **정책:** NTP/chrony 사용
- **이유:** TLS, 로그 타임스탬프, 토큰 만료 검증 문제 방지

---

## 5. Validation Checklist

### 5.1 Network Reachability
- [x] Mini PC ↔ 로컬 PC ping 가능
- [x] Mini PC ↔ VM 3대 ping 가능
- [x] VM 간 상호 ping 가능

### 5.2 Hostname / IP Consistency
- [x] 각 노드 hostname 설정
- [x] IP 정책(고정/DHCP 예약) 확인
- [x] 필요 시 `/etc/hosts` 반영

### 5.3 Time Sync
- [x] NTP/chrony 동작 확인
- [x] 노드 간 시간 오차 허용 범위 내 확인

---

## 6. Execution Notes (Commands Used)

> 아래는 Phase 0에서 실제로 사용한 대표 명령/점검 항목 예시입니다.  
> 환경마다 값(IP/인터페이스명)은 다를 수 있으므로 실제 값은 로컬 기준으로 관리합니다.

### 6.1 네트워크 확인
```bash
ping -c 3 <mini-pc-ip>
ping -c 3 <k8s-master-ip>
ping -c 3 <k8s-worker1-ip>
ping -c 3 <k8s-worker2-ip>
```

### 6.2 IP / 인터페이스 확인
```bash
ip a
ip route
hostnamectl
```

### 6.3 /etc/hosts 확인/수정 (선택)
```bash
cat /etc/hosts
sudo vi /etc/hosts
```
**예시:**
```text
192.168.x.10  gitlab.local registry.local
192.168.x.11  k8s-master
192.168.x.12  k8s-worker1
192.168.x.13  k8s-worker2
```

### 6.4 시간 동기화 확인
(환경에 따라 `timedatectl`, `chronyc`, `ntpq` 중 사용)
```bash
timedatectl
chronyc sources
chronyc tracking
```

---

## 7. Validation Evidence
실제 결과는 스크린샷 또는 터미널 출력 캡처로 교체/추가합니다.

### Evidence Items
- [ ] 노드 간 ping 성공 캡처
- [ ] `ip a` / `hostnamectl` 결과 캡처 (대표 노드)
- [ ] `timedatectl` 또는 `chronyc tracking` 결과 캡처
- [ ] `/etc/hosts` 설정 캡처 (민감정보 마스킹)

---

## 8. Risks / Gotchas

### 8.1 DHCP IP 변경
* **증상:** 노드 주소가 바뀌어 kubeadm join / GitLab 접근 주소 불일치
* **대응:** DHCP 예약 또는 고정 IP 사용

### 8.2 시간 불일치
* **증상:** TLS/토큰/로그 시간 불일치 문제
* **대응:** chrony/NTP 활성화, 노드 시간 동기화 점검

### 8.3 hosts 파일 누락/불일치
* **증상:** `gitlab.local` / `registry.local` 이름 해석 실패
* **대응:** `/etc/hosts` 반영 또는 DNS 서버 사용

---

## 9. Exit Criteria (Phase Completion)
**Phase 0 완료 기준:**

- [x] 모든 대상 노드가 동일 네트워크에서 통신 가능
- [x] IP 정책(고정/DHCP 예약) 확정
- [x] 이름 해석 전략(`/etc/hosts` 또는 DNS) 확정
- [x] 시간 동기화 점검 완료
- [x] Phase 1 진행 가능한 기본 환경 확보

---

## 10. Handover to Next Phase
**다음 단계:** [Phase 1 - GitLab / Registry / Runner](Phase-1-Platform)

Phase 1에서는 아래를 진행합니다:
1. Mini PC에 GitLab 설치
2. Container Registry 활성화 및 push/pull 검증
3. GitLab Runner 등록 및 파이프라인 실행 확인

---

## 11. Related Documents
* [Build & Deploy Index](Build-Deploy-Index)
* [Infrastructure Architecture](Infrastructure-Architecture)
* [Troubleshooting Log](Troubleshooting-Log)

> **Status:** Verified  
> **Last Updated:** 2026-02-21  
> **Owner:** MSP Architect 2026