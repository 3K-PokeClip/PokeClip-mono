# PokeClip Git 컨벤션

> 루트 README 쇼케이스 재구성으로 옮겨온 문서다. 브랜치 전략 · 브랜치 이름 · 커밋과 PR 제목 · 머지 정책의 정리본이다. 결정의 정본은 팀 위키 ADR-041(비공개)이다.

## 브랜치 전략

![브랜치 전략: feature에서 develop, develop에서 main, hotfix와 역머지](assets/readme/git-branching.webp)

```text
feat/* ─┐
fix/*  ─┼─→  develop  ─→  main
docs/* ─┘                   │
              develop  ←────┘  hotfix/* 머지 뒤 역머지
```

- `main`: 출시 가능한 것만 담는다. `develop → main` PR(릴리스)과 `hotfix/*`로만 들어온다.
- `develop`: 통합 브랜치다. 모든 기능 PR의 base이고, GitHub 기본 브랜치다.
- 작업 브랜치: `develop`에서 파서 `develop`으로 PR을 올린다.
- `hotfix/*`: `main`에서 파고, 머지한 뒤 `main → develop` 역머지 PR을 반드시 올린다.

**두 통합 브랜치 모두 직접 push가 막혀 있다.** `main`으로 오는 PR은 `main-source` 검사가 출처(`develop` · `hotfix/*`)를 확인한다.

> 2026-08-18 전에는 `기능 → main`이 맞았다. 지금은 `기능 → develop → main`이다. base는 문서가 아니라 `git symbolic-ref -q --short refs/remotes/origin/HEAD`로 확인한다.

## 브랜치 이름

`<종류>/<영역>-<기능>` 꼴로 짓는다. 종류는 커밋 종류와 같은 낱말을 쓰고, 영역은 폴더 이름을 쓴다. Jira 키를 넣으면 PR이 그 티켓에 자동으로 연결된다.

| 종류 | 언제 | 예 |
|---|---|---|
| `feat/` | 기능 추가 | `feat/chat-collector-archive`, `feat/pok-616-demo-card-at-70` |
| `fix/` | 버그 수정 | `fix/<영역>-<무엇>` |
| `docs/` | 문서만 | `docs/<무엇>` |
| `chore/` · `ci/` · `test/` · `refactor/` | 잡무 · CI · 시험 · 구조 정리 | 드물게 쓴다 |

최근 머지된 PR 300개의 브랜치는 `feat/` 197 · `fix/` 57 · `docs/` 24개였다(2026-12-03 집계).

- **브랜치 이름은 ASCII만 쓴다.** 리뷰 봇 지적을 쌓인 PR로 처리하므로 모든 작업 브랜치가 언젠가 base가 되고, 한글 브랜치가 base가 되면 리뷰 봇이 이름을 거부한다(2026-08-09 실측).
- 커밋 메시지와 PR 제목은 한글을 그대로 쓴다.

## 커밋과 PR 제목

```text
<종류>(<영역>): 한국어 설명 (POK-NNN)
```

예: `fix(chat-collector): 데모 카드 구간 끝을 누른 자리로 당기고 clip 일시 실패 재시도`

| 종류 | 뜻 |
|---|---|
| `feat` | 기능 추가 |
| `fix` | 버그 수정 |
| `docs` | 문서 |
| `test` | 시험만 |
| `refactor` | 동작을 바꾸지 않는 구조 정리 |
| `chore` · `ci` | 잡무 · CI 설정 |

영역은 폴더 또는 서버 이름이다(`services`, `web`, `chat-collector`, `clip` 등). 저장소에 커밋 메시지를 막는 훅은 없으므로, 꼴은 리뷰에서 지킨다.

## PR과 머지

- **PR은 기능 하나에 하나.** 줄 수가 아니라 기능이 경계다. 리뷰를 쉽게 하려면 커밋을 하위 기능별로 나눈다.
- **머지는 merge commit 하나뿐이다.** squash · rebase 머지는 저장소 설정에서 껐다. 스쿼시하면 커밋이 한 줄로 접혀, 작업 기록이 가리키던 커밋 해시가 사라진다.
- **리뷰 봇은 둘이다.** Claude Code 리뷰와 Codex 리뷰가 PR마다 붙는다. 워크플로가 초록불인 것은 리뷰를 받았다는 증거가 아니므로, 머지 전에 봇이 실제로 남긴 리뷰 · 코멘트 · 반응을 본다.
- **충돌 상태인 PR에는 리뷰 봇이 돌지 않는다.** 충돌을 풀고 push한 뒤 다시 리뷰를 부른다.
- `contracts/`를 고치는 PR에는 **세 명 모두 리뷰어로 붙는다.** 한 사람이 혼자 계약을 바꾸지 않는다.

## 커밋하면 안 되는 것

**이 저장소는 public이다.** OAuth 시크릿 · AWS 키 · JWT 서명키 · 플랫폼 토큰은 절대 커밋하지 않는다. 한 번 올라가면 지워도 히스토리에 남는다.

| 둘 곳 | 무엇 |
|---|---|
| `.env`(커밋 안 함) | 로컬 실행 값. 틀은 `.env.example` |
| AWS Secrets Manager · SSM | 운영 비밀 값 |
| `.gitignore` | 빌드 산출물, IDE 파일, 로컬 설정 |

Windows에서 커밋하면 실행 권한 비트가 빠진다. 새 실행 파일은 `git update-index --chmod=+x <파일>`로 권한을 붙인다.

[저장소 구조](repo-structure.md) · [문서 지도](README.md) · [프로젝트 전체로 돌아가기](../README.md)
