# 01. 전체 구조 (아키텍처 개요)

> 설명 기준 커밋: `77208aa3fa` (2026-12-17 커밋) · 작성일: 2026-12-17
> 이 문서는 개발자용 구조 설명입니다. 경로는 저장소 루트 기준이며 줄 번호는 쓰지 않습니다.
> 표기: [확인] 코드를 직접 읽어 확인 · [코드 추론] 이름·구조·임포트로 판단 · [미확인] 확인 못 함

이 문서는 저장소 전체 지도입니다. 가장 먼저 알아야 할 것은 4절의 "Orca 유래 vs Loupist 고유" 기준표입니다. 이 저장소는 Orca 전체 위에 투자 기능이 얹힌 구조이고, 저장소의 README는 투자 기능만 설명하기 때문입니다.

## 1. 한눈에 보기

- Loupist는 Orca(`stablyai/orca`)의 포크에 투자 기능(World, Lens, Native Charts, Chart Script, My code, Portfolio, Watchlist)을 더한 Electron 데스크톱 앱입니다 [확인: `README.md` 마지막 문단 "Loupist is a fork of Orca", `AGENTS.md` 첫 문단, `package.json`의 `contributors`].
- 터미널, worktree, 에이전트 실행, Native Chat, Bots, Automations, orchestration 같은 바탕 기능은 Orca에서 물려받은 코드입니다. 투자 기능은 `loupist`·`investment` 이름이 붙은 폴더에 모여 있습니다(4절).
- 패키지 이름 `loupist`, 버전 `0.3.0`, 설명 "Local investment research and multi-agent workspace", 앱 ID `ai.loupist.desktop` [확인: `package.json`, `src/shared/app-lifecycle/identity/loupist-product.json`]. 실행 파일(`bin`)은 `loupist`(CLI)와 개발용 `loupist-dev`입니다.
- 0.2.x와 0.3.0은 구조가 다릅니다. `README.md`의 "Coming from v0.2.x"에 따르면 0.3.0은 새 `loupist-desktop` 프로필로 시작하고, 0.2.x의 `~/.loupist` 데이터는 그대로 남으며 자동 가져오기가 없습니다 [확인]. 0.2.x가 Tauri 앱이었다는 것은 원격 브랜치 이름(`legacy-tauri-v0.2`, `src-tauri`가 들어간 dependabot 브랜치)에서 읽은 것이며 그 브랜치의 내용은 읽지 않았습니다 [코드 추론]. 0.2.x 시절의 글이나 자료는 이 문서의 구조와 맞지 않을 수 있습니다.
- 제품 설정 파일 `loupist-product.json`에서 일부 기능이 꺼져 있습니다 [확인].

| 설정 | 값 | 뜻 |
| --- | --- | --- |
| `nativeLaunchEnabled` | `true` | 로컬 실행 허용 |
| `globalCliEnabled` | `true` | 전역 `loupist` CLI 허용 |
| `mobileCompanionEnabled` | `false` | 모바일 동반 앱 꺼짐 |
| `updatesEnabled` | `false` | 앱 안 업데이트 꺼짐(`README.md`도 "The built-in updater is disabled") |
| `desktopServeEnabled` | `false` | 데스크톱 serve 모드 꺼짐 |
| `hostedServicesEnabled` | `false` | 호스팅 서비스 꺼짐 |

근거:
- `README.md`
- `AGENTS.md`
- `package.json`
- `src/shared/app-lifecycle/identity/loupist-product.json`

## 2. 기술 스택

| 영역 | 내용 | 확인 수준 |
| --- | --- | --- |
| 앱 셸 | Electron 45.6.1, electron-vite ^6.0.0, Vite ^8.4.2, electron-builder 26.15.3. 빌드 설정은 `electron.vite.config.ts`(보조 플러그인은 `config/build-plugins/`)와 `config/electron-builder.config.cjs` | [확인] |
| 언어 | TypeScript ^7.0.2(앱 대부분). Rust: `crates/loupist-knowledge`(edition 2021, `rusqlite` 0.41 bundled), `native/loupist-knowledge-node`(`crate-type = ["staticlib"]`), 그 밖의 Orca 도우미 일부(`native/orca-terminal-host`, `native/orca-sidecar`, `native/windows-cli-launcher`에 `.rs` 파일). C: `native/loupist-knowledge-node/addon.c`, `native/provider-exec`, `native/journal-file-lock`. Swift: `native/menu-bar-macos`(`.swift` 1개) | [확인: 파일 확장자 집계] macOS 도우미 전체가 Swift인지는 [코드 추론] |
| 렌더러 | React ~19.3.1, zustand ^5.1.0, Tailwind ^4.3.5, shadcn 방식 UI(`components.json`의 style `new-york-v4`, 컴포넌트는 `src/renderer/src/components/ui/`), Monaco(`monaco-editor` ^0.55.1), TipTap(`@tiptap/react` 3.31.3), xterm(`@xterm/xterm` 6.1.0-beta.340) | [확인] |
| 검증 도구 | Vitest 5.1.2, Playwright(`@playwright/test` ^1.66.0, `playwright-core` 1.66.0), oxlint ^1.97.0, oxfmt ^0.82.0, ast-grep(`@ast-grep/cli` 0.51.3), 다수의 "ratchet" 검사 스크립트(`package.json`의 `check:ratchets` 등) | [확인] |
| 패키지 관리 | `packageManager`가 pnpm@12.18.0으로 고정, `engines.node`는 `"24"`, `bun` 1.4.5가 devDependency(`config/.bun-version` 파일도 있음) | [확인] |
| pnpm 워크스페이스 | `pnpm-workspace.yaml`의 `packages`는 `native/windows-notifications`, `native/windows-registry`, `native/windows-security`와 `src/packages/` 아래 전체, 네 줄. `mobile`과 `cloud`는 별도 워크스페이스라 여기서 제외됨 | [확인] |
| Node 대상 | 서버·워커·패키지 의존성은 Node 24. 호환 런처와 CLI는 Node 18 대상, WSL 게스트와 호스트 탐색은 최소 Node 18 | [확인: `docs/development.md`] |
| 데이터 저장 | SQLite 두 갈래. ① Knowledge(World/Lens의 사실 저장소): Rust `rusqlite`가 `knowledge-v1.sqlite`를 엶. ② 그 밖의 프로필 데이터: `src/main/loupist/storage/`의 워커가 `src/main/sqlite/`의 동기 DB 래퍼(`sync-database`)로 엶 | ①은 [확인]. ②의 실제 SQLite 드라이버는 래퍼 안에서 정해지며 읽지 않음 [미확인] |
| CLI | `src/cli/`가 `out/cli/index.js`로 빌드되고 실행 이름은 `loupist`(개발용 `loupist-dev`) | [확인: `package.json`의 `bin`, `main`] |

근거:
- `package.json`
- `pnpm-workspace.yaml`
- `electron.vite.config.ts`
- `components.json`
- `config/electron-builder.config.cjs`
- `config/build-plugins/`
- `config/.bun-version`
- `crates/loupist-knowledge/Cargo.toml`
- `native/loupist-knowledge-node/Cargo.toml`
- `native/loupist-knowledge-node/binding.gyp`
- `docs/development.md`
- `src/main/sqlite/`
- `src/renderer/src/components/ui/`

## 3. 최상위 폴더 지도

소속 열의 뜻: Orca = Orca에서 온 코드, Loupist = Loupist가 만든 코드, 혼합 = 한 폴더에 둘이 섞임, 비활성 = 저장소에는 있지만 Loupist 제품 설정으로 꺼져 있음.

