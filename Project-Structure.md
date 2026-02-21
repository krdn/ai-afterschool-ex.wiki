# 🏗️ AI Afterschool: 프로젝트 구조 분석 보고서

이 문서는 `ai-afterschool-ex` 프로젝트의 전체 아키텍처와 디렉토리 구조를 분석한 문서입니다.

## 🌟 프로젝트 개요
이 프로젝트는 **Turborepo** 기반의 모노레포(Monorepo) 구조로 구성되어 있습니다. 프론트엔드 애플리케이션(Next.js)과 여러 도메인별 패키지가 분리되어 관리되며, **pnpm**을 패키지 매니저로 사용합니다. (Node.js >= 24)

---

## 📁 주요 디렉토리 구조

프로젝트는 크게 애플리케이션 서비스 계층인 `apps/`와 도메인/인프라/공통 로직을 담당하는 `packages/`로 나뉩니다.

### 1️⃣ 애플리케이션 (`apps/`)
최종적으로 사용자에게 배포되고 실행되는 웹 애플리케이션이 위치합니다.

#### `apps/web` (Next.js Application)
프론트엔드 및 API 라우트를 구동하는 메인 Next.js 웹 애플리케이션입니다.
- **주요 기술 스택**: Next.js 15 (App Router 방식), React 19, Tailwind CSS v4, Playwright (E2E 테스트)
- **주요 디렉토리**:
  - `src/app/[locale]/`: 다국어(i18n, next-intl)를 지원하는 메인 페이지 구조 라우팅 폴더.
  - `src/app/api/`: 백엔드 역할을 수행하는 API 라우트.
  - `src/components/`: 애플리케이션에서 사용하는 React UI 컴포넌트들.
  - `src/lib/`: 앱 내에서 사용되는 유틸리티 함수 모음.
  - `src/i18n/`, `src/messages/`: 다국어 처리 관련 설정 및 번역 파일.

---

### 2️⃣ 공통 패키지 (`packages/`)
웹 애플리케이션(`apps/web`)에서 가져다 쓰는 도메인별 기능, 데이터베이스 연동, 공통 UI 등을 독립적인 모듈로 분리해 두었습니다. 각각의 역할이 명확하게 나누어져 있어 코드의 재사용성과 유지보수성이 높습니다.

#### 🧠 코어 로직 & 도메인
- **`@ais/ai-engine`**: AI 모델 (Claude 등 다양한 제공자) 연동, 프롬프트 관리, 공급자 라우팅(Smart Routing), 사용량 추적 등 AI 핵심 코어 엔진.
- **`@ais/analysis`**: 학생의 학습 데이터나 AI의 응답 결과를 분석하는 비즈니스 로직.
- **`@ais/counseling`**: 학생 상담 기능 관련 핵심 로직과 모델.
- **`@ais/matching`**: 학생과 프로그램(혹은 멘토) 간의 매칭 알고리즘 및 규칙.
- **`@ais/report`**: 분석 결과나 상담 내용을 바탕으로 리포트(PDF 등)를 생성하는 로직. `@react-pdf/renderer` 사용.

#### 💾 인프라 & 데이터베이스
- **`@ais/db`**: Prisma ORM 기반의 데이터베이스 스키마 및 클라이언트 설정 공간.
  - `prisma/schema.prisma`: 전체 DB 구조 정의.
  - `prisma/migrations/`: DB 마이그레이션 히스토리.
  - `prisma/seed.ts`: 초기 데이터 셋업 스크립트.

#### 🎨 UI & 공통 유틸리티
- **`@ais/ui`**: 프로젝트 전반에서 공통으로 사용되는 디자인 시스템 및 UI 컴포넌트 모음. (Radix UI 기반일 가능성이 높음).
- **`@ais/shared`**: 프로젝트 전체에서 공통으로 사용되는 유틸리티, 타입 정의, 상수 모음.

---

## 🚀 파이프라인 및 설정 파일 (루트 디렉토리)

- **`turbo.json`**: Turborepo의 빌드, 린트, 테스트 파이프라인(Task) 의존성 및 캐싱 전략이 정의되어 있습니다. (예: `build`, `test:e2e`, `db:push` 등)
- **`pnpm-workspace.yaml`**: pnpm 워크스페이스 설정으로 `apps/*` 및 `packages/*` 환경을 모노레포로 인식하도록 설정합니다.
- **`docker-compose.prod.yml` / `docker-compose.test.yml`** (web 내): 운영과 테스트를 위한 Docker 컨테이너 오케스트레이션 설정 파일입니다.
- **`package.json`**: 전체 워크스페이스 수준의 스크립트(`turbo run dev`, `db:generate` 등)를 실행하는 명령어들이 있습니다.

---

## 👩‍💻 아키텍처 정리 포인트
1. **관심사의 분리**: DB 연결(`@ais/db`), UI 디자인 시스템(`@ais/ui`), AI 핵심 엔진(`@ais/ai-engine`), 사용자 인터페이스(`apps/web`)가 완벽히 독립적으로 패키징되어 결합도를 낮췄습니다.
2. **최신 스택 활용**: Next.js 15+, React 19, Tailwind 4 등 최신 프론트엔드 생태계와 Turborepo를 사용한 빠른 빌드/캐시 아키텍처를 적용하고 있습니다.
