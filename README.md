<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="web/public/brand/pokeclip-logo-horizontal.svg">
    <img src="web/public/brand/pokeclip-logo-horizontal-light.svg" width="280" alt="PokeClip">
  </picture>
</p>

# PokeClip

### 방송은 그대로, 하이라이트는 PokeClip이

스트리머는 몇 시간짜리 방송을 마친 뒤 **하이라이트가 어디였는지 다시 찾고, 잘라서 쇼츠로 올리는 데** 또 시간을 씁니다.
이 일은 대개 스트리머가 아니라 **전담 편집자**가 맡습니다. 돈을 내는 사람과 매일 쓰는 사람이 다릅니다.

PokeClip은 방송 중 시청자 채팅을 **실시간 반응 투표**로 읽어, 채팅이 몰린 순간을 하이라이트 카드로 남깁니다.
스트리머는 **OBS 플러그인**으로 평소처럼 방송하고, 편집자는 **라이브 대시보드**에서 카드를 골라 **클립 편집기**로 세로 쇼츠를 만들어 유튜브에 바로 올립니다.

![PokeClip 하이라이트 엔진과 스트리머 · 시청자 채팅 · 편집자 · 유튜브 쇼츠의 관계](docs/assets/readme/ecosystem.webp)

## 팀원과 역할

