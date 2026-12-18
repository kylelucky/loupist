# 14. My code (로컬 프로그램)

> 설명 기준 커밋: `77208aa3fa` (2026-12-17 커밋) · 작성일: 2026-12-18
> 이 문서는 개발자용 구조 설명입니다. 경로는 저장소 루트 기준이며 줄 번호는 쓰지 않습니다.
> 표기: [확인] 코드를 직접 읽어 확인 · [코드 추론] 이름·구조·임포트로 판단 · [미확인] 확인 못 함

My code는 에이전트가 써 준 로컬 수집기·브리지 스크립트(Python이나 Node)를 사용자가 승인한 뒤 앱이 대신 실행하고 감시하는 기능입니다. 코드 안에서 이름은 "program"입니다(02 문서). 이 문서는 등록·저장, 시작 승인과 입력 해시 검증, 프로세스 실행과 격리, 스케줄, 화면을 설명합니다. 에이전트가 이 기능에 닿는 길은 [10-agent-bridge.md](./10-agent-bridge.md) 1절·3절에 있습니다.

## 1. 개념과 역할 나눔

- README는 "모든 스크립트는 사용자가 내용을 보고 Start를 누르는 멈춘 초안으로 시작하고, SHA-256 지문이 바뀌면 자동 실행이 멈춘다"고 설명합니다 [확인: `README.md`]. 이 구조가 코드에서 어떻게 나뉘는지가 이 문서의 주제입니다.
- 화면 이름은 "Automations → My code"입니다(`src/renderer/src/i18n/locales/en.json`의 `investment.programs.title` = "My code"). 구현 파일이 Orca의 automations 컴포넌트 폴더 안에 있어서 그렇게 보입니다(01 문서 4-2절) [확인].
- 요청 종류가 둘로 나뉩니다 [확인: `src/shared/rpc-contract/program-params.ts`].

| 요청 | 스키마 | 동작 | 누가 보낼 수 있나 |
| --- | --- | --- | --- |
| 정의 변경 | `ProgramParams` | `list`, `show`, `logs`, `register`, `edit`, `remove` | 에이전트(RPC `investment.programs`)와 사용자(IPC `loupist:programs`) |
| 실행 제어 | `DesktopProgramControl` | `start`, `restart`, `run`, `stop`, `enable-auto-start`, `disable-auto-start` | 사용자(IPC `loupist:programs`)만. 에이전트용 RPC 스키마에는 없음 |

즉 에이전트는 프로그램을 등록·수정·삭제하고 상태와 로그를 읽을 수 있지만 실행을 시작할 수는 없습니다. 에이전트가 등록한 것은 "멈춘 코드"이고 사용자가 앱에서 시작합니다(`register` 후 `status: 'stopped'`; CLI 도움말 "Save stopped code. Review and start it in Automations → My code.") [확인].

근거:
- `README.md`
- `src/renderer/src/i18n/locales/en.json`
- `src/shared/rpc-contract/program-params.ts`
- `src/main/loupist/desktop-programs.ts`
- `src/main/loupist/programs.ts`
- `src/cli/specs/loupist.ts`

## 2. 등록과 저장

### 2-1. 정의 (`program-params.ts`의 `fields`)

- 필드: `name`(최대 100자), `kind`(`daemon` 또는 `scheduled`), `mode`(`paper`, `live`, `data`, `research` 선택), `command`, `args`(최대 64개, JSON 합계 16 KiB), `cwd`, `schedule`(최대 128자), `targets`(차트·Portfolio 연결, 최대 32개, 중복 불가). 모든 문자열은 제어 문자·서식 문자를 거절합니다(`\p{Cc}`, `\p{Cf}`, 널 문자) [확인].
- 연결 대상(`targets`)은 `{ kind: 'chart', id }` 또는 `{ kind: 'portfolio', id }`입니다. 차트 쪽에서 이 연결로 프로그램 상태를 가져와 보여 줍니다(`desktop-charts.ts`, 13 문서 2절) [확인].

### 2-2. 저장 (`programs.ts`, `program-view.ts`)

