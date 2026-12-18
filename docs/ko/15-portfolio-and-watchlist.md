# 15. Portfolio와 Watchlist

> 설명 기준 커밋: `77208aa3fa` (2026-12-17 커밋) · 작성일: 2026-12-18
> 이 문서는 개발자용 구조 설명입니다. 경로는 저장소 루트 기준이며 줄 번호는 쓰지 않습니다.
> 표기: [확인] 코드를 직접 읽어 확인 · [코드 추론] 이름·구조·임포트로 판단 · [미확인] 확인 못 함

Portfolio(포지션 장부)와 Watchlist(관심 자산 목록)의 데이터 모델, 저장, 자산 검색 캐시, 실시간 시세, CLI와 화면을 설명합니다. 에이전트가 이 기능에 닿는 길은 [10-agent-bridge.md](./10-agent-bridge.md), 차트와의 연결은 [13-charts-and-chart-script.md](./13-charts-and-chart-script.md)에 있습니다. 앱은 주문을 내지 않는다는 점은 README가 밝힙니다("Loupist itself never places orders") [확인: `README.md`].

## 1. Portfolio 데이터 모델

### 1-1. 모양

- 장부(book)는 `{ book, name, mode, revision, observedUs, committedUs, stream, seq, stale, deleted, undoRevision, positions }`입니다. `mode`는 `live`/`paper` 두 가지이고 `positions`는 최대 1024개입니다(`src/shared/loupist/portfolio.ts`, `too_many_positions`) [확인].
- 포지션(`position`, `src/shared/rpc-contract/loupist-params.ts`): `positionId`, `name`, `unit`, `quantity`(소수 문자열 + `scale`), `assetId`, `market`, `currency`, `isCash`(현금이면 통화 필수), `valuation`(평가액), `costBasis`, `unrealizedPnl`, `quote`. 모든 금액은 `{ value: 문자열, scale }` 소수입니다(최대 130자·숫자 128자리, `src/shared/portfolio/contracts.ts`의 `decimal`) [확인].
- 입력 프레임(`portfolioFrame`, `schema: 'portfolio.v1'`): `snapshot`(완전한 전체, 빠진 포지션은 삭제됨) 또는 `delta`(`upserts`, `removed`). 공통 머리: `book`, `stream`, `seq`(1 이상), `baseRevision`, `observedUs`(미래 5분 이상이면 `future_observation`). 포지션 ID는 중복될 수 없고, 포지션·평가의 관측 시각은 프레임의 `observedUs`보다 늦을 수 없습니다 [확인].
- 요약(`summarize`): 포지션 수, 평가액·미실현 손익을 (통화, 단위)별로 합칩니다. 합계는 BigInt로 자릿수를 맞춰 더해서 반올림 오차가 없습니다. 평가액이 없는 포지션은 합계에서 빠집니다("Totals include only reported valuations", CLI 설명) [확인: `src/main/loupist/portfolio/summary.ts`].

### 1-2. 저장 (`ledger.ts`, `migration.ts`)

- 위치: 프로필 DB `loupist.sqlite`의 전용 테이블 `books`, `positions`, `proposals`, `commits`, `receipts`, `streams`, 색인 `portfolio_changes`(`ledgerSchema`) [확인].
- 범위: 장부는 프로필 전체가 공유합니다(`portfolioScope = 'profile'`). 초안(`proposals`)과 영수증(`receipts`)은 프로젝트·워크스페이스별로 비공개로 유지됩니다("Each profile owns a separate loupist.sqlite. Drafts and request IDs stay private to their workspace.") [확인: 주석].
- 마이그레이션(`migrateBooks`): 프로젝트별로 흩어져 있던 옛 장부를 `profile` 범위로 모읍니다. 이름이 겹치면 `-2`, `-3` 접미사를 붙이고 모드를 `live`로 두며, 한 번 끝나면 `imports` 표에 표시합니다 [확인: 앞부분. 참조 이름 바꾸기 세부는 읽지 않음].
- 실행 위치: 요청은 `src/main/loupist/portfolio/books.ts`의 `portfolio()`가 `storage.books(...)`로 보내고, 워커 스레드 `loupist-storage` 안에서 `transact`가 돕니다(01 문서 5절의 저장 워커) [확인: 호출 연결. 워커 쪽 분기는 `StorageClient`의 `BooksOperation` 형으로 판단 [코드 추론]].