| 경로 | 역할 | 소속 |
| --- | --- | --- |
| `src/main/` | Electron 메인 프로세스(Node). 터미널/PTY, 에이전트 실행, 워크스페이스, automations, bots, RPC 서버 등 기능별 폴더가 매우 많음. 투자 기능은 `src/main/loupist/`(187개 파일) | 혼합 |
| `src/renderer/` | React UI. 투자 화면은 `src/renderer/src/components/investment/`(170개 파일) | 혼합 |
| `src/preload/` | `contextBridge`로 메인과 렌더러를 잇는 코드. Loupist용은 `src/preload/api/knowledge-bridge.ts`, `src/preload/api/assets-bridge.ts` | 혼합 |
| `src/shared/` | 메인·렌더러·CLI가 같이 쓰는 타입, RPC 계약, 로직. Loupist용은 `src/shared/loupist/`(19개), `src/shared/chart-script/`(19개), `src/shared/chart-compute/`(13개), `src/shared/rpc-contract/` 안의 `*-params.ts` 일부 | 혼합 |
| `src/cli/` | `loupist` 명령행. Loupist용은 `src/cli/loupist/`(6개 파일), 명령 명세 `src/cli/specs/loupist.ts`, `src/cli/specs/loupist-investment.ts`, `src/cli/specs/lens.ts`. 에이전트에게 주는 스킬 원본은 `src/cli/skills/guides/`, `src/cli/skills/stubs/` | 혼합 |
| `src/packages/process-host/` | 내부 패키지 `@orca/process-host`(호스트 하위 프로세스 실행·취소·종료) [확인: 패키지 `description`] | Orca |
| `src/wsl-guest/`, `src/types/` | WSL 쪽 게스트 프로그램, 전역 타입 선언(빌드 상수는 `src/types/build-constants.d.ts`) | Orca [코드 추론: 이름과 `electron.vite.config.ts`의 주석] |
| `crates/loupist-knowledge/` | Rust 라이브러리: SQLite 기반 World/Lens 지식 저장소(`src/` 모듈, `migrations/0001.sql`~`0005.sql` 다섯 개, `data/` 참조 데이터). `boundary/`는 호스트 경계 라이브러리 | Loupist |
| `native/loupist-knowledge-node/` | 위 라이브러리를 Node 애드온 `knowledge.node`로 묶는 Rust 정적 라이브러리 + `addon.c` + `binding.gyp` | Loupist |
| `native/`의 나머지 22개 폴더 | 네이티브 도우미. Windows(`windows-cli-launcher`, `windows-agent-hook`, `windows-notifications`, `windows-registry`, `windows-security`), 터미널·프로세스(`orca-terminal-host`, `orca-sidecar`, `provider-exec`, `journal-file-lock`), macOS 도우미(`*-macos`), Linux(`wayland-clipboard`, `linux-launcher-badge`), `computer-use-*` | Orca [코드 추론: 폴더 이름. 내용은 일부(확장자 집계)만 봄] |
| `mobile/` | React Native 동반 앱 "Orca Mobile". 독립 pnpm 워크스페이스 | Orca, 비활성 [확인: `mobile/README.md`, `mobileCompanionEnabled: false`] |
| `cloud/` | 모바일과 데스크톱을 잇는 "Orca Relay". 독립 pnpm 워크스페이스 | Orca, 비활성 [확인: `cloud/README.md`, `hostedServicesEnabled: false`] |
| `config/` | 빌드·검사·생성 스크립트(`config/scripts/`), electron-builder 설정, ratchet 기준 파일(`*-baseline.txt`), `config/pnpmfile.cjs` | 혼합 |
| `docs/` | 문서. `docs/site/`는 Orca 제품 문서 사이트(패키지 `@orca/docs`, `.mdx` 75개, "loupist"가 나오는 파일 0개 [확인]). `docs/development.md`(제목 "Loupist Development Environment")와 `docs/agents-md-refs/upstream-sync.md`는 Loupist용으로 쓰여 있음 [확인]. `docs/agents-md-refs/`의 나머지와 `docs/reference/`, `docs/readme/` 등은 읽지 않음 [미확인] | 혼합 |
| `skills/` | 에이전트용 스킬 입구(`SKILL.md`). 투자용 `loupist-assets`, `loupist-automation`, `loupist-chart`, `loupist-execution`, `loupist-obsidian`, `loupist-portfolio`, `loupist-research`, `rule-test`가 Loupist 쪽. 나머지는 4절 참조 | 혼합 |
| `examples/plugins/` | 플러그인 예제 | Orca [코드 추론] |
| `tests/` | Playwright e2e(`tests/e2e/`), 컴포넌트 픽스처(`tests/component-fixtures/`) 등 | 혼합 |
| `resources/` | 아이콘, 알림음, 번들 스킬(`resources/skills/`), 설치 리소스(`resources/build/`, `resources/win32/`, `resources/darwin/`) | 혼합 |
| `.github/` | 워크플로 `ci.yml`, `macos-release.yml`, `windows-release.yml`(Loupist용으로 고쳐 쓴 것), `CONTRIBUTING.md` | 혼합 |
| 루트 파일 | `README.md`, `AGENTS.md`, `LICENSE`, `NOTICE`, `THIRD_PARTY_NOTICES.md`, `package.json`, `pnpm-workspace.yaml`, `electron.vite.config.ts`, `components.json`, `orca.yaml`(Orca 작업 공간을 만들 때 도는 setup: `config/scripts/development/setup/run-internal-dev-setup.mjs`와 `pnpm install`), `.mcp.json`, `opencode.json`, `.claude/`(에이전트용 설정이며 참고만 함) | 혼합 |

`src/main/loupist/`는 `world/`, `knowledge/`, `graph/`, `processing/`, `lens-wiki/`, `portfolio/`, `asset-cache/`, `context/`, `storage/` 하위 폴더와 `chart-*.ts`, `desktop-*.ts`, `asset-*.ts`, `program-*.ts` 파일들로 이루어져 있습니다 [확인: 폴더 목록]. 기능별 상세는 P2 문서(10~15)에서 다룹니다.

근거:
- `src/main/loupist/`
- `src/renderer/src/components/investment/`
- `src/preload/api/knowledge-bridge.ts`
- `src/preload/api/assets-bridge.ts`
- `src/shared/loupist/`
- `src/shared/chart-script/`
- `src/shared/chart-compute/`
- `src/shared/rpc-contract/`
- `src/cli/loupist/`
- `src/cli/specs/loupist.ts`
- `src/cli/specs/loupist-investment.ts`
- `src/cli/specs/lens.ts`
- `src/cli/skills/guides/`
- `src/cli/skills/stubs/`
- `src/packages/process-host/package.json`
- `src/wsl-guest/`
- `src/types/build-constants.d.ts`
- `crates/loupist-knowledge/`
- `native/loupist-knowledge-node/`
- `native/`
- `mobile/README.md`
- `cloud/README.md`
- `docs/site/package.json`
- `docs/development.md`
- `skills/`
- `resources/skills/`
- `.github/workflows/ci.yml`
- `.github/workflows/macos-release.yml`
- `.github/workflows/windows-release.yml`
- `orca.yaml`
- `config/scripts/development/setup/run-internal-dev-setup.mjs`

## 4. Orca 유래 vs Loupist 고유 기준표

이름 규칙만으로 거의 갈리지만, 양방향 예외가 있습니다. 어떤 파일이 어느 쪽인지 헷갈리면 아래 순서로 판단합니다.

