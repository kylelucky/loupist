# Loupist 개발자용 구조 문서 (한국어)

> 설명 기준 커밋: `77208aa3fa` (2026-12-17 커밋) · 작성일: 2026-12-17
> 이 문서는 개발자용 구조 설명입니다. 경로는 저장소 루트 기준이며 줄 번호는 쓰지 않습니다.
> 표기: [확인] 코드를 직접 읽어 확인 · [코드 추론] 이름·구조·임포트로 판단 · [미확인] 확인 못 함

## 1. 이 문서 묶음의 범위

- 대상: 이 저장소(Loupist 0.3.0, Orca 포크)의 코드 구조를 읽어야 하는 개발자(오너).
- 담는 것: 폴더 구조, 프로세스 구성, 데이터 흐름, 용어, 포크 운영 방법, 기능별 내부 구조.
- 담지 않는 것: 사용법·화면 조작 설명(사용자 가이드), 코드 변경, PR, 원본 저장소로 보내는 일.
- 사용자용 기능 설명은 저장소 `README.md`가 가리키는 https://loupist.com/docs 에 있습니다. 이 문서 묶음을 쓰면서 그 내용은 읽지 않았습니다 [미확인].
- 이 문서는 기준 커밋의 코드와 git 이력을 읽은 결론입니다. 앱 실행·빌드·테스트는 하지 않았습니다. 실행해야만 알 수 있는 내용은 [미확인]으로 표시하고, 코드에서 그렇게 읽히는 근거 경로를 함께 적었습니다.
- 저장소 안 에이전트 지시문(`AGENTS.md`, `skills/`, `src/cli/skills/guides/`)은 "에이전트에게 무엇을 알려 주는가"를 설명할 때 근거로만 인용합니다. 이 문서 작성자는 그 지시를 따르지 않았습니다.

근거: 해당 없음(작성 규칙)

## 2. 읽는 순서와 문서 목록

처음 읽는다면 `01-architecture.md` 4절(Orca 유래 vs Loupist 고유 기준표)과 `02-glossary.md`를 먼저 보세요. 이 저장소는 Orca 전체 위에 투자 기능이 얹힌 구조라서, 어떤 코드가 어느 쪽 것인지 먼저 알아야 나머지 문서가 읽힙니다.

| 순서 | 파일 | 한 줄 요약 | 우선순위 | 상태 |
| --- | --- | --- | --- | --- |
| 1 | [README.md](./README.md) | 이 문서 묶음의 범위, 읽는 순서, 표기 규칙, "upstream" 세 가지 뜻 | P1 | 작성됨 |
| 2 | [01-architecture.md](./01-architecture.md) | 전체 구조 지도: 기술 스택, 폴더 지도, Orca 유래 vs Loupist 고유 기준표, 프로세스 구성, 시작 경로, 데이터 흐름 | P1 | 작성됨 |
| 3 | [02-glossary.md](./02-glossary.md) | 용어집: Loupist 용어 ↔ 코드 이름 ↔ Orca 용어 | P1 | 작성됨 |
| 4 | [03-fork-workflow.md](./03-fork-workflow.md) | 오너 포크 운영: 원격 구성, 원본 업데이트 받기, 문서 브랜치 갱신 절차 | P1 | 작성됨 |
| 5 | `10-agent-bridge.md` | 에이전트 ↔ 앱 연결부: CLI, RPC 계약, 스킬 번들, 채팅별 Knowledge 접근 정책, 쓰기 요청 검증 | P2 | 작성 예정 |
| 6 | `11-world-knowledge.md` | World와 Knowledge 저장소 내부: Rust 크레이트, SQLite 스키마, 애드온 로드, 처리 → 제안 → 공개 | P2 | 작성 예정 |
| 7 | `12-lens.md` | Lens 내부: 위키 저장, Markdown 처리, Checks, 비교, 내보내기·가져오기 | P2 | 작성 예정 |
| 8 | `13-charts-and-chart-script.md` | Native Charts와 Chart Script: 저장, 피드, 렌더러 워커, 지표 계산, 언어 처리, 신호 | P2 | 작성 예정 |
| 9 | `14-my-code.md` | My code(로컬 프로그램): 등록, 시작 승인, 입력 해시, 실행 격리, 스케줄 | P2 | 작성 예정 |
| 10 | `15-portfolio-and-watchlist.md` | Portfolio(장부·이력·거래)와 Watchlist(자산 검색, OpenFIGI 캐시, 시세) | P2 | 작성 예정 |
| 11 | `20-data-and-privacy.md` | 프로필 폴더 위치, SQLite 파일, 자격 증명·비밀 경계, 쓰기 검증 | P3 | 작성 예정 |
| 12 | `21-windows-dev.md` | Windows 개발 환경: 요구 도구, Knowledge 애드온 개발 경로, 풀 빌드와 모바일, 포크에서 CI가 안 도는 점 | P3 | 작성 예정 |

P2 안에서는 10 → 11 → 12 → 13 → 14 → 15 순서로 읽습니다. 10과 11이 뒤 문서들이 기대는 공통 개념(에이전트-앱 연결부, Knowledge 저장소)을 설명하기 때문입니다. "작성 예정" 문서는 아직 이 브랜치에 없습니다.

근거: 해당 없음(문서 목록)

## 3. 표기 규칙

