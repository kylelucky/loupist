# 02. 용어집

> 설명 기준 커밋: `77208aa3fa` (2026-12-17 커밋) · 작성일: 2026-12-17
> 이 문서는 개발자용 구조 설명입니다. 경로는 저장소 루트 기준이며 줄 번호는 쓰지 않습니다.
> 표기: [확인] 코드를 직접 읽어 확인 · [코드 추론] 이름·구조·임포트로 판단 · [미확인] 확인 못 함

Loupist 용어, 코드 안의 이름·폴더, Orca에서 온 용어를 한 표에 모았습니다. 용어의 한국어 표기는 한국어 UI 번역 파일 `src/renderer/src/i18n/locales/ko.json`에 이미 있는 번역어를 우선했습니다. 번역어가 없거나 영어를 그대로 쓰는 용어는 그렇게 적었습니다. 이 저장소가 Orca 전체 위에 투자 기능을 얹은 구조라서 같은 말이 두 쪽에서 다른 뜻으로 쓰이는 곳이 있습니다. 표 아래 "혼동 주의 모음"을 함께 보세요.

## 1. 용어표

| 용어 (한국어 UI 표기) | 뜻 | 코드에서의 이름·폴더 | Orca 쪽 대응 또는 혼동 주의 |
| --- | --- | --- | --- |
| World (UI도 "World" 그대로) | 에이전트가 조사하면서 쌓는 사실·공급망 관계 그래프. 각 관계와 수치가 원문 구절에 연결됨(README의 설명) | `src/main/loupist/world/`, `src/main/loupist/graph/`, `src/main/loupist/knowledge/`, Rust `crates/loupist-knowledge/src/world.rs`, 화면 `src/renderer/src/components/investment/world-canvas/`, CLI `knowledge world`·`world export`·`world import`(`src/cli/specs/loupist.ts`, `src/cli/specs/lens.ts`) | Orca에는 없음. 폴더 `src/main/loupist/knowledge/`는 Knowledge 전체가 아니라 World 쪽 입력 처리(ingest 등) 일부로 보임 [코드 추론: 파일 이름] |
| Lens (UI도 "Lens" 그대로. 검색 키워드 번역은 "렌즈") | Markdown 위키 + 정확 소수 Checks. 페이지, 인용, 비교, 내보내기·가져오기 | `src/main/loupist/lens-wiki/`, `src/shared/loupist/lens.ts` 등 `lens-` 접두 파일들, 화면 `src/renderer/src/components/investment/`의 `Lens` 접두 컴포넌트 파일 16개, CLI `lens status`·`list`·`search`·`compare`·`export`·`import`(`src/cli/specs/lens.ts`) | Orca에는 없음 |
| Knowledge (지식) | 채팅에서 켜는 기능. 켜진 채팅에만 World와 Lens의 기록 읽기·수정과 지시문이 주어짐(`ko.json`의 `chatKnowledgeHint`: "대화별로 끌 수 있습니다") | `src/main/loupist/desktop-chat-knowledge.ts`, `src/main/loupist/context/knowledge-access-policy.ts`, Rust 크레이트 이름 `loupist-knowledge`, 허브 화면 `src/renderer/src/components/investment/KnowledgeHub.tsx`, CLI `knowledge ingest`·`knowledge world` | "Knowledge"는 ① 채팅에서 켜는 기능 이름, ② World+Lens를 묶어 부르는 이름, ③ Rust 크레이트·SQLite 저장소 이름으로 쓰임. 정책 파일의 세부 내용은 P2의 10 문서에서 읽음 [미확인] |
| Knowledge 애드온 (`knowledge.node`) | Rust 저장소를 Node에서 부르는 네이티브 모듈. macOS와 Windows에서만 등록됨 | `native/loupist-knowledge-node/`, `src/main/loupist/knowledge-addon.ts`, `src/main/loupist/desktop-knowledge.ts` | 개발 실행에서는 `LOUPIST_DEV_KNOWLEDGE_SHA256`이 없으면 등록되지 않음(01 문서 6절) |
| Native Charts (차트) | Loupist가 직접 그리는 차트(캔들, 지표, 그림). 에이전트가 사용자가 그린 선과 값을 읽을 수 있음(README) | `src/main/loupist/`의 `chart-` 접두 파일들, `src/main/loupist/desktop-charts.ts`, 화면 `src/renderer/src/components/investment/ChartSurface.tsx`·`chart-engine.ts`, 계산 `src/shared/chart-compute/` | UI는 "차트". "Native Charts"라는 말의 번역어는 `ko.json`에 없음 [확인: 정확 일치 검색]. 이름의 "Native"는 Orca의 Native Chat과 무관 |
| Chart Script (UI도 "Chart Script" 그대로) | 사용자 지표·오버레이·`signal(...)`을 쓰는 Loupist 자체 지표 언어(README: clean-room indicator language) | `src/shared/chart-script/`(19개 파일), `src/main/loupist/chart-script.ts`, 편집기 `src/renderer/src/components/investment/ChartScriptEditor.tsx` | Orca에는 없음. lexer → parser → compiler 구조는 P2의 13 문서에서 [미확인] |
| Signal (신호) | Chart Script의 `signal(...)`이 낼 수 있는 알림. 연결된 자동화를 깨울 수 있음 | `src/main/loupist/chart-signals.ts`, `src/main/loupist/desktop-chart-signals.ts`, `src/shared/automations/workspace-signal.ts` | 지표 설정의 `Signal`, `Signal length` 필드는 번역어가 "시그널", "시그널 기간"으로 따로 있음 [확인: `ko.json`의 `investment.study.fields.Signal`]. 같은 말이 아닌 항목으로 보임 [코드 추론] |
| My code (내 코드) | 에이전트가 써 주는 로컬 수집기·브리지 스크립트(Python/Node). 처음엔 멈춘 초안이고 사용자가 시작을 눌러야 돎(README) | 코드 안에서는 "program": `src/main/loupist/programs.ts`, `src/main/loupist/`의 `program-` 접두 파일들, `src/main/loupist/desktop-programs.ts`, `src/shared/rpc-contract/program-params.ts`, CLI `program register` 등, 화면 `src/renderer/src/components/automations/LocalPrograms.tsx` | Orca의 "automation"(예약 실행되는 에이전트 프롬프트)과 다름. 화면 위치만 Automations 안(UI 문구 "Automations → My code") |
| Receipt (번역어 없음) | 요청이 처리됐다는 기록. 뜻이 여러 가지라 하나로 정의하지 않음. 아래 "혼동 주의 모음" 참조 | `chartReceipt`(`src/main/loupist/chart-receipt.ts`), `PortfolioReceipt`(`src/shared/loupist/portfolio.ts`), `Receipts`(`src/main/loupist/receipts.ts`), Rust 크레이트의 apply receipt(`crates/loupist-knowledge/README.md`) | Orca에서 온 용어 아님. 워커 스레드 이름 `loupist-receipts`도 같은 말 |
| My Rules (내 규칙) | Lens에서 사용자가 정한 규칙. 에이전트는 읽을 수 있고, 바꾸거나 켜고 끄는 것은 사용자의 명시적 지시가 있을 때만(CLI 명세의 요약문) | `src/cli/specs/lens.ts`의 `lens rules get`·`lens rules set`·`lens rules toggle`, 화면 문구 `ko.json`의 `investment.wiki.rules` | 내보내기에는 비공개 메모·이력·My Rules가 빠짐(`lens export`의 요약문) [확인] |
| My Notes (내 메모) | Lens 페이지 안의 사용자 영역. README는 이 영역이 보호된다고 설명함 | 번역 키 `investment.exchange.notes`("내 메모와 보호된 섹션 포함") | 보호가 구현된 위치는 읽지 않음 [미확인]. 12 문서에서 다룸 |
| Checks (점검) | Lens 페이지의 수치에 붙이는, LLM 없이 정확 소수로 계산하는 검사. `Clear`/`Triggered`로 표시(README) | `src/main/loupist/lens-wiki/checks.ts`, `src/shared/loupist/decimal-check.ts`, `src/shared/loupist/percentage-terms.json`, 화면 번역 키 `investment.lens.checks` | Orca의 PR·CI "Checks"(`ko.json`에서 "체크")와 다른 것. 같은 영어 단어의 번역어가 "점검"과 "체크"로 갈림 [확인] |
| Portfolio (포트폴리오), book, ledger | 사용자가 만드는 포지션 장부. book 하나가 포트폴리오 하나이고 `live`/`paper` 두 종류(README, CLI 명세의 `--mode live or paper`). 이력·되돌리기(undo)가 있음 | `src/main/loupist/portfolio/books.ts`, `src/main/loupist/portfolio/ledger.ts`, `src/shared/loupist/portfolio.ts`, CLI `portfolio list`·`create`·`apply`·`undo` 등 | Orca에는 없음. "book"의 한국어 표기는 `ko.json`에서 찾지 못해 이 문서는 "장부"로 적음 [확인: 검색 결과 없음] |
| Watchlist (관심 자산) | 워크스페이스별로 저장하는 관심 종목 목록. 실시간 시세와 차트로 이어짐 | `src/main/loupist/asset-watchlist.ts`, `src/main/loupist/live-quotes.ts`, 화면 `src/renderer/src/components/investment/Watchlist.tsx`, CLI `watchlist list`·`add`·`remove` | Orca에는 없음. `ko.json`에 "관심 자산"과 검색어용 "관심자산"이 따로 있음 |
| Asset (번역어 없음) | 종목·상장 정보 하나. 검색은 OpenFIGI 기반 카탈로그와 캐시를 씀 | `src/main/loupist/desktop-assets.ts`, `src/main/loupist/`의 `asset-` 접두 파일들, `src/main/loupist/asset-cache/`, 번역 없음. Rust `crates/loupist-knowledge/src/figi.rs`, CLI `asset search` | Rust 크레이트의 "asset"은 Knowledge 쪽 자산 정체성 등록부(발행사·증권·상장 ID) 용어이기도 함(`crates/loupist-knowledge/README.md`). OpenFIGI 사용 범위는 15 문서에서 [미확인] |
| Investment 탭 | 워크스페이스 탭의 한 종류(`investment`). 탭 안에 차트·World/Lens·Portfolio·Watchlist 화면이 뜸 | `src/shared/workspace-layout/tab-groups/tab-types.ts`, `src/renderer/src/components/investment/InvestmentTab.tsx`, `src/renderer/src/components/investment/InvestmentPane.tsx` | 고정된 탭 이름은 없고 제목은 객체 종류에 따라 정해짐(`InvestmentPane.tsx`의 `title` 계산) [확인] |
| Room | Loupist 내부 이름: 워크스페이스 하나를 맡는 처리 단위 `createWorkspaceRoom` | `src/main/loupist/desktop-room.ts`, `src/main/loupist/host.ts`의 `rooms` 맵 | UI 용어가 아님. Orca 쪽 탭 종류 `room`(`src/renderer/src/components/tab-bar/model/TabBarItemRow.tsx`)과 이름만 같은 다른 것으로 보임 [코드 추론] |
| Investment Bots (번역어 없음) | README의 이름. 투자용 봇 템플릿(관심 종목 브리프, 포트폴리오 스냅샷, 리서치 노트 등) | `src/shared/bots/bot-template-catalog/loupist.ts`, `src/shared/bots/bot-templates.ts`의 `BOT_TEMPLATE_GALLERY` | 봇 기능 자체는 Orca 코드(01 문서 4-4). "Investment Bots"는 `ko.json`에서 정확 일치 항목이 없음 [확인] |
| 프로필 | 앱의 사용자 데이터 폴더 단위. 0.3.0은 새 `loupist-desktop` 프로필로 시작하고 0.2.x 데이터는 `~/.loupist`에 그대로 남음(README) | `src/shared/app-lifecycle/identity/loupist-profile.ts`, `src/main/loupist/profile-folders.ts` | 개발 실행·worktree 개발 프로필 위치는 P3의 20 문서에서 [미확인] |
| worktree (워크트리) | git worktree. Orca가 에이전트 작업을 분리하는 기본 단위 | `src/main/git/`, `src/main/source-control/`, 코드 전반의 `worktreeId` | Loupist 용어가 아님. 투자 탭을 여는 함수도 `worktreeId`를 받음(`src/renderer/src/components/investment/workspace-object-opener.ts`) |
| workspace (워크스페이스) | 사용자에게 보이는 작업 단위 이름. 폴더 하나일 수도 있고 git worktree일 수도 있음 | UI 번역어 "워크스페이스". 코드에서는 worktree ID와 섞여 쓰임 | 모든 워크스페이스가 git worktree는 아님(`AGENTS.md`의 "Folder Workspaces"). Loupist 기능은 워크스페이스 단위로 켜지고 저장됨 |
| bot (봇) | Orca의 봇 기능. 봇마다 홈(`src/main/bots/bot-home.ts`)과 메모리(`src/main/bots/bot-memory-ops.ts`)를 가지는 것으로 보임 [코드 추론: 파일 이름] | `src/main/bots/`, `src/shared/bots/`, `src/cli/bots/`, `src/renderer/src/components/bots/` | Orca 코드(01 문서 4-4). 탭 종류 `room`은 봇 그룹과 관련된 것으로 보임 [코드 추론] |
| automation (자동화) | 예약 또는 이벤트로 에이전트 프롬프트를 실행하는 Orca 기능 | `src/main/automations/`, `src/shared/automations/`, `src/cli/automations/` | Loupist 접점: 차트 신호로 깨우기, 투자용 템플릿(01 문서 4-4). My code와 다른 것 |
| orchestration (오케스트레이션) | 여러 에이전트에게 일을 나눠 맡기고 결과를 받는 Orca 기능으로 보임 | `src/cli/orchestration/`, `skills/orchestration/` | Orca 기능 [코드 추론: CLI 폴더·스킬 이름과 `src/cli/bots/bot-chats-format.ts`의 `orchestration send` 문구] |
| Native Chat (UI는 "채팅") | Orca의 채팅 화면 쪽 코드. 터미널과 별개로 채팅 UI에서 에이전트와 대화하는 기능으로 보임 [코드 추론: 폴더 이름] | `src/main/native-chat/`, `src/renderer/src/components/native-chat/` | Loupist의 "Native Charts"와 이름만 비슷함. Knowledge 켜기 스위치가 이 채팅 입력창에 있음(`src/renderer/src/components/native-chat/composer/controls/use-native-chat-knowledge-toggle.ts`) [코드 추론: 파일 이름] |
| ACP | 에이전트 연동 프로토콜 코드로 보임 | `src/main/acp/`, `package.json`의 `generate:acp-protocol`, `config/scripts/acp/generate-protocol.mjs` | 약어 풀이를 코드에서 찾지 못함 [미확인]. 역할은 폴더·스크립트 이름으로만 판단 [코드 추론] |
| Item 210, 211, 212 | 병합 커밋 제목에 나오는 내부 작업 항목 번호. 210은 World/Lens·Automations/My code·Portfolio/Chart Script, 211은 Orca 병합, 212는 Bots | `git log --merges`의 제목 | 코드에는 나오지 않는 이력 용어 [코드 추론: 제목 문구] |