- 저장 위치: 프로필 DB의 `records` 테이블, `family: 'programs'`, `scope`는 워크스페이스 범위입니다(`StorageClient`의 `read`/`write`). 본문은 `{ schemaVersion: 1, workspace, items }` JSON이고, 읽을 때 `schemaVersion`이 없거나 1이어야 합니다(`readPrograms`) [확인].
- 한 범위에 최대 64개(`program_limit`), 같은 범위의 요청은 큐로 직렬화됩니다(`enqueue`) [확인].
- 항목에는 `id`(UUID), `revision`(UUID, 바뀔 때마다 새로 발급), `status`(`stopped`, `running`, `waiting`, `modified`, `error`), `file`(대표 스크립트 파일), `mutable`(승인 후에도 입력이 바뀔 수 있는지), `canAutoStart`, `approvedDigest`(승인된 입력 지문), 마지막 실행 정보(`last`: 시작·종료 시각, 종료 코드, 신호, 로그)가 있습니다.
- 화면으로 내보낼 때(`programView`)는 `approvedDigest`를 빼고 `autoStart: boolean`만 보이며, 상태는 `modified`를 최우선, 실행 중인 자식이 있으면 `running`, 다음 실행 예약이 있고 오류가 아니면 `waiting`, 아니면 저장된 값입니다. 로그는 `logs` 요청일 때만 실어 줍니다 [확인].
- 변경 규칙:
  - `register`: 스케줄은 `daemon`이면 지우고, `nextTime`으로 스케줄 형식을 검증하고, `programTarget`(3절)으로 대표 파일·자동 시작 가능 여부를 계산해 저장합니다. 상태는 항상 `stopped`입니다.
  - `edit`/`remove`/`stop`: 기대 개정(`expectedRevision`)이 현재 `revision`(과 실행 중인 항목의 개정)과 같아야 하고 아니면 `stale`입니다. `edit`는 새 `revision`을 발급하고, 승인 지문(`approvedDigest`)을 지우고, 실행 중이면 멈추고, 이전 실행 기록(`last`)도 지웁니다. `remove`도 실행 중이면 멈춘 뒤 지웁니다.
- 사용자 승인이 필요한 제어(`start` 등)는 `confirm` 콜백(`focused`)이 있어야만 처리하고(`requireThat(confirm && p.revision === req.revision, 'stale')`), 개정이 달라졌으면 `stale`입니다 [확인].

근거:
- `src/shared/rpc-contract/program-params.ts`
- `src/main/loupist/programs.ts`
- `src/main/loupist/program-view.ts`
- `src/main/loupist/storage/table-schema.ts`
- `src/main/loupist/desktop-charts.ts`

## 3. 시작 승인과 입력 해시

### 3-1. 입력 해시 (`programTarget`, `program-inputs.ts`)

`programTarget(워크스페이스 경로, 정의, approve)`는 "이 프로그램이 지금 무엇을 실행하게 되는지"를 SHA-256 하나(`digest`)로 요약하고, 대표 파일·자동 시작 가능 여부를 계산합니다 [확인].

