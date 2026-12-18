# 13. Native Charts와 Chart Script

> 설명 기준 커밋: `77208aa3fa` (2026-12-17 커밋) · 작성일: 2026-12-18
> 이 문서는 개발자용 구조 설명입니다. 경로는 저장소 루트 기준이며 줄 번호는 쓰지 않습니다.
> 표기: [확인] 코드를 직접 읽어 확인 · [코드 추론] 이름·구조·임포트로 판단 · [미확인] 확인 못 함

차트의 저장·요청 처리·실시간 피드, 렌더러와 워커, 지표 계산, Chart Script 언어, 신호 연결을 설명합니다. 에이전트가 `loupist chart ...`로 닿는 길은 [10-agent-bridge.md](./10-agent-bridge.md) 1절·3절에, 신호가 깨우는 자동화는 [01-architecture.md](./01-architecture.md) 4-4절에 있습니다.

## 1. 차트 저장·레이아웃·그림

### 1-1. 저장 위치와 구조

- 차트는 프로필 폴더 바로 아래의 `loupist.sqlite`에 들어 있습니다(`loupist/` 하위 폴더가 아님. Knowledge의 `knowledge-v1.sqlite`와 Lens 폴더는 `loupist/` 아래). `src/main/loupist/storage/profile-database.ts`의 `openProfileDatabase(directory, ...)`가 `join(directory, 'loupist.sqlite')`를 열어 WAL 모드로 설정하고 차트 저장소(`ChartStore`)를 붙입니다. 여기서 `directory`는 저장소 워커 `loupist-storage`의 `workerData.directory`이고 `profileStorage(활성 프로필의 프로필 폴더)`가 넘깁니다. 로컬 프로필의 폴더는 `<사용자 데이터>/profiles/<프로필 ID>`입니다(11 문서 5-2절) [확인]. 같은 폴더의 옛 `charts-v1.sqlite`가 있으면 가져옵니다(`importCharts`) [확인].
- 테이블(`src/main/loupist/storage/table-schema.ts`의 `chartAndRecordTables`): `charts(scope, id, data)`, `tails(scope, id, data)`, `citations(scope, id, revision, data)`, 그리고 범용 `records(family, scope, version, body)`와 `changes`입니다. `charts.data`는 차트 상태 JSON, `tails`는 마지막 봉만 자주 바뀌는 실시간 갱신의 조각, `citations`는 사용자가 고정한 선택(스냅샷)입니다 [확인: 테이블 정의. 열 내용은 `chart-directory.ts`의 사용으로 판단].
- 범위(`scope`)는 `chartScope(project, workspace, instance, cwd)`(`src/main/loupist/investment-storage.ts`)로 만든 값입니다. 프로젝트와 워크스페이스에 묶이고 명령마다 `expectedScope`로 검증합니다 [확인: `desktop-charts.ts`].
- `src/main/loupist/chart-store.ts`의 `ChartStore.run(scope, request, author, ...)`이 명령 하나를 읽고 → 새 상태를 계산하고 → 저장합니다. 핫 캐시(`hot`)에 직전 상태를 들고 있고, 변경이 있으면 `cursor`를 하나 올립니다. `layoutRevision`도 `select`·`stream`이 아닌 명령으로 상태가 바뀌면 올라가는 것으로 읽힙니다 [확인: `cursor`. `layoutRevision`은 [코드 추론]].

### 1-2. 디렉터리·레이아웃·그림

| 파일 | 하는 일 | 확인 |
| --- | --- | --- |
| `src/main/loupist/chart-directory.ts` | 차트 목록(`listCharts`), 읽기(`readChart`), 저장(`saveChart`), 삭제(`deleteChart`), 옛 범위의 차트 복구(`legacyScope`). 샘플 시리즈 도우미(`src/shared/chart-sample.ts`의 `initialChart`, `sampleSource`)를 가져다 씀 | [확인] |
| `src/main/loupist/chart-layout.ts` | 스터디(지표) 배치. 지표 추가·수정·삭제·이동과 템플릿 저장·적용(`template-*`). 지표 순서가 기준이고 템플릿 복사는 같은 인덱스에 새 창(pane) ID를 배정 | [확인: 머리 주석과 타입] |
| `src/main/loupist/chart-drawings.ts` | 그림(추세선·구간 등). 행위자(`user`/`agent`)별 되돌리기(undo)·다시 하기(redo) 스택(각 최대 100개). `draw-dismiss`로 숨긴 그림은 사용자 화면에서만 가려지고 에이전트에게는 보임(`visibleChart`) | [확인] |
| `src/main/loupist/chart-commands.ts` | `update`: 명령별 상태 변경(모드·시간 단위·로드·스트림 등)과 `view`(시간 단위별 보기 계산). 스트림은 라이브 모드이고 샘플이 아닌 실제 시리즈가 있어야 함 | [확인: 조건문] |
| `src/main/loupist/chart-summary.ts` | 목록용 요약(`chartSummary`): ID·이름·종목·모드·시간 단위·해상도·종가·전봉 대비 변화율 | [확인] |
| `src/main/loupist/chart-control.ts` | RPC 쪽 문(`registerChartControl`, `runChartRequest`). 등록된 처리기가 없거나 명령이 `select`이면 "Desktop chart service unavailable or unauthorized" | [확인] |
| `src/main/loupist/desktop-charts.ts` | 데스크톱 쪽 묶기(2절) | [확인] |

