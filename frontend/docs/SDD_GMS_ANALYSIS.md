# GMS SDD 코드 분석 및 추적성 자료

작성일: 2026-11-29  
본문: [SDD_GMS_FULL.md](SDD_GMS_FULL.md)  
분석 브랜치: `develop`  
분석 커밋: `f56376c31a55076a282f3fd83e334727ddb0501f`

본 문서는 공식 책임과 현재 구현을 구분하여 기록한다. 파일 경로는 별도 표시가 없으면 저장소 루트 기준 상대 경로이다. 줄 번호는 분석 시점의 소스 위치이며 안정적인 식별자는 경로·심볼이다. 요구·설계·시험 ID를 새로 부여하지 않는다. 목록 순번과 본문 절 번호는 문서 탐색용이다.

## 1. 분석 기준·범위·방법

### 1.1 입력 및 형상 기준

| 자료 | 역할 | 분석 시점 상태 |
|---|---|---|
| `SDD_CSCI01_FULL.md` | 형식·장절·표 구조·기술 수준 | Git 미추적 입력 자료 |
| `GMS_CSC_CSU.md` | 공식 구성요소·책임·소속 | Git 미추적 입력 자료 |
| 현재 tracked 소스·설정 | 동작·진입점·등록·데이터 계약 | 최초 git status에서 tracked 변경 없음 |
| 기존 Markdown 가이드 | 과거 설계 설명 대조 | 현재 실행 코드와 일부 차이 |
| `.env` 계열 | 실행 모드 판단 보조 | 민감값은 문서에 수록하지 않음; VITE 모드만 제한 확인 |

| 입력 문서 | SHA-256 |
|---|---|
| `SDD_CSCI01_FULL.md` | `97faed9d673c67434fb5696f68f34c66b1c4d9dcb22887cc570a6a4e589ecc94` |
| `GMS_CSC_CSU.md` | `f0f9d92002dc6de1eaa08ad321747dee9968acbd88338c149998fca190969b66` |

공식 표와 양식은 위 커밋에 포함되지 않으므로 커밋만으로 전체 입력 형상을 재현할 수 없다. 해시는 입력 문서 버전을 식별하기 위한 것이며 소스의 운영 배포 여부를 보증하지 않는다. 기존 문서 경로 `frontend/docs/`를 확인하였고 동일 이름의 결과 파일이 없어 신규 작성한다.

### 1.2 조사 범위

활성 범위는 `frontend/src/`, `frontend/package.json`·lock·Vite·TypeScript 설정, `backend/main.py`, `backend/app/`, `backend/alembic/`, `backend/requirements.txt`·Dockerfile, `mavlink/`의 수신기·업로드 앱·helper·로거, `docker-compose.yml`, `monitoring/`이다. 과거·시험 범위는 `currently-no-use/`, `testcode/`, `test/`, `mavlink/*test_sender.py`이다. 의존성 설치 디렉터리는 제품 코드의 구현 근거로 집계하지 않는다.

루트·하위 경로의 AGENTS.md를 검색하였으나 적용할 파일을 확인하지 못한다. 입력 문서·소스·프로젝트 설정은 수정하지 않는다. 기존 시험은 외부 부수효과가 가능한 구조이므로 실행하지 않는다. 정적 분석, 읽기 전용 타입 검사 및 네트워크 없는 격리 함수 확인만 수행한다.

### 1.3 상태 판정 기준

| 표기 | 판단 기준 |
|---|---|
| 연결 확인 | 실제 등록·import·호출·Compose 명령의 연쇄를 확인한다. 운용 성공과 다르다. |
| 조건부 연결 | 경로는 있으나 설정·자료 조건을 만족해야 실행한다. |
| 부분 연결 | 공식 책임 중 일부만 후속 처리로 이어진다. |
| 등록·UI 미호출 | API가 활성 라우터에 있으나 현행 화면에서 직접 호출하지 않는다. |
| 모의 분기 | 설정에 따라 고정·메모리 자료로 동작한다. |
| 미사용·미등록 | 코드가 있으나 활성 진입점과 연결되지 않는다. |
| 대응 구현 미확인 | 명시한 조사 범위에서 근거를 찾지 못한다. 저장소 밖 구현 부재를 뜻하지 않는다. |

## 2. 공식 전체 구성요소와 계층

GMS CSCI 식별자는 원문에 없다. 사용자 설명에서 다섯 번째 CSCI이나 `CSCI-05`를 도출하지 않는다. CSC는 원문 `CSC-1`~`CSC-7`을 유지한다. 모든 개별 CSU 식별자는 미제공 [확인 필요]이다.

```text
GMS(Ground Monitoring System) — CSCI ID [확인 필요]
├─ CSC-1 관제 화면
│  ├─ 대시보드 표시
│  ├─ 지도 표시
│  ├─ 화재 조회·판정 화면
│  └─ 수신자 관리 화면
├─ CSC-2 화재 데이터 처리
│  ├─ 탐지 자료 수신
│  ├─ 화재 자료 저장
│  ├─ 화재 목록 조회
│  ├─ 화재 상세 조회
│  ├─ 화재 의심 건수 조회
│  ├─ 화재 판정 저장
│  └─ 확산 예측 좌표 전송
├─ CSC-3 드론 데이터 처리
│  ├─ 텔레메트리 수신
│  ├─ 상태·경로 저장
│  └─ 위치·배터리 제공
├─ CSC-4 지도·히트맵 처리
│  ├─ 지도 데이터 조회
│  ├─ 히트맵 수신·가공
│  └─ 히트맵 제공
├─ CSC-5 알림·메일 처리
│  ├─ 수신자 관리
│  ├─ 확인 메일 발송
│  └─ 메일 응답 처리
├─ CSC-6 대시보드 집계
│  └─ 종합 지표 조회
└─ CSC-7 공통·운영 지원
   ├─ 실행·API 관리
   ├─ DB·스키마 관리
   └─ 배포·모니터링
```

명시적 CSC 소속 CSU는 24개이다. 원문 표의 다음 4행도 CSU 열에 있으므로 누락 없이 보존한다. 다만 정식 CSU인지 보조 분석 항목인지, 단일 소속과 ID는 원문으로 결정할 수 없어 [확인 필요]이다. 이 모호함은 작성 가능한 책임 설명을 막지 않으므로 임의 계층 확정이나 신규 구성요소 생성 없이 병기한다.

| 원문 CSC 표기 | 원문 CSU 표기 | 원문 정의된 책임 |
|---|---|---|
| 관련 CSC 공통 | 대체 라우터 | 기존 API 일부를 별도 구성 |
| CSC-2·7 관련 | 미호출 함수 | 메타데이터 파싱 및 backend 로그 구성 |
| CSC-1 관련 | 미참조 스타일·자산 | 별도 스타일·이미지 보관 |
| 관련 CSC 공통 | 과거 구현·시험 도구 | 과거 송수신·배포 및 수동 시험 |

## 3. CSC/CSU별 실제 구현 대응표

표의 ‘정의된 책임’은 공식 표의 표현을 보존한다. ‘구현 상태’는 독립적으로 다시 확인한다. 한 CSU가 여러 파일·프로세스에 걸치거나 한 모듈이 여러 CSU를 담당할 수 있다.

