# Changelog

이 프로젝트의 주목할 만한 변경은 이 파일에 기록합니다. 형식은
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/)를 따르고, 버전은
[SemVer](https://semver.org/)와 `package.json`을 따릅니다.

## [0.4.10] - 2027-01-02

24시간 배포 대기 기간이 지난 보안·의존성 업데이트를 반영한 패치 릴리스입니다.
기존 지원 런타임과 화면 동작을 유지하는 유지보수 변경으로 patch를 올렸습니다.

### Changed

- `lucide-react` 1.98.0과 24시간 배포 대기 조건을 충족하는 전이 의존성(`@tanstack/solid-virtual`
  3.14.7, `@tanstack/virtual-core` 3.22.5, `electron-to-chromium` 1.5.518, `ignore` 7.0.19,
  `lru-cache` 11.6.9, `node-releases` 2.0.72)을 갱신했습니다.
- `@types/node` 22.x와 TypeScript 6.0.x / `typescript-native` 7.1.2 호환성은 유지합니다.

### Security

- 24시간 배포 대기 정책을 준수하며 TanStack Router 경로의 `seroval`을 1.9.13으로
  갱신했습니다(`solid-js`용 1.6.12 유지).
  ([GHSA-92vp-wvf4-2vcc](https://github.com/advisories/GHSA-92vp-wvf4-2vcc),
  [GHSA-3hrr-qh9p-7pq9](https://github.com/advisories/GHSA-3hrr-qh9p-7pq9))
- `minimatch` 보안 오버라이드를 11.0.33으로, `@isaacs/nonrecursive-glob-match`를 1.1.15로
  갱신했습니다.
  ([GHSA-58cg-cf7x-xrp8](https://github.com/advisories/GHSA-58cg-cf7x-xrp8))
- `braces@3.0.3` 방어 패치와 보안 회귀 검사를 유지하고 개발 의존성을 포함한 보안 감사 경고
  0건을 확인했습니다.

## [0.4.9] - 2027-01-01

12월·1월 누적 의존성·보안·SEED 툴링 유지보수 변경을 반영한 패치 릴리스입니다.
기존 지원 런타임과 화면 동작을 유지하는 유지보수 변경으로 patch를 올렸습니다.

### Changed

- SEED CSS 3.7.1·React 3.6.2를 적용하고 토큰 카탈로그·생성 룰·오프라인 문서 및 공식
  `seed-design` 스킬을 동기화했습니다.
- 개발·CI 환경을 Node 22.24.0(`.nvmrc`), pnpm 12.31.0(`package.json`·`README.md`),
  `actions/setup-node` v7.2.0(커밋 SHA 고정)으로 갱신했습니다.
- TanStack Query 5.109.0·Router 1.172.1·Devtools, `i18next` 27.2.17, `react-i18next` 18.0.5,
  `lucide-react` 1.97.0, `zustand` 5.1.1을 갱신했습니다.
- Vite 8.4.6, `@vitejs/plugin-react` 6.4.0, Playwright 1.66.1, `jsdom` 31.3.0, ESLint 10.17.0,
  `typescript-eslint` 8.79.0, Prettier 3.10.3, `@trivago/prettier-plugin-sort-imports` 7.0.0,
  `tsx` 4.23.18, `typescript-native` 7.1.2를 적용했습니다.
- `steiger` 0.11.1과 `@feature-sliced/steiger-plugin` 0.10.0을 갱신하고 `pnpm-workspace.yaml`의
  `packageExtensions` 키를 동기화했습니다. `@types/node` 22.x와 TypeScript 6.0.x API 호환성은
  유지합니다.

### Security

- 24시간 배포 대기 정책을 준수하며 `minimatch` 보안 오버라이드를 11.0.31로,
  `@isaacs/nonrecursive-glob-match`를 1.1.14로 갱신했습니다.
  ([GHSA-g3hv-75wg-m249](https://github.com/advisories/GHSA-g3hv-75wg-m249))
- TanStack Router 경로의 `seroval` 1.9.12·`seroval-plugins` 1.9.4(`solid-js`용 1.6.12 유지)와
  `js-yaml` 5.6.2를 적용했습니다.
- `braces@3.0.3` 방어 패치와 보안 회귀 검사를 유지하고 개발 의존성을 포함한 보안 감사 경고
  0건을 확인했습니다.

## [0.4.8] - 2026-12-02

### Changed

- 24시간 배포 대기 기간을 지난 lucide-react 1.85.0, minimatch 11.0.10,
  electron-to-chromium 1.5.496, enhanced-resolve 5.27.1, isbot 5.2.5를 적용했습니다.
- TanStack Router 경로의 seroval을 1.8.3으로, Clack 1.x 경로의 sisteransi를 2.0.1로
  갱신했습니다. Solid와 Clack 0.x가 요구하는 기존 버전도 잠금 파일에 함께 유지합니다.

## [0.4.7] - 2026-12-01

### Changed

- SEED React·CSS 3.5.0과 Tailwind 테마 3.3.0을 적용하고 토큰 목록과 오프라인 문서를 갱신했습니다.
- 개발 환경을 Node 22.23.5와 pnpm 12.25.1로 갱신했습니다. Vite 8.4.0, Vitest 5.1.2,
  Playwright 1.65.1과 jest-dom 8.0.0을 적용했습니다.
- 네이티브 `tsc` 7.0.2와 플러그인용 TypeScript 6 API를 유지하고, Steiger에서 사용하는
  tsconfck에는 호환되는 TypeScript 5를 연결했습니다.

### Fixed

- Windows에서 배치 파일 실행 시 발생하는 명령 주입 취약점을 해결하기 위해
  `cross-spawn`을 7.1.2로 갱신했습니다. [GHSA-ghv9-86vm-4v8m](https://github.com/advisories/GHSA-ghv9-86vm-4v8m)
- 반응형 계정 메뉴에서 Escape를 빠르게 눌러도 메뉴를 연 버튼으로 키보드 포커스가 돌아옵니다.

## [0.4.6] - 2026-11-14

대기 중이던 나머지 의존성을 함께 갱신하고 번역·테스트 환경의 새 메이저 버전과
기존 화면 동작의 호환성을 확인했습니다. 유지보수 변경으로 patch를 올렸습니다.

### Changed

- Vite 8.3.8, Vitest 5.1.0, Playwright 1.65.0, Tailwind 4.3.5와 React 빌드 플러그인 갱신
- i18next 27.1.1·react-i18next 18.0.1을 함께 갱신하고 기존 언어 선택·보간 타입 검증 유지
- jsdom 31.0.0으로 테스트 환경을 갱신하고 메뉴 포커스·언어 전환·폼 동작 호환성 확인
- Zustand 5.1.0, Lucide, Router 개발 도구, FSD·ESLint·포맷 도구의 나머지 업데이트 반영
- 최소 지원 런타임에 맞춰 Node 타입 22를 유지하고 그 외 직접 의존성의 대기 업데이트 정리
- 개발 의존성을 포함한 보안 감사 경고 0건 유지

## [0.4.5] - 2026-11-13

의존성을 갱신하고 개발 도구의 glob 패턴 증폭 취약점을 수정했습니다.
기존 Node 지원 범위와 화면 동작을 유지하는 유지보수 변경으로 patch를 올렸습니다.

### Changed

- SEED CSS·React 3.3.0, Tailwind 테마 3.1.0, CLI 1.7.4로 갱신하고 토큰·캐시 문서 동기화
- TanStack Query 5.107.1, Router·개발 도구, react-i18next 17.1.13과 FSD 검사 도구 갱신
- pnpm 설치 액션을 6.1.1로 갱신하고 커밋 SHA 고정 유지
- 최소 지원 환경인 Node 22에 타입을 맞추고 Dependabot의 Node 타입 메이저 자동 갱신 제외

### Security

- 개발 도구가 사용하는 minimatch 9.0.9·10.2.6을 수정판 11.0.1로 연결하여 패턴 증폭 취약점 해결
  ([GHSA-g3hv-75wg-m249](https://github.com/advisories/GHSA-g3hv-75wg-m249))
- 소비 패키지 5개 경로의 일반 glob 동작과 악성 입력 처리 회귀 검사 추가
- upstream 수정이 반영된 Handlebars의 임시 버전 강제 설정 제거
- 개발 의존성을 포함한 보안 감사 경고 0건 확인
- 철회된 braces advisory 상태를 문서에 반영하고 기존 방어 패치와 회귀 검사 유지

## [0.4.4] - 2026-10-21

개발 도구의 간접 의존성에 남아 있던 중첩 패턴 취약점을 로컬 패치로 차단했습니다.
보안 수정과 회귀 검사만 포함하여 patch로 올렸습니다.

### Security

- `braces@3.0.3`의 과도한 중첩 입력으로 인한 스택 고갈을 막도록 구조 깊이를 256단계로 제한
  ([GHSA-vfj7-8cjw-p6xm](https://github.com/advisories/GHSA-vfj7-8cjw-p6xm))
- 문자열 파싱과 직접 AST 처리에 제한을 적용하고, 확장 처리의 순환 부모 참조도 차단
- 모든 간접 의존 경로에 패치를 적용하고 경계값·악성 입력·정상 동작 회귀 검사 23개를 CI에 추가
- 프로덕션 의존성 보안 감사 경고 0개 확인

### Known issues

- `pnpm audit`는 로컬 패치를 인식하지 못하므로 동일한 `braces` 경고 1개를 계속 표시합니다.
  재현된 취약 경로는 차단했으며 경고 무시 설정은 추가하지 않았습니다. 공식 수정판으로 전환하는
  절차와 패치 범위는 [패치 문서](patches/README.md)에 기록했습니다.

## [0.4.3] - 2026-10-21

의존성과 개발 환경을 갱신하고 공개된 보안 수정 사항을 반영했습니다.
직전 릴리스 이후 유지보수 변경만 포함하여 patch로 올렸습니다.

### Changed

- SEED CSS 3.0.3·Tailwind 테마 3.0.2·CLI 1.7.2로 갱신하고 토큰·캐시 문서 동기화
- React 19.3.1, TanStack Query·Router, 번역·아이콘 패키지와 개발 도구 갱신
- pnpm 12.14.0과 Node 22.23.3으로 개발·CI 실행 환경을 갱신하고 기존 Node 지원 범위 유지
- GitHub Actions를 최신 안정 버전으로 갱신하고 커밋 SHA 고정 유지

### Security

- `handlebars`, `source-map-js`, `seroval`, `shell-quote`, Vite·`launch-editor` 보안 수정 반영
- 개발 의존성을 포함한 보안 감사 경고를 14건에서 1건으로 줄이고 프로덕션 의존성은 0건 확인

### Known issues

- 개발 도구의 간접 의존성 `braces` 3.0.3에 높은 심각도의 서비스 거부 취약점 1건이
  남아 있습니다. 2026-10-21 기준 수정 버전이 공개되지 않았습니다.
  ([GHSA-vfj7-8cjw-p6xm](https://github.com/advisories/GHSA-vfj7-8cjw-p6xm))

## [0.4.2] - 2026-10-02

SEED 3에 맞춰 공통 UI를 갱신하고, 설치·빌드·테스트 환경을 최신 지원 버전으로
정리했습니다. 직전 릴리스 이후 변경이 의존성 갱신과 내부 호환성 개선에 해당하여 patch로
올렸습니다.

### Changed

- SEED CSS·React 3.0.0과 Tailwind 테마 3.0.1로 갱신하고 토큰 카탈로그·캐시 문서 동기화
- AlertDialog·Chip·List를 SEED 3 API에 맞추고 Badge 스니펫을 통한 공통 Tag 구성으로 정리
- React 19.3, TanStack Query·Router, 번역·아이콘 패키지와 개발 도구 의존성 갱신
- pnpm 12.8.1로 설치 버전을 통일하고 GitHub 의존성 분석이 가능한 단일 문서 lockfile 유지
- TypeScript 7 네이티브 컴파일러를 도입하고 플러그인용 TypeScript 6 API 호환성 유지
- Vitest 5로 전환하고 타입 설정·테스트 도구·CI의 pnpm 설치 액션 갱신

### Security

- `fast-uri` 3.1.8을 반영하여 기존 릴리스의 Dependabot 보안 경고 수정

## [0.4.1] - 2026-09-09

상품 입력 검증과 조회 요청의 취소 처리를 수정하고, 데이터 접근 구조와 개발 환경을
정리했습니다. 오류 수정·내부 개선·의존성 갱신에 해당하여 patch로 올렸습니다.

### Fixed

- 글자 수 표시와 검증 기준을 통일하여 이모지·조합형 한글을 포함한 40자 제목도 등록 가능
- 언어를 변경하면 이미 표시된 상품 입력 오류도 선택한 언어로 즉시 갱신
- 상품 쿼리 취소를 실제 통신에 전달하고, 페이지 재방문 시 진행 중인 조회와 캐시를 재사용
- README의 pnpm 설치 안내를 실제 필수 버전 11.23.0과 일치시킴

### Changed

- 상품의 HTTP 저장소·메모리 저장소·인터페이스·데모 데이터를 분리
- 상품 폼의 검증 규칙과 화면 표시를 분리하고 로그인·단계별 폼의 이메일 검사를 공통화
- pnpm 11.23.0 및 React·SEED·TanStack·개발 도구 의존성을 갱신하고 SEED 메타데이터 동기화
- Dependabot 커밋 제목을 저장소의 Conventional Commits 규칙에 맞춤

### Added

- 입력 오류 언어 전환, 유니코드 제목 길이, 요청 취소·재방문에 대한 회귀 테스트 8개
- 프로젝트 구조 점검 결과와 제품화 시 후속 연동 과제를 담은 문서

### Security

- `js-yaml` 4.3.2 갱신으로 빈 YAML 병합 자료의 과도한 CPU 사용 문제 수정
  ([CVE-2026-84375](https://github.com/advisories/GHSA-2883-xcg3-v3hh))
- `fast-uri` 3.1.6 갱신을 포함하여 URL 정규화 관련 알려진 취약점 수정 반영
- GitHub Actions를 커밋 SHA로 고정하고 패키지 빌드 스크립트 허용 범위를 명시
- 취약점의 비공개 제보 경로와 지원 버전을 안내하는 보안 정책 문서

## [0.4.0] - 2026-08-11

예제 화면을 실제 사용자 흐름으로 연결하고, 세션·상품 데이터 경계와 브라우저 검증을
보강했습니다. `feat` 커밋이 있어 minor로 올렸습니다.

### Added

- 접근 가능한 대시보드·다단계 폼·로그인·프로필 예제 화면과 보호 라우트
- 실제 세션 상태를 공유하는 로그인·로그아웃과 반응형 계정 메뉴
- Memory/HTTP 상품 저장소 경계, 상태별 HTTP 오류, 상품 상세 라우트 fallback
- 320·480·768·1280·1440px Playwright 브라우저 스모크와 핵심 사용자 흐름
- fresh clone에서도 동작하는 의존성 없는 bootstrap과 릴리스 계약 검증
- SEED·TanStack·GitHub Actions를 묶어 관리하는 Dependabot 설정
- README에서 완성된 셸을 바로 확인할 수 있는 대표 스크린샷

### Changed

- 프로필 정보와 계정 동작을 데스크톱 사이드 네비 하단과 모바일 헤더에 배치
- 화면 모드를 시스템·라이트·다크 3상태로 선택하고 OS 변경을 즉시 반영
- QueryClient를 라우터 context로 주입하고 생성 상품을 상세 캐시에 즉시 반영

### Fixed

- 로그아웃 유지·로그인 상태 저장과 프로필·상품 등록 접근 제어의 불일치
- 상품 상세의 도달 불가능한 로딩·404·서버 오류 UI와 요청 취소 전달
- 테마 초기 깜빡임, 모바일 메뉴 Escape 포커스 복원, 알림 닫기 레이블
- stale route tree, 릴리스 선행 검증, pnpm 버전이 누락되던 검증 계약

## [0.3.0] - 2026-08-10

앱 셸을 SEED Contents Layout에 맞추고, 헤더·사이드 네비·푸터로 탐색 영역을
나눴습니다. `feat` 커밋이 있어 minor로 올렸습니다.

### Added

- md 이상에서 노출되는 Side Navigation과, md 미만에서 헤더로 접히는 모바일 메뉴
- SEED `block:footer-01` 기반 앱 푸터 (공개 GitHub 저장소 링크)
- Query·Router를 하나의 TanStack Devtools 셸에 모은 개발 도구
- `layout="iconOnly"` 자식이 SEED `Icon` 래퍼인지 검사하는 ESLint 규칙

### Changed

- Contents Layout 셸을 커머스 상한(1280px)과 breakpoint 마진·거터에 맞춤
- 언어·색상 모드 전환을 설정 페이지가 아니라 헤더로 이동
- Lucide 아이콘을 `Icon*` 카탈로그로 모아 직접 `lucide-react` import를 금지
- 상품 목록을 `1 / md:2 / lg:3` 반응형 그리드로 표시

## [0.2.0] - 2026-08-07

`develop`에 쌓인 통합·락인·에이전트 워크플로 변경의 첫 릴리스입니다. `feat` 커밋이 있어
minor로 올렸습니다.

### Added

- `config/brand.config.json`으로 제품 brand 색을 고정하고 `pnpm brand:sync`로
  `global.css`에 반영
- `develop` 통합 브랜치와 에이전트 주도 커밋·PR·리뷰 루프 (훅·커맨드·문서)
- `env/` 기반 Vite 환경변수 (`VITE_*`)와 `config/`로 모은 툴링 설정
- `main` 머지 시 `v*` 태그와 GitHub Release를 만드는 `release` 워크플로

### Changed

- 앱 아이콘을 `lucide-react`로 통일하고 Karrot/Daangn 아이콘 패키지를 금지
- `pnpm verify`를 CI와 동일한 단계로 맞춤

### Fixed

- Cursor MCP가 데스크톱 PATH에서 Node를 못 찾는 문제를 `.cursor/mcp-node.sh`로 해결
- MCP transport 선언과 seed-docs 룰이 실제 도구 표면에 맞도록 수정

### Removed

- 사용하지 않던 seed-figma MCP 서버 선언

## [0.1.0] - 2026-08-07

초기 스타터: Vite + React + TypeScript, SEED 락인, Feature-Sliced Design, i18n, AI 툴링.
