# 12. Lens

> 설명 기준 커밋: `77208aa3fa` (2026-12-17 커밋) · 작성일: 2026-12-18
> 이 문서는 개발자용 구조 설명입니다. 경로는 저장소 루트 기준이며 줄 번호는 쓰지 않습니다.
> 표기: [확인] 코드를 직접 읽어 확인 · [코드 추론] 이름·구조·임포트로 판단 · [미확인] 확인 못 함

Lens는 에이전트와 사용자가 함께 쓰는 Markdown 위키이고, 페이지에 정확 소수 Checks를 붙일 수 있습니다. 이 문서는 저장 구조, 사용자 영역(My Notes) 보호, 에이전트 편집 규칙, Checks, 비교·내보내기, 렌더러를 설명합니다. World와의 관계(Checks가 World 관측값을 읽음)는 [11-world-knowledge.md](./11-world-knowledge.md)와, 에이전트가 Lens에 닿는 길은 [10-agent-bridge.md](./10-agent-bridge.md)와 이어집니다.

## 1. 구성

| 층 | 위치 | 하는 일 |
| --- | --- | --- |
| 메인: 위키 엔진 | `src/main/loupist/lens-wiki/`(15개 소스 파일) | 파일 저장, 페이지·체크·비교·내보내기 처리, 검색 색인 |
| 메인: 진입 | `src/main/loupist/lens-wiki/service.ts`의 `executeLens`, `src/main/loupist/desktop-room.ts`의 `lens` 분기 | 요청을 확인하고 워커로 보냄 |
| 실행 위치 | 워커 스레드 `loupist-storage`(`src/main/loupist/storage/loupist-worker-entry.ts`가 `lens-wiki/worker`의 `runLens`를 불러옴) | Lens 작업은 이 워커 안에서 돎(01 문서 5절) [확인] |
| 공유 | `src/shared/loupist/`의 `lens-request.ts`, `lens-page.ts`, `lens-sections.ts`, `lens-wiki.ts`, `lens-id.ts`, `lens.ts`(함수 `adjusted` 하나뿐), `decimal-check.ts`, `percentage-terms.json` | 요청·페이지·체크 스키마, 섹션 분리, 정확 소수 계산 |
| CLI | `src/cli/loupist/lens.ts`, `src/cli/specs/lens.ts` | `loupist lens ...`, `loupist world export`·`world import` 명령 |
| 에이전트 지시문 | `src/main/loupist/context/lens-instruction.ts` | My Rules 변경을 사용자 지시와 맞춰 승인 |
| 렌더러 | `src/renderer/src/components/investment/`의 `Lens` 접두 컴포넌트(16개), `lens-api.ts`, `lens-markdown.ts` | 문서, 서재, 점검, 비교, 편집기, 내보내기 화면 |

- 요청은 `LensParams`(`selector`, `requestId`, `lens`)로 오고, 안쪽 `lensRequest`의 동작(`action`)은 `status`, `list`, `search`, `page.show`, `page.create`, `page.patch`, `page.archive`, `backlinks`, `evolution.add`, `check.list`, `check.upsert`, `check.remove`, `check.evaluate`, `compare`, `rules.get`, `rules.set`, `rules.toggle`, `export`, `import`, `world.export`, `world.import`, `world.imports`, `suggestion.list`, `suggestion.resolve`입니다. 한 번에 최대 50개를 목록으로 돌려줍니다(`limit` 1~50) [확인: `lens-request.ts`].
- 행위자(`actor`)는 `user`(렌더러 IPC)와 `agent`(RPC) 둘이고, 같은 코드가 둘 다 처리하되 보이는 범위와 쓰기 규칙이 다릅니다(2·3절) [확인: `service.ts`의 `LensHost`].
- 요청 전 확인(`check(host)`): 중단 신호 없음, 호스트·접근 권한 `current()` 참, 접근의 프로젝트와 프로필 폴더가 호스트와 같음. 하나라도 어긋나면 `denied` [확인].
- 에이전트가 `input.userInstructed === true`를 붙이면 `takeLensInstruction`이 그 세션에서 사용자가 실제로 친 지시와 일치하는지 확인하고, 아니면 `user_instruction_required`로 끝납니다(5절) [확인].
- 큰 응답은 8 MiB를 넘으면 `frame_too_large`로 거절하고(내보내기를 사용자가 부르는 경우 제외), 요청 형식 오류(`ZodError`)는 `invalid_lens_request`(가져오기는 `invalid_lens_bundle`)로 바꿔 보여 줍니다 [확인: `worker.ts`].

