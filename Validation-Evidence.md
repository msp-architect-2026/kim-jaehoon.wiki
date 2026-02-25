# ✅ Validation Evidence

구축 완료 여부를 판단하는 증빙(스크린샷/로그/결과) 허브입니다.

---

## 📌 Evidence Categories

### 1) CI/CD Flow
- [Pipeline Flow (Code Push → Registry → Argo Sync)](Pipeline-Flow-Evidence)
- [Argo CD Sync / Rollback Evidence](ArgoCD-Rollback-Evidence)

### 2) Observability
- [Alerting (Alertmanager → Slack)](Alerting-Evidence)
- [Grafana / Loki Evidence](Observability-Evidence)

### 3) Recovery / Reliability (선택)
- [Rollback / Recovery Evidence](Recovery-Rollback-Evidence)
- [Incident 대응 검증](Incident-Response-Evidence)

---

## ✅ Completion Checklist

- [ ] Code Push → CI Success → Registry Push → Argo Sync 전체 흐름 증빙
- [ ] Argo CD Sync History / Diff / Rollback 증빙
- [ ] Grafana Dashboard / Loki 로그 조회 증빙
- [ ] Alertmanager firing / resolved → Slack 수신 증빙
- [ ] 관련 트러블슈팅 링크 연결 완료

---

## 🔗 Related

- [🚀 Build & Deploy](https://github.com/msp-architect-2026/kim-jaehoon/wiki/Build-&-Deploy)
- [🛠️ Troubleshooting](https://github.com/msp-architect-2026/kim-jaehoon/wiki/Troubleshooting)
- [🏗️ Architecture](https://github.com/msp-architect-2026/kim-jaehoon/wiki/Architecture)
- [🏠 Home](https://github.com/msp-architect-2026/kim-jaehoon/wiki)