- 실행 폴더(`cwd`)는 워크스페이스 안(`within`)의 실제 경로(`realpath`)여야 하고 디렉터리여야 합니다(`invalid_directory`).
- 지문에 들어가는 것: `[cwd, command, args]`, 명령이 `PATH`에서 찾는 이름이면 `PATH`의 각 절대 경로 항목에서 찾은 실행 파일의 실제 경로·inode·크기·ctime(`hashPath`), 그리고 후보 파일 각각의 내용입니다. 후보 파일은 인자들(셸 `-c`/`/c`/`-Command`로 감싼 문자열도 `parseShellArgs`로 풀어 최대 128단어까지 봄)과 간접 파일 목록입니다. `--옵션=값`의 값도 후보로 봅니다.
- 간접 파일(`indirectFiles`): `python -m 모듈`이면 그 모듈의 `.py`, `__main__.py`, 상위 패키지의 `__init__.py`, 패키지 매니저(`npm`, `pnpm`, `yarn`, `bun`)이면 폴더에서 워크스페이스 루트까지 올라가는 모든 `package.json`입니다.
- 워크스페이스 밖 파일은 "절대 경로로 지정한 네이티브 실행 파일"만 허용합니다(`/usr/bin/node` 같은 것). 파일 머리(`NATIVE_EXECUTABLE_HEAD_BYTES`)의 실행 파일 매직을 확인하고 Windows는 `.exe`/`.com`이어야 합니다. 외부 스크립트는 거절합니다(`invalid_script`). Windows에서 워크스페이스 밖이면서 `\\`로 시작하는 경로(UNC)는 거절합니다. POSIX에서 `/../`가 들어간 경로는 심볼릭 링크를 따라간 결과와 문자 그대로의 결과가 같아야 합니다.
- 내용을 읽을 때는 `O_NOFOLLOW`·`O_NONBLOCK`로 열고, 합계 64 MiB를 넘으면 거절합니다. `approve`가 `false`면(등록·편집 단계) 내용은 읽지 않고 경로만 확인합니다.
- `canAutoStart`(자동 시작이 허용되는지): 대표 파일이 있고, 간접 파일이 없고, 명령이 셸(`sh`, `bash`, `cmd`, `powershell`, `pwsh` 등)이 아니며, 명령이 워크스페이스 안의 파일 경로이거나(`node`/`python`이고 첫 스크립트 인자가 대표 파일과 같은 실제 경로)여야 합니다. `mutable`은 `!commandPath || !canAutoStart`로, 승인한 뒤에도 PATH·패키지 스크립트·의존성이 바뀔 수 있다는 뜻입니다 [확인].

### 3-2. 승인 (`desktop-programs.ts`)

- `start`·`restart`·`run`·`enable-auto-start`는 `programs.control(owner, request, focused)`로만 들어옵니다. `focused()`는 메인 창이 포커스를 가진 상태가 아니면 `trusted_confirmation_required`로 끝내고(10 문서 6-3절), 그 호출이 신뢰된 렌더러에서 온 것인지(`trusted(event)`)도 `workspaceAccess`가 확인합니다 [확인].
- 승인 대화상자는 `autoStart`(앱 시작 때 자동 실행 허용)이거나 `target.mutable`일 때 뜹니다. `mutable`은 `!commandPath || !canAutoStart`이므로, `PATH`에서 찾는 명령(예: `node collector.js`, `python collector.py`처럼 명령 이름만 적은 경우)은 항상 `mutable`이라서 시작할 때마다 대화상자가 뜹니다. 대화상자 없이 시작되는 것은 명령 자체가 워크스페이스 안의 파일 경로이고 `canAutoStart`가 참인 경우뿐입니다. 어느 쪽이든 시작은 사용자가 앱에서 직접 눌러야 하고(`focused()`, 신뢰된 렌더러) 에이전트가 시작할 수 없습니다. 대화상자 내용: 명령과 인자(JSON), 작업 폴더, 스케줄, 대표 파일, 그리고 위험 문구("Loupist will start this program or resume its schedule after checking the approved files. Changes require approval again. Imported dependencies can change..." 또는 "Loupist checks known local files before scheduled runs. Commands found on PATH, package scripts and dependencies can change without another prompt. ...") [확인].
- 승인 뒤 지문을 다시 계산해 대화상자 전과 같은지 확인합니다(`stale`). 자동 시작 승인이면 `approvedDigest`에 지문을 저장하고, 상태가 `modified`였다면 `stopped`로 되돌립니다. 자동 시작은 `canAutoStart`가 참이어야 합니다(`file_required`) [확인].
- 승인 지문이 현재 지문과 다르면 `approvedDigest`를 지웁니다(`start`가 `p.approvedDigest !== target.digest`일 때) [확인].
- 변경 감시(`runtime.watch`): 승인된 파일들을 `fs.watchFile`로 지켜보다 지문이 바뀌면 `approvedDigest`를 지우고 상태를 `modified`로 바꾸며 예약을 해제합니다. README의 "unexpected edits pause automatic runs for review"에 해당합니다 [확인].
- 앱이 시작될 때(`restore`): 승인 지문이 있는 프로그램마다 현재 지문과 비교해서 같고 `canAutoStart`이면 파일 감시를 걸고 `arm`합니다. `daemon`은 다음 시각이 없어서 `arm`이 바로 실행하고, `scheduled`는 다음 예약 시각을 걸어 둡니다. 지문이 다르거나 `modified`였거나 자동 시작이 불가능하면 승인 지문을 지우고 `modified`로 표시합니다. `desktopPrograms`는 `storage.programWorkspaces`에서 워크스페이스 목록을 받아 접근 가능한 것만 순서대로 복구하고, 실패한 워크스페이스는 경고만 남깁니다 [확인].