### 1-3. 거래(`transaction.ts`)와 이력(`history.ts`)

`transact`가 요청 하나를 한 트랜잭션으로 처리합니다 [확인].

| 동작 | 처리 |
| --- | --- |
| `list`, `summary`, `history` | 읽기. `list`는 삭제되지 않은 장부, 삭제된 장부 머리(되돌리기용), 대기 초안, 대체된 초안, `cursor`를 돌려줌 |
| `create` | 장부가 없거나 삭제된 상태여야 함(`book_exists`). 모드와 이름을 받음 |
| `rename`, `delete` | 이름 변경, 삭제(포지션을 비우고 `deleted`, `stale`로 표시). 기대 개정(`expectedRevision`)이 다르면 `stale` |
| `snapshot`/`delta`(`ingest`, `stream`) | 프레임을 즉시 확정 |
| `propose` | 프레임을 검증하고 대기 초안(`Proposal`: `before`/`after` 포지션, 지문, 15분 만료)으로 저장만 함. 초안은 최대 32개(`too_many_pending`) |
| `apply`, `discard` | 대기 초안을 확정·폐기. `apply`는 초안의 `baseRevision`이 현재 개정과 같고 만료 전이며 지문이 같을 때만 됨(`stale`) |
| `undo` | 직전 변경을 되돌리는 새 개정을 만듦(이력은 유지) |

- 모든 쓰기는 `requestId`로 멱등입니다. 같은 요청 ID에 같은 내용이면 저장된 영수증을 그대로 돌려주고 다르면 `request_conflict`입니다. 순번(`stream`, `seq`)의 체크포인트가 이미 있고 내용이 같으면 원래 영수증을 돌려주며, 다르면 `sequence_conflict`입니다 [확인].
- 순서·최신성 규칙: `baseRevision`이 현재 개정과 다르면 `stale`. 같은 스트림에서 순번이 이미 지났거나 `delta`가 관측 시각이 거꾸로이거나 장부가 낡았거나(`stale`) 다른 스트림이거나 순번이 연속(`seq + 1`)이 아니면 상태 `resnapshot_required` 영수증을 돌려주고(스트리밍이면 장부를 `stale`로 표시), 호출자는 전체 스냅샷부터 다시 보내야 합니다(CLI 설명 "On resnapshot_required, reread the book and restart from a complete source snapshot.") [확인].
- 영수증 상태는 `committed`, `proposed`, `discarded`, `approval_required`, `resnapshot_required`입니다(`PortfolioReceipt`). `approval_required`를 설정하는 곳은 읽은 범위에서 찾지 못했습니다 [미확인].
- 프레임 크기 상한 1 MiB(`frame_too_large`). 이력은 개정마다 이전 상태(`commits.before`)나 역 델타(`inverse`)를 저장해서 되돌리기와 변경 설명(`describe`: 바뀐 포지션 수 등)을 만듭니다. 옛 형식 기록은 `legacy` 동작으로 보입니다 [확인: `history.ts` 앞부분과 `PortfolioCommit.action`].
- 승인 구조: 렌더러의 쓰기는 `focused()`(포커스된 메인 창)가 필요합니다(`desktop-room.ts`의 `needsFocus`: `list`, `history`, `summary` 외 모든 동작). 에이전트(RPC)의 `ingest`, `stream`, `apply`, `create`, `delete`, `undo`는 이 포커스 검사를 받지 않고 즉시 확정됩니다. 되돌리기(`undo`)와 변경 이력이 있습니다(10 문서 6-3절, CLI 설명 "Commit one JSON snapshot or delta immediately.") [확인].

근거:
- `src/shared/loupist/portfolio.ts`
- `src/shared/portfolio/contracts.ts`
- `src/shared/rpc-contract/loupist-params.ts`
- `src/main/loupist/portfolio/books.ts`
- `src/main/loupist/portfolio/ledger.ts`
- `src/main/loupist/portfolio/transaction.ts`
- `src/main/loupist/portfolio/history.ts`
- `src/main/loupist/portfolio/summary.ts`
- `src/main/loupist/portfolio/migration.ts`
- `src/main/loupist/storage/protocol.ts`
- `src/main/loupist/desktop-room.ts`
- `src/main/loupist/desktop-controls.ts`
- `src/cli/specs/loupist.ts`
- `README.md`

