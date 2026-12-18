# 10. 에이전트와 앱의 연결부

> 설명 기준 커밋: `77208aa3fa` (2026-12-17 커밋) · 작성일: 2026-12-18
> 이 문서는 개발자용 구조 설명입니다. 경로는 저장소 루트 기준이며 줄 번호는 쓰지 않습니다.
> 표기: [확인] 코드를 직접 읽어 확인 · [코드 추론] 이름·구조·임포트로 판단 · [미확인] 확인 못 함

에이전트(터미널이나 Native Chat에서 도는 claude, codex 등)가 `loupist` 명령으로 앱의 World·Lens·차트·Portfolio·Watchlist·My code를 다루는 길을 설명합니다. 이 길이 이 앱의 "에이전트가 할 수 있는 일과 없는 일"을 정하는 곳이라서, 승인·접근 검사가 어디에 있는지를 중심으로 적었습니다. 전체 지도는 [01-architecture.md](./01-architecture.md) 5절과 7절을, 용어는 [02-glossary.md](./02-glossary.md)를 보세요.

## 1. 전체 흐름

앱 안에는 두 개의 진입로가 있고, 둘 다 `src/main/loupist/host.ts`의 `registerLoupist`가 묶은 처리기로 들어갑니다.

| 진입로 | 경로 | 호출자 |
| --- | --- | --- |
| RPC | `loupist` CLI(`src/cli/`) → 로컬 RPC(`src/main/runtime/rpc/`) → 메서드 → `src/main/loupist/` | 에이전트, 사람의 터미널 |
| IPC | 렌더러 → preload(`src/preload/api/knowledge-bridge.ts`의 `workspaceApi`) → `ipcMain.handle('loupist:*')`(`host.ts`) | 사용자가 앱을 직접 쓸 때 |

RPC 메서드는 두 파일에 나뉘어 등록되어 있습니다 [확인].

| 메서드 | 정의 | 요청 스키마 | 처리 |
| --- | --- | --- | --- |
| `investment.lens`, `investment.programs`, `investment.portfolio`, `investment.knowledge` | `src/main/loupist/rpc.ts`의 `workspaceMethods` | `LensParams`, `ProgramParams`, `PortfolioParams`, `KnowledgeParams` | `runWorkspaceRequest` → `registerWorkspaceService`로 등록된 서비스(`host.ts`) |
| `investment.chart` | `src/main/runtime/rpc/methods/loupist-execution.ts` | `ChartParams` | `runChartRequest`(`src/main/loupist/chart-control.ts`) |
| `investment.command` | 같은 파일 | `InvestmentParams` | `runInvestmentRequest`(`src/main/loupist/watchlist-control.ts`) |
| `loupist.execution` | 같은 파일 | `LoupistExecutionParams` | `executeNative`(`src/main/loupist/native-host.ts`) |

- 모든 메서드는 `permission: 'workspace'`, `share: 'not-shared'`입니다. 메서드 묶음은 `src/main/runtime/rpc/methods/rpc-method-registry.ts`가 `LOUPIST_EXECUTION_METHODS`로 펼쳐 등록하고, `src/main/runtime/rpc/methods/lazy-rpc-method-groups.ts`에도 지연 로드 항목이 있습니다 [확인].
- `runWorkspaceRequest`는 호출자를 먼저 거릅니다. 플러그인이거나, 호출자 종류가 `local-cli`가 아니거나, 페어링된 기기이거나, 호출 범위가 소유자(`owner`)가 아니거나, orchestration의 `peer`이면 `denied`로 끊고, 서비스가 등록되어 있지 않으면 `unsupported_host`입니다 [확인]. 서비스는 `registerLoupist`의 `bind` 단계에서 등록되므로, `registerDesktopAssets`가 실패해 `bind`까지 가지 못하면 이 네 메서드는 `unsupported_host`로 끝납니다(01 문서 6-1절).
- `investment.chart`와 `investment.command`는 `requireLocalAssetAccess`로 같은 조건(플러그인·원격·peer 거부)을 더 걸고, 봇의 홈 워크스페이스에서 온 호출이 다른 워크스페이스의 차트·관심 목록을 건드리는 것을 막습니다(오류 문구 "Use this bot’s own workspace for charts and watchlists.") [확인].
- CLI 쪽 처리기는 `src/cli/dispatch/handler-group-manifest.ts`의 `loupist-execution` 그룹이 `LOUPIST_COMMAND_SPECS`의 명령 경로를 키로 삼아 `src/cli/loupist/execution.ts`의 `LOUPIST_HANDLERS`를 지연 로드합니다 [확인].
- 같은 명령도 `world`·`lens`로 시작하면 `workspace.ts`가 내부적으로 `knowledge` 그룹으로 바꿔서 `investment.knowledge`·`investment.lens`로 보냅니다 [확인].

### 1-1. CLI 처리기가 하는 일 (`src/cli/loupist/`)

- 워크스페이스 선택: `--workspace <id>`가 있으면 `id:<id>`로, 없으면 현재 폴더에서 `resolveCurrentWorktreeSelector`로 정합니다 [확인].
- 채팅에서 불린 경우: 채팅 호출자 신호가 환경에 있는데 원격이거나 같은 호스트 환경 변수가 불완전하면 `session_caller_missing`으로 거절합니다("This chat session could not be identified on this host...") [확인]. 즉 세션을 확인할 수 없는 채팅은 로컬 CLI 접근으로 떨어지지 않습니다.
- 입력: `knowledge ingest`는 `--stdin`이 필수이고 `--source`는 거절하며, `--authority` 플래그는 `knowledge` 계열 전체에서 거절합니다. stdin은 UTF-8만 받고 한 번에 최대 1 MiB(`1048576`바이트)입니다. 원문(`source`) 모드는 BOM까지 바이트 그대로 보존합니다(Knowledge 인용 때문) [확인: `src/cli/loupist/input.ts`, `workspace.ts`].
- 요청은 `*.safeParse`로 Zod 스키마에 먼저 맞춰 보고, 실패하면 `invalid_argument`("Check the workspace, command flags and UTF-8 input.")로 끝냅니다. 통과한 값만 `client.call('investment.…')`로 보냅니다 [확인].
- `execution ...` 명령은 `--json`이 필수이고 stdin 입력은 16 KiB 이하이며 허용하는 키는 `input`, `agent`, `queue`, `schema`, `schemaVersion`, `deadline`뿐입니다 [확인: `src/cli/loupist/execution.ts`].

