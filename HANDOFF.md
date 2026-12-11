# HANDOFF — Asset Vault (사내 개발자산 메뉴판)

> 최종 갱신: 2026-12-11 · 세션 요약: 프론트 리팩터(단일 index.html → public/src 분리) 완료·푸시, CLAUDE.md를 "프론트(바닐라)+TS API 서버" 구조로 개정. 백엔드 1단계(Prisma 스키마)는 **계획만** 있고 코드 미착수.
> 사용법: 새 세션은 이 문서를 먼저 읽는다. "현재 상태" 섹션은 최신 세션 기준, 결정 로그·반려 대안은 누적 기록이다.
> ⚠️ **작업 규칙은 루트 `CLAUDE.md`가 헌법이다.** 시작 전 반드시 읽어라(특히 §1 금지사항, §4 모드별 노출, §9 톤, §10 서버 보안). 이 문서는 "상태", CLAUDE.md는 "규칙".

## 🎯 목표
- **최종 목표**: 마드라스체크(Flow/Morningmate) 사내 개발자산 카탈로그. 영업·개발 실무가 엔터프라이즈 커스텀 기능을 검색·참조하고 제안 초안을 만든다.
- **현재 단계 목표**: V1 = 프론트(바닐라, 완료) + TypeScript API 서버 + PostgreSQL + 사내 로그인. 지금 백엔드를 5단계로 점진 추가하는 중, **1단계 착수 직전에서 멈춤**.

## ✅ 완료 (전부 origin에 푸시됨, 브랜치 `claude/keen-fermi-s1uj1y`, HEAD `0a1c11d`)
- 프론트 리팩터 — 1,236줄 단일 `index.html`을 마크업/스타일/로직 분리. 동작·디자인·문구 변경 없음(diff 2 hunk만, CSS 바이트 동일 검증). 산출물: `public/index.html`, `src/styles.css`, `src/{core,data,overview,catalog,proposal,modal,admin,app}.js`
- 시드 스크립트 출력 경로 변경 — `build_assets.py`가 `public/assets.json` 생성(멱등)
- `README.md` 갱신(구조·실행·V2 DB 매핑·보안), `.gitignore`·`package.json`(정적 서버 스크립트만, 런타임 의존성 0) 추가
- `CLAUDE.md` 작성 및 아키텍처 개정(정적사이트 → 프론트+TS API 서버)

## 🔄 진행 중 / 미완료
- **백엔드 1단계(Prisma 스키마)**: 계획·스키마 초안만 존재, **디스크에 코드 없음**(`/server` 디렉터리 아직 없음 — `find`로 확인). 아래 "다음 단계" 참조. 사용자가 6개 검토포인트(미해결 질문) 확정해야 착수.
- 2~5단계: 미착수. 아래 참조.

## ▶️ 다음 단계
1. **사용자에게 아래 "미해결 질문"의 6개 검토포인트 확정받기.** 확정 전에는 1단계 코드 작성 금지(CLAUDE.md §0.2 계획→confirm).
2. **백엔드 1단계 — Prisma 스키마 + 오프라인 마이그레이션 생성.** 생성 파일: `server/prisma/schema.prisma`, `server/prisma/migrations/<ts>_init/migration.sql`(= `prisma migrate diff --from-empty --to-schema-datamodel ... --script` 로 **오프라인 생성만, 운영 DB 미적용**), `server/.env.example`(`DATABASE_URL=postgresql://USER:PASS@localhost:5432/asset_vault?schema=public`), `server/package.json`, `server/tsconfig.json`. 루트 `.gitignore`에 `.env`·`server/node_modules` 추가(※ 현재 `.gitignore`에 `.env` 없음 — 보안상 반드시 추가). 스키마는 `README.md` 87~91줄의 V2 매핑과 `public/assets.json` 형태에 1:1 정합. 모델 3개: `Asset`/`AssetTag`/`AssetApplication`. 재사용 횟수는 **컬럼으로 두지 말 것**(= `applications` 길이/COUNT, 단일 진실원 — CLAUDE.md §3).
3. 2단계 — `public/assets.json` → DB 멱등 시드.
4. 3단계 — 읽기 API: `GET /api/assets`(assets.json 동일 형태, 재사용=applications 길이), `GET /api/assets/:id`. zod 검증, 에러 표준화(`{error:{code,message}}`). **`?mode=client`일 때 `rev_est`/`effort_mm`/`tier`/`client_name`/`contract_ref`를 서버 응답에서 제외**(프론트 차단이 아니라 서버에서 — CLAUDE.md §10).
5. 4단계 — 프론트 연결: `src/data.js`의 `loadData()` 안 `fetch('assets.json')` **대상만** `/api/assets`로 교체. `normalize()`·폴백·렌더 로직은 건드리지 말 것.
6. 5단계 — 쓰기 API(POST/PUT/DELETE)+사내 로그인(세션 또는 JWT). 모든 쓰기·관리 인증 필수, 고객 모드 읽기전용+필드 제한, 관리 화면(`src/admin.js`) 연결.

