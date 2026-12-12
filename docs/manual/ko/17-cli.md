# tome 명령어 (CLI)

이 장은 터미널에서 `tome` 명령으로 Tome 의 노트, 파일, 칸반 보드, 워크플로우 등을 다루는 방법을 설명합니다.

`tome` 명령은 사람이 터미널에서 쓸 수도 있고, AI 에이전트가 쓸 수도 있습니다. 이 장의 예시에 나오는 이름과 id 는 모두 지어낸 것입니다.

## 설치하기

1. Tome 을 엽니다.
2. 메뉴 막대에서 **Tome** > **CLI 명령어 설치** 를 고릅니다.
3. 설치가 끝났다는 알림이 나오면 터미널을 다시 엽니다.
4. 터미널에서 `tome --version` 을 실행해 버전이 나오는지 확인합니다.

지우려면 **Tome** > **CLI 명령어 제거** 를 고릅니다. 이 메뉴는 macOS 앱 메뉴에 있습니다.

앱 안에서도 설명을 볼 수 있습니다. **도움말** 메뉴의 **CLI 가이드** 와 **CLI 레퍼런스** 를 고릅니다.

## 기본 사용법

```sh
tome .                      # 지금 폴더를 프로젝트로 엽니다
tome ~/work/sample-site     # 그 폴더를 프로젝트로 엽니다
tome --help                 # 명령 목록을 봅니다
tome notes create --help    # 명령 하나의 자세한 설명을 봅니다
tome --version              # 버전을 봅니다
```

- `tome <폴더>` 는 그 폴더를 실행 중인 Tome 에서 프로젝트로 엽니다. 그 프로젝트가 이미 열린 창이 있으면 그 창이 앞으로 나옵니다.
- 폴더 이름이 명령 이름과 같으면 `tome ./notes` 처럼 앞에 `./` 를 붙입니다.
- 모든 명령에 `-h`, `--help` 가 있습니다. 설명, 예시, 주의할 점이 나옵니다.

### 프로젝트 고르기 `-p`

대부분의 명령은 지금 폴더의 프로젝트를 다룹니다. 다른 프로젝트를 다루려면 `-p` 나 `--project` 를 씁니다. 이 옵션은 반드시 명령 이름 **앞에** 씁니다.

```sh
tome -p ~/work/sample-site notes list     # 됩니다
tome notes list -p ~/work/sample-site     # 오류가 납니다
```

### 출력 형식

결과는 JSON 으로 나옵니다. 오류도 JSON 으로 나오고, 종료 코드는 1입니다. 그래서 `jq` 같은 도구로 이어서 쓰기 좋습니다.

다음 명령은 JSON 이 아니라 일반 글자로 나옵니다. 이 결과는 `jq` 에 넘기지 않습니다.

- `notes read --raw`
- `notes section`
- `mindmap outline`
- `--json` 없이 쓴 `kanban board execute`
- `kanban board instructions get`, `kanban column instructions get`

### 앱이 켜져 있어야 하는 명령

대부분의 명령은 Tome 이 실행 중이어야 합니다. 꺼져 있으면 "Tome is not running" 오류가 납니다.

다음 명령은 Tome 이 꺼져 있어도 됩니다.

- `files`, `projects`, `init`, `search`, `review`, `command`
- `doc create --as md`
- `notes html-guide`, `notes sdoc-guide`
- `ai list`, `ai read`

## 노트 — `tome notes`

프로젝트의 노트를 읽고 쓰고 고칩니다. 노트는 id 로 다룹니다. id 는 `notes list` 로 얻습니다.

```sh
tome notes list
tome notes list --group 3f2a-sample-group
tome notes read 9c1e-sample-note
tome notes read 9c1e-sample-note --raw > meeting.md
tome notes create --title "회의록" --content "# 안건"
cat draft.md | tome notes create --title "초안" --stdin
tome notes update 9c1e-sample-note --title "새 제목"
tome notes delete 9c1e-sample-note
```

