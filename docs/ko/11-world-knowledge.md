# 11. World와 Knowledge 저장소

> 설명 기준 커밋: `77208aa3fa` (2026-12-17 커밋) · 작성일: 2026-12-18
> 이 문서는 개발자용 구조 설명입니다. 경로는 저장소 루트 기준이며 줄 번호는 쓰지 않습니다.
> 표기: [확인] 코드를 직접 읽어 확인 · [코드 추론] 이름·구조·임포트로 판단 · [미확인] 확인 못 함

World(사실·공급망 그래프)와 Knowledge 저장소가 어떤 조각으로 이루어져 있고 어디서 어떻게 도는지 설명합니다. Lens(위키)는 [12-lens.md](./12-lens.md)에서, 에이전트가 이 저장소에 닿는 길과 접근 정책은 [10-agent-bridge.md](./10-agent-bridge.md)에서 다룹니다.

`crates/loupist-knowledge/README.md`는 영문으로 매우 상세한 설계 문서라서 이 문서에서 번역하지 않고 요약하고 링크만 겁니다. 스키마 버전 정책, 저널 복구, 검토·공개 절차, FIGI 검토를 정확히 알아야 할 때는 그 파일을 직접 읽으세요.

## 1. 구성 요소

| 조각 | 위치 | 하는 일 |
| --- | --- | --- |
| Rust 크레이트 | `crates/loupist-knowledge/` | SQLite 파일 하나를 호스트의 비공개 프로필 안에서 여는 저장소 라이브러리. 네트워크·CLI·렌더러·스케줄링 코드는 없음(README 첫 문단) |
| 호스트 경계 크레이트 | `crates/loupist-knowledge/boundary/` | 설정(setup) 호출을 JSON 요청으로 받아 저장소에 넘기는 얇은 라이브러리(4절) |
| Node 애드온 | `native/loupist-knowledge-node/` | 위 크레이트를 `knowledge.node`로 묶는 Rust 정적 라이브러리 + `addon.c` + `binding.gyp`(5절) |
| 메인 프로세스 래퍼 | `src/main/loupist/`의 `knowledge-` 접두 파일들과 `receipt-client` 접두 파일들, `src/main/loupist/loupist-receipts-worker-entry.ts` | 애드온 검증·로드, 프로필 저장소 준비, 워커 스레드 통신 |
| World 처리 | `src/main/loupist/world/`, `src/main/loupist/knowledge/`, `src/main/loupist/graph/`, `src/main/loupist/processing/` | 제안·승인·공개, 가져오기·내보내기, 그래프 조회, 모델에 추출 맡기기(6~7절) |
| 공유 타입 | `src/shared/world-editor.ts`, `src/shared/world-processing.ts`, `src/shared/loupist/world-query.ts`, `src/shared/loupist/world-disclosure.ts` | 메인·렌더러가 같이 쓰는 모양 |
| 렌더러 | `src/renderer/src/components/investment/world-canvas/`, `world-processor/`, `WorldSetup.tsx`, `KnowledgeHub.tsx` | 캔버스, 인스펙터, 처리 설정(8절) |

- 모양: 렌더러·CLI → `host.ts`의 방(`createWorkspaceRoom`) → `knowledge/builtin.ts` → 워커 스레드 `loupist-receipts` 안의 `knowledge.node` → `knowledge-v1.sqlite`(01 문서 7절의 그림) [확인].
- 파일 이름 `src/main/loupist/knowledge/`는 Knowledge 전체가 아니라 World 쪽 입력·내보내기·요약 도우미 폴더입니다. 안에 `builtin.ts`(요청 처리), `builtin-processing.ts`(처리 상태·대기 초안), `ingest.ts`(구조화 입력 대기열), `price-import.ts`(가격 표 가져오기), `world-exchange.ts`(내보내기·가져오기 묶음), `disclosure.ts`(공개 범위), `world-summary.ts`, `world-binding-adapter.ts`·`world-binding-snapshot.ts`(자산 식별자 연결)가 있습니다 [확인: 파일 목록과 각 파일의 정의 이름].

근거:
- `crates/loupist-knowledge/`
- `crates/loupist-knowledge/README.md`
- `crates/loupist-knowledge/boundary/`
- `native/loupist-knowledge-node/`
- `src/main/loupist/knowledge/`
- `src/main/loupist/knowledge/builtin.ts`
- `src/main/loupist/knowledge/builtin-processing.ts`
- `src/main/loupist/knowledge/ingest.ts`
- `src/main/loupist/knowledge/price-import.ts`
- `src/main/loupist/knowledge/world-exchange.ts`
- `src/main/loupist/knowledge/disclosure.ts`
- `src/main/loupist/knowledge/world-summary.ts`
- `src/main/loupist/knowledge/world-binding-adapter.ts`
- `src/main/loupist/knowledge/world-binding-snapshot.ts`
- `src/main/loupist/world/`
- `src/main/loupist/graph/`
- `src/main/loupist/processing/`
- `src/main/loupist/receipt-client.ts`
- `src/main/loupist/loupist-receipts-worker-entry.ts`
- `src/shared/world-editor.ts`
- `src/shared/world-processing.ts`
- `src/shared/loupist/world-query.ts`
- `src/shared/loupist/world-disclosure.ts`
- `src/renderer/src/components/investment/world-canvas/`
- `src/renderer/src/components/investment/world-processor/`

## 2. Rust 크레이트 구조

`crates/loupist-knowledge/src/lib.rs`는 `#![forbid(unsafe_code)]`이고 "호스트가 인증된 문맥·권한·비공개 DB 경로·검증된 원본 연결·사용자 결정을 요청 JSON 밖에서 건넨다"는 전제를 머리에 적어 둡니다. 의존성은 `rusqlite` 0.41(bundled SQLite), `serde`, `serde_json`, `csv-core`, `unicode-normalization`, `caseless`, `chrono`, `sha2`, `thiserror`, `zhhz` 0.8.2입니다 [확인: `Cargo.toml`. `zhhz`의 용도는 읽지 않음 [미확인]].

아래 표의 모듈 경로는 모두 `crates/loupist-knowledge/src/` 기준입니다.

