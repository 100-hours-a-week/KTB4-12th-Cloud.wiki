# V1 아키텍처

## 실제 요청 경로

```mermaid
flowchart LR
    U[사용자 또는 k6] -->|HTTPS 443| H[Host Nginx]
    H -->|127.0.0.1:8081| F[Frontend Container Nginx]
    F -->|정적 파일| U
    F -->|/api → backend:8080| B[Spring Backend]
    B --> D[(MySQL 8.4\nDocker Volume)]
    B --> S[(S3 상품 이미지)]
```

## Nginx가 두 곳에 있는 이유

| 구성 | 실행 위치 | 역할 | `docker ps`에 보이는가? |
|---|---|---|---|
| Host Nginx | EC2 운영체제 | Public 80·443 수신, TLS 인증서, 접근 제어, 8081로 전달 | 아니요 |
| Frontend Nginx | Frontend Container | React Build 파일 서빙, `/api`를 Backend로 Reverse Proxy | 예 |

Host Nginx는 Docker Container가 아니라 EC2에 `systemd` 서비스로 설치되어 있으므로
`docker ps`에는 Frontend·Backend·MySQL 세 Container만 보입니다.

## 단일 Host 구조의 의미

- 장점: 구조가 단순하고 비용과 운영 난이도가 낮습니다.
- 한계: EC2 하나가 멈추면 Web, API와 DB가 함께 영향을 받습니다.
- 자원 경쟁: Backend와 MySQL이 같은 CPU·Memory를 사용합니다.
- V1 Stress에서 이 공유 CPU 경쟁이 실제 첫 병목으로 관측됐습니다.
