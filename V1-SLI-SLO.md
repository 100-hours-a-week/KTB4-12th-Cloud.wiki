# V1 SLI와 SLO

- 문서 버전: `V1.1 벤치마크 반영안`
- 기준일: 2026-10-05
- 적용 대상: 선잘알 V1 Production
- 집계 기간: rolling 30일
- 현재 상태: **측정 명세와 목표는 확정 후보, 운영 계측·팀 승인 전**

## 먼저 구분할 세 가지

| 용어 | 쉬운 뜻 | 선잘알 예시 |
|---|---|---|
| SLI | 실제로 측정한 서비스 상태 | 정상 응답 수 ÷ 유효 요청 수 |
| SLO | 팀이 달성하기로 정한 목표 | 30일 가용성 99.5% 이상 |
| SLA | 공급자가 고객에게 한 계약 | AWS Single EC2 SLA와 Service Credit |

AWS SLA는 목표를 정할 참고 근거일 뿐 선잘알의 SLI가 아닙니다. EC2가 정상이어도 Nginx,
Application, DB, 인증서 또는 배포 문제로 선잘알 사용자는 실패할 수 있기 때문입니다.

## 벤치마크를 적용하는 원칙

벤치마크는 아직 실측이 부족할 때 첫 가설을 세우는 비교 자료입니다. 다른 서비스의 숫자를 그대로
복사하지 않고, 자료의 측정 대상과 선잘알에 적용할 수 있는 범위를 함께 기록합니다.

| 근거 우선순위 | 자료 | 선잘알에서의 용도 |
|---:|---|---|
| 1 | 선잘알 운영 Log·Analytics·k6 실측 | SLI 실제값, API 비율, Release Capacity 확정 |
| 2 | AWS·Google 등 공식 기술 기준 | 가용성·사용자 경험의 초기 목표 설정 |
| 3 | 통계청·유사 서비스 공식 자료 | 모바일 우선순위와 기념일 Spike 가설 설정 |
| 4 | 제3자 시장 분석·기술 사례 | 보조 비교 자료로만 사용 |
| 5 | 출처·조건이 없는 다른 팀 숫자 | 목표의 직접 근거로 사용하지 않음 |

### 이번 문서에 사용한 외부 벤치마크

| 자료 | 확인한 내용 | 반영한 항목 | 반영하지 않은 항목 |
|---|---|---|---|
| AWS Compute SLA | Single EC2 Instance 월 99.5% | V1 가용성 후보를 검토하는 하한 참고 | 선잘알이 99.5%를 자동 달성한다는 주장 |
| AWS Well-Architected | 온라인 커머스 설계 목표 예시 99.95% | V2·V3 장기 목표 비교 | V1 단일 EC2에 즉시 99.95% 적용 |
| Google SRE Workbook | 요청 성공률·Latency 중심, 적은 수의 SLI로 시작 | SLI 계산식과 반복 보정 방법 | Google 예제의 목표 수치 복사 |
| Google Core Web Vitals | p75 LCP 2.5초, INP 200ms, CLS 0.1 | Frontend 사용자 경험 후보 SLO | Backend API Latency 기준으로 대체 |
| 통계청 온라인쇼핑동향 | 모바일 쇼핑 비중이 높은 시장 특성 | 모바일과 Desktop을 나눠 측정 | 선잘알 MAU·RPS 계산 |
| 카카오톡 선물하기 공식 자료 | 친구 선물과 기념일·명절의 수요 증가 | Spike·계절성 Traffic 가설 | 카카오 이용자 수를 선잘알 MAU로 사용 |

이 표에서 공식 자료라는 이유만으로 모든 숫자가 선잘알 목표가 되는 것은 아닙니다. 예를 들어
카카오의 서비스 규모는 시장성과 사용자 행동을 이해하는 자료이며, 신규 서비스인 선잘알의 사용자
수나 서버 용량을 계산하는 직접 근거가 아닙니다.

## V1 핵심 사용자 여정

| 여정 | 사용자가 기대하는 성공 |
|---|---|
| 서비스 진입 | HTTPS 화면과 API 진입점이 열림 |
| 로그인 | 올바른 계정으로 Access Token을 받음 |
| 상품 탐색 | 카테고리·목록·상세가 올바르게 표시됨 |
| 친구 탐색 | 본인의 친구 목록과 검색 결과가 정확함 |
| 선물 사전 검증 | 대상·상품·수량이 올바른지 확인됨 |
| 받은 선물 확인 | 본인의 받은 선물 목록과 상세가 일치함 |

V1에는 보낸 선물 조회를 포함하지 않습니다.

## V1 운영 SLO