| CSC | CSU | 정의된 책임 | 구현 파일·심볼 | 구현 상태 | 근거 및 비고 |
|---|---|---|---|---|---|
| CSC-1 관제 화면 | 대시보드 표시 | 관제 지표와 통계 표시 | `frontend/src/pages/Dashboard.tsx` · `Dashboard`; `frontend/src/api/config.ts` · `apiClient` | 연결 확인·모의 분기 | App index 등록, GET summary 즉시·10초; 본문 5.1.2 |
| CSC-1 관제 화면 | 지도 표시 | 드론 경로·화재 위치·히트맵 표시 | `frontend/src/pages/MapPage.tsx` · `MapPage`, `transformOverview`, `normalizeHeatmapOverlay`, `coordinateFromHeatmapPoint` | 연결 확인·모의 분기 | App map 등록; overview 1초·position/battery/heatmap SSE; 본문 5.1.3 |
| CSC-1 관제 화면 | 화재 조회·판정 화면 | 목록 검색, 상세 표시, 판정 변경 | `frontend/src/pages/FiresPage.tsx` · `FiresPage`, `handleSelectFire`, `handleUpdateStatus` | 연결 확인·모의 분기 | GET 목록·상세, PATCH; 로컬 검색과 서버 상태 필터 구분; 본문 5.1.4 |
| CSC-1 관제 화면 | 수신자 관리 화면 | 이메일 등록·조회·변경·삭제 | `frontend/src/pages/AlertsPage.tsx` · `AlertsPage`, `handleSubmit`, `handleDelete`, `toggleActive` | 연결 확인·모의 분기 | notification-recipients CRUD; 변경은 활성 여부; 본문 5.1.5 |
| CSC-2 화재 데이터 처리 | 탐지 자료 수신 | RGB·IR 이미지 저장 및 탐지 이벤트 발행 | `mavlink/fastapi_image_upload.py` · `upload_fire_detection`; `mavlink/utils/fastapi_image_upload.py` · `save_upload_file`, `publish_completed_event` | 부분 연결 | RGB·IR 모두 로컬 저장, 발행 payload는 RGB 중심; 본문 5.2.2 |
| CSC-2 화재 데이터 처리 | 화재 자료 저장 | Redis 이벤트 처리, S3 이미지·DB 정보 저장 | `backend/app/fire_detect_listener.py` · `FireDetectListener._watch_loop`, `_process_event_sync`, `_upload_image_to_s3_sync`, `_save_event_to_db_sync`; 모델 | 연결 확인·외부 미검증 | lifespan에서 시작; S3 실패와 DB 저장 분리, IR 미연결; 본문 5.2.3 |
| CSC-2 화재 데이터 처리 | 화재 목록 조회 | 상태별 화재 이벤트 목록 제공 | `backend/app/api/v1/endpoints/fire_events.py` · `list_fire_events`, `_serialize_fire_event` | 연결 확인 | routers→fire_events, FiresPage GET; 본문 5.2.4 |
| CSC-2 화재 데이터 처리 | 화재 상세 조회 | 발생 시각·위치·드론·이미지 제공 | `backend/app/api/v1/endpoints/fire_events.py` · `get_fire_event_detail`, `_serialize_fire_event_detail` | 연결 확인 | 선택 이벤트 GET; RGB S3 URL, in_progress; 본문 5.2.5 |
| CSC-2 화재 데이터 처리 | 화재 의심 건수 조회 | 메일 발송 후 미확정 이벤트 집계 | `backend/app/api/v1/endpoints/fire_events.py` · `get_suspected_fire_event_count` | 등록·UI 미호출 | 별도 dashboard helper가 같은 조건 집계; 본문 5.2.6 |
| CSC-2 화재 데이터 처리 | 화재 판정 저장 | 실제 화재·오탐지·미확정 상태 저장 | `backend/app/api/v1/endpoints/fire_events.py` · `update_fire_event_status`, `_status_to_confirmation`; `backend/app/api/v1/helpers.py` · `sync_cached_confirmation` | 연결 확인 | FiresPage PATCH→Y/N/NULL·commit; 본문 5.2.7 |
| CSC-2 화재 데이터 처리 | 확산 예측 좌표 전송 | 외부 예측 시스템에 화재 좌표 전달 | `mavlink/fastapi_image_upload.py` · `upload_fire_detection` 내부 TCP block | 연결 확인·외부 운용 미검증 | 원문에는 사용 확인 진술; sendall만 있고 응답 없음; 본문 5.2.8 |
| CSC-3 드론 데이터 처리 | 텔레메트리 수신 | UDP JSON 수신·정규화·Redis 발행 | `mavlink/drone_telemetry_rx.py` · `main`, `parse_udp_json`, `build_stream_messages`, `publish_message`, `update_drone_status` | 연결 확인·함수 일부 검증 | Compose command; binary MAVLink 아님; 본문 5.3.2 |
| CSC-3 드론 데이터 처리 | 상태·경로 저장 | 드론 자료 DB 저장 및 경로 캐시 갱신 | `backend/app/redis_consumer.py` · `RedisStreamConsumer`, `_cache_drone_position`, `_save_telemetry_rows`; `backend/app/realtime.py` · `RealtimeHub` | 연결 확인 | lifespan 소비; 상태 해시 생산자는 UDP 수신기와 공유; 본문 5.3.3 |
| CSC-3 드론 데이터 처리 | 위치·배터리 제공 | 실시간 위치와 배터리 SSE 제공 | `backend/app/api/v1/endpoints/drones.py` · `stream_drone_position`, `stream_drone_battery`, `_latest_position_rows`, `_latest_battery_rows`; RealtimeHub | 연결 확인·hub 일부 검증 | drones.router2 등록, MapPage 구독; 본문 5.3.4 |
| CSC-4 지도·히트맵 처리 | 지도 데이터 조회 | 드론 경로·배터리·화재 지점 통합 | `backend/app/api/v1/endpoints/map_data.py` · `get_map_overview`, `_get_drone_paths`, `_get_latest_battery_by_drone`, `_get_fire_detections` | 연결 확인 | overview에서 Redis·DB 합성; 본문 5.4.2 |
| CSC-4 지도·히트맵 처리 | 히트맵 수신·가공 | 예측 이미지 저장·투명 처리·이벤트 발행 | `mavlink/fastapi_image_upload.py` · `upload_heatmap_image`; upload helper | 연결 확인·가공 제한 | Redis 발행 후 R≤120 투명화, alpha 보존 조건 미보장; 본문 5.4.3 |
| CSC-4 지도·히트맵 처리 | 히트맵 제공 | 프레임 정보 SSE 및 이미지 응답 | `backend/app/api/v1/endpoints/heatmaps.py` · `stream_heatmaps`, `get_heatmap_image`, `_format_heatmap_payload`, `_heatmap_image_path` | 연결 확인 | SSE·image GET→MapPage overlay; 본문 5.4.4 |
| CSC-5 알림·메일 처리 | 수신자 관리 | 이메일 검증·등록·조회·변경·삭제 | `backend/app/api/v1/endpoints/notification_recipients.py` · CRUD handler; `backend/app/fire_confirmation.py` · `normalize_and_validate_emails` | 연결 확인 | AlertsPage 호출; 이메일 정규화·활성 상태 변경; 본문 5.5.2 |
| CSC-5 알림·메일 처리 | 확인 메일 발송 | 이미지·확인 링크 발송 및 결과 기록 | `backend/app/fire_confirmation.py` · `send_confirmation_emails_for_event`, `FireConfirmationMailer.send_fire_confirmation_email`; `fire_events.py` · `send_fire_event_confirmation_emails` | 조건부 연결 | 리스너 호출·수동 POST 등록, 활성 수신자·S3 URL·SMTP 설정 필요; 본문 5.5.3 |
| CSC-5 알림·메일 처리 | 메일 응답 처리 | 확인 토큰 검증 및 화재 판정 저장 | `backend/app/fire_confirmation.py` · `apply_confirmation_decision`; `backend/app/api/v1/endpoints/fire_events.py` · `confirm_fire_event`; helpers | 연결 확인 | 토큰 hash·행 잠금·최초 판정 보존·HTML; 본문 5.5.4 |
| CSC-6 대시보드 집계 | 종합 지표 조회 | 화재·드론 현황과 기간 통계 집계 | `backend/app/api/v1/endpoints/dashboard.py` · `get_dashboard_summary`; `backend/app/api/v1/endpoints/utils/dashboard.py` · 집계 함수 | 연결 확인 | Dashboard→summary→helper, 별도 집계 테이블 미사용; 본문 5.6 |
| CSC-7 공통·운영 지원 | 실행·API 관리 | 앱 기동, 라우터 등록, 작업 시작·종료 | `backend/main.py` · `lifespan`, `app`; `backend/app/api/v1/routers.py` · `router`; `backend/app/app_state.py` | 연결 확인 | 활성 endpoints 전체 등록, current_endpoints 제외; 본문 5.7.2 |
| CSC-7 공통·운영 지원 | DB·스키마 관리 | DB 세션 및 스키마 변경 관리 | `backend/app/db.py` · `get_db_session`, `SessionLocal`, `Base`; `backend/app/models/`; `backend/alembic/env.py`, `versions/` | 연결 확인·운영 지원 | 모델 import·DB session 연결, migration 별도 수행; 본문 5.7.3 |
| CSC-7 공통·운영 지원 | 배포·모니터링 | 서비스 실행, 지표·로그 수집 구성 | `docker-compose.yml`; `monitoring/`; `backend/main.py`·업로드 앱 Instrumentator; `mavlink/logging_config.py` · `get_logger` | 부분 연결 | backend 구조화 로거 미호출, 전체 관측 체인 미기동; 본문 5.7.4 |
| 관련 CSC 공통 | 대체 라우터 | 기존 API 일부를 별도 구성 | `backend/app/api/v1/current_endpoints/` · `router.py` 및 선택 handler 재노출 | 미사용·미등록 | 현재 routers.py에서 import/include 없음; 본문 5.7.5 |
| CSC-2·7 관련 | 미호출 함수 | 메타데이터 파싱 및 backend 로그 구성 | `mavlink/utils/fastapi_image_upload.py` · `parse_metadata`, `metadata_value`; `backend/app/logging_config.py` · `get_logger` | 호출 미확인 | 두 helper는 import되나 활성 호출 없음; 업로드 다른 helper는 사용; 본문 5.7.5 |
| CSC-1 관련 | 미참조 스타일·자산 | 별도 스타일·이미지 보관 | `frontend/src/App.css`, `frontend/src/assets/`, `frontend/public/icons.svg`, `frontend/public/icons/drone.svg` | 활성 참조 미확인 | main은 index.css 사용, 드론 마커는 코드 생성; 본문 5.7.5 |
| 관련 CSC 공통 | 과거 구현·시험 도구 | 과거 송수신·배포 및 수동 시험 | `currently-no-use/`, `testcode/`, `test/`, `mavlink/*test_sender.py` | 제품 실행 미연결·모의 지원 | 활성 Compose 송신 서비스는 주석; 시험 미실행; 본문 5.7.5 |