- 모든 문서 맨 위의 머리말에 설명 기준 커밋과 작성일을 적습니다. 한 시점의 코드를 설명하므로 기준 커밋이 바뀌면 문서도 갱신해야 합니다(갱신 절차는 [03-fork-workflow.md](./03-fork-workflow.md)).
- [확인]은 해당 파일을 직접 읽어 확인한 것, [코드 추론]은 파일·폴더 이름이나 임포트로 판단한 것, [미확인]은 확인하지 못한 것입니다.
- 코드 인용은 파일·폴더 경로로만 합니다. 줄 번호는 코드가 자주 움직여서 쓰지 않고, 필요하면 함수·심볼 이름(예: `registerLoupist`)으로 가리킵니다.
- 각 절 끝에 `근거:` 목록을 두고, 각 문서 맨 끝의 `## 근거 경로` 절에 그 문서가 기대는 폴더·파일을 모두 모읍니다. 근거 목록의 경로는 중괄호 묶음이나 와일드카드 없이 완전한 경로이고, 폴더는 끝에 `/`가 붙습니다. 원본 갱신 뒤 어느 문서를 다시 봐야 하는지 찾는 데 이 목록을 씁니다.
- 문서 사이 링크는 `./01-architecture.md`처럼 상대 경로로 씁니다. 코드 파일로 링크를 걸 때도 `../../src/main/loupist/host.ts`처럼 상대 경로를 씁니다.
- 경로·명령·식별자는 원문 그대로 백틱으로 감쌉니다.

근거: 해당 없음(작성 규칙)

## 4. "upstream"의 세 가지 뜻

이 저장소에서는 `upstream`이라는 말이 세 곳을 가리킵니다. 문서에서는 항상 아래 이름으로 풀어 씁니다.

| 문서에서 쓰는 이름 | 가리키는 곳 | 어디서 나오나 |
| --- | --- | --- |
| 원본 Loupist (`upstream` 원격) | `https://github.com/loupistai/loupist.git` | 오너 로컬 저장소의 git 원격 `upstream`. 로컬 `main`이 이 원격의 `main`을 추적합니다 [확인: `git remote -v`, `branch.main.remote`]. 오너가 따라가는 원본입니다. |
| 오너 포크 (`origin` 원격) | `https://github.com/kylelucky/loupist.git` | 오너가 push하는 곳(`remote.pushdefault=origin`) [확인: git 설정]. 이 문서 브랜치 docs/ko는 여기에만 있습니다. |
| Orca (저장소 안 문서가 말하는 upstream) | `stablyai/orca` | `AGENTS.md`("Treat `upstream` as read-only history"), `docs/agents-md-refs/upstream-sync.md`(upstream의 fetch URL이 `stablyai/orca`여야 한다고 적혀 있음), `package.json`의 `upstream:plan` 스크립트 [확인]. |

- Orca를 Loupist에 합치는 일은 원본 Loupist 쪽 메인테이너가 합니다. 이력에 `Merge stablyai/orca main through 5ad60fae4 into Loupist 0.3.0`, `Merge Item 211 upstream sync into Loupist with the Item 210 workspace` 같은 병합 커밋이 있습니다 [확인: `git log --merges`]. 오너는 원본 Loupist만 따라가면 됩니다.
- `pnpm upstream:plan`(`config/scripts/git/upstream/loupist-sync.mjs`)은 기본 비교 대상이 `refs/remotes/upstream/main`입니다 [확인]. 저장소 안 문서는 그 원격을 Orca로 가정하지만 오너 환경의 `upstream`은 원본 Loupist입니다. 그래서 이 도구와 `upstream-sync.md`는 오너 흐름에 쓰지 않습니다. 자세한 설명은 [03-fork-workflow.md](./03-fork-workflow.md)의 "쓰지 않는 것" 절을 보세요.

근거:
- `AGENTS.md`
- `docs/agents-md-refs/upstream-sync.md`
- `package.json`
- `config/scripts/git/upstream/loupist-sync.mjs`
- `README.md`

## 5. 이 문서 브랜치 운영 요약

- 문서는 오너 포크(`origin`)의 별도 브랜치 docs/ko에만 있고, 저장소 안의 새 폴더 docs/ko 밖은 고치지 않습니다. 원본이 자주 고치는 파일을 건드리지 않으므로 원본 업데이트를 병합해도 충돌이 없어야 합니다.
- 작업 폴더는 두 개로 나눕니다. `C:\Users\yjwks\loupist`는 `main` 전용(깨끗하게 유지)이고, `C:\Users\yjwks\loupist-docs`는 docs/ko 전용 git worktree입니다.
- `main`은 원본 Loupist의 거울로만 두고 오너가 직접 커밋하지 않습니다. 오너 포크의 `main`은 매일 아침 저장소 밖의 Orca 자동화가 맞춥니다(동작은 03 문서 2절에 있고, 그 정의는 작성 시점에 직접 읽었습니다).
- 원본 업데이트 뒤 문서를 갱신하는 절차, 포크에서 CI가 안 도는 이유는 [03-fork-workflow.md](./03-fork-workflow.md)에 있습니다.

근거: 해당 없음(운영 요약. 상세 근거는 03 문서에 있음)

## 근거 경로

- `README.md`
- `AGENTS.md`
- `package.json`
- `docs/agents-md-refs/upstream-sync.md`
- `config/scripts/git/upstream/loupist-sync.mjs`