### 4-1. Loupist 고유(이름 규칙으로 구분됨)

| 신호 | 해당 경로 |
| --- | --- |
| 폴더·파일 이름의 `loupist` | `src/main/loupist/`, `src/shared/loupist/`, `src/cli/loupist/`, `src/cli/specs/loupist.ts`, `src/cli/specs/loupist-investment.ts`, `src/shared/rpc-contract/loupist-params.ts`, `src/shared/rpc-contract/loupist-execution-params.ts`, `crates/loupist-knowledge/`, `native/loupist-knowledge-node/` |
| `investment` | `src/renderer/src/components/investment/`, `src/shared/rpc-contract/investment-params.ts`, `src/main/loupist/investment-storage.ts` |
| 기능 이름 | `src/shared/chart-script/`, `src/shared/chart-compute/`, `src/shared/rpc-contract/chart-params.ts`, `src/shared/rpc-contract/program-params.ts`, `src/cli/specs/lens.ts`, `src/main/loupist/lens-wiki/`, `src/main/loupist/portfolio/` |
| 스킬 이름 | `skills/loupist-assets`, `skills/loupist-automation`, `skills/loupist-chart`, `skills/loupist-execution`, `skills/loupist-obsidian`, `skills/loupist-portfolio`, `skills/loupist-research`, `skills/rule-test` |

### 4-2. 예외 ①: Orca 이름의 폴더 안에 있는 Loupist 코드

| 경로 | 무엇인가 |
| --- | --- |
| `src/main/runtime/rpc/methods/loupist-execution.ts` | Orca의 RPC 서버 폴더에 끼운 Loupist 메서드(`investment.chart`, `investment.command`) [확인] |
| `src/shared/chart.ts`, `src/shared/chart-sample.ts`, `src/shared/chart-tail.ts` | 차트 공유 타입·표본 [확인: `src/main/loupist/chart-receipt.ts`가 `src/shared/chart.ts`, `src/shared/chart-sample.ts`를 가져옴. `src/shared/chart-tail.ts`는 이름으로 판단 [코드 추론]] |
| `src/shared/desktop-assets.ts`, `src/shared/world-processing.ts`, `src/shared/world-editor.ts` | 자산·World 공유 타입 [코드 추론: 이름. `src/preload/api/assets-bridge.ts`가 `src/shared/desktop-assets.ts`를 가져오는 것은 확인] |
| `src/preload/api/knowledge-bridge.ts`, `src/preload/api/assets-bridge.ts` | preload에 끼운 Loupist 통로 [확인] |
| `src/renderer/src/components/automations/LocalPrograms.tsx` 외 4개(`LocalProgramRow.tsx`, `ProgramForm.tsx`, `ProgramControls.tsx`, `ProgramTargets.tsx`) | "Automations → My code" 화면. Orca의 automations 컴포넌트 폴더 안에 있음 [확인: 파일 존재, 화면 이름은 `src/renderer/src/i18n/locales/en.json`의 `investment.programs.title`] |
| `src/shared/automations/workspace-signal.ts` | 차트 신호로 자동화를 깨우는 판정 함수. Loupist가 추가한 파일 [확인: `git log --diff-filter=A`가 커밋 `5ae10814bf` "Connect saved multi-resolution charts to My code and opt-in signal automations"를 가리킴] |
| `src/shared/bots/bot-template-catalog/loupist.ts` | Loupist 봇 템플릿(예: `watchlist-brief`, `portfolio-snapshot`, `research-notes`). Loupist가 추가한 파일 [확인: 커밋 `63027d50ce` "Keep Loupist Bots in their own workspace and fix Home Chat workflows"에서 추가] |
| `src/renderer/src/components/tab-bar/model/TabBarItemRow.tsx`, `src/renderer/src/components/tab-group/TabGroupPanel.tsx`, `src/shared/workspace-layout/` | Orca의 탭 시스템에 `investment` 탭 종류를 끼운 자리(6절) [확인] |
| `src/main/startup/main-process-ready-runtime.ts`, `src/main/startup/loupist-desktop-launch-check.ts` | Orca의 시작 흐름에 Loupist를 등록하는 자리(6절) [확인] |

### 4-3. 예외 ②: 이름에 `loupist`가 있지만 투자 기능이 아닌 것

Orca에서 가져온 바탕 기능을 Loupist 제품으로 바꾸는 쪽(정체성, 패키징, 경로, 이름 바꿈)입니다.

| 경로 | 무엇인가 |
| --- | --- |
| `src/shared/app-lifecycle/identity/loupist-product.json`, `loupist-profile.ts`, `loupist-mobile-companion.ts` (같은 폴더 `src/shared/app-lifecycle/identity/`) | 제품 정체성, 프로필 폴더 이름 규칙, 모바일 동반 앱 스위치 [확인: 파일 존재와 `loupist-product.json` 내용] |
| `src/main/credentials/loupist-credential-root.ts` | 자격 증명 저장 위치 규칙 [코드 추론: 이름, `src/main/bots/bot-tool-credentials.ts`가 가져옴] |
| `src/main/skills/bundled-skill-install/loupist-placement.ts` | 번들 스킬 설치 위치 [코드 추론: 이름] |
| `src/cli/discovery/loupist-flag-help.ts` | CLI 도움말 [코드 추론: 이름] |
| `config/nsis/loupist-installer-hooks.nsh`, `config/scripts/desktop-distribution/macos/package-loupist-local.mjs`, `resources/win32/bin/loupist.cmd`, `resources/darwin/bin/loupist-local` | 설치·패키징·실행 래퍼 [코드 추론: 이름] |
| `config/scripts/git/upstream/loupist-sync.mjs`, `config/scripts/skills/bundle-generation/loupist-guide-projection.mjs` | Orca 병합 도구, 스킬 가이드 투영(03 문서 참조) [확인: 앞의 것은 내용을 읽음] |
| `skills/loupist-cli` | 워크스페이스·MCP·터미널·에이전트·브라우저 조작 안내에 투자 명령 찾기가 더해진 혼합 스킬 [확인: `SKILL.md`의 `description`] |
| `skills/loupist-jira`, `skills/loupist-linear`, `skills/loupist-emulator`, `skills/loupist-emulator-android`, `skills/loupist-computer-use`, `skills/loupist-per-workspace-env`, `skills/loupist-plugin-authoring` | Orca 기능 스킬에 접두어만 `loupist-`로 바꾼 것으로 보임 [코드 추론: 이름. `skills/jira-tickets`와 `skills/loupist-jira`가 함께 있는 점, `description`이 접힌 형식이라 본문은 읽지 않음] |

### 4-4. 예외 ③: Automations/Bots는 Orca 코드에 Loupist 문구와 투자 접점이 얹힌 상태 (U4 확인 결과)

`src/main/automations/`(102개 파일), `src/main/bots/`(721개 파일), `src/shared/automations/`, `src/shared/bots/`, `src/cli/automations/`, `src/cli/bots/`, `src/renderer/src/components/automations/`, `src/renderer/src/components/bots/`는 Orca 코드가 대부분입니다 [확인: 이 폴더들의 이력에 Orca 쪽 PR 번호 형식 `(#71055)`의 커밋이 다수, `Merge stablyai/orca main through 5ad60fae4 into Loupist 0.3.0`]. 다만 "Orca 그대로에 문구만 바꾼 것"은 아닙니다. 위 폴더들에서 `git grep -i -E 'investment|portfolio|watchlist|chart-script|lens'`(테스트 파일 제외)와 `git grep -i loupist`, `loupist` 모듈을 가져오는 임포트 검색에 걸린 Loupist 접점은 아래 일곱 가지입니다. 이 검색 범위 밖의 접점은 찾지 않았습니다.