## 2. Portfolio 렌더러

화면은 `PortfolioSurface.tsx`가 틀입니다(투자 탭의 `portfolio` 종류, 01 문서 6-2절). 파일 구성은 아래와 같습니다 [확인: 파일 목록. 역할은 이름과 임포트로 판단 [코드 추론]].

| 파일 | 역할 |
| --- | --- |
| `PortfolioSurface.tsx` | Portfolio 화면 틀, 장부 선택·전환 |
| `PortfolioOverview.tsx` | 전체 개요(합계·구성) |
| `PortfolioBookDetail.tsx` | 장부 하나의 포지션 표 |
| `PortfolioBookDialogs.tsx` | 장부 만들기·이름 바꾸기·삭제·되돌리기 대화상자 |
| `PortfolioBookSwitcher.tsx`, `PortfolioHeaderControls.tsx` | 장부 전환기, 머리 줄 제어 |
| `PortfolioHistoryList.tsx` | 변경 이력 |
| `use-portfolio-desk.ts` | 장부 데이터 읽기·갱신 훅 |
| `portfolio-review.ts` | 초안(`proposals`) 검토 도우미 |

- 메인과의 통신은 preload `workspaceApi`의 `portfolio`(`loupist:portfolio` IPC)입니다. 변경 알림(`loupist:changed`, 영역 `portfolio`)이 오면 다시 읽는 것으로 읽힙니다 [코드 추론: 화면 쪽 구독 코드는 읽지 않음].
- 읽지 않은 것: 각 화면의 상태 관리, 초안 검토 흐름, 대화상자 문구의 세부 [미확인].

근거:
- `src/renderer/src/components/investment/PortfolioSurface.tsx`
- `src/renderer/src/components/investment/PortfolioOverview.tsx`
- `src/renderer/src/components/investment/PortfolioBookDetail.tsx`
- `src/renderer/src/components/investment/PortfolioBookDialogs.tsx`
- `src/renderer/src/components/investment/PortfolioBookSwitcher.tsx`
- `src/renderer/src/components/investment/PortfolioHeaderControls.tsx`
- `src/renderer/src/components/investment/PortfolioHistoryList.tsx`
- `src/renderer/src/components/investment/use-portfolio-desk.ts`
- `src/renderer/src/components/investment/portfolio-review.ts`
- `src/preload/api/knowledge-bridge.ts`

## 3. Watchlist와 자산

### 3-1. 구조

Watchlist는 Portfolio와 다른 길로 도는 별도 서비스입니다. RPC `investment.command`(`InvestmentParams`)와 렌더러의 `assets:*` IPC가 같은 세션 계층을 씁니다 [확인].

| 파일 | 역할 |
| --- | --- |
| `src/main/loupist/desktop-assets.ts` | `registerDesktopAssets`: 자산 서비스 등록. 워커 스레드 `orca-asset-cache` 생성, 렌더러와의 IPC `assets:request`·`assets:release`와 알림 `assets:changed`·`assets:quotes`·`assets:revoked`, 신뢰된 렌더러 확인(`isFullTrustUIRendererMainFrame`), 연결(lease) 하나만 유지하고 메인 프레임이 이동하면 닫음 |
| `src/main/loupist/watchlist-workspace.ts` | 워크스페이스 단위 묶기(`bindWorkspaceAssets`): 프로필·설치 확인, 워크스페이스 세션 |
| `src/main/loupist/watchlist-owner.ts` | `resolveWatchOwner`: 워크스페이스 선택자를 폴더 또는 저장소 소유자로 풀기. 원격(`connectionId`가 있는) 워크스페이스는 `unsupported_host` |
| `src/main/loupist/asset-session.ts` | `createAssetProfile`: 연결(grant)마다 세션을 만들고 자산 검색·저장·삭제 명령(`run`)을 처리 |
| `src/main/loupist/asset-command.ts` | 명령 스키마(`assetCommand`: `read`, `close`, `search`, `save`, `reuse`, `remove`) |
| `src/main/loupist/asset-selection.ts` | 검색 결과 선택 도우미(`savedSelection`, `choiceForReuse`, `presentWatchEntry`) |
| `src/main/loupist/asset-delivery.ts` | 답 전달(`createAssetDeliveries`) |
| `src/main/loupist/asset-watchlist.ts` | 목록 저장(`accessWatchlist`) |
| `src/main/loupist/watchlist-control.ts` | RPC 쪽 문(`registerInvestmentControl`, `runInvestmentRequest`, `runWatchCommand`) |
| `src/main/loupist/live-quotes.ts` | 실시간 시세(`LiveQuotes`) |

