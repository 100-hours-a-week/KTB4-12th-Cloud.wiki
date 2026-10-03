# 쉬운 용어 사전

## VU와 RPS

### VU는 무엇인가요?

VU(Virtual User)는 k6 안에서 시나리오 함수를 실행하는 **가상 작업자**입니다. VU가 10이면 작업자
10명이 같은 시나리오를 서로 독립적으로 실행할 수 있습니다. 1번 작업자가 끝날 때까지 기다렸다가
2번을 시작하는 순차 구조가 아닙니다.

```text
시간 ──────────────────────────────>
VU 1  [요청][생각/다음 코드][요청]...
VU 2  [요청────][요청].............
VU 3  [요청][요청][요청]...........
```

각 VU 안에서는 코드를 위에서 아래로 순서대로 실행하지만, 여러 VU는 같은 시간에 병렬로 움직입니다.

### RPS는 무엇인가요?

RPS(Requests Per Second)는 1초에 시작하거나 처리하는 요청 수입니다. k6 결과에서는 보통 실제로
발생한 `http_reqs / 실행시간`을 뜻하고, Arrival Rate 설정의 `rate`는 매초 시작하려는 Iteration
목표입니다. 한 Iteration에 요청 하나가 있으면 목표 Iteration/s와 목표 RPS가 거의 같습니다.

### 둘은 어떤 관계인가요?

```text
필요한 동시 작업자 수 ≈ 목표 RPS × 한 번의 Iteration에 걸리는 시간(초)
```

- 20 RPS, 한 번에 0.1초가 걸리면 약 2 VU가 동시에 일하면 됩니다.
- 20 RPS, 한 번에 2초가 걸리면 약 40 VU가 필요합니다.
- 서버가 느려질수록 같은 RPS를 유지하기 위해 더 많은 VU가 점유됩니다.

이 식은 이해를 위한 근삿값이며 Script의 여러 요청, `sleep`, JavaScript 처리시간도 Iteration 시간에
포함됩니다.

### k6 실행 방식에 따라 누가 목표가 되나요?

| 실행 방식 | 우리가 정하는 것 | 결과로 달라지는 것 |
|---|---|---|
| `constant-vus` | VU 수 | 서버 속도에 따라 RPS 변화 |
| `shared-iterations` | VU 수와 총 반복 수 | VU들이 반복을 나눠 실행 |
| `constant-arrival-rate` | 초당 Iteration 시작 수 | 필요한 VU 수가 변화 |
| `ramping-arrival-rate` | 시간대별 초당 시작 수 | 필요한 VU 수가 변화 |

V1 Smoke는 `shared-iterations`였습니다. `1 VU·3 Iteration`이므로 한 작업자가 3번을 순차 수행했습니다.
만약 `3 VU·3 Iteration`이라면 세 작업자가 반복을 나눠 거의 동시에 한 번씩 수행할 수 있습니다.

V1 Baseline·Capacity·Spike·Stress는 Arrival Rate 방식이었습니다. k6가 목표 RPS에 맞춰 요청 시작
시각을 정하고 필요한 만큼 VU를 사용했습니다. Spike의 `preAllocatedVUs: 100`은 100명을 반드시
동시에 요청시켰다는 뜻이 아니라 미리 준비한 작업자 슬롯입니다. 실제 60 RPS 구간의 최대 사용 VU는
8이었습니다.

Stress에서는 응답이 약 5초까지 느려져 약 200 RPS를 만들려면 근삿값으로 1,000개의 동시 작업자가
필요했습니다. 실제 최대 960 VU가 사용되고 목표 시각에 시작하지 못한 요청이 생겼습니다. 이는
“960명이 정상 사용했다”가 아니라 “느린 요청이 쌓였다”는 신호입니다.

### VU마다 IP가 다른가요?

아닙니다. 같은 Mac의 k6 Process에서 실행한 VU는 일반적으로 같은 Network 경로와 공인 IP를
사용합니다. VU는 별도 컴퓨터가 아니라 같은 Process 안의 가상 작업자입니다.

## p95와 p99

- p95 100ms: 요청 100개 중 약 95개가 100ms 안에 끝났다는 뜻입니다.
- p99 500ms: 요청 100개 중 약 99개가 500ms 안에 끝났다는 뜻입니다.

평균은 매우 느린 일부 요청을 숨길 수 있어 p95·p99, 실패율과 최대값을 같이 봅니다.

## Dropped Iteration

k6가 목표한 시각에 새 Iteration을 시작하지 못한 수입니다. 응답이 느려 VU가 모두 사용 중이거나
부하 발생기 자원이 부족할 때 생길 수 있습니다.

## Nginx 499와 502

- 499: 기다리던 Client가 먼저 연결을 끊었습니다.
- 502: Nginx가 Backend에서 정상 응답을 받지 못했습니다.

499가 많다고 Nginx가 먼저 차단했다고 단정하면 안 됩니다. V1 Stress에서는 k6의 5초 Timeout이
먼저 발생한 뒤 499가 기록됐습니다.

## 참고 문서

- [Grafana k6: Scenario executors](https://grafana.com/docs/k6/latest/using-k6/scenarios/)
- [Grafana k6: Arrival-rate VU allocation](https://grafana.com/docs/k6/latest/using-k6/scenarios/concepts/arrival-rate-vu-allocation/)
- [Grafana k6: Dropped iterations](https://grafana.com/docs/k6/latest/using-k6/scenarios/concepts/dropped-iterations/)