| 명령 | 하는 일 | 주요 옵션 |
| --- | --- | --- |
| `list` | 노트 목록을 봅니다. | `--group <그룹 id>` |
| `read <id>` | 노트 하나를 봅니다. | `--raw` 본문만 일반 글자로 |
| `create` | 새 노트를 만듭니다. | `--title`(필수), `--content`, `--stdin`, `--mode` |
| `update <id>` | 제목이나 본문 전체를 바꿉니다. | `--title`, `--content`, `--stdin` |
| `delete <id>` | 노트를 지웁니다. 묻지 않고 바로 지웁니다. | |
| `assign-group <id>` | 노트를 그룹에 넣거나 뺍니다. | `--group <그룹 id>`, 생략하면 그룹에서 뺍니다 |

- `--mode` 는 `markdown`(기본), `code`, `html`, `mindmap`, `sdoc` 중 하나입니다. 모드는 만들 때만 정할 수 있습니다.
- `code` 모드로 만든 노트는 계정 서버에 올라가지 않고 이 기기에만 남습니다.
- `--content` 와 `--stdin` 을 함께 주면 `--stdin` 이 쓰입니다.
- `update --content` 는 본문 전체를 바꿉니다. 일부만 고치려면 `patch` 를 씁니다.

### 본문 일부만 다루기

긴 노트에서 필요한 부분만 읽고 고칠 때 씁니다. 마크다운 노트에서 씁니다.

```sh
tome notes meta 9c1e-sample-note
tome notes toc 9c1e-sample-note
tome notes section 9c1e-sample-note --heading "할 일"
tome notes section 9c1e-sample-note --line-range 12:24
tome notes patch 9c1e-sample-note --heading "할 일" --content "## 할 일
- [ ] 자료 정리"
tome notes patch 9c1e-sample-note --append --content "추가 메모"
tome notes tasks 9c1e-sample-note
tome notes task-toggle 9c1e-sample-note --line 14 --status done
```

| 명령 | 하는 일 |
| --- | --- |
| `meta <id>` | 크기, 줄 수, 제목 수, 할 일 수 같은 요약을 봅니다. |
| `toc <id>` | 제목 목록과 줄 번호를 봅니다. |
| `section <id>` | 한 부분만 봅니다. `--heading` 이나 `--line-range` 중 하나를 씁니다. |
| `patch <id>` | 한 부분만 바꿉니다. `--heading`, `--line-range`, `--append`, `--prepend` 중 하나와 `--content` 나 `--stdin` 을 씁니다. |
| `tasks <id>` | 체크박스 목록을 봅니다. |
| `task-toggle <id>` | 체크박스 하나를 바꿉니다. `--line`(필수), `--status open` 또는 `done` |
| `answers <id>` | sdoc 노트의 질문에 단 답을 봅니다. |
| `html-guide` | HTML 노트 작성 안내를 봅니다. |
| `sdoc-guide` | sdoc 노트 작성 안내를 봅니다. |

- `--heading` 에는 `#` 없이 제목 글자만 씁니다. 대소문자까지 정확히 같아야 합니다.
- `--line-range` 는 `시작:끝` 으로 씁니다. 줄 번호는 1부터 셉니다.
- `patch --heading` 은 제목 줄까지 바꿉니다. 새 내용에 제목 줄을 다시 넣어야 제목이 남습니다.
- HTML 이나 sdoc 노트를 만들기 전에는 `html-guide`, `sdoc-guide` 를 먼저 읽습니다.

## 마인드맵 — `tome mindmap`

마인드맵 노트를 다룹니다. 마인드맵은 `notes` 명령으로 고치지 않고 이 명령으로 고칩니다.

```sh
tome mindmap create --title "여행 계획"
tome mindmap create --stdin < plan-outline.md
tome mindmap outline 7b2d-sample-map
tome mindmap outline 7b2d-sample-map --format opml > plan.opml
tome mindmap nodes 7b2d-sample-map
tome mindmap add 7b2d-sample-map --parent "여행 계획" --topic "숙소"
tome mindmap rename 7b2d-sample-map --node "숙소" --topic "숙소 예약"
tome mindmap move 7b2d-sample-map --node n5 --parent n2
tome mindmap remove 7b2d-sample-map --node n5
tome mindmap task-toggle 7b2d-sample-map --node "숙소 예약" --status done
```

