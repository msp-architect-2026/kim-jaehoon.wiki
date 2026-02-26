# 🌐 Ingress & Traffic Flow

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![MetalLB](https://img.shields.io/badge/MetalLB-02569B?style=for-the-badge&logo=kubernetes&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX_Ingress-009639?style=for-the-badge&logo=nginx&logoColor=white)

> [!IMPORTANT]
> 본 플랫폼은 클라우드 프로바이더의 로드밸런서가 없는 온프레미스(Bare-metal) 환경의 한계를 극복하기 위해 **MetalLB(L4)**와 **Ingress-NGINX(L7)**를 조합하여, 외부 트래픽을 안전하고 효율적으로 내부 서비스로 라우팅합니다.

---

## 1. End-to-End Traffic Routing Flow

외부 사용자의 HTTPS 요청이 내부 마이크로서비스로 전달되는 전체 라우팅 아키텍처입니다.

> [!TIP]
> **TLS Termination & gRPC Routing**
> Ingress 컨트롤러에서 외부 HTTPS 통신을 종료(Termination)하고 내부로 HTTP 통신을 전달하며, 백엔드 서비스 간에는 고속의 gRPC 프로토콜을 사용합니다.

[![Traffic Flow Diagram](https://raw.githubusercontent.com/msp-architect-2026/kim-jaehoon/main/docs/images/app_flow.png)](https://raw.githubusercontent.com/msp-architect-2026/kim-jaehoon/main/docs/images/app_flow.png)

> 그림 1: User ➔ MetalLB ➔ Ingress ➔ Frontend ➔ Backend 라우팅 흐름

---

## 2. Edge & Network Component 명세

트래픽이 통과하는 각 네트워크 컴포넌트의 역할과 계층(Layer) 정보입니다.

| 통과 순서 | 컴포넌트 | 네트워킹 계층 | 주요 역할 및 특징 |
| :---: | :--- | :---: | :--- |
| **1** | ![MetalLB](https://img.shields.io/badge/MetalLB-02569B?style=flat-square&logo=kubernetes&logoColor=white) | **L4** (TCP/UDP) | 온프레미스 환경에서 `LoadBalancer` 타입의 IP(VIP)를 할당하여 클러스터 외부 진입점 제공 |
| **2** | ![NGINX](https://img.shields.io/badge/NGINX-009639?style=flat-square&logo=nginx&logoColor=white) | **L7** (HTTP/S) | 도메인/경로 기반 라우팅 규칙 적용, TLS 인증서 처리, 외부 트래픽을 단일 진입점으로 통제 |
| **3** | **Frontend Service** | **L4** | Ingress를 통과한 트래픽을 `frontend` 파드들로 로드밸런싱 (`ClusterIP`) |
| **4** | **Backend Services** | **L7** (gRPC) | `frontend` 파드에서 분기되어 각 도메인별 마이크로서비스로 향하는 내부 통신 |

---

## 3. Traffic Lifecycle (Step-by-Step)

사용자 요청이 인입되어 응답을 반환하기까지의 상세 과정입니다.

1. **Client Request:** 사용자가 브라우저를 통해 애플리케이션 도메인(HTTPS)으로 접속을 요청합니다.
2. **L4 Load Balancing (MetalLB):** 지정된 외부 IP 대역(IP Address Pool)을 가진 MetalLB가 트래픽을 수신하여 클러스터 내부의 Ingress 컨트롤러로 포워딩합니다.
3. **L7 Routing & TLS Termination:** Ingress-NGINX 컨트롤러가 HTTPS 패킷을 복호화(TLS Termination)하고, 설정된 Ingress Rule에 따라 `frontend-svc`로 HTTP 트래픽을 라우팅합니다.
4. **Internal gRPC Communication:** 진입점인 `frontend` 파드는 사용자의 요청을 분석하고, 필요한 데이터(결제, 장바구니, 환율 등)를 가져오기 위해 내부 백엔드 서비스들을 **gRPC**로 호출합니다.
5. **Response:** 최종 조합된 데이터를 HTML/UI 형태로 렌더링하여 사용자에게 반환합니다.

---

## 4. Engineering Design Decisions

<details>
<summary><b>Q1. 클라우드(AWS/GCP) 환경과 비교했을 때 온프레미스에서 라우팅 설계의 가장 큰 차이점은 무엇인가요?</b></summary>

클라우드 환경에서는 클러스터 외부의 관리형 로드밸런서(NLB, ALB 등)가 `LoadBalancer` 타입의 서비스를 자동으로 프로비저닝해 주지만, 순수 온프레미스 환경(kubeadm)에서는 이를 지원하지 않습니다. 따라서 **MetalLB**를 클러스터 내부에 직접 배포하여 외부 IP(VIP)를 할당받을 수 있도록 설계한 것이 가장 큰 아키텍처적 차이입니다.

MetalLB는 L2 모드와 BGP 모드를 지원하는데, 본 환경은 학습/개발 목적의 일반 이더넷 네트워크이므로 별도의 BGP 라우터 없이도 동작하는 **L2 모드**를 선택했습니다. BGP 모드는 엔터프라이즈 네트워크 장비가 갖춰진 환경에서 더 적합합니다.
</details>

<details>
<summary><b>Q2. 모든 마이크로서비스에 LoadBalancer를 붙이지 않고 단일 Ingress를 둔 이유는 무엇인가요?</b></summary>

1. **보안성 확보:** 트래픽이 들어오는 '대문(Entry Point)'을 하나로 통합하여 악의적인 접근 경로를 최소화합니다.
2. **인프라 비용/IP 절약:** 서비스마다 외부 IP를 할당하는 낭비를 막고, 하나의 IP와 80/443 포트로 여러 도메인 및 경로(Path)를 처리할 수 있습니다.
3. **중앙 집중 관리:** TLS 인증서 관리, Rate Limiting 등의 L7 정책을 Ingress 레벨에서 한 번에 통제하기 위함입니다.
</details>

---

## 🔗 Related Documents

* [🗺️ Architecture Hub](Architecture)
* [📦 Application Architecture](Application-Architecture)
* [🔒 Security Notes](Security-Notes)