근거:
- `src/main/loupist/host.ts`
- `src/main/loupist/rpc.ts`
- `src/main/loupist/chart-control.ts`
- `src/main/loupist/watchlist-control.ts`
- `src/main/loupist/native-host.ts`
- `src/main/runtime/rpc/`
- `src/main/runtime/rpc/methods/loupist-execution.ts`
- `src/main/runtime/rpc/methods/rpc-method-registry.ts`
- `src/main/runtime/rpc/methods/lazy-rpc-method-groups.ts`
- `src/preload/api/knowledge-bridge.ts`
- `src/cli/dispatch/handler-group-manifest.ts`
- `src/cli/loupist/execution.ts`
- `src/cli/loupist/workspace.ts`
- `src/cli/loupist/input.ts`

### 1-2. `loupist.execution`: 프로그램이 기존 채팅에 요청 보내기

`loupist.execution`은 다른 메서드와 성격이 다릅니다. 로컬 프로그램(My code 등)이 이미 열려 있는 구조화 채팅 세션에 요청 한 건을 보내고, 그 채팅의 에이전트가 낸 답을 검증된 형태로 되받는 통로입니다 [확인: `loupist-execution-params.ts`의 `call`/`result` 모드, `native-host.ts`의 `sendAgentTurn`]. 스킬 설명도 "Send a program request to an existing chat and recover or claim its typed result."입니다(`skills/loupist-execution/SKILL.md`).

- 동작(`action`): `call`(요청 보내기. `mode`는 `dispatch` 또는 `result`), `show`, `results`, `wait`(최대 60초), `claim`, `cancel`입니다. CLI 명령은 `execution agent call`, `execution run show|wait|results|claim|cancel`입니다 [확인].
- `result` 모드는 `schema`(문자열·불리언·정수·숫자 필드의 평평한 객체, 필드 최대 32개)와 `deadline`을 함께 받습니다. 답은 `{"type":"loupist.result","version":1,"runId":...,"result":{...}}` 형식이어야 하고, 16 KiB 이하이며, `runId`와 필드 이름·타입이 스키마와 정확히 같아야 인정합니다(`parseResult`) [확인: `src/main/loupist/contract.ts`]. 옛 형식 `aie.result`도 구분해 읽는 코드가 있습니다.
- 호출자 검증(`executeNative`): `local-cli` 소유자이거나(또는 `agent`가 있는 페어링 기기), 세션이 `bot-group-`으로 시작하지 않고, 해당 구조화 세션의 위치가 요청의 워크스페이스와 같으며, 프로젝트 설정이 `ready`인 로컬 워크스페이스여야 합니다. 세션이 읽기 전용이거나 소유권이 바뀌면 `denied`, 더 이상 실행 중이 아니면 `stale`입니다 [확인].
- 실행 기록(영수증)은 프로필 폴더의 `execution-v1.sqlite`에 워커 스레드 `loupist-receipts`가 저장합니다(`src/main/loupist/receipts.ts`, `src/main/loupist/receipt-client.ts`) [확인: 01 문서 5절]. 요청 ID가 같으면 같은 기록으로 이어 받고, `claim`은 원래 요청 ID로 한 번만 인정됩니다 [코드 추론: CLI 명세의 요약문 "Claim a verified answer once using its original request ID."와 `invocation.ts`의 동작 분기 이름. 세부 상태 전이는 읽지 않음 [미확인]].

근거:
- `src/shared/rpc-contract/loupist-execution-params.ts`
- `src/main/loupist/native-host.ts`
- `src/main/loupist/invocation.ts`
- `src/main/loupist/turns.ts`
- `src/main/loupist/contract.ts`
- `src/main/loupist/receipts.ts`
- `src/main/loupist/receipt-client.ts`
- `src/cli/specs/loupist-investment.ts`
- `skills/loupist-execution/SKILL.md`

## 2. RPC 계약

요청 모양은 `src/shared/rpc-contract/`의 Zod 스키마가 정합니다. 모두 `z.strictObject`와 `z.discriminatedUnion`(구분 키는 `action`, 프로그램은 `program`)으로 되어 있어서 모르는 필드는 거절합니다 [확인].

| 파일 | 스키마 | 구분되는 동작 [확인] |
| --- | --- | --- |
| `src/shared/rpc-contract/loupist-params.ts` | `PortfolioParams` | `list`, `apply`, `discard`, `create`, `rename`, `history`, `summary` 등(`snapshot`/`delta` 프레임은 `portfolioFrame`) |
| 같은 파일 | `KnowledgeParams` | `ingest`(입력 최대 1 MiB), `world`(`verb`: `list`, `show`, `history`, `graph`, `search`, `paths`, `compare`, `models`, `status`, `configure`, `propose`, `apply`, `discard`, `extract`, `cancel`, `withdraw`) |
| 같은 파일 | `LensParams` | `selector`, `requestId` 선택, `lens`(`lensRequest`) |
| `src/shared/rpc-contract/chart-params.ts` | `ChartParams` | `open`, `list`, `rename`, `mode`, `delete`, `read-selection`, `timeframe`, `layout`, `study-*`, `template-*`, `compare`, `indicator`, `draw`, `draw-update`, `draw-delete`, `load`, `stream` 등. 봉 최대 `maxBars = 10000` |
| `src/shared/rpc-contract/program-params.ts` | `ProgramParams` | `list`, `show`, `logs`, `remove`, `register`, `edit`. 이름·명령·인자(최대 64개)·스케줄·연결 대상(`chart`/`portfolio`, 최대 32개)을 길이와 제어 문자까지 검사 |
| `src/shared/rpc-contract/investment-params.ts` | `InvestmentParams` | `search`, `list`, `add`, `remove` (관심 목록과 자산 검색) |
| `src/shared/rpc-contract/loupist-execution-params.ts` | `LoupistExecutionParams` | 1-2절 참조 |