| 명령 | 하는 일 | 주요 옵션 |
| --- | --- | --- |
| `outline <id>` | 마인드맵을 개요 글로 봅니다. | `--format markdown`(기본) 또는 `opml` |
| `nodes <id>` | 모든 노드의 id 와 내용을 봅니다. | |
| `create` | 새 마인드맵을 만듭니다. | `--title`, 또는 개요 글을 `--content`·`--stdin` 으로, `--format` |
| `replace <id>` | 마인드맵 전체를 개요 글로 바꿉니다. | `--content`, `--stdin`, `--format`, `--allow-shrink` |
| `add <id>` | 노드를 하나 더합니다. | `--parent`, `--topic` (둘 다 필수) |
| `rename <id>` | 노드 내용을 바꿉니다. | `--node`, `--topic` (둘 다 필수) |
| `move <id>` | 노드를 다른 노드 아래로 옮깁니다. | `--node`, `--parent` (둘 다 필수) |
| `remove <id>` | 노드와 그 아래를 모두 지웁니다. | `--node` (필수) |
| `tasks <id>` | 할 일 노드와 진행 상황을 봅니다. | |
| `task-toggle <id>` | 노드의 체크박스를 바꿉니다. | `--node`(필수), `--status open`·`done`·`none` |
| `meta <id>` | 노드 수, 깊이, 할 일 수 같은 요약을 봅니다. | |

- 노드는 노드 id 나 노드 내용 그대로 가리킬 수 있습니다. 같은 내용의 노드가 둘이면 id 를 씁니다.
- 마인드맵의 제목은 가운데 노드의 내용입니다. 제목을 바꾸려면 가운데 노드를 `rename` 합니다.
- `replace` 로 노드 수가 절반 아래로 줄어들면 거부됩니다. 정말 바꾸려면 `--allow-shrink` 를 붙입니다.
- 가운데 노드는 옮기거나 지울 수 없습니다.

## 그룹 — `tome groups`

노트를 넣는 그룹(폴더)을 다룹니다.

```sh
tome groups list
tome groups add --name "회의" --color "#3a86ff"
tome groups add --name "2026" --parent-id 3f2a-sample-group
tome groups update 3f2a-sample-group --name "정기 회의"
tome groups update 8d4c-sample-group --clear-parent
tome groups delete 8d4c-sample-group
```

| 명령 | 하는 일 | 주요 옵션 |
| --- | --- | --- |
| `list` | 그룹 목록과 id 를 봅니다. | |
| `add` | 그룹을 만듭니다. | `--name`(필수), `--color`, `--icon`, `--parent-id` |
| `update <id>` | 그룹을 바꿉니다. | `--name`, `--color`, `--icon`, `--parent-id`, `--clear-parent` |
| `delete <id>` | 그룹을 지웁니다. 묻지 않고 바로 지웁니다. | |
| `reassert` | 이 기기의 그룹 구조와 노트 위치를 최신으로 다시 알립니다. | `--status` |

- `--color` 를 생략하면 기본 색이, `--icon` 을 생략하면 폴더 이모지가 쓰입니다.
- `reassert` 는 서버에서 노트 정리가 흐트러졌고 이 기기의 정리가 맞을 때 씁니다. 로그인해야 합니다.

## 문서 만들기 — `tome doc`

마크다운 파일이나 노트를 하나 만듭니다.

```sh
tome doc create --as md --path docs/guide.md --content "# 안내"
tome doc create --as md --path docs/guide.md --file draft.md --force
tome doc create --as note --title "회의록" --group-name "회의" --stdin < notes.md
```

- `--as` 는 `md` 나 `note` 중 하나입니다. 꼭 써야 합니다.
- `--as md` 는 프로젝트 폴더 안에 파일을 만듭니다. `--path` 는 프로젝트 기준 경로입니다. 같은 파일이 있으면 `--force` 를 붙여야 덮어씁니다.
- `--as note` 는 마크다운 노트를 만듭니다. `--title` 이 필요합니다. 그룹은 `--group-id` 나 `--group-name` 으로 고릅니다.
- 본문은 `--content`, `--stdin`, `--file` 중 정확히 하나로 줍니다.