## 📌 결정 로그 (누적 — 삭제·수정 금지, 추가만)
| 날짜 | 결정 | 근거 |
|---|---|---|
| 2026-12-11 | 프론트는 "렌더 단위 풀 분리"로 리팩터 | 사용자 선택. 유지보수성 ↑ |
| 2026-12-11 | 프론트 바닐라 유지, 백엔드만 Node+Fastify+TS+Prisma+zod 예외 허용 | CLAUDE.md §1. 솔로 개발자, 단순함 우선 |
| 2026-12-11 | 운영 원본을 구글시트 → **PostgreSQL**로. 시트→`build_assets.py`→json은 초기 시드/마이그레이션용으로 격하 | 사용자 지시(CLAUDE.md §3 개정) |
| 2026-12-11 | 재사용 횟수는 데이터/DB에 숫자로 두지 않고 `applications` 길이/COUNT로 계산 | 단일 진실원(CLAUDE.md §3, README 91줄) |
| 2026-12-11 | 마이그레이션은 오프라인 생성만, 운영 DB 미적용 | 안전. DB 접속정보 없음 |

## 🚫 반려된 대안 (누적 — 같은 제안 반복 방지)
| 대안 | 반려 이유 |
|---|---|
| React/Vue/Vite/webpack 등 프레임워크·번들러 도입 | CLAUDE.md §1 절대 금지(프론트는 바닐라만) |
| Noto Sans KR 외 폰트(숫자용 JetBrains Mono 등) 추가 | CLAUDE.md §1 금지(과거 제거 이력) |
| 코드/프론트에 API 키·DB 접속정보 하드코딩 | CLAUDE.md §1/§10. `.env`+환경변수로만 |
| 고객 모드 필드 숨김을 프론트에서만 처리 | CLAUDE.md §10. 서버 응답 자체에서 제외해야 함 |
| 요청받지 않은 기능/V2(자동입력·MCP 선제알림·알림봇) 선제 구현 | CLAUDE.md §1/§7 오버빌드 금지 |

## ⚠️ 제약·함정
- **ES 모듈이라 `file://`(더블클릭)으로는 앱이 안 뜬다.** 반드시 http 서빙: 루트에서 `python3 -m http.server 8000` → `localhost:8000/public/` 접속. (`npm start`도 동일)
- **git 커밋 서명**: 이 환경에서 서명 없는 커밋은 stop-hook이 Unverified로 지적. 조치: `git config user.email noreply@anthropic.com && git config user.name Claude` 후 `git commit --amend --no-edit --reset-author`. **이미 푸시된 커밋은 amend 말고 새 후속 커밋**으로.
- **push 권한**: 세션 초반 git 프록시·GitHub 연동이 읽기전용(403)이었다가 사용자가 쓰기 권한 부여 후 push 가능해짐. 안 되면 사용자에게 권한 확인 요청.
- **GitHub 접근**: 내장 `mcp__github__*` 은퇴. `gh api`(REST만, GraphQL 거부) 사용. 레포 스코프는 `dltjdwo0212pm/flow_enterprise-menu`만. **PR은 사용자가 명시 요청할 때만 생성.**
- **커밋 푸터**(이 세션): `Co-Authored-By: Claude Opus 4.8 <noreply@anthropic.com>` + `Claude-Session: https://claude.ai/code/session_01DShMk17TsXyZD6YnL676Ar`. 모델 식별자는 커밋/PR/코드 어디에도 넣지 말 것(채팅에서만).
- localStorage/sessionStorage 금지(CLAUDE.md §8) — 상태는 메모리/JSON.
- **아직 인증 없음**: 고객에게 URL 넘기지 말 것(CLAUDE.md §4 — "영업이 노트북으로 직접 보여주는 용도"까지만 안전).