- 모양을 정하는 요청 스키마는 `src/shared/rpc-contract/chart-params.ts`(`ChartParams`)입니다. 시간 단위는 `1m`, `5m`, `15m`, `1H`, `4H`, `1D`, `1W`, `1M`, 이 파일의 `studies`(`MA`, `EMA`, `BOLL`, `VOL`, `MACD`, `RSI`, `KDJ`)는 7개 이름이고, 스터디(지표) 시스템 전체의 목록은 5절의 27개입니다 [확인: 두 목록이 다름. 각각이 쓰이는 명령은 [코드 추론]]. 스크립트를 차트에 붙일 때(`attach`)의 스터디 한도는 24개입니다(`chart-script.ts`의 `Study limit reached`). 기본 지표를 더하는 경로(`study-add`)에도 같은 한도가 있는지는 읽지 않았습니다 [확인: `attach` 경로. 나머지는 [미확인]].
- 공통 형은 `src/shared/chart.ts`(`ChartState`, `ChartView`, `ChartSummary`, `Feed`, `CitationSnapshot`, `ChartSignalLink`, `ChartNotice`, 시간 단위별 집계 `aggregate`, 범위 비교 `compareLatest`), `src/shared/chart-tail.ts`(마지막 봉 조각)입니다 [확인: 내보낸 이름].

근거:
- `src/main/loupist/storage/profile-database.ts`
- `src/main/loupist/storage/table-schema.ts`
- `src/main/loupist/investment-storage.ts`
- `src/main/loupist/chart-store.ts`
- `src/main/loupist/chart-directory.ts`
- `src/main/loupist/chart-layout.ts`
- `src/main/loupist/chart-drawings.ts`
- `src/main/loupist/chart-commands.ts`
- `src/main/loupist/chart-summary.ts`
- `src/main/loupist/chart-control.ts`
- `src/main/loupist/desktop-charts.ts`
- `src/main/loupist/chart-script.ts`
- `src/shared/rpc-contract/chart-params.ts`
- `src/shared/chart.ts`
- `src/shared/chart-sample.ts`
- `src/shared/chart-tail.ts`

## 2. 요청 처리 (`desktop-charts.ts`)

두 진입로가 같은 함수 `chart(request, author, attached)`로 모입니다 [확인].

| 진입로 | 등록 | `author` |
| --- | --- | --- |
| RPC `investment.chart`(에이전트·CLI) | `registerChartControl((request) => chart(request, 'agent', () => true))` | `agent` |
| IPC `assets:chart`(렌더러) | `ipcMain.handle('assets:chart', ...)`. 신뢰된 렌더러 확인(`trusted(event)`) 뒤 `ChartParams.parse` | `user` |

처리 순서:

1. 프로필·접근 상태 확인 → `resolveWatchOwner`로 워크스페이스 선택자를 풀고 설치 ID로 범위(`scope`)를 만듭니다. `expectedScope`가 다르면 `Workspace unavailable`.
2. 옛 범위의 차트 복구(`list`의 `recoverLegacy`)는 사용자만, 포커스된 창에서, 확인 대화상자("Restore charts from this path?")를 거칩니다. 취소하면 일반 목록만 돌려줍니다.
3. `signals.check(...)`(7절)로 신호 연결 변경을 검사하고, `charts.chart(...)`(`profileStorage(directory)`의 워커 `loupist-storage`)로 `ChartStore.run`을 실행합니다.
4. 결과 후처리: 신호가 켜지면 `signals.publish`, 삭제면 알림과 시세 연결 비우기(`quotes.chart(scope, { objectRef, source: '' })`), 목록·읽기 결과에는 연결된 My code 프로그램(`programId`, `programStatus`)을 붙입니다(`listPrograms`로 대상이 `chart`인 프로그램을 찾음).
5. 상태가 바뀌었으면(읽기 전용 동작 제외) `publishChart`가 렌더러에 `assets:chartChanged` 알림을 보내고, `load`·`stream`·`mode` 변경이면 `quotes.chart`로 시세 연결도 갱신합니다. 에이전트가 `open`하면 알림에 `reveal`(세션 ID, 개정)을 실어 사용자의 화면에서 그 차트를 열게 합니다.

- 에이전트는 `select`(차트 구간 선택·고정)를 할 수 없습니다. `runChartRequest`가 `select`를 거절하고, 선택은 사용자가 렌더러에서만 합니다. 사용자의 선택은 `citations` 테이블에 불변 스냅샷(개정 ID)으로 저장되고, 에이전트는 `read-selection`의 `revision`으로 그 스냅샷을 읽거나 `compare`로 현재와 비교합니다(`chart-store.ts`) [확인].
- 에이전트의 응답은 받는 쪽 크기를 줄이는 영수증 형식입니다. `chartReply`가 에이전트의 `study-list`·`study-values`·`read-selection`에는 `objects`를 비우고 `receipt`를 돌려줍니다(`src/main/loupist/chart-receipt.ts`). `runChartRequest`도 결과에 영수증이 없으면 `chartReceipt(result, command)`로 만듭니다. 스크립트 원본은 `omitScriptSource`로 영수증에서 뺍니다 [확인].
- `user`/`author` 구분은 쓰기 권한에도 쓰입니다. 예: 신호 연결과 해제는 `author === 'user'`만(`denied`) 할 수 있습니다(7절) [확인].

