# OBED Worship 프로젝트 위키

OBED Worship 공식 홈페이지 프로젝트 문서 허브입니다. 상세 내용은 저장소의 문서를 참고하세요.

## 📌 시작하기

- [README](https://github.com/djsy01/obedworship/blob/dev/README.md) — 프로젝트 개요, 기술 스택, Quick Start
- [Front-End (client/)](https://github.com/djsy01/obedworship/blob/dev/client/README.md)
- **Back-End (server/)** — Express, 승훈 개발, **실제 프로덕션 백엔드**
- (참고) test-server/ — NestJS, 인호가 API 명세 검증용으로 만든 별도 구현체. 배포 대상 아님, git에는 커밋되지 않음

## 🗂️ 문서

- [API 명세서](https://github.com/djsy01/obedworship/tree/dev/api) — 도메인별 엔드포인트 문서
- [개발 계획](https://github.com/djsy01/obedworship/blob/dev/docs/plans.md) — 월별 계획
- [Oracle Cloud 인프라 & DB 마이그레이션](https://github.com/djsy01/obedworship/blob/dev/docs/ORACLE_DEPLOYMENT.md) — Railway → Oracle 자체 호스팅 전환, 업로드 파일 DB 저장 구조

## 🚀 진행 상황 (2026-08-13)

### 인프라

- Oracle Cloud 컴퓨트 인스턴스(Ubuntu 22.04, 1 OCPU/1GB + Swap 2GB) 구축
- MySQL 8.0, Redis, Node.js 24, PM2 설치 (모두 `localhost`에만 바인딩, 외부 미개방)
- 기존 Railway MySQL → Oracle 자체 호스팅 MySQL로 데이터 이관 완료 (`members`, `worship_logs` 등 실 데이터 그대로 이전)

### 파일 저장 구조 개편: 디스크/GCS → DB (test-server 기준)

> ⚠️ 아래 작업은 전부 `test-server`(NestJS, 인호 검증용)에만 반영되어 있습니다. 실제 프로덕션 백엔드인 `server/`(Express)는 아직 이 방식이 아니며, 적용 여부는 별도 논의가 필요합니다.

- Prisma 스키마에 공통 `files` 테이블 추가 (바이너리 저장)
- 기존 업로드 파일 실물(멤버 사진, 악보 PDF, 자산 이미지/오디오 등 20개, 약 224MB, 142MB짜리 오디오 포함) DB로 마이그레이션 완료
- `test-server` 코드도 DB 저장 방식으로 전환
  - `FilesModule` 신규 추가 (`GET /files/:id`로 바이너리 서빙)
  - `StorageService`를 GCS/디스크 대신 `files` 테이블 기반으로 재작성 (`members`/`assets`/`worship-photos` 컨트롤러는 코드 변경 없이 자동 적용)
  - `scores` 컨트롤러의 업로드/다운로드/삭제 로직도 DB 기반으로 재작성
  - `photos` 엔드포인트는 이번 마이그레이션 제외 (기존 로컬 디스크 방식 유지)
- DB에는 `/files/{id}` 형태의 상대경로만 저장하고, 응답 시점에 전역 인터셉터(`FileUrlInterceptor`)가 절대 URL로 변환 — 배포 도메인이 바뀌어도 DB를 다시 손댈 필요 없음

### 백엔드(server/) 현황

- 승훈님이 `server/`(Express)에 전체 도메인 라우터 구현 완료 (auth, members, assets, worship, scores, tickets, qna, mypage 등)
- `mysql2`/`bcrypt`/`jsonwebtoken`/GCS 사용
- DB 접속은 오라클 MySQL(`obedworship`)로 맞춰야 함 (`server/.env`)

### 문서

- `api/*.md` 전반에 파일 저장 방식 변경 반영 (예시 URL, 안내 문구 갱신)
- 최상위 `README.md` — DB/Storage 항목, 개발 현황 갱신
- `docs/ORACLE_DEPLOYMENT.md` 신규 작성 (인프라·마이그레이션 상세 기록)

## 👥 팀

| 이름 | 역할 | GitHub |
| --- | --- | --- |
| 김승훈 | Back-End, Security | [Siya](https://github.com/SIya45) |
| 엄인호 | Front-End, DB | [Inho](https://github.com/djsy01) |