| 우선순위 | SLI 계산 | V1 SLO | 측정 원천 | 현재 측정 상태 |
|---:|---|---:|---|---|
| 1 | 기대 HTTP Status를 만족한 유효 Core API 요청 / 유효 Core API 요청 | 99.5% 이상 | 사용자 경계 Nginx Log | 운영 집계 미구현 |
| 2 | 성공한 핵심 읽기 요청 중 500ms 이내 완료 비율 | 95% 이상 | Nginx `$request_time` | 운영 집계 미구현 |
| 3 | 성공한 핵심 읽기 요청 중 1초 이내 완료 비율 | 99% 이상 | Nginx `$request_time` | 운영 집계 미구현 |
| 4 | 외부 Synthetic Web 확인 성공 / 전체 확인 | 99.5% 이상 | EC2 외부 Probe | 미구현 |
| 5 | 실제 Page View의 Frontend 사용자 경험 | p75 LCP ≤ 2.5초, INP ≤ 200ms, CLS ≤ 0.1 | `web-vitals` RUM, 모바일·Desktop 분리 | 미구현 |

Core API는 로그인, 상품 카테고리·목록·상세, 사용자 Profile, 친구 목록·검색, 받은 선물
목록·상세와 선물 사전 검증입니다. JSON 계약과 단계 간 데이터 일치 여부는 모든 운영 응답을 Nginx가
검사하는 것이 아니라 별도의 Synthetic Journey로 확인하고, 운영을 시작한 뒤 독립 SLO로 승격할지
결정합니다.

Frontend 사용자 경험은 API 응답시간과 별도로 봅니다. API가 100ms에 응답해도 큰 JavaScript,
이미지 또는 Rendering 문제로 화면이 늦게 보일 수 있기 때문입니다. 초기 사용량이 적어 Chrome User
Experience Report 표본이 제공되지 않을 수 있으므로, Frontend에서 직접 수집하는 Real User
Monitoring을 우선 사용합니다.

### 가용성 계산

```text
가용성 = 좋은 요청 수 / 유효 요청 수 × 100

좋은 요청 = API별 기대 HTTP Status를 만족한 요청
나쁜 요청 = 5xx, Timeout, Connection Error,
             정상 사용자가 받은 의도하지 않은 429
```

30일을 시간으로 단순 환산하면 99.5%의 오류 예산은 **216분(3시간 36분)**입니다. 실제 API
가용성은 시간 비율이 아니라 요청 비율로 계산하므로 이 시간은 이해를 돕는 참고값입니다.

### 분모에서 제외할 요청

- 명백히 잘못된 입력으로 발생한 4xx
- 만료되었거나 잘못된 Token의 401
- 공격 방어 시험에서 의도한 429
- 식별 가능한 k6 부하테스트와 내부 Health Probe
- 측정 도구 자체 장애가 증명된 Synthetic 실행

계획된 배포나 점검 중이라도 사용자에게 실제 실패가 보였다면 임의로 제외하지 않습니다.

## Release Gate와 운영 SLO는 다릅니다

| 구분 | 목적 | 기준 |
|---|---|---|
| 운영 SLO | 실제 사용자가 장기간 받은 품질 | rolling 30일 가용성 99.5%, 빠른 읽기 비율 |
| Smoke Gate | Script·인증·응답 계약의 기본 동작 확인 | 기대 Status·계약 100%, Business Error 0 |
| Baseline Gate | 낮은 일정 부하의 버전 비교 | 성공률 99.5% 이상, p95 < 500ms, p99 < 1초, Drop 0 |
| Capacity Gate | 목표 평시 부하 처리 확인 | 혼합 30 RPS 지속 구간에서 Baseline Gate 유지 |
| Spike Gate | 순간 급증과 회복 확인 | 5→60→5 RPS, 실패 0, 복귀 후 자동 회복 |
| Stress | 합격 시험이 아니라 한계 탐색 | 최초 SLO 위반 시점과 병목 기록 |

2026-10-02 시험에서 30 RPS와 짧은 60 RPS는 통과했습니다. 이것은 Release Gate 통과 증거이지
30일간 99.5%를 달성했다는 증거는 아닙니다.

## MAU·DAU·RPS·TPS와 SLO의 관계

MAU와 DAU는 사용자의 규모, RPS와 TPS는 시스템에 들어오는 일의 양입니다. 이 값들은 용량 계획의
입력이지만, 사용자가 성공했는지를 나타내는 SLI는 아닙니다.

### 현재 확인된 입력과 해석

| 항목 | 현재 값 | 해석 |
|---|---:|---|
| 접근 가능 인원 | 약 250명 | 실제 월간 접속자를 측정한 MAU가 아님 |
| DAU | 35명 | 프로젝트 초기 설계 입력값, Analytics 실측 필요 |
| 예상 요청량 | 630 requests/day | 프로젝트 초기 설계 입력값 |
| 사용자당 하루 요청 | 약 18건 | `630 ÷ 35`, 초기 Traffic Model에만 사용 |
| V1 평시 검증 | 혼합 30 RPS | 20분간 Gate를 만족한 Release Capacity |
| V1 순간 검증 | 혼합 60 RPS | 짧은 Spike에서 Gate를 만족하고 회복 |

접근 가능 인원 250명이 한 달에 실제로 모두 접속했다는 증거가 없으므로 `MAU 250`이라고 쓰지
않습니다. 실제 MAU는 월간 고유 사용자 ID를 Analytics 또는 개인정보를 제거한 집계 Log로 측정합니다.

### Traffic Model 계산식

