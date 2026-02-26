# 🚀 Phase 3: Traffic Control & GitOps Core

![Helm](https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX_Ingress-009639?style=for-the-badge&logo=nginx&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)
![Security](https://img.shields.io/badge/Security-000000?style=for-the-badge&logo=security&logoColor=white)

> [!NOTE]
> **목표 (Objective):** 온프레미스 환경의 네트워크 제약을 극복하기 위해 **L4(MetalLB) / L7(Ingress-NGINX)** 계층을 구성하고, **Argo CD**를 배포하여 선언적 GitOps 파이프라인의 기반을 완성합니다. 특히 자체 서명된 **HTTPS(TLS)** 인증서 신뢰 및 자격 증명 관리에 초점을 맞춥니다.

---

## 🗺️ Network & GitOps Flow

[![Traffic Flow](https://raw.githubusercontent.com/msp-architect-2026/kim-jaehoon/main/docs/images/app_flow.png)](https://raw.githubusercontent.com/msp-architect-2026/kim-jaehoon/main/docs/images/app_flow.png)
*(그림 1: MetalLB/Ingress를 통한 트래픽 인입 및 Argo CD 기반의 동기화 구조)*

---

## 1. Implementation Guide (Automation Scripts)
본 프로젝트는 인프라의 일관성을 유지하기 위해 Helm과 자체 제작한 부트스트랩 스크립트를 활용합니다.

### 🛠️ Step 3.1: External Traffic Entrypoint (L4/L7)
| 단계 | 작업 항목 | 핵심 엔지니어링 포인트 |
| :---: | :--- | :--- |
| **1** | **Helm 설치 및 환경 구성** | `get-helm-3` 스크립트를 활용한 패키지 매니저 구성 |
| **2** | **Ingress-NGINX 배포** | `LoadBalancer` 타입으로 배포하여 MetalLB로부터 VIP 할당 유도 |
| **3** | **Network Validation** | 외부 IP 할당 여부 및 포트(80/443) 개방 상태 점검 |

### 🐙 Step 3.2: Argo CD & Security Hardening
| 단계 | 작업 항목 | 핵심 엔지니어링 포인트 |
| :---: | :--- | :--- |
| **1** | **Argo CD Installation** | **Server-Side Apply (SSA)** 방식을 적용하여 매니페스트 충돌 방지 및 설치 안정성 확보 |
| **2** | **TLS Certificate Trust** | 자체 서명된 GitLab 인증서(CA)를 `argocd-tls-certs-cm`에 등록하여 HTTPS 통신 신뢰 구축 |
| **3** | **Access Control** | GitLab **Deploy Token**을 연동한 전용 `Repository Secret` 생성 (최소 권한 원칙 준수) |

### 🔒 Step 3.3: Image Registry Integration
| 단계 | 작업 항목 | 핵심 엔지니어링 포인트 |
| :---: | :--- | :--- |
| **1** | **Docker-Registry Secret** | GitLab Registry 접근을 위한 `gitlab-regcred` 자격 증명 생성 |
| **2** | **SA Patch (Default)** | **ServiceAccount**에 `imagePullSecrets`를 자동으로 패치하여 앱 배포 시 별도 설정 불필요화 |

---

## 2. Engineering Design Decisions

### 🤔 Q1. 왜 Argo CD 설치 시 SSA(Server-Side Apply) 방식을 사용했나요?
쿠버네티스 기본 `apply` 방식은 `last-applied-configuration` 어노테이션에 전체 매니페스트를 저장하기 때문에, Argo CD와 같이 리소스가 방대한 경우 길이 제한 초과 에러가 발생할 수 있습니다. 이를 방지하고 클러스터 측에서 필드 소유권을 직접 관리하도록 **SSA(--server-side)** 방식을 채택하여 선언적 배포의 안정성을 높였습니다.

### 🛡️ Q2. Private Registry 인증을 위해 ServiceAccount를 직접 패치한 이유는 무엇인가요?
모든 애플리케이션 매니페스트(`Deployment`)에 매번 `imagePullSecrets` 필드를 추가하는 것은 운영 오버헤드와 실수 가능성을 높입니다. `default` ServiceAccount에 레지스트리 자격 증명을 전역적으로 패치하여, 개발자가 별도의 설정 없이도 GitLab Registry의 이미지를 즉시 당겨올 수 있도록 **자동화된 개발 환경**을 설계했습니다.

### 🔐 Q3. 자체 서명된 인증서(Self-signed TLS) 환경에서 어떻게 Argo CD 통신을 성공시켰나요?
사설 CA 인증서를 사용하는 GitLab 저장소와 통신할 때 발생하는 `x509: certificate signed by unknown authority` 에러를 해결하기 위해, `argocd-tls-certs-cm` ConfigMap에 해당 CA 정보를 등록하고 **`argocd-repo-server`를 재시작**하여 신뢰 체인을 수동으로 구성했습니다.

---

## ✅ 3. Validation (검증 포인트)
- [ ] **LoadBalancer Status:** `ingress-nginx-controller` 서비스가 `EXTERNAL-IP`를 획득했는지 확인.
- [ ] **Argo CD Health:** 모든 Argo CD 파드가 `Running` 상태이며 UI에 정상 접속되는지 확인.
- [ ] **Secret Patch:** `default` SA 조회 시 `imagePullSecrets`에 `gitlab-regcred`가 등록되어 있는지 확인.

---

## 🔗 Related Documents
* ⏭️ **Next Phase:** [Phase 4 - GitOps Repo Strategy & Kustomize](Phase-4---GitOps-Repo-Strategy-&-Kustomize)
* 🏠 **Home:** [Build & Deploy 허브](Build-&-Deploy)