# 03. 포크 운영과 문서 브랜치 갱신

> 설명 기준 커밋: `77208aa3fa` (2026-12-17 커밋) · 작성일: 2026-12-17
> 이 문서는 개발자용 구조 설명입니다. 경로는 저장소 루트 기준이며 줄 번호는 쓰지 않습니다.
> 표기: [확인] 코드를 직접 읽어 확인 · [코드 추론] 이름·구조·임포트로 판단 · [미확인] 확인 못 함

오너가 매일 쓰는 git 흐름을 정리한 문서입니다. 원격 세 개(원본 Loupist, 오너 포크, Orca)가 섞이기 쉬워서 먼저 [README](./README.md) 4절의 "upstream의 세 가지 뜻"을 읽어 두세요. 이 문서에서 저장소 밖의 설정(Orca 자동화, 오너 컴퓨터의 git 설정)은 읽은 시점(2026-12-17)의 값이며, 바뀌었으면 이 문서도 바뀌어야 합니다.

## 1. 원격 구성

값은 이 저장소의 git 설정에서 읽었습니다. 설정 파일은 `.git/config`이고, 로컬 저장소와 문서 worktree가 같은 설정을 공유합니다 [확인: `git remote -v`, `git config`].

| 항목 | 값 |
| --- | --- |
| `origin` | `https://github.com/kylelucky/loupist.git` (오너 포크) |
| `upstream` | `https://github.com/loupistai/loupist.git` (원본 Loupist) |
| 로컬 `main`의 추적 대상 | `branch.main.remote=upstream`, `branch.main.merge=refs/heads/main` |
| push 기본 원격 | `remote.pushdefault=origin` |
| 병합 방식 | `pull.rebase=false` (`git pull`이 rebase가 아니라 병합) |
| 부분 복제 | 두 원격 모두 `promisor=true`, `partialclonefilter=blob:none` |
| 줄바꿈 | `core.autocrlf=true` (Git for Windows 시스템 설정 `C:/Program Files/Git/etc/gitconfig`) |
| 훅 | `core.hooksPath` 비어 있음 |
| 커밋 이름·메일 | `user.name`, `user.email` 비어 있음 (로컬·전역·시스템 모두) |

- 부분 복제라서 `git fetch`는 가볍지만, 오래된 커밋의 파일 내용을 읽거나 `git log -p`를 하면 그때 네트워크로 내려받습니다. 기준 커밋의 파일은 이미 로컬에 있습니다(같은 커밋에서 worktree를 만들 때 추가 다운로드가 거의 없음).
- 커밋 이름·메일이 비어 있어서 그대로 커밋하면 실패합니다. 설정을 바꾸지 않고 커밋마다 `-c user.name=... -c user.email=...`로 넘깁니다. 이 문서 브랜치의 커밋은 `kylelucky`와 GitHub 공개용 주소 `228635589+kylelucky@users.noreply.github.com`을 썼습니다(포크가 공개 저장소라 실제 메일을 남기지 않기 위함).
- 문서 브랜치 docs/ko는 로컬 `main`에서 만들었으므로 처음에는 추적 대상이 없고, `git push -u origin docs/ko` 뒤에 `origin/docs/ko`를 추적합니다.

근거: git 설정(저장소 밖). 저장소 안 근거는 없음

## 2. 매일 자동 동기화

매일 오전 9시에 Orca 자동화 "loupist 포크 매일 동기화"가 돕니다. 정의는 저장소 밖(Orca 앱 안)에 있고, 이 문서에는 하는 일만 옮겼습니다 [확인: `orca automations show`로 2026-12-17에 읽음. 자동화 ID는 적지 않음].