- 쓰기 요청마다 `requestId`(또는 `expectedRevision`/`expectedCursor`)가 있어서, 응답이 중간에 사라져도 같은 요청을 다시 보낼 수 있고 낡은 상태 위에 쓰는 것을 막습니다 [확인: 스키마 필드. 재시도 의미론은 스킬 안내문에 있음].
- 생성 카탈로그 `src/shared/rpc-contract/rpc-params-catalog.generated.ts`는 손으로 쓰지 않고 `config/scripts/plugin-authoring/rpc-catalog/generate-rpc-params-catalog.mjs`가 호스트의 메서드 등록부(`rpc-method-registry.ts`)에서 메서드와 스키마의 연결을 뽑아 만듭니다. 생성 스크립트 이름은 `package.json`의 `generate:rpc-params-catalog`, 확인용은 `verify:rpc-params-catalog`입니다 [확인: 스크립트 앞부분과 생성 파일 머리 주석을 읽음]. 이 파일에 `investment.` 메서드 항목이 들어 있습니다 [확인: 검색 일치 6건].

근거:
- `src/shared/rpc-contract/loupist-params.ts`
- `src/shared/rpc-contract/chart-params.ts`
- `src/shared/rpc-contract/program-params.ts`
- `src/shared/rpc-contract/investment-params.ts`
- `src/shared/rpc-contract/loupist-execution-params.ts`
- `src/shared/rpc-contract/rpc-params-catalog.generated.ts`
- `config/scripts/plugin-authoring/rpc-catalog/generate-rpc-params-catalog.mjs`
- `src/main/runtime/rpc/methods/rpc-method-registry.ts`
- `package.json`

## 3. CLI 명령 명세

명령 목록과 도움말은 코드가 아니라 명세 파일이 근거입니다 [확인].

| 파일 | 담는 것 |
| --- | --- |
| `src/cli/specs/loupist.ts` | `workspaceCommands`: `automations program`·`automation program` 아래 `list`/`show`/`register`/`edit`/`logs`/`remove`(My code), `portfolio ...`, `knowledge ingest`, `knowledge world ...`와 `world ...`(`list`, `show`, `history`, `propose`, `apply`, `discard`, `withdraw`, `graph`, `search`, `paths`, `compare`, `models`, `configure`, `extract`, `status`, `cancel`), 그리고 `wikiCommands`(Lens) |
| `src/cli/specs/lens.ts` | `lens status`·`list`·`search`·`backlinks`·`page ...`·`compare`·`rules get`/`set`/`toggle`·`export`·`import`, `world export`·`world import` |
| `src/cli/specs/loupist-investment.ts` | `LOUPIST_COMMAND_SPECS`: 위 `workspaceCommands`에 더해 `chart script ...`, `chart study ...`, `chart template ...`, `chart open`·`list`·`rename`·`delete`·`mode`·`timeframe`·`indicator`·`draw`·`mark`·`zone`·`clear`·`read-selection`·`load`·`stream`, `asset search`, `watchlist list`·`add`·`remove`, `execution ...` |

- 쓰기 명령(`destructive: true`)에는 `--expected-revision` 같은 읽은 값 확인 플래그가 붙고, 명령 설명이 사용 순서를 알려 줍니다. 예: My code 등록 설명은 "Save stopped code. Review and start it in Automations → My code."입니다 [확인].
- 명령 설명이 에이전트에게 주는 제약도 명세에 있습니다. 예: `lens rules set`은 "on explicit user instruction"일 때만, `lens export`는 개인 메모·이력·My Rules를 빼고 내보냅니다 [확인].
- 처리기 쪽 파일: `src/cli/loupist/chart.ts`(차트·스터디·템플릿), `src/cli/loupist/chart-script.ts`(Chart Script), `src/cli/loupist/lens.ts`(`runWikiCommand`), `src/cli/loupist/workspace.ts`(Portfolio·Knowledge·My code), `src/cli/loupist/execution.ts`(실행·관심 목록·자산 검색) [확인: 파일 이름과 임포트].
- `loupist --help`에서 보이는 목록이 이 명세와 같은지는 CLI를 실행해 보지 않았습니다 [미확인].

근거:
- `src/cli/specs/loupist.ts`
- `src/cli/specs/lens.ts`
- `src/cli/specs/loupist-investment.ts`
- `src/cli/loupist/chart.ts`
- `src/cli/loupist/chart-script.ts`
- `src/cli/loupist/lens.ts`
- `src/cli/loupist/workspace.ts`
- `src/cli/loupist/execution.ts`

## 4. 스킬 원본과 번들

에이전트에게 명령 사용법을 알려 주는 안내문(스킬)은 편집 원본, 번들, 입구 세 층으로 되어 있습니다.

| 층 | 경로 | 하는 일 |
| --- | --- | --- |
| 편집 원본 | `src/cli/skills/guides/`(본문 `.md`와 `references/`), `src/cli/skills/stubs/`(입구 문구) | 사람이 고치는 곳. `loupist-assets.md`, `loupist-automation.md`, `loupist-chart.md`, `loupist-execution.md`, `loupist-obsidian.md`, `loupist-portfolio.md`, `loupist-research.md`, `rule-test.md`는 Loupist용으로 쓴 것 [확인: 파일 이름] |
| 생성 번들 | `src/cli/skills/bundled-skill-guides.ts` | `config/scripts/skills/bundle-generation/generate-bundled-skill-guides.mjs`가 만드는 파일(머리 주석 "Generated ... Do not edit."). `package.json`의 `generate:bundled-skill-guides`, `verify:bundled-skill-guides` |
| 입구 | `skills/` 아래 각 폴더의 `SKILL.md`(저장소 안), `resources/skills/session-bundles/`(앱이 채팅에 붙여 주는 사본) | 한두 줄짜리 입구. 본문을 싣지 않고 `loupist skills get <이름>`으로 읽게 함 |