1. 문구와 명령 이름: 사용자와 에이전트에게 보이는 문자열이 `Loupist`, `loupist ...`로 되어 있습니다. 예: `src/main/automations/automation-event-prompt.ts`의 `[Loupist event: ...]` 머리말, `src/main/bots/bot-preamble.ts`.
2. 제품 정체성 참조: `src/main/bots/profile-state-root.ts`가 `loupist-profile`을, `src/main/bots/bot-tool-credentials.ts`가 `credentials/loupist-credential-root`를, `src/shared/bots/bot-connectors-view.ts`와 `src/shared/bots/bot-event-relay.ts`가 `loupist-product.json`을, `src/main/bots/team-share/bot-share-phone-credentials.ts`가 `loupist-mobile-companion`의 `mobileCompanionEnabled`를 가져옵니다.
3. 봇 템플릿 갤러리와 봇 지시문: `src/shared/bots/bot-templates.ts`가 `BOT_TEMPLATE_GALLERY = LOUPIST_BOT_TEMPLATES`로 Loupist 템플릿(`src/shared/bots/bot-template-catalog/loupist.ts`: 예 `watchlist-brief`, `portfolio-snapshot`, `research-notes`)만 내보냅니다. 같은 폴더의 Orca 템플릿 파일(`src/shared/bots/bot-template-catalog/coding.ts`, `ops-personal.ts`, `planning.ts`, `releases.ts`, `support.ts`)은 그대로 남아 있습니다. `src/main/bots/bot-project-session-context.ts`는 봇에게 "Loupist 프로젝트에 묶여 있고 Watchlist·Charts·Portfolio·World·Lens 명령은 ..."로 시작하는 지시문을 줍니다 [확인: 문장 앞부분만 읽음]. README의 "Investment Bots"는 이 템플릿과 봇 문구를 가리키는 것으로 읽힙니다 [코드 추론].
4. 차트 신호 연결: `src/main/loupist/desktop-chart-signals.ts`가 `src/shared/automations/workspace-signal.ts`로 자동화를 깨우고, `src/main/loupist/program-schedule.ts`는 `src/shared/automations/scheduling/`의 cron 해석기를 재사용합니다.
5. My code 화면: 4-2의 `src/renderer/src/components/automations/LocalPrograms.tsx` 등 다섯 파일.
6. 투자용 자동화 템플릿: `src/renderer/src/components/automations/authoring/automation-templates.ts`에 `watchlist-brief-weekday`, `portfolio-check-weekly`와 filings monitor, World·Lens 갱신(`worldUpdate`) 템플릿이 들어 있습니다 [확인].
7. 자동화 범위(워크스페이스) 선택과 번역 키: `src/renderer/src/components/automations/AutomationsScopeBar.tsx`가 `../investment/investment-context`를 가져오고, `AutomationWorkspaceField.tsx`, `workspace-automation-scope.ts`, `listing/AutomationsListPanel.tsx`, `listing/use-automations-page-list-state.ts`, `authoring/AutomationEditorPromptSection.tsx`, `authoring/AutomationPrecheckFields.tsx`, `authoring/AutomationTemplateEmptyState.tsx`가 `investment.` 번역 키나 투자 용어를 씁니다 [확인: 검색 일치. `AutomationsScopeBar.tsx` 외에는 동작을 읽지 않음 [코드 추론]].

### 4-5. 꺼진 기능

| 기능 | 폴더 | 꺼 놓는 곳 |
| --- | --- | --- |
| 모바일 동반 앱 | `mobile/` | `mobileCompanionEnabled: false` [확인]. 코드 쪽 읽는 자리의 한 예: `src/main/bots/team-share/bot-share-phone-credentials.ts` |
| 릴레이·호스팅 서비스 | `cloud/` | `hostedServicesEnabled: false` [확인] |
| 앱 안 업데이트 | (`config/dev-app-update.yml` 등) | `updatesEnabled: false` [확인: 설정 값. 업데이트 코드가 이 값을 어디서 읽는지는 읽지 않음 [미확인]] |
| 데스크톱 serve 모드 | `src/main/server/` 등 | `desktopServeEnabled: false` [확인: 설정 값. 읽는 자리는 [미확인]] |

문서에서 `mobile/`과 `cloud/`를 Loupist 기능처럼 설명하면 안 됩니다. 저장소에는 코드가 남아 있지만 제품에서는 쓰이지 않습니다.

근거:
- `src/shared/app-lifecycle/identity/loupist-product.json`
- `src/shared/app-lifecycle/identity/loupist-profile.ts`
- `src/shared/app-lifecycle/identity/loupist-mobile-companion.ts`
- `src/main/loupist/`
- `src/main/loupist/chart-receipt.ts`
- `src/main/loupist/investment-storage.ts`
- `src/main/loupist/desktop-chart-signals.ts`
- `src/main/loupist/program-schedule.ts`
- `src/main/loupist/lens-wiki/`
- `src/main/loupist/portfolio/`
- `src/shared/loupist/`
- `src/shared/chart.ts`
- `src/shared/chart-sample.ts`
- `src/shared/chart-tail.ts`
- `src/shared/desktop-assets.ts`
- `src/shared/world-processing.ts`
- `src/shared/world-editor.ts`
- `src/shared/chart-script/`
- `src/shared/chart-compute/`
- `src/shared/rpc-contract/loupist-params.ts`
- `src/shared/rpc-contract/loupist-execution-params.ts`
- `src/shared/rpc-contract/investment-params.ts`
- `src/shared/rpc-contract/chart-params.ts`
- `src/shared/rpc-contract/program-params.ts`
- `src/shared/automations/workspace-signal.ts`
- `src/shared/automations/scheduling/`
- `src/shared/bots/bot-templates.ts`
- `src/shared/bots/bot-template-catalog/loupist.ts`
- `src/shared/bots/bot-template-catalog/coding.ts`
- `src/shared/bots/bot-template-catalog/ops-personal.ts`
- `src/shared/bots/bot-template-catalog/planning.ts`
- `src/shared/bots/bot-template-catalog/releases.ts`
- `src/shared/bots/bot-template-catalog/support.ts`
- `src/shared/bots/bot-connectors-view.ts`
- `src/shared/bots/bot-event-relay.ts`
- `src/shared/workspace-layout/`
- `src/main/automations/`
- `src/main/automations/automation-event-prompt.ts`
- `src/main/bots/`
- `src/main/bots/bot-preamble.ts`
- `src/main/bots/profile-state-root.ts`
- `src/main/bots/bot-tool-credentials.ts`
- `src/main/bots/team-share/bot-share-phone-credentials.ts`
- `src/main/credentials/loupist-credential-root.ts`
- `src/main/skills/bundled-skill-install/loupist-placement.ts`
- `src/main/runtime/rpc/methods/loupist-execution.ts`
- `src/main/startup/main-process-ready-runtime.ts`
- `src/main/startup/loupist-desktop-launch-check.ts`
- `src/cli/loupist/`
- `src/cli/specs/loupist.ts`
- `src/cli/specs/loupist-investment.ts`
- `src/cli/specs/lens.ts`
- `src/cli/automations/`
- `src/cli/bots/`
- `src/cli/discovery/loupist-flag-help.ts`
- `src/preload/api/knowledge-bridge.ts`
- `src/preload/api/assets-bridge.ts`
- `src/renderer/src/components/investment/`
- `src/renderer/src/components/automations/LocalPrograms.tsx`
- `src/renderer/src/components/automations/LocalProgramRow.tsx`
- `src/renderer/src/components/automations/ProgramForm.tsx`
- `src/renderer/src/components/automations/ProgramControls.tsx`
- `src/renderer/src/components/automations/ProgramTargets.tsx`
- `src/renderer/src/components/bots/`
- `src/main/bots/bot-project-session-context.ts`
- `src/renderer/src/components/automations/AutomationsScopeBar.tsx`
- `src/renderer/src/components/automations/authoring/AutomationWorkspaceField.tsx`
- `src/renderer/src/components/automations/workspace-automation-scope.ts`
- `src/renderer/src/components/automations/listing/AutomationsListPanel.tsx`
- `src/renderer/src/components/automations/listing/use-automations-page-list-state.ts`
- `src/renderer/src/components/automations/authoring/AutomationEditorPromptSection.tsx`
- `src/renderer/src/components/automations/authoring/AutomationPrecheckFields.tsx`
- `src/renderer/src/components/automations/authoring/AutomationTemplateEmptyState.tsx`
- `src/renderer/src/components/automations/authoring/automation-templates.ts`
- `src/renderer/src/components/tab-bar/model/TabBarItemRow.tsx`
- `src/renderer/src/components/tab-group/TabGroupPanel.tsx`
- `src/renderer/src/i18n/locales/en.json`
- `crates/loupist-knowledge/`
- `native/loupist-knowledge-node/`
- `skills/`
- `config/nsis/loupist-installer-hooks.nsh`
- `config/scripts/desktop-distribution/macos/package-loupist-local.mjs`
- `config/scripts/git/upstream/loupist-sync.mjs`
- `config/scripts/skills/bundle-generation/loupist-guide-projection.mjs`
- `config/dev-app-update.yml`
- `resources/win32/bin/loupist.cmd`
- `resources/darwin/bin/loupist-local`
- `mobile/README.md`
- `cloud/README.md`

