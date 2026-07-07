# PRD — Internal Evaluation Manager
https://internal-eval-manager.vercel.app/today
> 한국지역난방공사 내부경영평가 예측·관리 도구
> 본 문서는 저장소의 **실제 구현 상태**(2026-07-07 기준, 커밋 `3f640a3`)를 반영한 최신 PRD다.
> 구현 이전 계획본은 `docs/ai-pioneer/PRD.md`에 역사적 기록으로 남아 있다.

---

## 1. 개요

### 1.1 한 줄 정의

HWPX 편람을 기준 원천으로 하는 본사 내부경영평가 지표 원장을 중심으로, 부서(처)·지사가 지표별 진행상태·입력내용·예상점수·마감을 함께 관리하고 예측·리포트하는 사내 웹 앱.

### 1.2 배경

내부경영평가 항목은 정부경영평가·고유업무평가·노력도·계량/비계량·가감점·보고서 제출·우선구매 실적·청렴/윤리/감사 등 범주가 많고, 편람 기준자료는 설명이 길다. 기존 현황표(엑셀)는 상태 기록에는 편하지만 담당자별 실행 관리, 예상점수 예측, 마감 추적에는 한계가 있다.

이 앱은 편람 기준의 지표 체계를 실행 가능한 업무 단위로 펼치고, 각 조직·담당자가 상태·입력내용·증빙·예상점수를 채워 나가며 총점과 위험을 예측하도록 돕는다.

### 1.3 포지셔닝

- 공식 평가제출시스템을 **대체하지 않는** 내부 예측·관리 도구다.
- Notion 같은 차분한 문서형 업무 화면을 지향하되, 담당자 관리에 맞는 정보 밀도를 유지한다.

---

## 2. 대상 사용자와 역할

### 2.1 사용자

- 각 조직(처/지사)의 평가 실무 담당자(주무)
- 평가 업무를 총괄·점검하는 관리자

### 2.2 역할 (구현 반영)

| 역할 | 코드값 | 권한 |
| --- | --- | --- |
| 총괄 관리자 | `admin` | 전체 조직 조회, 조직/사용자 관리, 지표 체계 업로드, 전체 항목 수정, 부서 비교, 변경 이력 조회 |
| 주무(담당자) | `assignee` | 자신이 속한 조직의 현황 조회·수정 |

> 초기 계획의 3역할(관리/업무/조회)은 실제로는 `admin` / `assignee` 2역할로 수렴했다. 접근 범위는 `persons.organization_id`를 기준으로 RLS가 강제한다.

---

## 3. 목표와 성공 기준

### 3.1 제품 목표

- 편람 기준 지표 체계를 조직·담당자가 실행 가능한 업무로 관리한다.
- 지표별 예상점수를 산정·집계해 총점을 예측하고 위험 항목을 조기에 드러낸다.
- 마감(기준시기/관리 기한)을 캘린더·오늘 할 일 관점에서 추적한다.
- 리포트(화면 인쇄, 엑셀, 캘린더)로 현황을 내보낸다.

### 3.2 성공 기준

- 로그인한 담당자가 자기 조직 지표 현황을 조회·수정하고, 그 값이 서버(Supabase)에 저장되어 다른 사용자도 같은 최신 현황을 본다.
- 예상점수·완료율·이행 필요 건수를 이해 가능한 기준으로 표시한다.
- 관리자가 여러 조직의 진행 현황을 비교하고 변경 이력을 확인한다.
- 마감 임박/초과 항목을 빠르게 찾는다.
- 확인되지 않은 산식은 자동 추정하지 않고 `needs_confirmation`으로 분리 표시한다.

---

## 4. 데이터 원천과 정책

### 4.1 원천 계층 (우선순위)

1. **HWPX 편람 / 지표정의서** — 지표 정의의 기준 원천 (governing source)
2. **구조화된 본사 지표 원장** — canonical catalog (`headquarters_indicators`, `indicator_tree_nodes`)
3. **현황 엑셀 워크북** — 입력/교차검증 링크·보조자료 (source of truth 아님)
4. **조직 실행 업무** — 원장 위의 실행 책임 레이어

### 4.2 확정 정책

- HWPX handbook governs — 편람이 지표 설계의 기준이다.
- Excel workbook is not the source of truth — 엑셀은 링크·보조자료다.
- 비계량 automatic scoring is excluded — 비계량은 담당자가 직접 가중점수를 입력한다.
- 검증된 산식만 계산하고, 확인 필요 산식은 추정하지 않는다.

---

## 5. 기능 요구사항 (구현 반영)

### 5.1 인증·계정