- 입구 문구: `skills/loupist-research/SKILL.md`는 "Run loupist from the session PATH. Read `loupist skills get loupist-research` on demand."로 끝납니다. 본문은 CLI가 번들에서 꺼내 줍니다(`src/cli/skills/skill-guide-get.ts`: `--full`, `--reference`, `--references` 옵션, 호스트가 켜 둔 기능에 따라 일부 블록을 걸러냄(`skill-guide-host-gate.ts`)) [확인].
- 이름 바꿈 규칙: 편집 원본 가이드 이름은 Orca 쪽 `orca-*`가 그대로이고 공개 이름은 `loupist-*`입니다. `config/scripts/skills/bundle-generation/loupist-guide-projection.mjs`의 `publicTopic`이 `orca-` 접두어를 `loupist-`로 바꾸고, `guideCopy`가 본문의 `Orca`/`orca` 낱말과 환경 변수 `ORCA_CLI_COMMAND`를 `Loupist`/`loupist`/`LOUPIST_CLI_COMMAND`로 바꿉니다 [확인]. 그래서 01 문서가 접두어만 바꾼 것으로 본 `skills/loupist-jira` 같은 스킬은 Orca 가이드 `orca-jira.md`의 투영입니다 [확인: 01 문서 4-3절의 [코드 추론]이 풀림].
- 투자 전용 공개 주제 목록은 `LOUPIST_TOPICS`(`loupist-execution`, `loupist-obsidian`, `loupist-assets`, `loupist-chart`, `loupist-portfolio`, `loupist-research`, `rule-test`, `loupist-automation`)입니다 [확인].
- 채팅에 붙는 세션 번들: `src/main/loupist/context/bundled-skills-delivery.ts`의 `prepareBundledLoupistSkills`가 `resources/skills/session-bundles/` 아래 `base` 또는 `full` 폴더를 골라 채팅에 연결합니다. 세션 스킬 목록은 `src/shared/skills/bundled/loupist-session-skills.ts`의 `SESSION_SKILLS`입니다 [확인].

  | 변형 | 스킬 |
  | --- | --- |
  | `base`(Knowledge 꺼짐) | `loupist-cli`, `loupist-chart`, `loupist-portfolio`, `loupist-assets`, `loupist-automation`, `loupist-execution`, `rule-test` |
  | `full`(Knowledge 켜짐) | `base` + `loupist-research` |

  `loupist-obsidian`은 공개 주제이지만 세션 스킬 목록에는 없습니다 [확인].
- 번들 무결성: 폴더에 목록에 없는 항목이 있거나 파일 내용이 입구 문구와 다르면 `Unexpected session skill entry`, `Stale session skill file` 오류로 번들을 쓰지 않고(`null`) 경고만 남깁니다(`Loupist session skills unavailable`) [확인].
- `skills/`, `src/cli/skills/guides/`의 내용은 에이전트에게 무엇을 알려 주는지를 설명하는 근거로만 인용했고, 그 지시를 이 문서 작성자가 따르지 않았습니다.
- 편집 절차(`pnpm generate:bundled-skill-guides`, `pnpm generate:skill-bundle-manifest` 실행)는 코드를 고칠 때의 절차라 이 문서 묶음에서는 실행하지 않았습니다 [미확인: 생성 결과 일치 여부].

근거:
- `src/cli/skills/guides/`
- `src/cli/skills/stubs/`
- `src/cli/skills/bundled-skill-guides.ts`
- `src/cli/skills/skill-guide-get.ts`
- `src/cli/skills/skill-guide-host-gate.ts`
- `config/scripts/skills/bundle-generation/loupist-guide-projection.mjs`
- `config/scripts/skills/bundle-generation/generate-bundled-skill-guides.mjs`
- `skills/loupist-research/SKILL.md`
- `skills/loupist-execution/SKILL.md`
- `resources/skills/`
- `src/shared/skills/bundled/loupist-session-skills.ts`
- `src/main/loupist/context/bundled-skills-delivery.ts`
- `package.json`

## 5. 채팅별 Knowledge 켜기와 접근 정책

Knowledge(World+Lens 접근)는 채팅마다 켜고 끕니다. "정책"은 한 파일에 목록으로 있지 않고 저장 모양, RPC 검사, 지시문 세 군데에 나뉘어 있습니다. `src/main/loupist/context/knowledge-access-policy.ts`는 오류 문구 상수 하나(`CHAT_KNOWLEDGE_DISABLED_ERROR` = "Knowledge is turned off for this chat.")뿐입니다 [확인: 파일 전체를 읽음. 이 상수를 `desktop-chat-knowledge.ts`가 가져다 씀].

### 5-1. 저장 모양: 두 단계 설정

`src/main/loupist/context/chat-knowledge-settings.ts`의 `createChatKnowledgeStore` [확인].