| | 이름 | 역할 | 맡은 영역 |
|:---:|:---|:---|:---|
| <img src="https://github.com/xodbs1021.png" width="56" alt="김태윤"> | **김태윤**<br>[@xodbs1021](https://github.com/xodbs1021) | **팀장 · 인프라 · 미디어** | Media Origin(SRT 수신 · LL-HLS · 녹화)<br>AWS 인프라(Terraform) · 배포 파이프라인 |
| <img src="https://github.com/jaehwan-space.png" width="56" alt="김재환"> | **김재환**<br>[@jaehwan-space](https://github.com/jaehwan-space) | **프론트엔드 · 디자인** | 웹 대시보드 · 편집기 디자인 · 랜딩<br>OBS 플러그인 · AI 자막 |
| <img src="https://github.com/kth4778.png" width="56" alt="김태현"> | **김태현**<br>[@kth4778](https://github.com/kth4778) | **백엔드** | 서버 4개(로그인 · 클립 · 채팅 수집 · 판별)<br>렌더 · 업로드 일꾼 · 웹 서버 연동 |

경계에 걸친 것은 사람이 아니라 **인터페이스 계약(`contracts/`)에서 만납니다.**

## 제품과 하이라이트 엔진

| 구성 | 누구를 위해, 무엇을 하는가 | 상세 문서 |
|:---|:---|:---|
| **라이브 대시보드** | 편집자와 스트리머가 **방송 화면 · 채팅 · 통계 · 하이라이트 카드**를 한 화면에서 봅니다 | [상세](docs/product/web-dashboard.md) |
| **클립 편집기 · 보관함** | 카드에서 레이아웃을 골라 영상을 만들고, **유튜브 업로드**와 지난 방송 다시 보기까지 이어집니다 | [상세](docs/product/web-dashboard.md) |
| **OBS 플러그인** | 스트리머 PC에서 **본방과 같은 인코더로 동시 송출**하고, 핫키로 순간을 표시합니다 | [상세](docs/product/obs-plugin.md) |
| **하이라이트 엔진** | 치지직 · SOOP 채팅을 모아 **영상 시각에 맞추고**, 채팅이 몰린 구간을 하이라이트 후보로 고릅니다 | [상세](docs/product/highlight-engine.md) |
| **미디어 · 일꾼** | 방송을 받아 녹화 조각으로 쌓고, 편집기에서 고른 모양 그대로 **렌더 · 업로드**합니다 | [상세](docs/product/media-and-workers.md) |

위 그림은 제품의 관계입니다. 방송 영상은 미디어 서버가, 채팅과 하이라이트는 서버 4개가, 렌더와 업로드는 큐로 받는 일꾼이 맡습니다.
서로 다른 담당이 만나는 자리는 사람이 아니라 [인터페이스 계약](contracts/README.md)으로 정합니다.

## 실제 서비스

### 라이브 대시보드: 채팅이 몰린 순간이 하이라이트로

시청자 채팅이 몰리면 그래프가 솟고 그 시각에 핀이 꽂힙니다. 그 순간은 **하이라이트 카드**로 저장되고,
자동 판별이 놓친 장면은 스트리머가 **게임 중 핫키**로 직접 남깁니다.

![라이브 대시보드: 채팅 그래프와 핀, 하이라이트 카드, 핫키로 남긴 카드](docs/assets/readme/live-screens.webp)

<details>
<summary><b>움직이는 화면으로 보기</b>: 채팅이 투표가 되는 순간</summary>
<br>

![채팅이 몰리면 그래프가 솟고 하이라이트 카드가 생기는 라이브 대시보드](docs/assets/readme/scene-vote.webp)

</details>

[웹 대시보드](docs/product/web-dashboard.md) · [하이라이트 엔진](docs/product/highlight-engine.md) · [OBS 핫키](docs/product/obs-plugin.md)

### 클립 편집기: 카드에서 유튜브 쇼츠까지

카드에서 편집을 누르고 레이아웃을 고르면 **게임은 크게, 캠은 모서리에** 들어갑니다. 제목 · 썸네일 · 공개 범위를 정하면
**렌더링이 끝나는 대로 유튜브 쇼츠 업로드**까지 이어지고, 진행 상태는 보관함에서 봅니다.

![클립 편집기: 레이아웃 선택, 썸네일 선택, 렌더링 뒤 유튜브 쇼츠 업로드](docs/assets/readme/edit-screens.webp)

<details>
<summary><b>움직이는 화면으로 보기</b>: 업로드 창에서 쇼츠까지</summary>
<br>

![업로드 창에서 제목과 썸네일을 정하고 보관함에서 렌더링과 업로드가 이어지는 장면](docs/assets/readme/scene-upload.webp)

</details>

[편집기 · 보관함](docs/product/web-dashboard.md#로그인에서-유튜브-업로드까지) · [렌더 일꾼](docs/product/media-and-workers.md#렌더-일꾼) · [업로드 일꾼](docs/product/media-and-workers.md#업로드-일꾼)

### 연동과 협업: OBS 연결 한 번, 편집자와 함께

대시보드에서 받은 **연동 코드**를 OBS 플러그인에 붙이면 준비가 끝납니다. **치지직 · SOOP 동시 방송**도 채팅이 한 줄로 흐르고,
스트리머가 초대한 **편집자**는 같은 대시보드에서 작업합니다. 방송이 끝나면 영상 · 채팅 · 통계가 남습니다.

![연동과 협업: 연동 코드, 두 플랫폼 채팅, 스트리머와 편집자, 지난 방송 통계](docs/assets/readme/team-screens.webp)

<details>
<summary><b>움직이는 화면으로 보기</b>: 두 플랫폼 채팅이 한 줄로</summary>
<br>

![치지직과 SOOP 채팅이 하나의 채팅 칸으로 합쳐지는 장면](docs/assets/readme/scene-multi.webp)

</details>

[OBS 플러그인](docs/product/obs-plugin.md) · [로그인 · 연동](docs/product/web-dashboard.md#사용자가-만나는-기능) · [미디어 서버](docs/product/media-and-workers.md#미디어-서버)

## 하이라이트를 뒷받침하는 기술

| 기술 | 해결하는 문제 | 자세히 보기 |
|:---|:---|:---|
| **채팅 급증 판별** | 채팅량 변화로 하이라이트 후보 구간을 고르고,<br>같은 장면이 카드 여러 장으로 쪼개지지 않게 묶습니다 | [판별 규칙](docs/product/highlight-engine.md#급증-판별-규칙) |
| **시차 보정** | 시청자가 보는 영상은 실제보다 늦습니다.<br>채팅 시각을 영상 시각으로 옮겨 카드가 그 장면을 가리키게 합니다 | [시차 보정](docs/product/highlight-engine.md#시차-보정-채팅은-장면보다-늦다) |
| **실시간 전달** | 카드와 채팅을 SSE로 대시보드에 바로 보내고,<br>연결이 끊겼다 붙어도 빠진 구간을 메웁니다 | [카드 전달](docs/product/highlight-engine.md#같은-카드가-두-번-생기지-않게) |
| **녹화와 되감기** | 라이브는 LL-HLS로 보고, 녹화 조각은 S3에 쌓아<br>서명 쿠키가 걸린 CDN으로 내보냅니다 | [미디어 서버](docs/product/media-and-workers.md#미디어-서버) |
| **화면 그대로 렌더** | 편집기에서 고른 레이아웃(세로 · 분할 · 크롭 · 자막 위치)을<br>같은 규칙으로 FFmpeg 렌더에 옮깁니다 | [렌더 일꾼](docs/product/media-and-workers.md#렌더-일꾼) |
| **중복에 강한 메시지 처리** | SQS는 같은 메시지가 두 번 올 수 있습니다.<br>방송 알림 · 렌더 · 업로드는 여러 번 받아도 결과가 같게 만듭니다 | [엔진](docs/product/highlight-engine.md#같은-카드가-두-번-생기지-않게) · [일꾼](docs/product/media-and-workers.md#일꾼-공통-규칙) |

설계 전제는 **동시 사용자 100명**입니다. 1인 데모를 기준으로 멱등성 · 동시성 · 트랜잭션을 생략하지 않습니다.

## 기술 스택과 저장소

| 영역 | 주요 기술 |
|:---|:---|
| **서버 · 일꾼** | Java 21, Spring Boot 4.1, Gradle, Flyway, PostgreSQL 17 |
| **미디어** | MediaMTX, Go, SRT, LL-HLS, FFmpeg |
| **웹** | Next.js 16, React 19, TypeScript, hls.js |
| **OBS 플러그인** | C++ (libobs), CMake |
| **인프라 · 운영** | AWS ECS Fargate, EC2, RDS, S3, CloudFront, SQS · SNS, Terraform, GitHub Actions |

```text
services/     # 서버 4개: 로그인(auth) · 클립(clip) · 채팅 수집(chat-collector) · 판별(chat-detector)
web/          # 웹 대시보드 · 클립 편집기 (Next.js)
media/        # Media Origin: SRT 수신 · LL-HLS 송출 · 녹화 조각
obs-plugin/   # OBS 동시 송출 플러그인 (C++)
workers/      # 렌더 · 업로드 · AI 자막 일꾼
infra/        # 로컬 compose · Terraform · Media 호스트
contracts/    # 담당 사이의 인터페이스 계약: 고치면 3명 전원이 리뷰
landing/      # 랜딩 페이지 시안
docs/         # 개발 환경 · 저장소 결정 기록
```

폴더는 **담당과 배포 단위**로 나눴습니다. 빌드 루트 · 폴더 담당 · CI는 [저장소 구조](docs/repo-structure.md)에 있습니다.

![PostgreSQL 하나, 서버마다 스키마 하나: 서버 사이에는 외래키 없이 방송 번호 값으로만 이어집니다](docs/assets/readme/data-model.webp)

서버마다 PostgreSQL 스키마와 Flyway 이력을 따로 둡니다. 서버 사이 교차 읽기 셋과 스키마별 표는 [데이터 모델](docs/data-model/README.md)에 있습니다.

![시스템 아키텍처: 스트리머 PC와 PokeClip Cloud의 기능 단위 논리 구성](docs/assets/readme/system-architecture.png)

기능 단위의 논리 구성도입니다. AWS 배치는 아래 그림에 있습니다.

- **방송이 들어오는 길**: OBS 플러그인이 SRT로 보낸 방송을 NLB를 거쳐 Media Origin이 받고, Segment Indexer가 녹화 조각을 S3에 올리고 PostgreSQL 장부에 적습니다. 대시보드는 CloudFront로 라이브(LL-HLS)와 되감기 영상을 봅니다.
- **하이라이트가 생기는 길**: 방송 시작 · 종료 알림이 Broadcast Lifecycle Topic에서 Clip Service와 Chat Collector로 갈라집니다. Chat Collector가 치지직 · SOOP 채팅을 받고, Chat Detector가 채팅이 몰린 구간을 하이라이트 카드로 만들어 Clip Service에 넘깁니다.
- **영상이 나가는 길**: Clip Service가 렌더 · 업로드 작업을 Job Queue에 넣고, Render Worker가 만든 영상과 썸네일을 Clip Storage에 두면 Upload Worker가 유튜브에 올립니다.
- **읽을 때 주의**: Job Queue는 렌더 · 썸네일 · 업로드 큐 셋을 묶은 논리 표현입니다. PostgreSQL은 RDS 인스턴스 하나이고, 서버마다 스키마와 Flyway 이력을 나눠 씁니다.
- **그림에 없는 것**: Render Worker가 Segment Storage에서 녹화 조각을 읽는 선과 Upload Worker가 Clip Storage에서 완성 영상을 읽는 선은 그림을 읽기 쉽게 하려고 뺐습니다.

![PokeClip prod AWS 아키텍처: 서울 리전 VPC 하나에 ECS Fargate 서비스 7개, Media EC2, RDS, 입구 넷](docs/assets/readme/aws-architecture.png)

2026-12-01에 AWS CLI · 콘솔 · Terraform을 대조해 그린 prod 구성입니다. 인프라 코드는 [`infra/terraform`](infra/terraform/README.md)에 있습니다.

- **입구 넷**: 랜딩(`pokeclip.com`)은 CloudFront → S3, 웹과 API(`app` · `api`)는 공개 ALB, 영상(`media`)은 CloudFront → 내부 ALB · S3, 송출(`ingest`)은 NLB(SRT)로 들어옵니다.
- **서비스**: ECS Fargate(ARM64)에 서비스 7개가 돌고, 방송을 받는 Media 서버만 EC2입니다.
- **메시지**: 방송 시작 · 종료는 SNS FIFO에서 SQS 두 갈래로 나뉘고, 렌더 · 썸네일 · 업로드 작업은 SQS 큐로 일꾼에게 갑니다.
- **설계와 현행**: 지금은 서비스마다 태스크 하나, NAT 하나, RDS 단일 AZ로 돕니다. 일꾼을 큐 길이로 0↔1대 조절하는 설정은 코드에만 있고 아직 적용 전입니다.
- **그림에 없는 것**: 메일 전달(SES · Lambda)은 Terraform 밖에서 손으로 만든 자원이라 그림에서 뺐습니다.

## 공통 품질 관리

![Codex 봇이 PR에서 P1 결함을 짚은 실제 리뷰 화면](docs/assets/readme/codex-review.webp)

위는 탈퇴 정리 PR([#220](https://github.com/3K-PokeClip/PokeClip-mono/pull/220))에서 Codex 봇이 **P1 결함**을 짚은 실제 기록입니다. 이 PR에서 받은 지적 20건은 모두 재현해 심각도를 확인했고, **11건은 고치고** 나머지는 재현되지 않거나 알려진 한계로 기록했습니다.

- **리뷰 봇 둘**: 모든 PR에 **Claude Code 리뷰**와 **Codex 리뷰**가 붙습니다. 사람 계정으로는 리뷰 코멘트를 쓰지 않습니다.
- **바뀐 것만 검사하는 CI**: `services` · `web` · `media` · `obs-plugin` · `workers` · `infra` · `landing`이 각자 워크플로를 갖고, 경로 필터로 바뀐 영역만 빌드 · 테스트합니다.
- **인프라 금지 규약 검사**: Terraform은 `fmt` 검사와 함께 자체 규약 검사(conftest 정책)를 거칩니다. 비밀 값이 상태 파일에 남는 자원, 보안 그룹 인라인 규칙 같은 것을 PR에서 막습니다.
- **main 보호**: `main`은 `main-source` 체크 하나를 필수로 요구합니다(main 대상 PR의 출처가 `develop` · `hotfix/*`인지만 봅니다).
- **배포**: prod 이미지는 워크플로가 ECR로 올리고, dev 서버는 SSH 없이 SSM Run Command로 배포합니다.

## 설계 결정 기록

설계 결정 **119건**을 팀 위키 [`PokeClip-LLM-WIKI`](https://github.com/3K-PokeClip/PokeClip-LLM-WIKI)에 ADR로 남겼습니다(비공개 저장소).
결정을 뒤집을 때도 기존 문서를 지우지 않고 새 ADR로 대체 근거를 적습니다. 저장소 단위 결정은 [`docs/decisions`](docs/decisions)에 둡니다.

- **ADR-011 채팅 하이라이트**: 채팅을 시청자의 실시간 반응 투표로 쓰기로 한 결정
- **ADR-022 auth · clip 서비스 분리**: 코드가 0줄이던 시점에 서버를 나눈 결정
- **ADR-046 채팅 수집 자동 시작**: 방송이 켜지면 스트리머 연동으로 채팅 수집을 스스로 붙이는 결정
- **ADR-091 영상 만들기**: 렌더가 끝나면 바로 유튜브에 올리고, 업로드 정보는 판마다 두는 결정

## 수행 방법과 프로젝트 관리

### 개발 프로세스

![Jira 티켓에서 브랜치, PR, 봇 리뷰를 거쳐 머지까지](docs/assets/readme/dev-process.webp)

모든 기능 · 버그 작업은 **Jira 티켓(`POK-NNN`)을 먼저 만들고** 그 키로 브랜치를 팝니다.
PR을 올리면 봇 둘이 리뷰하고, 지적을 반영해 다시 리뷰받는 왕복을 거쳐 머지합니다. 2026-07-25부터 **PR 496개**를 머지했습니다.

### 형상 관리

![브랜치 전략: feature에서 develop, develop에서 main, hotfix와 역머지](docs/assets/readme/git-branching.webp)

모든 작업은 **`feature → develop → main`** 순서로만 흐릅니다. 머지는 merge commit 하나뿐이고, `develop`과 `main` 모두 직접 push가 막혀 있습니다.
hotfix는 `main`에서 파고, 머지한 뒤 `main → develop` 역머지 PR을 반드시 올립니다. [Git 컨벤션](docs/git-conventions.md)

### AI 에이전트 하네스

![구체화부터 회고까지 여덟 단계로 이루어진 개발 하네스](docs/assets/readme/harness.webp)

에이전트(Claude Code)가 티켓부터 머지까지 같은 순서를 따르도록 [개발 하네스](https://github.com/kth4778/dev-harness)를 만들어 씁니다.

- **단계마다 통과 조건**: 구체화는 사용자 승인, 개발은 모든 태스크 완료, 전수 검사는 규칙 전부 PASS를 넘어야 다음으로 갑니다.
- **PR 전 로컬 리뷰 반복**: PR을 올리기 전에 로컬 코드 리뷰를 돌리고, 치명 · 중대 지적이 0이 될 때까지 반복합니다.
- **저장소 밖까지 마감**: 머지 뒤 위키 결정 문서와 Jira 티켓을 맞추고, 회고에서 반복된 실수를 규칙으로 올립니다.

---

## 개발 문서

- [웹 대시보드](docs/product/web-dashboard.md) · [OBS 플러그인](docs/product/obs-plugin.md) · [하이라이트 엔진](docs/product/highlight-engine.md) · [미디어와 렌더](docs/product/media-and-workers.md)
- [저장소 구조](docs/repo-structure.md) · [Git 컨벤션](docs/git-conventions.md) · [개발 환경](docs/dev-environment.md)
- [문서 지도](docs/README.md) · [데이터 모델](docs/data-model/README.md) · [저장소 결정 기록](docs/decisions)

폴더별 실행 방법과 규칙은 [서버](services/README.md) · [웹](web/README.md) · [미디어](media/README.md) · [OBS 플러그인](obs-plugin/README.md) · [일꾼](workers/README.md) · [인프라](infra/terraform/README.md) · [계약](contracts/README.md)의 `README.md`에 있습니다.
