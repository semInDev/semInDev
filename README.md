<h1>박세민 · Backend</h1>

데이터 정합성이 깨지는 경계(동시 요청·이중 쓰기·재시도)와 p99 지연 병목을 재현해 원인을 찾고, 개선 효과를 수치로 검증하는 백엔드 개발자입니다.

[![Blog](https://img.shields.io/badge/Blog-seminrevolution.tistory.com-1f2328?style=flat-square)](https://seminrevolution.tistory.com/)

## 재현 실험

| 레포 | 한 줄 | 결과 |
|---|---|---|
| [**paid-job-lab**](https://github.com/semInDev/paid-job-lab) | 유료 편수 차감·환불을 겹친 요청에도 각 1회로 지키고, DB 커밋과 Batch 제출 사이에서 서버가 멈출 때의 잘못된 환불을 재현 | 동시 요청 200건 오류 응답 180건 → 0건 · 잘못된 환불 상황마다 100번 → 0번 |
| [**webhook-idempotency-lab**](https://github.com/semInDev/webhook-idempotency-lab) | 탈퇴 웹훅을 서명 검증 후 동시·중복·실패 재시도에도 회원당 한 번만 처리하고, 정지를 토큰이 아닌 요청마다 확인 | 정리 도중 실패 + 중복 19건: 정리 누락 50명 → 0명 · 정지 뒤 통과 요청 최대 59건 → 0건 |
| [**reels-pipeline-lab**](https://github.com/semInDev/reels-pipeline-lab) | 숏폼 영상을 컷 단위 데이터로 바꾸는 파이프라인을 파일 해시 기준으로 만들어, 다시 돌리면 건너뛰고 실패만 다시 시도 | 합성 영상 60편 순차 82.9초 → 동시 12개 28.1초 · 재실행 0.1초 · 동시·순차 결과 바이트 단위 일치 |
| [**jwks-cache-lab**](https://github.com/semInDev/jwks-cache-lab) | 인증 요청마다 붙던 공개키 왕복을 캐시로 없애고, 캐시가 만드는 새 위험(만료 순간 몰림·위조 kid·인증 서비스 장애)까지 재현 | 같은 순간 4,000건 p99 4,262ms → 33ms · 만료 순간 외부 호출 200회 → 1회 |

## 프로젝트

| 프로젝트 | 담당 | 기술 |
|---|---|---|
| 숏쿡 비즈니스 · 음식점 사진으로 만드는 홍보 숏폼 (2026.07 –) | 기획, 웹 서비스 전체(프론트·백엔드·인프라) | TypeScript · Hono · PostgreSQL · AWS Lambda · AWS Batch |
| KORIN · 외국인 교환학생 커뮤니티 앱 (2025.09 – 2026.03) | 백엔드 인증·인가 | Java · Spring Boot · Spring Security · MySQL |

두 프로젝트의 코드는 결제 기능 포함 및 운영 중인 서비스라 안전을 위해 비공개되어 있습니다. 같은 문제에 대한 재현 레포를 위에 공개합니다.