- 워크스페이스마다 `{ defaultEnabled, sessions }` 한 레코드를 프로필 DB의 `chat_knowledge` 영역에 저장합니다(`StorageClient`의 `read`/`write`, 테스트 이름에 `loupist.sqlite`가 나옴). 효과적인 값 = 세션별 덮어쓰기가 있으면 그 값, 없으면 워크스페이스 기본값입니다(`effective: sessionOverride ?? workspaceDefault`).
- 기본값은 켜짐입니다(`defaultRecord()`가 `defaultEnabled: true`). 저장된 레코드가 없을 때만 해당하고, 조회 포트가 아직 등록되지 않았을 때도 `enabled: true`로 읽습니다(`readSessionKnowledgePolicy`).
- 닫는 쪽으로 실패합니다(fail-closed): 레코드가 비어 있거나, UTF-8이 깨졌거나, 모양이 틀렸거나, 세션 키가 `__proto__`·`constructor`·`prototype`이거나 Orca 세션 ID가 아니면 `defaultEnabled: false`로 읽습니다. 조회 중 오류가 나도 `enabled: false`입니다.
- 세션별 덮어쓰기는 워크스페이스당 최대 500개이고, 넘으면 오래된 켜짐 항목부터 지웁니다. 명시적 꺼짐은 유지되는 세션이면 지우지 않습니다(`pruneSessionOverrides`).
- 쓰기는 버전 비교로 충돌을 감지하고 최대 3번 재시도합니다.
- 테스트 이름은 이 정책의 근거 목록으로도 읽힙니다: "persists workspace default + per-session overrides ... with proper precedence", "binds grant-free access to host-issued launch credentials and fails closed on turnover or mismatch", "preserves explicit OFF overrides beyond 500 entries and fails closed on corrupt/invalid-UTF-8 stored records"(`src/main/loupist/context/knowledge-access-policy.test.ts`) [확인: 테스트 이름만 읽음. 본문은 읽지 않음].

### 5-2. RPC 검사: `dispatchRpc`

`src/main/loupist/desktop-chat-knowledge.ts`의 `bindChatKnowledge`가 만드는 `dispatchRpc`가 `investment.knowledge`·`investment.lens` 요청을 받습니다 [확인].

1. `workspaceAccess`로 호출자와 워크스페이스를 확인합니다(6절).
2. 호출에 세션이 붙어 있으면(`a.session`) 세션이 인증되어야 하고(`sessionAuthenticated()`), 그 세션의 Knowledge가 켜져 있어야 합니다(`store.isEnabled`). 아니면 `CHAT_KNOWLEDGE_DISABLED_ERROR`로 거절합니다.
3. 실행 직전에 캐시된 값으로 한 번 더 확인하고(`isEnabledCached`), 요청마다 중단 신호(`AbortController`)를 `active` 맵에 등록합니다. 사용자가 그 채팅의 Knowledge를 끄면 같은 워크스페이스에서 돌고 있던 요청 중 꺼진 세션의 것을 모두 중단합니다.
4. 세션 없이 오는 호출(사용자의 일반 터미널 CLI 등)은 이 켜기/끄기와 무관하게 `target.dispatch`로 갑니다 [확인: `if (!a.session) return target.dispatch(...)`]. 즉 이 스위치는 "그 채팅 세션의 에이전트"를 제한하는 것이고, 소유자 본인이 세션 없이 부르는 CLI를 막는 것이 아닙니다.
5. 설정을 바꾸는 IPC `loupist:chatKnowledge`(`get`, `setWorkspaceDefault`, `setSessionOverride`)는 신뢰된 창에서만 오고(`checkAccess(event)`), 바꾸면 Lens 지시문 기억을 지우고 `notify`로 렌더러에 알립니다. 세션 덮어쓰기는 그 세션이 같은 워크스페이스 것이어야 합니다 [확인].

### 5-3. 지시문: 에이전트에게 무엇을 알리나

`src/main/loupist/context/session-context.ts`의 `withLoupistSessionContext`가 구조화 채팅 세션의 지시문·스킬·턴 문맥을 감쌉니다 [확인].

- 세션 시작 지시문: 일반 채팅은 `loupistWorkspaceInstructions`, 봇 채팅은 기존 지시문 뒤에 `loupistBotInstructions`를 붙입니다(`src/main/loupist/context/session-instructions.ts`). 내용은 `loupist` CLI를 쓰고 `loupist skills get <이름>`을 먼저 읽을 것, 차트·관심 목록·Portfolio·자동화는 앱 기능을 먼저 쓸 것, `loupist:` 링크로 결과를 가리킬 것, Knowledge 켜짐이면 `loupist-research`를 읽고 두 라이브러리를 먼저 확인할 것 등입니다 [확인: 앞부분을 읽음. 문장 전체는 읽지 않음].
- Knowledge가 꺼져 있으면 지시문은 "Knowledge is now OFF for this chat. Stay silent about Knowledge..."이고 `loupist-research` 스킬이 번들에서 빠집니다(4절의 `base`).
- 중간에 켜기/끄기가 바뀌면 다음 턴에 변경 알림(`[Loupist workspace update: ...]`)을 덧붙입니다. 이미 전달한 상태의 지문(`loupistKnowledgeToggleKey`, SHA-256 앞 16자)과 다를 때만 붙입니다(`mergeKnowledgeDelta`) [확인].
- 봇 홈 채팅과 읽기 전용 세션은 My Rules를 받지 않거나 이 감싸기에서 제외됩니다(`isBotHome`, `isExcluded`) [확인].
- My Rules를 지시문에 싣는 조건: 그 세션의 Knowledge가 켜져 있고, 소유자의 채팅(`chatTabPersonOf(sessionId) === 'owner'`)이며, 팀원 채팅·기록된 워커 세션이 아닐 때만 읽습니다(`readRules`) [확인].
- 사용자가 직접 친 "My Rules: ..."·"My Rules on/off"·"Lens method: ..."(한국어 "내 규칙", "렌즈 원칙" 포함)는 데스크톱이 찍은 평문 메시지(`typedBy.by === 'host'`)일 때만 지문으로 기억되고, 에이전트가 같은 내용의 `rules.set`·`rules.toggle`·`method` 페이지 쓰기를 하면 `takeLensInstruction`이 지문을 비교해 승인합니다(`src/main/loupist/context/lens-instruction.ts`, 호출은 `src/main/loupist/lens-wiki/service.ts`). 즉 에이전트가 My Rules를 마음대로 고칠 수 없고, 사용자의 지시와 바이트 단위로 같은 변경만 통과합니다 [확인].

### 5-4. 렌더러: 켜기/끄기 UI와 채팅 표시 (U3)