## 파일 — `tome files`

Tome 에 등록된 프로젝트 안의 파일을 읽고 씁니다. 경로는 반드시 절대 경로로 씁니다.

```sh
tome files list ~/work/sample-site
tome files list ~/work/sample-site --type image
tome files read ~/work/sample-site/README.md
tome files write ~/work/sample-site/docs/new.md --content "# 새 문서"
tome files update ~/work/sample-site/docs/new.md --stdin < new.md
```

| 명령 | 하는 일 | 주요 옵션 |
| --- | --- | --- |
| `list <폴더>` | 폴더 안의 파일을 모두 봅니다. | `--type image`·`video`·`audio`·`office`·`file` |
| `read <파일>` | 글자 파일을 읽습니다. | |
| `write <파일>` | 새 파일을 만듭니다. 이미 있으면 거부됩니다. | `--content`, `--stdin` |
| `update <파일>` | 있는 파일을 덮어씁니다. | `--content`, `--stdin` |

- 숨김 파일과 `.gitignore` 에 있는 파일은 목록에서 빠집니다.
- `write` 는 상위 폴더를 만들지 않습니다. 폴더가 먼저 있어야 합니다.

## 프로젝트 — `tome projects`, `tome init`

Tome 이 아는 프로젝트 목록을 다룹니다. `files` 와 `search` 는 이 목록에 있는 폴더만 다룹니다.

```sh
tome init                         # 지금 폴더를 프로젝트로 등록합니다
tome init ~/work/sample-site
tome projects list
tome projects add /Users/me/work/sample-api
tome projects delete /Users/me/work/sample-api
```

- `init` 과 `projects add` 는 같은 목록에 폴더를 등록합니다. 앱에서 폴더를 열어도 등록됩니다.
- `init` 은 폴더 안에 아무것도 만들지 않습니다.
- `projects add` 는 절대 경로만 받습니다.
- `projects delete` 는 목록에서만 뺍니다. 폴더와 노트는 지우지 않습니다. 인자로 `projects list` 의 id 나 폴더 경로를 줍니다.

## 찾기 — `tome search`

등록된 프로젝트에서 파일 이름과 프로젝트 이름을 찾습니다.

```sh
tome search config
tome search "TODO" --content --scope files
tome search sample --scope projects --limit 5
```

- 대소문자를 가리지 않고, 글자가 들어 있는지만 봅니다.
- `--scope` 는 `files` 나 `projects` 입니다. 생략하면 둘 다 찾습니다.
- `--content` 를 붙이면 파일 내용까지 찾습니다.
- `--limit` 는 결과 수의 상한입니다. 기본은 20입니다.
- 노트는 찾지 않습니다.

## 파일 열기 — `tome open`

파일을 Tome 의 읽기 전용 탭으로 엽니다.

```sh
tome open README.md
tome open ~/Downloads/diagram.png
```

- 상대 경로도 됩니다. 등록된 프로젝트 밖의 파일도 됩니다.
- 같은 파일을 다시 열면 이미 열린 탭으로 갑니다.
- 폴더는 열 수 없습니다.
- macOS 와 Linux 에서 씁니다.

## 칸반 — `tome kanban`

칸반 보드, 열, 카드를 다룹니다. `board`, `column`, `card` 세 묶음이 있습니다.

### 보드

```sh
tome kanban board list
tome kanban board get b1-sample-board
tome kanban board create --title "출시 준비" --color "#3B82F6"
tome kanban board update b1-sample-board --title "0.3 출시 준비"
tome kanban board template --title "출시 보드 명세"
tome kanban board setup --note 9c1e-sample-note
tome kanban board execute --title "출시 준비"
tome kanban board instructions set b1-sample-board --file board-rules.md
```