## 4. 진입점·호출 관계·주요 데이터 흐름

### 4.1 실제 실행 범위

| 구간 | 확인한 연결 | 배제·제한 |
|---|---|---|
| 브라우저 | `frontend/index.html` → `src/main.tsx` → App → MainLayout·4개 페이지 | 미참조 자산·App.css는 기능 완료 근거에서 제외 |
| backend | Docker CMD `uvicorn main:app --host=0.0.0.0 --reload` → lifespan·routers | 실행 중 서비스 접속하지 않음 |
| 이미지 수신 | Compose `python fastapi_image_upload.py` → uvicorn `fastapi_image_upload:app` | 업로드하면 TCP·S3·SMTP로 이어질 수 있음 |
| 드론 수신 | Compose `python drone_telemetry_rx.py` → `main` | UDP JSON이며 pymavlink 사용 경로 아님 |
| migration | Alembic env → app.models → Base.metadata | 앱 기동과 별도; 적용하지 않음 |
| 관측 | 두 앱 Instrumentator → Prometheus targets → Grafana provisioning | 실제 지표 수집·대시보드 로딩 미확인 |
| 로그 | 업로드 Depends(get_logger) → 회전 JSON 파일 → Filebeat → Elasticsearch → Kibana | backend print 로그 전체를 이 경로에서 수집하는 것은 아님 |

### 4.2 탐지→화재 저장·알림 흐름

1. `/fire-detections/upload`는 metadata JSON을 해석하고 RGB·IR을 파일별 제한 내에서 저장한다.
2. `publish_completed_event`는 RGB 경로·추출 좌표·신뢰도·ID 중심 payload를 Redis fire_detect에 발행한다. 전체 탐지 객체 목록과 IR 파일 정보는 후속 이벤트에 실리지 않는다.
3. 업로드 함수는 같은 요청 안에서 좌표 TCP 전송을 최대 3회 시도한다. 별도 리스너의 DB 저장 결과를 기다리지 않는다.
4. `FireDetectListener._watch_loop`는 시작 cursor `$`에서 새 메시지를 읽고 `_process_event_sync`를 executor에서 호출한다.
5. `_process_event_sync`는 로컬 파일 확인 후 S3 저장을 시도한다. 업로드 실패를 표시하고도 `_save_event_to_db_sync`를 호출한다.
6. DB 저장이 성공하면 메일 함수를 호출한다. 처리 결과는 메모리의 마지막 이벤트에 보관하며 raw/latest API가 이용한다.
7. 화면 조회는 DB를 기준으로 하고 메일 링크·화면 PATCH는 서로 다른 판정 정책으로 DB를 갱신한다.

이 흐름에는 분산 transaction·exactly-once·장애 후 누락 이벤트 자동 복원 보장이 없다. 업로드 성공·TCP send 성공·S3 업로드·DB commit·메일 발송·판정 완료를 각각 구분한다.

### 4.3 텔레메트리→지도·집계 흐름

1. UDP JSON 객체를 파싱하고 drone_id별 monotonic 간격을 검사한다.
2. `build_stream_messages`는 GLOBAL_POSITION_INT·VFR_HUD·BATTERY_STATUS·HEARTBEAT를 자료가 있는 종류만 생성한다.
3. HEARTBEAT는 Redis 상태 hash·last-seen zset을 갱신한다. 각 메시지는 payload 안 data JSON 문자열 형태로 XADD한다.
4. RedisStreamConsumer는 XREADGROUP으로 배치를 가져오고 위치 메시지를 Redis list와 hub에 먼저 반영한다.
5. 정규화 행을 DB에 INSERT IGNORE한다. DB 오류는 내부에서 출력하고 반환하기 때문에 이후 성공 ID ACK가 가능하다.
6. 지도 overview는 캐시 경로 또는 stream scan과 DB 화재·배터리를 통합한다. 위치 SSE는 hub, 배터리 SSE는 DB 주기 조회이다.
7. Dashboard helper는 별도 시간 범위·최신 상태 기준으로 집계한다. 지도 마커 수와 Active 드론 수는 같은 기준이 아니다.

### 4.4 예측 이미지 흐름

외부 예측기는 좌표를 받는 상대이며 예측 알고리즘은 이 저장소에서 확인하지 못한다. GMS는 `/heatmap/upload`로 받은 최대 6개 필드의 존재 이미지들을 순서대로 저장한다. 누락 필드는 제외하고 프레임 인덱스를 재부여한다. Redis 발행 후 픽셀 alpha 가공을 수행한다. `heatmaps.stream_heatmaps`는 최신 1건 replay 또는 신규 이벤트를 전송하고 MapPage가 image URL을 GET하여 투영·표시한다. 파일 가공 전에 이벤트가 발행되므로 메타데이터와 가공 완료 시점이 일치하지 않는다.

### 4.5 사용자 조작·상태 관리