근거:
- `src/main/loupist/program-process.ts`
- `src/main/loupist/program-inputs.ts`
- `src/main/loupist/programs.ts`
- `src/main/loupist/program-runtime.ts`
- `src/main/loupist/desktop-programs.ts`
- `src/main/loupist/desktop-controls.ts`
- `src/shared/shell-args.ts`
- `src/shared/shell/launch/cli-runtime-pairing-inputs.ts`
- `README.md`

## 4. 실행과 격리

### 4-1. 환경과 프로세스 (`program-process.ts`)

- 자식 프로세스의 환경 변수는 허용 목록입니다(`environment()`): `HOME`, `USER`, `USERPROFILE`, `SystemRoot`, `ComSpec`, `PATHEXT`, `LOCALAPPDATA`, `APPDATA`, `TEMP`, `TMP`, `TMPDIR`, `LANG`, `LC_ALL`, `TZ`, `ORCA_BACKGROUND_LAUNCH`. `PATH`는 절대 경로 항목만 남깁니다. 여기에 CLI 런처 경로를 `LOUPIST_CLI_COMMAND`로 넣고 그 폴더를 `PATH` 앞에 붙이며, 실행 때 `LOUPIST_WORKSPACE_ID`를 더합니다. 셸 시작 파일(`.zshrc` 등)의 비밀은 전달되지 않습니다(CLI 도움말) [확인].
- 로그: 표준 출력·오류를 16 KiB 링 버퍼에 쌓고(`LOG_BYTES = 16384`), 읽을 때 UTF-8 경계를 맞추고 `redactSecretLike`로 비밀처럼 보이는 문자열을 가립니다. `finished`일 때만 종료 시각·코드·신호를 붙입니다 [확인].
- 표준 입력은 쓰지 않습니다. POSIX는 `stdio: ['ignore', 'pipe', 'pipe']`, Windows는 시작 직후 `stdin`을 닫습니다 [확인].

### 4-2. 프로세스 트리 격리와 종료

| 플랫폼 | 방식 | 근거 |
| --- | --- | --- |
| POSIX(macOS, Linux) | `detached: true`로 새 프로세스 그룹에서 시작하고 `createPosixGroupTermination`(`@orca/process-host/posix-group-termination`)이 그룹 단위로 종료 | [확인: `spawnProgram`] |
| Windows | Job Object. `windowsJobObjectApi().createKillOnCloseJob(false)`로 닫히면 죽이는 잡을 만들고 `spawnSuspendedChildInJob`으로 정지 상태로 시작해 잡에 넣은 뒤 재개합니다("Assign before resume, so even a short-lived root cannot leave an unowned tree."). 종료는 `api.terminateJob(job)`. 잡을 만들지 못하면 `job_unavailable`, 잡에 못 넣으면 `launch_failed` | [확인: `src/main/windows/windows-job-object.ts`, `windows-job-suspended-child.ts`를 가져오는 것까지. 두 파일 내부는 읽지 않음 [미확인]] |

- 종료가 확인되지 않으면 `termination_failed`로 오류 처리합니다. 앱이 닫히면(`close`) 감시와 시계를 끄고, 큐에 요청이 남아 있어도 즉시 모든 자식을 멈추기 시작한 뒤 상태를 저장합니다. CLI 도움말도 "Quit stops local code."라고 알립니다 [확인: `runtime.close`, `src/cli/specs/loupist.ts`].
- 프로그램은 앱이 실행 중일 때만 돕니다. 종료 코드가 0이 아니면 상태가 `error`가 되고, 데몬(`daemon`)이 죽어도 앱이 다시 띄우지 않습니다(CLI 도움말 "Loupist does not restart failed daemons") [확인].