| 명령 | 하는 일 |
| --- | --- |
| `list` | 보드 목록을 봅니다. |
| `get <id>` | 보드와 열, 카드를 한꺼번에 봅니다. 열 id 와 카드 id 는 여기서 얻습니다. |
| `create` | 빈 보드를 만듭니다. `--title`(필수), `--icon`, `--color` |
| `update <id>` | 보드의 제목, 아이콘, 색을 바꿉니다. |
| `delete <id>` | 보드와 그 안의 열, 카드를 모두 지웁니다. 묻지 않습니다. |
| `template` | 보드 명세 초안이 담긴 노트를 만듭니다. `--title`(필수), `--board-title`, `--icon`, `--color`, `--group` |
| `setup` | 명세로 보드를 만듭니다. `--note <노트 id>` 나 `--file <파일>` 중 하나 |
| `execute` | 보드의 규칙과 카드를 AI 에게 줄 글 하나로 만듭니다. `--id` 나 `--title` 중 하나, `--json` |
| `instructions get <id>` | 보드의 AI 지침을 봅니다. |
| `instructions set <id>` | 보드의 AI 지침을 바꿉니다. `--content`, `--stdin`, `--file` 중 하나 |
| `instructions clear <id>` | 보드의 AI 지침을 비웁니다. |

명세로 보드를 만들 때는 `template` 로 초안을 만들고, 노트에서 고친 뒤, `setup` 을 실행합니다. `setup` 은 실행할 때마다 새 보드를 만듭니다.

### 열

```sh
tome kanban column add --board b1-sample-board --title "검토"
tome kanban column update c3-sample-column --tone review
tome kanban column upsert --board b1-sample-board --title "완료" --tone done
tome kanban column reorder --board b1-sample-board --order "c1,c2,c3"
```

| 명령 | 하는 일 |
| --- | --- |
| `add` | 보드 오른쪽 끝에 열을 더합니다. `--board`, `--title` (둘 다 필수) |
| `update <id>` | 열의 제목이나 tone 을 바꿉니다. `--title`, `--tone` |
| `delete <id>` | 열과 그 안의 카드를 지웁니다. 묻지 않습니다. |
| `reorder` | 열 순서를 바꿉니다. `--board`, `--order` (둘 다 필수) |
| `upsert` | 같은 제목의 열이 있으면 그 열을, 없으면 새 열을 돌려줍니다. `--board`, `--title`, `--tone` |
| `instructions get`·`set`·`clear <id>` | 열의 AI 지침을 보고 바꾸고 비웁니다. |

tone 은 `default`, `backlog`, `progress`, `review`, `done` 중 하나입니다. `add` 로 만든 열은 늘 `default` 입니다.

### 카드

```sh
tome kanban card add --column c1-sample-column --title "문서 정리" --description "초안 검토"
tome kanban card update k7-sample-card --labels "urgent:high,docs:design" --due-date 2026-12-31
tome kanban card move k7-sample-card --to-column c3-sample-column
tome kanban card set-link k7-sample-card --external-id "https://example.com/page"
tome kanban card find --board b1-sample-board --external-source url --external-id "https://example.com/page"
tome kanban card append-description k7-sample-card --block-id my:summary --content "요약"
tome kanban card ai-request add k7-sample-card --content "요약을 써 주세요"
```

| 명령 | 하는 일 |
| --- | --- |
| `add` | 열 맨 아래에 카드를 더합니다. `--column`, `--title` (둘 다 필수), `--description`, `--stdin` |
| `update <id>` | 카드의 제목, 설명, 라벨, 마감일을 바꿉니다. `--labels`, `--clear-labels`, `--due-date`, `--clear-due-date` |
| `delete <id>` | 카드를 지웁니다. 묻지 않습니다. |
| `move <id>` | 카드를 옮깁니다. `--to-column`(필수), `--before <카드 id>` |
| `find` | 외부 링크로 카드를 찾습니다. `--board`, `--external-source`, `--external-id` (모두 필수) |
| `set-link <id>` | 카드에 외부 링크를 답니다. `--source`, `--external-id`, `--clear` |
| `append-description <id>` | 설명 안의 이름 붙은 구역을 더하거나 바꿉니다. `--block-id`(필수), `--content`, `--stdin` |
| `ai-request list`·`add <카드 id>` | 카드의 AI 요청을 보거나 더합니다. |
| `ai-request update-status`·`update-content`·`delete <요청 id>` | AI 요청의 상태나 내용을 바꾸거나 지웁니다. |