| 모듈 | 책임 | 확인 수준 |
| --- | --- | --- |
| `lib.rs` | 모듈 선언, `Error`(`Denied`, `Unsupported`, `Invalid`, `Missing`, `DraftConflict`, `HeadConflict`, `RequestConflict`, `ReviewConflict`, `Unconfirmed`, `Unavailable`, `Divergent`, `Storage`), 지문(`fingerprint`) 도우미. SQLite 오류는 `Storage`로만 알림("Never forward SQLite diagnostics") | [확인] |
| `store.rs` | `Store`: 파일 열기·검증·마이그레이션과 단일 연결 | [확인: 이름과 README. 본문은 일부만] |
| `scope.rs` | `Actor`, `Context`, `Owner`, `Scope`: 호스트가 인증한 문맥. "도구에서 받은 필드를 쓰지 않는다" | [확인] |
| `records.rs` | `Original`, `VerifiedOriginal`: 호스트가 "원본, 완전한 기록, 허용된 사용"을 보증한 뒤에만 쓰는 형 | [확인] |
| `evidence.rs`, `evidence/author.rs` | `ObjectRef`, `Pin`, `Selection`(원문 구절 고정)과 저작(author) 쪽 증거 | [확인: 공개된 이름] |
| `config.rs` | 설정 문서(`Settings`, `Document`, `Proposal`, `DraftPut`, `Apply` 등)와 개정(revision) | [코드 추론: 경계 크레이트가 가져오는 이름] |
| `ingest.rs`, `ingest/parse.rs`, `ingest/resolve.rs`, `ingest/metrics.rs` | 구조화 입력(CSV·JSON) 준비. "Pure preparation for a World import. No model or connector access." | [확인: 머리 주석과 파일 이름] |
| `journal.rs` | 변경 저널. `Operation`(`Manifest`, `Transition`, `Query`, `Structured`, `Page`, `Import`, `Commit` 등)을 강한 형으로 받음 | [확인: 열거형 앞부분] |
| `belief.rs` | 후보 값에서 적격한 머리(head)를 골라 같은 값을 합치는 정규 키 계산. `Trust`, `TaintClass`(출처 오염 분류) | [확인: 머리 주석과 타입 이름] |
| `world.rs` | 호스트가 명시적으로 만든 World 공개(`Publication`: 노드·관계·인용). "No discovery, persistence or background work." | [확인] |
| `world/retrieval/` (`mod.rs`, `graph.rs`, `search.rs`, `canvas.rs`) | 권한이 확인된 저널 시점마다 만드는 비공개 메모리 색인. 디스크에 저장하지 않음. 모드 `Search`, `Neighborhood`, `Ppr`, 그리고 경로·비교 | [확인: 모듈 머리 주석. `Ppr`가 개인화 PageRank인지는 이름으로만 판단 [코드 추론]] |
| `assets.rs`, `local_assets.rs`, `figi.rs`, `identity_review.rs`, `observations.rs` | 자산 정체성(발행사·증권·상장), 로컬(비공개) 자산, OpenFIGI 검토, 병합·분리 검토, 관측값(숫자 문자열, 유효 기간) | [확인: README와 공개 이름] |
| `crates/loupist-knowledge/data/` | 참조 데이터 `financial_metrics.v1.json`, `global_issuers.v1.json`(+`.sha256`), `number_scales_units.v1.json`, `world_literals.v1.json`. TS 쪽 `src/main/loupist/world/relationship.ts`도 같은 파일을 가져다 씀 | [확인] |
| `crates/loupist-knowledge/tests/` 아래 `store/`, `world/` | 통합 테스트(저장소, World, 성능 `performance.rs`) | [확인: 파일 이름] |

- 설계 원칙: 이 크레이트는 판단하지 않고 호스트가 준 문맥과 사용자 결정을 검증하며 저장합니다. 권한·승인·요청 ID 재시도 규칙은 README의 "Host boundary", "Review and publication" 절이 기준입니다 [확인].
- 요약: 같은 요청 ID를 같은 입력으로 다시 보내면 원래 결과를 돌려주고(재시작 뒤에도), 입력이 바뀌면 충돌입니다. 쓰기는 현재의 고정 증거(pin)를 요구하고, 읽기는 현재 권한과 같은 불변 바이트의 획득을 요구합니다(README "Private assets and OpenFIGI reviews") [확인: README 문장을 읽음].

근거:
- `crates/loupist-knowledge/Cargo.toml`
- `crates/loupist-knowledge/README.md`
- `crates/loupist-knowledge/src/lib.rs`
- `crates/loupist-knowledge/src/store.rs`
- `crates/loupist-knowledge/src/scope.rs`
- `crates/loupist-knowledge/src/records.rs`
- `crates/loupist-knowledge/src/evidence.rs`
- `crates/loupist-knowledge/src/evidence/author.rs`
- `crates/loupist-knowledge/src/config.rs`
- `crates/loupist-knowledge/src/ingest.rs`
- `crates/loupist-knowledge/src/ingest/parse.rs`
- `crates/loupist-knowledge/src/ingest/resolve.rs`
- `crates/loupist-knowledge/src/ingest/metrics.rs`
- `crates/loupist-knowledge/src/journal.rs`
- `crates/loupist-knowledge/src/belief.rs`
- `crates/loupist-knowledge/src/world.rs`
- `crates/loupist-knowledge/src/world/retrieval/mod.rs`
- `crates/loupist-knowledge/src/world/retrieval/graph.rs`
- `crates/loupist-knowledge/src/world/retrieval/search.rs`
- `crates/loupist-knowledge/src/world/retrieval/canvas.rs`
- `crates/loupist-knowledge/src/assets.rs`
- `crates/loupist-knowledge/src/local_assets.rs`
- `crates/loupist-knowledge/src/figi.rs`
- `crates/loupist-knowledge/src/identity_review.rs`
- `crates/loupist-knowledge/src/observations.rs`
- `crates/loupist-knowledge/data/financial_metrics.v1.json`
- `crates/loupist-knowledge/data/global_issuers.v1.json`
- `crates/loupist-knowledge/data/number_scales_units.v1.json`
- `crates/loupist-knowledge/data/world_literals.v1.json`
- `crates/loupist-knowledge/tests/store/main.rs`
- `crates/loupist-knowledge/tests/world/main.rs`
- `crates/loupist-knowledge/tests/world/performance.rs`
- `src/main/loupist/world/relationship.ts`

## 3. 스키마와 마이그레이션

- 저장소 파일은 프로필 폴더 안 `loupist` 하위의 `knowledge-v1.sqlite`입니다(`provisionKnowledgeScope`가 `join(folder, 'knowledge-v1.sqlite')`로 만듦) [확인]. 프로필 폴더 위치는 P3의 20 문서에서 다룹니다.
- SQLite 응용 프로그램 ID(`0x41494531`)와 v1 지문 도메인(`aie.knowledge.v1`)은 제품 이름을 바꾼 뒤에도 그대로입니다. 이름 바꾸기 전 식별자를 호환성 때문에 유지한 것입니다(README) [확인: README 문장].
- 마이그레이션은 `crates/loupist-knowledge/migrations/`의 다섯 파일이고, 각 파일이 만드는 객체는 아래와 같습니다 [확인: `CREATE` 문을 읽음].

| 파일 | 만드는 것 |
| --- | --- |
| `0001.sql` | `scope_access`, `binding`, `route_access`, `passage`, `acquisition`, `draft`, `confirmation`, `config`, `receipt` (권한, 원본 연결, 구절, 초안, 사용자 확인, 설정 개정, 영수증) |
| `0002.sql` | `asset_identity`, `asset_source`, `identity_review`, `observation` |
| `0003.sql` | `asset_record`와 색인(`local_asset_id`, `figi_revision`, `asset_lookup`, `asset_records_by_id`) |
| `0004.sql` | 두 줄. README에 따르면 스키마 3에 널 허용 열 `config.annotation TEXT`만 더하는 호환 사례 |
| `0005.sql` | `world_head`, `journal_import`, `world_revision`, `world_node`, `world_edge`, `world_pin`, `lens_parent`, `world_receipt`, `world_event` (World 저널의 개정·노드·관계·고정 증거·영수증·변경 이벤트와 Lens 부모 연결) |