근거:
- `src/renderer/src/i18n/locales/ko.json`
- `src/renderer/src/i18n/locales/en.json`
- `README.md`
- `AGENTS.md`
- `package.json`
- `crates/loupist-knowledge/README.md`
- `crates/loupist-knowledge/src/world.rs`
- `crates/loupist-knowledge/src/figi.rs`
- `native/loupist-knowledge-node/`
- `src/cli/specs/loupist.ts`
- `src/cli/specs/loupist-investment.ts`
- `src/cli/specs/lens.ts`
- `src/main/loupist/`
- `src/shared/loupist/`

## 2. 혼동 주의 모음

- Checks: Lens의 Checks는 "점검"(`investment.lens.checks`), Orca의 PR·CI Checks는 "체크"입니다. 같은 영어 단어가 두 번역어로 갈립니다 [확인: `ko.json`].
- Signal: 차트 신호(알림, "신호")와 지표 설정의 `Signal`/`Signal length` 필드("시그널", "시그널 기간")는 번역 키가 서로 다릅니다 [확인].
- Entity: World 캔버스는 "엔티티"(`investment.worldCanvas.kindEntity`), Lens 위키는 "대상"과 "관련 대상"(`investment.wiki.entity`, `investment.wiki.entities`)으로 번역이 두 가지입니다 [확인].
- Receipt: 최소 네 가지로 쓰입니다 [확인].
  1. 차트 읽기 결과: 에이전트가 `study-list`, `study-values`, `read-selection`을 부르면 객체 대신 `receipt`를 돌려받음(`src/main/loupist/chart-receipt.ts`의 `chartReply`).
  2. Portfolio 변경 기록: `PortfolioReceipt`(`cursor`, `requestId` 포함)를 `src/main/loupist/desktop-room.ts`가 다룸. CLI `portfolio stream` 요약문에도 "Read each receipt before continuing"이 있음.
  3. 실행 영수증: `src/main/loupist/receipts.ts`와 워커 스레드 `loupist-receipts`가 프로필 폴더의 `execution-v1.sqlite`에 저장함(`src/main/loupist/loupist-receipts-worker-entry.ts`).
  4. Knowledge 저장소의 승인·공개 영수증: Rust 쪽 `apply`가 한 트랜잭션 안에서 기록함(`crates/loupist-knowledge/README.md`).