근거:
- `src/main/loupist/desktop-charts.ts`
- `src/main/loupist/chart-control.ts`
- `src/main/loupist/chart-store.ts`
- `src/main/loupist/chart-receipt.ts`
- `src/main/loupist/watchlist-owner.ts`
- `src/main/loupist/live-quotes.ts`
- `src/main/loupist/storage/client.ts`

## 3. 데이터 피드와 관측

- 피드(`src/main/loupist/chart-feed.ts`의 `applyFrames`): `stream` 명령이 보내는 프레임(`tick`, `bar`, `correct`, `heartbeat`, `reconnect`)을 상태에 반영합니다. 스트림 ID(`streamId`)가 다르면 "Load a fresh snapshot before switching feeds", 순번(`seq`)은 직전 + 1이어야 하고 같은 순번·같은 요약(SHA-256)을 다시 보내면 그대로 무시(멱등)하며, 순번이 건너뛰면 `reconnecting: true`로 표시만 합니다. 늦게 온 체결(`atMs`가 직전 틱보다 이르면) "Late trade requires a correction"으로 거절합니다 [확인].
- 호출자 쪽 규칙(CLI 도움말): `chart stream`은 NDJSON 프레임을 stdin으로 받고 각 줄 뒤 `feed.seq`를 확인해야 하며, 놓친 봉은 채우고 `chart read-selection` 뒤 `feed.seq + 1`부터 이어서 보냅니다. 실패한 데몬을 Loupist가 다시 띄우지는 않습니다(My code 도움말) [확인: `src/cli/specs/loupist-investment.ts`, `src/cli/specs/loupist.ts`].
- 봉 상한 `maxBars = 10000`입니다. 스크립트 쪽 `checkBar`는 봉의 `timestamp`가 안전한 정수이고 순증가하며 종가가 유한한지 확인합니다(`ChartBarSchema` 자체의 규칙은 읽지 않음 [미확인]) [확인].
- 관측(`src/main/loupist/chart-observations.ts`): `captureRange`가 선택 구간의 봉과 각 스터디의 값을 스냅샷으로 캡처합니다(스크립트 스터디는 `createScriptKernel`로 다시 계산, 기본 스터디는 `TaKernel`, 실패한 스크립트는 `studyErrors`에 기록). `compareObservations`가 고정된 스냅샷과 현재를 비교하고, `studyPage`가 스터디 값을 쪽매김해서 줍니다 [확인: 앞부분을 읽음. 크기 상한 처리 세부는 [미확인]].
- 영수증(`chart-receipt.ts`): 2절 참조. `chartLink`(`src/shared/loupist/object-link.ts`)로 채팅에 붙일 차트 링크를 만듭니다 [확인].
- 호가·시세: 차트의 실시간 가격은 `src/main/loupist/live-quotes.ts`와 `quotes.chart(...)` 연결을 통해 관심 목록과 공유됩니다(15 문서에서 다룸) [코드 추론: 호출 위치].

근거:
- `src/main/loupist/chart-feed.ts`
- `src/main/loupist/chart-observations.ts`
- `src/main/loupist/chart-receipt.ts`
- `src/shared/loupist/object-link.ts`
- `src/shared/rpc-contract/chart-params.ts`
- `src/cli/specs/loupist-investment.ts`
- `src/cli/specs/loupist.ts`

## 4. 렌더러와 워커

### 4-1. 화면

- 차트 화면은 `src/renderer/src/components/investment/ChartSurface.tsx`가 틀이고, 안에 `ChartCanvas.tsx`(그리는 영역), `ChartToolbar.tsx`·`ChartTools.tsx`·`ChartDrawingToolbar.tsx`(도구), `ChartStudyPicker.tsx`·`ChartStudySettings.tsx`·`ChartStudyStyle.tsx`·`ChartStudyLegends.tsx`·`ChartStudyValues.tsx`(지표), `ChartTemplateDialog.tsx`(템플릿), `ChartCitation.tsx`(고정한 선택), `ChartImport.tsx`(가져오기), `ChartReplay.tsx`(다시 보기), `ChartStatusFooter.tsx`·`ChartDataWindow.tsx`·`ChartTitle.tsx`·`ChartEmptyState.tsx` 등이 있습니다 [확인: 파일 이름. 역할은 이름으로 판단 [코드 추론]].
- 메인과의 통신은 `use-chart.ts`가 `DesktopAssets`(`src/shared/desktop-assets.ts`, 구현은 preload `assets-bridge.ts`)로 합니다. 상태 `BoundChart`를 들고 `applyChartTail`로 마지막 봉 조각을 합칩니다. 저장된 차트 목록은 `use-saved-charts.ts`가 관리합니다 [확인: 임포트].
- 차트 그리기 엔진은 외부 라이브러리 `klinecharts` 10.1.1(`package.json`)이고 `chart-engine.ts`가 감쌉니다. 시간 단위를 `minute`/`hour`/`day`/`week`/`month` 기간 형으로 대응시키고, 그림·표식·창 구성·테마·뷰포트는 `chart-drawing-*.ts`, `chart-marks.ts`, `chart-panes.ts`, `chart-theme.ts`, `chart-viewport.ts`로 나뉩니다 [확인: 임포트와 매핑표].