| 조작 | 함수·연결 | 처리 완료 경계 |
|---|---|---|
| Dashboard 진입 | Dashboard effect → apiClient.get | HTTP 응답을 React state에 반영; 지표 원천 정상 여부 별도 |
| 지도 드론 선택 | toggleActiveDrone → DroneFocus | 지도 카메라 제어만 수행 |
| 최신 히트맵 | loadLatestHeatmap → replay true·request counter → 새 EventSource | 외부 예측 실행 요청 없음 |
| 히트맵 중지 | clearHeatmap → overlay null·replay false | 새 이벤트 구독은 유지 |
| 화재 선택 | handleSelectFire → 상세 GET → mergeFireDetail | 늦은 응답이 다른 선택을 덮지 않도록 ID 확인 |
| 화재 판정 | handleUpdateStatus → PATCH → 성공 시 로컬 변경 | 실패 시 alert·변경 중단 |
| 수신자 관리 | handleSubmit/handleDelete/toggleActive | API 성공 후 목록 갱신; 모의 모드는 메모리만 변경 |
| 설정 저장 | MainLayout.handleSaveBaseUrl → setApiBaseUrl | Axios defaults만 변경; API_BASE_URL 상수·SSE는 그대로 |

화면 전역 저장소·브라우저 영속 저장 구현은 확인하지 못한다. 페이지 이동 시 effect cleanup으로 interval·EventSource를 닫는다. 화재·수신자 목록은 주기 조회가 아니므로 다른 사용자 변경의 즉시 반영을 보증하지 않는다.

## 5. 주요 설계 근거·필드·설정 추적

### 5.1 핵심 결정과 근거

| 본문 설계 내용 | 파일·심볼 | 분석 결론 |
|---|---|---|
| 실제 URL에 /api/v1 prefix 없음 | `backend/app/api/v1/routers.py`, `backend/main.py` · include_router | 파일 배치와 외부 경로 구별 |
| 모의 모드 기본 동작 | `frontend/src/api/config.ts` · USE_MOCK_DATA | 정확한 문자열 false 이외는 모의 |
| RGB·IR 실행상 필수 | `mavlink/fastapi_image_upload.py` · upload_fire_detection | File(None) 선언만으로 선택 입력이라 판단할 수 없음 |
| confidence 추출 | 같은 파일 · 객체 순회 | `class == Fire`의 마지막 `conf`; 최대값 아님 |
| fire cursor 정책 | `backend/app/fire_detect_listener.py` · _watch_loop | `$` 시작, 처리 후 메모리 cursor만 갱신 |
| telemetry DB ACK 경계 | `backend/app/redis_consumer.py` · process_batch, _save_telemetry_rows, consume_messages | DB 실패를 ACK 조건과 분리하여 기록 |
| 첫 메일 응답 우선 | `backend/app/fire_confirmation.py` · apply_confirmation_decision | row lock·이미 확정이면 이벤트 유지 |
| 화면 재판정 허용 | `backend/app/api/v1/endpoints/fire_events.py` · update_fire_event_status | 기존 Y/N/NULL을 덮어쓸 수 있음 |
| 히트맵 투명화 | `mavlink/fastapi_image_upload.py` · upload_heatmap_image | R≤120; 주석 설명 불일치 |
| 좌표계 변환 | `frontend/src/pages/MapPage.tsx` · coordinateFromHeatmapPoint | 범위로 degree/EPSG:3857 판단 |
| 위치 SSE queue | `backend/app/realtime.py` · RealtimeHub.publish | 큐가 차면 이전 항목 제거 |
| 배터리 원천 | `backend/app/api/v1/endpoints/drones.py` · _latest_battery_rows | DB 최근 200행, 드론별 최신, 시간 제한 없음 |
| 지도 자료 통합 | `backend/app/api/v1/endpoints/map_data.py` · get_map_overview | Redis 경로·상태와 DB 배터리·화재 결합 |
| 지연 지표 의미 | `backend/app/api/v1/endpoints/utils/dashboard.py` · _average_delay_seconds | 수신−촬영 시각, 화면 렌더 지연 아님 |
| health 의미 | `backend/app/api/v1/endpoints/system.py` · health | healthy 문자열 고정, task 플래그 반환 |

### 5.2 설정의 기본값과 Compose 값

| 항목 | 정의 위치 | 기본/상수 및 Compose 적용 |
|---|---|---|
| HTTP 업로드 | `mavlink/fastapi_image_upload.py` · HTTP_HOST/PORT | 기본 0.0.0.0:8000, Compose host 14551 |
| UDP 수신 | `mavlink/drone_telemetry_rx.py` · UDP_HOST/PORT/BUFFER_SIZE | 기본 0.0.0.0:14550, buffer 65535 |
| 샘플링 | 같은 파일 · JSON_SAMPLE_INTERVAL_SEC | 기본 2초, Compose 0.2초 |
| simtime | 같은 파일 · SIMTIME_UNIT | 기본 seconds, Compose seconds; ms 별칭 허용 |
| 텔레메트리 DB 저장 | `backend/app/redis_consumer.py` · DRONE_TELEMETRY_DB_ENABLED | 기본 true, 0/false/no로 비활성 |
| 경로·상태 TTL | redis_consumer·drone_telemetry_rx | 기본 86400초; 경로 기본 1000점 |
| 드론 소비 | RedisStreamConsumer.__init__ | 기본 100건, 5000ms blocking, 처리 후 0.01초 |
| 업로드 최대값 | `mavlink/utils/fastapi_image_upload.py` · MAX_UPLOAD_BYTES | 기본·Compose 모두 20971520 bytes, 파일당 |
| SSE | drones·heatmaps 함수 query | 위치·히트맵 heartbeat 15초, 배터리 기본 2초; UI는 0.5초 |
| UI 주기 | Dashboard·MapPage 상수/effect | 10초·overview 1초·히트맵 프레임 1초 |
| SMTP | FireConfirmationMailer.from_env | 기본 smtp.gmail.com:587, TLS true, socket timeout 30초 |
| 이미지 경로 | 업로드 앱·app_state·heatmaps·Compose | RGB `/app/images`, IR `/app/images/irs`, heatmap `/app/images/heatmaps` |
| API base URL | frontend config·MainLayout | Axios 초기 fallback 없음, 설정창 fallback만 있음 |
| Redis stream 이름 | main·수신기·map_data·streams·heatmaps | drone_telemetry/fire_detect/heatmap 기본, 변수명 차이 있음 |

문서는 자격정보 값과 실제 사용자 이메일을 포함하지 않는다. 로컬 frontend 모드 false를 확인하였으나 Compose 실행 시 상위 환경값이 주입될 수 있으므로 ‘현재 운영 중인 실데이터 모드’로 단정하지 않는다. 루트 환경에는 검색한 VITE_USE_MOCK_DATA 행이 없었다. 실제 resolved Compose 환경과 프로세스 환경은 확인하지 않는다.

### 5.3 스키마와 저장 관계

| 저장 대상 | 정의·처리 근거 | 관계·검토 사항 |
|---|---|---|
| 화재 이벤트 | `backend/app/models/fire_event.py` · FireEvent | event_id 64자 unique, redis_stream_id unique, 좌표·신뢰도 Decimal, raw_payload JSON |
| 이미지 | 같은 파일 · FireEventImage | event FK, event+image_uid unique, S3 bucket+key unique; IR 행 생성 경로 없음 |
| 메일·수신자 | 같은 파일 · NotificationRecipient, FireEventEmailNotification | 활성 수신자, 토큰 해시·발송·응답, 이벤트별 이메일 unique |
| 텔레메트리 | `backend/app/models/drone_telemetry.py` · DroneTelemetry | stream ID unique, 원본과 정규화 좌표 동시 보존 |
| 세션 | `backend/app/db.py` · engine, SessionLocal, get_db_session | pool_pre_ping, 호출별 close, commit은 caller |
| 모델 등록 | `backend/app/models/__init__.py`; `backend/alembic/env.py` | 모델을 import해 Base.metadata 구성 |
| 현행 migration | `backend/alembic/versions/` | 정적 head b4e8c1d2a690, dashboard_aggregates 제거; 실제 적용 미확인 |
| 파일·cache | Compose volumes 및 Redis cache helper | MySQL named volume, 이미지 bind mount; Redis 영속 volume 명시 없음 |

