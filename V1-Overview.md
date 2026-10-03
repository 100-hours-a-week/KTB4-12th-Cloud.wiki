# V1 한눈에 보기

## 한 줄 요약

V1은 하나의 `t3.medium` EC2에서 Host Nginx와 세 Docker Container가 동작하는 단일 Host
구조입니다.

| 항목 | V1 |
|---|---|
| Compute | EC2 `t3.medium`, 1 Region·1 AZ·단일 Instance |
| 실행 방식 | Docker Compose |
| Container | Frontend Nginx, Spring Backend, MySQL 8.4 |
| 외부 진입 | Host Nginx가 HTTPS 종료 후 Frontend Nginx로 전달 |
| 데이터 | MySQL Docker Volume, 상품 이미지는 S3 |
| 자동 확장·Failover | 없음 |
| Develop | `dev.seonjalal.com`, Production과 별도 EC2·DB·Secret |
| AI | 미배포, Scheduling 비활성화 |

## V1에서 확인한 것

- 핵심 9개 API의 Smoke와 API별 5 RPS Baseline 통과
- 혼합 30 RPS를 20분간 오류 없이 처리
- 5→60→5 RPS Spike 통과 후 자동 회복
- Stress에서 약 189 RPS부터 실패, 약 204 RPS에서 안전 중단
- 주된 한계는 단일 EC2 공유 CPU와 Backend 처리 대기

## V1에서 보장하지 않는 것

- 월간 SLO 99.5% 달성 여부
- 60 RPS 장시간 지속 처리
- 189 RPS의 안전 운용
- 600 RPS 처리
- 로그인·회원가입·실제 선물 생성의 용량과 무결성

자세한 수치는 [[V1 부하테스트|V1-Load-Test]], 사용자 관점의 목표는
[[V1 SLI와 SLO|V1-SLI-SLO]]에서 확인합니다.