- 라벨은 `이름:tone` 을 쉼표로 이어 씁니다. tone 은 `high`, `med`, `low`, `design`, `bug`, `feature` 중 하나입니다.
- 마감일은 `YYYY-MM-DD` 로 씁니다.
- AI 요청 상태는 `pending`, `in_progress`, `completed`, `cancelled` 중 하나입니다.
- `card add` 에서 `-c` 는 `--column` 입니다. `--content` 가 아닙니다.

## 워크플로우 — `tome workflow`

워크플로우를 만들고, 고치고, 실행합니다.

```sh
tome workflow list
tome workflow get w1-sample-flow
tome workflow catalog
tome workflow create --name "아침 정리"
tome workflow node add --workflow w1-sample-flow --kind output.toast --x 100 --y 80
tome workflow edge add --workflow w1-sample-flow --source-node n-a --source-port out --target-node n-b --target-port in
tome workflow run w1-sample-flow
tome workflow runs list w1-sample-flow
tome workflow runs get r9-sample-run
tome workflow bundle export w1-sample-flow > morning.json
tome workflow bundle import --file morning.json
```

| 명령 | 하는 일 |
| --- | --- |
| `list` | 워크플로우 목록을 봅니다. |
| `get <id>` | 워크플로우의 노드와 연결을 모두 봅니다. |
| `catalog` | 쓸 수 있는 노드 종류와 그 포트, 설정을 봅니다. `--kind` 로 하나만 볼 수 있습니다. |
| `create` | 빈 워크플로우를 만듭니다. `--name`(필수), `--description`, `--group` |
| `update <id>` | 이름, 설명, 그룹을 바꿉니다. |
| `delete <id>` | 워크플로우를 지웁니다. |
| `duplicate <id>` | 워크플로우를 복사합니다. `--target-scope` |
| `run <id>` | 워크플로우를 실행합니다. 끝날 때까지 기다리지 않고 실행 id 를 돌려줍니다. |
| `cancel <실행 id>` | 실행 중인 워크플로우를 멈춥니다. |
| `runs list <id>` | 실행 기록을 봅니다. `--limit` |
| `runs get <실행 id>` | 실행 하나의 자세한 결과를 봅니다. |
| `node add` | 노드를 더합니다. `--workflow`, `--kind`, `--x`, `--y` (모두 필수), `--config` |
| `node update <id>` | 노드의 위치나 설정을 바꿉니다. `--x`, `--y`, `--config` |
| `node delete <id>` | 노드를 지웁니다. 이어진 연결도 함께 지워집니다. |
| `edge add` | 두 노드의 포트를 잇습니다. `--workflow`, `--source-node`, `--source-port`, `--target-node`, `--target-port` |
| `edge delete <id>` | 연결을 지웁니다. |
| `setup` | 노트나 파일의 명세로 새 워크플로우를 만듭니다. `--note` 나 `--file` |
| `bundle export <id>` | 워크플로우를 JSON 으로 내보냅니다. |
| `bundle import` | JSON 으로 새 워크플로우를 만듭니다. `--file` 이나 `--stdin` |

- 대부분의 명령에 `--scope project`(기본) 나 `--scope templates` 를 쓸 수 있습니다. 사이드바의 두 워크플로우 목록에 해당합니다.
- `--kind` 에 쓸 수 있는 값은 `tome workflow catalog` 와 `tome workflow node --help` 에 나옵니다.
- 음수 좌표는 `--x=-100` 처럼 `=` 로 붙여 씁니다.
- 몇몇 노드 종류는 앱에서만 추가하고 실행할 수 있습니다. 그런 노드가 든 워크플로우는 앱에서 다룹니다.
- 같은 워크플로우는 한 번에 하나만 실행됩니다.

## 화면 캡처 — `tome capture`

화면을 찍어 PNG 로 저장합니다. macOS 에서만 쓰고, 화면 기록 권한이 필요합니다.

```sh
tome capture check-permission
tome capture open-settings
tome capture region --output shot.png
tome capture window --clipboard
tome capture fullscreen
tome capture app Safari --output safari.png
```