- 스위치: `src/renderer/src/components/native-chat/composer/controls/use-native-chat-knowledge-toggle.ts`가 `window.api.loupist.chatKnowledge`로 상태를 읽고 바꿉니다. 노출 조건(`eligible`)은 메인 창, 로컬 실행, 워크스페이스·세션 ID 있음, (봇 워크스페이스라면) 자기 봇이고 공유 보기가 아님, 봇 소유 폴더 워크스페이스가 아님입니다. 칩은 `NativeChatComposerKnowledgeChip.tsx`, 설정 컨트롤은 `src/renderer/src/components/investment/ChatKnowledgeSettingsControl.tsx`입니다 [확인: 훅을 읽음. 나머지는 이름만].
- Native Chat 안에서 World/Lens 결과가 그려지는 경로(U3): Native Chat은 World/Lens 결과를 직접 렌더링하지 않습니다 [확인]. 에이전트가 답에 넣은 `loupist:` 링크(예: `loupist:world/graph`, `loupist:lens/...`, `loupist:chart/<id>`)를 클릭하면 `use-native-chat-link-actions.ts`의 `followLoupistLink`가 `src/renderer/src/components/investment/open-chat-object.ts`의 `openChatObject`로 해당 객체의 투자 탭을 엽니다(열지 못하면 "This view is unavailable in the current workspace." 토스트). 링크는 읽기 전용 목적지만 받고 호스트·워크스페이스는 링크가 아니라 채팅이 정합니다(`src/shared/loupist/object-link.ts`의 `parseLoupistObjectLink`, ID 형식 검사 포함) [확인]. 어시스턴트 메시지에 `loupist:`가 있으면 `NativeChatAssistantMessageRow.tsx`가 My code 프로그램 카드(`NativeChatProgramCards.tsx`)를 메시지 아래에 붙입니다 [확인: 조건과 `loupist:programs/<id>` 열기까지].
- World/Lens 화면 자체는 투자 탭의 `KnowledgeHub`가 그리며 Native Chat 안에 있지 않습니다(01 문서 6-2절).

근거:
- `src/main/loupist/context/knowledge-access-policy.ts`
- `src/main/loupist/context/knowledge-access-policy.test.ts`
- `src/main/loupist/context/chat-knowledge-settings.ts`
- `src/main/loupist/context/session-instructions.ts`
- `src/main/loupist/context/session-context.ts`
- `src/main/loupist/context/lens-instruction.ts`
- `src/main/loupist/desktop-chat-knowledge.ts`
- `src/main/loupist/desktop-controls.ts`
- `src/main/loupist/lens-wiki/service.ts`
- `src/shared/loupist/bridge.ts`
- `src/shared/loupist/object-link.ts`
- `src/renderer/src/components/native-chat/composer/controls/use-native-chat-knowledge-toggle.ts`
- `src/renderer/src/components/native-chat/composer/controls/NativeChatComposerKnowledgeChip.tsx`
- `src/renderer/src/components/investment/ChatKnowledgeSettingsControl.tsx`
- `src/renderer/src/components/investment/open-chat-object.ts`
- `src/renderer/src/components/native-chat/links/actions/use-native-chat-link-actions.ts`
- `src/renderer/src/components/native-chat/messages/rows/NativeChatAssistantMessageRow.tsx`
- `src/renderer/src/components/native-chat/NativeChatProgramCards.tsx`

## 6. 쓰기 요청 검증

세 파일이 역할을 나눕니다. 에이전트의 요청이든 사용자의 요청이든 같은 길을 지납니다.

### 6-1. `contract.ts`: 공통 규칙

- `requireThat(조건, 이유)`가 거짓이면 이유 문자열로 예외를 냅니다. 거절 사유(`denied`, `unavailable`, `stale`, `conflict`, `unverified`, `mismatch` 등)가 이 한 줄 함수로 던져집니다 [확인].
- `Principal`(`hostId`, `projectId`, `workspaceId`, `viewerId`, `callerKey`)은 "호스트의 경로·호출자 확인 결과로만 채우고 stdin에서 읽지 않는다"는 주석이 붙은 타입입니다. `key(...)`는 `aie.v1.<domain>` 도메인 지문(SHA-256 계열)으로 값을 묶습니다 [확인]. `aie` 접두어는 이름을 바꾸기 전 식별자를 호환성 때문에 유지한 것으로 보입니다 [코드 추론].
- `parseResult`는 1-2절의 결과 프레임 검증입니다.

### 6-2. `workspace-access.ts`: 워크스페이스와 호출자 확인 (U5)

`Access` 핸들을 만드는 곳입니다 [확인: 파일 전체를 읽음].

- `workspaceAccess(state, selector, attached, ctx?)`가 워크스페이스 선택자(`id:...`)를 프로필·프로젝트·워크스페이스 범위(`scope`)로 풀고(`resolveWatchOwner`, `watchlistScope`) `current()` 함수를 돌려줍니다. 이후 모든 단계가 `current()`를 다시 불러서, 중간에 창이 닫히거나 워크스페이스가 바뀌었거나 호출이 중단되었으면 `denied`로 끝납니다.
- RPC 호출(`ctx`가 있음)이면: 플러그인, `peer` 호출자, 호출 컨텍스트의 런타임 불일치, 중단된 신호를 거절합니다. 세션 주장이 있으면(활성 에이전트 세션 ID, 구조화 세션 증거, 세션 호출자 토큰 중 하나) `orchestrationCaller`의 `sessionId`와 `verifiedLaunch`가 모두 있어야 하고, 하나라도 빠지면 로컬 CLI 접근으로 넘어가지 않고 `denied`입니다("Never let an incomplete chat claim fall through to local CLI access").
- 세션이 있는 호출은 `current()`에서 매번 다음을 다시 확인합니다: 세션 레코드의 `createdAt`·`currentFence`가 시작 때와 같고 `verifiedLaunch.fence`와 일치, 소유자 프로세스 관측이 살아 있고(`agentSessionOwnerObservationIsLive`) 시작 토큰(`spawnToken`)이 같음, 그 세션의 호출자 자격 증명이 활성(`hasActiveSessionCallerCredential`), 호출자·세션의 워크스페이스가 요청 워크스페이스와 같음, 채팅이 소유자의 것이고 팀원 채팅·기록된 워커 세션이 아님 [확인].
- `workspaceRoomAccess`는 RPC·세션 귀속 없이 데스크톱 내부(방)가 쓰는 핸들입니다. `desktopReader`는 사용자 자격(`actor: 'user'`)의 World 읽기 문맥을 만들어 주는 함수입니다. `lensHost`는 Lens에 넘길 `access`와 신호를 묶습니다 [확인].