## 5. 프로세스 구성

| 구성 요소 | 정의·시작 위치 | 하는 일 | 확인 수준 |
| --- | --- | --- | --- |
| 메인 프로세스 | `src/main/index.ts` | Electron 메인(Node). Orca 코어를 조립한 뒤 `registerLoupist`로 Loupist를 등록(6절) | [확인] |
| 렌더러 | `src/renderer/src/main.tsx` → `src/renderer/src/App.tsx` | React UI. 투자 화면은 `src/renderer/src/components/investment/` | [확인] |
| preload | `src/preload/index.ts`, Loupist용 `src/preload/api/knowledge-bridge.ts`(`workspaceApi`), `src/preload/api/assets-bridge.ts` | 렌더러가 `ipcRenderer.invoke('loupist:lens' \| 'loupist:portfolio' \| 'loupist:knowledge' \| 'loupist:control' \| 'loupist:chatKnowledge' \| 'loupist:programs' ...)`를 부르게 하고, 변경 알림 `loupist:changed`를 구독하게 함 | [확인: `knowledge-bridge.ts`]. `assets-bridge.ts`는 임포트와 연결 방식만 봄 |
| CLI | `src/cli/index.ts` → 빌드 결과 `out/cli/index.js`, 명령 `loupist` | 에이전트와 사람이 쓰는 명령행. 앱의 로컬 RPC에 접속(5-1) | [확인: `package.json`의 `bin`]. RPC 접속 방식(소켓)은 폴더 이름과 환경 변수 이름으로 판단 [코드 추론] |
| 메인 안 워커 스레드 `loupist-storage` | `src/main/loupist/storage/client.ts`가 생성, 진입점 `src/main/loupist/storage/loupist-worker-entry.ts` | 프로필 SQLite 저장소. Lens 작업(`runLens`)이 이 안에서 돈다 | [확인]. 차트·프로그램·Portfolio 장부가 이 워커를 쓰는 것은 `StorageClient`를 받는 임포트로 판단 [코드 추론] |
| 메인 안 워커 스레드 `loupist-receipts` | `src/main/loupist/receipt-client-worker.ts`가 생성, 진입점 `src/main/loupist/loupist-receipts-worker-entry.ts` | 실행 영수증 저장(`execution-v1.sqlite`)과 Knowledge 애드온 호스팅 | [확인] |
| 메인 안 워커 스레드 `orca-asset-cache` | `src/main/loupist/desktop-assets.ts`가 생성 | OpenFIGI 자산 카탈로그 캐시. 스레드 이름은 옛 이름 `orca-`가 그대로 남음 | [확인: 스레드 이름. 역할은 `asset-cache/` 폴더 이름으로 판단 [코드 추론]] |
| Rust 애드온 | `native/loupist-knowledge-node/`의 `addon.c` + Rust 정적 라이브러리 → `knowledge.node` | `crates/loupist-knowledge`를 Node에서 부르는 통로. `loadKnowledgeAddon`이 파일의 SHA-256을 직접 계산해 넘겨받은 지문과 비교하고, 파일 식별(링크 수, 실제 경로 등)도 확인한 뒤에만 로드함. `loupist-receipts` 워커 스레드 안에서만 열리며, 메인 스레드에서 열려 하면 `unavailable`로 거절 | [확인: `loadKnowledgeAddon`과 `openKnowledgeNative`의 `isMainThread` 검사] |
| 렌더러 쪽 워커 | `src/renderer/src/components/investment/chart-series.worker.ts`, `chart-compute.worker.ts`, `world-canvas/world-canvas-layout.worker.ts` | 차트 시리즈·지표 계산, World 캔버스 배치 | [확인: 파일 존재. 역할은 이름으로 판단 [코드 추론]] |
| Orca의 터미널 계층 | `src/main/daemon/`, `native/orca-terminal-host/` 등 | Orca 터미널·에이전트 실행. 이 문서 묶음의 범위 밖 | [코드 추론: 폴더 이름] |

### 5-1. 에이전트가 앱에 닿는 길

에이전트(터미널이나 Native Chat에서 도는 claude, codex 등)는 `loupist` 명령을 써서 앱에 일을 시킵니다. 어떤 명령이 있는지는 스킬(입구는 `skills/` 아래 각 폴더의 `SKILL.md`, 본문은 `src/cli/skills/guides/`)이 에이전트에게 알려 줍니다. 명령은 로컬 RPC를 통해 메인 프로세스의 `src/main/runtime/rpc/`로 들어가고, Loupist 메서드는 두 군데에 등록되어 있습니다.

| RPC 메서드 | 등록 위치 |
| --- | --- |
| `investment.chart`, `investment.command` | `src/main/runtime/rpc/methods/loupist-execution.ts` [확인] |
| `investment.lens`, `investment.programs`, `investment.portfolio`, `investment.knowledge` | `src/main/loupist/rpc.ts`의 `registerWorkspaceService` [확인] |

요청과 응답의 모양은 `src/shared/rpc-contract/`의 `*-params.ts`(Zod 스키마)가 정하고, 생성 카탈로그는 `src/shared/rpc-contract/rpc-params-catalog.generated.ts`입니다 [확인: 파일 존재와 `package.json`의 `generate:rpc-params-catalog` 스크립트 이름]. 자세한 내용은 P2의 `10-agent-bridge.md`에서 다룹니다.