| 명령 | 하는 일 |
| --- | --- |
| `region` | 마우스로 끈 사각형을 찍습니다. |
| `window` | 누른 창을 찍습니다. |
| `fullscreen` | 모든 모니터를 한 장으로 찍습니다. |
| `app <앱 이름>` | 그 앱의 가장 큰 창을 찍습니다. 손을 쓰지 않아 스크립트에서 쓸 수 있습니다. |
| `check-permission` | 화면 기록 권한이 있는지 봅니다. |
| `open-settings` | 시스템 설정의 화면 기록 권한 화면을 엽니다. |

- 찍은 그림은 Tome 의 캡처 보관 공간에 저장되고, 그 경로가 결과로 나옵니다.
- `--output <경로>` 를 붙이면 그 경로에도 복사합니다. 같은 파일이 있으면 덮어씁니다.
- `--clipboard` 를 붙이면 클립보드에도 넣습니다.
- `--output` 과 `--clipboard` 는 함께 쓰지 않습니다.
- `app` 의 이름은 메뉴 막대에 보이는 이름과 대소문자까지 같아야 합니다. 예를 들면 `Finder`, `Safari` 입니다.
- `region` 이나 `window` 에서 `Esc` 를 누르면 취소됩니다. 이때도 오류가 아니라 `"cancelled": true` 결과가 나옵니다.

## AI 채팅 — `tome ai`

오른쪽 사이드바의 AI 채팅을 터미널에서 씁니다. 터미널에서 보낸 대화도 사이드바에 그대로 나옵니다.

```sh
tome ai list --limit 5
tome ai read --last --raw
tome ai ask "오늘 할 일을 정리해 줘"
tome ai ask --last "조금 더 짧게" --raw
cat long-question.md | tome ai ask -
tome ai approve s1-sample-session --allow
tome ai inbox --wait
tome ai reply q4-sample-request "작업을 마쳤습니다"
```

| 명령 | 하는 일 | 주요 옵션 |
| --- | --- | --- |
| `list` | 저장된 대화 목록을 봅니다. | `--limit` |
| `read [id]` | 대화 하나를 봅니다. | `--last`, `--raw` |
| `ask <질문>` | 질문을 보내고 답을 기다립니다. | `--session`, `--last`, `--model`, `--timeout`, `--raw` |
| `approve <대화 id>` | 허락을 기다리는 도구 실행에 답합니다. | `--allow` 또는 `--deny` |
| `inbox` | AI 가 Claude Code 에게 맡긴, 아직 답하지 않은 일을 봅니다. | `--wait`, `--timeout` |
| `reply <요청 id> <결과>` | 맡긴 일에 결과를 돌려줍니다. | `--timeout`, `--raw` |

- 질문이나 결과 자리에 `-` 를 쓰면 표준 입력에서 읽습니다.
- `--timeout` 의 기본은 300초입니다. 시간이 지나도 대화는 사이드바에서 계속됩니다.
- 터미널에서 `--allow` 로 허락할 수 있는 도구는 노트, 웹, Claude Code 에게 맡기기뿐입니다. 나머지는 앱 사이드바에서 허락합니다.
- 한꺼번에 모두 허락하는 방법은 없습니다.

## 터미널 pane — `tome pane`

Tome 터미널 안에서 pane 을 나누고 다른 pane 에 명령을 보냅니다. Tome 터미널 안에서만 쓸 수 있습니다. macOS 와 Linux 에서 씁니다.

```sh
tome pane list
tome pane split --direction horizontal
tome pane exec p2-sample-pane "npm test"
tome pane wait p2-sample-pane --timeout 600
tome pane output p2-sample-pane --lines 100
tome pane focus p2-sample-pane
tome pane equalize
tome pane close p2-sample-pane
```

| 명령 | 하는 일 |
| --- | --- |
| `list` | 지금 탭의 pane 목록과 id 를 봅니다. |
| `split` | 지금 pane 을 나눕니다. `--direction vertical`(기본, 옆으로) 또는 `horizontal`(아래로) |
| `exec <pane id> <명령>` | 다른 pane 에 명령을 쳐 넣습니다. 끝날 때까지 기다리지 않습니다. |
| `wait <pane id>` | 그 pane 의 명령이 끝날 때까지 기다리고 종료 코드를 봅니다. `--timeout`(기본 60초) |
| `output <pane id>` | 그 pane 의 마지막 출력을 봅니다. `--lines`(기본 50줄) |
| `focus <pane id>` | 키보드 입력을 그 pane 으로 옮깁니다. |
| `close <pane id>` | 그 pane 을 닫습니다. 묻지 않습니다. |
| `equalize` | 모든 pane 의 크기를 똑같이 맞춥니다. |

