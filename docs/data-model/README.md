# 데이터 모델

PostgreSQL(RDS) 하나에 서버마다 스키마 하나를 두고, 미디어 서버의 녹화 장부는 `public`에 둔다. 아래는 스키마별 표와 서버 사이의 경계다.

## 개요: 스키마 다섯과 그 경계

![PostgreSQL 하나, 서버마다 스키마 하나: app_auth, app_clip, app_chat_collector, app_chat_detector, public(media)](../assets/readme/data-model.webp)

| 스키마 | 쓰는 서버 | Flyway 이력 표 | 마이그레이션 번호 |
|---|---|---|---|
| `app_auth` | auth | `flyway_schema_history_auth` | `V1xx` |
| `app_clip` | clip | `flyway_schema_history_clip` | `V2xx` |
| `app_chat_collector` | chat-collector | `flyway_schema_history_chat` | `V3xx` |
| `app_chat_detector` | chat-detector | `flyway_schema_history_chat_detector` | `V4xx` |
| `public` | media(사이드카) | Flyway 밖, DDL은 `media/internal/index/ddl.go` | 없음 |

- **스키마 이름 = DB 계정 이름**이다. 앱 계정은 자기 스키마에만 `USAGE, CREATE`를 받고, `public`에는 쓰지 못한다. [ADR-0007](../decisions/2026-10-24-app-schemas.md)
- **Flyway 이력을 서버마다 나눴다.** 같은 DB를 쓰는 네 서버가 한 이력 표를 두고 다투지 않게 하려는 것이다. 번호 대역을 나눈 것도 같은 이유다.
- `public`의 `stream_*` 표는 미디어 서버가 만든다. 운영 SQL 사본은 `infra/terraform/prod/runtime/sql/stream_schema.sql`에 있다. [DDL 소유 결정](../decisions/2026-08-01-stream-segments-ddl-ownership.md)

## 서버 사이에는 외래키가 없다

서버끼리 외래키로 묶지 않는다. 서버마다 배포와 롤백을 따로 하므로, 한 서버의 표 변경이 다른 서버의 마이그레이션을 막으면 안 되기 때문이다. 서버 사이는 **값으로만** 잇는다.

| 이어 주는 값 | 뜻 | 어디에 있나 |
|---|---|---|
| 방송 번호(`stream_id`) | 방송 한 회차 | clip · 수집기 · 판별기의 거의 모든 표 |
| 물리 키(`COALESCE(ingest_stream_id, stream_id)`) | 녹화 조각을 찾는 열쇠. 같은 송출 키로 다시 방송해도 회차를 가름 | 녹화 조각을 읽는 자리만 |
| 회원 번호 | 스트리머 · 편집자 | auth가 정본, 다른 서버는 값만 들고 있음 |

**정해 둔 교차 읽기는 셋뿐이다.** 모두 읽기 전용이고, 스키마를 한정한 이름(`public.stream_segments` 등)으로 읽는다.

| 읽는 서버 | 읽는 표 | 이유 |
|---|---|---|
| clip | `public.stream_*` | 카드 구간에 걸친 녹화 조각 찾기, 영상 시각 기준점 |
| chat-collector | `public.stream_*` | 채팅 시각을 영상 위치로 바꾸기(시차 보정) |
| chat-detector | `app_chat_collector.chat_messages` | 창마다 채팅 세기 |

수집기의 채팅 색인을 판별기가 전제로 쓰므로, 두 서버는 같이 배포한다.

## 스키마별 표

### app_auth: 로그인 · 연동

| 표 | 담는 것 |
|---|---|
| `users` | 회원(구글 로그인) |
| `refresh_tokens` | 로그인 갱신 토큰(회전 · 재사용 봉쇄) |
| `stream_keys` · `secrets` | 스트림 키와 그 암호 값 |
| `pairing_codes` · `pairing_exchange_attempts` | OBS 연동 코드와 시도 기록 |
| `chzzk_channel_links` · `soop_channel_links` · `youtube_channel_links` | 플랫폼 채널 연동 |
| `editor_invitations` · `editor_delegations` | 편집자 초대와 위임 |
| `audio_track_labels` | 스트리머가 붙인 오디오 트랙 이름 |
| `withdrawal_purge_jobs` · `youtube_video_forget_jobs` | 탈퇴 뒤 다른 서버 정리 요청 장부 |

### app_clip: 방송 · 카드 · 렌더

| 표 | 담는 것 |
|---|---|
| `broadcasts` · `broadcast_events` · `broadcast_platforms` | 방송 회차, 받은 시작 · 종료 알림(중복 판정), 켜진 플랫폼 |
| `jump_cards` · `jump_card_actions` | 하이라이트 카드와 그 조작 기록(열기 · 맡기 · 놓기 · 숨김) |
| `recipes` · `clips` | 편집기의 렌더 레시피와 편집본 |
| `render_jobs` · `render_job_events` | 렌더 주문과 진행 보고 |
| `upload_requests` · `clip_uploads` | 유튜브 업로드 정보와 결과 |
| `thumbnails` | 썸네일 |
| `purged_streamers` | 탈퇴한 스트리머 정리 명부 |

### app_chat_collector: 채팅

| 표 | 담는 것 |
|---|---|
| `chat_messages` | 채팅 한 줄씩(지문 유일 조건으로 중복 차단) |
| `chat_donations` | 후원 |
| `broadcast_info` | 1분마다 본 방송 제목 · 카테고리 · 시청자 수 |
| `chat_ended_streams` | 끝난 방송 기억(늦게 온 시작 알림 무시) |
| `chat_ingest_keys` | 방송 번호 → 녹화 조각 물리 키 대응 |
| `purged_channels` | 탈퇴한 채널 정리 명부 |

### app_chat_detector: 판별

| 표 | 담는 것 |
|---|---|
| `chat_metrics` | 방송 · 창 크기 · 창 시작마다 센 채팅 수, 카드를 보냈는지 |

### public: 녹화 장부(media)

| 표 | 담는 것 |
|---|---|
| `stream_segments` | 4초 녹화 조각 한 줄씩(시각 · 길이 · S3 위치) |
| `stream_sessions` | 송출 회차 |
| `broadcast_lifecycle_outbox` | 방송 시작 · 종료 알림을 보내기 전에 적는 자리 |
| `stream_published_gaps` | 되감기 목록에 끊김으로 발행한 구간 기록 |
| `stream_edge_bounds` | 되감기 하한(CloudFront 쪽 사본의 정본) |
| `stream_cutoffs` · `stream_seq_floors` · `stream_timing_gate` · `stream_expiry_switch` | 녹화 목록 발행 · 만료를 제어하는 미디어 내부 표([미디어 개발 문서](../../media/README.md)) |

각 표의 칸과 제약은 마이그레이션 파일이 정본이다. 서버 표는 `services/<서버>/src/main/resources/db/`, 녹화 장부는 `media/internal/index/ddl.go`에 있다.

## 읽을 때 주의

- **물리 ERD 자동 생성은 아직 없다.** `contracts/db/`는 자리만 있다. 이 문서의 표 목록은 2026-12-03에 마이그레이션의 `CREATE TABLE`을 세어 적었다.
- **채팅 표는 크다.** 방송마다 채팅이 수만 줄이라, 새 색인은 `CONCURRENTLY`로 만들고 실행 계획 시험으로 지킨다.
- 개발 환경은 2026-10-26에 서버별 스키마로 옮겼다. 그 전 기록에 나오는 `public` 서버 표는 지금 없다.

[저장소 구조](../repo-structure.md) · [문서 지도](../README.md) · [프로젝트 전체로 돌아가기](../../README.md)