- 지원 범위: 로컬 폴더·저장소 워크스페이스만입니다. 원격 호스트 워크스페이스에서는 `unsupported_host`로 끝납니다(`watchlist-owner.ts`) [확인]. 폴더 워크스페이스도 지원합니다(`folder` 분기) [확인: 코드 이름].
- 각 연결은 `grantId`를 가지고 세션이 유효한 동안만 응답합니다. 메인 프레임 탐색이 바뀌면 연결을 닫고 `assets:revoked`를 보냅니다 [확인].

### 3-2. 저장 (`asset-watchlist.ts`)

- 목록은 프로젝트 범위(64자리 16진수 `scope`)마다 하나이고 모양은 `{ formatVersion: 1, scope, revision, requestId, rows }`입니다. 행(`rows`, 최대 256개)은 `id`(UUID), `entry`(`name`, `market`, `currency`), 선택적 `reference`(`figi` 12자리 영숫자, 근거 지문 `digest`)입니다 [확인].
- 저장소는 프로필 DB의 `records`(`family: 'watch'`)입니다. DB에 행이 아직 없으면(`version === 0`) `StorageClient.read`가 세 번째 인자(`legacy`)로 받은 옛 파일 `<프로필>/loupist-watchlists/<scope>.json`의 내용을 DB로 옮겨 씁니다. 파일은 비공개 폴더(Windows는 자격 증명 파일 보호, POSIX는 소유자 전용 권한)에서만 읽고 `nlink`가 1인 일반 파일만 받으며 최대 1 MiB입니다. 쓸 때는 개정을 하나 올리고(`revision++`), 기대 개정(`expectedRevision`)이 다르면 `StaleRevision`입니다 [확인].
- 폴더 이름의 옛 이름(`aie-watchlists`)은 `src/main/loupist/profile-folders.ts`가 `loupist-watchlists`로 옮깁니다 [확인].

### 3-3. 자산 검색과 OpenFIGI 캐시 (`asset-cache/`)

OpenFIGI 사용 범위는 코드 읽기 결과 다음과 같습니다(02 문서에서 [미확인]이던 항목) [확인].

- 캐시(`AssetCache`)는 `asset-session.ts`의 한 곳(`new AssetCache`)에서만 만들어지고, `transport` 옵션 없이 만들어집니다. 주석이 "No transport means offline."이라고 밝힙니다. `authorize` 콜백도 동작이 `local`이고 질의 종류가 `figi`일 때만 참을 돌려줍니다. 즉 이 배선에서는 OpenFIGI 서버로 질의를 보내지 않고 캐시 DB(`loupist-asset-cache` 폴더)에 이미 있는 항목만 조회합니다.
- OpenFIGI 질의 코드 자체는 있습니다. `asset-cache/openfigi.ts`가 `https://api.openfigi.com/v3/mapping`·`/v3/search` 요청을 만들고(`requestFor`), `asset-cache/refresh.ts`의 `OpenFigiRefresh`가 전송 함수(`transport`)를 받아 한 번만 POST하며 리다이렉트를 따라가지 않는다고 적혀 있습니다. 조회 모드는 `local`, `public`, `refresh`(+ `refresh-snapshot`)이고 바깥으로 나가는 모드는 호스트가 질의의 공개 필드를 승인해야 합니다 [확인: 타입과 주석].
- 신선도: 기본 하루(`freshMs = 24h`), 미스(없음) 기록은 5분(`missMs`). 번들된 식별은 오프라인에서도 쓸 수 있고 나이는 새로고침 시점만 정한다는 주석이 있습니다(`asset-cache/revision.ts`) [확인].
- 번들 카탈로그: `src/shared/asset-catalog/index.ts`의 `searchAssetCatalog(query, limit, candidates = [])`는 후보 목록(`candidates`)을 인자로 받고 기본값이 빈 배열입니다. `asset-session.ts`와 `asset-cache/evidence.ts`는 후보를 넘기지 않고 부릅니다. 이력에 "Move World and Lens journals to AIE1 and remove the bundled asset seed"(`0ea3d9be93`)가 있어 번들 시드가 제거되었음을 알 수 있습니다 [확인: 함수 시그니처, 호출 모양, 커밋 제목].
- 그래서 이 기준 커밋의 배선에서 자산 검색이 결과를 어디서 얻는지는 코드로 확인하지 못했습니다. 검색은 `searchAssetCatalog`(빈 후보)와 12자리 FIGI 형식의 질의만 캐시 조회(`local`)로 넘기고, 캐시에 항목이 없으면 `pending`/미스가 됩니다. 캐시 DB를 채우는 경로(네트워크 없이)가 별도로 있는지는 읽지 않았습니다 [미확인: 실제 앱에서의 동작].
- 이름·시장·통화를 직접 적는 수동 항목(`watchlist add <이름> [--market] [--currency]`)은 이 검색과 무관하게 저장됩니다(`reference` 없이) [확인: CLI 명세, `asset-session.ts`의 `save`].

