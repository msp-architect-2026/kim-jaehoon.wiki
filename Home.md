# MSP Architect 2026: 데브옵스 실습 위키

![GitLab](https://img.shields.io/badge/GitLab_CI-330F63?style=for-the-badge&logo=gitlab&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)

> 🚀 **온프레미스 베어메탈 환경 기반의 깃옵스(GitOps) 플랫폼 구축 및 운영 프로젝트입니다.**

---

### 📋 프로젝트 요약

* 📅 **기간:** 2025.02.26 ~ 2025.03.12 (2주)
* 👤 **인원:** 1인 프로젝트
* 🎯 **목표:** 인프라 자동화, 보안 격리, 통합 관측성 체계 구축

---

### 🏗️ 핵심 설계 요약

#### 1. 인프라 아키텍처 및 네트워크
* 베어메탈 환경의 제약을 해결하기 위한 **MetalLB (L2 모드)** 도입
* **인그레스 엔지닉스(Ingress-Nginx)**를 활용한 통합 트래픽 진입점 구축

#### 2. 깃옵스 및 CI/CD 워크플로우
* **깃랩 CI(GitLab CI)**를 통한 컨테이너 이미지 빌드 자동화
* **아르고 CD(Argo CD)**와 **커스터마이즈(Kustomize)** 기반의 선언적 환경 관리

#### 3. 보안 강화 전략
* **네트워크 정책(Network Policy)**을 활용한 파드 간 보안 격리
* 전용 **서비스 어카운트(SA)** 및 RBAC 적용으로 최소 권한 원칙 준수

#### 4. 통합 모니터링 및 장애 알림
* **프로메테우스 및 그라파나** 기반의 실시간 지표 시각화
* **로키(Loki)**를 이용한 로그 중앙화 및 **슬랙(Slack)** 연동 장애 알림 체계 구축

---

> [!TIP]
> ### 💡 상세 기술 가이드 안내
> 아키텍처의 세부 설계 근거, 단계별 구현 절차, 트러블슈팅 기록 등 **구체적이고 전문적인 기술 문서**는 **우측 사이드바의 [기술 상세 분석]** 섹션에서 확인하실 수 있습니다.

---

### 🎬 주요 증빙 자료

* [✅ CI/CD 파이프라인 흐름 증빙](Pipeline-Flow-Evidence)
* [✅ 장애 탐지 및 실시간 알림 증빙](Alerting-Evidence)
* [✅ 아르고 CD 동기화 및 롤백 증빙](ArgoCD-Rollback-Evidence)
* [✅ 통합 모니터링(그라파나/로키) 증빙](Observability-Evidence)