근거:
- `src/main/index.ts`
- `src/renderer/src/main.tsx`
- `src/renderer/src/App.tsx`
- `src/preload/index.ts`
- `src/preload/api/knowledge-bridge.ts`
- `src/preload/api/assets-bridge.ts`
- `src/cli/index.ts`
- `src/cli/skills/guides/`
- `skills/`
- `src/main/runtime/rpc/`
- `src/main/runtime/rpc/methods/loupist-execution.ts`
- `src/main/loupist/rpc.ts`
- `src/main/loupist/storage/client.ts`
- `src/main/loupist/storage/loupist-worker-entry.ts`
- `src/main/loupist/receipt-client.ts`
- `src/main/loupist/receipt-client-worker.ts`
- `src/main/loupist/loupist-receipts-worker-entry.ts`
- `src/main/loupist/knowledge-worker.ts`
- `src/main/loupist/knowledge-native.ts`
- `src/main/loupist/knowledge-addon.ts`
- `src/main/loupist/desktop-assets.ts`
- `src/main/loupist/asset-cache/`
- `src/main/worker-threads/`
- `src/main/daemon/`
- `native/orca-terminal-host/`
- `native/loupist-knowledge-node/addon.c`
- `src/renderer/src/components/investment/chart-series.worker.ts`
- `src/renderer/src/components/investment/chart-compute.worker.ts`
- `src/renderer/src/components/investment/world-canvas/world-canvas-layout.worker.ts`
- `src/shared/rpc-contract/rpc-params-catalog.generated.ts`
- `package.json`

## 6. 시작 경로

### 6-1. 메인 프로세스

1. `src/main/index.ts`가 맨 앞에서 `./startup/loupist-desktop-launch-check`를 가져옵니다. 이 파일은 macOS 로컬 빌드이거나, 설치 패키지가 아닌 개발 실행이거나, `ORCA_BACKGROUND_LAUNCH=1`일 때 `safeStorage` 사용을 보류합니다(`withholdSafeStorage('Isolated Loupist development')`) [확인].
2. 앱이 준비되면 `initializeMainProcessReady`(`src/main/startup/main-process-ready.ts`)를 호출합니다 [확인].
3. 거기서 `ORCA_DESKTOP_CORE_OWNER_IS_BACKEND`(`src/shared/backend/desktop-core-owner-switch.ts`)가 참이고 serve 모드가 아니면 `main-process-ready-backend`로 갈라지고, 아니면 `main-process-ready-runtime`의 `initializeReadyRuntimeServices`를 씁니다 [확인]. 앞쪽 갈래에서 Loupist가 등록되는지는 읽지 않았습니다 [미확인]. `registerLoupist`의 호출 위치는 `git grep` 기준 `main-process-ready-runtime.ts` 한 곳뿐입니다 [확인].
4. `initializeReadyRuntimeServices` 끝부분에서 `composeDesktopCore(...)`로 Orca 코어를 조립한 뒤 `await import('../loupist/host')`, `await registerLoupist(state)`를 호출합니다 [확인].
5. `registerLoupist`(`src/main/loupist/host.ts`)는 다음 순서로 일합니다 [확인].
   - `registerDesktopKnowledge`(`src/main/loupist/desktop-knowledge.ts`)를 먼저 시도합니다. 플랫폼이 `darwin`, `win32`가 아니거나, 패키지가 아닌 개발 실행인데 `LOUPIST_DEV_KNOWLEDGE_SHA256`이 없으면 Knowledge를 등록하지 않습니다.
   - 그다음 `registerDesktopAssets`가 거짓을 돌려주면 그대로 끝냅니다. 즉 이 경우 차트·프로그램·방·IPC 등록이 아예 일어나지 않습니다.
   - 통과하면 `bind`가 프로필 저장소(`profileStorage`), My code(`desktopPrograms`), 차트(`bindDesktopCharts`), 채팅별 Knowledge(`bindChatKnowledge`), 워크스페이스 RPC(`registerWorkspaceService`), IPC 핸들러 `loupist:lens`, `loupist:control`, `loupist:portfolio`, `loupist:knowledge`를 묶습니다. 계정 로그아웃 때는 `reset`으로 정리합니다.
   - Knowledge가 확정(commit)되면 `onKnowledgeCommit`이 해당 워크스페이스 방에 `notify`를 보냅니다.

### 6-2. 렌더러

1. `src/renderer/src/main.tsx`가 `App`을 가져와 그립니다 [확인].
2. 투자 화면은 별도 창이 아니라 워크스페이스 탭입니다. 탭 종류에 `investment`가 있고(`src/shared/workspace-layout/tab-groups/tab-types.ts`), 열기 명령 `openInvestmentTab`은 `src/shared/workspace-layout/commands/workspace-layout-simulator-tab.ts`에서 처리되며, 호출하는 쪽은 `src/renderer/src/components/investment/workspace-object-opener.ts`입니다 [확인].
3. 탭 줄에서는 `src/renderer/src/components/tab-bar/model/TabBarItemRow.tsx`가 `item.type === 'investment'`일 때 `src/renderer/src/components/investment/InvestmentTab.tsx`를 그립니다 [확인].
4. 탭 내용은 `src/renderer/src/components/tab-group/TabGroupPanel.tsx`가 `InvestmentPane`을 `lazyWithRetry`로 가져와 그립니다(`git grep` 기준 `InvestmentPane`을 쓰는 곳은 이 파일과 정의 파일뿐) [확인].
5. `src/renderer/src/components/investment/InvestmentPane.tsx`는 `entityId`를 `parseInvestmentEntityId`로 해석하고, 현재 워크스페이스 범위와 맞지 않으면 "This view is unavailable in the current workspace." 문구만 보입니다. 맞으면 `ChartSurface`, `KnowledgeHub`, `PortfolioSurface`, `Watchlist`를 객체 종류(`watchlist`, `chart`, `knowledge`, `portfolio`)에 따라 보여 주는 것으로 읽힙니다 [확인: 임포트와 분기 일부. 종류별 연결 세부는 [코드 추론]].

근거:
- `src/main/index.ts`
- `src/main/startup/loupist-desktop-launch-check.ts`
- `src/main/startup/main-process-ready.ts`
- `src/main/startup/main-process-ready-runtime.ts`
- `src/main/startup/main-process-ready-backend.ts`
- `src/shared/backend/desktop-core-owner-switch.ts`
- `src/main/loupist/host.ts`
- `src/main/loupist/desktop-knowledge.ts`
- `src/main/loupist/desktop-assets.ts`
- `src/main/loupist/desktop-programs.ts`
- `src/main/loupist/desktop-charts.ts`
- `src/main/loupist/desktop-chat-knowledge.ts`
- `src/renderer/src/main.tsx`
- `src/renderer/src/App.tsx`
- `src/shared/workspace-layout/tab-groups/tab-types.ts`
- `src/shared/workspace-layout/commands/workspace-layout-simulator-tab.ts`
- `src/renderer/src/components/investment/workspace-object-opener.ts`
- `src/renderer/src/components/investment/InvestmentTab.tsx`
- `src/renderer/src/components/investment/InvestmentPane.tsx`
- `src/renderer/src/components/tab-bar/model/TabBarItemRow.tsx`
- `src/renderer/src/components/tab-group/TabGroupPanel.tsx`

## 7. 데이터 흐름 그림