- Supabase Auth 기반 로그인/회원가입/로그아웃 (`signInAction`, `signUpAction`, `signOutAction`).
- 회원가입 시 활성 조직 중 소속을 선택한다.
- 로그인 식별자는 합성 이메일로 처리해 실제 개인 이메일을 저장하지 않는다.
- 최초 로그인 3단계 온보딩 투어를 제공한다.

### 5.2 오늘 할 일 (`/today`)

- 마감 임박(3일 이내)·초과·정상으로 분류된 오늘의 업무를 보여준다.
- 채점단위 마감을 홈 캘린더로 통합해 시각화한다.
- 직전 입력으로 이어가는 "resume-last-input" 배너를 제공한다.
- 항목별 "해당없음(면제)" 설정/해제, "변경 없음 확인" 처리를 지원한다.

### 5.3 항목/편람 (`/items`, `/items/[taskId]`)

- 전체 평가 항목 목록과 키워드 검색.
- 슬래시(`/`) 키 전역 지표 검색 팔레트.
- 상세 화면: 지표설명서(목적/평가내용/평가방법/증빙 요구사항), HWPX 위치, 엑셀 링크, score model, 실행항목, 변경 이력.
- 담당자·진행상태·관리 기한·증빙 메모/링크·입력내용·예상점수를 편집(`saveTaskAction`).
- 지표 트리 노드 단위의 점수 상세 입력(가점 건수 등 포함).

### 5.4 점수/통계 (`/scores`)

- 지표 체계(정부평가 `gov` + 자체평가 `unique`) 계층 롤업.
- 계산점수·수동 가중점수·hybrid·미확정(`needs_confirmation`) 영향을 분리 표시.
- `govMax/uniqueMax/totalMax`, `govExpected/uniqueExpected/totalExpected`, 가감점 범위(`adjustmentRanges`) 산출.

#### 점수 산정 모드 (7종)

| 모드 | 설명 |
| --- | --- |
| `formula_calculated` | 검증된 산식 기반 계산 (달성률 등 구조화 입력) |
| `manual_weighted_score` | 담당자 직접 가중점수 입력, 최대점수 범위 검증 |
| `submission_check` | 제출 여부·필수 증빙 점검(체크리스트) |
| `grade_scale` | 등급→점수 환산 |
| `capped_bonus` | 상한이 있는 가점 |
| `hybrid` | 위 구성요소를 중복 없이 합산 |
| `group_average` | 하위 노드 평균 |

### 5.5 리포트/내보내기 (`/report`)

- **화면 리포트**: 조직별 요약 시트, A4 인쇄 CSS, 인쇄 버튼.
- **엑셀 내보내기** (`GET /report/excel?org=<id>`): 원본 현황표 컬럼 레이아웃(`대분류·지표명·세부지표·배점·기준시기·담당자·진행상태·입력내용·근거자료·메모·최종수정일`)의 `.xlsx`. SheetJS(`xlsx`) 사용.
- **캘린더 내보내기** (`GET /report/calendar?org=<id>`): 마감 이벤트 `.ics`(RFC 5545). 종료·면제 항목 제외.
- 한글 파일명은 RFC 5987 `Content-Disposition`으로 처리.
- 리포트 데이터는 RLS 스코프로 조직 범위를 제한한다.

### 5.6 관리 설정 (`/admin`, `/admin/setup`, `/admin/indicator-upload`)

- **조직 관리**: 생성/수정/활성화. 조직 생성 시 `provision_organization_tasks` RPC로 업무 자동 생성.
- **사용자 관리**: 역할 변경(admin↔assignee), 소속 조직 변경, 비활성화.
- **전 부서 비교 보드**: 조직별 상태 분포 집계.
- **변경 이력 패널**: `task_change_logs` 조회, 항목/작성자 필터.
- **지표 체계 업로드**: 관리자 전용 엑셀 업로드로 조직·지표 트리(노드 계층)·배정을 파싱해 적재(`uploadIndicatorWorkbookAction`).
- **관리자 데이터 상태**: HWPX source manifest, workbook linkage, catalog parity, verified/needs-confirmation 산식 수, 실행항목 수 표시.

### 5.7 공통 UI

- 상단 내비게이션(오늘 할 일 · 항목/편람 · 점수/통계 · 리포트 · 관리 설정), 현재 주기·조직·사용자·역할·로그아웃 노출.
- 다크 모드 및 밀도(density) 토글.
- shadcn/ui 기반 도메인 컴포넌트(Card, Button, Badge, Table, Separator 등, `components/app/` 60+).
- 상태 배지: 시기 미도래 · 이행 필요 · 이행 중 · 종료 · 해당없음.
- 절제된 마이크로 인터랙션(저장 성공, 행 완료), reduced-motion 대응.

---

## 6. 데이터 모델 (실제 스키마)