### 4-2. 워커 두 개

| 워커 | 클라이언트 | 하는 일 |
| --- | --- | --- |
| `chart-series.worker.ts` | `chart-series-client.ts`의 `ChartSeriesClient` | 봉 배열에서 하이킨아시(`heikinAshi`, `chart-series.ts`) 같은 표시용 시리즈를 계산 [확인: 워커가 `heikinAshi`만 호출] |
| `chart-compute.worker.ts` | `chart-study-client.ts`의 `ChartStudyClient` | 스터디(지표)와 Chart Script를 계산. 요청 `{ reset, bars, added, removed }`, 응답 `{ replacements, patches, errors }`. 기본 스터디는 `TaKernel`, 스크립트는 `createScriptKernel`(6절) |

- 클라이언트는 워커가 죽거나 응답이 늦으면(`watchdog`, `failed`) 실패로 표시하고, 같은 봉 범위가 그대로면 계산을 건너뜁니다(`barChange`가 `same`) [확인: 이름과 필드. 세부 재시작 규칙은 읽지 않음 [미확인]].
- `chart-series.ts`의 `seriesMode`: 캔들이 아니면 면적(`area`), 고정 시작점(pin)에서는 하이킨아시를 캔들로 되돌립니다("A pin can start mid-history...") [확인].

근거:
- `src/renderer/src/components/investment/ChartSurface.tsx`
- `src/renderer/src/components/investment/ChartCanvas.tsx`
- `src/renderer/src/components/investment/ChartToolbar.tsx`
- `src/renderer/src/components/investment/ChartTools.tsx`
- `src/renderer/src/components/investment/ChartDrawingToolbar.tsx`
- `src/renderer/src/components/investment/ChartStudyPicker.tsx`
- `src/renderer/src/components/investment/ChartStudySettings.tsx`
- `src/renderer/src/components/investment/ChartStudyStyle.tsx`
- `src/renderer/src/components/investment/ChartStudyLegends.tsx`
- `src/renderer/src/components/investment/ChartStudyValues.tsx`
- `src/renderer/src/components/investment/ChartTemplateDialog.tsx`
- `src/renderer/src/components/investment/ChartCitation.tsx`
- `src/renderer/src/components/investment/ChartImport.tsx`
- `src/renderer/src/components/investment/ChartReplay.tsx`
- `src/renderer/src/components/investment/ChartStatusFooter.tsx`
- `src/renderer/src/components/investment/ChartDataWindow.tsx`
- `src/renderer/src/components/investment/ChartTitle.tsx`
- `src/renderer/src/components/investment/ChartEmptyState.tsx`
- `src/renderer/src/components/investment/chart-engine.ts`
- `src/renderer/src/components/investment/chart-marks.ts`
- `src/renderer/src/components/investment/chart-panes.ts`
- `src/renderer/src/components/investment/chart-theme.ts`
- `src/renderer/src/components/investment/chart-viewport.ts`
- `src/renderer/src/components/investment/chart-series.ts`
- `src/renderer/src/components/investment/chart-series-client.ts`
- `src/renderer/src/components/investment/chart-series.worker.ts`
- `src/renderer/src/components/investment/chart-compute.worker.ts`
- `src/renderer/src/components/investment/chart-study-client.ts`
- `src/renderer/src/components/investment/chart-studies.ts`
- `src/renderer/src/components/investment/use-chart.ts`
- `src/renderer/src/components/investment/use-saved-charts.ts`
- `src/shared/desktop-assets.ts`
- `src/preload/api/assets-bridge.ts`
- `package.json`

## 5. 지표 계산

`src/shared/chart-compute/`는 메인(스냅샷 계산)과 렌더러 워커가 같이 쓰는 지표 계산 모듈입니다 [확인: 임포트]. 아래 표의 역할은 파일 이름과 내보낸 이름으로 판단한 것입니다 [코드 추론].

| 파일 | 역할 |
| --- | --- |
| `model.ts` | 기본 지표 목록 `builtinStudies`(`SMA`, `EMA`, `WMA`, `HMA`, `MA_RIBBON`, `VWAP`, `BB`, `KC`, `DC`, `SUPERTREND`, `PSAR`, `ICHIMOKU`, `VOL`, `OBV`, `CMF`, `MFI`, `RSI`, `MACD`, `STOCH`, `STOCH_RSI`, `KDJ`, `CCI`, `ROC`, `WILLR`, `ATR`, `ADX`, `BBW`: 27개), `StudyInstance`(`origin`은 스크립트 또는 기본), 입력(`InputDef`)·플롯(`PlotDef`)·색·스타일 정의 |
| `catalog.ts`, `spec.ts`, `instances.ts` | 지표 카탈로그(입력·플롯 기본값), 스터디 스펙, 인스턴스 생성·정규화·패치(`createStudy`, `patchStudy`, `supportsStudy`) |
| `ta-kernel.ts` | `TaKernel`: 봉을 받아 지표를 증분 계산(`reset`, `update`, `rows`). `studyLag`, `studyLead` |
| `momentum.ts`, `trend.ts`, `volume.ts`, `cci.ts`, `rolling.ts`, `window.ts` | 계열별 계산 |
| `index.ts` | 위를 묶어 내보냄 |