- 열 때의 규칙(README): 빈(표식 없는) 파일이거나 검증된 버전 1~4만 열면서 초기화·마이그레이션하고, 같은 즉시 트랜잭션이 버전 5까지 각 단계를 검증한 뒤 커밋합니다. 알 수 없는 버전·레이아웃이면 `Error::Unsupported`를 돌려주고 DB를 건드리지 않습니다. 버전을 내리거나 파일을 교체하거나 초기화하지 않습니다. 설정 개정을 이전으로 되돌려도 SQLite 버전은 내려가지 않습니다 [확인: README 문장].
- 레이아웃 검증은 `main.sqlite_schema`의 `type, name, tbl_name, sql` 행을 정렬해 SHA-256 지문을 만들고 검사된 매니페스트(`schema-manifest.json`)와 견줍니다. `node crates/loupist-knowledge/schema-manifest.mjs`로 비교하고 `--write`로 다시 만듭니다(마이그레이션을 검토한 뒤) [확인: README 문장. 이 문서 작성 중에는 실행하지 않음].
- TS 쪽 준비 코드(`src/main/loupist/knowledge-provision.ts`): `readLayout`, `requireLayout`으로 버전을 읽고, 버전 5가 아니면 `<경로>.v<버전>.<UUID>.bak` 백업(`backupBeforeMigration`, SQLite `backup`)을 만든 뒤 엽니다. 새 파일은 임시 이름으로 만들어 버전 5를 확인하고 링크로 제자리에 놓습니다(`prepareStore`) [확인: 함수 이름과 핵심 분기].
- 저널 복구(README): 데스크톱 설정이 마이그레이션 전에 v5 이전 DB를 백업하고, World와 Lens는 처음 쓸 때 각각 마이그레이션합니다. 옛 저널(`changes.sqlite`)은 가져오기 트랜잭션이 `journal_import`에 원본 바이트·SHA-256·가져온 순번을 한 번에 기록합니다. 갈라진 옛 원본이 있으면 접근을 막습니다 [확인: README 문장]. TS 쪽 옛 저널 처리 코드는 `src/main/loupist/world/storage.ts`(`legacy`, `withLegacySnapshot`, 응용 프로그램 ID `0x574c4431`)입니다 [코드 추론: 이름].
- 전체 프로필 백업 시 모든 쓰기 주체를 멈추고 SQLite 보조 파일·처리 설정·영수증을 함께 백업하라는 지침이 README에 있습니다. 상세는 README를 보세요.

근거:
- `crates/loupist-knowledge/migrations/0001.sql`
- `crates/loupist-knowledge/migrations/0002.sql`
- `crates/loupist-knowledge/migrations/0003.sql`
- `crates/loupist-knowledge/migrations/0004.sql`
- `crates/loupist-knowledge/migrations/0005.sql`
- `crates/loupist-knowledge/schema-manifest.json`
- `crates/loupist-knowledge/schema-manifest.mjs`
- `crates/loupist-knowledge/README.md`
- `src/main/loupist/knowledge-provision.ts`
- `src/main/loupist/world/storage.ts`

## 4. 호스트 경계

`crates/loupist-knowledge/boundary/`(패키지 `loupist-knowledge-boundary`)는 저장소에 의존하는 별도 라이브러리입니다. 리스너·하위 프로세스·경로 선택·등록 코드가 없고 호스트 소유의 저장소와 신뢰된 `Host` 구현을 `Boundary::new`에 받습니다 [확인: README 머리와 `lib.rs`].

- 호스트가 맡는 일(boundary README): 요청마다 호스트·프로젝트(또는 독립 봇)·워크스페이스·뷰어·세션·호출자·행위자를 `Host::authorize`에서 새로 확인하고, 오래된 멤버십이나 권한 없는 동작을 거절합니다. 설정 초안의 저장 대상 원본은 `Host::resolve`가 단계 시점에 검증합니다. 사용자의 확인(`Access::Confirm`)은 도구 호출 밖에서 사용자의 실제 결정이 있을 때만 받고, 요청 ID나 해시, 행위자만으로 승인을 추정하지 않습니다.
- 호출은 최대 4096바이트의 엄격한 JSON(`version: 1`, `action`)이고 동작은 `inspect`, `stage`, `draft`, `preview`, `apply`, `receipt` 여섯 가지입니다(`Request` 열거형, `deny_unknown_fields`) [확인].
- 저장소 쪽 규칙: 적용(`apply`)은 검토된 상태나 머리가 바뀌었으면 해당 승인을 폐기하고 오래됨(stale)·충돌을 돌려줍니다. 초안은 남기고 개정이나 영수증을 쓰지 않습니다. 불확실한 적용은 똑같은 요청으로 다시 보냅니다. 영수증만으로 활성화하지 않습니다 [확인: README 문장].
- TS 쪽 대응: `src/main/loupist/knowledge-boundary.ts`는 같은 모양의 Zod 스키마(`setupDraft`, `identity`, 설정 문서와 인용)와 `KnowledgeFailure` 오류를 정의합니다. `identity`에는 `principal`(`hostId`, `projectId`, `workspaceId`, `viewerId`, `callerKey`), `ownerKind`(`project` 또는 `standaloneBot`), `sessionId`, `epoch`, `actor`(`agent` 또는 `user`)가 들어 있습니다 [확인: 파일 앞부분].

근거:
- `crates/loupist-knowledge/boundary/README.md`
- `crates/loupist-knowledge/boundary/src/lib.rs`
- `crates/loupist-knowledge/boundary/src/response.rs`
- `crates/loupist-knowledge/boundary/Cargo.toml`
- `src/main/loupist/knowledge-boundary.ts`

## 5. 애드온 로드

### 5-1. 등록 조건 (`registerDesktopKnowledge`)

`src/main/loupist/desktop-knowledge.ts`는 다음 중 하나라도 해당하면 조용히 아무것도 등록하지 않습니다 [확인].

- 이미 등록됨, 종료 신호가 켜져 있음, serve 모드(`state.isServeMode`)
- 플랫폼이 `darwin`, `win32`가 아님(Linux에서는 Knowledge가 없음)
- 패키지가 아닌 개발 실행인데 환경 변수 `LOUPIST_DEV_KNOWLEDGE_SHA256`이 없음

등록에 성공하면 프로필 저장소(`registerProfileKnowledge`)를 열고 그래프 읽기 어댑터(`installDesktopGraph`)를 겁니다. 그래프 어댑터가 없어도 비공개 설정 경로는 계속 쓸 수 있도록 그 오류는 삼킵니다. 등록 실패(애드온 없음·비호환)는 일반 실행 영수증의 사용을 막지 않습니다(코드 주석) [확인].

### 5-2. 파일 위치와 해시 (`desktopKnowledgeResources`)

| 실행 방식 | 애드온 경로 | SHA-256의 출처 |
| --- | --- | --- |
| 패키지 | `<resources>/loupist/knowledge.node` | `app.asar` 안 `package.json`의 `loupistKnowledgeSha256` |
| 개발, macOS | `<앱 경로>/.cache/mac-local/native/knowledge.node` | 환경 변수 `LOUPIST_DEV_KNOWLEDGE_SHA256` |
| 개발, Windows | `<앱 경로>/.cache/knowledge/win32-<아키텍처>/knowledge.node` | 환경 변수 `LOUPIST_DEV_KNOWLEDGE_SHA256` |