### 4-3. 실행 관리 (`program-runtime.ts`)

- 실행 중이거나 예약된 프로그램은 `active` 맵(범위·ID 키)에 `Active { owner, item, digest, next, child }`로 들고 있습니다. `run`이 `launch`로 자식을 띄우고 끝나면 `finish`가 큐에서 마지막 실행 정보와 상태(성공 `stopped`, 실패 `error`)를 저장합니다 [확인].
- 정지(`halt`)는 예약을 지우고 `child.stop()`이 참(`termination_failed` 아님)인지 확인하고 끝날 때까지 기다린 뒤 상태를 `stopped`로 저장합니다 [확인].
- 소유 워크스페이스가 더 이상 유효하지 않으면(`owner.current()` 거짓) 예약 항목을 정지합니다(`due`) [확인].

근거:
- `src/main/loupist/program-process.ts`
- `src/main/loupist/program-runtime.ts`
- `src/main/windows/windows-job-object.ts`
- `src/main/windows/windows-job-suspended-child.ts`
- `src/shared/crash-reporting/crash-report-redaction.ts`
- `src/packages/process-host/package.json`
- `src/cli/specs/loupist.ts`
- `README.md`

## 5. 스케줄

`src/main/loupist/program-schedule.ts` [확인].

- `kind: 'daemon'`은 스케줄이 없습니다(`nextTime`이 `undefined`). `scheduled`는 `schedule`이 필수입니다(`missing_schedule`).
- 형식은 두 가지입니다. 간격 문자열 `^([1-9]\d{0,5})([smh])$`(예: `5m`, 초·분·시간)는 `지금 + 간격`, 그 밖은 cron 식으로 보고 `isValidAutomationCronSchedule`로 검증하고 `nextAutomationOccurrenceAfter`로 다음 시각을 계산합니다(`invalid_schedule`). 두 함수는 Orca automations의 `src/shared/automations/scheduling/` 것을 재사용합니다(01 문서 4-4절) [확인].
- 시계(`programClock`): `setTimeout` 하나로 가장 이른 예약 시각까지 기다리고, 대기할 것이 없으면 타이머를 걸지 않습니다. 예약이 없지만 실행 중인 항목이 있으면 워크스페이스 유효성 점검을 위해 1초부터 시작해 두 배씩 늘려 최대 30초 간격으로 깨어납니다(`tick`) [확인].
- 예약 실행 직전에 입력 지문을 다시 계산해 승인된 값과 같을 때만 실행하고(`due`), 다르면 예약을 지우고 `modified`로 기록합니다 [확인].
- 이전 실행이 아직 돌고 있으면(`entry.child`) 그 예약 시각은 바로 실행되지 않습니다(`due`가 일찍 돌아감). `entry.next`는 그대로이므로 실행이 끝난 뒤 시계가 깨어날 때 처리되는 것으로 읽힙니다 [코드 추론].
- README는 예약 실행이 Loupist가 열려 있는 동안 로컬에서 돈다고 설명합니다 [확인: `README.md`]. 앱이 꺼져 있던 동안 지난 예약을 보충해 실행하는 코드는 보지 못했습니다(`restore`는 `nextTime(p, 지금)`으로 다음 시각을 새로 계산) [미확인].

근거:
- `src/main/loupist/program-schedule.ts`
- `src/main/loupist/program-runtime.ts`
- `src/shared/automations/scheduling/automation-schedule-occurrences.ts`
- `src/shared/automations/scheduling/automation-schedule-parsing.ts`
- `README.md`

## 6. 렌더러

`src/renderer/src/components/automations/` 안 다섯 파일입니다 [확인: 파일 존재. 역할은 이름·번역 키로 판단 [코드 추론]].