전체 migration chain의 정적 revision 관계는 읽어 확인하며 DB를 변경하는 Alembic 명령은 실행하지 않는다. 이미지 chunk·checksum·object version·etag 열 제거 이력이 있으므로 초기 migration만 보고 현행 스키마에 포함하지 않는다.

## 6. 불일치·부분 구현·확인 필요 사항

### 6.1 공식 정의 및 기존 문서와 코드의 차이

| 사항 | 자료의 설명 | 현재 코드 근거·기술 방침 |
|---|---|---|
| 식별자·계층 | GMS 공식 표는 CSC만 번호화, 보조 항목도 CSU 열에 기재 | CSCI/CSU/문서 ID와 보조 4행 소속은 [확인 필요]; 임의 번호 미생성 |
| 전체 시스템 분류 | 예시 1.2.2에 4개 CSCI 표현 | 이번 사용자 범위인 5개 CSCI 적용 |
| TCP 사용 확인 | 공식 표에 ‘연결됨·사용 확인’, 외부 예측 회신 진술 | 진술을 보존하되 이번 검증은 정적 연결까지만, 운용 재검증 미수행 |
| 수신자 변경 | 공식 책임은 이메일 등록·조회·변경·삭제 | 현행 PATCH는 is_active만 수정; 이메일 주소 수정과 구별 |
| 프런트 가이드 | 향후 API 연결, /alerts·/fires·/drones 등 안내 | 현행 /notification-recipients·/fire-events·/map/overview 사용 |
| 미니 지도 가이드 | Carto 타일·Polyline·비행 경로 설명 | 현행 OpenStreetMap 타일·화재 마커; Dashboard Polyline·드론 마커 없음 |
| 설정 가이드 | base URL fallback 및 UI 변경 안내 | Axios fallback 없음, 변경은 Axios만 반영하여 SSE와 분리 |
| 가공 주석 | RGB 모두 10 이하 검정 픽셀 투명화 | 실행 조건은 R≤120 |
| 지연 표시 | 평균 표시 지연시간 | 실제 계산은 수신−촬영 시각; 렌더 시간 아님 |
| 실제 화재 비율 주석 | ×100 설명 | 실행은 0~1 비율 |
| current_endpoints README | frontend 사용 subset | 파일 자체도 기본 미등록을 명시하며 실제 routers는 endpoints 등록 |
| 메타데이터 helper | parse_metadata의 400 처리 구현 존재 | 실제 업로드는 helper를 호출하지 않고 json.loads 직접 사용 |

### 6.2 실제 구현의 제약과 불일치

아래는 확정된 새 설계가 아니라 현재 코드에서 확인한 제한·확인 항목이다. 코드 수정 제안은 작성 범위에 포함하지 않는다.

| 항목 | 파일·심볼 | 관측·분석 결과 | 확인 필요 범위 |
|---|---|---|---|
| IR 후속 처리 | upload_fire_detection·FireDetectListener | IR은 로컬 저장, Redis/DB/S3/화면은 RGB 중심 | IR의 정식 후속 활용 범위 |
| metadata 오류 | upload_fire_detection | json.loads가 try 밖; metadata None·잘못된 JSON은 명시 400 경로 없음; 예외 블록 logger.exception() 인자 누락 | 오류 응답 계약 |
| 탐지 신뢰도 | upload_fire_detection·test_image_upload_fastapi | 실행은 conf, 시험은 confidence; 마지막 Fire 값 사용 | 탐지 CSCI 필드·선택 기준 |
| GPS 의미·형 | upload_fire_detection TCP block | gps 값을 바로 좌표로 사용, round 앞 수치 변환 없음 | 기체 좌표/화점 좌표, number/string 계약 |
| 업로드 성공 의미 | upload_fire_detection | TCP 실패 후에도 ok=true, 리스너 저장 완료 대기 없음 | 호출자가 성공을 해석하는 기준 |
| TCP 응답·상관관계 | TCP block·upload_heatmap_image | recv 없음, 송신에 event/request ID 없음, heatmap에 화재 FK 없음 | 전송 수락·예측 완료·연결 대상 합의 |
| 화재 누락·재처리 | FireDetectListener._watch_loop | `$` 시작, 영속 cursor 없음, 단계 실패 결과여도 cursor 진행 가능 | 재기동·Redis 장애·처리 실패 복구 정책 |
| DB 실패와 ACK | RedisStreamConsumer._save_telemetry_rows·process_batch | DB rollback 후 예외 삼킴, processed_ids ACK 가능 | 영속화 실패 자료 보존 정책 |
| pending 복원 | RedisStreamConsumer.consume_messages | `>` 읽기, XCLAIM/XAUTOCLAIM 경로 없음 | 실패 메시지 재소비 |
| 상태 0 | build_heartbeat_message | 숫자 0이 or 선택에서 빠져 None; 격리 실행 재현 | DISARMED 숫자 계약 |
| HUD 고도 | build_vfr_hud_message·_build_telemetry_row | m로 발행한 VFR_HUD alt도 DB 공통 변환에서 /1000 | 메시지별 정규화 단위 |
| 호환 속도 | build_global_position_message·build_vfr_hud_message | va를 vx·groundspeed로 복제, vy/vz/climb=0 | 실제 물리량과 호환 필드 구분 |
| 숫자·좌표 유효성 | to_float·_normalize_coordinate | 유한값 검사 없음, 범위초과 좌표에 1e7 보정 | NaN/Inf·잘못된 도 좌표 처리 |
| 시간대 | now_str·_parse_datetime·dashboard helper | 로컬 시간 문자열·naive UTC·KST 집계 혼용 | 송신·서버 시간대·시계 동기화 |
| ID 길이 | safe_id·FireEvent·FireEventImage | helper 최대 80자, DB ID 64자 | 긴 ID 수락·DB 실패 동작 |
| 프레임 의미 | upload_heatmap_image | 전달된 파일만 재번호, 10분 배수 라벨 생성 | 누락 프레임·실제 예측 시각 |
| 발행·가공 순서 | upload_heatmap_image | Redis 발행 후 픽셀 저장 | 가공 전 노출·가공 실패 후 이벤트 잔존 |
| alpha·파일 형식 | upload_heatmap_image·normalize_image_format | JPG 등 허용 확장자로 덮어쓰기, imwrite 성공값 미검사 | 투명도 보존·gray image 처리 |
| CRS | coordinateFromHeatmapPoint | 수치 범위 기반 판별, 명시 CRS 필드 없음 | 예측 측 EPSG·좌표 순서 합의 |
| 메일 원자성 | send_confirmation_emails_for_event | token 저장·SMTP·sent 상태 각각 처리 | 전송 후 DB 실패·재발송 정합성 |
| 판정 정책 | apply_confirmation_decision·update_fire_event_status | 메일 최초 판정 보존, 화면은 재판정·NULL 복원 허용 | 다중 사용자·판정 이력·일관성 |
| token 정책 | apply_confirmation_decision | 토큰 만료 없음, GET이 판정 변경, 인증 추가 없음 | 승인 보안·권한 요구 |
| raw_payload 판정 | update_fire_event_status | DB 판정 열과 메모리 캐시 갱신, DB raw_payload 직접 갱신 없음 | raw JSON 소비자의 최신성 |
| 화면 최신성 | Dashboard·MapPage·FiresPage | Dashboard 오류 후 이전 값·고정 정상 배지, 지도 poll/SSE 경쟁, 목록 주기조회 없음 | 오래된 자료 표시·연결 상태 UX |
| battery 최신성 | _latest_battery_rows·map_data | 최근 행 수 제한만 있고 최대 경과 시간 없음 | 오래된 배터리 표시 정책 |
| 평균 battery 상한 | _average_battery_percent | 음수 제외하나 100 초과 제외 없음 | 외부 soc 범위·이상값 처리 |
| 다중 프로세스 | RealtimeHub·app_state | hub·최신 화재 캐시 프로세스별 | worker 확장·구독 일관성 |
| health·준비 상태 | system.health·Compose | healthy 고정 문자열·플래그, DB/S3/SMTP 검증 없음; Redis readiness gate 없음 | 실제 준비상태·운영 진단 |
| 보관·삭제 | 모델·Compose·업로드 helper | 업무 데이터·로컬 이미지 자동 보존기간 없음, Redis 영속 volume 없음 | 용량·재시작 보존 정책 |
| 설정 변수명 | main·map_data·streams | DRONE_STREAM_KEY/STREAM_KEY, FIRE_STREAM_KEY/RAW_STREAM_KEY 분리 | 사용자 지정 stream 일관성 |

