<html>
<body>
<!--StartFragment--><html><head></head><body><h1>결과 및 분석</h1>
<h2>테스트 환경 요약</h2>

항목 | 값
-- | --
클러스터 구성 | Control Plane 1 + Worker 2
활성 서비스 수 | 8개 (adservice, emailservice, recommendationservice 비활성)
초기 파드 수 | 서비스별 1개
총 테스트 시간 | 4분 30초


<hr>
<h2>종합 평가</h2>
<h3>확인된 부분</h3>
<p>HPA는 설계대로 동작했다. currencyservice, frontend, productcatalogservice, cartservice, shippingservice 5개 서비스가 CPU 임계값 초과를 감지하고 자동으로 스케일아웃했다. 스케일다운도 <code>stabilizationWindowSeconds: 60s</code> 설정에 맞춰 피크 종료 60초 후 일괄 처리됐다. 결제를 제외한 경로의 성공률이 97~98%를 유지한 것은 HPA가 부하를 어느 정도 분산시켰다는 의미다.</p>
<h3>실패 원인</h3>
<p>워커 노드가 2대뿐인 온프레미스 환경에서 HPA 스케일아웃이 트리거되면 신규 파드가 특정 노드에 편중될 수 있다. 이번 테스트에서는 worker2에 스케일아웃 파드 8개가 집중 배정되면서 노드 자체가 CPU 포화 상태에 빠졌다. 이것이 p(95) 임계값 초과와 결제 0% 실패의 근본 원인이다. HPA 자체의 문제가 아니라 파드 분산 배치 설계의 문제다.</p>
<h3>개선 방향</h3>
<p><code>values.yaml</code>의 <code>topologySpreadConstraints</code> 설정이 이미 적용되어 있으나 <code>whenUnsatisfiable: ScheduleAnyway</code>로 되어 있어 노드 자원이 부족해도 스케줄링을 강행한다. 파드 분산을 강제하려면 <code>DoNotSchedule</code>로 변경해야 하지만, 워커 2대 환경에서는 스케줄링 자체가 실패할 수 있다는 트레이드오프가 있다. 근본적인 해결은 워커 노드 증설이다.</p></body></html><!--EndFragment-->
</body>
</html>