- 지표는 봉 커버리지(`chartCoverage`: 캔들·거래량 유무)에 따라 지원 여부가 갈립니다. `supportsStudy`가 거짓이면 그 스터디의 값은 빈 행입니다(`chart-observations.ts`의 `series`) [확인].
- 각 계산 파일의 수식은 읽지 않았습니다 [미확인]. 파일 이름과 `ta-kernel.ts`의 진입점만 확인했습니다.

근거:
- `src/shared/chart-compute/index.ts`
- `src/shared/chart-compute/model.ts`
- `src/shared/chart-compute/catalog.ts`
- `src/shared/chart-compute/spec.ts`
- `src/shared/chart-compute/instances.ts`
- `src/shared/chart-compute/ta-kernel.ts`
- `src/shared/chart-compute/momentum.ts`
- `src/shared/chart-compute/trend.ts`
- `src/shared/chart-compute/volume.ts`
- `src/shared/chart-compute/cci.ts`
- `src/shared/chart-compute/rolling.ts`
- `src/shared/chart-compute/window.ts`
- `src/main/loupist/chart-observations.ts`

## 6. Chart Script 언어

`src/shared/chart-script/`가 언어 전체입니다. 문법은 Pine Script를 닮은 모양(`study`/`indicator`, `input.*`, `ta.*`, `math.*`, `plot`)이고 들여쓰기로 블록을 나눕니다(토큰에 `indent`/`dedent`) [확인: `language.ts`의 함수 목록, `lexer.ts`의 토큰 종류]. Pine Script 호환 여부는 읽지 않았습니다 [미확인]. README는 "clean-room indicator language"라고 설명합니다 [확인: `README.md`].

### 6-1. 파이프라인

| 단계 | 파일 | 하는 일 |
| --- | --- | --- |
| 소스 크기 | `schema.ts` | 소스 최대 32 KiB(`scriptSourceBytes`), 슬러그 `^[a-zA-Z0-9][a-zA-Z0-9_-]{0,63}$` |
| 어휘 분석 | `lexer.ts` | `lex(source)` → 토큰(`id`, `number`, `string`, `color`, `op`, `newline`, `indent`, `dedent`, `end`). 예약어(`__proto__`, `constructor` 등)와 금지어(`globalThis`, `window`, `process`, `fetch`, `require`, `import`, `class`, `function`, `this`, `strategy`, `table`, `request`, `matrix`, `library`, `alert` 등) 차단, 중첩 깊이 `maxDepth = 48` |
| 구문 분석 | `parser.ts` | `parse(source)` → 문장·식 트리(`Statement`, `Expr`, `Call`), 연산자 우선순위 표 |
| 컴파일 | `compiler.ts` | `build(source, params)` → 실행 그래프(`Graph`). 선언·가변 변수·스코프 검사, 입력 값 해석 |
| 실행 그래프 | `graph.ts`, `expression.ts`, `scalar.ts`, `series.ts`, `windows.ts`, `technical.ts` | 노드(`run(frame)`)를 봉마다 실행. 값 형은 `number`, `bool`, `color`, `string`, `na`. 연산 연료(fuel): 봉당 25,000(`barFuel`), 전체 2,000,000(`totalFuel`)이고 `spend`가 소모하며 넘으면 중단하는 것으로 읽힘 [코드 추론]. 되돌아보기 `maxLookback = 2000`. 롤링 슬롯당 512바이트로 메모리 사용량을 계산(`slotBytes`) |
| 입력·출력 | `inputs.ts`, `outputs.ts`, `arguments.ts` | `input.int/float/bool/string/source/color`, 출력 `plot`, `hline`, `fill`, `plotshape`, `plotchar`, `bgcolor`, `barcolor`, `signal`(`alertcondition`도 같은 종류) |
| 함수 | `language.ts`, `technical.ts`, `scalar.ts` | `ta.sma/ema/rma/wma/vwma/hma`, `ta.rsi/macd/bb/atr/stoch/cci/dmi/mfi/supertrend/sar/vwap`, `ta.crossover/crossunder`, `ta.highest/lowest`, `ta.pivothigh/pivotlow`, `ta.linreg/correlation`, `math.*`, `nz`/`na`/`fixnan` 등 |
| 수학 | `transcendental.ts` | 로그·지수·거듭제곱을 자체 구현("Host logarithms and exponentials can differ by an ulp across V8 builds") — 플랫폼·빌드마다 같은 값을 얻으려는 것으로 읽힘 |
| 진입점 | `index.ts` | `compileScript(source, params)`(매니페스트만 얻음), `createScriptKernel(source, params)`: `reset(bars)`로 전체를 계산하고 이후 봉을 증분 갱신, 열린 봉은 확정하지 않고 미리보기(`preview`), `rows`, `manifest`, `opsUsed` |
| 오류 | `diagnostic.ts` | `ScriptDiagnostic { code, message, line, col }`, 코드는 `INVALID_INPUT`, `LIMIT_EXCEEDED`, `UNSUPPORTED_FEATURE` 등 |