1. `gh repo sync kylelucky/loupist --branch main`으로 오너 포크의 `main`을 원본 Loupist의 `main`에 맞춥니다. `--force`는 쓰지 않습니다. 포크 `main`에 원본에 없는 커밋이 있어서 맞출 수 없으면 아무것도 바꾸지 않고 보고합니다.
2. 로컬 복사본 `C:\Users\yjwks\loupist`에서 `git fetch upstream`과 `git fetch origin`을 합니다. 현재 브랜치가 `main`이고 작업 트리가 깨끗할 때만 `git merge --ff-only upstream/main`으로 로컬 `main`을 앞당깁니다. 다른 브랜치이거나 변경 사항이 있으면 fetch만 하고 건드리지 않습니다.
3. 새 원본 커밋이 없으면 최종 메시지는 `NO_REPLY` 하나입니다. 있었으면 커밋 수, 주요 제목 몇 줄, 포크와 로컬 반영 결과를 짧게 보고합니다. 실패하면 무엇이 왜 실패했는지와 오너가 할 일을 보고합니다.

이 자동화가 전제하는 것과 결과:
- 오너 포크의 `main`에 오너 커밋이 들어가면 1단계가 맞출 수 없어서 멈춥니다. 문서 커밋을 `main`에 넣지 않고 docs/ko 브랜치에만 두는 이유입니다.
- `C:\Users\yjwks\loupist`에서 다른 브랜치를 체크아웃하거나 파일을 바꿔 두면 2단계가 fetch만 하고 로컬 `main`을 앞당기지 않습니다. 이 폴더를 `main` 전용으로 깨끗하게 두는 이유입니다(3절).
- 이 자동화는 문서 브랜치를 갱신하지 않습니다. 새 원본 커밋이 문서 근거 경로에 닿았는지는 5절 절차로 직접 확인합니다.

근거: Orca 자동화 정의(저장소 밖)

## 3. 폴더 두 개 규칙

| 폴더 | 브랜치 | 하는 일 | 하지 않는 일 |
| --- | --- | --- | --- |
| `C:\Users\yjwks\loupist` | `main` 전용, 항상 깨끗하게 | 읽기, `git fetch`, 수동 업데이트(4절), `git worktree add`(문서 폴더를 만들 때 한 번) | 브랜치 전환, 커밋, 파일 쓰기, `pnpm` 실행, 문서 작업 |
| `C:\Users\yjwks\loupist-docs` | docs/ko 전용 (git worktree) | 문서 편집, 커밋, push, `main`을 병합해 갱신(5절) | docs/ko 밖의 파일 수정, 빌드·테스트·앱 실행, `pnpm`·`npm`·`node`로 저장소 스크립트 실행, `upstream`으로 push, `--force`, PR 만들기, `main` push |

- 한 브랜치를 두 폴더에서 동시에 체크아웃할 수 없습니다. `main`이 `C:\Users\yjwks\loupist`에 체크아웃되어 있어서 문서 폴더에서 `git switch main`은 git이 거부합니다. 그래서 한 폴더에서 `main`과 docs/ko를 오가는 흐름은 쓰지 않습니다 [미확인: 계획 단계에서 확인한 git의 동작이며 이번에 다시 시도하지 않음].
- 현재 두 폴더 구성은 `git worktree list`로 확인합니다. 출력에 `loupist [main]`과 `loupist-docs [docs/ko]` 두 줄이 있어야 합니다.
- `git worktree add -b docs/ko C:/Users/yjwks/loupist-docs main`은 `.git/worktrees/` 메타데이터만 만들고 `main` 폴더의 작업 트리를 바꾸지 않아서, 9시 자동화의 "main이고 깨끗함" 조건을 깨지 않습니다 [미확인: 계획 단계에서 확인했고 이번에 다시 보지 않음. `git worktree add` 뒤 `main` 폴더의 `git status --porcelain`이 비어 있는 것은 확인함].

### 3-1. 문서를 새 폴더에만 두는 이유

원본이 자주 고치는 파일을 건드리지 않고 새 경로에 새 파일만 더하면 원본 업데이트를 병합해도 충돌이 거의 없습니다. 최근 60일(2026-10-18 이후)의 수정 횟수는 `AGENTS.md` 51회, `README.md` 36회, `.github/CONTRIBUTING.md` 37회, `docs/development.md` 14회입니다 [확인: `git log --since=2026-10-18`. 이력에 Orca 쪽 커밋이 섞여 있음].