| 파일 | 역할 |
| --- | --- |
| `LocalPrograms.tsx` | "My code" 목록 화면의 틀(제목, 힌트, 추가 버튼, 빈 상태, 검색). 번역 키 `investment.programs.title`, `.hint`, `.add`, `.empty`, `.searchEmpty`, `.missing` |
| `LocalProgramRow.tsx` | 프로그램 한 줄: 상태, 다음 실행(`next`)·마지막 실행(`last`)·종료 코드, 다시 시작·한 번 실행·로그·"에이전트에게 묻기". `window.api`로 `programs(...)` 호출 |
| `ProgramForm.tsx` | 정의 입력 폼: 이름, 종류, 모드, 스케줄, 명령, 인자, 작업 폴더, 안전 안내(`investment.programs.safety`), 저장 |
| `ProgramControls.tsx` | 시작·정지·자동 시작 제어와 오류 문구(취소됨, 포커스 필요 `focusRequired`, 파일 필요 `fileRequired`, 변경됨 `changed`). `window.api`로 `programs(...)` 호출 |
| `ProgramTargets.tsx` | 연결(차트·Portfolio) 선택·저장(`investment.programs.links`, `.saveLinks`). `window.api`로 목록을 읽음 |

- 상태 갱신: 메인이 `notify({ workspace, domain: 'programs' })`를 보내면(`desktop-programs.ts`의 `changed`) 렌더러가 목록을 다시 읽는 것으로 읽힙니다(01 문서 7절의 `loupist:changed`) [코드 추론: 화면 쪽 구독 코드는 읽지 않음].
- 목록·라벨 조회용 IPC: `loupist:programWorkspaces`(프로그램이 있는 워크스페이스, 접근 가능한 것만), `loupist:programListings`(차트 연결 선택지용 관심 목록 항목) [확인].
- Native Chat 쪽 연결: 에이전트가 답에 `loupist:programs/<uuid>` 링크를 넣으면 `NativeChatProgramCards.tsx`가 프로그램 카드를 붙입니다(10 문서 5-4절) [확인].
- 화면 흐름의 세부(검색, 필터, 폼 검증)는 읽지 않았습니다 [미확인].

근거:
- `src/renderer/src/components/automations/LocalPrograms.tsx`
- `src/renderer/src/components/automations/LocalProgramRow.tsx`
- `src/renderer/src/components/automations/ProgramForm.tsx`
- `src/renderer/src/components/automations/ProgramControls.tsx`
- `src/renderer/src/components/automations/ProgramTargets.tsx`
- `src/renderer/src/components/native-chat/NativeChatProgramCards.tsx`
- `src/main/loupist/desktop-programs.ts`
- `src/preload/api/knowledge-bridge.ts`

## 근거 경로

- `README.md`
- `src/cli/specs/loupist.ts`
- `src/main/loupist/desktop-charts.ts`
- `src/main/loupist/desktop-controls.ts`
- `src/main/loupist/desktop-programs.ts`
- `src/main/loupist/program-inputs.ts`
- `src/main/loupist/program-process.ts`
- `src/main/loupist/program-runtime.ts`
- `src/main/loupist/program-schedule.ts`
- `src/main/loupist/program-view.ts`
- `src/main/loupist/programs.ts`
- `src/main/loupist/storage/table-schema.ts`
- `src/main/windows/windows-job-object.ts`
- `src/main/windows/windows-job-suspended-child.ts`
- `src/packages/process-host/package.json`
- `src/preload/api/knowledge-bridge.ts`
- `src/renderer/src/components/automations/LocalProgramRow.tsx`
- `src/renderer/src/components/automations/LocalPrograms.tsx`
- `src/renderer/src/components/automations/ProgramControls.tsx`
- `src/renderer/src/components/automations/ProgramForm.tsx`
- `src/renderer/src/components/automations/ProgramTargets.tsx`
- `src/renderer/src/components/native-chat/NativeChatProgramCards.tsx`
- `src/renderer/src/i18n/locales/en.json`
- `src/shared/automations/scheduling/automation-schedule-occurrences.ts`
- `src/shared/automations/scheduling/automation-schedule-parsing.ts`
- `src/shared/crash-reporting/crash-report-redaction.ts`
- `src/shared/rpc-contract/program-params.ts`
- `src/shared/shell-args.ts`
- `src/shared/shell/launch/cli-runtime-pairing-inputs.ts`
