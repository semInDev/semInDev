<h1>박세민 · Backend</h1>

데이터가 어긋나거나 응답이 느려지는 지점을 직접 재현해 찾고, 전후를 숫자로 확인해 고치는 백엔드 개발자입니다.

[![Blog](https://img.shields.io/badge/Blog-seminrevolution.tistory.com-1f2328?style=flat-square)](https://seminrevolution.tistory.com/)

## 재현 실험

| 레포 | 한 줄 | 결과 |
|---|---|---|
| [**jwks-cache-lab**](https://github.com/semInDev/jwks-cache-lab) | 인증 요청마다 붙던 공개키 왕복을 캐시로 없애고, 캐시가 만드는 새 위험(만료 순간 몰림·위조 kid·인증 서비스 장애)까지 재현 | 같은 순간 4,000건 p99 4,262ms → 33ms · 만료 순간 외부 호출 200회 → 1회 |

## 프로젝트

| 프로젝트 | 담당 | 기술 |
|---|---|---|
| 숏쿡 비즈니스 · 음식점 사진으로 만드는 홍보 숏폼 (2026.07 –) | 기획, 웹 서비스 전체(프론트·백엔드·인프라) | TypeScript · Hono · PostgreSQL · AWS Lambda · AWS Batch |
| KORIN · 외국인 교환학생 커뮤니티 앱 (2025.09 – 2026.03) | 백엔드 인증·인가 | Java · Spring Boot · Spring Security · MySQL |

두 프로젝트의 코드는 결제 기능 포함 및 운영 중인 서비스라 안전을 위해 비공개되어 있습니다. 같은 문제에 대한 재현 레포를 위에 공개합니다.