| 피할 곳 | 이유 |
| --- | --- |
| `docs/readme/` | `config/scripts/static-analysis/repository-layout/check-readme-local-links.mjs`가 이 폴더의 `.md`를 번역 README로 보고 링크를 검사함 [확인] |
| `docs/site/` | Orca 문서 사이트(패키지 `@orca/docs`). 자주 바뀜 [확인: 패키지 이름. 변경 빈도는 계획 단계의 판단] |
| `docs/reference/` | 플러그인 문서(`plugin-*.md` 파일들) [코드 추론: 파일 이름] |
| 저장소 루트 직속 | `.github/scripts/check-root-directory-entries.mjs`가 루트 새 항목을 막는 검사. 다만 `.github/`, `config/`, `package.json`에서 이 스크립트를 부르는 곳은 찾지 못함 [확인: `git grep` 결과 없음] |

- 서식 도구: `package.json`에 `lint-staged` 설정과 `.husky/pre-commit`(`lint-staged --quiet`)이 있지만 `prepare` 스크립트가 없고 `core.hooksPath`도 비어 있어 훅이 자동으로 걸리지 않습니다 [확인]. 그래서 문서는 서식 도구 없이 아래 규칙을 손으로 지킵니다: UTF-8(BOM 없음), 파일 끝 개행 하나, 제목은 `#` 하나로 시작하고 절은 `##`, 소절은 `###`, 한국어 문장 중간에 줄을 바꾸지 않음, 경로·명령·식별자는 백틱.
- `.gitignore`의 docs 폴더 규칙(패턴 docs/**): 이 저장소의 `.gitignore`는 `docs/` 아래를 기본으로 무시하고 일부 폴더(`docs/site/`, `docs/assets/`, `docs/readme/`, `docs/bug-reproductions/`, `docs/styleguide/`, `docs/agents-md-refs/`, `docs/connectors/`와 몇 개 파일)만 예외로 풉니다 [확인]. docs/ko는 예외 목록에 없어서 새 파일은 `git status`에 나오지 않고 평범한 `git add`는 "무시된 경로"라며 거부됩니다 [확인: `git check-ignore -v`가 이 규칙을 가리킴]. 새 문서 파일은 파일을 지정해 `git add -f docs/ko/<파일>`로 추가해야 하고, 한 번 추가된 파일의 수정은 평소처럼 `git add`로 됩니다. `git status`에는 새(무시된) 파일이 나오지 않으므로 목록은 `git ls-files docs/ko`로 확인하세요. `.gitignore`는 docs/ko 밖의 파일이라 고치지 않습니다.

근거:
- `.gitignore`
- `.husky/pre-commit`
- `package.json`
- `config/scripts/static-analysis/repository-layout/check-readme-local-links.mjs`
- `.github/scripts/check-root-directory-entries.mjs`
- `docs/site/package.json`
- `docs/reference/plugin-authoring.md`
- `AGENTS.md`
- `README.md`
- `.github/CONTRIBUTING.md`
- `docs/development.md`

## 4. 원본 업데이트를 수동으로 받기

09시 자동화를 기다리지 않고 지금 받고 싶을 때입니다. 모두 `C:\Users\yjwks\loupist`에서 합니다.

```bash
git -C C:/Users/yjwks/loupist status --porcelain          # 출력이 없어야 함
git -C C:/Users/yjwks/loupist branch --show-current       # main 이어야 함
git -C C:/Users/yjwks/loupist fetch upstream
git -C C:/Users/yjwks/loupist merge --ff-only upstream/main   # 갈라졌다면 중단하고 원인 확인
gh repo sync kylelucky/loupist --branch main              # 오너 포크 main 맞춤. --force는 쓰지 않음
```

- 전제는 "`main`에는 오너가 커밋하지 않는다"입니다. `main`이 원본 Loupist의 거울이면 업데이트가 항상 빨리감기(ff)로 끝납니다.
- 포크 `main`을 올리는 일은 `gh repo sync`가 하므로 `git push origin main`은 쓰지 않습니다.
- 이 단계는 로컬 `main`과 포크 `main`만 바꿉니다. 문서 브랜치는 5절에서 따로 갱신합니다.

근거: 해당 없음(git 명령 절차. 자동화 정의는 2절)

## 5. 문서 브랜치 갱신

언제: 09시 자동화 보고(또는 4절)에서 새 원본 커밋이 들어왔고, 그 변경이 문서의 근거 경로에 닿았는지 확인해야 할 때입니다. 모든 명령은 `C:/Users/yjwks/loupist-docs` 안에서만 실행합니다.

```bash
D=C:/Users/yjwks/loupist-docs
git -C $D status --porcelain                         # 비어 있어야 함
OLD=$(grep -m1 -oE '설명 기준 커밋: `[0-9a-f]+`' $D/docs/ko/README.md | grep -oE '[0-9a-f]{7,}')

# 1) 최신 원본 가져오기 (refs는 두 폴더가 공유하므로 어디서 fetch해도 같음)
git -C $D fetch upstream
git -C $D rev-parse main upstream/main               # 두 해시가 같으면 main, 다르면 upstream/main을 병합 대상으로
NEW=$(git -C $D rev-parse --short=10 main)           # 해시가 다르면 upstream/main으로 바꿔 씀

# 2) 문서 근거 경로 중 바뀐 것만 보기 (문서에 백틱으로 적힌 경로를 그대로 뽑아 PATHS로 씀)
mapfile -t PATHS < <(grep -ohE '`[^` ]+`' $D/docs/ko/*.md | tr -d '`\r' \
  | grep -E '^(src|crates|native|config|docs|skills|tests|resources|mobile|cloud|examples|\.github|\.husky)/|^(package\.json|pnpm-workspace\.yaml|electron\.vite\.config\.ts|orca\.yaml|README\.md|AGENTS\.md|components\.json|\.gitignore)$' \
  | grep -vE '[*{}<>]|^docs/ko' | sed 's#/$##' | sort -u)
echo "근거 경로 ${#PATHS[@]}개"
git -C $D diff --stat -M $OLD $NEW -- "${PATHS[@]}"
git -C $D diff --name-status -M $OLD $NEW -- "${PATHS[@]}"   # 이름 바뀜(R)·삭제(D) 확인

# 3) 병합 (docs/ko 밖을 고친 적이 없으므로 충돌이 없어야 함)
git -C $D -c user.name=kylelucky -c user.email=228635589+kylelucky@users.noreply.github.com \
  merge --no-ff --no-edit main                       # 1)에서 해시가 달랐다면 upstream/main
```

4. 문서 안 경로가 새 커밋에 다 있는지 점검합니다(`B=$NEW`로 실행). `MISSING`이 나오면 그 경로를 고칩니다. docs/ko로 시작하는 결과는 기준 커밋에 없으므로 무시합니다.

```bash
B=$NEW
grep -ohE '`[^` ]+`' $D/docs/ko/*.md | tr -d '`' \
  | grep -E '^(src|crates|native|config|docs|skills|tests|resources|mobile|cloud|examples|\.github|\.husky)/|^(package\.json|pnpm-workspace\.yaml|electron\.vite\.config\.ts|orca\.yaml|README\.md|AGENTS\.md|components\.json|\.gitignore)$' \
  | grep -vE '[*{}<>]' | sort -u \
  | while read -r p; do git -C $D cat-file -e "$B:${p%/}" 2>/dev/null || echo "MISSING $p"; done
```

5. 영향받은 절만 다시 읽고 고칩니다.
   - 2)에서 바뀐 파일을 근거로 삼는 절을 찾습니다. 각 문서 맨 끝 `## 근거 경로` 목록과 각 절 끝 `근거:` 목록이 그 지도입니다.
   - 4)에서 `MISSING`이 나온 경로를 고칩니다.
   - 문서를 고쳤든 안 고쳤든 모든 문서의 머리말 기준 커밋과 작성일을 한 번에 맞춥니다. 근거 경로가 diff에 나오지 않은 문서는 내용이 새 커밋에서도 그대로 맞으므로 머리말만 올립니다. 기준 커밋은 항상 모든 문서에서 같아야 합니다.

```bash
NEWDATE=$(git -C $D show -s --format=%cs $NEW)
TODAY=$(date +%F)
for f in $D/docs/ko/*.md; do
  sed -i -E "s/설명 기준 커밋: \`[0-9a-f]+\` \([0-9-]+ 커밋\) · 작성일: [0-9-]+/설명 기준 커밋: \`$NEW\` ($NEWDATE 커밋) · 작성일: $TODAY/" "$f"
done
# 확인: 출력이 없어야 함 (머리말이 모두 같은 기준 커밋)
for f in $D/docs/ko/*.md; do head -5 "$f" | grep -q "설명 기준 커밋: \`$NEW\`" || echo "NO HEADER $f"; done
# 줄 번호 인용이 없는지: 출력이 없어야 함
grep -nE '#L[0-9]+|\.(ts|tsx|js|mjs|cjs|rs|json|md|yml|yaml|c|swift):[0-9]+' $D/docs/ko/*.md
```

6. 커밋하고 push합니다. 새 문서 파일을 더했다면 `git add -f`로 파일을 지정해 추가해야 합니다(3-1절의 `.gitignore` 규칙).

```bash
git -C $D add -u docs/ko   # 이미 추적 중인 문서의 수정은 모두 올림(머리말만 바뀐 문서 포함). 새 파일만 git add -f
git -C $D -c user.name=kylelucky -c user.email=228635589+kylelucky@users.noreply.github.com \
  commit -m "docs(ko): refresh for upstream $NEW"
git -C $D push
```

- 병합에서 충돌이 나면 누군가 docs/ko 밖을 고쳤다는 뜻입니다. `git merge --abort`로 되돌리고 오너에게 보고하며, 임의로 해결하지 않습니다.
- 2)에서 근거 경로에 변경이 없으면 병합만 하고 머리말은 그대로 둡니다(커밋은 병합 커밋 하나).
- `C:\Users\yjwks\loupist`에서는 이 절차의 어떤 명령도 실행하지 않습니다.
- `PATHS`는 문서에 백틱으로 적힌 근거 경로에서 뽑으므로 새 문서의 근거 경로도 자동으로 들어갑니다. 대신 근거 경로는 와일드카드·중괄호 없는 완전한 경로로 적어야 하고(폴더는 끝에 `/`), 백틱을 빠뜨리면 diff 대상에서 빠집니다. 이 목록이 비어 있거나 diff가 에러를 내면 먼저 `echo ${#PATHS[@]}`로 개수를 보세요(기준 커밋에서는 272개였음).

근거:
- 이 브랜치의 docs/ko 폴더 README 머리말 형식(저장소 밖의 새 파일이라 경로 점검 대상 아님)
- `README.md`
- `package.json`
- `orca.yaml`
- `docs/development.md`
- `docs/agents-md-refs/upstream-sync.md`
- `config/scripts/git/upstream/loupist-sync.mjs`

## 6. 쓰지 않는 것

`pnpm upstream:plan`과 `docs/agents-md-refs/upstream-sync.md`는 오너 흐름에 쓰지 않습니다.

- `pnpm upstream:plan`은 `package.json`의 스크립트로 `node config/scripts/git/upstream/loupist-sync.mjs`를 실행합니다 [확인].
- 이 스크립트는 `--base`(기본값 `HEAD`)와 `--upstream`(기본값 `refs/remotes/upstream/main`)을 받아 공통 조상, 들어오는 커밋 수, 양쪽에서 바뀐 경로 목록을 출력합니다. `--verify`를 주면 병합 대상과 제품 정체성이 지켜졌는지 확인합니다: 보호 경로(`.github/workflows`, `src/shared/app-lifecycle/identity/loupist-product.json`, 아이콘, `LICENSE`) 변경 여부, `package.json`의 이름·버전·`bin` 등 필드, electron-builder 설정의 앱 ID·실행 파일 이름·publish 비활성 [확인: 스크립트를 읽음].
- `docs/agents-md-refs/upstream-sync.md`는 "upstream의 fetch URL이 `stablyai/orca`여야 한다"는 전제로 Orca를 Loupist에 합치는 메인테이너 절차를 설명합니다 [확인].
- 오너 환경의 `upstream`은 `stablyai/orca`가 아니라 원본 Loupist(`loupistai/loupist`)입니다(1절). 도구와 문서가 가정한 원격과 달라서 오너가 이 도구를 쓸 이유가 없습니다. 이 문서 묶음을 쓰면서 `pnpm`·`node`를 실행하지 않았으므로 실행 결과는 적지 않습니다.
- Orca를 합치는 일은 원본 Loupist 쪽에서 하며 이력에서 확인됩니다(`Merge Item 211 upstream sync into Loupist with the Item 210 workspace` 등). 오너는 원본 Loupist의 `main`만 따라가면 됩니다.

근거:
- `package.json`
- `config/scripts/git/upstream/loupist-sync.mjs`
- `docs/agents-md-refs/upstream-sync.md`
- `AGENTS.md`

## 7. 포크에서 CI가 안 도는 이유

워크플로 세 개에는 각각 작업(job)이 하나뿐이고, 그 작업에 `github.repository == 'loupistai/loupist'` 조건이 걸려 있어서 오너 포크(`kylelucky/loupist`)에서는 작업이 건너뛰어집니다 [확인: `jobs` 목록과 `if` 줄]. 세부 조건은 워크플로마다 다릅니다.

| 워크플로 | 파일 | 트리거 | 작업 조건 |
| --- | --- | --- | --- |
| Loupist CI | `.github/workflows/ci.yml` | `main` 브랜치 push와 `main` 대상 pull request | `github.repository == 'loupistai/loupist'` |
| Loupist macOS arm64 | `.github/workflows/macos-release.yml` | 수동 실행(`workflow_dispatch`)만 | `loupistai/loupist` 저장소이고 ref가 `refs/tags/v`로 시작 |
| Loupist Windows x64 | `.github/workflows/windows-release.yml` | 수동 실행(`workflow_dispatch`)만 | `loupistai/loupist` 저장소이고 ref가 `refs/heads/main`이거나 `refs/tags/v`로 시작 |

- 포크에서 설치 파일을 자동으로 받을 수 없습니다. 공식 설치 파일(`README.md`의 다운로드 표)을 쓰거나 로컬에서 직접 빌드해야 합니다. 로컬 빌드는 P3의 `21-windows-dev.md`에서 다룹니다.
- 문서 브랜치 docs/ko는 `main`이 아니라서 `ci.yml`의 push 트리거에도 걸리지 않습니다 [확인: `on.push.branches`가 `main`뿐].
- CI가 검사하는 내용(`ci.yml`의 단계)은 앞부분만 읽었고(`pnpm install --frozen-lockfile`, `pnpm tc:node`, `pnpm tc:web`) 나머지는 읽지 않았습니다 [미확인].

근거:
- `.github/workflows/ci.yml`
- `.github/workflows/macos-release.yml`
- `.github/workflows/windows-release.yml`
- `README.md`

## 근거 경로

- `README.md`
- `AGENTS.md`
- `package.json`
- `orca.yaml`
- `.gitignore`
- `.husky/pre-commit`
- `.github/CONTRIBUTING.md`
- `.github/scripts/check-root-directory-entries.mjs`
- `.github/workflows/ci.yml`
- `.github/workflows/macos-release.yml`
- `.github/workflows/windows-release.yml`
- `config/scripts/git/upstream/loupist-sync.mjs`
- `config/scripts/static-analysis/repository-layout/check-readme-local-links.mjs`
- `docs/development.md`
- `docs/agents-md-refs/upstream-sync.md`
- `docs/reference/plugin-authoring.md`
- `docs/site/package.json`
- `src/shared/app-lifecycle/identity/loupist-product.json`