- 먼저 활성 프로필이 로컬 프로필이고(클라우드 아님) 프로필 폴더가 정확히 `<사용자 데이터>/profiles/<프로필 ID>`이며 실제 경로와 같아야 합니다. 그렇지 않으면 `denied` [확인].
- 애드온 파일은 일반 파일이고 하드 링크 수가 1이며(`nlink === 1`), Windows가 아니면 그룹·기타 쓰기 권한이 없어야 하고, 실제 경로(`realpath`)가 같아야 합니다. 패키지 실행이면 앱 경로가 `app.asar`여야 합니다. 아니면 `unavailable` [확인].
- 해시는 64자리 소문자 16진수여야 합니다. `docs/development.md`는 macOS 경로만 설명하고 Windows 경로는 적지 않았는데, 위 코드가 Windows 개발 경로를 정의합니다 [확인].

### 5-3. 검증 후 로드 (`loadKnowledgeAddon`)

`src/main/loupist/knowledge-addon.ts`가 파일 내용을 읽어 SHA-256을 계산해 넘겨받은 지문과 비교하고, 읽는 동안 파일이 바뀌지 않았는지(`lstat`의 장치·i-node·ctime), 하드 링크·심볼릭 링크가 아닌지, `require.resolve` 결과가 같은지 확인한 뒤에 `require`합니다. Windows에서는 로드 동안 파일을 고정(`pinKnowledgeFile`)합니다. 같은 프로세스에서 이미 다른 경로·해시로 로드된 애드온이 있으면 거절하고, 업그레이드는 새 워커가 필요합니다("Upgrades require a fresh worker") [확인]. 실패는 모두 `missing-binary`로 보입니다.

- 이 로드는 워커 스레드 `loupist-receipts`에서만 됩니다. `openKnowledgeNative`는 메인 스레드에서 부르면 `unavailable`을 돌려줍니다 [확인].
- 호출 통로: 애드온은 `knowledgeV1`, `knowledgeBinaryV1` 함수를 내보내야 합니다(빌드 스크립트가 이 두 함수를 확인). `binaryEnvelope`는 최대 16 MiB 페이로드를 `LOU1` 머리(길이, SHA-256)와 64 KiB 프레임으로 나눠 보냅니다. `knowledge-native.ts`는 응답을 `{"Ok": ...}`/`{"Err": ...}` 한 키 객체로만 받고, 오류 값은 `invalid`, `unsupported`, `missing`, `denied`, `stale`, `conflict`, `unconfirmed`만 인정합니다 [확인].

### 5-4. 빌드 (`buildKnowledge`)

`config/scripts/native-build/build-knowledge.cjs`의 `buildKnowledge(platform, arch, sign)`은 대상 플랫폼과 같은 `darwin`·`win32`·같은 아키텍처에서만 돕니다. 출력은 `.cache/knowledge/<플랫폼>-<아키텍처>/knowledge.node`입니다 [확인].

- 공통: `native/loupist-knowledge-node/`에서 `cargo build --locked --release`로 정적 라이브러리를 만듭니다.
- macOS: `clang -bundle`로 `addon.c`와 정적 라이브러리를 묶고(배포 대상 13.4), 서명 콜백으로 서명한 뒤 `chmod 755`합니다. asar가 서명된 바이트를 고정하므로 바깥 서명 도구가 건드리지 않아야 한다는 주석이 있습니다.
- Windows: `addon.c`와 `binding.gyp`를 출력 폴더에 복사하고 `node-gyp rebuild`로 만든 뒤 복사합니다. `binding.gyp`는 `release/loupist_knowledge_node.lib`와 시스템 라이브러리들을 링크하고 C11/C++20 표준을 지정합니다.
- 마지막에 `knowledgeV1`, `knowledgeBinaryV1`이 함수인지 확인하고 SHA-256을 돌려줍니다. 이 값이 `LOUPIST_DEV_KNOWLEDGE_SHA256`로 쓰입니다.
- 이 문서 작성 중에는 빌드하지 않았습니다. 이 컴퓨터에서 Windows 개발 빌드가 실제로 되는지는 [미확인]입니다(P3의 21 문서에서 다룸).

근거:
- `src/main/loupist/desktop-knowledge.ts`
- `src/main/loupist/desktop-knowledge-resources.ts`
- `src/main/loupist/desktop-knowledge-graph.ts`
- `src/main/loupist/knowledge-addon.ts`
- `src/main/loupist/knowledge-native.ts`
- `src/main/loupist/knowledge-files.ts`
- `src/main/loupist/knowledge-provision.ts`
- `src/main/loupist/knowledge-worker.ts`
- `src/main/loupist/receipt-client.ts`
- `config/scripts/native-build/build-knowledge.cjs`
- `native/loupist-knowledge-node/addon.c`
- `native/loupist-knowledge-node/binding.gyp`
- `native/loupist-knowledge-node/Cargo.toml`
- `docs/development.md`

## 6. 처리 → 제안 → 공개

World에 사실을 더하는 길은 세 가지입니다. 에이전트의 `propose`·`extract`·`configure`·`withdraw`는 사용자가 앱 안에서 승인하기 전에는 확정되지 않습니다 [확인: `knowledge/builtin.ts`]. `knowledge ingest`의 확정 조건(별도 사용자 승인이 있는지)은 읽지 않았습니다 [미확인].

| 길 | 시작 | 승인 |
| --- | --- | --- |
| 에이전트가 직접 제안 | `loupist world propose`(관계 하나) | 대기 초안으로 쌓이고 사용자가 앱에서 수락·거절 |
| 모델에게 추출 맡기기 | `loupist world extract`(구절 하나를 처리 모델에 보냄) | 사용자에게 "이 구절을 이 모델에 보낼까요?" 확인 후 실행, 결과도 초안으로 쌓임 |
| 구조화 입력 | `loupist knowledge ingest`(CSV·JSON 표) | 대기열(`knowledge/ingest.ts`)이 미리보기를 만들고 확정함. 승인 절차는 [미확인] |

### 6-1. 대기 초안과 승인 (`knowledge/builtin.ts`)

- `propose`, `withdraw`, `extract`, `configure` 요청은 바로 쓰이지 않고 `approval_required`와 `proposalId`를 돌려주며 초안으로 저장됩니다. 초안은 워크스페이스 범위의 `research` 영역에 JSON으로 저장되고, 최대 16개이며(`too_many_pending`), 15분 뒤 만료됩니다(`expires: Date.now() + 900000`) [확인].
- 같은 `requestId`의 같은 요청을 다시 보내면 기존 초안을 돌려주고, 내용이 다르면 `conflict`입니다. 초안은 만든 시점의 World 머리(`reviewHead`)를 기억하고, 적용할 때 머리가 바뀌었으면 `stale`입니다 [확인].
- 수락·거절은 렌더러에서만 합니다. `desktop-room.ts`의 `manage`가 `accept`/`reject` 전에 `focused()`(포커스된 메인 창)를 요구하고 그 초안의 `apply`/`discard`를 실행합니다. 창 없이 `apply`를 부르면 `approval_required`를 돌려줍니다 [확인].
- 초안 목록은 `knowledge/builtin-processing.ts`의 `pendingDrafts`가 읽습니다. 처리 모델 선택이 막힌 추출은 별도로 걸러 보여 줍니다(`blockedExtractions`) [코드 추론: 이름].
- 읽기 동사(`list`, `show`, `history`)는 `disclose`를 거칩니다. 데스크톱(사용자)에게는 행을 그대로 주고, 에이전트에게는 개정 ID·시각·현재 여부만 주며 내용은 오염 분류가 `clean`·`third_party_text`일 때만 `<<<UNTRUSTED_WORLD_DATA>>>` 울타리로 감싸 보냅니다(`restricted`, `fence`) [확인: `knowledge/disclosure.ts`, `src/shared/loupist/world-disclosure.ts`].

