# PokeClip 문서 (docs/)

이 디렉토리는 저장소 단위의 **제품 소개 · 구조 · 결정 기록**을 담는다. 폴더 안의 구현 규칙은 각 폴더 `README.md`에, 서비스 전체의 설계 결정은 팀 위키 `PokeClip-LLM-WIKI`(비공개)에 둔다.
소개 페이지는 폴더 README를 요약한 것이므로, 구현 세부와 최신 실측은 폴더 README에서 확인한다. 이 디렉토리는 `@xodbs1021`이 담당하고, 바꿀 때는 PR 리뷰를 거친다.

## 문서 지도

| 문서 | 무엇을 담나 | 언제 보나 |
|---|---|---|
| [product/web-dashboard.md](product/web-dashboard.md) | 웹 대시보드 소개: 화면별 기능, 로그인에서 유튜브 업로드까지, 검증 범위 | 편집자 · 스트리머가 무엇을 쓰는지 볼 때 |
| [product/obs-plugin.md](product/obs-plugin.md) | OBS 플러그인 소개: 동시 송출, 오디오 6트랙, 핫키, 재연결 | 스트리머 PC에서 무엇이 도는지 볼 때 |
| [product/highlight-engine.md](product/highlight-engine.md) | 하이라이트 엔진 소개: 채팅 수집, 시차 보정, 급증 판별, 카드 전달 | 카드가 어떻게 생기는지 볼 때 |
| [product/media-and-workers.md](product/media-and-workers.md) | 미디어와 렌더 소개: 녹화 조각, 되감기, 렌더 · 업로드 일꾼 | 영상이 어떻게 저장되고 만들어지는지 볼 때 |
| [repo-structure.md](repo-structure.md) | 저장소 구조: 트리, 빌드 루트, 폴더 담당, CI | 모듈 위치 · 담당이 헷갈릴 때 |
| [git-conventions.md](git-conventions.md) | Git 컨벤션: 브랜치 전략 · 이름, 커밋 · PR 제목, 머지 정책 | 브랜치 · 커밋 · PR 전 |
| [data-model/](data-model/README.md) | 데이터 모델: 스키마 다섯, 서버 사이 경계, 스키마별 표 | 표 위치와 서버 사이 읽기를 볼 때 |
| [dev-environment.md](dev-environment.md) | 로컬 개발 환경: compose, 포트, 송출 시험, 스텁 | 처음 로컬을 띄울 때 |
| [decisions/](decisions/) | 저장소 단위 결정 기록(ADR): DDL 소유, DB 권한, 배포 서명 등 | 저장소 구조 · 권한 결정의 배경이 궁금할 때 |
| [assets/readme/](assets/readme/) | README와 소개 페이지의 그림 | 그림을 바꿀 때 |

## 폴더 문서

| 폴더 | 문서 | 담당 |
|---|---|---|
| `services/` | [서버 개발 문서](../services/README.md): 서버 4개의 API, 운영 기록, 실측 | @kth4778 |
| `web/` | [웹 개발 문서](../web/README.md): 화면 규칙, 환경 변수 | @jaehwan-space |
| `media/` | [미디어 개발 문서](../media/README.md): 사이드카 환경 변수, 되감기, 회차 VOD | @xodbs1021 |
| `obs-plugin/` | [플러그인 개발 문서](../obs-plugin/README.md): 빌드, 설정 파일, 오디오 트랙 규칙 | @jaehwan-space |
| `workers/` | [일꾼 개발 문서](../workers/README.md) · [렌더](../workers/render/README.md) · [업로드](../workers/upload/README.md) | @xodbs1021 |
| `infra/` | [인프라 문서](../infra/terraform/README.md): Terraform 환경, 런북 | @xodbs1021 |
| `contracts/` | [계약](../contracts/README.md): 담당 사이 인터페이스 | 세 명 모두 |

## 읽는 순서

1. [루트 README](../README.md)에서 제품과 팀을 본다.
2. 관심 있는 제품의 [소개 페이지](product/)를 본다.
3. 코드를 만지기 전에 [저장소 구조](repo-structure.md)와 [Git 컨벤션](git-conventions.md)을 본다.
4. 해당 폴더의 `README.md`에서 실행 방법과 규칙을 확인한다.

## 결정 기록 두 자리

| 자리 | 무엇 | 예 |
|---|---|---|
| [decisions/](decisions/) | 저장소 · 인프라 단위 결정(`ADR-000N`) | 앱 스키마 분리, RDS IAM 인증, 플러그인 배포 서명 |
| 팀 위키 `PokeClip-LLM-WIKI` | 서비스 설계 결정(`ADR-NNN`, 119건) | 판별 알고리즘, 방송 알림 계약, 브랜치 전략 |

결정을 뒤집을 때도 기존 문서를 지우지 않고, 새 ADR에 대체 근거를 적는다.

[프로젝트 전체로 돌아가기](../README.md)
