# Infrastructure Architecture

## 1. 전체 인프라 다이어그램
```mermaid
graph LR;
    subgraph "Platform (Mini PC)"
        GitLab["GitLab & CI Runner"] --> Registry["Container Registry"];
    end

    subgraph "Kubernetes Cluster (kubeadm)"
        ArgoCD["Argo CD"] -.-> |Pull/Sync| GitLab;
        ArgoCD --> Boutique["Google Online Boutique"];
        Prometheus["Prometheus/Loki/Grafana"] -.-> Boutique;
    end

    Developer["Developer"] --> |Push Code| GitLab;
    User["User"] --> |HTTPS| Ingress["Ingress-NGINX (MetalLB)"];
    Ingress --> Boutique;