### 6.3 대응 구현을 확인하지 못한 범위

공식 24개 CSU에는 대응하는 파일 또는 모듈을 모두 찾는다. 따라서 공식 CSU 전체를 근거 없이 ‘미구현’으로 분류하지 않는다. 다만 다음 책임 확장·세부 후속 흐름의 대응 구현은 조사한 활성 frontend/backend/mavlink/Compose 범위에서 확인하지 못한다.

| 조사 대상 | 확인 결과 |
|---|---|
| IR S3 저장·DB 이미지 조회·관제 표시 | RGB 중심 이벤트 이후 대응 구현을 확인하지 못함 |
| 탐지 신경망 추론·화재 확산 계산 | GMS에서 대응 구현을 확인하지 못함; 외부 CSCI 책임 |
| 다중 소방 드론 임무 제안 수신·승인·지령 | 라우팅 화면·등록 API·socket 출력에서 대응 구현을 확인하지 못함 |
| UAV 이륙·착륙·귀환·조종·제어권 | 활성 코드에서 대응 구현을 확인하지 못함 |
| ROS2 topic/service·Simulink wrapper | 활성 의존성·진입점에서 대응 구현을 확인하지 못함 |
| 장애 후 자동 누락 복구·업무 ACK | 영속 checkpoint·pending reclaim·TCP 업무 응답 대응 구현을 확인하지 못함 |
| backend 구조화 로거 연결 | 함수는 있으나 import·호출을 확인하지 못함 |

## 7. 수행한 검증과 수행하지 않은 검증

### 7.1 실제 수행 내역

| 검증 | 방법 | 실제 결과·범위 |
|---|---|---|
| Git 기준 | git status --short, branch --show-current, rev-parse HEAD | develop·명시 커밋, 최초 tracked 변경 없음; 입력 2개 미추적 |
| 구조·호출 | rg 파일·심볼·import·router·Compose command 검색과 소스 열람 | 공식 24개 CSU·보조 4행 대응, 활성/비활성 경로 분리 |
| Python 구문 | backend·mavlink·testcode·test의 .py에 `ast.parse` | 52개 통과; import·서버 시작 없음 |
| 프런트 타입 | frontend에서 `node node_modules/typescript/bin/tsc --project tsconfig.app.json --noEmit --incremental false` | exit code 0; 산출 JS·프로젝트 설정 변경 없음 |
| 텔레메트리 순수 처리 | 원본 AST에서 함수·상수만 분리하여 메모리 실행 | JSON 객체 허용·배열 거부, 위치 120.5m→120500mm, simtime 1.5s→1500ms, soc 0.5→50%, 전압 24V→24000mV, 상태 2→MC_MODE_FLYING 확인 |
| 드론별 샘플링 | 간격 0.2초에서 동일/다른 drone_id 호출 | 동일 드론 0.1초 후 제외, 다른 드론은 수용 |
| 숫자 상태 0 경계 | `build_heartbeat_message({vehicle_status:0})` 상당 입력을 Python dict로 호출 | None 반환 재현; 상태 0 문제를 관측 결과로 기록 |
| 위치 hub | RealtimeHub를 메모리 실행, 크기 2 큐에 3건 publish | 오래된 1건 제거, 남은 2건 확인, unsubscribe 후 subscriber 0 |
| 문서 QA | 목차·표 순번·공식 행 포괄·파일 경로·입력 해시·Git 변경 범위 검사 | 최종 작성 문서에 반영 |

격리 실행은 원본 AST 함수 구현을 사용하되 redis import·main·socket·DB·SMTP·S3 객체를 초기화하지 않는다. 이런 함수 검증은 전체 앱 단위시험·통합시험을 대신하지 않는다. 본 검증용 실행은 임시 메모리 코드이며 소스 시험 파일을 추가하지 않는다.

### 7.2 기존 시험자료의 범위와 한계

| 파일 | 확인 내용 | 수행하지 않은 이유·해석 |
|---|---|---|
| `testcode/test_backend.py` | localhost health 200 검사, dashboard 함수 pass | 실행 서비스 상태 검사이며 집계 검증 없음 |
| `testcode/test_image_upload_fastapi.py` | localhost 업로드 서버에 RGB·IR 전송, ok 검사 | 실제 backend·TCP·S3·SMTP 처리 가능; conf 필드 불일치 |
| `testcode/conftest.py` | PIL로 이미지 메모리 생성 | 모의 이미지이며 실제 탐지 검증 아님 |
| `test/test.py` | OpenCV 픽셀 가공 및 출력 파일 생성 | 제품 경로 테스트가 아니며 실행하지 않음 |
| `mavlink/drone_tx_test_sender.py` | 모의 UDP 자료 전송용 | 실제 UAV 연동 근거 아님; 실행하지 않음 |
| `mavlink/fastapi_image_upload_test_sender.py`, `mavlink/fastapi_heatmap_upload_test_sender.py` | 수동 업로드 시험 지원 | 외부 전송·서버 처리 부수효과 가능; 실행하지 않음 |

### 7.3 미수행 검증

Docker 이미지 pull·서비스 기동·DB 연결·Alembic 적용·HTTP 업로드·메일 발송·S3 객체 생성·예측 TCP 접속·실물 UAV 제어는 수행하지 않는다. 브라우저 실제 렌더, 프런트 production build, lint, dependency 취약점 검사, 장애 주입, 데이터량·성능·운용 신뢰성 시험도 수행하지 않는다. 본 작업 목적은 설계 문서 작성이며 외부 장비·서비스 연동 성공의 증거를 만들지 않는다.

### 7.4 양식·내용 검토

1. 표지·관리·산출물·이력·편집 계획·목차·표/그림/수식 목록을 유지한다.
2. 1~7장, 4.3의 세 인터페이스 분류, 5.10의 데이터·통신·프로토콜·물리 특성, 부록 A~C를 유지한다.
3. 상세 CSC는 공식 7개 책임으로 재작성하며 CSU 명칭을 그대로 사용한다. 5.8·5.9의 비행제어·ROS2 고유 절은 삭제하지 않고 적용되지 않는 이유를 기술한다.
4. 공식 24개 CSU와 보조 4행을 모두 대응표에 포함한다. 본문은 역할·입출력·처리·예외·상태 중심이고 상세 코드 목록은 본 문서로 분리한다.
5. GMS CSCI·CSU·문서·요구·시험 ID를 임의 생성하지 않는다. 외부 알고리즘·성능·운용 실적을 GMS 구현으로 기재하지 않는다.
6. 코드 분석과 실제 수행 검증을 구분한다. 확인이 부족한 정보는 [확인 필요] 또는 미검증 범위로 표시한다.

## 8. 파일·심볼 위치 목록

다음은 주요 설계 근거의 분석 시점 위치이다. Python은 AST로 함수·클래스 시작 줄을 추출하고 프런트엔드는 선언 시작 줄을 기록한다. 자동 추출은 문서 탐색을 보조하며 앞 절의 호출 분석을 대체하지 않는다.