```
에이전트 (터미널 또는 Native Chat에서 도는 claude / codex / gemini 등)
   │  스킬(skills/*/SKILL.md → src/cli/skills/guides/)이 `loupist ...` 명령 사용법을 알려 줌
   ▼
loupist CLI  (src/cli/ → out/cli/index.js)
   │  로컬 RPC
   ▼
메인 프로세스  src/main/runtime/rpc/
   ├ methods/loupist-execution.ts     investment.chart, investment.command
   └ src/main/loupist/rpc.ts          investment.lens / .programs / .portfolio / .knowledge
   ▼                                   ▲
src/main/loupist/host.ts  registerLoupist ◀── 렌더러도 ipcMain.handle('loupist:*')로 같은 곳에 들어옴
   │   접근 검사: workspace-access.ts, contract.ts(requireThat), desktop-controls.ts(focused: 렌더러 요청의 신뢰된 창 확인)
   │   워크스페이스 단위 처리: desktop-room.ts(createWorkspaceRoom)가 요청을 종류별로 나눔
   ├ World / Knowledge ─ desktop-knowledge.ts ─ receipt-client.ts ─▶ 워커 스레드 loupist-receipts
   │                                                                  └ knowledge-worker.ts ─ knowledge-addon.ts ─▶ knowledge.node (Rust, SHA-256 검증)
   │                                                                                                                 └▶ knowledge-v1.sqlite
   ├ Lens / 차트 / 프로그램 / Portfolio 장부 ─ storage/client.ts ─▶ 워커 스레드 loupist-storage ─▶ SQLite
   └ 자산 카탈로그 ─ desktop-assets.ts ─▶ 워커 스레드 orca-asset-cache, 시세는 live-quotes.ts
   ▼
notify({ workspace, domain })  (desktop-controls.ts)  →  sender.send('loupist:changed')
   ▼
렌더러  src/renderer/src/components/investment/*  ◀── preload (knowledge-bridge.ts `workspaceApi`, assets-bridge.ts)
```

읽는 법:
- 그림의 화살표는 코드의 임포트와 호출을 따라 그린 것입니다. 각 칸 안의 처리 순서는 기능 문서(P2)에서 다룹니다.
- 워커 스레드 안 Knowledge 경로(`desktop-knowledge.ts` → `receipt-client.ts` → `loupist-receipts`)는 `receipt-client.ts`가 `knowledgeReceiptWorker`와 `createProfileKnowledge`를 짜 맞추는 것을 읽고 그렸습니다 [확인]. `desktop-knowledge.ts`가 그 클라이언트를 직접 만드는지, 다른 파일을 거치는지는 읽지 않았습니다 [코드 추론].
- `desktop-room.ts`의 `createWorkspaceRoom`은 워크스페이스마다 하나씩 만들어지는 처리 단위입니다(`host.ts`의 `rooms` 맵) [확인]. `en.json`에 값이 정확히 `Room`인 항목은 없습니다 [확인]. 탭 종류 `room`(`TabBarItemRow.tsx`에서 봇 그룹 탭 구성원을 읽음)과는 이름만 같은 다른 것으로 보입니다 [코드 추론].
- Native Chat 화면에서 World/Lens 결과가 그려지는 경로는 따라가 보지 않았습니다 [미확인]. 채팅별 Knowledge 켜기/끄기 UI의 시작점은 `src/renderer/src/components/native-chat/composer/controls/use-native-chat-knowledge-toggle.ts`와 `src/renderer/src/components/investment/ChatKnowledgeSettingsControl.tsx`입니다 [코드 추론: 파일 이름].

근거:
- `src/cli/`
- `src/cli/skills/guides/`
- `skills/`
- `src/main/runtime/rpc/`
- `src/main/runtime/rpc/methods/loupist-execution.ts`
- `src/main/loupist/rpc.ts`
- `src/main/loupist/host.ts`
- `src/main/loupist/workspace-access.ts`
- `src/main/loupist/contract.ts`
- `src/main/loupist/desktop-controls.ts`
- `src/main/loupist/desktop-room.ts`
- `src/main/loupist/desktop-knowledge.ts`
- `src/main/loupist/receipt-client.ts`
- `src/main/loupist/knowledge-worker.ts`
- `src/main/loupist/knowledge-addon.ts`
- `src/main/loupist/storage/client.ts`
- `src/main/loupist/desktop-assets.ts`
- `src/main/loupist/live-quotes.ts`
- `src/preload/api/knowledge-bridge.ts`
- `src/preload/api/assets-bridge.ts`
- `src/renderer/src/components/investment/`
- `src/renderer/src/components/native-chat/composer/controls/use-native-chat-knowledge-toggle.ts`
- `src/renderer/src/components/investment/ChatKnowledgeSettingsControl.tsx`
- `src/renderer/src/i18n/locales/en.json`

## 8. 코드가 빠르게 움직이는 곳

- 기준 커밋 바로 앞 이력에 큰 병합이 연달아 있습니다 [확인: `git log --merges`]. 기능이 한꺼번에 합쳐진 직후라 파일 위치와 이름이 앞으로도 크게 움직일 수 있습니다.

| 병합 커밋 | 제목 |
| --- | --- |
| `2b08e83573` | Merge Item 212 Bots into the combined Loupist desktop |
| `b574982482` | Merge Item 211 upstream sync into Loupist with the Item 210 workspace |
| `00124d5f04` | Merge Item 210 World and Lens into loupist-vnext |
| `c89ae46752` | Merge Item 210 Automations and My code into loupist-vnext |
| `501819bb1d` | Merge Item 210 shell, Portfolio routing and Chart Script into loupist-vnext |
| `6d04aa94d8` | Merge stablyai/orca main through 5ad60fae4 into Loupist 0.3.0 |

- 특히 `src/main/loupist/`(187개 파일)와 `src/renderer/src/components/investment/`(170개 파일)이 한 폴더에 많이 몰려 있어서, 하위 폴더로 나뉘거나 이름이 바뀔 가능성이 큽니다 [코드 추론: 파일 수].
- 이 저장소의 이력에는 Orca 쪽 이력이 섞여 있어 전체 커밋 수를 Loupist 개발 속도로 읽으면 안 됩니다 [확인: Orca PR 번호 형식 커밋 제목이 다수].
- 갱신 방법: 원본 업데이트를 받은 뒤 이 문서 맨 끝 `## 근거 경로`의 폴더·파일이 바뀌었는지 `git diff`로 확인하고 해당 절만 고칩니다. 절차 전체는 [03-fork-workflow.md](./03-fork-workflow.md)의 "문서 브랜치 갱신" 절에 있습니다.

근거:
- `src/main/loupist/`
- `src/renderer/src/components/investment/`

## 근거 경로

이 문서가 기대는 폴더·파일 전체 목록입니다(원본 갱신 뒤 어느 절을 다시 볼지 찾을 때 씁니다).