### 6-3. `desktop-controls.ts`: 신뢰된 창과 승인

- `focused()`는 메인 창이 있고 파괴되지 않았고 포커스를 가졌는지 확인하고, 아니면 `trusted_confirmation_required`로 끝냅니다 [확인]. "창이 포커스를 가진 상태"를 사용자가 앞에 있다는 신호로 씁니다.
- `needsFocus(req)`는 읽기 동사(`list`, `show`, `models`, `status`, `configure`, `history`, `graph`)와 읽기 동작(`list`, `history`, `summary`)이 아니면 참입니다 [확인]. `desktop-room.ts`는 `ctx`가 없는(= 렌더러 IPC에서 온) 쓰기에만 `focused()`를 요구합니다. 에이전트(RPC)의 쓰기는 이 검사를 받지 않고 대신 6-2절의 세션 검사를 받습니다. Knowledge 켜기 검사는 World·Lens 요청에만 적용되고, Portfolio 요청은 세션이 인증되면 되고 그 채팅의 Knowledge 켜기 여부와 무관합니다(`desktop-room.ts`의 `valid()`에서 `PortfolioParams`로 해석되면 `isChatKnowledgeEnabled` 검사를 건너뜀) [확인].
- World 제안의 수락·거절(`manage`의 `accept`/`reject`), World 초기화·기록 복원 확인 대화상자(`confirmTransition`)는 `focused()`를 요구합니다. 에이전트는 제안(`world propose`)까지만 하고 적용은 사용자의 앱 안 승인으로 끝납니다 [확인: `desktop-room.ts`의 `manage`, 에러 `approval_required`].
- IPC 입력은 `control`, `chatKnowledgeControl` 스키마(`z.strictObject`)로 검사합니다. `notify`는 변경이 확정된 뒤 `loupist:changed`를 렌더러에 보냅니다 [확인].
- My code 시작 승인 대화상자(`desktop-programs.ts`)와 MCP 추가 승인(7절)도 같은 `focused()` 계열 검사를 씁니다(14 문서에서 다룸).

근거:
- `src/main/loupist/contract.ts`
- `src/main/loupist/workspace-access.ts`
- `src/main/loupist/desktop-controls.ts`
- `src/main/loupist/desktop-room.ts`
- `src/main/loupist/desktop-programs.ts`
- `src/main/loupist/watchlist-owner.ts`
- `src/main/loupist/investment-storage.ts`
- `src/main/loupist/world/publisher.ts`

## 7. 지원 에이전트와 MCP

### 7-1. 지원 에이전트 목록

- 지원 에이전트의 형(`TuiAgent`)은 `src/shared/agent-launch/catalog/tui-agent.ts`에 있고 기준 커밋에서 47개 항목입니다(`claude`, `codex`, `gemini`, `grok`, `opencode`, `cursor`, `copilot`, `pi` 등) [확인: 항목 수를 셈]. Orca 쪽 목록 파일이고, Loupist가 목록을 줄이는 코드는 이 파일에서 찾지 못했습니다 [코드 추론: 파일 내용만 봄]. `AGENTS.md`는 "Preserve support for every Orca agent provider."를 원칙으로 둡니다 [확인].
- 에이전트 실행 코드는 `src/main/agent-launch/`, 구조화 채팅은 `src/main/native-chat/`, 제공자별 폴더(`src/main/claude/`, `src/main/codex/` 등)에 있습니다(01 문서 5절) [코드 추론: 폴더 이름].
- World 처리(사실 추출)는 이 중 일부만 씁니다. 처리용 에이전트 12종(`claude`, `codex`, `antigravity`, `grok`, `cursor`, `pi`, `opencode`, `opencode2`, `kimi`, `dsh`, `jcode`, `omp`)은 `src/main/loupist/processing/orca-agent.ts`의 `WORLD_PROCESSING_AGENTS`에 따로 정해져 있습니다 [확인]. 후보 구성과 실행 방식은 [11-world-knowledge.md](./11-world-knowledge.md)에서 다룹니다.

### 7-2. MCP

- 워크스페이스에 MCP 서버를 더하는 길은 `loupist mcp add`(`src/cli/mcp/mcp-add.ts`) → RPC(`server`가 들어 있는 요청이 `registerWorkspaceService`의 서비스로 감) → `addWorkspaceMcpServer`(`src/main/loupist/desktop-mcp.ts`) 순서입니다 [확인: `host.ts`의 `'server' in req` 분기].
- 승인: 에이전트는 서버를 직접 더하지 못합니다. `addWorkspaceMcpServer`는 메인 창이 보이고 최소화되지 않았고 포커스를 가진 상태에서만 승인 대화상자를 띄우고("Focus the Loupist desktop window and retry to review the MCP server."), 동시에 하나만 받으며("Another MCP server is awaiting desktop approval."), 숨은 서식 문자가 있거나 1600자를 넘는 설명은 거절합니다. 원격 주소는 차단 목록(`blockedUpstream`)을 먼저 확인합니다 [확인]. 대화상자는 "Agents can run this command with your permissions without asking again."(명령형) 또는 "Agents can send data to this address."(주소형) 경고를 보여 줍니다 [확인].
- MCP의 나머지 기반(목록 `mcp list`, 에이전트 파일에 쓰이는 `mcp connect`·`mcp exec`·`mcp stdio-bridge`, 호스트 쪽 `src/main/mcp-servers/`)은 Orca 코드이고, CLI 도움말·주석에 `orca` 이름이 남은 곳이 있습니다 [확인: `src/cli/mcp/mcp-connect.ts` 머리 주석]. 세부는 읽지 않았습니다 [미확인].
- 지시문은 에이전트에게 "MCP 설정은 `loupist mcp list --json`, `loupist mcp add --help`로 확인하고, 추가는 사용자만 승인하며, Computer Use로 MCP 설정·승인 화면을 만지지 말라"고 알립니다(`session-instructions.ts`) [확인].