근거:
- `src/main/loupist/lens-wiki/service.ts`
- `src/main/loupist/lens-wiki/worker.ts`
- `src/main/loupist/storage/loupist-worker-entry.ts`
- `src/main/loupist/desktop-room.ts`
- `src/shared/loupist/lens-request.ts`
- `src/shared/loupist/lens-page.ts`
- `src/shared/loupist/lens-sections.ts`
- `src/shared/loupist/lens-wiki.ts`
- `src/shared/loupist/lens-id.ts`
- `src/shared/loupist/lens.ts`
- `src/shared/loupist/decimal-check.ts`
- `src/shared/loupist/percentage-terms.json`
- `src/cli/loupist/lens.ts`
- `src/cli/specs/lens.ts`
- `src/main/loupist/context/lens-instruction.ts`

## 2. 페이지 저장과 Markdown

### 2-1. 파일 구조

Lens는 데이터베이스가 아니라 프로필 폴더 안의 실제 파일 트리입니다. 위치는 `<프로필 폴더>/loupist/lens/<scopeKey>`이고 `scopeKey`는 프로젝트 범위를 나타내는 64자리 16진수입니다(`runLens`의 `join(directory, 'loupist', 'lens', work.scopeKey)`) [확인]. 한 프로젝트의 워크스페이스들이 같은 Lens를 씁니다(범위가 `access.project`) [확인: `service.ts`].

| 경로(Lens 폴더 기준) | 내용 | 근거 |
| --- | --- | --- |
| `manifest.json` | `format: "loupist.lens.v1"`, 영수증 목록, 규칙 사용 여부, 개정 번호, 규칙 해시, 내용 유무 | `store.ts`의 `readManifest` |
| `pages/<종류>/<슬러그>.md` | 페이지. 맨 위에 YAML 머리말(`---`)이 있고 그 아래가 본문. 종류는 `entity`, `theme`, `thesis`, `method`, `comparison`, `note` | `store.ts`의 `parsePage`, `readTree` |
| `meta/rules.md` | My Rules 본문(최대 16 KiB) | `lens-page.ts`의 `lensRules` |
| `meta/citations.json` | 인용 스냅샷 | `store.ts` |
| `meta/checks.json` | 정확 소수 Checks 정의와 마지막 스냅샷 | `store.ts` |
| `meta/evolution.jsonl` | 변경 요약 이력 | `store.ts` |
| `meta/revisions/<sha256>.jsonl` | 페이지별 개정 사슬 | `store.ts`의 `historyFile` |
| `meta/suggestions/<sha256>.json` | 충돌로 보류된 에이전트 제안 | `store.ts`의 `suggestionFile` |
| `meta/legacy.jsonl` | 옛 Lens 데이터를 가져온 흔적 | `store.ts`, `migration.ts` |
| `.transaction.json` | 쓰는 도중의 저널(이 파일이 있으면 `readRules`가 규칙을 읽지 않음) | `store.ts`의 `readRules`, `files.ts` |
| `.local/index.sqlite` | 검색·역링크 색인(재생성 가능) | `store.ts`의 `withLens`, `index.ts` |