### 6-2. 모델 추출 (`processing/`, U1)

`world extract`와 렌더러의 "추출" 버튼은 `processing/processor.ts`의 `createWorldProcessor`를 부릅니다 [확인].

1. 입력: 원문(`source`), 선택 구간(`start`, `end`), 요청 ID, 처리 설정 개정(`revision`). 원문은 잘 만들어진 UTF-16 문자열이고 `WORLD_SOURCE_BYTES`(1024바이트) 이하여야 하며 선택 구간은 비어 있으면 안 됩니다(`invalid`). 같은 소유자(프로필·행위자 단위의 `owner`)에서는 동시에 한 건만 돕니다(`conflict`).
2. 설정 확인: 저장된 선호(`preference`)가 있고, 설정 세대(`configuration`)·스탬프(`stamp`)가 현재와 같고, 그 경로(route)가 지금 후보(`choices`)에 있어야 합니다. 아니면 `unavailable`/`stale`입니다.
3. 예약: 실행 전에 `reserve`로 요청 ID, 실행 ID(`runId`), 입력 요약(`processingDigest`)을 기록해 둡니다. 응답이 사라져도 다시 맞출 수 있게 하려는 것으로 읽힙니다 [코드 추론].
4. 보내기 전 확인: 사용자 확인 대화상자는 `knowledge/builtin.ts`가 `run`을 부르기 전에 `world/consent.ts`의 `confirmExtraction`으로 띄웁니다(소유자·프로필·워크스페이스, 에이전트·모델·추론 강도·제공자, 보낼 구절과 UTF-8 바이트 구간, "Only this passage will be sent. The extracted relationship will be saved in World. Charges may apply."). 포커스된 메인 창이 필요하고 "Send once"를 눌러야 진행합니다. 그리고 `beforeSend`가 모델에 보내기 직전에 World 머리가 그대로인지(`inspectWorld`)와 처리 설정·선택이 그대로인지(`current()`)를 다시 확인하며, 달라졌으면 `stale`로 끝납니다. 각 실행기(`executeClaude` 등)는 `beforeSend` 뒤에 프로세스를 띄웁니다 [확인].
5. 실행 시간 제한 90초(`AbortSignal.timeout(90000)`). 취소하거나 설정이 바뀌면(`changing`) 중단합니다.
6. 결과 검증: 모델의 응답은 `processing/contract.ts`의 `proposal(runId, text)`로 해석해 관계 후보(`from`, `relation`, `to`)를 얻습니다(세부 규칙은 읽지 않음 [미확인]). 호출자가 넘긴 `deliver`가 한 번 더 검사하는데, `builtin.ts`가 넘기는 `parseProposal`(`world/proposal.ts`)은 응답 2048바이트 이하, 정규 JSON 문자열과 같음, 라벨 `from`·`relation`·`to` 각 96바이트 이하(`WORLD_LABEL_BYTES`)를 요구합니다. 또 `mentionsEndpoints`로 선택한 구절 안에 두 끝점 이름이 실제로 나오는지 확인하고, 아니면 상태 `no_evidence`로 끝냅니다(`world/relationship.ts`: NFKC 정규화·소문자화와 단어 경계 검사, 끝점 이름이 지표 이름이나 숫자 단위가 아닌지의 검사) [확인].
7. 완료: 상태 `completed`와 `proposal` 해시를 저장하고 초안(`draft`)을 호출자에게 넘깁니다. 실패 시 상태는 `cancelled`, `unknown`(보낸 뒤 응답을 못 받음), `failed`입니다.
8. 초안이 승인되어 공개될 때 `checkCompletion`/`verifyProposal`이 완료 상태·요청 ID·실행 ID·개정·경로가 같은지 다시 맞춰 보는 것으로 읽힙니다(`world/proposal.ts`) [확인: 함수 앞부분. 호출 위치는 읽지 않음 [미확인]].

#### 에이전트를 부르는 방식

처리용 에이전트는 12종(`claude`, `codex`, `antigravity`, `grok`, `cursor`, `pi`, `opencode`, `opencode2`, `kimi`, `dsh`, `jcode`, `omp`)이고 목록은 `processing/orca-agent.ts`의 `WORLD_PROCESSING_AGENTS`입니다 [확인]. 후보 구성과 실행은 `processing/desktop.ts`의 `processingCapabilities`가 에이전트마다 `resolveAgent`를 불러 합칩니다.

| 실행 방식 | 해당 에이전트 | 실행 함수 | 격리 |
| --- | --- | --- | --- |
| Claude SDK | `claude` | `processing/claude.ts`의 `executeClaude`: Claude Agent SDK의 `query`를 임시 폴더(`HOME`·`CLAUDE_CONFIG_DIR`도 그 폴더)에서 설정 소스·MCP·플러그인을 비우고 읽기 전용 옵션(`claudeReadOnlyOptions('reply-only')`)으로 호출. `beforeSend` 뒤에 프로세스를 띄움 | `tool-free` |
| Grok CLI | `grok` | `processing/orca-agent.ts`의 `executeGrokExtraction`: 임시 폴더(`loupist-world-grok-`)에서 `runGrokTextTask`를 부르고(작업 이름 `world-extraction`, 시간 제한 `SOURCE_CONTROL_GENERATION_TIMEOUT_MS`) 응답의 JSON 코드 울타리를 벗김 | `read-only-sandbox` |
| Pi RPC | `pi` | `processing/pi.ts`의 `executePi`: `buildPiRpcLaunch`로 만든 실행 정보에 `--no-session`을 붙이고 `JsonlRpcAgentConnection`(JSONL RPC)으로 `piTurn`(`pi-turn.ts`)을 진행 | `tool-free` |
| Orca CLI(텍스트 생성 경로) | 그 밖의 에이전트 | `executeOrcaCliExtraction`: 임시 폴더(`loupist-world-`)에서 소스 컨트롤용 텍스트 생성 경로(`runGenerationRequest`, 작업 이름 `world-extraction`, `spawnSourceControlAgent`)로 에이전트를 한 번 실행하고 취소 시 해당 실행 줄(`cancelLocalGeneration`)을 끊음. 실행 파일 덮어쓰기(`agentCommandOverride`)는 접두 인수·환경 변수가 없는 한 줄이어야 함 | `antigravity`만 `tool-free`, 나머지는 `read-only-sandbox` |

