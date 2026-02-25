# 🔒 Security Notes & Policies

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![GitLab](https://img.shields.io/badge/GitLab-330F63?style=for-the-badge&logo=gitlab&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)
![Security](https://img.shields.io/badge/Security-000000?style=for-the-badge&logo=security&logoColor=white)

> [!IMPORTANT]
> 본 플랫폼의 보안 아키텍처는 **Zero Trust** 관점과 **Security by Design** 원칙을 기반으로 합니다. GitOps 파이프라인의 특성을 고려하여 자격 증명 관리, 네트워크 격리, 그리고 최소 권한의 원칙(Least Privilege)을 시스템 전반에 적용하는 것을 목표로 설계되었습니다.

---

## 1. Security Architecture Summary
플랫폼 전 계층에 걸친 4대 핵심 보안 도메인과 정책 명세입니다.

| 보안 도메인 | 핵심 기술 및 정책 | 적용 목적 및 기대 효과 |
| :--- | :--- | :--- |
| **🔑 Secret Management** | `Sealed Secrets` / `External Secrets` | Git 레포지토리에 평문 자격 증명(DB 패스워드 등) 노출 방지 |
| **🛡️ Network Security** | `Network Policy` (Default Deny) | 인가되지 않은 파드 간의 횡적 이동(Lateral Movement) 차단 |
| **🔐 Access Control** | `Kubernetes RBAC` | 개발자(CI)와 운영자(CD)의 권한 분리 및 서비스 어카운트 권한 최소화 |
| **🌐 Traffic Edge** | `TLS/SSL` (Cert-manager) | Ingress 단에서 모든 외부 인입 트래픽 암호화 (TLS Termination) |

---

## 2. GitOps Secret Management Strategy
GitOps 환경에서 코드로 인프라를 관리할 때 발생하는 가장 큰 취약점(Secret 노출)을 해결하기 위한 설계입니다.

### 🚫 Anti-Pattern (현재의 한계)
* 쿠버네티스의 기본 `Secret` 리소스는 단순 Base64 인코딩만 수행하므로, 이를 Git에 올리면 누구나 디코딩하여 평문을 탈취할 수 있습니다.

### ✅ Target Architecture (Sealed Secrets 도입)
1. **비대칭 암호화:** 로컬 환경에서 `kubeseal` CLI를 사용해 원본 Secret을 퍼블릭 키로 암호화하여 `SealedSecret` 리소스로 변환합니다.
2. **안전한 Git 저장:** 암호화된 `SealedSecret` 매니페스트를 Config Repo에 안전하게 커밋하고 푸시합니다.
3. **클러스터 내 복호화:** Argo CD가 이를 클러스터에 배포하면, 컨트롤 플레인에 상주하는 `Sealed Secrets Controller`가 프라이빗 키를 이용해 원래의 `Secret`으로 복호화한 뒤 파드에 주입합니다.

---

## 3. Network Isolation (Microservices Security)
11개의 마이크로서비스가 동작하는 네임스페이스 내부의 네트워크 트래픽 통제 정책입니다.

* **Default Deny All:** 네임스페이스 내의 모든 파드 간 통신을 기본적으로 차단(Deny)하는 네트워크 정책을 베이스라인으로 적용합니다.
* **Allow-list 기반 허용:** `frontend` 파드에서 `cart`, `checkout` 파드로 향하는 통신 등, 명시적으로 인가된 gRPC/HTTP 트래픽 경로만 포트 단위로 개방하여 공격 표면(Attack Surface)을 최소화합니다.

---

## 4. Engineering Design Decisions

<details>
<summary><b>Q1. CI/CD 파이프라인에서 GitLab CI와 Argo CD의 권한은 어떻게 분리되나요?</b></summary>

최소 권한의 원칙(Least Privilege)을 엄격히 적용합니다. 
* **GitLab CI (Push):** 쿠버네티스 클러스터에 대한 어떠한 접근 권한(`kubeconfig`)도 가지지 않으며, 오직 이미지 빌드와 Container Registry 푸시 권한만 가집니다.
* **Argo CD (Pull):** 클러스터 내부에 위치하며, 외부 저장소(GitLab Config Repo)에 대해 '읽기(Read-Only)' 권한만 가집니다. 이를 통해 CI 서버가 해킹당하더라도 클러스터 제어권이 탈취되는 것을 방지합니다.
</details>

<details>
<summary><b>Q2. Ingress에서 TLS Termination을 수행하는 이유는 무엇인가요?</b></summary>

외부 사용자와 클러스터 Edge 간의 퍼블릭 구간 통신은 강력하게 암호화(HTTPS)하여 패킷 스니핑을 방지하고, 클러스터 내부의 백엔드 파드 간 통신은 복호화 오버헤드 없이 고속의 gRPC/HTTP를 사용하도록 구성하여 **보안과 성능의 트레이드오프를 최적화**하기 위함입니다.
</details>

---

## 🔗 Related Documents
* [🗺️ Architecture Hub](Architecture)
* [🔄 GitOps Repository Strategy](GitOps-Repository-Strategy)
* [🌐 Ingress & Traffic Flow](Ingress-Traffic-Flow)