- 페이지 ID는 `<종류>/<슬러그>` 꼴이고(슬러그는 소문자·숫자·하이픈, 96자 이하, Windows 예약 이름 `con`, `nul`, `com1` 등은 금지: `lens-id.ts`) ID의 앞 부분이 `kind`와 같아야 합니다. 본문은 UTF-8 128 KiB 이하, 별칭·태그는 각 64개 이하, 엔티티·피어는 각 128개 이하입니다(`pageDraft`) [확인].
- 개정은 `revision`이 1부터 늘고 `updatedBy`는 `user`, `agent`, `legacy`, `import` 중 하나입니다. 파일을 사용자가 손으로 고치면(Obsidian 같은 외부 편집 포함) 다음에 읽을 때 개정을 하나 올리고 `updatedBy: 'user'`로 기록합니다(`decode`에서 파일 내용이 마지막 개정과 다르면 `revision + 1`) [확인]. 외부 편집기로 고친 경우도 같이 처리되는 것으로 읽힙니다 [코드 추론].
- 안전한 파일 쓰기: 모든 경로가 절대 경로이고 허용된 이름 패턴만 쓰며(`safePath`), 일반 파일이고 하드 링크 수가 1이어야 읽습니다(`unsafe_lens_file`). 쓸 때는 임시 파일에 쓴 뒤 이전 내용의 해시가 같을 때만 이름을 바꿔 덮어씁니다(`lens_file_changed`). 폴더 권한은 `0o700`입니다 [확인: `files.ts`].
- 검색과 역링크 색인(`index.ts`): SQLite FTS5(`tokenize='trigram'`) 가상 테이블을 둘 만듭니다. `public_pages`(제한되지 않은 페이지, 사용자 영역을 뺀 본문)와 `local_pages`(전체). `[[위키링크]]`는 제목·별칭·ID가 정확히 하나의 페이지에 대응할 때만 역링크가 됩니다. 에이전트는 `public_pages` 쪽만 보고 사용자(`desktop`)는 `local_pages`를 봅니다 [확인].
- 제한된 페이지(`restricted`): 에이전트(`actor: 'agent'`)에게는 `restricted`가 아닌 페이지와 그 체크만 보이고, 사용자 화면에는 모두 보입니다(`worker.ts`의 `desktop || !p.restricted`). 개정 머리가 제한 표시이면 에이전트는 그 페이지를 고칠 수도 없습니다(`lens_revision_conflict`) [확인].

### 2-2. My Notes 보호 (U7)

보호의 구현은 두 곳에 있습니다 [확인].

