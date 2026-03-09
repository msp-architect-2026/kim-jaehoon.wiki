관여 서비스: 위 모든 서비스

checkout 경로는 가장 많은 서비스를 직렬로 거친다. 피크 시 이 경로의 응답 지연이 가장 먼저 3000ms 임계값에 근접할 것으로 예측된다. emailservice는 `values.yaml`에서 `enabled: false`로 비활성화되어 있어 checkout 실패 여부에 영향을 주지 않는다(비동기 호출).

</details>

---

## HPA 스케일 예측

피크 구간(150 VU)에서 서비스별로 예상되는 HPA 동작이다.

| 서비스 | HPA | minReplicas | maxReplicas | 스케일 트리거 예측 |
|---|---|---|---|---|
| frontend | 활성 | 1 | 5 | 전체 트래픽 진입점, 가장 먼저 스케일 |
| productcatalogservice | 활성 | 1 | 3 | 100% 요청이 거침, 조기 스케일 가능 |
| cartservice | 활성 | 1 | 5 | 30% 요청, 중간 부하 |
| checkoutservice | 활성 | 1 | 3 | 10% 요청, 직렬 호출로 CPU 집중 |
| currencyservice | 활성 | 1 | 5 | browseOnly에도 관여, 부하 분산 필요 |
| paymentservice | 활성 | 1 | 3 | 10% 요청 |
| shippingservice | 활성 | 1 | 3 | 10% 요청 |
| redis-cart | 비활성 | 1 | - | 단일 파드, 병목 가능성 |

모든 HPA의 CPU 임계값은 `defaultCpuUtilization: 50`이다. 스케일다운 안정화 윈도우는 60초로 설정되어 있어 피크가 끝나도 즉시 축소되지 않는다.

---

## 실행 방법

### 사전 준비
```bash
# 1. hosts 등록 확인
grep boutique /etc/hosts
# 없으면:
echo "192.168.x.x boutique.com" | sudo tee -a /etc/hosts

# 2. k6 설치 (Rocky Linux 9)
sudo dnf install -y https://dl.k6.io/rpm/repo.rpm
sudo dnf install -y k6