### 3-4. 실시간 시세 (`live-quotes.ts`)

- 시세는 외부 시세 서버에서 가져오지 않습니다. 두 가지 입력에서 만듭니다 [확인].
  1. 차트 피드: `quotes.chart(scope, state)`가 라이브 차트 상태의 `feed.quote`를 받아 `source: 'chart'`로 기록합니다(샘플·재생 소스·재연결 중이면 제외). 만료 30초(`feed.received + 30000`).
  2. Portfolio 프레임: `quotes.portfolio(request, receipt)`가 확정된 프레임의 포지션 `quote`를 `source: 'portfolio'`로 기록합니다. 만료 30초.
- 목록 항목마다 `snapshot(scope, entries)`가 가격을 고릅니다. 같은 항목의 후보가 여럿이면 거래소·통화가 더 구체적인 항목이 우선이고(`canUseTicker`: 겹치는 항목은 더 구체적이어야 함), 차트 값과 보유 값 중 관측 시각이 더 최근인 것을 쓰고, 같은 시각에 가격이 다르면(`conflict`) 가격을 비웁니다. 단위·시장·통화가 서로 다른 보유 시세는 합치지 않습니다(`resolvePrice`) [확인].
- 결과는 `assets:quotes`로 렌더러에 보내고 차트 연결(`watchChartId`, 항목 → 차트 ID)로 차트를 엽니다(`src/shared/watch-listing.ts`) [확인: 이름과 임포트].

근거:
- `src/main/loupist/desktop-assets.ts`
- `src/main/loupist/watchlist-workspace.ts`
- `src/main/loupist/watchlist-owner.ts`
- `src/main/loupist/watchlist-control.ts`
- `src/main/loupist/asset-session.ts`
- `src/main/loupist/asset-command.ts`
- `src/main/loupist/asset-selection.ts`
- `src/main/loupist/asset-delivery.ts`
- `src/main/loupist/asset-watchlist.ts`
- `src/main/loupist/live-quotes.ts`
- `src/main/loupist/profile-folders.ts`
- `src/main/loupist/asset-cache/index.ts`
- `src/main/loupist/asset-cache/openfigi.ts`
- `src/main/loupist/asset-cache/refresh.ts`
- `src/main/loupist/asset-cache/revision.ts`
- `src/main/loupist/asset-cache/evidence.ts`
- `src/main/loupist/asset-cache/store.ts`
- `src/main/loupist/asset-cache/format.ts`
- `src/main/loupist/asset-cache/asset-cache-worker-entry.ts`
- `src/shared/asset-catalog/index.ts`
- `src/shared/desktop-assets.ts`
- `src/shared/watch-listing.ts`
- `src/shared/rpc-contract/investment-params.ts`
- `crates/loupist-knowledge/src/figi.rs`
- `crates/loupist-knowledge/README.md`

## 4. Watchlist 렌더러