- 격리 구분은 `isolationForWorldAgent`(`TOOL_FREE_AGENTS` = `pi`, `claude`, `antigravity`)입니다. `read-only-sandbox` 경로면 확인 대화상자에 "The extracted facts will have restricted sources."가 붙고 결과 사실은 제한된 출처로 취급됩니다 [확인: `consent.ts`의 `provenanceNote`].
- 에이전트가 사용자 지정 엔드포인트(`*_BASE_URL` 등 환경 변수)를 쓰도록 설정되어 있으면 `hasUnsupportedWorldEndpoint`로 후보에서 뺍니다. 실행 파일은 정확한 절대 경로 하나여야 하며 접두 인수·환경 변수 덧붙임이 있으면 후보가 되지 못합니다(`validateWorldLaunchTarget`, `formatExactExecutableOverride`) [확인].
- 모델 목록은 에이전트의 모델 카탈로그에서 먼저 저장·검증된 항목(`prepareSaved`)을 쓰고, 비어 있으면 검증되지 않은 스냅샷을, 그것도 없으면 커밋 메시지 생성용 에이전트 명세(`getCommitMessageAgentCapability`)를 씁니다(Grok은 `default` 하나) [확인: `processing/desktop.ts`].
- 자동 선택(`processing/automatic.ts`의 `automaticRoute`): 이름에 `mini`, `nano`, `flash`, `haiku`, `lite`, `small`, `spark`가 들어 있고 오디오·이미지·임베딩 등 다른 작업용이 아닌 모델 중에서 `tool-free`를 먼저 고르고, 추론 강도는 `minimal`이나 `low`가 있으면 그것을 씁니다. "Never upgrade to a large default model."(코드 주석) [확인].
- 처리 설정은 사용자가 고르는 선호(`manual`), 자동(`auto`), 끔(`off`) 중 하나입니다. CLI `world status`가 이 상태를 `auto`/`manual`/`off`로 보여 줍니다(`builtin.ts`의 `processing` 값). 에이전트의 `world configure`는 사용자가 앱에서 승인할 때까지 초안으로만 쌓입니다 [확인].
- 위 네 실행 함수의 앞부분은 읽었고(U1 [확인]), `processing/settings.ts`(처리 설정 저장), `binding.ts`, `pi-turn.ts`의 세부와 `contract.ts`의 프롬프트 문구는 읽지 않았습니다 [미확인].

### 6-3. 공개 (`world/publisher.ts`와 Rust 저널)

- 승인된 초안은 `reader('world', ...)` 문맥에서 `authorized(...)`, `editWorld(...)`를 거쳐 Rust 저널의 `Structured`/`Commit` 연산으로 확정되는 것으로 읽힙니다 [코드 추론: `publisher.ts`의 함수 이름(`authorized`, `initializeWorld`, `importWorld`, `inspectWorld`, `editWorld`)과 `world/journal.ts`의 `execute`, `crates/loupist-knowledge/src/journal.rs`의 `Operation`]. 각 함수의 본문은 읽지 않았습니다 [미확인].
- 확정되면 `onKnowledgeCommit` 리스너가 불립니다. `host.ts`는 이 신호로 같은 프로젝트의 방에 `notify({ domain: 'knowledge' })`를 보내고 Lens 점검(`refreshChecks`)을 다시 돌립니다(01 문서 6-1절) [확인].
- 개정은 덧붙이기만 하고(`world_revision`), 철회(`withdraw`)는 새 개정으로 기록되어 이력이 남습니다(CLI 설명 "Retract a saved revision and retain its history.") [확인].
- 제안에는 어떤 모델이 만들었는지 흔적(`WorldProposal`: 제공자, 모델, `runId`, 사용자가 고쳤는지 `edited`)이 따라붙습니다(`world/proposal.ts`의 `describeProposal`) [확인].
- 구조화 입력(`knowledge ingest`): 입력은 최대 1 MiB(`KnowledgeParams`)이고 워크스페이스가 메모리에 최대 8건을 15분 동안 보관합니다(`ingest.ts`: 활성 8건 제한, 15분 보관). 한 번 가져오면 같은 요청 ID로 영수증을 돌려주고 내용이 다르면 `request_conflict`입니다. 한 묶음은 최대 2,048개 수치입니다(README) [확인].
- 사용자 승인이 필요한 가져오기 확정, 사용자가 쓰는 World 편집·삭제(`use-world-fact-actions.ts`)의 세부 경로는 읽지 않았습니다 [미확인].

근거:
- `src/main/loupist/processing/processor.ts`
- `src/main/loupist/processing/desktop.ts`
- `src/main/loupist/processing/desktop-agent-catalog.ts`
- `src/main/loupist/processing/orca-agent.ts`
- `src/main/loupist/processing/automatic.ts`
- `src/main/loupist/processing/claude.ts`
- `src/main/loupist/processing/pi.ts`
- `src/main/loupist/processing/pi-turn.ts`
- `src/main/loupist/processing/binding.ts`
- `src/main/loupist/processing/contract.ts`
- `src/main/loupist/processing/settings.ts`
- `src/main/loupist/processing/world-model-efforts.ts`
- `src/main/loupist/world/consent.ts`
- `src/main/loupist/world/proposal.ts`
- `src/main/loupist/world/relationship.ts`
- `src/main/loupist/world/publisher.ts`
- `src/main/loupist/world/journal.ts`
- `src/main/loupist/world/history.ts`
- `src/main/loupist/world/operation.ts`
- `src/main/loupist/world/structured.ts`
- `src/main/loupist/knowledge/builtin.ts`
- `src/main/loupist/knowledge/builtin-processing.ts`
- `src/main/loupist/knowledge/disclosure.ts`
- `src/main/loupist/knowledge/ingest.ts`
- `src/main/loupist/desktop-room.ts`
- `src/main/loupist/host.ts`
- `src/shared/world-editor.ts`
- `src/shared/world-processing.ts`
- `src/shared/loupist/world-disclosure.ts`
- `crates/loupist-knowledge/src/journal.rs`
- `src/cli/specs/loupist.ts`

## 7. 질의와 그래프

- 질의 동사(`graph`, `search`, `paths`, `compare`)는 `KnowledgeParams`의 `world` 동작이고 `mode`는 `neighborhood`, `ppr`, `paths`, `compare`입니다. 시점 필터 `asOf`(기록 시점), `validAt`(효력 시점), 쪽매김 `cursor`, `generation`, `limit`(1~150), `hops`(1~8)을 받습니다 [확인: `loupist-params.ts`].
- 요청이 오면 `knowledge/builtin.ts`가 모드별 필수 입력을 확인하고(`search`는 `query`, `paths`·`compare`는 `from`과 `to`) `reader('world', ...)` 안에서 `authorized(context, { purpose: 'graph', retrieval })`를 불러 쪽(page)을 만듭니다. 에이전트에게는 `discloseWorldPage`로 걸러 줍니다(6-1절). 오염되지 않은 데이터만 울타리 안에 담고, 제한된 출처가 섞이면 `restricted: true`만 알립니다 [확인].
- Rust 쪽 색인(`world/retrieval/`)은 권한이 확인된 저널 시점마다 메모리에 만들고 저장하지 않습니다. 검색(`search.rs`), 그래프 순회(`graph.rs`, `WorldCsr` 구조), 캔버스용 쪽(`canvas.rs`)으로 나뉩니다 [확인: 모듈 머리 주석과 파일 이름].
- 결과의 모양은 `src/shared/loupist/world-query.ts`의 `worldPage`(노드, 관계, 적중, 공유 이웃, 정렬된 지표 등)입니다 [확인: 이름].
- 그래프 읽기 문맥: `src/main/loupist/desktop-knowledge-graph.ts`의 `installDesktopGraph`가 설치하고 `workspaceKnowledgeClient()`로 클라이언트를 얻습니다. `src/main/loupist/graph/context.ts`의 `WorldContext`가 읽기 문맥의 형이고 `graph/desktop.ts`의 `graphScope`가 대상 범위를 검증합니다 [확인: 이름과 임포트].
- 내보내기·가져오기: `knowledge/world-exchange.ts`가 묶음(`bundle`)을 인코딩·디코딩합니다. 크기 한도 8 MiB, 기록 한도 10,000개 [확인]. CLI `world export`/`world import`가 사용합니다(`src/cli/specs/lens.ts`). README는 World와 Lens를 서로 독립적으로 내보내고 가져올 수 있다고 설명합니다 [확인: `README.md`].