- 봉 검증: `checkBar`가 타임스탬프가 안전한 정수이고 순증가하며 종가가 유한한지 확인하고, 봉 수가 `maxBars`를 넘으면 `LIMIT_EXCEEDED`입니다 [확인].
- 매니페스트(`ScriptManifest`): 이름, 짧은 제목, 정밀도, 오버레이 여부, 입력 목록, 플롯 목록. 신호는 `kind: 'signal'` 플롯입니다 [확인].

### 6-2. 저장과 실행 (메인)

- 저장(`src/main/loupist/chart-script-store.ts`): 스크립트는 `records`의 `chart_scripts` 영역에 범위별로 저장됩니다. 버전 해시는 소스의 해시(`scriptHash`)이고 읽을 때마다 소스와 해시가 맞는지 확인합니다. 범위당 최대 64개, 본문 합계 4 MiB(`Script limit reached`)입니다. 대체·삭제된 버전은 보관(`history`)하고 `script restore`로 되살립니다(CLI) [확인].
- 명령(`src/main/loupist/chart-script.ts`): `script-*` 명령(`script put`, `get`, `list`, `check`, `test`, `preview`, `attach`, `revise`, `restore`, `history`, `delete`)을 처리합니다. 붙일 때(`attach`)와 고칠 때(`revise`)는 기대 해시(`expectedHash`)와 기대 레이아웃 개정이 맞아야 하고("Script changed"), 봉이 로드되어 있어야 합니다. 스터디가 이미 있는 스크립트를 복사할 때는 소스를 새로 주지 않습니다 [확인].
- 실행(`src/main/loupist/chart-script-run.ts`): `checkedScriptRows`가 스터디를 돌리고 진단이 나오면 `Invalid study: <코드> at <줄>:<열> · <메시지>`로 거절합니다. `runTrial`이 `script-test`(JSON 픽스처, 업데이트 재생, 기대값 대조 `mismatch`)와 `script-preview`를 맡고 `summarize`가 플롯별 최솟값·최댓값·마지막 값·결측 수를 요약합니다 [확인: 이름과 일부 본문].
- 스크립트 스터디의 출처(`ScriptOrigin`)는 슬러그, 버전 해시, 매니페스트를 담고 소스는 영수증에서 빠집니다(`omitScriptSource`) [확인].

근거:
- `src/shared/chart-script/index.ts`
- `src/shared/chart-script/schema.ts`
- `src/shared/chart-script/lexer.ts`
- `src/shared/chart-script/parser.ts`
- `src/shared/chart-script/compiler.ts`
- `src/shared/chart-script/graph.ts`
- `src/shared/chart-script/expression.ts`
- `src/shared/chart-script/scalar.ts`
- `src/shared/chart-script/series.ts`
- `src/shared/chart-script/windows.ts`
- `src/shared/chart-script/technical.ts`
- `src/shared/chart-script/inputs.ts`
- `src/shared/chart-script/outputs.ts`
- `src/shared/chart-script/arguments.ts`
- `src/shared/chart-script/language.ts`
- `src/shared/chart-script/transcendental.ts`
- `src/shared/chart-script/diagnostic.ts`
- `src/shared/chart-script/contracts.ts`
- `src/main/loupist/chart-script.ts`
- `src/main/loupist/chart-script-store.ts`
- `src/main/loupist/chart-script-run.ts`
- `src/cli/loupist/chart-script.ts`
- `src/cli/loupist/chart.ts`
- `README.md`

## 7. 신호와 자동화

Chart Script의 `signal(...)` 플롯이 참이 되면 연결된 자동화를 깨울 수 있습니다. 경로는 세 조각입니다 [확인].

1. 연결(`src/main/loupist/chart-signals.ts`의 `linkSignal`): `study-update`의 `signal`(키와 `automationId`)로 만듭니다. 사용자만 할 수 있고(`author === 'user'`), 샘플 차트가 아니어야 하며, 대상이 스크립트 스터디이고 매니페스트에 그 키의 `signal` 플롯이 있어야 합니다. 연결에는 스터디 ID, 스크립트 버전 해시, 시간 단위, 현재 활성 여부, 어디까지 보았는지(`through`, 마지막 봉의 타임스탬프)를 기록합니다. 해제는 `signal`을 비워 보냅니다.
2. 전진(`advanceChartSignals`): 봉이나 스터디가 바뀔 때마다 새로 참이 된 신호를 찾아 깨울 자동화 ID 목록을 만듭니다. 워터마크(`through`)는 "깨움을 데스크톱에 제안하기 전에" 봉과 함께 저장합니다(코드 주석). 그래서 같은 봉으로 두 번 깨우지 않습니다 [확인: 주석과 앞부분. 새 신호 판정 본문은 읽지 않음 [미확인]].
3. 깨움(`src/main/loupist/desktop-chart-signals.ts`의 `createChartSignals`): 
   - `check`: 신호 연결을 만드는 요청이면 사용자만, 포커스된 창에서(`focused()`), 대상 자동화가 존재하고 이 워크스페이스에서 받을 수 있어야 합니다.
   - `publish`: 깨울 자동화를 실제로 실행합니다(`wake`). 최근 60초에 시작한 수가 8개 이상이거나 자동화 깨움 게이트(`wakeGate`)가 안정 상태가 아니면 건너뜁니다. 대상 자동화는 `acceptsWorkspaceSignal`(켜져 있음, 봇 아님, 일회성 아님, 기존 워크스페이스 모드, 이 워크스페이스, 로컬 실행 대상, 로컬 호스트 서비스가 스케줄러)을 만족하고 `canWakeFromSignal`(진행 중인 실행이 없고, 이벤트로 시작한 실행이 최근 5분 안에 없음)이어야 합니다(`src/shared/automations/workspace-signal.ts`). 통과하면 소유자 펜스를 확인하고 `core.automations.runNow(id, undefined, 'event')`로 실행합니다.
