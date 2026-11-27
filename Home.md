# OBED Worship 프로젝트 위키

OBED Worship 공식 홈페이지 프로젝트 문서 허브입니다. 상세 내용은 저장소의 문서를 참고하세요.

- 🌐 운영 사이트: [obedworship.inho.pe.kr](https://obedworship.inho.pe.kr)

## 📌 시작하기

- [README](https://github.com/djsy01/obedworship/blob/dev/README.md) — 프로젝트 개요, 기술 스택, Quick Start, 검사 방법
- [AGENTS.md](https://github.com/djsy01/obedworship/blob/dev/AGENTS.md) — 코딩 규칙(60줄 제한), 필수 검사, 커밋/PR 규칙
- [Front-End (client/)](https://github.com/djsy01/obedworship/blob/dev/client/README.md) — Vue 3 + TypeScript + Vite
- [Back-End (server/)](https://github.com/djsy01/obedworship/blob/dev/server/README.md) — Express, **운영 백엔드**
- (참고) test-server/ — NestJS, API 명세 검증용 별도 구현체. 배포 대상 아님, git에 커밋되지 않음

## 🗂️ 문서

- [API 명세서](https://github.com/djsy01/obedworship/tree/dev/api) — 도메인별 엔드포인트 문서
- [MySQL 스키마](https://github.com/djsy01/obedworship/blob/dev/database/MySQL.md) / [마이그레이션](https://github.com/djsy01/obedworship/tree/dev/database/migrations)
- [Oracle Cloud 인프라 & DB 마이그레이션](https://github.com/djsy01/obedworship/blob/dev/docs/ORACLE_DEPLOYMENT.md)
- [개발 계획](https://github.com/djsy01/obedworship/blob/dev/docs/plans.md) — 월별 계획

## 🏗️ 운영 구성

| 구분 | 구성 |
| --- | --- |
| 프론트엔드 | Vercel 배포 (`client/`) |
| API 서버 | Oracle Cloud 인스턴스, PM2(`obed-server`) + Nginx HTTPS 리버스 프록시(Let's Encrypt) |
| DB | 같은 인스턴스의 MySQL 8.0 (`localhost` 전용), 업로드 파일은 `files` 테이블에 저장해 `/files/:id`로 제공 |
| CI | GitHub Actions `Checks` — 빌드, 변경 파일 60줄 제한, Vue 타입, MySQL 권한 테스트 |
| 브랜치 | 작업 브랜치 → `dev` → 릴리스 PR → `master` |

## 🔐 권한

| 역할 | 권한 |
| --- | --- |
| `admin` | 콘텐츠 관리 + 회원 권한 관리 (user ↔ operator) |
| `operator` | 콘텐츠 관리 (집회, 멤버, 악보, Q&A 답변 등) |
| `user` | 일반 사용자 (마이페이지, Q&A 작성, 집회 신청) |

## 🚀 진행 상황 (2026-11-27)

### 운영 배포 완료

- `master` #27까지 운영 반영, 배포 사이트 정상 동작 확인
- 운영 DB `users.role`에 `operator` 반영 완료 (`member` 역할 제거)

### 2026-11 주요 변경

- 관리자/운영자 권한 분리, 관리 화면에서 회원 권한 관리 (#23)
- 집회 상세 영상/사진·악보 탭 복원, 내용 없는 탭 자동 숨김 (#23, #26)
- 악보 페이지 분리, 저장소 정리, 의존성 업데이트 (#22)
- 구글·네이버 사이트 소유 확인 파일 추가 (#25)
- 관리자 쓰기·사용자 데이터 접근 보호, CI(빌드 + MySQL 권한 테스트) 도입

### 이전 기록 (2026-08-13)

- Railway MySQL → Oracle Cloud 자체 호스팅 MySQL 이관
- 업로드 파일 저장 방식을 디스크/GCS에서 DB `files` 테이블로 전환

### 다음 작업

- [ ] `/admin/users` API 명세 추가
- [ ] `server/.env.example` 추가
- [ ] 배포·롤백 절차 문서화

## 👥 팀

| 이름 | 역할 | GitHub |
| --- | --- | --- |
| 김승훈 | Back-End, Security | [Siya](https://github.com/SIya45) |
| 엄인호 | Front-End, DB | [Inho](https://github.com/djsy01) |
