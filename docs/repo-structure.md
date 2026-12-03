# PokeClip 저장소 구조

> 루트 README 쇼케이스 재구성으로 옮겨온 문서다. 저장소 트리 · 런타임별 빌드 루트 · 폴더 담당 · CI의 정리본이다.

언어가 다른 다섯 부분(Java · TypeScript · Go · C++ · Terraform)을 한 저장소에서 관리하는 모노레포다.
폴더는 **담당과 배포 단위**로 나눴다. 폴더 하나를 한 사람이 맡고, 담당 사이의 약속은 `contracts/`에 둔다.

## 한눈에 보기

```text
PokeClip-mono/
├── services/                 # Java · Spring Boot 서버 4개 (Gradle 멀티 모듈 루트)
│   ├── auth/                 #   로그인 · 스트림 키 · 채널 연동 · 플랫폼 토큰
│   ├── clip/                 #   방송 상태 · 하이라이트 카드 · 렌더 레시피 · 실시간 전달
│   ├── chat-collector/       #   치지직 · SOOP 채팅 수집 · 시차 보정 · S3 보관
│   ├── chat-detector/        #   채팅 급증 판별 → 카드 발행
│   ├── web-support/          #   서버 공용 웹 설정 · 시험 도구
│   ├── db-support/           #   서버 공용 DB 접속 설정(RDS IAM 인증 등)
│   └── ledger-timeline/      #   녹화 조각 장부 읽기 공용 코드
├── web/                      # Next.js · 웹 대시보드 · 클립 편집기 · 보관함
├── media/                    # Go · Media Origin(MediaMTX 수정판) · 조각 장부 · 업로더 · 되감기 제어
├── obs-plugin/               # C++ · OBS 동시 송출 플러그인 · 독 화면(ui/)
├── workers/                  # 큐 소비 일꾼
│   ├── render/               #   Java · FFmpeg 렌더 · 썸네일
│   ├── upload/               #   Java · 유튜브 업로드
│   └── ai/                   #   AI 자막 (자리만 있음)
├── infra/                    # 로컬 compose · Terraform(nonprod · prod) · Media 호스트 설정
├── contracts/                # 담당 사이 인터페이스 계약(api · db · sqs)
├── landing/                  # 정적 랜딩 페이지(pokeclip.com)
├── docs/                     # 제품 소개 · 개발 환경 · 저장소 결정 기록
├── docker-compose.yml        # 로컬 PostgreSQL · Redis · 미디어 · 스텁
└── .github/workflows/        # 폴더별 CI · 배포
```

## 런타임별 빌드 루트

빌드 루트가 저장소 루트가 아니라 **폴더마다 따로** 있다. 저장소 루트에서 `./gradlew`를 부르면 찾지 못한다.

| 런타임 | 빌드 루트 | 포함 모듈 |
|---|---|---|
| Java (서버) | `services/settings.gradle` | auth · clip · chat-collector · chat-detector · web-support · db-support · ledger-timeline |
| Java (일꾼) | `workers/render/settings.gradle`, `workers/upload/settings.gradle` | 일꾼마다 독립 빌드 |
| Node | `web/package.json` | 웹 대시보드(pnpm) |
| Go | `media/go.mod` | Media Origin과 사이드카 |
| C++ | `obs-plugin/CMakeLists.txt` | OBS 플러그인(CMake 프리셋) |
| Terraform | `infra/terraform/` | nonprod · prod 환경과 공용 모듈 |

서버 도커 이미지의 빌드 컨텍스트도 `services/`다. 저장소 루트에서 빌드하면 `settings.gradle`을 찾지 못한다.

```bash
# 저장소 루트에서
docker build -f services/auth/Dockerfile -t pokeclip-auth services/
```

## 폴더와 담당

담당은 `.github/CODEOWNERS`가 정본이다. PR이 그 폴더를 건드리면 담당자가 리뷰어로 자동 지정된다.

| 폴더 | 담당 | 역할 | 상세 문서 |
|---|---|---|---|
| `services/` | @kth4778 | 서버 4개와 공용 모듈 | [서버](../services/README.md) |
| `web/` | @jaehwan-space | 웹 대시보드 · 편집기 | [웹](../web/README.md) |
| `media/` | @xodbs1021 | 방송 수신 · 녹화 · 되감기 | [미디어](../media/README.md) |
| `obs-plugin/` | @jaehwan-space | OBS 동시 송출 플러그인 | [OBS 플러그인](../obs-plugin/README.md) |
| `workers/` | @xodbs1021 (`ai/`는 @jaehwan-space) | 렌더 · 업로드 · AI 자막 일꾼 | [일꾼](../workers/README.md) |
| `infra/` | @xodbs1021 | 로컬 compose · Terraform | [인프라](../infra/terraform/README.md) |
| `docs/` | @xodbs1021 | 제품 소개 · 저장소 결정 | [문서 지도](README.md) |
| `contracts/` | 세 명 모두 | 담당 사이 계약 | [계약](../contracts/README.md) |

`contracts/`의 `api/` · `db/` · `sqs/`는 아직 비어 있다(`.gitkeep`). 지금 계약의 정본은 각 폴더 README와 팀 위키에 있다.

## 서버와 일꾼의 경계

- **서버끼리 서로의 표를 고치지 않는다.** 서버마다 PostgreSQL 스키마 하나를 갖고, 다른 서버의 값은 API로 받는다. 정해 둔 읽기 셋만 예외다. [데이터 모델](data-model/README.md)
- **일꾼은 DB에 붙지 않는다.** 필요한 값은 SQS 주문 메시지로 받고, 유튜브 토큰처럼 민감한 값은 쓰기 직전에 내부 API로 받는다.
- **영상은 서버를 거치지 않는다.** 화면은 CloudFront에서, 렌더 일꾼은 S3에서 녹화 조각을 바로 읽는다.

## CI와 배포

GitHub Actions가 **바뀐 폴더의 검사만** 돈다.

| 워크플로 | 언제 | 무엇을 |
|---|---|---|
| `services-ci` | `services/**` 변경 | 서버 4개 시험을 따로 실행 |
| `web-ci` | `web/**` 변경 | 린트 · 시험 · 빌드 |
| `media-ci` | `media/**` 변경 | Go 시험(경쟁 상태 검사 포함), 커버리지 80% 하한 |
| `workers-ci` | `workers/**` 변경 | 일꾼 시험, 건너뛴 시험 0건 확인 |
| `obs-plugin-ci` | `obs-plugin/**` 변경 | 단위 시험 · 독 화면 빌드 · Windows · macOS 빌드(설치 파일 무인 시험 포함) |
| `infra-ci` | `infra/**` 변경 | fmt · validate · test · tflint · conftest · shellcheck |
| `landing-ci` | `landing/**` 변경 | 약관 · SEO 검사와 스크립트 시험 |
| `main-source` | `main`으로 오는 PR | 출처가 `develop` · `hotfix/*`인지 확인 |
| `claude-code-review` | PR | 리뷰 봇 |
| `services-deploy` · `prod-images` · `prod-landing` · `obs-plugin-release` | 머지 · 릴리스 | 이미지 빌드 · 배포 · 설치 파일 게시 |

## 로컬 개발 환경

```bash
# 저장소 루트에서
cp .env.example .env
docker compose up -d --build
```

포트 · 송출 시험 · 스텁은 [개발 환경](dev-environment.md)에 있다. 서버 하나만 띄우는 방법은 [서버 개발 문서](../services/README.md)에 있다.

[프로젝트 전체로 돌아가기](../README.md)