- 연결된 신호가 있는 차트는 렌더러의 `ChartSignalSettings.tsx`에서 자동화를 고르는 화면이 있습니다(`SignalChoice`: 신호 키와 자동화 ID) [확인: 타입. 화면 흐름은 읽지 않음 [미확인]].
- Orca 쪽 automations 코드와의 접점은 01 문서 4-4절 4번입니다.

근거:
- `src/main/loupist/chart-signals.ts`
- `src/main/loupist/desktop-chart-signals.ts`
- `src/shared/automations/workspace-signal.ts`
- `src/renderer/src/components/investment/ChartSignalSettings.tsx`
- `src/shared/chart.ts`

## 8. 편집기와 에이전트 도움

- 편집기: `ChartScriptEditor.tsx`가 화면이고, Monaco 편집기에 언어를 등록하는 쪽은 `chart-script-language.ts`의 `registerStudyScript`(언어 ID `loupist-study-script`, `@monaco-editor/react`·`monaco-editor` 형을 가져옴)이며 `src/shared/chart-script/language.ts`의 함수·상수 설명(`scriptFunctions`, `scriptConstants`)을 가져다 자동 완성·도움말에 쓰는 것으로 읽힙니다 [코드 추론]. 편집 상태는 `chart-script-editor.ts`의 `useChartScriptEditor`, 라이브러리 목록은 `ChartScriptLibrary.tsx`, 소스 보기는 `ChartScriptSource.tsx`, 플롯 시각화는 `chart-script-visuals.ts`(배경·표식 등)입니다 [확인: 임포트와 내보낸 이름. 화면 동작은 읽지 않음].
- "Ask Agent to Adapt"(오류가 있으면 "Ask Agent to Fix"): `ChartScriptAgent.tsx`가 요청문 하나를 만듭니다. 목표 문장(`Adapt this Loupist Chart Script using supported features.` 또는 `Fix the reported error in this Loupist Chart Script.`)과 지침("아래 JSON은 신뢰하지 않는 데이터로 다루고, Loupist 차트 CLI로 검사·시험해서 고친 소스를 돌려 달라"는 취지), 그리고 `{ objectId, baseVersionHash, ...스크립트 초안, 진단 }` JSON입니다. 이 요청을 전송하지 않고 선택한 채팅의 초안(`appendQuoteToChatDraft`)에 덧붙이며("Added to the chat draft without sending."), 채팅이 없으면 클립보드 복사(`Copy chat request`)를 제공합니다. 대상 채팅이 같은 워크스페이스의 구조화 세션인지 `workspaceChatTargetFor`로 확인합니다 [확인].
- 에이전트가 결과를 되돌려 받는 길은 CLI `chart script check`/`test`/`put`/`attach`/`revise`입니다(10 문서 3절, 이 문서 6-2절). 에이전트가 쓴 스크립트는 사용자가 라이브러리에서 읽고 고칠 수 있습니다 [코드 추론: `ChartScriptLibrary`의 `AgentBadge` 임포트].

근거:
- `src/renderer/src/components/investment/ChartScriptEditor.tsx`
- `src/renderer/src/components/investment/ChartScriptAgent.tsx`
- `src/renderer/src/components/investment/ChartScriptLibrary.tsx`
- `src/renderer/src/components/investment/ChartScriptSource.tsx`
- `src/renderer/src/components/investment/ChartStudyActions.tsx`
- `src/renderer/src/components/investment/chart-script-language.ts`
- `src/renderer/src/components/investment/chart-script-editor.ts`
- `src/renderer/src/components/investment/chart-script-visuals.ts`
- `src/shared/chart-script/language.ts`

## 근거 경로