근거:
- `src/shared/rpc-contract/loupist-params.ts`
- `src/shared/loupist/world-query.ts`
- `src/main/loupist/knowledge/builtin.ts`
- `src/main/loupist/knowledge/disclosure.ts`
- `src/main/loupist/knowledge/world-exchange.ts`
- `src/main/loupist/desktop-knowledge-graph.ts`
- `src/main/loupist/graph/context.ts`
- `src/main/loupist/graph/desktop.ts`
- `crates/loupist-knowledge/src/world/retrieval/mod.rs`
- `crates/loupist-knowledge/src/world/retrieval/search.rs`
- `crates/loupist-knowledge/src/world/retrieval/graph.rs`
- `crates/loupist-knowledge/src/world/retrieval/canvas.rs`
- `src/cli/specs/lens.ts`
- `README.md`

## 8. 렌더러

- 진입: 투자 탭의 World/Lens 화면은 `src/renderer/src/components/investment/KnowledgeHub.tsx`(`initialTab`이 World 또는 Lens)가 그립니다. `WorldExplorer`(`world-canvas/`)와 Lens 쪽 `LensWikiWorkspace`, `LensExchange`, 그리고 `ChatKnowledgeSettingsControl`, `WorldProcessingSettingsControl`을 가져와 씁니다 [확인: 임포트. 배치는 읽지 않음].
- World 초기 설정: `WorldSetup.tsx`가 `WorldStorageState`(`src/shared/world-processing.ts`)에 따라 안내를 보여 줍니다 [확인: 임포트. 상태별 화면은 읽지 않음].
- 캔버스(`world-canvas/`): 상태 `world-explorer-state.ts`(리듀서), 컨트롤러 `use-world-canvas-controller.ts`, 질의 `use-world-explorer-queries.ts`, 그리기 `world-canvas-renderer.ts`·`world-canvas-card-painter.ts`·`world-canvas-theme.ts`·`world-canvas-viewport.ts`, 배치 `world-canvas-layout-engine.ts`·`world-canvas-layout-client.ts`·`world-canvas-layout-protocol.ts`와 워커 `world-canvas-layout.worker.ts`, 인스펙터 `WorldInspectorPanel.tsx`·`WorldInspectorData.tsx`·`WorldInspectorWitness.tsx`·`world-inspector-*.ts`, 보기 전환 `WorldListView.tsx`·`WorldLegend.tsx`·`WorldToolbar.tsx`, 에이전트 도움 `WorldAskAgentBox.tsx` [확인: 파일 이름. 역할은 이름으로 판단 [코드 추론]].
- 사실 편집: `use-world-fact-actions.ts`가 사실 저장·삭제·복원을 부르는 것으로 읽힙니다(UI 번역 키 `factDeleted`, `factRestored`가 있음) [코드 추론].
- 처리 설정(`world-processor/`): `WorldProcessingSettingsControl.tsx`, `Settings.tsx`, `labels.ts`. 처리 상태와 선택지(`WorldProcessingState`, `choices`, `preference`)를 보여 주고 바꾸는 화면입니다 [코드 추론: 이름과 타입].
- 렌더러는 `window.api.loupist`의 `knowledge`, `worldQuery`, `control`, `chatKnowledge`를 통해 메인과 말합니다(`src/preload/api/knowledge-bridge.ts`) [확인].

근거:
- `src/renderer/src/components/investment/KnowledgeHub.tsx`
- `src/renderer/src/components/investment/WorldSetup.tsx`
- `src/renderer/src/components/investment/ChatKnowledgeSettingsControl.tsx`
- `src/renderer/src/components/investment/world-canvas/WorldExplorer.tsx`
- `src/renderer/src/components/investment/world-canvas/WorldCanvas.tsx`
- `src/renderer/src/components/investment/world-canvas/world-explorer-state.ts`
- `src/renderer/src/components/investment/world-canvas/use-world-canvas-controller.ts`
- `src/renderer/src/components/investment/world-canvas/use-world-explorer-queries.ts`
- `src/renderer/src/components/investment/world-canvas/use-world-fact-actions.ts`
- `src/renderer/src/components/investment/world-canvas/world-canvas-layout.worker.ts`
- `src/renderer/src/components/investment/world-canvas/WorldInspectorPanel.tsx`
- `src/renderer/src/components/investment/world-processor/WorldProcessingSettingsControl.tsx`
- `src/renderer/src/components/investment/world-processor/Settings.tsx`
- `src/shared/world-processing.ts`
- `src/preload/api/knowledge-bridge.ts`

## 9. 검증 도구

`config/scripts/diagnostics/world-harness/`가 World와 Lens의 평가 하니스입니다(README 제목 "Loupist World and Lens evaluation") [확인: README와 파일 목록].

- 파일: `run.mjs`(실행기), `cases.mjs`·`challenge.json`·`research.json`(사례), `research.mjs`, `trial.mjs`(블라인드 시험 문제 출력), `automatic.mjs`(자동 선택 검증).
- 방식: 현재 체크아웃에서 실제 프로덕션 워커를 번들하고 일회용 프로필로 돌립니다. 기본 묶음은 모델·계정이 필요 없고, CLI의 Knowledge 핸들러에 양방향 끝점 순서로 제출하며, 통제된 모델 응답을 처리기에 재생합니다. 한국어 부품 공급업체, 프랑스어·독일어 펀드, 일본어·영어 발행사 사례를 다룹니다.
- `--auto`는 통제된 모델 목록과 결정적 응답으로 World 자동 선택(최초 추천, 낮은 강도, 저장된 영수증, 사용 불가, 수동 고정, 끔, 자동 복귀, 오래된 승인)을 확인합니다. 제공자에 접속하지 않습니다.
- 실행 전제: Node 24, 고정된 워크스페이스 의존성, 일치하는 Knowledge 애드온(README가 macOS 예시를 듦). 이 하니스를 실행하지 않았습니다 [미확인: 동작·통과 여부]. 이 문서 묶음은 코드를 읽는 범위이고 `pnpm`·`node`를 실행하지 않았습니다.

근거:
- `config/scripts/diagnostics/world-harness/README.md`
- `config/scripts/diagnostics/world-harness/run.mjs`
- `config/scripts/diagnostics/world-harness/cases.mjs`
- `config/scripts/diagnostics/world-harness/challenge.json`
- `config/scripts/diagnostics/world-harness/research.json`
- `config/scripts/diagnostics/world-harness/research.mjs`
- `config/scripts/diagnostics/world-harness/trial.mjs`
- `config/scripts/diagnostics/world-harness/automatic.mjs`

## 근거 경로