- `README.md`
- `AGENTS.md`
- `package.json`
- `pnpm-workspace.yaml`
- `electron.vite.config.ts`
- `components.json`
- `orca.yaml`
- `docs/development.md`
- `docs/site/package.json`
- `mobile/README.md`
- `cloud/README.md`
- `config/electron-builder.config.cjs`
- `config/build-plugins/`
- `config/.bun-version`
- `config/dev-app-update.yml`
- `config/nsis/loupist-installer-hooks.nsh`
- `config/scripts/desktop-distribution/macos/package-loupist-local.mjs`
- `config/scripts/development/setup/run-internal-dev-setup.mjs`
- `config/scripts/git/upstream/loupist-sync.mjs`
- `config/scripts/skills/bundle-generation/loupist-guide-projection.mjs`
- `.github/workflows/ci.yml`
- `.github/workflows/macos-release.yml`
- `.github/workflows/windows-release.yml`
- `crates/loupist-knowledge/`
- `crates/loupist-knowledge/Cargo.toml`
- `native/`
- `native/loupist-knowledge-node/`
- `native/loupist-knowledge-node/Cargo.toml`
- `native/loupist-knowledge-node/binding.gyp`
- `native/loupist-knowledge-node/addon.c`
- `native/orca-terminal-host/`
- `resources/skills/`
- `resources/win32/bin/loupist.cmd`
- `resources/darwin/bin/loupist-local`
- `skills/`
- `src/main/index.ts`
- `src/main/startup/loupist-desktop-launch-check.ts`
- `src/main/startup/main-process-ready.ts`
- `src/main/startup/main-process-ready-runtime.ts`
- `src/main/startup/main-process-ready-backend.ts`
- `src/main/runtime/rpc/`
- `src/main/runtime/rpc/methods/loupist-execution.ts`
- `src/main/loupist/`
- `src/main/loupist/host.ts`
- `src/main/loupist/rpc.ts`
- `src/main/loupist/workspace-access.ts`
- `src/main/loupist/contract.ts`
- `src/main/loupist/desktop-controls.ts`
- `src/main/loupist/desktop-room.ts`
- `src/main/loupist/desktop-knowledge.ts`
- `src/main/loupist/desktop-assets.ts`
- `src/main/loupist/desktop-programs.ts`
- `src/main/loupist/desktop-charts.ts`
- `src/main/loupist/desktop-chat-knowledge.ts`
- `src/main/loupist/desktop-chart-signals.ts`
- `src/main/loupist/program-schedule.ts`
- `src/main/loupist/receipt-client.ts`
- `src/main/loupist/receipt-client-worker.ts`
- `src/main/loupist/loupist-receipts-worker-entry.ts`
- `src/main/loupist/knowledge-worker.ts`
- `src/main/loupist/knowledge-native.ts`
- `src/main/loupist/knowledge-addon.ts`
- `src/main/loupist/storage/client.ts`
- `src/main/loupist/storage/loupist-worker-entry.ts`
- `src/main/loupist/asset-cache/`
- `src/main/loupist/live-quotes.ts`
- `src/main/loupist/chart-receipt.ts`
- `src/main/loupist/investment-storage.ts`
- `src/main/loupist/lens-wiki/`
- `src/main/loupist/portfolio/`
- `src/main/automations/`
- `src/main/automations/automation-event-prompt.ts`
- `src/main/bots/`
- `src/main/bots/bot-preamble.ts`
- `src/main/bots/profile-state-root.ts`
- `src/main/bots/bot-tool-credentials.ts`
- `src/main/bots/team-share/bot-share-phone-credentials.ts`
- `src/main/credentials/loupist-credential-root.ts`
- `src/main/skills/bundled-skill-install/loupist-placement.ts`
- `src/main/sqlite/`
- `src/main/daemon/`
- `src/main/worker-threads/`
- `src/packages/process-host/package.json`
- `src/wsl-guest/`
- `src/types/build-constants.d.ts`
- `src/preload/index.ts`
- `src/preload/api/knowledge-bridge.ts`
- `src/preload/api/assets-bridge.ts`
- `src/renderer/src/main.tsx`
- `src/renderer/src/App.tsx`
- `src/renderer/src/components/ui/`
- `src/renderer/src/components/investment/`
- `src/renderer/src/components/investment/InvestmentTab.tsx`
- `src/renderer/src/components/investment/InvestmentPane.tsx`
- `src/renderer/src/components/investment/workspace-object-opener.ts`
- `src/renderer/src/components/investment/ChatKnowledgeSettingsControl.tsx`
- `src/renderer/src/components/investment/chart-series.worker.ts`
- `src/renderer/src/components/investment/chart-compute.worker.ts`
- `src/renderer/src/components/investment/world-canvas/world-canvas-layout.worker.ts`
- `src/renderer/src/components/automations/LocalPrograms.tsx`
- `src/renderer/src/components/automations/LocalProgramRow.tsx`
- `src/renderer/src/components/automations/ProgramForm.tsx`
- `src/renderer/src/components/automations/ProgramControls.tsx`
- `src/renderer/src/components/automations/ProgramTargets.tsx`
- `src/renderer/src/components/bots/`
- `src/main/bots/bot-project-session-context.ts`
- `src/renderer/src/components/automations/AutomationsScopeBar.tsx`
- `src/renderer/src/components/automations/authoring/AutomationWorkspaceField.tsx`
- `src/renderer/src/components/automations/workspace-automation-scope.ts`
- `src/renderer/src/components/automations/listing/AutomationsListPanel.tsx`
- `src/renderer/src/components/automations/listing/use-automations-page-list-state.ts`
- `src/renderer/src/components/automations/authoring/AutomationEditorPromptSection.tsx`
- `src/renderer/src/components/automations/authoring/AutomationPrecheckFields.tsx`
- `src/renderer/src/components/automations/authoring/AutomationTemplateEmptyState.tsx`
- `src/renderer/src/components/automations/authoring/automation-templates.ts`
- `src/renderer/src/components/native-chat/composer/controls/use-native-chat-knowledge-toggle.ts`
- `src/renderer/src/components/tab-bar/model/TabBarItemRow.tsx`
- `src/renderer/src/components/tab-group/TabGroupPanel.tsx`
- `src/renderer/src/i18n/locales/en.json`
- `src/shared/app-lifecycle/identity/loupist-product.json`
- `src/shared/app-lifecycle/identity/loupist-profile.ts`
- `src/shared/app-lifecycle/identity/loupist-mobile-companion.ts`
- `src/shared/backend/desktop-core-owner-switch.ts`
- `src/shared/loupist/`
- `src/shared/chart.ts`
- `src/shared/chart-sample.ts`
- `src/shared/chart-tail.ts`
- `src/shared/desktop-assets.ts`
- `src/shared/world-processing.ts`
- `src/shared/world-editor.ts`
- `src/shared/chart-script/`
- `src/shared/chart-compute/`
- `src/shared/rpc-contract/`
- `src/shared/rpc-contract/loupist-params.ts`
- `src/shared/rpc-contract/loupist-execution-params.ts`
- `src/shared/rpc-contract/investment-params.ts`
- `src/shared/rpc-contract/chart-params.ts`
- `src/shared/rpc-contract/program-params.ts`
- `src/shared/rpc-contract/rpc-params-catalog.generated.ts`
- `src/shared/automations/workspace-signal.ts`
- `src/shared/automations/scheduling/`
- `src/shared/bots/bot-templates.ts`
- `src/shared/bots/bot-template-catalog/loupist.ts`
- `src/shared/bots/bot-template-catalog/coding.ts`
- `src/shared/bots/bot-template-catalog/ops-personal.ts`
- `src/shared/bots/bot-template-catalog/planning.ts`
- `src/shared/bots/bot-template-catalog/releases.ts`
- `src/shared/bots/bot-template-catalog/support.ts`
- `src/shared/bots/bot-connectors-view.ts`
- `src/shared/bots/bot-event-relay.ts`
- `src/shared/workspace-layout/`
- `src/shared/workspace-layout/tab-groups/tab-types.ts`
- `src/shared/workspace-layout/commands/workspace-layout-simulator-tab.ts`
- `src/cli/`
- `src/cli/index.ts`
- `src/cli/loupist/`
- `src/cli/specs/loupist.ts`
- `src/cli/specs/loupist-investment.ts`
- `src/cli/specs/lens.ts`
- `src/cli/skills/guides/`
- `src/cli/skills/stubs/`
- `src/cli/automations/`
- `src/cli/bots/`
- `src/cli/discovery/loupist-flag-help.ts`