## 📂 파일 맵
| 경로 | 설명 |
|---|---|
| `CLAUDE.md` | **작업 헌법**(규칙). 작업 전 필독 |
| `README.md` | 구조·실행·V2 DB 매핑(87~91줄)·보안 |
| `public/index.html` | 마크업 + ES 모듈 진입점(`<script type=module src=../src/app.js>`) |
| `public/assets.json` | 운영 데이터(현재 12 assets / 32 applications). API 응답과 동일 형태. 시드 원본 |
| `src/core.js` | 공유 상태·상수(`DATA`,`state`,`DEV_RATE=800`,`MODEL`)·DOM 헬퍼·토스트·confirm |
| `src/data.js` | `SAMPLE`(폴백), `normalize()`(서버형→내부 플랫형 매핑), `loadData()`(fetch→실패 시 SAMPLE) |
| `src/overview.js`·`catalog.js`·`proposal.js`·`modal.js`·`admin.js` | 렌더 단위 모듈 |
| `src/app.js` | 오케스트레이터(`renderAll`/`applyMode`/`enter`/이벤트 위임) |
| `src/styles.css` | 전체 스타일(원본 `<style>` 추출) |
| `build_assets.py` | `sheets/*.csv` → `public/assets.json` 생성(시드용) |
| `sheets/assets.csv`·`sheets/applications.csv` | 시드 CSV 원본 |
| `package.json` | 정적 서버 스크립트만(`start`/`serve`/`build:data`), 의존성 0 |

### 데이터 계약 (요약 — 상세·불변 규칙은 CLAUDE.md §3)
`{ generated_at, assets:[ Asset ] }`. Asset: `id`(int,PK), `feature_key`(CONSTANT_CASE,unique), `name_ko`, `name_en`, `category`, `tier`(std|resell|excl), `platforms[]`, `effort_mm`(num), `rev_est`(만원,추정), `source`(auto|manual), `is_new`(bool), `pm`, `tags[]`, `description`, `constraints`, `demo_url`, `wiki_url`, `applications[]`. application 항목: `{client_name, client_anon, applied_at, contract_ref}`. 스키마 변경 시 `normalize`(src/data.js) + `build_assets.py` + (추가될) 서버 직렬화를 **함께** 바꾼다.

## ❓ 미해결 질문 (사용자 확인 필요 — 1단계 착수 전 결정)
1. [확인 필요] `tier`/`source`를 Prisma **enum** vs String? (추천: enum)
2. [확인 필요] `platforms`를 `String[]` 배열 vs tags처럼 정규화 테이블? (README는 tags만 정규화 — 비대칭. 추천: 일단 `String[]`)
3. [확인 필요] `applied_at`을 String "YYYY-MM" vs DateTime? (추천: String, 현재 데이터가 "2024-11" 월 단위)
4. [확인 필요] `id` autoincrement + 시드에서 명시 id 세팅 후 시퀀스 `setval` 보정(2단계) vs 앱 지정 id? (추천: autoincrement + setval)
5. [확인 필요] API의 `generated_at` 소스 = `now()` vs `max(updated_at)`? (3단계에서 결정)
6. [확인 필요] `value_params` 테이블(DEV_RATE 등 계산 파라미터)을 지금 만들지, 보류할지? (현재 DEV_RATE는 프론트 상수. 추천: 보류)
- [확인 필요] (문서 정합) CLAUDE.md §4 66줄("익명화·모드 분리는 프론트 차단일 뿐 / 인증 없으므로=V2")·§6 84줄("시트 한 줄 입력")이 V1 인증·DB 도입과 부분 상충. 조정할지 사용자 확인 필요(현재 미반영).
