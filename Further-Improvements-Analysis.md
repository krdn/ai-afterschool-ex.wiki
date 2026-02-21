# 🚀 AI Afterschool: 2차 모노레포 아키텍처 개선안 (심화)

앞서 1차적으로 의존성 동기화와 패키지 참조 경계 설정을 완료했습니다. 이어서 프로젝트의 전반적인 구조, CI 코드, Docker 설정 등을 상세 분석한 결과, **CI/CD 파이프라인과 자동화 측면**에서 큰 유지보수 이득을 얻을 수 있는 추가 작업들을 제안해 드립니다.

## 🛠️ 발견된 개선 영역

### 1. CI 파이프라인(GitHub Actions) 내 Turborepo 캐시 부재
현재 `.github/workflows/ci.yml` 파일을 보면 `pnpm build`, `pnpm lint`, `pnpm test` 등을 실행하고 있지만, GitHub Actions 워크플로우 간에 **Turborepo 파일 시스템 캐시를 공유하는 설정이 누락**되어 있습니다.
- **문제점**: PR이 올라오거나 Push될 때마다 코드가 변경되지 않은 패키지도 처음부터 무조건 다시 빌드/린트하게 되어 CI 대기 시간과 서버 리소스가 크게 낭비됩니다.
- **해결책**: `dtinth/setup-github-actions-caching-for-turbo` 같은 Action을 추가하여, 성공한 빌드의 `.turbo` 캐시를 저장하고 다음 CI 실행 시 변경되지 않은 부분은 수 초 만에 통과하도록 가속해야 합니다.

### 2. 컴포넌트 강제 린팅 규칙 (ESLint)
프로젝트 규모가 커지면서 `ui` 패키지와 `web` 애플리케이션의 린트가 파편화될 수 있습니다.
- **해결책**: Next.js 기본 린터 외에도, `@team-teanpm/eslint-plugin-strict-dependencies` 나 `eslint-plugin-import-access` 등을 도입해 특정 폴더 내의 파일(특히 DB나 AI 민감 코드)이 외부 앱으로 노출되지 않도록(Public vs Internal API 분리) 보안 경계를 추가해볼 수 있습니다. (현재 Boundaries로 일부 해소되었으나 도메인 캡슐화 관점에서 추가 구성 가능)

### 3. Dockerfile 내 Next.js `standalone` 출력 보완
현재 `apps/web/Dockerfile`에 `turbo prune`이 이미 잘 적용되어 있습니다. 매우 훌륭한 패턴입니다! 하지만 한 가지 사소한 점이 있습니다.
- **확인 필요**: `apps/web/next.config.ts` 파일이 존재하지 않아 확인하지 못했지만(`next.config.cjs`나 `mjs`일 수 있음), Next.js의 `output: "standalone"` 속성이 실제로 켜져 있어야 Dockerfile의 `COPY --from=builder /app/apps/web/.next/standalone ./` 부분이 정상 작동합니다. 없다면 빌드 후 이미지가 정상 구동하지 않습니다.

### 4. Prisma 클라이언트 생성 중복 (Dockerfile)
Dockerfile 44번째 라인을 보면 `@ais/db`와 `@ais/web`에서 각각 Prisma 클라이언트를 생성합니다 (`npx prisma generate`). 
- **문제점**: Prisma Client가 두 번 생성되어 타입 충돌이나 중복이 발생할 여지가 있습니다.
- **해결책**: 일반적으로 모노레포 환경에서는 `@ais/db` 내부에서만 Prisma Client를 생성하고(output 위치 통일), 애플리케이션(`web`, `ai-engine` 등)은 `@ais/db`를 직접 import해서 데이터베이스 인터페이스를 가져오는(Single Source) 구조를 갖추는 것이 유지보수와 메모리 관리에 효율적입니다.

---

## 🎯 다음 진행 권장 Action (Next Steps)

가장 추천드리는 것은 **1번(CI 속도 최적화: Turbo 캐시 적용)**과 **4번(Prisma Client 구동 방식 최적화)**입니다. 

이 추가 작업들을 진행하길 원하시는지, 혹은 먼저 개발 서버 구축 등 다른 비즈니스 로직에 집중하실지 의견을 부탁드립니다!