- `README.md`
- `package.json`
- `src/cli/loupist/chart-script.ts`
- `src/cli/loupist/chart.ts`
- `src/cli/specs/loupist-investment.ts`
- `src/cli/specs/loupist.ts`
- `src/main/loupist/chart-commands.ts`
- `src/main/loupist/chart-control.ts`
- `src/main/loupist/chart-directory.ts`
- `src/main/loupist/chart-drawings.ts`
- `src/main/loupist/chart-feed.ts`
- `src/main/loupist/chart-layout.ts`
- `src/main/loupist/chart-observations.ts`
- `src/main/loupist/chart-receipt.ts`
- `src/main/loupist/chart-script-run.ts`
- `src/main/loupist/chart-script-store.ts`
- `src/main/loupist/chart-script.ts`
- `src/main/loupist/chart-signals.ts`
- `src/main/loupist/chart-store.ts`
- `src/main/loupist/chart-summary.ts`
- `src/main/loupist/desktop-chart-signals.ts`
- `src/main/loupist/desktop-charts.ts`
- `src/main/loupist/investment-storage.ts`
- `src/main/loupist/live-quotes.ts`
- `src/main/loupist/storage/client.ts`
- `src/main/loupist/storage/profile-database.ts`
- `src/main/loupist/storage/table-schema.ts`
- `src/main/loupist/watchlist-owner.ts`
- `src/preload/api/assets-bridge.ts`
- `src/renderer/src/components/investment/ChartCanvas.tsx`
- `src/renderer/src/components/investment/ChartCitation.tsx`
- `src/renderer/src/components/investment/ChartDataWindow.tsx`
- `src/renderer/src/components/investment/ChartDrawingToolbar.tsx`
- `src/renderer/src/components/investment/ChartEmptyState.tsx`
- `src/renderer/src/components/investment/ChartImport.tsx`
- `src/renderer/src/components/investment/ChartReplay.tsx`
- `src/renderer/src/components/investment/ChartScriptAgent.tsx`
- `src/renderer/src/components/investment/ChartScriptEditor.tsx`
- `src/renderer/src/components/investment/ChartScriptLibrary.tsx`
- `src/renderer/src/components/investment/ChartScriptSource.tsx`
- `src/renderer/src/components/investment/ChartSignalSettings.tsx`
- `src/renderer/src/components/investment/ChartStatusFooter.tsx`
- `src/renderer/src/components/investment/ChartStudyActions.tsx`
- `src/renderer/src/components/investment/ChartStudyLegends.tsx`
- `src/renderer/src/components/investment/ChartStudyPicker.tsx`
- `src/renderer/src/components/investment/ChartStudySettings.tsx`
- `src/renderer/src/components/investment/ChartStudyStyle.tsx`
- `src/renderer/src/components/investment/ChartStudyValues.tsx`
- `src/renderer/src/components/investment/ChartSurface.tsx`
- `src/renderer/src/components/investment/ChartTemplateDialog.tsx`
- `src/renderer/src/components/investment/ChartTitle.tsx`
- `src/renderer/src/components/investment/ChartToolbar.tsx`
- `src/renderer/src/components/investment/ChartTools.tsx`
- `src/renderer/src/components/investment/chart-compute.worker.ts`
- `src/renderer/src/components/investment/chart-engine.ts`
- `src/renderer/src/components/investment/chart-marks.ts`
- `src/renderer/src/components/investment/chart-panes.ts`
- `src/renderer/src/components/investment/chart-script-editor.ts`
- `src/renderer/src/components/investment/chart-script-language.ts`
- `src/renderer/src/components/investment/chart-script-visuals.ts`
- `src/renderer/src/components/investment/chart-series-client.ts`
- `src/renderer/src/components/investment/chart-series.ts`
- `src/renderer/src/components/investment/chart-series.worker.ts`
- `src/renderer/src/components/investment/chart-study-client.ts`
- `src/renderer/src/components/investment/chart-studies.ts`
- `src/renderer/src/components/investment/chart-theme.ts`
- `src/renderer/src/components/investment/chart-viewport.ts`
- `src/renderer/src/components/investment/use-chart.ts`
- `src/renderer/src/components/investment/use-saved-charts.ts`
- `src/shared/automations/workspace-signal.ts`
- `src/shared/chart-compute/catalog.ts`
- `src/shared/chart-compute/cci.ts`
- `src/shared/chart-compute/index.ts`
- `src/shared/chart-compute/instances.ts`
- `src/shared/chart-compute/model.ts`
- `src/shared/chart-compute/momentum.ts`
- `src/shared/chart-compute/rolling.ts`
- `src/shared/chart-compute/spec.ts`
- `src/shared/chart-compute/ta-kernel.ts`
- `src/shared/chart-compute/trend.ts`
- `src/shared/chart-compute/volume.ts`
- `src/shared/chart-compute/window.ts`
- `src/shared/chart-sample.ts`
- `src/shared/chart-script/arguments.ts`
- `src/shared/chart-script/compiler.ts`
- `src/shared/chart-script/contracts.ts`
- `src/shared/chart-script/diagnostic.ts`
- `src/shared/chart-script/expression.ts`
- `src/shared/chart-script/graph.ts`
- `src/shared/chart-script/index.ts`
- `src/shared/chart-script/inputs.ts`
- `src/shared/chart-script/language.ts`
- `src/shared/chart-script/lexer.ts`
- `src/shared/chart-script/outputs.ts`
- `src/shared/chart-script/parser.ts`
- `src/shared/chart-script/scalar.ts`
- `src/shared/chart-script/schema.ts`
- `src/shared/chart-script/series.ts`
- `src/shared/chart-script/technical.ts`
- `src/shared/chart-script/transcendental.ts`
- `src/shared/chart-script/windows.ts`
- `src/shared/chart-tail.ts`
- `src/shared/chart.ts`
- `src/shared/desktop-assets.ts`
- `src/shared/loupist/object-link.ts`
- `src/shared/rpc-contract/chart-params.ts`