- `README.md`
- `config/scripts/diagnostics/world-harness/README.md`
- `config/scripts/diagnostics/world-harness/automatic.mjs`
- `config/scripts/diagnostics/world-harness/cases.mjs`
- `config/scripts/diagnostics/world-harness/challenge.json`
- `config/scripts/diagnostics/world-harness/research.json`
- `config/scripts/diagnostics/world-harness/research.mjs`
- `config/scripts/diagnostics/world-harness/run.mjs`
- `config/scripts/diagnostics/world-harness/trial.mjs`
- `config/scripts/native-build/build-knowledge.cjs`
- `crates/loupist-knowledge/`
- `crates/loupist-knowledge/Cargo.toml`
- `crates/loupist-knowledge/README.md`
- `crates/loupist-knowledge/boundary/`
- `crates/loupist-knowledge/boundary/Cargo.toml`
- `crates/loupist-knowledge/boundary/README.md`
- `crates/loupist-knowledge/boundary/src/lib.rs`
- `crates/loupist-knowledge/boundary/src/response.rs`
- `crates/loupist-knowledge/data/financial_metrics.v1.json`
- `crates/loupist-knowledge/data/global_issuers.v1.json`
- `crates/loupist-knowledge/data/number_scales_units.v1.json`
- `crates/loupist-knowledge/data/world_literals.v1.json`
- `crates/loupist-knowledge/migrations/0001.sql`
- `crates/loupist-knowledge/migrations/0002.sql`
- `crates/loupist-knowledge/migrations/0003.sql`
- `crates/loupist-knowledge/migrations/0004.sql`
- `crates/loupist-knowledge/migrations/0005.sql`
- `crates/loupist-knowledge/schema-manifest.json`
- `crates/loupist-knowledge/schema-manifest.mjs`
- `crates/loupist-knowledge/src/assets.rs`
- `crates/loupist-knowledge/src/belief.rs`
- `crates/loupist-knowledge/src/config.rs`
- `crates/loupist-knowledge/src/evidence.rs`
- `crates/loupist-knowledge/src/evidence/author.rs`
- `crates/loupist-knowledge/src/figi.rs`
- `crates/loupist-knowledge/src/identity_review.rs`
- `crates/loupist-knowledge/src/ingest.rs`
- `crates/loupist-knowledge/src/ingest/metrics.rs`
- `crates/loupist-knowledge/src/ingest/parse.rs`
- `crates/loupist-knowledge/src/ingest/resolve.rs`
- `crates/loupist-knowledge/src/journal.rs`
- `crates/loupist-knowledge/src/lib.rs`
- `crates/loupist-knowledge/src/local_assets.rs`
- `crates/loupist-knowledge/src/observations.rs`
- `crates/loupist-knowledge/src/records.rs`
- `crates/loupist-knowledge/src/scope.rs`
- `crates/loupist-knowledge/src/store.rs`
- `crates/loupist-knowledge/src/world.rs`
- `crates/loupist-knowledge/src/world/retrieval/canvas.rs`
- `crates/loupist-knowledge/src/world/retrieval/graph.rs`
- `crates/loupist-knowledge/src/world/retrieval/mod.rs`
- `crates/loupist-knowledge/src/world/retrieval/search.rs`
- `crates/loupist-knowledge/tests/store/main.rs`
- `crates/loupist-knowledge/tests/world/main.rs`
- `crates/loupist-knowledge/tests/world/performance.rs`
- `docs/development.md`
- `native/loupist-knowledge-node/Cargo.toml`
- `native/loupist-knowledge-node/addon.c`
- `native/loupist-knowledge-node/binding.gyp`
- `src/cli/specs/lens.ts`
- `src/cli/specs/loupist.ts`
- `src/main/loupist/desktop-knowledge-graph.ts`
- `src/main/loupist/desktop-knowledge-resources.ts`
- `src/main/loupist/desktop-knowledge.ts`
- `src/main/loupist/desktop-room.ts`
- `src/main/loupist/graph/context.ts`
- `src/main/loupist/graph/desktop.ts`
- `src/main/loupist/host.ts`
- `src/main/loupist/knowledge-addon.ts`
- `src/main/loupist/knowledge-boundary.ts`
- `src/main/loupist/knowledge-files.ts`
- `src/main/loupist/knowledge-native.ts`
- `src/main/loupist/knowledge-provision.ts`
- `src/main/loupist/knowledge-worker.ts`
- `src/main/loupist/knowledge/builtin-processing.ts`
- `src/main/loupist/knowledge/builtin.ts`
- `src/main/loupist/knowledge/disclosure.ts`
- `src/main/loupist/knowledge/ingest.ts`
- `src/main/loupist/knowledge/price-import.ts`
- `src/main/loupist/knowledge/world-binding-adapter.ts`
- `src/main/loupist/knowledge/world-binding-snapshot.ts`
- `src/main/loupist/knowledge/world-exchange.ts`
- `src/main/loupist/knowledge/world-summary.ts`
- `src/main/loupist/loupist-receipts-worker-entry.ts`
- `src/main/loupist/processing/automatic.ts`
- `src/main/loupist/processing/binding.ts`
- `src/main/loupist/processing/claude.ts`
- `src/main/loupist/processing/contract.ts`
- `src/main/loupist/processing/desktop-agent-catalog.ts`
- `src/main/loupist/processing/desktop.ts`
- `src/main/loupist/processing/orca-agent.ts`
- `src/main/loupist/processing/pi-turn.ts`
- `src/main/loupist/processing/pi.ts`
- `src/main/loupist/processing/processor.ts`
- `src/main/loupist/processing/settings.ts`
- `src/main/loupist/processing/world-model-efforts.ts`
- `src/main/loupist/receipt-client.ts`
- `src/main/loupist/world/consent.ts`
- `src/main/loupist/world/history.ts`
- `src/main/loupist/world/journal.ts`
- `src/main/loupist/world/operation.ts`
- `src/main/loupist/world/proposal.ts`
- `src/main/loupist/world/publisher.ts`
- `src/main/loupist/world/relationship.ts`
- `src/main/loupist/world/storage.ts`
- `src/main/loupist/world/structured.ts`
- `src/preload/api/knowledge-bridge.ts`
- `src/renderer/src/components/investment/ChatKnowledgeSettingsControl.tsx`
- `src/renderer/src/components/investment/KnowledgeHub.tsx`
- `src/renderer/src/components/investment/WorldSetup.tsx`
- `src/renderer/src/components/investment/world-canvas/WorldCanvas.tsx`
- `src/renderer/src/components/investment/world-canvas/WorldExplorer.tsx`
- `src/renderer/src/components/investment/world-canvas/WorldInspectorPanel.tsx`
- `src/renderer/src/components/investment/world-canvas/use-world-canvas-controller.ts`
- `src/renderer/src/components/investment/world-canvas/use-world-explorer-queries.ts`
- `src/renderer/src/components/investment/world-canvas/use-world-fact-actions.ts`
- `src/renderer/src/components/investment/world-canvas/world-canvas-layout.worker.ts`
- `src/renderer/src/components/investment/world-canvas/world-explorer-state.ts`
- `src/renderer/src/components/investment/world-processor/Settings.tsx`
- `src/renderer/src/components/investment/world-processor/WorldProcessingSettingsControl.tsx`
- `src/shared/loupist/world-disclosure.ts`
- `src/shared/loupist/world-query.ts`
- `src/shared/rpc-contract/loupist-params.ts`
- `src/shared/world-editor.ts`
- `src/shared/world-processing.ts`