| 파일 | 심볼 | 시작 줄 |
|---|---|---:|
| `backend/main.py` | `lifespan` | 20 |
| `backend/app/fire_detect_listener.py` | `FireDetectListener` | 19 |
| `backend/app/fire_detect_listener.py` | `_upload_image_to_s3_sync` | 133 |
| `backend/app/fire_detect_listener.py` | `_save_event_to_db_sync` | 199 |
| `backend/app/fire_detect_listener.py` | `_process_event_sync` | 283 |
| `backend/app/fire_detect_listener.py` | `_watch_loop` | 387 |
| `backend/app/fire_confirmation.py` | `normalize_and_validate_emails` | 33 |
| `backend/app/fire_confirmation.py` | `FireConfirmationMailer` | 92 |
| `backend/app/fire_confirmation.py` | `send_confirmation_emails_for_event` | 208 |
| `backend/app/fire_confirmation.py` | `apply_confirmation_decision` | 342 |
| `backend/app/fire_confirmation.py` | `from_env` | 97 |
| `backend/app/fire_confirmation.py` | `send_fire_confirmation_email` | 129 |
| `backend/app/redis_consumer.py` | `RedisStreamConsumer` | 145 |
| `backend/app/redis_consumer.py` | `_cache_drone_position` | 204 |
| `backend/app/redis_consumer.py` | `_build_telemetry_row` | 247 |
| `backend/app/redis_consumer.py` | `_save_telemetry_rows` | 274 |
| `backend/app/redis_consumer.py` | `ensure_consumer_group` | 288 |
| `backend/app/redis_consumer.py` | `process_batch` | 319 |
| `backend/app/redis_consumer.py` | `consume_messages` | 343 |
| `backend/app/realtime.py` | `RealtimeHub` | 5 |
| `backend/app/realtime.py` | `publish` | 20 |
| `backend/app/db.py` | `get_database_url` | 8 |
| `backend/app/db.py` | `get_db_session` | 29 |
| `backend/app/models/fire_event.py` | `FireEvent` | 14 |
| `backend/app/models/fire_event.py` | `FireEventImage` | 80 |
| `backend/app/models/fire_event.py` | `NotificationRecipient` | 146 |
| `backend/app/models/fire_event.py` | `FireEventEmailNotification` | 177 |
| `backend/app/models/drone_telemetry.py` | `DroneTelemetry` | 14 |
| `mavlink/drone_telemetry_rx.py` | `should_process_packet` | 179 |
| `mavlink/drone_telemetry_rx.py` | `parse_udp_json` | 197 |
| `mavlink/drone_telemetry_rx.py` | `build_global_position_message` | 218 |
| `mavlink/drone_telemetry_rx.py` | `build_vfr_hud_message` | 246 |
| `mavlink/drone_telemetry_rx.py` | `build_battery_status_message` | 267 |
| `mavlink/drone_telemetry_rx.py` | `build_heartbeat_message` | 289 |
| `mavlink/drone_telemetry_rx.py` | `build_stream_messages` | 317 |
| `mavlink/drone_telemetry_rx.py` | `update_drone_status` | 334 |
| `mavlink/drone_telemetry_rx.py` | `publish_message` | 378 |
| `mavlink/drone_telemetry_rx.py` | `main` | 404 |
| `mavlink/fastapi_image_upload.py` | `lifespan` | 47 |
| `mavlink/fastapi_image_upload.py` | `upload_heatmap_image` | 99 |
| `mavlink/fastapi_image_upload.py` | `upload_fire_detection` | 253 |
| `mavlink/utils/fastapi_image_upload.py` | `normalize_image_format` | 44 |
| `mavlink/utils/fastapi_image_upload.py` | `safe_id` | 62 |
| `mavlink/utils/fastapi_image_upload.py` | `parse_metadata` | 74 |
| `mavlink/utils/fastapi_image_upload.py` | `metadata_value` | 88 |
| `mavlink/utils/fastapi_image_upload.py` | `save_upload_file` | 109 |
| `mavlink/utils/fastapi_image_upload.py` | `publish_completed_event` | 150 |
| `mavlink/logging_config.py` | `get_logger` | 50 |
| `backend/app/api/v1/endpoints/fire_events.py` | `confirm_fire_event` | 131 |
| `backend/app/api/v1/endpoints/fire_events.py` | `list_fire_events` | 189 |
| `backend/app/api/v1/endpoints/fire_events.py` | `get_recent_year_actual_fire_ratio` | 424 |
| `backend/app/api/v1/endpoints/fire_events.py` | `get_suspected_fire_event_count` | 517 |
| `backend/app/api/v1/endpoints/fire_events.py` | `update_fire_event_status` | 633 |
| `backend/app/api/v1/endpoints/fire_events.py` | `get_fire_event_detail` | 692 |
| `backend/app/api/v1/endpoints/notification_recipients.py` | `register_notification_recipients` | 115 |
| `backend/app/api/v1/endpoints/notification_recipients.py` | `list_notification_recipients` | 166 |
| `backend/app/api/v1/endpoints/notification_recipients.py` | `update_notification_recipient` | 177 |
| `backend/app/api/v1/endpoints/notification_recipients.py` | `delete_notification_recipient` | 199 |
| `backend/app/api/v1/endpoints/drones.py` | `_latest_battery_rows` | 294 |
| `backend/app/api/v1/endpoints/drones.py` | `stream_drone_battery` | 368 |
| `backend/app/api/v1/endpoints/drones.py` | `stream_drone_position` | 390 |
| `backend/app/api/v1/endpoints/map_data.py` | `_get_drone_paths` | 241 |
| `backend/app/api/v1/endpoints/map_data.py` | `_get_latest_battery_by_drone` | 307 |
| `backend/app/api/v1/endpoints/map_data.py` | `get_map_overview` | 439 |
| `backend/app/api/v1/endpoints/heatmaps.py` | `_heatmap_image_path` | 64 |
| `backend/app/api/v1/endpoints/heatmaps.py` | `_format_heatmap_payload` | 118 |
| `backend/app/api/v1/endpoints/heatmaps.py` | `get_heatmap_image` | 167 |
| `backend/app/api/v1/endpoints/heatmaps.py` | `stream_heatmaps` | 174 |
| `backend/app/api/v1/endpoints/dashboard.py` | `get_dashboard_summary` | 25 |
| `backend/app/api/v1/endpoints/utils/dashboard.py` | `_dashboard_status` | 160 |
| `backend/app/api/v1/endpoints/utils/dashboard.py` | `_average_delay_seconds` | 193 |
| `backend/app/api/v1/endpoints/utils/dashboard.py` | `_average_battery_percent` | 278 |
| `backend/app/api/v1/endpoints/utils/dashboard.py` | `_dashboard_drone_paths` | 394 |
| `backend/app/api/v1/endpoints/utils/dashboard.py` | `_monthly_fire_data` | 428 |
| `backend/app/api/v1/endpoints/utils/dashboard.py` | `_weekly_fire_data` | 448 |
| `backend/app/api/v1/helpers.py` | `sync_cached_confirmation` | 74 |
| `frontend/src/App.tsx` | `App` | 8 |
| `frontend/src/api/config.ts` | `API_BASE_URL` | 4 |
| `frontend/src/api/config.ts` | `USE_MOCK_DATA` | 7 |
| `frontend/src/api/config.ts` | `apiClient` | 9 |
| `frontend/src/api/config.ts` | `setApiBaseUrl` | 17 |
| `frontend/src/layouts/MainLayout.tsx` | `MainLayout` | 6 |
| `frontend/src/layouts/MainLayout.tsx` | `handleSaveBaseUrl` | 10 |
| `frontend/src/pages/Dashboard.tsx` | `Dashboard` | 101 |
| `frontend/src/pages/FiresPage.tsx` | `transformFireEvent` | 101 |
| `frontend/src/pages/FiresPage.tsx` | `FiresPage` | 145 |
| `frontend/src/pages/FiresPage.tsx` | `handleSelectFire` | 171 |
| `frontend/src/pages/FiresPage.tsx` | `handleUpdateStatus` | 208 |
| `frontend/src/pages/AlertsPage.tsx` | `AlertsPage` | 24 |
| `frontend/src/pages/AlertsPage.tsx` | `handleSubmit` | 44 |
| `frontend/src/pages/AlertsPage.tsx` | `handleDelete` | 78 |
| `frontend/src/pages/AlertsPage.tsx` | `toggleActive` | 92 |
| `frontend/src/pages/MapPage.tsx` | `coordinateFromHeatmapPoint` | 445 |
| `frontend/src/pages/MapPage.tsx` | `normalizeHeatmapOverlay` | 549 |
| `frontend/src/pages/MapPage.tsx` | `transformOverview` | 618 |
| `frontend/src/pages/MapPage.tsx` | `MapPage` | 764 |
| `frontend/src/pages/MapPage.tsx` | `loadLatestHeatmap` | 995 |
| `frontend/src/pages/MapPage.tsx` | `clearHeatmap` | 999 |