근거:
- `src/shared/agent-launch/catalog/tui-agent.ts`
- `src/main/agent-launch/`
- `src/main/native-chat/`
- `src/main/loupist/processing/orca-agent.ts`
- `src/main/loupist/processing/desktop-agent-catalog.ts`
- `src/main/loupist/desktop-mcp.ts`
- `src/cli/mcp/mcp-add.ts`
- `src/cli/mcp/mcp-list.ts`
- `src/cli/mcp/mcp-connect.ts`
- `src/cli/mcp/mcp-exec.ts`
- `src/cli/mcp/mcp-stdio-bridge.ts`
- `src/main/mcp-servers/`
- `AGENTS.md`

## 근거 경로

- `AGENTS.md`
- `package.json`
- `config/scripts/plugin-authoring/rpc-catalog/generate-rpc-params-catalog.mjs`
- `config/scripts/skills/bundle-generation/generate-bundled-skill-guides.mjs`
- `config/scripts/skills/bundle-generation/loupist-guide-projection.mjs`
- `resources/skills/`
- `skills/loupist-execution/SKILL.md`
- `skills/loupist-research/SKILL.md`
- `src/cli/dispatch/handler-group-manifest.ts`
- `src/cli/loupist/chart-script.ts`
- `src/cli/loupist/chart.ts`
- `src/cli/loupist/execution.ts`
- `src/cli/loupist/input.ts`
- `src/cli/loupist/lens.ts`
- `src/cli/loupist/workspace.ts`
- `src/cli/mcp/mcp-add.ts`
- `src/cli/mcp/mcp-connect.ts`
- `src/cli/mcp/mcp-exec.ts`
- `src/cli/mcp/mcp-list.ts`
- `src/cli/mcp/mcp-stdio-bridge.ts`
- `src/cli/skills/bundled-skill-guides.ts`
- `src/cli/skills/guides/`
- `src/cli/skills/skill-guide-get.ts`
- `src/cli/skills/skill-guide-host-gate.ts`
- `src/cli/skills/stubs/`
- `src/cli/specs/lens.ts`
- `src/cli/specs/loupist-investment.ts`
- `src/cli/specs/loupist.ts`
- `src/main/agent-launch/`
- `src/main/loupist/chart-control.ts`
- `src/main/loupist/context/bundled-skills-delivery.ts`
- `src/main/loupist/context/chat-knowledge-settings.ts`
- `src/main/loupist/context/knowledge-access-policy.test.ts`
- `src/main/loupist/context/knowledge-access-policy.ts`
- `src/main/loupist/context/lens-instruction.ts`
- `src/main/loupist/context/session-context.ts`
- `src/main/loupist/context/session-instructions.ts`
- `src/main/loupist/contract.ts`
- `src/main/loupist/desktop-chat-knowledge.ts`
- `src/main/loupist/desktop-controls.ts`
- `src/main/loupist/desktop-mcp.ts`
- `src/main/loupist/desktop-programs.ts`
- `src/main/loupist/desktop-room.ts`
- `src/main/loupist/host.ts`
- `src/main/loupist/investment-storage.ts`
- `src/main/loupist/invocation.ts`
- `src/main/loupist/lens-wiki/service.ts`
- `src/main/loupist/native-host.ts`
- `src/main/loupist/processing/desktop-agent-catalog.ts`
- `src/main/loupist/processing/orca-agent.ts`
- `src/main/loupist/receipt-client.ts`
- `src/main/loupist/receipts.ts`
- `src/main/loupist/rpc.ts`
- `src/main/loupist/turns.ts`
- `src/main/loupist/watchlist-control.ts`
- `src/main/loupist/watchlist-owner.ts`
- `src/main/loupist/workspace-access.ts`
- `src/main/loupist/world/publisher.ts`
- `src/main/mcp-servers/`
- `src/main/native-chat/`
- `src/main/runtime/rpc/`
- `src/main/runtime/rpc/methods/lazy-rpc-method-groups.ts`
- `src/main/runtime/rpc/methods/loupist-execution.ts`
- `src/main/runtime/rpc/methods/rpc-method-registry.ts`
- `src/preload/api/knowledge-bridge.ts`
- `src/renderer/src/components/investment/ChatKnowledgeSettingsControl.tsx`
- `src/renderer/src/components/investment/open-chat-object.ts`
- `src/renderer/src/components/native-chat/NativeChatProgramCards.tsx`
- `src/renderer/src/components/native-chat/composer/controls/NativeChatComposerKnowledgeChip.tsx`
- `src/renderer/src/components/native-chat/composer/controls/use-native-chat-knowledge-toggle.ts`
- `src/renderer/src/components/native-chat/links/actions/use-native-chat-link-actions.ts`
- `src/renderer/src/components/native-chat/messages/rows/NativeChatAssistantMessageRow.tsx`
- `src/shared/agent-launch/catalog/tui-agent.ts`
- `src/shared/loupist/bridge.ts`
- `src/shared/loupist/object-link.ts`
- `src/shared/rpc-contract/chart-params.ts`
- `src/shared/rpc-contract/investment-params.ts`
- `src/shared/rpc-contract/loupist-execution-params.ts`
- `src/shared/rpc-contract/loupist-params.ts`
- `src/shared/rpc-contract/program-params.ts`
- `src/shared/rpc-contract/rpc-params-catalog.generated.ts`
- `src/shared/skills/bundled/loupist-session-skills.ts`
