# V1 운영

## 환경

| 환경 | 목적 | 데이터·Secret |
|---|---|---|
| Local | 개인 개발 | 개인 설정 |
| Develop | 통합·부하 검증 | Production과 분리 |
| Production | 사용자 서비스 | 운영 전용 |

## V1 운영 원칙

- 관리 접속은 SSH 22 대신 SSM Session Manager를 사용합니다.
- Develop과 Production의 EC2, DB Volume, Bucket과 Secret을 분리합니다.
- 실제 Secret, Token, 비밀번호와 개인 IP를 Git·Wiki에 기록하지 않습니다.
- Backend 교체나 Flyway 적용 전 MySQL Backup을 만들고 복구 가능성을 확인합니다.
- Health 200만으로 사용자 기능 전체가 정상이라고 판단하지 않습니다.

## 관측 위치

| 계층 | 확인할 증거 |
|---|---|
| Host Nginx | 사용자 경계 Status, Request Time, TLS·Proxy 오류 |
| Frontend Nginx | 정적 파일과 `/api` 전달 결과 |
| Backend | 정규화 Route, Status, 처리시간, Trace ID |
| MySQL | Slow Query, Connection, Lock, CPU와 Buffer Pool |
| Host·Container | CPU, Memory, Disk, Restart와 OOM |

## 현재 남은 운영 작업

- rolling 30일 SLI Dashboard와 오류 예산 계산
- 사용자 영향 경보와 Discord 알림
- Identity 기반 Develop 접근 또는 VPN
- 자동 Backup·복구 훈련과 RTO·RPO 확정
- V2 구조에 맞춘 CI/CD, 모니터링·옵저버빌리티 재설계

Application 내부 APM 계측은 Backend 담당과 협의하고, Cloud 담당은 수집·저장·Dashboard·경보
인프라와 운영 계약을 담당합니다.