- Room: UI 용어가 아닙니다. `createWorkspaceRoom`(Loupist 내부)과 탭 종류 `room`(Orca 쪽)은 다른 것입니다.
- workspace와 worktree: UI는 "워크스페이스"라고 부르지만 폴더 워크스페이스는 git worktree가 아닙니다. 코드에는 `worktreeId`가 많이 나옵니다.
- Native Charts와 Native Chat: 이름이 비슷하지만 앞은 Loupist의 차트, 뒤는 Orca의 구조화된 채팅 화면입니다.
- My code와 automation: My code는 사용자가 시작을 눌러야 도는 로컬 스크립트, automation은 예약된 에이전트 프롬프트입니다. 화면 위치(Automations 안)만 같습니다.
- Knowledge: 채팅 기능 이름이면서 저장소·크레이트 이름입니다(위 표 참조).
- upstream: 이 문서 묶음의 [README](./README.md) 4절 참조.

근거:
- `src/renderer/src/i18n/locales/ko.json`
- `src/main/loupist/chart-receipt.ts`
- `src/main/loupist/desktop-room.ts`
- `src/main/loupist/receipts.ts`
- `src/main/loupist/loupist-receipts-worker-entry.ts`
- `src/renderer/src/components/tab-bar/model/TabBarItemRow.tsx`
- `crates/loupist-knowledge/README.md`
- `src/cli/specs/loupist.ts`
- `AGENTS.md`