| 파일 | 역할(추정) |
| --- | --- |
| `Watchlist.tsx` | Watchlist 화면 틀(37줄, 안에서 아래 컴포넌트를 조합) |
| `WatchlistControls.tsx`, `WatchlistRow.tsx`, `WatchlistCustomFormPopover.tsx`, `WatchEditor.tsx`, `WatchQuoteValue.tsx` | 도구 줄, 행, 수동 입력 팝오버, 편집기, 시세 값 표시 |
| `watch-session.ts` | 메인의 자산 서비스와 연결(`assets:request`, grant)을 맺고 응답을 받는 렌더러 쪽 세션 |
| `use-project-watch.ts`, `watch-display.ts`, `watch-quote-format.ts` | 프로젝트 목록 읽기, 표시용 변환, 시세 서식 |
| `CatalogReference.tsx` | 번들 카탈로그 후보 보여 주기(`searchAssetCatalog(query, 12)`) |

- 메인으로는 `window.api`의 자산 브리지(`src/preload/api/assets-bridge.ts`, `DesktopAssets`)로 말합니다. 연결 정보(`openingId`, `grantId`, 목록·검색 요청 ID)를 하나만 유지하는 구조입니다 [확인: preload 앞부분].
- 행의 차트 열기: 항목의 `chartId`로 차트 탭을 엽니다(`watchChartId`) [코드 추론: 임포트 이름].
- 읽지 않은 것: 각 컴포넌트의 상호작용 세부 [미확인].

근거:
- `src/renderer/src/components/investment/Watchlist.tsx`
- `src/renderer/src/components/investment/WatchlistControls.tsx`
- `src/renderer/src/components/investment/WatchlistRow.tsx`
- `src/renderer/src/components/investment/WatchlistCustomFormPopover.tsx`
- `src/renderer/src/components/investment/WatchEditor.tsx`
- `src/renderer/src/components/investment/WatchQuoteValue.tsx`
- `src/renderer/src/components/investment/watch-session.ts`
- `src/renderer/src/components/investment/use-project-watch.ts`
- `src/renderer/src/components/investment/watch-display.ts`
- `src/renderer/src/components/investment/watch-quote-format.ts`
- `src/renderer/src/components/investment/CatalogReference.tsx`
- `src/preload/api/assets-bridge.ts`

## 5. CLI

명령 목록은 명세 파일이 근거입니다 [확인].

| 그룹 | 명령 | 파일 |
| --- | --- | --- |
| Portfolio | `portfolio list`, `create`(`--book`, `--name`, `--mode live\|paper`), `rename`, `delete`, `history`, `summary`, `propose`, `ingest`, `stream`, `apply`, `discard`, `undo` | `src/cli/specs/loupist.ts`의 `workspaceCommands`, 처리 `src/cli/loupist/workspace.ts` |
| Watchlist | `watchlist list`, `watchlist add <이름> [--market] [--currency]`, `watchlist remove <id>` | `src/cli/specs/loupist-investment.ts`, 처리 `src/cli/loupist/execution.ts`(`investment('list'\|'add'\|'remove')`) |
| 자산 | `asset search <질의>`("Search the cached OpenFIGI asset catalog.") | 같은 파일 |

- Portfolio 명령 중 `propose`·`ingest`·`stream`은 stdin 입력이고 `stream`은 NDJSON 줄마다 영수증을 읽고 `committed`가 아니면 멈춥니다(`workspace.ts`의 `streaming` 분기) [확인].
- `watchlist add`는 읽은 최신 개정을 `--expected-revision`으로 확인하고, 같은 심볼이 여럿이면 `--market`, `--currency`를 붙이라고 안내합니다. 목록은 각 항목의 `chartId`를 돌려주고 그 값을 `chart --object`에 그대로 씁니다 [확인: 명세 문구].
- 스킬: `skills/loupist-portfolio`("Manage live and paper books, wire multi-account exchange and broker sync, and verify positions and valuations."), `skills/loupist-assets`("Add distinct listings to Watchlist, connect live prices and open the matching native Chart.")가 에이전트에게 사용 순서를 알려 줍니다(10 문서 4절) [확인: 스킬 설명 한 줄].
- 브로커·거래소 동기화는 앱이 직접 하지 않고 사용자가 시작하는 My code 프로그램이 장부에 `stream`으로 보내는 구성입니다(14 문서, README의 "Loupist itself never places orders") [확인: 설명문].