- 구분 규칙(`src/shared/loupist/lens-sections.ts`의 `split`): 본문을 Markdown 제목 줄(`#`~`######`)로 나눈 구역으로 보고, 제목을 NFKC 정규화·소문자화했을 때 `my notes`이거나 구역 안에 주석 `<!-- loupist:user-owned -->`가 있으면 그 구역이 사용자 소유(`owned`)입니다. 사용자 소유 구역 아래의 하위 제목 구역도 같은 깊이 규칙으로 함께 소유가 됩니다. 코드 울타리(```)와 `~~~` 안의 `#`은 제목으로 세지 않습니다.
- 에이전트 쓰기에서의 규칙:
  1. 에이전트가 보낸 본문에 소유 구역이 들어 있으면 거절합니다(`savePage`의 `omitUserSections(draft.body) !== draft.body` → `user_owned_section_protected`). 에이전트는 소유 구역을 보지 못한 상태(`omitUserSections`로 걸러진 본문)로 편집합니다.
  2. 저장할 때 `restoreUserSections(head.body, candidate.body)`가 기존 본문의 소유 구역을 원래 자리(뒤따르는 제목 기준)에 다시 끼워 넣고, 병합 결과의 소유 구역 텍스트가 원본과 정확히 같은지 한 번 더 검사합니다. 다르면 `user_owned_section_protected`입니다.
  3. 구역 단위 편집(`patchSections`, 동작 `replace`/`append`/`remove`)은 제목이 둘 이상이거나(없는 제목에 `append`만 예외) 본문이 비면 `section_not_unique`, `missing_section_text`로 거절합니다.
  4. 같은 코드가 `authoring.ts`의 두 군데(저장과 패치)에서 `user_owned_section_protected`를 냅니다.
- 내보내기(2절 바로 아래 4절)는 `includeUserNotes`가 없으면 `omitUserSections`로 사용자 영역을 빼고 진화 이력의 요약도 비웁니다. 검색 색인도 에이전트용에서는 사용자 영역을 뺍니다 [확인].
- 화면 쪽(`src/renderer/src/components/investment/LensPageEditor.tsx`)이 사용자 영역을 어떻게 보여 주고 고치게 하는지는 읽지 않았습니다 [미확인].

### 2-3. 에이전트 편집 규칙 (`authoring.ts`, `guards.ts`)

`savePage`가 에이전트와 사용자의 쓰기를 모두 처리하며, 에이전트일 때 다음이 추가됩니다 [확인].

- 개정 충돌: 기대 개정(`expectedRevision`)이 현재 머리와 다르면 사용자 쓰기는 `lens_revision_conflict`로 끝나지만, 에이전트 쓰기는 3-방향 병합(`mergeText`, `mergeDraft`)을 먼저 시도합니다. 같은 자리를 서로 고쳐 합칠 수 없거나, 병합 결과가 사람이 쓴 줄을 지우거나 되살리거나(`changesHumanText`), 사용자 지시 없이 기존 본문의 인용 참조를 빠뜨리면 합치지 않고 제안(`suggestion`)으로 보류하고 `staged_conflict`(`user_edit_conflict`)를 돌려줍니다. 사용자가 나중에 `suggestion.list`/`suggestion.resolve`로 처리합니다.
- 인용: 본문의 각주 `[^id]`는 모두 인용 스냅샷이 있어야 합니다(`missing_citation`). 새 인용은 한 페이지에만 붙고 ID가 겹치면 안 됩니다(`invalid_citation`). 위키 안의 글이나 방법 페이지는 1차 근거로 인용할 수 없습니다(`wiki_is_not_primary_evidence`).
- 자동 생성 방법(`method`) 페이지: 사용자 지시 없이 에이전트가 만들면 서로 독립적인 엔티티가 둘 이상이고 독립적인 1차 출처(공시·녹취록·데이터셋·보고서·기사, URL이나 발행자 있음)가 둘 이상이어야 합니다(`insufficient_independent_evidence`). 독립성은 식별자(FIGI, ISIN, LEI, 상장, 이름·별칭)와 출처 키(인용문, 제목, 발행자, URL)를 이어 붙인 집합이 둘 이상인지로 판정합니다.
- 변경이 없으면 `unchanged`를 돌려주고 개정을 만들지 않습니다.
- 확정되면 진화 이력(`evolutionEntry`)에 한 줄이 쌓입니다.

근거:
- `src/main/loupist/lens-wiki/store.ts`
- `src/main/loupist/lens-wiki/files.ts`
- `src/main/loupist/lens-wiki/index.ts`
- `src/main/loupist/lens-wiki/markdown.ts`
- `src/main/loupist/lens-wiki/authoring.ts`
- `src/main/loupist/lens-wiki/guards.ts`
- `src/main/loupist/lens-wiki/page-input.ts`
- `src/main/loupist/lens-wiki/worker.ts`
- `src/shared/loupist/lens-sections.ts`
- `src/shared/loupist/lens-page.ts`
- `src/shared/loupist/lens-id.ts`
- `src/renderer/src/components/investment/LensPageEditor.tsx`

## 3. Checks (정확 소수)

Checks는 페이지에 붙인 "이 수치가 조건을 넘으면 알린다"는 규칙입니다. 계산은 LLM 없이 큰 정수 분수 산술로만 합니다(README의 "0-LLM exact-decimal Checks") [확인].

### 3-1. 정의 (`src/shared/loupist/lens-wiki.ts`)

- 대상(`target`): 지표 하나(`metric`: 엔티티 + 차원) 또는 두 지표의 파생(`derived`: `ratio`, `diff`, `pct_change`, 왼쪽·오른쪽 피연산자). 차원(`portableDimension`)은 기간 선택(`exact` 기간 또는 `latest`)을 포함하고, 금액·주당 단위에는 통화가 필요합니다.
- 조건(`triggerWhen`): `gt`, `gte`, `lt`, `lte`, `eq`, `neq`(기호 `>`, `>=`, `<`, `<=`, `=`, `!=` 별칭 포함), `between`(포함 여부 선택), `contested`, `stale`(`maxAgeDays`)입니다. 비교값은 소수 문자열(`decimalLiteral`: 최대 130자, 숫자 128자리 이하)만 받습니다.
- 상태(`snapshot.state`): `ok`, `triggered`, `contested`, `unbound`, `stale`. 마지막 스냅샷에 기간·값 목록(최대 256개)·관측 시각이 남습니다.
- `alertOnContested`(기본 켜짐), `enabled`(기본 켜짐), 만든 이(`agent`, `user`, `import`)도 정의에 있습니다 [확인].

### 3-2. 계산 (`src/shared/loupist/decimal-check.ts`)

- `exactDecimal`은 `[+-]?숫자(.숫자)?` 형식만 허용합니다. 값을 `{ n: bigint, d: bigint }` 분수로 바꿔(`10n ** 소수자릿수`) 교차 곱으로 비교하므로 부동소수점 오차가 없습니다(`compareDecimals`, `testDecimal`).
- 파생 계산: `diff`는 두 분수의 차, `ratio`는 나눗셈, `pct_change`는 차에 100을 곱해 오른쪽 값의 절댓값으로 나눈 값입니다. 오른쪽이 0이면 결과 없음(`undefined`)이고 상태는 `unbound`가 됩니다. `between`에서 최솟값이 최댓값보다 크면 `invalid_range`입니다 [확인].

### 3-3. 평가 (`src/main/loupist/lens-wiki/checks.ts`)

World의 관측값을 `WorldBindingPort`(`resolveEntity`, `getObservations`)로 읽습니다. 포트의 구현은 `src/main/loupist/knowledge/world-binding-adapter.ts`(`WorldBindingAdapter`)이고, `service.ts`가 World 스냅샷(`openWorldBinding`)을 만들어 워커에 넘깁니다 [확인].

1. 엔티티 연결(`resolveEntity`): 식별자 우선순위 `figi` → `isin`·`lei` → `listing` → `instrument`, 마지막이 별칭입니다(`world-binding-adapter.ts`의 `precedence`). 연결 실패면 `unbound`, 후보가 둘 이상이면 모호함(`ambiguous`)입니다.
2. 관측 선택(`read`): 차원이 맞는 관측만 모아서 `exact` 기간이면 그 기간, `latest`면 지금까지 끝난 기간 중 가장 늦은 기간을 고릅니다. 같은 기간의 값이 여럿이면 값을 정렬해 두고, 서로 다르거나 하나라도 이의가 있으면 `contested`로 봅니다. 기간 형식이 깨졌거나 소수가 아니면 모호함으로 처리해 `unbound`입니다(`end(period)`가 ISO 달력 기간을 배타적 상한으로 바꿔 순서를 정함).
3. 판정(`evaluateCheck`): 단위가 다른 파생 계산, 모호함, 값이 없음 → `unbound`(값이 없지만 저장된 스냅샷이 있으면 그 상태를 `offline`으로 유지). 이의가 있으면 `contested`, 조건이 `stale`이면 관측 시각이 `maxAgeDays`보다 오래됐는지, 그 밖이면 가장 작은 값(`values[0]`)으로 조건을 시험해 맞으면 `triggered`, 아니면 `ok`.
4. World에 새 내용이 확정되면(`onKnowledgeCommit`) `worldCommit` 요청이 활성 Checks를 다시 평가하고, 새로 계산된(`fresh`) 결과가 있으면 `lensAlert`를 알립니다(`desktop-room.ts`의 `refreshChecks`와 `service.ts`의 `onWorldCommit`) [확인].
- `percentage-terms.json`(`points`, `joinedPoints`, `symbols`, `bounds` 낱말 목록)은 기준 커밋에서 `lens-wiki/legacy-quantity.ts`만 가져옵니다 [확인: `git grep`]. 즉 지금의 정확 소수 Checks가 아니라 옛 Lens의 수량 표기를 가져올 때(4-3절) 퍼센트·포인트 표현을 해석하는 데 쓰입니다. 용어집(02 문서)에서 이 파일을 Checks 근거로 둔 것은 정정이 필요합니다.

근거:
- `src/shared/loupist/lens-wiki.ts`
- `src/shared/loupist/decimal-check.ts`
- `src/shared/loupist/percentage-terms.json`
- `src/main/loupist/lens-wiki/checks.ts`
- `src/main/loupist/lens-wiki/legacy-quantity.ts`
- `src/main/loupist/knowledge/world-binding-adapter.ts`
- `src/main/loupist/knowledge/world-binding-snapshot.ts`
- `src/main/loupist/lens-wiki/service.ts`
- `src/main/loupist/desktop-room.ts`

## 4. 비교·내보내기·가져오기

### 4-1. 비교 (`compare.ts`)

- `compare` 동작은 피어(엔티티 최대 50개)와 차원(최대 64개)을 받아 `comparePeers`가 피어별 값을 같은 차원으로 맞춰 보여 줍니다. 입력이 없으면 페이지의 엔티티와 피어, 선택된 Checks의 지표 차원을 씁니다. 사용자(`desktop`)가 `discover`를 켜면 가능한 차원을 32개씩 나눠 돌려줍니다(`start`, `total`) [확인: `handleComparison`].
- 값은 Checks와 같은 `read`와 `compareDecimals`를 씁니다 [확인: 임포트]. 비교 행의 세부 판정 규칙(정렬, 단위 맞춤)은 읽지 않았습니다 [미확인].

### 4-2. 내보내기·가져오기 (`exchange.ts`)

- 묶음 형식: `{ format: "loupist.lens.v1", sha256, payload }`. 크기 한도 8 MiB(`frame_too_large`). `payload`는 페이지, 인용, 체크, (선택) 개정·진화 이력·규칙입니다 [확인].
- 내보내기: 제한된 페이지와(이력 포함이 아니면) 보관된 페이지를 뺍니다. `includeUserNotes`가 없으면 사용자 영역과 진화 요약을 뺍니다. `includeHistory`가 없으면 개정 번호를 1로 낮춥니다. `includeRules`가 있어야 My Rules를 넣습니다. 인용은 남은 본문이 참조하는 것만 남깁니다 [확인].
- 가져오기: 입력을 `envelope`로 해석한 뒤 다시 직렬화한 것이 입력과 같은지 확인합니다(`JSON.stringify(parsed.data) === text.trim()`). 묶음에는 `sha256`이 들어 있고 해시 검증 코드는 읽지 않았습니다 [미확인]. `previewOnly`로 미리보기를 지원합니다. 사용자(`desktop`)와 에이전트의 허용 범위가 다릅니다(`importLens(lib, text, desktop, previewOnly)`) [확인: 시그니처와 앞부분. 병합 세부는 읽지 않음 [미확인]].
- World 내보내기·가져오기(`world.export`, `world.import`, `world.imports`)는 `service.ts`가 `knowledge/world-exchange.ts`로 넘깁니다. `world.imports`(가져온 목록)는 사용자만 부를 수 있고, 가져오기 미리보기(`previewOnly`)도 사용자만 합니다. 미리보기에서 같은 해시가 이미 가져와져 있으면 `{ imported: false }`, 아니면 `{ preview: true }`입니다. 가져오기에 성공하고 사용자가 한 일이면 활성 Checks를 다시 평가합니다(11 문서 7절) [확인].
- 에이전트의 내보내기: CLI 설명이 "private notes, history or My Rules" 없이 쓴다고 알립니다(`lens export`) [확인].

### 4-3. 옛 Lens 가져오기 (`migration.ts` 계열)

- `legacyLens`/`migrateLegacy`가 프로필 폴더의 `loupist/knowledge-v1.sqlite`에서 옛 방식의 Lens 변경 기록을 읽어 새 Markdown 구조의 페이지·인용·체크로 옮깁니다. 옮긴 항목은 `updatedBy: 'legacy'`, 인용 `origin: 'legacy'`, 기간 `legacy`로 표시되고 `meta/legacy.jsonl`에 흔적이 남습니다. 옛 기록이 바뀌었으면 `legacy_history_changed`로 거절합니다 [확인: 코드 일부. 어떤 앱 버전의 데이터를 가리키는지는 읽지 않음 [코드 추론]].
- 사용자 요청(`worldCommit` 제외)일 때만 권한이 확인된 옛 데이터를 읽고(`authorizedLegacy`), 옛 `thesis/migrated-...` 페이지는 사용자 화면에서만 보입니다(`worker.ts`의 `pages` 필터) [확인].

근거:
- `src/main/loupist/lens-wiki/compare.ts`
- `src/main/loupist/lens-wiki/exchange.ts`
- `src/main/loupist/lens-wiki/migration.ts`
- `src/main/loupist/lens-wiki/legacy-history.ts`
- `src/main/loupist/lens-wiki/legacy-quantity.ts`
- `src/main/loupist/lens-wiki/service.ts`
- `src/main/loupist/lens-wiki/worker.ts`
- `src/main/loupist/knowledge/world-exchange.ts`
- `src/cli/specs/lens.ts`

## 5. 에이전트 지시문

Lens의 지시문은 두 층입니다 [확인].

- 세션 시작·변경 지시문: Knowledge가 켜져 있으면 `session-instructions.ts`가 "두 라이브러리를 먼저 확인하라"는 안내(`checkKnowledge`: `loupist lens search`, `loupist lens list`, `loupist world search`, `loupist world graph`)와 My Rules를 싣습니다. My Rules는 사용자의 가장 우선적인 선호이지만 권한·소유권을 바꿀 수 없다고 명시합니다(`researchRules`).
- 사용자 지시와 쓰기의 맞춤(`lens-instruction.ts`): 사용자가 친 `My Rules: ...`, `My Rules on/off`, `Lens method: ...`(한국어 별칭 포함)가 데스크톱이 찍은 평문 메시지일 때만 지문으로 기억하고, 에이전트가 `userInstructed: true`로 같은 내용의 `rules.set`·`rules.toggle`·`method` 페이지 생성·`Principles`(`원칙`) 구역 `append`를 하면 `takeLensInstruction`이 지문을 비교합니다. 한 번 쓰면 폐기되고 다음 턴이나 답장, 종료 때도 지워집니다. 세부는 10 문서 5-3절에 있습니다.
- 지시문이 바뀌는 시점(켜기·끄기)과 방별 접근 정책은 10 문서 5절을 보세요.

근거:
- `src/main/loupist/context/lens-instruction.ts`
- `src/main/loupist/context/session-instructions.ts`
- `src/main/loupist/context/session-context.ts`
- `src/main/loupist/lens-wiki/service.ts`

## 6. 렌더러 구성

화면은 `KnowledgeHub.tsx`(11 문서 8절)가 `LensWikiWorkspace`로 열어 줍니다. `Lens` 접두 컴포넌트 16개는 아래와 같습니다 [확인: 파일 목록. 역할은 이름과 임포트로 판단 [코드 추론]].

| 파일 | 역할(추정) |
| --- | --- |
| `LensWikiWorkspace.tsx` | Lens 작업 공간 전체 틀, 라우팅 |
| `LensDocument.tsx` | 페이지 문서 보기 |
| `LensLibrary.tsx` | 페이지 서재(목록·필터) |
| `LensPageEditor.tsx` | 페이지 편집기(TipTap 기반 Markdown 편집) |
| `LensChecks.tsx` | 페이지의 Checks 보기·편집 |
| `LensCompareMatrix.tsx` | 피어 비교표 |
| `LensPeerFigures.tsx` | 피어 수치 |
| `LensLinkGraph.tsx` | 위키링크 그래프 |
| `LensNavigation.tsx`, `LensSwitcher.tsx`, `LensToolbar.tsx` | 내비게이션·전환·도구 줄 |
| `LensRevision.tsx` | 개정 보기 |
| `LensSources.tsx`, `LensFilePreview.tsx` | 인용·출처, 파일 미리보기 |
| `LensWikiLink.tsx` | 위키링크 렌더링 |
| `LensExchange.tsx` | 내보내기·가져오기 화면 |

- 메인과의 통신: `lens-api.ts`의 `useLensCall(workspace)`가 `window.api.loupist`를 거쳐 `lens` IPC를 부릅니다(요청 형은 공유 `LensRequest`). `pageList`, `loadLibrary`, `loadPage`와 읽기 훅 `useLensRead`, 갱신 알림 `useLensVersion`이 있습니다 [확인: 이름과 시그니처].
- 문서 변환: `lens-markdown.ts`가 TipTap 확장과 `LensCitation` 노드(각주 `[^id]`를 인용 칩으로)를 정의하고, `serializeLensMarkdown`·`canEditLensMarkdown`으로 편집 가능한지 판정합니다. 파일 안에서 `loupist:` 개체 링크 해석(`parseLoupistObjectLink`)도 가져옵니다 [확인: 임포트와 내보낸 이름].

근거:
- `src/renderer/src/components/investment/KnowledgeHub.tsx`
- `src/renderer/src/components/investment/LensWikiWorkspace.tsx`
- `src/renderer/src/components/investment/LensDocument.tsx`
- `src/renderer/src/components/investment/LensLibrary.tsx`
- `src/renderer/src/components/investment/LensPageEditor.tsx`
- `src/renderer/src/components/investment/LensChecks.tsx`
- `src/renderer/src/components/investment/LensCompareMatrix.tsx`
- `src/renderer/src/components/investment/LensPeerFigures.tsx`
- `src/renderer/src/components/investment/LensLinkGraph.tsx`
- `src/renderer/src/components/investment/LensNavigation.tsx`
- `src/renderer/src/components/investment/LensSwitcher.tsx`
- `src/renderer/src/components/investment/LensToolbar.tsx`
- `src/renderer/src/components/investment/LensRevision.tsx`
- `src/renderer/src/components/investment/LensSources.tsx`
- `src/renderer/src/components/investment/LensFilePreview.tsx`
- `src/renderer/src/components/investment/LensWikiLink.tsx`
- `src/renderer/src/components/investment/LensExchange.tsx`
- `src/renderer/src/components/investment/lens-api.ts`
- `src/renderer/src/components/investment/lens-markdown.ts`

## 근거 경로

- `src/cli/loupist/lens.ts`
- `src/cli/specs/lens.ts`
- `src/main/loupist/context/lens-instruction.ts`
- `src/main/loupist/context/session-context.ts`
- `src/main/loupist/context/session-instructions.ts`
- `src/main/loupist/desktop-room.ts`
- `src/main/loupist/knowledge/world-binding-adapter.ts`
- `src/main/loupist/knowledge/world-binding-snapshot.ts`
- `src/main/loupist/knowledge/world-exchange.ts`
- `src/main/loupist/lens-wiki/authoring.ts`
- `src/main/loupist/lens-wiki/checks.ts`
- `src/main/loupist/lens-wiki/compare.ts`
- `src/main/loupist/lens-wiki/exchange.ts`
- `src/main/loupist/lens-wiki/files.ts`
- `src/main/loupist/lens-wiki/guards.ts`
- `src/main/loupist/lens-wiki/index.ts`
- `src/main/loupist/lens-wiki/legacy-history.ts`
- `src/main/loupist/lens-wiki/legacy-quantity.ts`
- `src/main/loupist/lens-wiki/markdown.ts`
- `src/main/loupist/lens-wiki/migration.ts`
- `src/main/loupist/lens-wiki/page-input.ts`
- `src/main/loupist/lens-wiki/service.ts`
- `src/main/loupist/lens-wiki/store.ts`
- `src/main/loupist/lens-wiki/worker.ts`
- `src/main/loupist/storage/loupist-worker-entry.ts`
- `src/renderer/src/components/investment/KnowledgeHub.tsx`
- `src/renderer/src/components/investment/LensChecks.tsx`
- `src/renderer/src/components/investment/LensCompareMatrix.tsx`
- `src/renderer/src/components/investment/LensDocument.tsx`
- `src/renderer/src/components/investment/LensExchange.tsx`
- `src/renderer/src/components/investment/LensFilePreview.tsx`
- `src/renderer/src/components/investment/LensLibrary.tsx`
- `src/renderer/src/components/investment/LensLinkGraph.tsx`
- `src/renderer/src/components/investment/LensNavigation.tsx`
- `src/renderer/src/components/investment/LensPageEditor.tsx`
- `src/renderer/src/components/investment/LensPeerFigures.tsx`
- `src/renderer/src/components/investment/LensRevision.tsx`
- `src/renderer/src/components/investment/LensSources.tsx`
- `src/renderer/src/components/investment/LensSwitcher.tsx`
- `src/renderer/src/components/investment/LensToolbar.tsx`
- `src/renderer/src/components/investment/LensWikiLink.tsx`
- `src/renderer/src/components/investment/LensWikiWorkspace.tsx`
- `src/renderer/src/components/investment/lens-api.ts`
- `src/renderer/src/components/investment/lens-markdown.ts`
- `src/shared/loupist/decimal-check.ts`
- `src/shared/loupist/lens-id.ts`
- `src/shared/loupist/lens-page.ts`
- `src/shared/loupist/lens-request.ts`
- `src/shared/loupist/lens-sections.ts`
- `src/shared/loupist/lens-wiki.ts`
- `src/shared/loupist/lens.ts`
- `src/shared/loupist/percentage-terms.json`