Supabase Postgres, 13개 마이그레이션. 주요 테이블:

| 테이블 | 역할 |
| --- | --- |
| `organizations` | 처/지사 정의 (`kind`: 처 \| 지사) |
| `persons` | 사용자, 역할(`admin`/`assignee`), 소속 조직 |
| `evaluation_cycles` | 연도별 평가 주기 |
| `evaluation_items` | (레거시) 평가 항목 정의 |
| `organization_tasks` | 조직별 업무 인스턴스(상태·담당자·기한·증빙·점수) |
| `task_change_logs` | 변경 이력(감사 추적) |
| `headquarters_indicators` | 승인된 본사 지표 원장 |
| `indicator_explanations` | 목적·평가방법·증빙 요구사항 |
| `indicator_source_references` | 편람 PDF·워크북·manifest 링크 |
| `indicator_tree_nodes` | 지표 계층(소지표→평가항목→세부항목→가점) |
| `indicator_node_assignments` | 조직별 노드 배정 |
| `indicator_node_inputs` | 조직별 입력(예상점수·가점 건수·진행상태) |
| `score_models` / `score_inputs` | 점수 산정 정의·입력값 |
| `organization_indicator_exemptions` | 조직별 "해당없음" 면제 |
| `source_files` | 편람 PDF·워크북·명단 자료 |
| `indicator_package_registry` | 버전별 지표 패키지 스냅샷 |

### 6.1 권한(RLS) 요약

- 보안 함수: `current_person_id()`, `current_person_role()`, `current_person_organization_id()`.
- 조회: 관리자 전체 / 담당자 자기 조직.
- 수정: 관리자 INSERT, 담당자 자기 조직 `organization_tasks` UPDATE.
- 변경 로깅: `log_organization_task_update()` 트리거.

---

## 7. 비범위 (현재 제외)

- 인터랙티브 캘린더 편집 UI(캘린더는 홈 시각화 + `.ics` 내보내기까지).
- 파일 첨부형 증빙 관리(텍스트 메모·링크까지만; Storage 확장 후보).
- 공식 승인/반려 워크플로.
- 이메일 알림/리마인더.
- 실시간 협업(WebSocket/LiveQuery).
- 확인되지 않은 항목별 산식 자동 추정.
- 사내 SSO, 2단계 인증(이메일/비밀번호 우선, SSO는 후순위 교체 대상).

---

## 8. 기술 스택

- **프론트/서버**: Next.js 16 App Router, React 19, Server Actions, Route Handlers.
- **백엔드**: Supabase (Auth + Postgres + RLS), Server Action 경계로 보호 작업 처리(별도 Node 백엔드 없음).
- **스타일**: TailwindCSS 4, shadcn/ui, lucide-react.
- **검증/유틸**: Zod(스키마 검증), SheetJS `xlsx`(엑셀).
- **품질**: Biome(lint/format), Vitest(테스트), Playwright.
- **배포 목표**: Vercel + Supabase Cloud.

---

## 9. 품질·검증

- `pnpm exec tsc --noEmit`, `pnpm lint`, `pnpm test`, `pnpm build`.
- 도메인 계약 검증: `verify:indicator-contract`, `verify:score-structure`, `verify:source-parity`, `verify:hierarchy-mapping`, `verify:production-readiness`.
- 테스트: RLS 매트릭스, catalog bootstrap, 도메인 점수 로직, task validation.
- 편람 발췌 추출/검증 스크립트(`extract:handbook-excerpts`, `build:handbook-excerpt`, `verify:handbook-excerpt`).

---

## 10. 보안·개인정보

- 승인된 담당자 실명은 내부 운영 데이터에 사용 가능.
- 인증 secret·DB URL·API key·token은 프론트 코드·문서·로그에 기록하지 않는다.
- 로그인 식별자는 합성 이메일로 처리해 실제 개인 이메일 저장을 피한다.
- `SUPABASE_SERVICE_ROLE_KEY`는 서버 전용 secret으로만 다룬다.
- 사외 웹 사용 시 내부자료·실명을 Supabase Cloud에 저장하는 조직 보안 승인이 선행되어야 한다.

---

## 11. 남은 결정·위험

- source-backed catalog 후보 54개 전체의 운영 DB 로딩 여부는 관리자 catalog parity로 확인 필요.
- 확인 필요(`needs_confirmation`) 산식의 담당 검토·확정 절차와 확정일.
- live 배포(Vercel/Supabase Cloud) 및 Auth 사용자–`persons.user_id` 연결, live RLS 검증은 credentials 준비 후 별도 evidence 필요.
- 운영 도메인·접근 허용 범위·Supabase restore 보관 정책 확정 전.
- 모바일 반응형 최적화는 데스크톱 우선 상태.