근거:
- `src/cli/specs/loupist.ts`
- `src/cli/specs/loupist-investment.ts`
- `src/cli/loupist/workspace.ts`
- `src/cli/loupist/execution.ts`
- `skills/loupist-portfolio/SKILL.md`
- `skills/loupist-assets/SKILL.md`
- `README.md`

## 근거 경로

- `README.md`
- `crates/loupist-knowledge/README.md`
- `crates/loupist-knowledge/src/figi.rs`
- `skills/loupist-assets/SKILL.md`
- `skills/loupist-portfolio/SKILL.md`
- `src/cli/loupist/execution.ts`
- `src/cli/loupist/workspace.ts`
- `src/cli/specs/loupist-investment.ts`
- `src/cli/specs/loupist.ts`
- `src/main/loupist/asset-cache/asset-cache-worker-entry.ts`
- `src/main/loupist/asset-cache/evidence.ts`
- `src/main/loupist/asset-cache/format.ts`
- `src/main/loupist/asset-cache/index.ts`
- `src/main/loupist/asset-cache/openfigi.ts`
- `src/main/loupist/asset-cache/refresh.ts`
- `src/main/loupist/asset-cache/revision.ts`
- `src/main/loupist/asset-cache/store.ts`
- `src/main/loupist/asset-command.ts`
- `src/main/loupist/asset-delivery.ts`
- `src/main/loupist/asset-selection.ts`
- `src/main/loupist/asset-session.ts`
- `src/main/loupist/asset-watchlist.ts`
- `src/main/loupist/desktop-assets.ts`
- `src/main/loupist/desktop-controls.ts`
- `src/main/loupist/desktop-room.ts`
- `src/main/loupist/live-quotes.ts`
- `src/main/loupist/portfolio/books.ts`
- `src/main/loupist/portfolio/history.ts`
- `src/main/loupist/portfolio/ledger.ts`
- `src/main/loupist/portfolio/migration.ts`
- `src/main/loupist/portfolio/summary.ts`
- `src/main/loupist/portfolio/transaction.ts`
- `src/main/loupist/profile-folders.ts`
- `src/main/loupist/storage/protocol.ts`
- `src/main/loupist/watchlist-control.ts`
- `src/main/loupist/watchlist-owner.ts`
- `src/main/loupist/watchlist-workspace.ts`
- `src/preload/api/assets-bridge.ts`
- `src/preload/api/knowledge-bridge.ts`
- `src/renderer/src/components/investment/CatalogReference.tsx`
- `src/renderer/src/components/investment/PortfolioBookDetail.tsx`
- `src/renderer/src/components/investment/PortfolioBookDialogs.tsx`
- `src/renderer/src/components/investment/PortfolioBookSwitcher.tsx`
- `src/renderer/src/components/investment/PortfolioHeaderControls.tsx`
- `src/renderer/src/components/investment/PortfolioHistoryList.tsx`
- `src/renderer/src/components/investment/PortfolioOverview.tsx`
- `src/renderer/src/components/investment/PortfolioSurface.tsx`
- `src/renderer/src/components/investment/WatchEditor.tsx`
- `src/renderer/src/components/investment/WatchQuoteValue.tsx`
- `src/renderer/src/components/investment/Watchlist.tsx`
- `src/renderer/src/components/investment/WatchlistControls.tsx`
- `src/renderer/src/components/investment/WatchlistCustomFormPopover.tsx`
- `src/renderer/src/components/investment/WatchlistRow.tsx`
- `src/renderer/src/components/investment/portfolio-review.ts`
- `src/renderer/src/components/investment/use-portfolio-desk.ts`
- `src/renderer/src/components/investment/use-project-watch.ts`
- `src/renderer/src/components/investment/watch-display.ts`
- `src/renderer/src/components/investment/watch-quote-format.ts`
- `src/renderer/src/components/investment/watch-session.ts`
- `src/shared/asset-catalog/index.ts`
- `src/shared/desktop-assets.ts`
- `src/shared/loupist/portfolio.ts`
- `src/shared/portfolio/contracts.ts`
- `src/shared/rpc-contract/investment-params.ts`
- `src/shared/rpc-contract/loupist-params.ts`
- `src/shared/watch-listing.ts`