## 9. 등록된 HTTP API 전체 목록

backend/main의 활성 routers.py가 포함하는 endpoints의 decorator를 정적으로 추출한다. 업로드 앱은 별도 프로세스로 구분한다. 계측 도구가 등록하는 `/metrics`는 별도로 기록한다. 경로 변수는 원문을 유지하며 개인정보·실제 token 값은 포함하지 않는다.

| 앱 | 메서드·경로 | 파일·심볼·시작 줄 |
|---|---|---|
| backend | `GET /dashboard/summary` | `backend/app/api/v1/endpoints/dashboard.py` · `get_dashboard_summary` · 25 |
| backend | `GET /drones/active/count` | `backend/app/api/v1/endpoints/drones.py` · `get_active_drone_count` · 134 |
| backend | `GET /drones/telemetry` | `backend/app/api/v1/endpoints/drones.py` · `list_drone_telemetry` · 197 |
| backend | `GET /drones/messages/today` | `backend/app/api/v1/endpoints/drones.py` · `list_today_drone_warning_error_messages` · 222 |
| backend | `GET /drones/battery/stream` | `backend/app/api/v1/endpoints/drones.py` · `stream_drone_battery` · 368 |
| backend | `GET /drones/position/stream` | `backend/app/api/v1/endpoints/drones.py` · `stream_drone_position` · 390 |
| backend | `GET /fire-events/confirm` | `backend/app/api/v1/endpoints/fire_events.py` · `confirm_fire_event` · 131 |
| backend | `POST /fire-events/{event_id}/send-confirmation-emails` | `backend/app/api/v1/endpoints/fire_events.py` · `send_fire_event_confirmation_emails` · 175 |
| backend | `GET /fire-events` | `backend/app/api/v1/endpoints/fire_events.py` · `list_fire_events` · 189 |
| backend | `GET /fire-events/pending` | `backend/app/api/v1/endpoints/fire_events.py` · `list_pending_fire_events` · 213 |
| backend | `GET /fire-events/today/reviewed/count` | `backend/app/api/v1/endpoints/fire_events.py` · `get_today_reviewed_fire_event_count` · 233 |
| backend | `GET /fire-events/today/fire-confirmed/count` | `backend/app/api/v1/endpoints/fire_events.py` · `get_today_fire_confirmed_event_count` · 258 |
| backend | `GET /fire-events/recent-statistics` | `backend/app/api/v1/endpoints/fire_events.py` · `get_recent_fire_statistics` · 338 |
| backend | `GET /fire-events/recent-year/actual-fire-ratio` | `backend/app/api/v1/endpoints/fire_events.py` · `get_recent_year_actual_fire_ratio` · 424 |
| backend | `GET /fire-events/today/with-telemetry` | `backend/app/api/v1/endpoints/fire_events.py` · `list_today_fire_events_with_telemetry` · 448 |
| backend | `GET /fire-events/suspected/count` | `backend/app/api/v1/endpoints/fire_events.py` · `get_suspected_fire_event_count` · 517 |
| backend | `GET /fire-events/confirmation-completed/count` | `backend/app/api/v1/endpoints/fire_events.py` · `get_confirmation_completed_fire_event_count` · 544 |
| backend | `GET /fire-events/current-status` | `backend/app/api/v1/endpoints/fire_events.py` · `get_current_fire_event_status` · 571 |
| backend | `PATCH /fire-events/{event_id}` | `backend/app/api/v1/endpoints/fire_events.py` · `update_fire_event_status` · 633 |
| backend | `GET /fire-events/{event_id}` | `backend/app/api/v1/endpoints/fire_events.py` · `get_fire_event_detail` · 692 |
| backend | `GET /heatmaps/images/{image_name:path}` | `backend/app/api/v1/endpoints/heatmaps.py` · `get_heatmap_image` · 167 |
| backend | `GET /heatmaps/stream` | `backend/app/api/v1/endpoints/heatmaps.py` · `stream_heatmaps` · 174 |
| backend | `GET /map/drone-paths` | `backend/app/api/v1/endpoints/map_data.py` · `get_map_drone_paths` · 407 |
| backend | `GET /map/fire-detections` | `backend/app/api/v1/endpoints/map_data.py` · `get_map_fire_detections` · 424 |
| backend | `GET /map/overview` | `backend/app/api/v1/endpoints/map_data.py` · `get_map_overview` · 439 |
| backend | `POST /notification-recipients` | `backend/app/api/v1/endpoints/notification_recipients.py` · `register_notification_recipients` · 115 |
| backend | `GET /notification-recipients` | `backend/app/api/v1/endpoints/notification_recipients.py` · `list_notification_recipients` · 166 |
| backend | `PATCH /notification-recipients/{email}` | `backend/app/api/v1/endpoints/notification_recipients.py` · `update_notification_recipient` · 177 |
| backend | `DELETE /notification-recipients/{email}` | `backend/app/api/v1/endpoints/notification_recipients.py` · `delete_notification_recipient` · 199 |
| backend | `GET /mavlink/latest` | `backend/app/api/v1/endpoints/streams.py` · `get_latest_mavlink_message` · 18 |
| backend | `GET /raw/latest` | `backend/app/api/v1/endpoints/streams.py` · `get_latest_raw_udp_message` · 42 |
| backend | `GET /raw/latest/live` | `backend/app/api/v1/endpoints/streams.py` · `get_latest_raw_udp_message_live` · 85 |
| backend | `GET /` | `backend/app/api/v1/endpoints/system.py` · `root` · 10 |
| backend | `GET /health` | `backend/app/api/v1/endpoints/system.py` · `health` · 33 |
| 업로드 앱 | `GET /health` | `mavlink/fastapi_image_upload.py` · `health` · 76 |
| 업로드 앱 | `POST /heatmap/upload` | `mavlink/fastapi_image_upload.py` · `upload_heatmap_image` · 99 |
| 업로드 앱 | `POST /fire-detections/upload` | `mavlink/fastapi_image_upload.py` · `upload_fire_detection` · 253 |
| backend | `GET /metrics` | `backend/main.py` · Instrumentator.expose |
| 업로드 앱 | `GET /metrics` | `mavlink/fastapi_image_upload.py` · Instrumentator.expose |

## 10. 최종 남은 핵심 확인 사항

GMS CSCI·CSU·문서 ID와 보조 4행의 형상관리 지위를 우선 확인해야 한다. 외부 탐지·예측 제공자와 GPS 의미·수치형·conf·CRS·시각·프레임 의미를 대조해야 한다. 실제 배포 환경에서 적용한 모드·주소·stream 이름·DB revision 및 외부 연동 검증 근거는 별도 제출이 필요하다. IR 후속 사용과 판정 정책·실패 자료 복구·접근 통제의 승인 범위는 현행 코드만으로 확정하지 않는다.

원문 입력·소스·설정은 보존하며 생성 문서만 추가한다.