`exec` 의 명령에 빈칸이 있으면 따옴표로 묶어 하나로 씁니다.

## 지금 보고 있는 탭 — `tome context`

Tome 에서 지금 앞에 있는 탭의 내용을 JSON 으로 봅니다. 노트나 코드 편집기라면 저장하지 않은 내용까지 나옵니다. macOS 와 Linux 에서 씁니다.

```sh
tome context
```

## Redmine AI 실행 목록 — `tome tasks`

Redmine 일감의 **AI 로 실행** 이 지금 어느 폴더에서 돌고 있는지 봅니다. 여러 실행이 같은 폴더에서 겹치지 않게 확인할 때 씁니다. macOS 와 Linux 에서 씁니다.

```sh
tome tasks list
tome tasks list --json
```

끝난 실행도 함께 나옵니다. 실행 중인 것이 먼저 나옵니다.

## Claude Code 관련 명령

### `tome command`

Claude Code 의 프로젝트 slash command 파일을 만듭니다. 앱이 꺼져 있어도 됩니다.

```sh
tome command create --name review --content "바뀐 코드를 검토해 주세요."
tome command create --name release --file release-prompt.md --target ~/work/sample-site --force
```

- `--name review` 로 만들면 Claude Code 에서 `/review` 로 씁니다.
- `--target` 은 프로젝트 폴더입니다. 생략하면 지금 폴더입니다.
- 본문은 `--content`, `--stdin`, `--file` 중 정확히 하나로 줍니다.
- 같은 이름이 있으면 `--force` 를 붙여야 덮어씁니다.

### `tome memory`

Claude Code 의 프로젝트 memory 를 Tome 노트로 올리고 내립니다. 팀원끼리 memory 를 나눌 때 씁니다.

```sh
tome memory push
tome memory pull --group "Claude Memory"
```

- `push` 는 memory 파일을 하나씩 노트로 올립니다. 기본 그룹 이름은 `Claude Memory` 입니다.
- `pull` 은 그룹의 노트를 memory 파일로 받습니다. 같은 이름의 파일이 이미 있으면 덮어쓰지 않고 `.merged.md` 파일로 따로 받습니다.
- `--from` 으로 어느 프로젝트의 memory 를 쓸지 정합니다. 생략하면 지금 폴더입니다.

### `tome scenario`

AI 에이전트가 채울 시나리오 노트의 틀을 만듭니다.

```sh
tome scenario generate --count 3 --scope app/checkout --topic checkout --prompt "주문 흐름을 검증"
```

- `--count` 만큼 노트를 만듭니다. 기본은 1개입니다.
- `--group` 은 그룹 이름입니다. 기본은 `Scenarios` 입니다.
- `--scope` 는 프로젝트 기준 폴더 경로입니다. glob 패턴은 쓰지 않습니다.

### `tome review`

코드 리뷰를 하기 전에 바뀐 파일의 심볼과 그 호출 위치를 모읍니다. 그다음 LLM 에게 보내 의견을 받습니다. 앱이 꺼져 있어도 됩니다.

```sh
tome review server/main.rs --stage enumerate
tome review web/app.ts web/util.ts --root ~/work/sample-site
```

- 처음에는 꺼져 있습니다. [설정 > 연동](16-settings.md#연동) 의 **LLM 백엔드** 에서 **리뷰 CLI 사용** 을 켜야 씁니다.
- Rust 와 TypeScript·JavaScript 파일을 다룹니다.
- `--stage enumerate` 는 호출 위치만 모으고 LLM 에게 보내지 않습니다.
- `--model` 로 쓸 모델을 고릅니다. 생략하면 설정에서 고른 모델을 씁니다.
- `--detail` 을 붙이면 모은 자료 전체가 나옵니다.

[목차로 돌아가기](README.md)
