# 🎯 구현 계획: 모노레포 관리 최적화

이 계획서는 제안된 `architecture-best-practices.md`의 핵심 내용 중 가장 시급한 **1. 버전 동기화(Syncpack)**와 **2. 의존성 경계 설정(ESLint Boundaries)**을 실제 프로젝트에 적용하기 위한 상세 단계입니다.

## 🗂️ 목표
1. 워크스페이스 내 모든 패키지의 공통 의존성 버전을 강제 동기화 (`pnpm-workspace` 호환).
2. 패키지 간의 잘못된 임포트(Import) 참조를 ESLint 단계에서 원천 차단.

---

## 🛠️ 제안된 변경 내용 (Proposed Changes)

### 1단계: Syncpack 도입 (의존성 동기화)
Syncpack을 통해 워크스페이스 내 패키지들의 `package.json` 버전을 루트 설정 기준으로 일관성 있게 맞춥니다.
- **[MODIFY]** `package.json` (Root)
  - `devDependencies`에 `syncpack` 추가.
  - `scripts`에 `lint:packages` (syncpack lint), `fix:packages` (syncpack fix) 스크립트 추가.
- **[NEW]** `.syncpackrc` (Root)
  - 워크스페이스 내 모든 `package.json`을 검사하여 동일한 라이브러리(예: `react`, `typescript` 등)는 동일한 버전을 강제하도록 규칙(Rules) 정의.

### 2단계: ESLint 의존성 경계 설정 (Boundaries)
모노레포 내 패키지 간의 참조 방향을 엄격하게 제한합니다.
- **[MODIFY]** `package.json` (Root 또는 대상 패키지)
  - `eslint-plugin-boundaries` 패키지 설치.
- **[MODIFY]** `eslint.config.js` 또는 `.eslintrc.js` (존재하는 린트 설정 파일 확인 필요)
  - Boundaries 플러그인 규칙 추가.
  - 다음 규칙 제안:
    - `@ais/ui` -> 절대로 `@ais/db`나 `@ais/ai-engine`을 import 할 수 없음.
    - `packages/*` 간의 순환 참조 방지.

### 3단계: CI 파이프라인(선택적) 또는 기본 명령(Turbo) 연동
제대로 적용되었는지 강제하기 위해 파이프라인에 연결합니다.
- **[MODIFY]** `turbo.json`
  - `lint` 명령어의 파이프라인 대상에 의존성 린트 로직 포함.

---

## 🔍 다음 단계 (Actions for User Review)
> [!IMPORTANT]
> 1. 프로젝트 내에 기존 ESLint 설정 파일(`eslint.config.js` 또는 `.eslintrc.*`)이 루트에 있는지, 각 패키지에 나뉘어 있는지 확인이 필요합니다.
> 2. `Syncpack` 규칙을 설정할 때 특정 패키지만 예외로 둬야 하는 라이브러리 버전이 있다면 미리 말씀해 주시면 반영하겠습니다.

**진행 과정:**
이 계획서 내용이 괜찮으시다면, 먼저 프로젝트의 현재 ESLint 설정 상태를 확인(조회)한 뒤에 1단계와 2단계를 순차적으로 적용하는 스크립트와 파일 수정을 진행하겠습니다.