## 근거 경로

- `README.md`
- `AGENTS.md`
- `package.json`
- `config/scripts/acp/generate-protocol.mjs`
- `crates/loupist-knowledge/README.md`
- `crates/loupist-knowledge/src/world.rs`
- `crates/loupist-knowledge/src/figi.rs`
- `native/loupist-knowledge-node/`
- `skills/orchestration/`
- `src/cli/specs/loupist.ts`
- `src/cli/specs/loupist-investment.ts`
- `src/cli/specs/lens.ts`
- `src/cli/orchestration/`
- `src/cli/automations/`
- `src/cli/bots/`
- `src/cli/bots/bot-chats-format.ts`
- `src/main/acp/`
- `src/main/automations/`
- `src/main/bots/`
- `src/main/bots/bot-home.ts`
- `src/main/bots/bot-memory-ops.ts`
- `src/main/git/`
- `src/main/source-control/`
- `src/main/native-chat/`
- `src/main/loupist/`
- `src/main/loupist/world/`
- `src/main/loupist/graph/`
- `src/main/loupist/knowledge/`
- `src/main/loupist/lens-wiki/`
- `src/main/loupist/lens-wiki/checks.ts`
- `src/main/loupist/asset-cache/`
- `src/main/loupist/asset-watchlist.ts`
- `src/main/loupist/live-quotes.ts`
- `src/main/loupist/desktop-assets.ts`
- `src/main/loupist/desktop-charts.ts`
- `src/main/loupist/desktop-chart-signals.ts`
- `src/main/loupist/desktop-chat-knowledge.ts`
- `src/main/loupist/desktop-knowledge.ts`
- `src/main/loupist/desktop-programs.ts`
- `src/main/loupist/desktop-room.ts`
- `src/main/loupist/host.ts`
- `src/main/loupist/chart-script.ts`
- `src/main/loupist/chart-signals.ts`
- `src/main/loupist/chart-receipt.ts`
- `src/main/loupist/knowledge-addon.ts`
- `src/main/loupist/loupist-receipts-worker-entry.ts`
- `src/main/loupist/profile-folders.ts`
- `src/main/loupist/programs.ts`
- `src/main/loupist/receipts.ts`
- `src/main/loupist/context/knowledge-access-policy.ts`
- `src/main/loupist/portfolio/books.ts`
- `src/main/loupist/portfolio/ledger.ts`
- `src/renderer/src/i18n/locales/ko.json`
- `src/renderer/src/i18n/locales/en.json`
- `src/renderer/src/components/automations/LocalPrograms.tsx`
- `src/renderer/src/components/bots/`
- `src/renderer/src/components/investment/`
- `src/renderer/src/components/investment/ChartScriptEditor.tsx`
- `src/renderer/src/components/investment/ChartSurface.tsx`
- `src/renderer/src/components/investment/InvestmentPane.tsx`
- `src/renderer/src/components/investment/InvestmentTab.tsx`
- `src/renderer/src/components/investment/KnowledgeHub.tsx`
- `src/renderer/src/components/investment/Watchlist.tsx`
- `src/renderer/src/components/investment/chart-engine.ts`
- `src/renderer/src/components/investment/workspace-object-opener.ts`
- `src/renderer/src/components/investment/world-canvas/`
- `src/renderer/src/components/native-chat/`
- `src/renderer/src/components/native-chat/composer/controls/use-native-chat-knowledge-toggle.ts`
- `src/renderer/src/components/tab-bar/model/TabBarItemRow.tsx`
- `src/shared/app-lifecycle/identity/loupist-profile.ts`
- `src/shared/automations/`
- `src/shared/automations/workspace-signal.ts`
- `src/shared/bots/`
- `src/shared/bots/bot-templates.ts`
- `src/shared/bots/bot-template-catalog/loupist.ts`
- `src/shared/chart-compute/`
- `src/shared/chart-script/`
- `src/shared/loupist/decimal-check.ts`
- `src/shared/loupist/lens.ts`
- `src/shared/loupist/percentage-terms.json`
- `src/shared/loupist/portfolio.ts`
- `src/shared/rpc-contract/program-params.ts`
- `src/shared/workspace-layout/tab-groups/tab-types.ts`
