# Architecture

온프레미스 GitOps 플랫폼의 전체 아키텍처와 설계 의도를 설명하는 페이지입니다.  
이 페이지는 통합 아키텍처 관점의 개요 페이지이며, 상세 내용은 하위 문서에서 다룹니다.

---

## System Architecture Overview

![Integrated Architecture](./docs/images/integrated-architecture.png)

> 위 이미지는 플랫폼 노드(Mini PC), Kubernetes 클러스터, GitOps 배포 흐름, 관측성 스택의 전체 연결 구조를 보여줍니다.

---

## Why This Design

이 구조는 **플랫폼 운영**, **애플리케이션 배포**, **운영 관측성**을 분리하면서도,  
GitOps 기반으로 하나의 운영 흐름으로 연결하기 위해 설계했습니다.

- **Platform / Cluster 역할 분리**  
  GitLab, Registry, Runner는 Mini PC(플랫폼 노드)에 배치하고, 애플리케이션/운영 워크로드는 Kubernetes 클러스터에서 운영하여 책임 범위를 분리했습니다.

- **Control Plane 안정성 우선**  
  kubeadm 클러스터에서 Control Plane과 Worker 역할을 분리해, 운영 워크로드가 클러스터 제어 영역에 영향을 주지 않도록 했습니다.

- **GitOps 중심 배포 흐름**  
  GitLab CI는 빌드/푸시를 담당하고, Argo CD는 선언 상태(Sync)를 기준으로 배포를 수행하도록 분리해 재현성과 롤백 가능성을 확보했습니다.

- **Observability 통합 운영**  
  Prometheus / Grafana / Loki / Alertmanager를 연계해 메트릭, 로그, 알림을 통합 관점으로 확인할 수 있게 설계했습니다.

---

## Architecture Docs

아래 문서에서 분야별 아키텍처를 상세히 설명합니다.

- [Infrastructure Architecture](Infrastructure-Architecture)
- [Application Architecture](Application-Architecture)
- [GitOps Repository Strategy](GitOps-Repository-Strategy)
- [Ingress & Traffic Flow](Ingress-Traffic-Flow)
- [Security Notes](Security-Notes)

---

## Reading Guide

권장 읽기 순서:

1. **Infrastructure Architecture**  
   (노드 구성, 역할 분리, 배치 구조)

2. **Application Architecture**  
   (서비스 구성, 요청 흐름, MSA 구조)

3. **GitOps Repository Strategy**  
   (app-repo / gitops-repo 역할, Kustomize 구조)

4. **Ingress & Traffic Flow**  
   (외부 진입점, Service 연결, 라우팅 흐름)

5. **Security Notes**  
   (토큰/시크릿/접근 정책 정리)