```text
하루 요청 수
  = DAU × 사용자당 하루 Session 수 × Session당 요청 수

Peak RPS
  = Peak 구간에 들어온 요청 수 ÷ Peak 구간의 초

선물 생성 TPS
  = Peak 구간의 실제 선물 생성 성공 건수 ÷ Peak 구간의 초
```

현재 30 RPS와 V2 입력값 600 RPS는 사용자 행동에서 계산을 끝낸 확정 수요가 아니라 설계·시험
입력값입니다. V2에서는 실제 Peak 시간대, Session당 API 호출 수, 기념일 집중 비율과 선물 생성
전환율을 확보해 다시 계산합니다.

RPS와 TPS도 구분합니다. 상품 목록 조회 30 RPS와 재고를 변경하는 선물 생성 30 TPS는 Database와
무결성에 주는 부담이 다릅니다. 실제 선물 생성 부하를 아직 실행하지 않았으므로 V1 선물 생성 TPS
목표는 **미정**으로 남깁니다.

## SLO가 아닌 진단 지표

CPU, Memory, MySQL Connection, Slow Query, Nginx Connection과 Container Restart는 장애 원인을
찾는 중요한 지표지만 사용자 성공 자체는 아닙니다. CPU가 높아도 응답이 빠르고 정확하면 SLO는
지킬 수 있고, CPU가 낮아도 5xx가 발생하면 SLO 실패입니다.

처리량과 비용도 같은 이유로 별도 관리합니다.

- 처리량: V1 Release Capacity는 혼합 30 RPS로 검증
- 비용: 월 예산과 요청당 비용을 운영 KPI로 관리
- RTO·RPO: Backup·복구 시험 후 별도 확정

## 오류 예산 운영안

| 상태 | 30일 오류 예산 소진 | 조치 |
|---|---:|---|
| 정상 | 50% 미만 | 계획된 배포 진행 |
| 주의 | 50% 이상 | 실패 경로 분석, 고위험 변경 추가 검증 |
| 위험 | 75% 이상 | 기능보다 안정성 작업 우선 |
| 소진 | 100% 이상 | 긴급 수정 외 배포 중단, 원인과 재발 방지 검토 |

## 계측 완료 조건

이 문서를 “운영 중인 SLO”라고 부르려면 다음이 필요합니다.

1. Nginx Log에 Status, `$request_time`, `$upstream_response_time`, Request ID를 안전하게 기록합니다.
2. Query String, Authorization, Cookie와 개인정보는 Log에 남기지 않습니다.
3. Core API 경로를 정규화해 API별 좋은 요청과 나쁜 요청을 집계합니다.
4. 외부에서 Web과 핵심 Journey를 주기적으로 확인합니다.
5. Dashboard에 30일 달성률과 남은 오류 예산을 표시합니다.
6. Product·Backend·Cloud 담당자가 목표, 분모와 제외 규칙을 함께 승인합니다.

## V2·V3에 적용하는 방법

- V1의 99.5%는 현재 단일 EC2 구조에서 운영을 시작하기 위한 후보이며, 사용자에게 이상적인 최종
  목표라는 뜻은 아닙니다.
- V2는 99.9%를 첫 후보로 두고, AWS의 온라인 커머스 예시인 99.95%와 비용·Multi-AZ·자동 복구
  수준을 비교한 뒤 Product와 함께 확정합니다.
- V1과 동일한 SLI 계산식을 유지해야 버전별 품질을 비교할 수 있습니다.
- 구조가 바뀌어도 사용자 경계의 성공률과 응답시간을 먼저 봅니다.
- 600 RPS는 V2의 Stress 입력 후보이지 현재 SLO나 보장 처리량이 아닙니다.

## 팀 승인 시 결정할 항목

- Core API 목록과 각 API의 기대 Status·계약
- 로그인과 실제 선물 생성을 독립 SLO로 둘지 여부
- 99.5% 목표를 Product가 사용자 기대 수준으로 승인하는지
- V2의 목표를 99.9%와 99.95% 중 어디에 둘지, 추가 비용과 복구 구조가 합리적인지
- Log 보존 기간, Dashboard와 Discord 경보 담당자
- RTO, RPO와 장애 공지 기준
- MAU·DAU·Peak 집중 비율과 실제 선물 생성 TPS를 누가 어떤 도구로 측정할지

## 관련 근거

- [AWS Compute SLA](https://aws.amazon.com/compute/sla/)
- [AWS Well-Architected: Availability](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/availability.html)
- [Google SRE Workbook: Implementing SLOs](https://sre.google/workbook/implementing-slos/)
- [Google Web Vitals](https://web.dev/articles/vitals)
- [통계청 2024년 12월 온라인쇼핑동향](https://www.kostat.go.kr/board.es?act=view&bid=11722&list_no=434943&mid=a20101000000)
- [카카오톡 선물하기 공식 서비스 소개](https://www.kakaocorp.com/page/service/service/KakaoTalkGift)
- [카카오톡 선물하기 2017년 공식 보도자료](https://www.kakaocorp.com/page/detail/8432)
- [V1 부하테스트](V1-Load-Test)
