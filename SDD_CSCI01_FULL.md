# 산불 대응 VTOL 무인항공기 통합 시스템

# CSCI-01 비행제어 및 자율비행 운용 소프트웨어 설계기술서

문서번호: **CAP-VTOL-CSCI01-SDD** 
버전: **Ver.0.3.1 — 검토 전 개정 초안** 
제정 기준일: **2026-11-08**
개정일: **2026-11-09** 
분석 기준: `/home/lab/VTOL_Project_Fianl`의 저장 소스·모델 및 `/home/lab/VTOL_V7_E2E`의 기존 시험자료 
문서 성격: 구현 역분석에 의한 설계 원고. 요구사항 승인·비행 인증·안전성 보증 문서가 아니다.

## 문서 작성·검토·승인

**표 1. 문서 관리 책임**


| 구분 | 담당 | 상태 |
|---|---|---|
| 초안 작성 | Codex 지원 소스·모델 정적 분석 | 작성, 사람 검토 전 |
| 기술 검토 | 프로젝트 담당자 | 검토 예정 |
| 승인 | 미확정 | 미승인 |
| 형상 기준 | [SOURCE_INVENTORY.md](../SOURCE_INVENTORY.md)의 파일별 SHA-256 | Git HEAD 확인 불가 |

원본 소스, Simulink 모델, 데이터 사전, 설정 및 시험 로그는 변경하지 않았다. 모델 실행·컴파일·빌드·신규 시험 없이 문서와 그림만 개정하였다. 프로젝트 담당자는 최종 Gazebo E2E, 자동·수동 제어권, 수동 비행 후 자동 RTH의 정상 수행을 확인하였다. 이 확인은 담당자 검증 완료 근거로 관리하며, 과거 로그 관측이나 파일 해시 일치와 구분한다. 그림 20개를 제작하여 본문에 삽입하였다. 실제 Simulink 캡처 9개는 8개 그림의 구현 참고 패널로 연결하였다. `Fianl`은 실제 배포 디렉터리 이름이다.

## 소프트웨어 산출물 목록

**표 2. 본 교열본 산출물**

| 파일 | 목적 | 관리 상태 |
|---|---|---|
| [SDD_CSCI01_REVIEWED.md](SDD_CSCI01_REVIEWED.md) | 전체 교열본 | Ver.0.3.1 |
| [PROOFREAD_CHANGELOG.md](PROOFREAD_CHANGELOG.md) | 문장·참조 변경이력 | Ver.0.3.1 |
| [A4_LAYOUT_PLAN.md](A4_LAYOUT_PLAN.md) | 전체 A4 조판 지침 | Ver.0.3.1 |
| [FIGURE_PLACEMENT_PLAN.md](FIGURE_PLACEMENT_PLAN.md) | 그림 20개 배치 지침 | Ver.0.3.1 |
| [TABLE_LAYOUT_PLAN.md](TABLE_LAYOUT_PLAN.md) | 표 37개 분할·폭 지침 | Ver.0.3.1 |
| [DOCUMENT_LINK_QA.md](DOCUMENT_LINK_QA.md) | 링크·번호 검사 | Ver.0.3.1 |
| [FINAL_REVIEW_CHECKLIST.md](FINAL_REVIEW_CHECKLIST.md) | 최종 검토 결과 | Ver.0.3.1 |
| [V3 파라미터 대응표](../V3/PARAMETER_MAPPING_V3.md) | 전체 142개 필드 원본 참조 | 변경 없음 |

## 제·개정 이력서

**표 3. 제·개정 이력**


| 제·개정일자 | 버전번호 | 개정내용 | 관련근거 |
|---|---|---|---|
| 2026-11-08 | 0.1 | 9개 CSC 기반 구현 역분석, 인터페이스·유도식·시험 추적 초안 | ref.pdf, 최종 소스·모델, 기존 E2E 자료 |
| 2026-11-09 | 0.2 | 담당자 결정 20건 반영, 제어식·파라미터 연결 정리, 핵심 설계도 7개 제작 | ../V2/V2_DECISION_LOG.md, ../V2/V2_CHANGELOG.md |
| 2026-11-09 | 0.3 | 그림 20개 완성, 구현 화면 연결, 본문 교열 및 파라미터 표 분리 | [V3_CHANGELOG.md](../V3/V3_CHANGELOG.md), [VISUAL_QA_V3.md](../V3/VISUAL_QA_V3.md) |
| 2026-11-09 | 0.3.1 | 최종 문장 교열, 참조 정정, 중복 설명 통합 및 A4 조판 준비 | PROOFREAD_CHANGELOG.md |

## 편집 분량 계획

**표 4. A4 편집 분량 배분**


| 구분 | 목표 페이지 | 주의사항 |
|---|---:|---|
| 표지·관리·목차 | 8 | 실제 페이지는 편집 후 확정 |
| 1장 | 6 | 체계 및 범위 |
| 2장 | 3 | 참조자료 |
| 3장 | 15 | 정책·제약 |
| 4장 | 20 | 구조·실행·인터페이스 |
| 5장 | 38 | MC5/FW5/천이5/구동기3/경로3/유도5/임무3/제어권3/통신3/연동3 |
| 6장 | 5 | 추적성 |
| 7장 | 2 | 용어·참고 |
| 부록 | 3 | 목록·데이터·추적 |
| 합계 | 100 | 목표이며 확정 조판 결과가 아님 |

5.5~5.7은 합계 11 페이지의 편집 목표이다. 실제 그림 제작, 표의 줄바꿈, 서체와 여백에 따라 분량이 달라지며 페이지를 맞추기 위한 반복 설명은 사용하지 않는다.

## 목차

페이지는 모두 **편집 후 확정**이다. 다음 목록은 현재 본문의 장·절 번호이다.
  - 1. 개요 — 편집 후 확정
  - 1.1 적용범위 — 편집 후 확정
    - 1.1.1 대상 시스템 식별 — 편집 후 확정
    - 1.1.2 CSCI-01 소프트웨어 식별 — 편집 후 확정
    - 1.1.3 개발 및 설계 범위 — 편집 후 확정
    - 1.1.4 타 CSCI와의 책임 범위 구분 — 편집 후 확정
  - 1.2 체계개요 — 편집 후 확정
    - 1.2.1 산불 대응 VTOL 무인항공기 개발 목적 — 편집 후 확정
    - 1.2.2 전체 시스템 구성 및 4개 CSCI 분류 — 편집 후 확정
    - 1.2.3 VTOL 무인항공기 운용개념 — 편집 후 확정
    - 1.2.4 CSCI-01의 시스템 내 역할 — 편집 후 확정
    - 1.2.5 체계 개발 경위 및 개발 환경 — 편집 후 확정
  - 1.3 문서개요 — 편집 후 확정
    - 1.3.1 문서 목적 — 편집 후 확정
    - 1.3.2 문서 구성 및 내용 요약 — 편집 후 확정
    - 1.3.3 문서 관리 및 주의사항 — 편집 후 확정
    - 1.3.4 설계식별자 부여 규칙 — 편집 후 확정
    - 1.3.5 인터페이스 식별자 부여 규칙 — 편집 후 확정
  - 2. 관련문서 — 편집 후 확정
  - 2.1 정부문서 — 편집 후 확정
    - 2.1.1 관련 정부문서 및 적용 여부 — 편집 후 확정
  - 2.2 비정부문서 — 편집 후 확정
    - 2.2.1 캡스톤디자인 프로젝트 요구사항 및 설계자료 — 편집 후 확정
    - 2.2.2 MATLAB/Simulink 관련 기술문서 — 편집 후 확정
    - 2.2.3 ROS2 관련 기술문서 — 편집 후 확정
    - 2.2.4 Gazebo 및 시뮬레이션 관련 기술문서 — 편집 후 확정
    - 2.2.5 비행제어 및 경로계획 관련 참고자료 — 편집 후 확정
  - 3. 소프트웨어 설계 시 고려사항 — 편집 후 확정
  - 3.1 설계 정책 — 편집 후 확정
    - 3.1.1 소프트웨어 개발 적용 모델 — 편집 후 확정
    - 3.1.2 모델 기반 설계 방법론 — 편집 후 확정
    - 3.1.3 개발 및 설계 자동화도구 — 편집 후 확정
    - 3.1.4 소프트웨어 모듈화 및 구성요소 설계 — 편집 후 확정
    - 3.1.5 MATLAB/Simulink 및 ROS2 통합 설계 방침 — 편집 후 확정
  - 3.2 상태와 모드 — 편집 후 확정
    - 3.2.1 시스템 운용 상태 — 편집 후 확정
    - 3.2.2 멀티콥터 및 고정익 비행모드 — 편집 후 확정
    - 3.2.3 MC→FW 및 FW→MC 천이모드 — 편집 후 확정
    - 3.2.4 자동·수동 비행모드 및 제어권 — 편집 후 확정
    - 3.2.5 자율비행 임무 진행 상태 — 편집 후 확정
    - 3.2.6 비정상 상태 및 운용 제한조건 — 편집 후 확정
  - 3.3 상용제품 활용방안 — 편집 후 확정
    - 3.3.1 MATLAB/Simulink 활용 — 편집 후 확정
    - 3.3.2 ROS2 미들웨어 활용 — 편집 후 확정
    - 3.3.3 Gazebo 시뮬레이션 환경 활용 — 편집 후 확정
    - 3.3.4 개발 및 운용 소프트웨어 구성 — 편집 후 확정
  - 3.4 보안방안 — 편집 후 확정
    - 3.4.1 ROS2 통신 접근 및 명령 처리 정책 — 편집 후 확정
    - 3.4.2 제어권 관리에 따른 비인가 명령 처리 — 편집 후 확정
    - 3.4.3 명령 및 데이터 보호 방안 — 편집 후 확정
  - 3.5 시스템 메시지관리 및 오류 대처방안 — 편집 후 확정
    - 3.5.1 ROS2 메시지 및 명령 상태 관리 — 편집 후 확정
    - 3.5.2 통신 중단 및 데이터 유효성 오류 처리 — 편집 후 확정
    - 3.5.3 비행모드 전환 실패 대응 — 편집 후 확정
    - 3.5.4 경로 추종 및 자율비행 명령 이상 대응 — 편집 후 확정
  - 3.6 재활용방안 — 편집 후 확정
    - 3.6.1 재사용 가능 소프트웨어 구성요소 식별 — 편집 후 확정
    - 3.6.2 유지보수 및 확장성 고려사항 — 편집 후 확정
  - 3.7 요구사항에 대한 결정사항 — 편집 후 확정
    - 3.7.1 소프트웨어 기능요구 결정사항 — 편집 후 확정
    - 3.7.2 내·외부 인터페이스 요구 결정사항 — 편집 후 확정
    - 3.7.3 데이터 처리 요구 결정사항 — 편집 후 확정
    - 3.7.4 안전·보안 요구 결정사항 — 편집 후 확정
    - 3.7.5 환경 및 컴퓨터 자원 요구 결정사항 — 편집 후 확정
  - 3.8 인터페이스 설계 결정사항 — 편집 후 확정
    - 3.8.1 CSCI 간 외부 인터페이스 설계 정책 — 편집 후 확정
    - 3.8.2 CSCI-01 내부 인터페이스 설계 정책 — 편집 후 확정
    - 3.8.3 ROS2–Simulink 데이터 전달 및 명령 연동 정책 — 편집 후 확정
  - 3.9 설계규칙 — 편집 후 확정
    - 3.9.1 좌표계 및 물리량 단위 정의 — 편집 후 확정
    - 3.9.2 변수·신호·함수 명명규칙 — 편집 후 확정
    - 3.9.3 샘플시간 및 데이터형 관리규칙 — 편집 후 확정
  - 3.10 자원활용 계획 — 편집 후 확정
    - 3.10.1 개발 및 시뮬레이션 환경 — 편집 후 확정
    - 3.10.2 소프트웨어 실행 자원 — 편집 후 확정
  - 3.11 소프트웨어 패키징 — 편집 후 확정
    - 3.11.1 Simulink 모델 및 설정자료 구성 — 편집 후 확정
    - 3.11.2 ROS2 패키지 및 실행파일 구성 — 편집 후 확정
    - 3.11.3 통합 실행 및 형상관리 구조 — 편집 후 확정
  - 4. 소프트웨어 형상항목 구조설계 — 편집 후 확정
  - 4.1 소프트웨어 형상항목(CSCI) — 편집 후 확정
    - 4.1.1 CSCI-01 전체 소프트웨어 구성 — 편집 후 확정
    - 4.1.2 CSC 및 CSU 계층구조 — 편집 후 확정
    - 4.1.3 구성요소별 설계식별자 부여 — 편집 후 확정
    - 4.1.4 소프트웨어 개발형태 및 재사용 식별 — 편집 후 확정
    - 4.1.5 하드웨어 및 실행 자원 — 편집 후 확정
  - 4.2 소프트웨어 구성요소 간 실행개념 — 편집 후 확정
    - 4.2.1 CSCI-01 전체 실행개념 — 편집 후 확정
    - 4.2.2 Multicopter Flight Controller 실행개념 — 편집 후 확정
    - 4.2.3 Fixed-Wing Flight Controller 실행개념 — 편집 후 확정
    - 4.2.4 Flight Mode & Transition Manager 실행개념 — 편집 후 확정
    - 4.2.5 Actuator Control & Mixing 실행개념 — 편집 후 확정
    - 4.2.6 Path Generation & Management 실행개념 — 편집 후 확정
    - 4.2.7 Guidance Command Generation 실행개념 — 편집 후 확정
    - 4.2.8 Mission Sequencing & Automatic Mode Scheduling 실행개념 — 편집 후 확정
    - 4.2.9 Flight Authority & Command Processing 실행개념 — 편집 후 확정
    - 4.2.10 ROS2 Communication & Telemetry 실행개념 — 편집 후 확정
    - 4.2.11 경로 생성부터 제어명령 실행까지 의 통합 실행개념 — 편집 후 확정
  - 4.3 인터페이스 간 연동개념 — 편집 후 확정
    - 4.3.1 인터페이스 대상 식별과 다이어그램 — 편집 후 확정
      - 4.3.1.1 외부 인터페이스 — 편집 후 확정
        - 4.3.1.1.1 외부 인터페이스 구성도 — 편집 후 확정
        - 4.3.1.1.2 외부 인터페이스 목록 — 편집 후 확정
      - 4.3.1.2 내부 인터페이스 — 편집 후 확정
        - 4.3.1.2.1 내부 인터페이스 구성도 — 편집 후 확정
        - 4.3.1.2.2 내부 인터페이스 목록 — 편집 후 확정
      - 4.3.1.3 사용자 인터페이스 — 편집 후 확정
        - 4.3.1.3.1 사용자 인터페이스 목록 — 편집 후 확정
  - 4.4 데이터베이스 설계 — 편집 후 확정
    - 4.4.1 데이터베이스 적용 여부 및 데이터 관리 대상 — 편집 후 확정
    - 4.4.2 경로·비행 파라미터·설정 데이터 관리구조 — 편집 후 확정
    - 4.4.3 데이터 파일 형식 및 저장 정책 — 편집 후 확정
  - 5. 소프트웨어 형상항목 상세설계 — 편집 후 확정
  - 5.1 Multicopter Flight Controller — 편집 후 확정
    - 5.1.1 멀티콥터 비행제어기 개요 — 편집 후 확정
    - 5.1.2 위치제어 알고리즘 — 편집 후 확정
    - 5.1.3 속도제어 알고리즘 — 편집 후 확정
    - 5.1.4 자세제어 알고리즘 — 편집 후 확정
    - 5.1.5 각속도제어 알고리즘 — 편집 후 확정
    - 5.1.6 입력·출력 및 제어 파라미터 — 편집 후 확정
    - 5.1.7 제어기 설계 제한사항 — 편집 후 확정
  - 5.2 Fixed-Wing Flight Controller — 편집 후 확정
    - 5.2.1 고정익 비행제어기 개요 — 편집 후 확정
    - 5.2.2 대기속도 제어 알고리즘 — 편집 후 확정
    - 5.2.3 고도 및 종방향 제어 알고리즘 — 편집 후 확정
    - 5.2.4 횡방향 제어 알고리즘 — 편집 후 확정
    - 5.2.5 자세 및 각속도 제어 알고리즘 — 편집 후 확정
    - 5.2.6 입력·출력 및 제어 파라미터 — 편집 후 확정
    - 5.2.7 제어기 설계 제한사항 — 편집 후 확정
  - 5.3 Flight Mode & Transition Manager — 편집 후 확정
    - 5.3.1 비행모드 관리 구조 — 편집 후 확정
    - 5.3.2 Stateflow 기반 상태전이 설계 — 편집 후 확정
    - 5.3.3 MC→FW 정천이 제어 — 편집 후 확정
    - 5.3.4 FW→MC 역천이 제어 — 편집 후 확정
    - 5.3.5 비행모드 전환 승인 및 거부 조건 — 편집 후 확정
    - 5.3.6 천이 과정의 제어출력 선택 및 전환 — 편집 후 확정
    - 5.3.7 비정상 천이 및 오류 처리 — 편집 후 확정
  - 5.4 Actuator Control & Mixing — 편집 후 확정
    - 5.4.1 구동기 제어 구조 — 편집 후 확정
    - 5.4.2 로터 추력 명령 생성 — 편집 후 확정
    - 5.4.3 틸트각 명령 생성 — 편집 후 확정
    - 5.4.4 고정익 제어면 명령 생성 — 편집 후 확정
    - 5.4.5 모드별 구동기 명령 혼합 및 제한 — 편집 후 확정
  - 5.5 Path Generation & Management — 편집 후 확정
    - 5.5.1 경로 생성 소프트웨어의 구성 및 입력 데이터 — 편집 후 확정
    - 5.5.2 경로 생성 알고리즘 및 수학적 정의 — 편집 후 확정
    - 5.5.3 경유점·경로 구간 관리 — 편집 후 확정
    - 5.5.4 경로 갱신 및 도달 판단 — 편집 후 확정
  - 5.6 Guidance Command Generation — 편집 후 확정
    - 5.6.1 유도 알고리즘 전체 구조 및 입출력 — 편집 후 확정
    - 5.6.2 경로 및 기체 상태의 좌표계 정의 — 편집 후 확정
    - 5.6.3 멀티콥터 유도명령 생성 — NED 위치 및 Yaw — 편집 후 확정
    - 5.6.4 고정익 유도명령 생성 — Va, h, L1, Eta — 편집 후 확정
    - 5.6.5 경로 오차 계산 및 경로 추종 조건 — 편집 후 확정
    - 5.6.6 유도명령 제한조건과 예외 처리 — 편집 후 확정
  - 5.7 Mission Sequencing & Automatic Mode Scheduling — 편집 후 확정
    - 5.7.1 자율비행 임무 단계 정의 — 편집 후 확정
    - 5.7.2 임무 단계별 비행모드 선정 — 편집 후 확정
    - 5.7.3 MC/FW 자동 전환 요청 생성 조건 — 편집 후 확정
    - 5.7.4 비행모드 전환 결과에 따른 임무 진행 — 편집 후 확정
    - 5.7.5 전환 실패 및 임무 중단 처리 — 편집 후 확정
  - 5.8 Flight Authority & Command Processing — 편집 후 확정
    - 5.8.1 자동·수동 비행 운용개념 — 편집 후 확정
    - 5.8.2 Mission Computer 제어권 관리 — 편집 후 확정
    - 5.8.3 Joystick 제어권 및 Override 관리 — 편집 후 확정
    - 5.8.4 비행명령 종류와 명령 해석 — 편집 후 확정
    - 5.8.5 MC/FW 목표값 선택 및 전달 — 편집 후 확정
    - 5.8.6 명령 상태 응답 및 오류 처리 — 편집 후 확정
  - 5.9 ROS2 Communication & Telemetry — 편집 후 확정
    - 5.9.1 ROS2 통신 아키텍처 — 편집 후 확정
    - 5.9.2 ROS2 노드 및 패키지 구성 — 편집 후 확정
    - 5.9.3 Topic/Service 인터페이스 — 편집 후 확정
    - 5.9.4 ROS2–Simulink Wrapper 및 데이터 변환 — 편집 후 확정
    - 5.9.5 Telemetry 송신 및 비행상태 전달 — 편집 후 확정
    - 5.9.6 통신 유효성 및 예외 처리 — 편집 후 확정
  - 5.10 인터페이스 대상과 상호연동 내역 — 편집 후 확정
    - 5.10.1 외부 인터페이스 설계 — 편집 후 확정
      - 5.10.1.1 데이터요소 목록 — 편집 후 확정
      - 5.10.1.2 통신방법 특성 — 편집 후 확정
      - 5.10.1.3 프로토콜 특성 — 편집 후 확정
      - 5.10.1.4 물리적 호환성 등 기타 특성 — 편집 후 확정
    - 5.10.2 내부 인터페이스 설계 — 편집 후 확정
      - 5.10.2.1 데이터요소 목록 — 편집 후 확정
      - 5.10.2.2 통신방법 특성 — 편집 후 확정
      - 5.10.2.3 프로토콜 특성 — 편집 후 확정
      - 5.10.2.4 물리적 호환성 등 기타 특성 — 편집 후 확정
    - 5.10.3 사용자 인터페이스 설계 — 편집 후 확정
  - 6. 요구사항 추적성 — 편집 후 확정
  - 6.1 CSCI-01 요구사항 식별 — 편집 후 확정
    - 6.1.1 비행제어 관련 기능 요구사항 — 편집 후 확정
    - 6.1.2 VTOL 비행모드 및 천이 요구사항 — 편집 후 확정
    - 6.1.3 자동·수동 비행 운용 요구사항 — 편집 후 확정
    - 6.1.4 ROS2 경로계획 및 유도 요구사항 — 편집 후 확정
    - 6.1.5 통신 및 외부 인터페이스 요구사항 — 편집 후 확정
  - 6.2 요구사항 추적표 — 편집 후 확정
    - 6.2.1 요구사항–설계식별자 추적표 — 편집 후 확정
    - 6.2.2 설계식별자–시험식별자 추적표 — 편집 후 확정
    - 6.2.3 검증 상태 및 미완료 검증 항목 — 편집 후 확정
  - 7. 참고사항 — 편집 후 확정
  - 7.1 용어/약어 설명 — 편집 후 확정
    - 7.1.1 VTOL 및 항공기 비행제어 관련 용어 — 편집 후 확정
    - 7.1.2 ROS2 및 자율비행 관련 용어 — 편집 후 확정
    - 7.1.3 CSCI/CSC/CSU 및 소프트웨어 설계 관련 용어 — 편집 후 확정
  - 7.2 기타 참고자료 — 편집 후 확정
    - 7.2.1 프로젝트 기술자료 — 편집 후 확정
    - 7.2.2 개발도구 및 관련 참고문헌 — 편집 후 확정
- 부록 A. CSCI-01 소프트웨어 형상항목 및 모델 파일 목록 — 편집 후 확정
- 부록 B. ROS2 명령·Telemetry 및 경로 데이터 정의 — 편집 후 확정
  - B.1 command10 wire 계약 — 편집 후 확정
  - B.2 raw27 wire 계약 — 편집 후 확정
  - B.3 GMS 외부 상태 계약 — 편집 후 확정
  - B.4 경로 및 설정 계약 — 편집 후 확정
  - B.5 시간·QoS·유효성 계약 — 편집 후 확정
- 부록 C. 설계식별자별 변수·함수 및 설계자료 추적목록 — 편집 후 확정
  - C.1 함수 및 Subsystem 설명표 — 편집 후 확정
  - C.2 신호·파라미터 추적과 검토 기준 — 편집 후 확정
  - C.3 미확인 사항 및 후속 검토 연결 — 편집 후 확정
  - C.4 전체 설계식별자별 검증 근거 — 편집 후 확정

## 표 목차

- 표 1. 문서 관리 책임 — 편집 후 확정
- 표 2. 본 교열본 산출물 — 편집 후 확정
- 표 3. 제·개정 이력 — 편집 후 확정
- 표 4. A4 편집 분량 배분 — 편집 후 확정
- 표 5. 전체 시스템 CSCI 책임 경계 — 편집 후 확정
- 표 6. 주요 참고자료와 적용 우선순위 — 편집 후 확정
- 표 7. 실제 비행모드 열거값 — 편집 후 확정
- 표 8. CSC·CSU·설계식별자와 실제 구현 대응 — 편집 후 확정
- 표 9. 외부 인터페이스 목록 — 편집 후 확정
- 표 10. 내부 인터페이스 목록 — 편집 후 확정
- 표 11. 사용자 인터페이스 목록 — 편집 후 확정
- 표 12. MC 제어식 기호와 데이터 사전 파라미터 대응 — 편집 후 확정
- 표 13. MC 인터페이스와 실행 계약 — 편집 후 확정
- 표 14. FW 제어식 기호와 데이터 사전 파라미터 대응 — 편집 후 확정
- 표 15. FW 주요 입출력 — 편집 후 확정
- 표 16. chart_158 의 실제 전이 조건 — 편집 후 확정
- 표 17. 모드 Guard·천이 저장 파라미터 — param.sldd data/chunk0.xml — 편집 후 확정
- 표 18. 구동기·기체 공통 저장 파라미터 — param.sldd data/chunk0.xml — 편집 후 확정
- 표 19. 경로 자료구조와 불변성 — 편집 후 확정
- 표 20. 실제 자동 E2E 단계와 전이 관측 — 편집 후 확정
- 표 21. ModeRequest 명령과 허용 source mode — 편집 후 확정
- 표 22. 현재 배포 실행 구성 — 편집 후 확정
- 표 23. Topic 데이터 계약 — 편집 후 확정
- 표 24. Service 계약 — 편집 후 확정
- 표 25. 초안 도출 요구사항–설계–구현–시험 추적 — 편집 후 확정
- 표 26. 실제 분석 파일의 종료 상태 — 편집 후 확정
- 표 27. 비행 용어 — 편집 후 확정
- 표 28. ROS2·임무 용어 — 편집 후 확정
- 표 29. 설계·형상 용어 — 편집 후 확정
- 표 30. 주요 현재 배포 형상 — 편집 후 확정
- 표 31. command10 필드 — 편집 후 확정
- 표 32. raw27 필드 — 편집 후 확정
- 표 33. 현재 mission.json 기본값 — 편집 후 확정
- 표 34. 명령·상태 전달의 실행 계층과 유효성 관리 — 편집 후 확정
- 표 35. 실제 모델 함수의 입력·출력·처리 — 편집 후 확정
- 표 36. 주요 C++·Python 함수 설명 — 편집 후 확정
- 표 37. 전체 35개 설계식별자의 요구·시험 연결 — 편집 후 확정

## 그림 목차

- 그림 1. 전체 시스템 운용 및 4개 CSCI 책임 구성도 — 제작 완료 / 편집 후 확정
- 그림 2. CSCI-01의 9개 CSC 및 실행환경 구조도 — 제작 완료 / 편집 후 확정
- 그림 3. ROI 계산에서 START와 착륙 완료까지의 시퀀스 — 제작 완료 / 편집 후 확정
- 그림 4. 외부 센서·구동기·GMS·Payload 연동도 — 제작 완료 / 편집 후 확정
- 그림 5. CSCI-01 내부 Topic·Service·Bus 연결도 — 제작 완료 / 편집 후 확정
- 그림 6. MC 위치·속도·자세·각속도 제어 신호 흐름 — 제작 완료 / 편집 후 확정
- 그림 7. FW Va·고도·L1 입력에서 추력·자세까지의 구조 — 제작 완료 / 편집 후 확정
- 그림 8. 실제 비행모드 Stateflow 전이도 — 제작 완료 / 편집 후 확정
- 그림 9. MC→FW 정천이 실행 과정 — 제작 완료 / 편집 후 확정
- 그림 10. FW→MC 역천이 및 MC 안정화 과정 — 제작 완료 / 편집 후 확정
- 그림 11. Actuator Allocation & Mixing — 제작 완료 / 편집 후 확정
- 그림 12. 직사각형 입력과 후보 경로 생성 구조 — 제작 완료 / 편집 후 확정
- 그림 13. RoutePoint·Lane·Segment Cursor와 경로 갱신 — 제작 완료 / 편집 후 확정
- 그림 14. MC Home 접근 및 복귀 유도 — 제작 완료 / 편집 후 확정
- 그림 15. FW L1·Eta의 기하와 고도·속도 Profile — 제작 완료 / 편집 후 확정
- 그림 16. Mission FSM과 실제 Flight Mode 관계 — 제작 완료 / 편집 후 확정
- 그림 17. 자동·수동 제어권 전환 — 제작 완료 / 편집 후 확정
- 그림 18. ROS2 노드·Topic·Service 구성 — 제작 완료 / 편집 후 확정
- 그림 19. Telemetry 데이터 흐름 — 제작 완료 / 편집 후 확정
- 그림 20. Gazebo E2E 통합 검증 및 근거 연결 — 제작 완료 / 편집 후 확정

## 수식 목록

- 식 (1). MC 위치 목표의 이산 이동 제한
- 식 (2). MC 위치 오차의 속도 목표 변환
- 식 (3). MC 속도 PID 의 출력 합성 관계
- 식 (4). MC 추력 방향과 collective 사전 포화 계산
- 식 (5). Quaternion 자세 오차와 MC rate 목표
- 식 (6). MC rate 제어의 합산 및 포화 구조
- 식 (7). FW 속도 PI 와 body X 추력
- 식 (8). FW 고도에서 상승률·pitch 목표 생성
- 식 (9). 실제 L1 횡가속도 및 roll 목표
- 식 (10). FW roll 목표 변화율 제한
- 식 (11). Coordinated-turn yaw rate 참조
- 식 (12). MC 로터별 추력 배분
- 식 (13). 모터 추력에서 각속도 명령 변환
- 식 (14). 천이 중 전·후방 모터 속도 혼합
- 식 (15). 직사각형 로컬 좌표 변환과 lane 배치
- 식 (16). 인접 lane 사이 단일 반원 연결
- 식 (17). 계획 bank 한계에 따른 선회반경 필터
- 식 (18). 후보 임무시간 비용
- 식 (19). 전후방 terrain altitude envelope
- 식 (20). 단계형 순항 고도 의도값
- 식 (21). World 와 local NED 및 고도 관계
- 식 (22). Heading 변환과 지상 course
- 식 (23). MC Home 접근의 목표 이동과 동시 하강
- 식 (24). Segment 투영과 실제 L1·Eta
- 식 (25). FW 목표 고도 preview 와 slew
- 식 (26). 선회 감속을 위한 속도 envelope
- 식 (27). 횡오차와 순차 segment 완료 조건


# 1. 개요

## 1.1 적용범위

### 1.1.1 대상 시스템 식별

대상은 산불 대응 VTOL 무인항공기 통합 시스템이다. Gazebo의 기체·지형·센서 모델, MATLAB/Simulink의 비행제어 모델, ROS2 Mission Computer 및 운용 GUI를 결합한다. 이번 문서는 실물 항공기 형식승인이나 산불 현장 운용 적합성을 주장하지 않는다. 구현 확인의 범위는 저장된 최종 배포 프로젝트와 이에 대응하는 과거 SITL 근거이다.

### 1.1.2 CSCI-01 소프트웨어 식별

CSCI-01은 폐루프 MC/FW 제어, 천이, 구동기 혼합, 경로 생성·유도, 임무 순서, 자동·수동 제어권, 명령과 Telemetry를 포함한다. 최종 모델은 `simulink/main.slx`이다. 별도 `vtol_controller.slx`는 최종 프로젝트에서 확인되지 않았으므로 존재하는 독립 모델로 목록화하지 않는다. `.prj`는 프로젝트 진입 자료이며 제어 알고리즘 모델과 구분한다.

### 1.1.3 개발 및 설계 범위

본 문서는 이미 구현된 소프트웨어를 역분석한 초안이다. CSC는 논리적 분류이며 파일 디렉터리와 일대일 대응하지 않는다. 예를 들어 `live_sequence.cpp`와 Supervisor는 CSC-07/08/09를 함께 담당한다. C++의 경로 함수는 GUI Preview와 실제 APPLY에 재사용되며 별도의 경로계획 ROS 노드가 항상 실행된다고 기술하지 않는다.

### 1.1.4 타 CSCI와의 책임 범위 구분

**표 5. 전체 시스템 CSCI 책임 경계**


| CSCI | 명칭 | CSCI-01과의 관계 |
|---|---|---|
| CSCI-01 | 비행제어 및 자율비행 운용 | 본 문서의 상세설계 대상 |
| CSCI-02 | 임무장비 제어 | 짐벌·카메라 및 검출 데이터, 자세·위치 공유 |
| CSCI-03 | 지상 모니터링 | 운용 화면·외부 GMS 및 Telemetry 소비 |
| CSCI-04 | 강화학습 기반 화재확산 예측 | 전체 체계의 논리 분류; 최종 비행제어와 상세 설계는 CSCI-04 문서에서 관리 |

Mission Computer는 지상 모니터링 시스템과 동일하지 않다. 현재 `test_gcs`에는 지상 화면과 CSCI-01 임무 입력 어댑터가 함께 있으므로 GUI의 ROI·START·RTH 명령 경계만 CSCI-01 설계에 포함한다. payload 내부 영상 검출 또는 강화학습 모델은 상세설계 범위에서 제외한다.

## 1.2 체계개요

### 1.2.1 산불 대응 VTOL 무인항공기 개발 목적

사용자가 정한 관심 영역에 대해 수직 이륙 후 고정익 스캔을 수행하고 Home 으로 복귀하는 자동 운용이 목적이다. 수직이착륙의 공간 이점과 고정익 순항을 결합한다. 최종 운용은 직사각형 영역을 중심으로 단순화되었으며, 모든 지형과 모든 영역에 대한 비행 가능 또는 완전 촬영을 보장하지 않는다.

### 1.2.2 전체 시스템 구성 및 4개 CSCI 분류

CSCI-01은 위치·속도·자세와 임무 경로를 사용하여 제어 목표를 만든다. CSCI-02는 payload를 운용하며 기체 조종 명령 생성 주체가 아니다. CSCI-03은 관측과 사용자 입력을 제공한다. CSCI-04의 예측 결과가 실제 임무 경로를 자동 수정한다는 연동은 확인되지 않았다.

![그림 1. 전체 시스템 운용 및 4개 CSCI 책임 구성도](figures/fig_01_system_cscis.svg)

그림 1은 동일 계층의 네 CSCI가 분담하는 책임과 실제 상태 전달 경계를 나타낸다. Mission Computer는 CSCI-01 내부의 자율비행 기능이며 외부 GMS와 구별된다. CSCI-04에는 확인되지 않은 직접 비행명령 연결을 추가하지 않았다.

### 1.2.3 VTOL 무인항공기 운용개념

기체가 EngineOff로 안정된 상태에서 원점·Home을 관측한다. 영역 계산과 APPLY로 임무를 고정하고 START 요청으로 제어권 준비, 시동, MC 이륙, 전방 천이, FW 진입·스캔·복귀, 역천이, MC 감속·접근·착륙을 수행한다. 최종 지면 접촉은 사용자 확인 후 FLIGHT_STOP, ENGINE_STOP 으로 마무리한다. GUI의 경로 계산만으로 이륙하지 않는다.

### 1.2.4 CSCI-01의 시스템 내 역할

ROS2는 경로 및 상위 유도를 담당하고 Simulink는 안정화·모드 실행·구동기 출력을 담당한다. 따라서 ROS2 가 보내는 FW 요청은 기체가 즉시 FWMode 가 되었다는 의미가 아니다. Simulink Guard와 실제 Telemetry 모드 확인이 임무의 다음 단계 진행에 필요하다.

### 1.2.5 체계 개발 경위 및 개발 환경

과거 T2와 짧은 지형 시험을 거쳐 고정 순항 고도, 직선/선회 속도 분리, 직사각형 안쪽 U-turn, 시간 비용 기반 후보 비교와 대각선 MC 접근으로 변경되었다. 최종 폴더에는 실행에 필요한 6 개 ROS 패키지 및 모델·자산이 이전되었다. 과거 개발 Overlay의 테스트 PASS를 최종 변경 모델의 PASS로 자동 승계하지 않는다. Linux/ROS2 Humble 환경은 실행 스크립트에서 확인되지만 정확한 OS 패치·MATLAB 설치제품·Gazebo 실행 버전의 현장 형상은 별도 확정이 필요하다.

## 1.3 문서개요

### 1.3.1 문서 목적

보고서 작성자가 구현의 책임, 신호 흐름, 알고리즘, 인터페이스, 제한과 검증 근거를 재현 가능하게 검토하도록 한다. 기존 소프트웨어의 신규 설계나 기능 추가를 수행한 문서가 아니다.

### 1.3.2 문서 구성 및 내용 요약

3 장은 설계 판단, 4 장은 구조와 실행, 5 장은 단위 알고리즘과 데이터 계약을 기술한다. 6 장은 도출 요구와 실제 근거를 연결하고 7 장 및 부록은 용어와 형상 자료를 제공한다. 별도 관리대장은 본문을 대체하지 않고 검토를 지원한다.

### 1.3.3 문서 관리 및 주의사항

F는 `/home/lab/VTOL_Project_Fianl`, O는 `/home/lab/VTOL_V7_E2E`를 뜻한다. 별도 표기가 없는 상대경로는 F 기준이다. 모델의 `system_N.xml`, `chart_N.xml`은 `main.slx` ZIP 내부 경로이며 독립 디스크 파일이 아니다. 함수 코드와 저장 파라미터는 확인 가능하지만 이번 문서는 제어 구조와 실제 파라미터 연결에 집중한다.

### 1.3.4 설계식별자 부여 규칙

CSCI-01 아래 CSC-01~09를 고정한다. CSU는 CSC 별 실제 단위에 `CSU-xx-yy`를 부여한다. 설계식별자는 `D-VTOL-{MC,FW,TRN,ACT,PATH,GUID,MSN,AUTH,COMM}-nnn`이다. 같은 구현을 여러 CSC 에서 참조할 경우 주책임 CSU를 지정하고 교차 참조한다. 요구사항 ID는 기존 승인 SRS 가 확인되지 않아 본 초안에서 도출한 `R-VTOL-유형-nnn`을 사용한다.

### 1.3.5 인터페이스 식별자 부여 규칙

IE/IEC/IEP는 CSCI 외부 데이터·통신방법·프로토콜, II/IIC/IIP는 CSCI 내부의 같은 구분이다. U는 사용자 인터페이스이다. ROS2 라는 전송수단만으로 외부/내부를 정하지 않으며 논리적 책임 경계로 정한다. 번호는 [NUMBERING_REGISTER.md](../V3/NUMBERING_REGISTER_V3.md)와 일치시킨다.

# 2. 관련문서

## 2.1 정부문서

### 2.1.1 관련 정부문서 및 적용 여부

`report/ref.pdf`는 SDD 작성방식 참고로 사용하였다. 그 안의 국방사업 납품·보안·승인 권한을 본 캡스톤의 법적 요구로 적용하지 않았다. 특정 정부 표준 준수 인증이나 국방 소프트웨어 승인 절차 수행은 확인되지 않았다. 적용 문서는 양식 참조와 의무 준수를 구분한다.

## 2.2 비정부문서

### 2.2.1 캡스톤디자인 프로젝트 요구사항 및 설계자료

우선 근거는 최종 소스·모델·설정이며 `ROS2_AUTONOMOUS_FLIGHT_REPORT.md`는 해설 보조자료이다. O의 `docs/mission_live_execution/RECTANGLE_RTB_20261108.md`, `FINAL_WORKSPACE_MIGRATION.md`와 로그 분석 JSON은 개발 경위와 시험 근거로 사용한다. 사용자 운용 요구를 정리한 승인 SRS의 독립 파일은 미확인이다.

**표 6. 주요 참고자료와 적용 우선순위**


| 자료 | 위치 | 적용 |
|---|---|---|
| SDD 서식 참고 | F/report/ref.pdf | 장·절·표·단위설계 양식 |
| 실제 모델 | F/simulink/main.slx | 제어식·상태·신호 최우선 |
| 데이터 사전 | F/simulink/data/param.sldd | 저장 이득·제한·Bus |
| 경로·유도·FSM | F/ros2_ws/src/vtol_mission | 실제 C++ 알고리즘 |
| 명령·Telemetry 어댑터 | F/ros2_ws/src/vtol_mission_interface | 메시지 계약 |
| 실행·임무 설정 | F/scripts/manager.py, F/config/mission.json | 활성 운용 경로 |
| 자율비행 해설 | F/ROS2_AUTONOMOUS_FLIGHT_REPORT.md | 소스 대조 후 보조 |
| 직사각형 시험 | O/docs/mission_live_execution/RECTANGLE_RTB_20261108.md | 이전 형상 시험 |
| 배포 이전 검토 | O/docs/mission_live_execution/FINAL_WORKSPACE_MIGRATION.md | 이전/패키징 근거 |

### 2.2.2 MATLAB/Simulink 관련 기술문서

실제 분석은 SLX 저장 XML, Stateflow MATLAB Function 코드, SLDD의 DD.ENTRY 값을 사용하였다. 기본 라이브러리 블록의 일반적인 동작과 프로젝트의 실제 배선은 구분한다. 제품 온라인 도움말의 특정 릴리스 본문을 이번 분석에서 별도로 조회하지 않았으므로 공식 문서의 절 번호를 임의 기재하지 않는다.

### 2.2.3 ROS2 관련 기술문서

패키지 `package.xml`, CMakeLists.txt, Python setup.py, Publisher/Subscriber/Service 생성 코드를 근거로 한다. Humble 및 rmw_fastrtps_cpp 설정은 environment.sh 에서 식별한다. DDS의 일반론을 코드에 없는 암호화·실시간 보장 기능으로 확대하지 않는다.

### 2.2.4 Gazebo 및 시뮬레이션 관련 기술문서

`gazebo/worlds/tiltrotor_alpine.sdf`, `gazebo/models/tiltrotor_freeflight/model.sdf`, bridge YAML, terrain metadata를 연결한다. Gazebo는 CSCI-01을 시험하는 환경이자 센서·구동기 상대이다. 지형 데이터는 경로 고도 참조에 사용한다.

### 2.2.5 비행제어 및 경로계획 관련 참고자료

L1, quaternion, Dubins 형태의 연결, 지형 envelope 라는 용어를 사용하되 수식은 실제 코드 연산을 기준으로 한다. 이론상 최소 선회반경은 계획 필터이며 실측 추종 가능성 증명이 아니다. 미확인 논문이나 참고문헌의 서지정보를 생성하지 않았다.

# 3. 소프트웨어 설계 시 고려사항

## 3.1 설계 정책

### 3.1.1 소프트웨어 개발 적용 모델

기존 개발은 단계별 격리 검사와 사용자 승인 SITL의 반복 개선 기록을 갖는다. 이를 정식 V-모델 인증 절차가 완료된 것으로 표현하지 않는다. 이번 SDD는 실행 형상을 먼저 고정한 후 요구사항·설계·검증 관계를 역추적하는 초안이다.

### 3.1.2 모델 기반 설계 방법론

MC/FW 폐루프 제어와 천이는 main.slx의 블록·MATLAB Function·Stateflow로 구성된다. 사전은 이득·Bus·열거형을 분리한다. ROS2는 목표를 생성하며 모델의 제어 이득을 임무 중 재조정하지 않는다. 모델 그림 대신 실제 하위 시스템 명칭을 근거로 블록도 제작 위치를 지정한다.

### 3.1.3 개발 및 설계 자동화도구

C++/ament_cmake, Python/ament_python, Qt 계열 GUI, MATLAB/Simulink, Gazebo 및 ROS2 bridge를 사용한다. 본문의 기존 분석 근거에 더해 V3에서는 PNG 원본 조사와 SVG 렌더링·정적 문서 검사를 수행하였다. 새로운 시험 실행 없이 기존 결과를 검토하였다.

### 3.1.4 소프트웨어 모듈화 및 구성요소 설계

9 CSC는 책임을 분리하는 설계 관점이다. `Supervisor`, `MissionNode`, `ReconMission`을 CSC 마다 복제한 것으로 설명하지 않는다. 경로 geometry, terrain profile, runtime guidance, authority wrapper는 같은 mission 패키지에서 역할을 나눈다. 사용하지 않는 전략이 소스에 남아 있는 사실과 기본 운용의 활성 기능을 구별한다.

### 3.1.5 MATLAB/Simulink 및 ROS2 통합 설계 방침

10 개 double 명령 배열과 27 개 double 상태 배열을 경계 계약으로 사용한다. 형식의 단순성 대신 순서·단위의 엄격한 관리가 필요하다. World Z를 제어기 h에 직접 넣지 않고 NED 원점 기준으로 변환한다. ROS2 상태 ACK는 실제 제어권 피드백을 대체하지 않는다.

## 3.2 상태와 모드

### 3.2.1 시스템 운용 상태

프로세스 실행, Telemetry 유효, 원점 관측, 경로 준비, Mission 고정, START 승인, 비행, 접촉 확인, COMPLETE는 다른 상태이다. GUI 가 보이거나 노드가 존재한다는 사실만으로 이륙 가능 상태가 되지 않는다. 정지된 Simulink의 이전 상태값도 통신 신선도 검사 대상이다.

### 3.2.2 멀티콥터 및 고정익 비행모드

**표 7. 실제 비행모드 열거값**


| 값 | 이름 | 주책임 |
|---:|---|---|
| 0 | EngineOff | 시동 전/정지 완료 |
| 1 | Idle | 시동 상태, 지상 회전 |
| 2 | MCMode | MC 제어 |
| 3 | FWTransition | 전방 천이 |
| 4 | FWMode | FW 제어 |
| 5 | MCTransition | 역천이 |

Mode 255 나 None은 유효 모드가 아니라 미수신/미정 표시로 취급해야 한다. Gateway의 legacy status 숫자는 이 열거값과 다르므로 raw V7 필드를 우선한다.

### 3.2.3 MC→FW 및 FW→MC 천이모드

전방은 AccelHold→TiltSweep→Complete 이며 AbortReturn→AbortComplete 분기가 있다. 역방향은 DecelHold→TiltSweep→MotorBlend→Complete 이다. ROS2의 MC_STABILIZE_AFTER_BACK은 Simulink DecelHold와 별개이다. 후자는 역천이 내부 상태, 전자는 MCMode 도달 후 상위 임무 안정화이다.

### 3.2.4 자동·수동 비행모드 및 제어권

모델의 persistent current_source 초기값은 0(수동)이다. 자동 운용은 준비된 명령 스트림을 만든 뒤 Mission 제어권을 요청하여 성립한다. 따라서 운용 정책상 자동 기본과 모델 초기값은 동일한 의미가 아니다. 천이 모드 3/5 또는 비정상 모드 값에서 제어권 전환은 거부된다.

### 3.2.5 자율비행 임무 진행 상태

MissionPhase는 실제 비행모드보다 세밀하다. FW_ENTRY와 SURVEY는 모두 FWMode 일 수 있고, 선회 connector의 scan=false 때문에 FW_ENTRY 표시가 다시 나타날 수 있다. Scan 100%만으로 착륙·EngineOff 완료를 판정하지 않는다. 수동 중 진행률을 동결하고 RTH는 원래 미완료 Scan을 재실행하지 않는다.

### 3.2.6 비정상 상태 및 운용 제한조건

지형 범위 밖, 원점 미관측, 불일치 world profile, 불가능한 천이 corridor, 신선도 초과, source 불명확, timeout은 실행 제한이다. 임의 영역을 그릴 수 있는 GUI와 임의 영역의 비행 가능성은 구분된다. 본 절은 현재 시뮬레이션 조건에서 구현된 운용 제한을 설명한다.

## 3.3 상용제품 활용방안

### 3.3.1 MATLAB/Simulink 활용

모델·Stateflow·ROS2 Wrapper와 Bus 변환은 상용 도구 런타임에 의존한다. 저장 라이브러리 참조를 조사하였으며 자동 코드 생성 후 탑재된 실물 펌웨어로 확인된 것은 아니다. `.slxc`는 캐시로서 설계 원본에 우선하지 않는다.

### 3.3.2 ROS2 미들웨어 활용

Humble 환경에서 노드별 Pub/Sub 및 service를 사용한다. Mission Computer는 애플리케이션이고 ROS2는 미들웨어이다. Domain25는 discovery 분리 설정이며 보안 인증 경계로 보지 않는다.

### 3.3.3 Gazebo 시뮬레이션 환경 활용

Alpine world의 visual/collision heightmap과 export terrain을 맞추어 계획한다. 센서 및 actuator bridge는 시뮬레이터 메시지를 ROS2 인터페이스로 연결한다. 지형 참조와 고도 계획은 동일 World 좌표를 사용한다.

### 3.3.4 개발 및 운용 소프트웨어 구성

최종 실행은 `./run.sh`의 e2e 기본 동작과 사용자 별도 제어기 Run을 결합한다. manager는 자식 프로세스 lifecycle을 관리하고 핵심 GUI 종료 오류가 전체 stack 종료로 이어질 수 있다. 모든 프로세스가 단일 ROS launch 파일에 있다는 가정은 부정확하다.

## 3.4 보안방안

### 3.4.1 ROS2 통신 접근 및 명령 처리 정책

ROS2 명령은 배열 길이, 유한성, 명령 열거값, 요청 ID와 준비 상태에 따라 처리한다. 본 절의 대상은 구현된 명령 처리 정책이며 별도 네트워크 인증 체계의 설계는 포함하지 않는다.

### 3.4.2 제어권 관리에 따른 비인가 명령 처리

자동·수동 명령의 선택은 CSC-08의 ControlAuthorityManager가 담당한다. Mission 준비 상태와 천이 잠금을 검사한 뒤 요청한 제어원을 선택한다. 이 제어권 선택은 비행 운용 정책이며 사용자 신원 인증 기능을 의미하지 않는다.

### 3.4.3 명령 및 데이터 보호 방안

명령과 상태의 데이터형·필드 순서는 표 23 및 부록 B의 계약을 따른다. 암호화 및 인증 기능을 본 프로젝트의 구현 기능으로 포함하지 않으며, 별도의 보안 인증 분석은 이 SDD의 범위에서 제외한다.

## 3.5 시스템 메시지관리 및 오류 대처방안

### 3.5.1 ROS2 메시지 및 명령 상태 관리

NONE는 지속 목표 스트림, 양의 ID를 갖는 요청은 이벤트이다. ROS2의 pending/ack 상태와 모델 ModeRequestManager의 pending_op는 서로 다른 계층이다. 모델은 원래 모드를 떠나면 pending을 지우므로 요청 전송 성공을 천이 완료로 해석하지 않는다.

### 3.5.2 통신 중단 및 데이터 유효성 오류 처리

모델 MissionCommandRecent는 유효 프레임 수신 시 카운터를 0 으로 하고 50tick 까지 증가시켜 recent를 판정한다. ROS2 에는 Telemetry, relay echo, prepared command, backend reply의 서로 다른 timeout 이 있다. Gateway의 2 초 stale 진단은 비행 Supervisor의 더 짧은 유효성 판단과 별개이다.

### 3.5.3 비행모드 전환 실패 대응

요청 timeout과 천이 timeout을 별도로 적용하고, 전방 abort는 모델의 감속·틸트 복귀 정책을 따른다. 역천이에 전방과 동일한 AbortReturn 상태가 있다고 기재하지 않는다. 실패 시 공중 ENGINE_STOP을 일반적인 복구 방법으로 사용하지 않는다.

### 3.5.4 경로 추종 및 자율비행 명령 이상 대응

Route Cursor는 현재 진행 구간을 중심으로 평가하여 인접한 평행 Lane으로 건너뛰는 것을 방지한다. 지형 처리 실패 시 FW Hold 분기에는 Eta=0과 현재 고도 목표를 유지하는 처리가 구현되어 있다. 본 절은 소스에 존재하는 분기만 설명한다.

## 3.6 재활용방안

### 3.6.1 재사용 가능 소프트웨어 구성요소 식별

기존 MC/FW 제어기, FSM, mixer, 명령 어댑터를 유지하고 ROS2 경로·유도 기능을 연결하였다. terrain interpolation, coordinate frame, geometry connector는 Preview·APPLY·RTH에 재사용된다. 최종 배포는 과거 테스트 도구를 제외하지만 일부 test 이름의 core 소스가 패키지에 남아 있어 파일명만으로 실행 여부를 판정하지 않는다.

### 3.6.2 유지보수 및 확장성 고려사항

변경 시 배열 index와 단위, 모델과 C++ enum, active config precedence를 함께 검토해야 한다. 기존 Controller 동결 정책 때문에 새 임무 기능은 ROS2 쪽 변경을 우선한다. Source telemetry 가 확장될 경우 기존 raw27을 암묵적으로 바꾸지 말고 명시적 버전 관리가 필요하다.

## 3.7 요구사항에 대한 결정사항

### 3.7.1 소프트웨어 기능요구 결정사항

현행 우선 기능은 직사각형 자동 E2E와 수동 개입 후 RTH 이다. 낮은 일정 AGL·완전 Coverage·임의 polygon 최적화는 과거 목표와 현재 활성 설정이 다르다. 직선 20 m/s, 선회 16 m/s, R 후보 81~100 m, cruise WorldZ290 m 가 배포 기본이다.

### 3.7.2 내·외부 인터페이스 요구 결정사항

ROS2–Simulink는 CSCI-01 내부 인터페이스이다. Gazebo 센서/actuator, 사용자 조이스틱/GUI, GMS Telemetry는 외부 또는 사용자 경계이다. 외부 payload 검출값은 비행제어 안전 판정의 직접 증거로 쓰지 않는다.

### 3.7.3 데이터 처리 요구 결정사항

좌표 변환은 관측 원점과 terrain profile을 사용한다. APPLY 후 설정은 immutable로 보존하고 RTH 경로만 현재 상태를 기준으로 새로 생성한다. unknown은 0 으로 채워 정상 상태처럼 표시하지 않는다. Gateway 미제공 legacy 필드는 NaN 이다.

### 3.7.4 안전·보안 요구 결정사항

명시적 START, 천이 중 제어권 전환 잠금, 지형 및 천이 경로의 유효성 검사, 명령 신선도 검사, 사용자 지면 접촉 확인을 현행 운용 정책으로 유지한다. 본 문서는 Gazebo 시뮬레이션의 구현 정책을 기술하며 별도 보안 인증 및 심화 안전성 분석을 추가하지 않는다.

### 3.7.5 환경 및 컴퓨터 자원 요구 결정사항

개발 및 운용 환경은 MATLAB/Simulink, ROS2 Humble, Gazebo와 최종 배포 프로젝트의 설정을 기준으로 한다. 경로 계산은 비동기 작업으로 처리하고 임무 실행 및 통신 노드와 역할을 구분한다. CPU·RAM 예산과 WCET·Deadline의 상세 분석은 본 개정 범위에 포함하지 않는다.

## 3.8 인터페이스 설계 결정사항

### 3.8.1 CSCI 간 외부 인터페이스 설계 정책

GMS 목적지 설정은 비행제어 명령 topic과 분리된다. CSCI-02의 짐벌 실제 joint pose는 footprint 관측에 활용되며 내부 추적 제어식은 본 문서에서 제외한다. CSCI-04 연결은 근거 확인 전 논리적 예정 경계만 표시한다.

### 3.8.2 CSCI-01 내부 인터페이스 설계 정책

직렬화 계약은 command_protocol.py와 core.cpp, 모델 decoder를 대조한다. typed C++ struct와 숫자 배열 사이에서 손실 없이 변환하며 Request ID 범위를 제한한다. 실제 source feedback 이 없는 raw27은 별도 UNKNOWN 상태를 유지한다.

### 3.8.3 ROS2–Simulink 데이터 전달 및 명령 연동 정책

Relay는 callback 에서 검증 후 전달하며 독립적인 목표 재생 timer 가 아니다. Simulink decoder는 마지막 유효 프레임을 유지하되 mode command recent 검사를 적용한다. 구동기 제어는 Relay 가 직접 수행하지 않는다.

## 3.9 설계규칙

### 3.9.1 좌표계 및 물리량 단위 정의

World는 ENU x=East, y=North, z=Up, local NED는 N, E, D 이다. 기체 고도 h 는−D, AGL은 WorldZ−terrainZ 이다. yaw NED와 world heading은 90 도 기준 차이가 있다. 각 내부 계산은 rad, 일부 표시·Telemetry heading 만 deg 이다. Va와 Vg는 각각 대기속도와 지상속도이며 L1 횡유도는 Vg를 사용한다.

### 3.9.2 변수·신호·함수 명명규칙

`_m`, `_mps`, `_rad`, `_s` 접미사는 단위 확인에 유용하나 절대적 증거는 아니다. raw27의 tilt 입력 이름은 deg로 남아 있지만 실제 연결은 joint radians 이고 Gateway 에서 deg로 변환한다. 이름과 배선이 충돌하면 실제 배선을 기준으로 기술하고 불일치를 등록한다.

### 3.9.3 샘플시간 및 데이터형 관리규칙

명령 배열의 저장형은 double이며, 명령 ID와 열거값은 정수성·범위 검사를 거쳐 사용한다. 모델의 mode/source와 유효성 신호는 해당 Bus의 enum·정수·bool 정의를 따른다. 제어식에서 Δt 또는 T_s는 해당 구현의 갱신 간격을 나타내는 기호이다. 블록별 샘플시간 검증은 이번 SDD의 상세 기술 범위에서 제외한다.

## 3.10 자원활용 계획

### 3.10.1 개발 및 시뮬레이션 환경

한 Linux 호스트에 Gazebo·ROS2·GUI·MATLAB/Simulink 가 함께 실행되는 개발 구조이다. 실제 배치 하드웨어는 별도 확인 사항이다. SITL 에서 사용한 localhost/유선 네트워크와 실제 기체 무선 링크 성능은 동일하지 않다.

### 3.10.2 소프트웨어 실행 자원

live_sequence는 10 Hz, MissionNode 일반 tick은 기본 20 Hz 이다. GUI와 bridge는 각자 timer를 갖는다. 명령 배열의 유효 payload는 80 byte, raw27은 216 byte 이며 DDS 헤더·배열 길이·정렬 및 전송 overhead를 포함한 네트워크 대역폭 값은 아니다.

## 3.11 소프트웨어 패키징

### 3.11.1 Simulink 모델 및 설정자료 구성

배포 형상은 main.slx, param.sldd 및 모델 초기화 스크립트로 구성된다. 모델의 제어이득과 제한값은 데이터 사전에서 관리하고 명령·상태 신호는 Bus 정의와 연결한다. 담당자가 수용한 기능적 운용 동등성과 저장 파일의 바이트 차이는 구분하며, 파일별 형상 정보는 기존 [SOURCE_INVENTORY.md](../SOURCE_INVENTORY.md)에 보존한다.

### 3.11.2 ROS2 패키지 및 실행파일 구성

vtol_mission, vtol_mission_interface, test_gcs, vtol_airspeed_bridge, vtol_gimbal_control, tiltrotor_telemetry_receiver 가 최종 6 패키지이다. payload 관련 패키지는 전체 실행 의존성에는 포함하되 내부 설계는 CSCI-02 범위이다. build/install은 파생 실행물로 소스 목록과 구별한다.

### 3.11.3 통합 실행 및 형상관리 구조

run.sh는 프로젝트 경로를 기준으로 환경을 구성하고 Manager를 호출한다. Manager는 Gazebo, Bridge, Supervisor, Relay 및 GUI의 실행을 관리하며 Simulink는 사용자가 시작·정지한다. 저장 형상의 차이는 부록 A에서 관리하고, 이전 모델과 최종 모델의 기능적 운용 동등성은 담당자 확인(EV-OWNER-014)으로 수용한다.

# 4. 소프트웨어 형상항목 구조설계

## 4.1 소프트웨어 형상항목(CSCI)

### 4.1.1 CSCI-01 전체 소프트웨어 구성

입력은 GUI ROI·시작/수동/RTH와 센서 상태이다. CSC-05 가 계획을 고정하고 CSC-06 이 현재 경로에서 목표를 만들며 CSC-07 이 단계와 모드 요청을 결정한다. CSC-08 이 제어권 및 명령 적합성을 처리하고 CSC-09 가 데이터 계약을 연결한다. CSC-01~04는 모델 내부에서 안정화와 실제 천이를 실행한다.

![그림 2. CSCI-01의 9개 CSC 및 실행환경 구조도](figures/fig_02_csci01_architecture.svg)

그림 2는 9개 CSC의 논리적 책임과 실행환경을 나타낸다. 하나의 MissionNode·Supervisor 또는 Simulink 모델이 여러 CSC 기능을 구현할 수 있다. ROS2는 경로와 모드 요청을 생성하고 Simulink는 실제 모드 전환과 구동기 출력을 수행한다. command10과 raw27은 방향이 다른 인터페이스이며 Source Service는 별도의 요청·응답 계약이다.

### 4.1.2 CSC 및 CSU 계층구조

아래 구성표는 실제 함수 또는 Subsystem을 기준으로 부여한다. CSU의 ID는 파일을 새로 만들었다는 의미가 아니며 해당 기능 책임을 식별한다.


**표 8. CSC·CSU·설계식별자와 실제 구현 대응**


| CSC | CSU | 설계 ID | 실제 단위 | 기능 | F 기준 구현 |
|---|---|---|---|---|---|
| CSC-01 | CSU-01-01 | D-VTOL-MC-001 | Position Controller for Multicopter / PositionSetpointRateLimiter | 위치 목표 제한·속도 목표 생성 | simulink/main.slx |
| CSC-01 | CSU-01-02 | D-VTOL-MC-002 | Velocity Controller for Multicopter / Acceleration to Thrust & Attitude | 속도 PID·축 gate·추력 방향과 포화 | simulink/main.slx |
| CSC-01 | CSU-01-03 | D-VTOL-MC-003 | Attitude Quaternion Controller / Quaternion Error Calculator | 자세 quaternion 오차와 rate 목표 | simulink/main.slx |
| CSC-01 | CSU-01-04 | D-VTOL-MC-004 | Attitude Controller for Multicopter / Rate PID | 각속도·모멘트 제어 | simulink/main.slx |
| CSC-02 | CSU-02-01 | D-VTOL-FW-001 | Airspeed Controller for Fixed Wing / Airspeed PI | Va 오차→가속도→추력 | simulink/main.slx |
| CSC-02 | CSU-02-02 | D-VTOL-FW-002 | Attitude Setpoint Generator for Fixed Wing / Climb Rate PI | 고도→상승률→pitch | simulink/main.slx |
| CSC-02 | CSU-02-03 | D-VTOL-FW-003 | L1_RollSP_FromEta | L1/Eta/Vg→roll 목표 | simulink/main.slx |
| CSC-02 | CSU-02-04 | D-VTOL-FW-004 | Attitude Controller for Fixed Wing / CoordinatedTurn_Rsp_Generator | 자세·rate·yaw 참조 | simulink/main.slx |
| CSC-03 | CSU-03-01 | D-VTOL-TRN-001 | VTOL Flight Mode Manager | 6모드 Guard 기반 전이 | simulink/main.slx |
| CSC-03 | CSU-03-02 | D-VTOL-TRN-002 | Forward Transition Manager / ForwardSweepReadyCondition | 전방 phase 및 완료·abort | simulink/main.slx |
| CSC-03 | CSU-03-03 | D-VTOL-TRN-003 | Back Transition Manager / BackTransitionEntryGuard | 역방향 phase 및 준비 | simulink/main.slx |
| CSC-03 | CSU-03-04 | D-VTOL-TRN-004 | Transition Manager / Control Flags Manager | tilt·Va·motor·surface·controller 정책 및 reset | simulink/main.slx |
| CSC-04 | CSU-04-01 | D-VTOL-ACT-001 | Control Allocation for Multicopter | 모멘트·추력→4모터 | simulink/main.slx |
| CSC-04 | CSU-04-02 | D-VTOL-ACT-002 | Control Allocation for Fixed Wing | 모멘트·추력→surface·전방모터 | simulink/main.slx |
| CSC-04 | CSU-04-03 | D-VTOL-ACT-003 | VTOL Actuator Mixer | 속도 혼합·spool·틸트·surface 선택 | simulink/main.slx |
| CSC-04 | CSU-04-04 | D-VTOL-ACT-004 | VTOL Actuator Interface | ROS actuator message 연결 | simulink/main.slx |
| CSC-05 | CSU-05-01 | D-VTOL-PATH-001 | plan_coverage / curvature_connector | rectangle/일반 경로 기하와 선회 연결 | ros2_ws/src/vtol_mission/src/core/coverage.cpp |
| CSC-05 | CSU-05-02 | D-VTOL-PATH-002 | prepare_recon_config | 45후보·경로 방향·시간 비교·snapshot | ros2_ws/src/vtol_mission/src/core/recon_config.cpp |
| CSC-05 | CSU-05-03 | D-VTOL-PATH-003 | altitude_profile / recon_reentry | 지형 고도 envelope·RTH 경로 재연결 | ros2_ws/src/vtol_mission/src/core/recon.cpp |
| CSC-05 | CSU-05-04 | D-VTOL-PATH-004 | recompute_coverage | 지형 cell의 가시 Footprint 합집합; 기본 비활성 | ros2_ws/src/vtol_mission/src/core/coverage.cpp |
| CSC-06 | CSU-06-01 | D-VTOL-GUID-001 | GeographicFrame / TerrainGrid | 좌표 변환·지형 보간 | ros2_ws/src/vtol_mission/src/core/terrain.cpp |
| CSC-06 | CSU-06-02 | D-VTOL-GUID-002 | route_guidance | cursor·투영·L1·Eta·완료 판단 | ros2_ws/src/vtol_mission/src/core/coverage.cpp |
| CSC-06 | CSU-06-03 | D-VTOL-GUID-003 | Supervisor MC_HOME_APPROACH 처리 | 현재 hold·지형 floor·MC 대각선 접근 | ros2_ws/src/vtol_mission/src/core/supervisor_recon.cpp |
| CSC-06 | CSU-06-04 | D-VTOL-GUID-004 | profile_target / route_speed_profile 호출 | FW 목표 고도·속도 preview·slew | ros2_ws/src/vtol_mission/src/core/supervisor_recon.cpp |
| CSC-07 | CSU-07-01 | D-VTOL-MSN-001 | MissionNode live sequence | START·주기 실행·통신/권한 준비 | ros2_ws/src/vtol_mission/src/ros/live_sequence.cpp |
| CSC-07 | CSU-07-02 | D-VTOL-MSN-002 | Supervisor 비행 FSM | 이륙·천이·안정화·모드 요청 | ros2_ws/src/vtol_mission/src/core/supervisor_flight.cpp |
| CSC-07 | CSU-07-03 | D-VTOL-MSN-003 | Supervisor 복귀·착륙 접근 분기 | Scan/Return·MC 접근, 착륙은 supervisor_flight.cpp 공유 | ros2_ws/src/vtol_mission/src/core/supervisor_recon.cpp |
| CSC-07 | CSU-07-04 | D-VTOL-MSN-004 | fail_recon_hold / 재진입 처리 | 수동·복귀·진행 보존·terrain 실패 | ros2_ws/src/vtol_mission/src/core/supervisor_recon.cpp |
| CSC-08 | CSU-08-01 | D-VTOL-AUTH-001 | ControlAuthorityManager / Manual Controller | source 선택·천이 잠금·수동 목표 | simulink/main.slx |
| CSC-08 | CSU-08-02 | D-VTOL-AUTH-002 | MissionCommandDecoder / ModeRequestManager / MissionCommandRecent | 명령 검증·ID·pending·freshness | simulink/main.slx |
| CSC-08 | CSU-08-03 | D-VTOL-AUTH-003 | MissionSetpointAdapter | MC/FW Bus 목표 변환 | simulink/main.slx |
| CSC-09 | CSU-09-01 | D-VTOL-COMM-001 | MissionNode / MissionCommandClient | Pub/Sub·source wrapper·prepare | ros2_ws/src/vtol_mission/src/ros/mission_node.cpp |
| CSC-09 | CSU-09-02 | D-VTOL-COMM-002 | MissionCommandInterfaceNode | command10 검증 Relay | ros2_ws/src/vtol_mission_interface/vtol_mission_interface/command_interface_node.py |
| CSC-09 | CSU-09-03 | D-VTOL-COMM-003 | TelemetryGateway / decode | raw27 검증·GUI 상태 변환 | ros2_ws/src/vtol_mission_interface/vtol_mission_interface/telemetry_gateway_node.py |
| CSC-09 | CSU-09-04 | D-VTOL-COMM-004 | run / launch / owned / stop | 프로세스 실행 의존성과 소유권 관리 | scripts/manager.py |



### 4.1.3 구성요소별 설계식별자 부여

각 CSU에 하나의 주 설계 ID를 대응시켰다. 공유 구현은 표의 근거 열에 표시한다. 수식·인터페이스·요구사항에서 이 ID를 재사용하여 추적성을 유지하며, 다른 의미로 번호를 재할당하지 않는다.

### 4.1.4 소프트웨어 개발형태 및 재사용 식별

main.slx의 기존 제어 구조와 명령·Telemetry 어댑터는 재사용 대상이다. ROS2 terrain/path 및 rectangle 기능은 실제 코드에 확인되는 추가 기능이다. 외부 라이브러리 블록의 내부 구현까지 자체 개발로 분류하지 않는다. 최종/이전 동일 파일은 해시로 확인하며 상이 파일은 최종본을 선택한다.

### 4.1.5 하드웨어 및 실행 자원

Gazebo 기체는 틸트 전방 로터와 후방 로터, FW 제어면을 포함한다. 모델의 ActuatorCommandBus는 모터 4·틸트 2·surface 출력을 가진다. 실제 비행컴퓨터, servo PWM 장치, 통신장치의 인증된 하드웨어 요구는 이번 프로젝트 자료만으로 확정하지 않는다.

## 4.2 소프트웨어 구성요소 간 실행개념

### 4.2.1 CSCI-01 전체 실행개념

센서 callback과 모델 제어주기, mission timer는 독립적이다. Supervisor는 수신 시각과 simulation timestamp를 검사하여 최근 상태를 사용한다. 경로계산은 APPLY 이전의 준비 단계이고 FW 경로 추종은 비행 중 주기 연산이다. 비행 중 전체 경로 최적화를 매 tick 수행하지 않는다.

### 4.2.2 Multicopter Flight Controller 실행개념

MCCommandBus의 pos_sp_ned/yaw_sp를 받아 rate-limited 위치 목표, 속도 목표, 가속도, 추력·자세, 각속도·모멘트, 로터 명령 순으로 처리한다. 천이 정책의 gate 가 XY/Z 가속도 및 적분기의 활성·reset을 제어한다. MC controller 가 존재해도 출력 선택 정책에 따라 actuator로 전달되지 않을 수 있다.

### 4.2.3 Fixed-Wing Flight Controller 실행개념

FWCommandBus의 Va/h/L1/eta를 받는다. Va PI는 body X 추력, 고도→상승률 PI는 pitch, L1은 roll, 자세·rate 제어는 모멘트를 생성한다. control allocation 이 surface와 전방 모터 출력을 산출하고 최종 mixer 가 모드에 따라 선택한다.

### 4.2.4 Flight Mode & Transition Manager 실행개념

VTOLModeCommandBus와 Guard를 통해 6 모드 chart 가 전이한다. Transition Manager의 전·역 manager는 phase와 완료 flag를 산출하며 tilt/airspeed/controller/motor/surface policy를 생성한다. Mode 전이와 actuator 혼합은 같은 단일 스위치가 아니라 이 계층의 협업이다.

### 4.2.5 Actuator Control & Mixing 실행개념

MC/FW allocator 출력과 정책을 입력으로 모터의 선형 속도 혼합, 틸트 공통각 확장, surface enable 선택을 수행한다. MC idle spool과 전환 구간의 rear fade-out 이 포함된다. 최종 값은 ROS actuator interface와 bridge를 통해 Gazebo joint/motor로 전달한다.

### 4.2.6 Path Generation & Management 실행개념

영역의 유효성→여러 반경·진입/복귀 corridor→스캔 방향과 lane 순서→terrain altitude/speed profile→feasibility→예상 임무시간 최소 후보 선택 순이다. 실패 후보는 이유를 보존한다. 선택은 유한 후보집합 안의 최소이며 전역 최적 경로의 증명이 아니다.

### 4.2.7 Guidance Command Generation 실행개념

현재 World 위치와 지상 속도를 경로 segment에 투영한다. 순차 cursor로 앞쪽 target을 찾고 NED course 기준 eta와 실제 target 거리 L1을 산출한다. profile preview 에서 altitude, 곡률 기반 속도 Profile에서 Va를 가져와 slew를 적용한다. MC는 위치·yaw 목표를 별도로 산출한다.

### 4.2.8 Mission Sequencing & Automatic Mode Scheduling 실행개념

START 이후 모드 피드백·안정화·경로완료·사용자 요청을 조건으로 FSM을 진행한다. 전방/역방향 공간 예약은 계획에서 결정하지만 실제 모드 변경은 조건과 Telemetry에 따라 이루어진다. 계획상 reverse point를 통과했다고 MCMode를 가정하지 않는다.

### 4.2.9 Flight Authority & Command Processing 실행개념

Mission 목표를 먼저 prepare 하고 Source Service를 요청한 후 실제 명령 stream을 사용한다. 수동 해제 후 FW RTH는 현재 위치·course로 연결 경로를 검증한 후 권한을 획득한다. MC RTH는 현재 위치/yaw를 hold로 포착한다. GUI의 자동 복귀는 Continue Scan과 동일하지 않다.

### 4.2.10 ROS2 Communication & Telemetry 실행개념

Relay는 command_input의 숫자 배열을 검증하여 command로 전달한다. 모델이 실제 mode/상태를 raw27로 보낸다. Supervisor는 이를 직접 사용하며 Gateway는 legacy GUI 용 navigation/velocity/attitude/actuator/battery/mode와 진단을 생성한다. Gateway 재구성값을 실제로 측정되지 않은 source로 확장하지 않는다.

### 4.2.11 경로 생성부터 제어명령 실행까지의 통합 실행개념

경로 계산 결과를 화면에 표시하고 APPLY 한 snapshot의 mission_id를 고정한다. START 가 Trigger service로 전달되면 준비와 authority 검사를 거쳐 event ID의 시동·비행시작 요청을 송신한다. 이후 매 10 Hz의 목표는 모델의 하위 제어주기에서 유지·추종된다. 착륙 접촉 확인은 별도 service 이며 사용자 확인 없는 COMPLETE 선언을 하지 않는다.

![그림 3. ROI 계산에서 START와 착륙 완료까지의 시퀀스](figures/fig_03_mission_sequence.svg)

그림 3: Planner와 Supervisor는 MissionNode가 사용하는 내부 구현체이다. 서비스 응답, 명령 전달 및 raw27의 실제 모드 관측을 분리하여 표시하였다. 착륙 종료에는 사용자 접촉 확인이 포함된다.

## 4.3 인터페이스 간 연동개념

### 4.3.1 인터페이스 대상 식별과 다이어그램

인터페이스는 배치 프로세스 경계와 CSCI 책임 경계를 함께 표시한다. CSCI-01 내부 ROS2–Simulink 연결은 물리적으로 메시지를 사용하더라도 외부 CSCI 연결이 아니다.

#### 4.3.1.1 외부 인터페이스

##### 4.3.1.1.1 외부 인터페이스 구성도

![그림 4. 외부 센서·구동기·GMS·Payload 연동도](figures/fig_04_external_interfaces.svg)

그림 4: Gazebo 센서 상태는 Bridge를 거쳐 비행제어와 임무 운용에 사용되며, 구동기 명령은 반대 방향으로 전달된다. GMS와 임무장비에는 각각 정의된 상태 인터페이스를 사용한다.

##### 4.3.1.1.2 외부 인터페이스 목록


**표 9. 외부 인터페이스 목록**


| ID | 상대 | 데이터 | 책임 |
|---|---|---|---|
| IE-0001 | Gazebo 센서/상태 | odom,IMU,GNSS,airspeed,joint 상태 | CSC-01/02/09 |
| IE-0002 | Gazebo 구동기 | motor4,tilt2,surface 명령 | CSC-04/09 |
| IE-0003 | CSCI-03 GMS | telemetry_to_gms → UDP JSON | CSC-09 |
| IE-0004 | CSCI-02 payload 연계 | 기체 pose/joints와 실제 짐벌 방향, 카메라 footprint 관측 | CSC-09; payload 내부는 범위 밖 |



#### 4.3.1.2 내부 인터페이스

##### 4.3.1.2.1 내부 인터페이스 구성도

![그림 5. CSCI-01 내부 Topic·Service·Bus 연결도](figures/fig_05_topics_services_buses.svg)

그림 5: command10은 목표와 운용 명령을, raw27은 기체 상태와 실제 모드를 전달한다. Source Service는 별도의 요청·응답 계약이며 MCCommandBus, FWCommandBus 및 ActuatorCommandBus는 모델 내부 신호 계약이다.

##### 4.3.1.2.2 내부 인터페이스 목록


**표 10. 내부 인터페이스 목록**


| ID | 계약 | 흐름 | 책임 |
|---|---|---|---|
| II-0001 | command10 | Supervisor→Relay→모델 | CSC-06/07/08/09 |
| II-0002 | raw27 | 모델→Supervisor/Gateway | CSC-03/07/09 |
| II-0003 | source SetBool | wrapper→모델, 응답 | CSC-08/09 |
| II-0004 | config/plan/status JSON | GCS 임무 어댑터↔MissionNode | CSC-05/07/09 |
| II-0005 | MCCommandBus | source selector→MC | CSC-08/01 |
| II-0006 | FWCommandBus | source selector→FW | CSC-08/02 |
| II-0007 | mode/transition policy Bus | mode/transition→flags/mixer | CSC-03/04 |
| II-0008 | ActuatorCommandBus | mixer→actuator interface | CSC-04/09 |



#### 4.3.1.3 사용자 인터페이스

##### 4.3.1.3.1 사용자 인터페이스 목록


**표 11. 사용자 인터페이스 목록**


| ID | 조작 | 조건 |
|---|---|---|
| U-0001 | 사각형 지정/경로 계산 | 원점 관측·terrain 정합·크기/경로 feasibility 필요 |
| U-0002 | START | 계획 적용·정상 준비 후 명시 요청; 자동 이륙 없음 |
| U-0003 | 수동비행 | 천이 잠금; progress 동결 |
| U-0004 | 중단/RTH·자동복귀 | 현재 상태 검증; 수동 이후 Scan 재시작 아님 |
| U-0005 | 착륙 접촉 확인 | TOUCHDOWN_CONFIRM 및 실제 지면 접촉 확인 |



## 4.4 데이터베이스 설계

### 4.4.1 데이터베이스 적용 여부 및 데이터 관리 대상

별도 DBMS 사용 근거는 없다. 경로는 메모리의 vector 및 JSON snapshot, terrain은 export 자료, 파라미터는 SLDD/JSON/YAML로 관리한다. SQL table/schema/transaction 설계를 새로 가정하지 않는다.

### 4.4.2 경로·비행 파라미터·설정 데이터 관리구조

ReconMission은 terrain/frame shared read-only 객체, coverage config, scan plan, return_route, Home과 profile 제한을 가진다. APPLY 이후 임무 설정을 고정하고 resume/return의 active route는 별도 보관한다. GUI 재실행이 mission을 새로 초기화해서는 안 된다.

### 4.4.3 데이터 파일 형식 및 저장 정책

mission.json은 기본 운용값, YAML은 노드 동작 설정, terrain metadata는 범위·해시·좌표 정보, SLDD는 모델의 typed parameter/Bus 이다. 로그는 원본 관측과 후처리 요약을 구분하여 보존한다. 이번 문서는 기존 로그에 분석 결과를 덮어쓰지 않는다.


# 5. 소프트웨어 형상항목 상세설계

수식은 별도 표시가 없으면 **A: 저장 구현으로부터 정리한 식**이다. 식의 변수는 설명 문단에서 정의하며 코드의 saturation·reset·gate를 생략한 무제한 제어기로 해석하지 않는다. B는 이론/계획 관계, C는 향후 검토식으로 구분한다. 본 초안에 미구현 개선식을 확정식으로 추가하지 않았다. 파라미터 전체 저장값은 [MODEL_READONLY_ANALYSIS.md](../MODEL_READONLY_ANALYSIS.md), 본문의 사용 위치는 아래 CSU 및 함수표로 연결한다.

## 5.1 Multicopter Flight Controller

### 5.1.1 멀티콥터 비행제어기 개요

CSC-01은 `main/Multicopter Controller`에 대응한다. Position Controller for Multicopter, Velocity Controller for Multicopter, Acceleration to Thrust & Attitude, Attitude Controller for Multicopter 가 주 단위이다. Control Allocation은 물리적으로 같은 하위 모델에 있지만 논리적으로 CSC-04에 배정하였다. 관련 도출 요구는 R-VTOL-SFR-001~004 이며 외부 Mission 목표를 실제 제어기로 연결하는 기능을 대상으로 한다.

![그림 6. MC 위치·속도·자세·각속도 제어 신호 흐름](figures/fig_06_mc_controller.svg)

그림 6: 위치·속도·자세·각속도의 계층별 피드백과 목표 신호를 구분하였다. 제어 출력의 제한, Gate 및 Reset은 현행 모델의 역할을 유지하며, 실제 구현 화면은 하단 참고 패널에 수록하였다.


### 5.1.2 위치제어 알고리즘

PositionSetpointRateLimiter는 현재 실제 위치, 이전 내부 목표, Mission 목표를 구분한다. reset 시 이전 Mission 위치로 점프하지 않고 실제 위치를 포착한다. XY 이동량은 원형 norm 제한, NED D 이동량은 상승/하강의 비대칭 제한이다. Ts 가 0 이하이면 이전 목표를 유지하고 feedforward를 0 으로 만든다.

**식 1. MC 위치 목표의 이산 이동 제한**


$$
\begin{aligned}
\Delta\mathbf p_{NE}&=\mathbf p_{target,NE}-\mathbf p_{sp,NE}^{k-1},\\
\widehat{\Delta\mathbf p}_{NE}&=\Delta\mathbf p_{NE}\min\left(1,\frac{\max(V_{ff},0)T_s}{\|\Delta\mathbf p_{NE}\|}\right),\\
\widehat{\Delta D}&=\operatorname{clip}(D_{target}-D_{sp}^{k-1},-V_{up}T_s,V_{down}T_s),\\
\mathbf p_{sp}^k&=\mathbf p_{sp}^{k-1}+\widehat{\Delta\mathbf p}.
\end{aligned}\tag{1}
$$

목적은 목표 급변 완화이다. p는 NED 위치[m], V 는[m/s], Ts 는[s]이며 입력은 실제/목표/이전 위치, 출력은 내부 위치 목표이다. XY norm 이 0 인 경우 나눗셈을 하지 않는 코드 분기를 적용한다. 근거: chart_60, D-VTOL-MC-001. feedforward 활성 시 제한된 이동량/Ts를 더하며 비활성 시 0 이다.

**식 2. MC 위치 오차의 속도 목표 변환**


$$
\begin{aligned}
\mathbf e_p&=\mathbf p_{sp}-\mathbf p,\qquad \mathbf v_{raw}=\mathbf K_{pp}\odot\mathbf e_p+\mathbf v_{ff},\\
\mathbf v_{NE,sp}&=\mathbf v_{raw,NE}\min\left(1,\frac{V_{NE,max}}{\|\mathbf v_{raw,NE}\|}\right),\\
v_{D,sp}&=\operatorname{clip}(v_{raw,D},-V_{up,max},V_{down,max}).
\end{aligned}\tag{2}
$$

p 는[m], v는 NED[m/s], 위치 P 이득은[s⁻¹]이다. 목적은 위치 오차로부터 제한 속도 생성이며 system_188의 Gain/Sum/Saturation 및 chart_76의 VecNorm2 가 근거다. norm0 예외는 위와 같다. 수동 velocity override flag 가 켜지면 이 계산의 출력 대신 vel_cmd_ned를 선택한다. 위치 목표 feedforward XY 상한 1.5 m/s와 최종 XY 속도 상한 2 m/s는 서로 다르다.

### 5.1.3 속도제어 알고리즘

속도 오차는 목표 속도에서 피드백 속도를 뺀 값이다. P 항은 현재 오차에 비례한 가속도를, I 항은 누적 오차에 대한 보정 상태를 생성한다. D 항은 모델의 측정값 미분·필터 경로에서 얻은 변화량을 음의 피드백으로 합성한다. 따라서 식 (3)의 D 항을 목표값 변화까지 포함한 단순 오차 미분으로 바꾸지 않는다. 적분 상태는 K_iv가 반영된 입력, enable/reset 및 포화 residual에 따른 anti-windup을 거쳐 갱신된다. 이는 무조건적인 연속 적분을 대체 구현한다는 뜻이 아니다. 표 12는 각 항과 실제 데이터 사전 필드를 연결한다. 적분항의 일반적 의미는 $I(t)=I(t_0)+K_i\int_{t_0}^{t}e(\tau)\,d\tau$로 설명할 수 있다(이론적 배경). 실제 모델의 적분 상태는 이 관계에 enable/reset, 상태 제한 및 anti-windup을 적용한 이산 처리이며, 이 일반식으로 기존 블록의 갱신 순서를 대체하지 않는다.

Velocity Controller는 목표-측정 속도 오차와 가속도 추정 D 항, 적분 상태, saturation feedback을 사용한다. 축별 적분 enable/reset과 적분 출력 제한이 있으며 , AccelXYZSelector는 mc/xy/z gate에 따라 가속도를 0 또는 계산값으로 선택한다. 따라서 전방 천이에서 XY 제어 억제와 Z 유지가 가능하다.

**식 3. MC 속도 PID 의 출력 합성 관계**


$$
\mathbf e_v=\mathbf v_{sp}-\mathbf v,\qquad
\mathbf a_{raw}=\mathbf K_{pv}\odot\mathbf e_v+\mathbf I_v-\mathbf K_{dv}\odot\widehat{\dot{\mathbf v}},\qquad
\mathbf a_{cmd}=\operatorname{diag}(g_{mc}g_{xy},g_{mc}g_{xy},g_{mc}g_z)\mathbf a_{raw}.\tag{3}
$$

속도[m/s], 가속도[m/s²], gate는 bool의 0/1 값이며 NED 축이다. 현재 ff 파라미터는 0 이라 feedforward 기여는 0 이다. 적분기 reset과 anti-windup의 분기 연산은 system_276 및 추출 배선표를 기준으로 하며 단순 무조건 적분으로 대체하지 않는다. K_pv, K_iv, K_dv는 표 12의 velocity_control 이득 벡터이다. 근거: Velocity PID와 chart_84, D-VTOL-MC-002.

가속도에서 body Z를 만드는 vector 는[-ax,-ay, g−az]이다. 중력축을 NED Down 으로 취급하므로 고도 상승 명령의 az는 음수이다. TiltLimit의 입력 한계는 사전의 max_tilt에 Gain0.8 이 곱해진 값이다. 단순히 사전 90 도를 실제 tilt 제한이라고 적으면 배선과 다르다.

**식 4. MC 추력 방향과 collective 사전 포화 계산**


$$
\mathbf b_{z,raw}=\frac{[-a_x,-a_y,g-a_z]^T}{\|[-a_x,-a_y,g-a_z]^T\|},\qquad
T_c=\min\left(\frac{m(a_z-g)}{\max(b_{z,limited,z},0.001)},-mg\,r_{idle}\right).\tag{4}
$$

a는 NED[m/s²], m=5.135 kg, g는 vehicle_param, Tc는 부호 있는 NED 추력[N], ridle=0.1 이다. 식 (4)의 분모 하한은 mc_param.accel_to_attitude.limit.min_body_z, 최소 추력 비율은 mc_param.control_allocation.idle_ratio에 대응한다. 목적은 기울기 보상과 최소 추력 유지이며 system_387/389 가 근거다. norm 이 작으면[0,0,1]을 사용한다. 이후 system_384 에서 Z 우선 dynamic saturation 및 남은 XY 추력 크기를 계산하므로 이 식만으로 최종 actuator 추력을 정의하지 않는다. XY 제한은 총 추력 한도와 제한된 Z의 제곱 차의 sqrt를 이용하고 음수는 0 으로 포화한다.

### 5.1.4 자세제어 알고리즘

YawAndBodyZToRotM은 yaw reference yC=[−sinψ, cosψ,0]와 제한 body Z의 외적으로 body X를 구성한다. 역전/수평 thrust 특이점과 작은 norm 대체값을 가진다. 생성 회전행렬을 목표 quaternion 으로 변환한 후 현재 quaternion과 비교한다. quaternion의 q 와−q 가 같은 자세라는 성질을 이용해 scalar 성분 음수일 때 부호를 뒤집는다.

**식 5. Quaternion 자세 오차와 MC rate 목표**


$$
q_e=\operatorname{canon}\{\operatorname{canon}(q)^{-1}\otimes\operatorname{canon}(q_{sp})\},\quad
\mathbf e_R=2[q_{e1},q_{e2},q_{e3}]^T,\quad
\boldsymbol\omega_{sp}=\operatorname{clip}(\mathbf K_R\odot\mathbf e_R,\boldsymbol\omega_{min},\boldsymbol\omega_{max}).\tag{5}
$$

q는 scalar-first 무차원 quaternion, rate는 body[rad/s], K_R과 축별 제한은 표 12의 attitude_control 필드에 대응한다. 목적은 자세 오차를 각속도 목표로 변환하는 것이며 system_486/497, chart_137/144/151 이 근거다. IMU enable 검출 전 출력 gate와 별도의 attitude SP feedforward 경로가 존재하므로 전체 입력 합성은 상위 Attitude Controller 배선을 함께 참조한다.

### 5.1.5 각속도제어 알고리즘

Rate PID는 body rate 오차의 P+I와 추정 각가속도 D 감쇠를 구성한다. 명령 rate 변화 feedforward 및 measured angular acceleration의 이산 필터를 구별한다. 파라미터 Kp=[2.5,2,1.2], Ki=[0.6,1.2,0.009], Kd=[0.12,0.1,0], ff=[0.05,0.05,0]이며 출력 모멘트 제한은±[3,3,1]이다. 적분기 범위는±[0.5,0.5,0.15], antiwindup gain5 이다.

**식 6. MC rate 제어의 합산 및 포화 구조**


$$
\begin{aligned}
\mathbf e_\omega&=\boldsymbol\omega_{sp}-\boldsymbol\omega,\\
\boldsymbol\tau_{raw}&=\mathbf K_{p\omega}\odot\mathbf e_\omega+\mathbf I_\omega-\mathbf K_{d\omega}\odot\widehat{\dot{\boldsymbol\omega}},\\
\boldsymbol\tau_{cmd}&=\operatorname{clip}(\boldsymbol\tau_{raw},\boldsymbol\tau_{min},\boldsymbol\tau_{max}).
\end{aligned}\tag{6}
$$

식 (6)의 K_pω/K_iω/K_dω와 τ_min/τ_max는 표 12의 rate_control 필드에 대응한다. 목적은 body 모멘트[N·m] 생성, 입력 rate[rad/s]/각가속도[rad/s²]이다. 근거는 Rate PID와 상위 rate 합성 배선, D-VTOL-MC-004 이다. 이 식은 PID 합산부이며 별도 feedforward 가산 위치와 anti-windup residual은 MODEL_READONLY_ANALYSIS의 해당 시스템으로 추적한다. 포화가 발생하면 적분 enable 논리 및 residual 피드백이 동작한다. 

### 5.1.6 입력·출력 및 제어 파라미터


**표 12. MC 제어식 기호와 데이터 사전 파라미터 대응**

| 제어계층 | 핵심 기호·역할 | 실제 대표 필드 |
|---|---|---|
| attitude_control | K_p / 목표·적분·출력 제한 구분 | `mc_param.attitude_control.kp.x` |
| rate_control | K_aw, K_pω, K_i / 목표·적분·출력 제한 구분 | `mc_param.rate_control.antiwindup_gain`<br>`mc_param.rate_control.kp.x`<br>`mc_param.rate_control.ki.x` |
| accel_to_attitude | 축별 목표 제한, 추력 포화 한계 / 목표·적분·출력 제한 구분 | `mc_param.accel_to_attitude.limit.max_tilt_rad`<br>`mc_param.accel_to_attitude.thrust_limit.upper_hover_ratio` |
| velocity_control | K_aw, K_pv, K_i / 목표·적분·출력 제한 구분 | `mc_param.velocity_control.antiwindup_gain`<br>`mc_param.velocity_control.kp.x`<br>`mc_param.velocity_control.ki.x` |
| position_control | K_pp / 목표·적분·출력 제한 구분 | `mc_param.position_control.kp.x` |

표 12는 기호·제어계층별 대표 필드를 보여준다. 같은 기호가 사용되는 다른 축의 필드와 제한값은 [전체 파라미터 대응표](../V3/PARAMETER_MAPPING_V3.md)에 원래 경로 그대로 수록하였다. 축별 이득을 서로 같은 값으로 가정하지 않는다.


**표 13. MC 인터페이스와 실행 계약**


| 입력/출력 | 자료·단위 | 사용/처리 |
|---|---|---|
| MCCommandBus.pos_sp_ned | double3, m NED | rate-limited 위치 목표 |
| MCCommandBus.yaw_sp | double, rad | 절대yaw |
| MCCommandBus.vel_cmd_ned | double3, m/s NED | 수동속도 override 경로 |
| EstimatedStatesBus | 위치·속도·자세·각속도 | 측정/추정 피드백 |
| ControllerFlags/MCAccelGate | bool 구조 | reset·enable·축 gate |
| MC 추력·모멘트 | N / N·m | CSC-04 allocator 입력 |

### 5.1.7 제어기 설계 제한사항

MC 제어기는 제한된 위치·속도·자세·각속도 목표를 직렬로 처리한다. 제어출력 포화, 축별 enable과 reset은 모드 및 천이 정책과 연동된다. 지형을 참조한 목표 위치 생성은 CSC-05/06이 수행하며 MC 내부 제어이득은 param.sldd에서 관리한다. 본 절은 현행 Gazebo 시뮬레이션 조건의 제어 구조를 설명한다.

## 5.2 Fixed-Wing Flight Controller

### 5.2.1 고정익 비행제어기 개요

CSC-02는 `main/Fixed Wing Controller`의 Airspeed Controller, Attitude Setpoint Generator, Attitude Controller 및 rate 제어를 포함한다. 고도와 속도를 완전 결합하는 TECS 가 확인된 것은 아니며, 실제 PI 계층과 L1 횡유도를 기술한다. 관련 요구 R-VTOL-SFR-005~007, CSU-02-01~04 이다.

![그림 7. FW Va·고도·L1 입력에서 추력·자세까지의 구조](figures/fig_07_fw_controller.svg)

그림 7은 Va 기반 추력, 고도·상승률 기반 Pitch 목표 및 L1/Eta 기반 Roll 목표의 경로를 구분한다. 횡유도는 지상속도 Vg를, Coordinated-turn 참조는 대기속도 Va를 사용한다. 자세·각속도 제어 출력은 Control Allocation과 모드별 Mixing으로 전달된다.

### 5.2.2 대기속도 제어 알고리즘

목표 대기속도와 실제 대기속도의 차이를 PI 제어하여 가속도 명령을 생성한다. 천이 중에는 활성 정책의 목표 Va를 선택한다. 가속도를 제한한 뒤 기체 질량을 곱하고 추력 feedforward를 더하여 body X 추력을 생성한다. 식 (7)의 이득과 제한값은 표 14의 airspeed_control 파라미터에 대응한다.

**식 7. FW 속도 PI 와 body X 추력**


$$
\begin{aligned}
e_a&=V_{a,sp}-V_a,\\
a_{raw}&=K_{pa}e_a+I_a,\qquad a_c=\operatorname{clip}(a_{raw},a_{min},a_{max}),\\
T_x&=T_{ff}+m a_c.
\end{aligned}\tag{7}
$$

식 (7)의 K_pa/K_ia, a_min/a_max 및 T_ff는 표 14의 airspeed_control 필드에 대응한다. 입력 Va[m/s], 출력 Tx[N]는 body X 이다. PI integral의 입력에는 saturation residual과 conditional enable 이 반영된다. 목적은 목표 속도 유지이며 system_1618/1624 가 근거다. 가속도 제한은 상승률 한계와 다르다. 

### 5.2.3 고도 및 종방향 제어 알고리즘

NED 위치 D의 부호를 바꾼 고도 h와 수직속도 V_D의 부호를 바꾼 상승률 w를 피드백한다. 제한된 고도 목표의 오차로 상승률 목표를 만들고, 상승률 PI에 기하학적 pitch feedforward를 더한다. 식 (8)은 이 계층 관계를 나타내며 표 14가 이득과 제한 파라미터를 연결한다.

**식 8. FW 고도에서 상승률·pitch 목표 생성**


$$
\begin{aligned}
h&=-D,\qquad w=-V_D,\\
w_{sp}&=\operatorname{clip}\{K_h(h_{sp,limited}-h),w_{min},w_{max}\},\\
\theta_{ff}&=\operatorname{clip}\left\{\arcsin\frac{w_{sp}}{\max(V_a,V_{a,min})},\theta_{ff,min},\theta_{ff,max}\right\},\\
\theta_{sp}&=\operatorname{clip}\{K_{pw}(w_{sp}-w)+I_w+\theta_{ff},\theta_{min},\theta_{max}\}.
\end{aligned}\tag{8}
$$

h[m]는 NED 원점 상대, w[m/s]는 Up, theta[rad]는 body pitch 이다. 입력은 hsp, position, velocity, Va 이며 출력은 pitch SP 이다. 목적은 종방향 고도 추종, 근거는 system_1474/1512, D-VTOL-FW-002 이다. 적분 이득·상태 제한·anti-windup은 표 14의 climb_rate_control 필드에 대응한다. w 제한과 Va 최소 8로 asin 입력범위가 제한된다.  ROS2 altitude slew1 m/s와 모델 rate limit은 서로 다른 계층이다.

### 5.2.4 횡방향 제어 알고리즘

ROS2는 경로 상의 90 m lookahead를 사용해 target을 정하지만 모델에 보내는 L1은 현재 기체→target 의 실제 수평 거리이다. 따라서 L1은 비행 중변한다. 모델은 L1 하한 20 m, Vg 하한 8 m/s, gain0.9를 적용한다. eta는 NED clockwise course와 target 방향의 차이다.

**식 9. 실제 L1 횡가속도 및 roll 목표**


$$
\begin{aligned}
V_e&=\max(V_g,V_{g,min}),\qquad L_e=\max(L_1,L_{min}),\\
a_y&=\operatorname{clip}\left(K_{L1}\frac{2V_e^2}{L_e}\sin\eta,-g\tan\phi_{max},g\tan\phi_{max}\right),\\
\phi_{target}&=\operatorname{clip}\{\arctan(a_y/g),-\phi_{max},\phi_{max}\}.
\end{aligned}\tag{9}
$$

식 (9)의 K_L1, V_g,min, L_min 및 φ_max는 표 14의 l1_guidance 필드에 대응한다. 목적은 유도각을 roll 목표로 변환하는 것이다. Vg[m/s], L1[m], eta/phi[rad], ay[m/s²]를 사용한다. 코드에서는 18°가 rad 값 0.314159...로 저장된다. chart_246 `L1_RollSP_FromEta`, D-VTOL-FW-003 이 근거다. persistent 초기화와 eta wrap은 함수에 존재한다. 

**식 10. FW roll 목표 변화율 제한**


$$
\phi_{sp}^k=\phi_{sp}^{k-1}+\operatorname{clip}(\phi_{target}-\phi_{sp}^{k-1},-\dot\phi_{max}T_s,\dot\phi_{max}T_s),\quad\dot\phi_{max}=0.3926990817.\tag{10}
$$

식 (10)의 phi는 rad, phidot는 rad/s, Ts는 갱신 간격[s]이다. chart_246은 Roll 목표의 급격한 변화를 제한한다. 선회와 직선 구간에서 L1 이득 자체를 바꾸지는 않는다. 기하학적 L1 거리 갱신, Va 16/20 m/s 전환, L1 최소거리 제한 및 Roll 변화율 제한은 각각 다른 기능이다.

### 5.2.5 자세 및 각속도 제어 알고리즘

Roll·pitch 자세 오차를 각속도 목표로 변환한 뒤 body rate 제어계층에서 모멘트를 생성한다. 자세 제어와 rate 제어는 각자의 이득·적분 제한·출력 제한을 사용한다. Yaw rate 참조는 식 (11)의 CoordinatedTurn_Rsp_Generator가 생성한다.

**식 11. Coordinated-turn yaw rate 참조**


$$
r_{target}=\operatorname{clip}\left(K_{ct}\frac{g\sin\phi\cos\theta}{\max(V_a,V_{a,min})},-r_{max},r_{max}\right).\tag{11}
$$

식 (11)의 입력은 측정 Roll·Pitch[rad]와 대기속도 Va[m/s]이며 출력은 Body Yaw Rate[rad/s]이다. Coordinated-turn 이득, 최소 대기속도, Yaw Rate 한계 및 후단 변화율 제한은 표 14의 coordinated_turn 파라미터와 연결된다. chart_236은 선회에 필요한 Yaw Rate 참조를 생성한다. Va를 지상속도 Vg로 바꾸지 않으며 자세·각속도 제어의 Enable/Reset과 포화 잔차 경로를 유지한다.

### 5.2.6 입력·출력 및 제어 파라미터


**표 14. FW 제어식 기호와 데이터 사전 파라미터 대응**

| 제어계층 | 핵심 기호·역할 | 실제 대표 필드 |
|---|---|---|
| rate_control | K_aw, K_pω, K_i / 목표·적분·출력 제한 구분 | `fw_param.rate_control.antiwindup_gain.x`<br>`fw_param.rate_control.kp.x`<br>`fw_param.rate_control.ki.x` |
| coordinated_turn | K_ct, Va_min / 목표·적분·출력 제한 구분 | `fw_param.coordinated_turn.gain`<br>`fw_param.coordinated_turn.min_airspeed_mps` |
| attitude_control | K_p, K_i, K_d / 목표·적분·출력 제한 구분 | `fw_param.attitude_control.kp.x`<br>`fw_param.attitude_control.ki.x`<br>`fw_param.attitude_control.kd.x` |
| l1_guidance | K_L1, Vg_min, L_min / 목표·적분·출력 제한 구분 | `fw_param.l1_guidance.gain`<br>`fw_param.l1_guidance.min_ground_speed_mps`<br>`fw_param.l1_guidance.min_distance_m` |
| altitude_control | K_h / 목표·적분·출력 제한 구분 | `fw_param.altitude_control.kp` |
| climb_rate_control | Va_min, K_pw, K_i / 목표·적분·출력 제한 구분 | `fw_param.climb_rate_control.min_airspeed_mps`<br>`fw_param.climb_rate_control.kp`<br>`fw_param.climb_rate_control.ki` |
| airspeed_control | K_pa, K_i, K_aw / 목표·적분·출력 제한 구분 | `fw_param.airspeed_control.kp`<br>`fw_param.airspeed_control.ki`<br>`fw_param.airspeed_control.antiwindup_gain` |

표 14는 기호·제어계층별 대표 필드를 보여준다. 같은 기호가 사용되는 다른 축의 필드와 제한값은 [전체 파라미터 대응표](../V3/PARAMETER_MAPPING_V3.md)에 원래 경로 그대로 수록하였다. 축별 이득을 서로 같은 값으로 가정하지 않는다.


**표 15. FW 주요 입출력**


| 항목 | 단위/형 | 의미 |
|---|---|---|
| airspeed_sp_mps | double m/s | 목표대기속도, 직선20/선회16 기본 |
| altitude_sp_m | double m | NED 원점상대−D, WorldZ 아님 |
| l1_dist_m | double m | 현재 기체와 guidance target 수평거리 |
| l1_eta_rad | double rad | course 대비target유도각 |
| Vg | double m/s | L1가속도용지상속도 |
| Va | double m/s | 속도 PI·상승률feedforward·coordinatedturn |
| Tx 및 body torque | N, N·m | Allocation에 전달 |

### 5.2.7 제어기 설계 제한사항

FW 제어기는 Va와 고도의 종방향 제어 및 L1/Eta의 횡방향 제어를 구분한다. ROS2의 직선·선회 속도 계획과 모델의 roll·rate 제한을 함께 적용한다. 제어면 명령은 현행 allocation 및 mixing을 따르며, 실물 Servo 보정이나 전 비행영역의 인증 분석은 본 문서의 기술 범위가 아니다.

## 5.3 Flight Mode & Transition Manager

### 5.3.1 비행모드 관리 구조

CSC-03은 상위 6개 상태를 갖는 `VTOL Flight Mode Manager`와 하위 `Transition Manager`로 구성된다. Guard 생성, 내부 Phase 전이, 정책 생성 및 Reset 관리가 협력한다. ROS2의 REQUEST_FW/MC는 VTOLModeCommandBus로 변환되며 천이 완료 플래그를 직접 설정하지 않는다. 관련 요구사항은 R-VTOL-SFR-008~010이다.

### 5.3.2 Stateflow 기반 상태전이 설계


**표 16. chart_158 의 실제 전이 조건**


| SSID | 출발 | 도착 | Guard / label |
|---|---|---|---|
| 2 | 초기 | EngineOff | default |
| 13 | Idle | MCMode | [VTOLModeCommand.flight_start_cmd && ...<br> VTOLModeGuard.mc_idle_entry_ready && ...<br> ~VTOLModeCommand.flight_stop_cmd && ...<br> ~VTOLModeCommand.engine_stop_cmd] |
| 15 | FWTransition | MCMode | [VTOLTransitionStatus.fw_transition_abort_complete] |
| 9 | EngineOff | Idle | [VTOLModeCommand.engine_start_cmd && ...<br> VTOLModeGuard.system_ready && ...<br> ~VTOLModeCommand.engine_stop_cmd] |
| 16 | MCMode | FWTransition | [VTOLModeCommand.mode_to_fw_cmd && ...<br> VTOLModeGuard.fw_transition_entry_ready] |
| 23 | Idle | EngineOff | [VTOLModeCommand.engine_stop_cmd] |
| 25 | MCMode | Idle | [VTOLModeCommand.flight_stop_cmd && ...<br> VTOLModeGuard.mc_idle_entry_ready] |
| 20 | MCTransition | MCMode | [VTOLTransitionStatus.mc_transition_complete] |
| 17 | FWTransition | FWMode | [VTOLTransitionStatus.fw_transition_complete] |
| 18 | FWMode | MCTransition | [VTOLModeCommand.mode_to_mc_cmd && ...<br> VTOLModeGuard.mc_transition_entry_ready] |



![그림 8. 실제 비행모드 Stateflow 전이도](figures/fig_08_vtol_stateflow.svg)

그림 8은 상위 여섯 Flight Mode와 내부 Transition Phase를 구분한다. 도식 내 번호는 화살표와 전이 조건을 연결하며 표 16과 대응한다. AbortReturn은 정천이 내부 Phase이다. ROS2 요청 수신이나 서비스 응답만으로 실제 모드 전환 완료를 판단하지 않는다.

### 5.3.3 MC→FW 정천이 제어

ForwardTransitionEntryGuard는 수직속도, Roll·Pitch, 양쪽 틸트의 평균·차이 및 조건 유지 시간을 사용한다. 저장 기준값은 |Vz|≤0.4 m/s, Roll·Pitch 15°, 틸트 평균 8°, 틸트 차이 5° 및 확인 시간 0.25 s이다. 비교 연산의 경계는 해당 함수에 따른다. 정천이 AccelHold의 틸트 목표는 20°이다. Sweep 준비에는 Va 최소 14 m/s, 틸트 오차 4°·차이 6°, 하강 2 m/s·상승 3 m/s, 고도 손실 6 m 및 확인 시간 0.5 s 조건을 사용한다.

TiltSweep의 틸트 목표는 90°이며 상승 방향 변화율은 0.15 rad/s이다. 완료 조건에는 틸트 최소 88°, 양쪽 틸트 차이 8°, Va 최소 15 m/s 및 조건 유지 시간 0.5 s를 사용한다. 모델의 정천이 완료와 ROS2의 FW_STABILIZE 완료는 구별한다. 경로계획의 천이 예약 거리 450 m와 Runout 200 m는 Guard 조건을 대체하지 않는다.

![그림 9. MC→FW 정천이 실행 과정](figures/fig_09_forward_transition.svg)

그림 9: 전방 요청과 Entry Guard 이후 AccelHold, TiltSweep, Complete 순으로 진행한다. AbortReturn과 AbortComplete는 실제 모델에 존재하는 복귀 분기이며 실제 FWMode 관측 후 ROS2가 다음 단계를 진행한다.

### 5.3.4 FW→MC 역천이 제어

BackTransitionEntryGuard는 Va 최소 18 m/s, |Vz|≤0.5 m/s, Roll 8°, Yaw Rate 5°/s, 틸트 최소 88°·차이 10° 및 확인 시간 0.3 s 조건을 사용한다. 따라서 선회 속도 16 m/s에서 곧바로 역천이를 요청하지 않고 복귀 말단 직선에서 목표 Va를 20 m/s로 회복한다.

DecelHold는 Va 목표 15 m/s와 완료속도 16 m/s 조건을 사용하며 틸트 90°를 유지한다. TiltSweep는 Va 8 m/s, 틸트 목표 0° 및 ±0.3 rad/s의 변화율을 사용한다. MotorBlend는 평균 틸트 10°에서 2°까지의 정책에 따라 MC 출력을 연결한다. Complete 이후 ROS2는 수평속도와 자세 안정화를 별도로 판정한다. 각 Phase의 입력 조건과 정책은 Transition Manager의 하위 조건 블록·Policy 함수에 대응한다.

![그림 10. FW→MC 역천이 및 MC 안정화 과정](figures/fig_10_back_transition.svg)

그림 10: Simulink의 DecelHold, TiltSweep, MotorBlend와 ROS2의 MC 안정화 단계를 구분하였다. 역천이 완료 모드 피드백을 확인한 뒤 Home 접근을 진행한다.

### 5.3.5 비행모드 전환 승인 및 거부 조건

Idle 진입 Guard는 MC 틸트 정합, 정지속도 0.2 m/s 및 확인 시간 0.5 s를 사용한다. Engine Start에는 system_ready와 상충하는 Engine Stop 명령의 부재가 필요하다. Flight Start에는 mc_idle_entry_ready와 Stop 명령의 부재가 필요하다. 모델의 Pending 제한은 5 s이며 ROS2 요청 Timeout 4 s와 별도로 관리한다. Source Service가 성공하더라도 Mode Guard가 false이면 실제 비행모드는 전환되지 않는다.

### 5.3.6 천이 과정의 제어출력 선택 및 전환

Transition의 Tilt/Airspeed/Surface/Controller/Motor Policy와 ControlFlagsManager가 제어출력 선택을 담당한다. 전방 천이에서는 전방 모터의 MC/FW 출력을 혼합하고 후방 모터 출력을 점차 줄인다. 역천이에서는 Phase별 FW 추력 해제와 MC 출력 혼합을 수행한다. Enable/Reset은 적분 상태와 목표 초기화에도 작용하므로 모터 작동 여부만으로 제어기 내부 상태를 판단하지 않는다.

### 5.3.7 비정상 천이 및 오류 처리

전방 Abort 검출에는 하강 4 m/s, 상승 6 m/s, Roll 45°, Pitch 50°, 틸트 차이 17°, 틸트 범위 −10~105° 등의 기준과 확인 시간 0.1 s를 사용한다. Abort 이후 MC 틸트 복귀 조건을 확인하여 MCMode로 돌아간다. 역천이에는 별도의 Abort Chart를 정의하지 않는다. ROS2 Timeout은 임무 실패 처리이며 모델 내부 Phase를 강제로 완료시키지 않는다.


**표 17. 모드 Guard·천이 저장 파라미터 — param.sldd data/chunk0.xml**


| 항목 | 형 | 배열 크기 | 저장 값 |
|---|---|---|---|
| system_param.mode_guard.mc_tilt_tolerance_rad | double | scalar | 0.034906585039886591 |
| system_param.mode_guard.stationary_speed_limit_mps | double | scalar | 0.2 |
| system_param.mode_guard.idle_entry_hold_time_s | double | scalar | 0.5 |
| system_param.mode_guard.fw_transition.vz_abs_max_mps | double | scalar | 0.4 |
| system_param.mode_guard.fw_transition.roll_abs_max_rad | double | scalar | 0.26179938779914941 |
| system_param.mode_guard.fw_transition.pitch_abs_max_rad | double | scalar | 0.26179938779914941 |
| system_param.mode_guard.fw_transition.tilt_avg_abs_max_rad | double | scalar | 0.13962634015954636 |
| system_param.mode_guard.fw_transition.tilt_diff_max_rad | double | scalar | 0.087266462599716474 |
| system_param.mode_guard.fw_transition.confirm_time_s | double | scalar | 0.25 |
| system_param.mode_guard.mc_transition.airspeed_min_mps | double | scalar | 18.0 |
| system_param.mode_guard.mc_transition.vz_abs_max_mps | double | scalar | 0.5 |
| system_param.mode_guard.mc_transition.roll_abs_max_rad | double | scalar | 0.13962634015954636 |
| system_param.mode_guard.mc_transition.yaw_rate_abs_max_rad_s | double | scalar | 0.087266462599716474 |
| system_param.mode_guard.mc_transition.tilt_min_rad | double | scalar | 1.53588974175501 |
| system_param.mode_guard.mc_transition.tilt_diff_max_rad | double | scalar | 0.17453292519943295 |
| system_param.mode_guard.mc_transition.confirm_time_s | double | scalar | 0.3 |
| system_param.transition.fw_abort.vz_descent_max_mps | double | scalar | 4.0 |
| system_param.transition.fw_abort.vz_climb_abs_max_mps | double | scalar | 6.0 |
| system_param.transition.fw_abort.roll_abs_max_rad | double | scalar | 0.78539816339744828 |
| system_param.transition.fw_abort.pitch_abs_max_rad | double | scalar | 0.87266462599716477 |
| system_param.transition.fw_abort.tilt_diff_max_rad | double | scalar | 0.29670597283903605 |
| system_param.transition.fw_abort.tilt_min_rad | double | scalar | -0.17453292519943295 |
| system_param.transition.fw_abort.tilt_max_rad | double | scalar | 1.8325957145940461 |
| system_param.transition.fw_abort.confirm_time_s | double | scalar | 0.1 |
| system_param.transition.back.decel_airspeed_target_mps | double | scalar | 15.0 |
| system_param.transition.back.decel_complete_airspeed_mps | double | scalar | 16.0 |
| system_param.transition.back.decel_tilt_target_rad | double | scalar | 1.5707963267948966 |
| system_param.transition.back.sweep_airspeed_target_mps | double | scalar | 8.0 |
| system_param.transition.back.sweep_tilt_target_rad | double | scalar | 0.0 |
| system_param.transition.back.tilt_slew_rate_up_rad_s | double | scalar | 0.3 |
| system_param.transition.back.tilt_slew_rate_down_rad_s | double | scalar | -0.3 |
| system_param.transition.back.motor_blend_start_tilt_rad | double | scalar | 0.17453292519943295 |
| system_param.transition.back.complete_tilt_max_rad | double | scalar | 0.034906585039886591 |
| system_param.transition.back.motor.mc_blend_start_rad | double | scalar | 0.17453292519943295 |
| system_param.transition.back.motor.mc_blend_complete_rad | double | scalar | 0.034906585039886591 |
| system_param.transition.fw.accel_hold_tilt_target_rad | double | scalar | 0.3490658503988659 |
| system_param.transition.fw.sweep_ready_airspeed_min_mps | double | scalar | 14.0 |
| system_param.transition.fw.sweep_ready_tilt_tolerance_rad | double | scalar | 0.069813170079773182 |
| system_param.transition.fw.sweep_ready_tilt_diff_max_rad | double | scalar | 0.10471975511965977 |
| system_param.transition.fw.sweep_ready_vz_descent_max_mps | double | scalar | 2.0 |
| system_param.transition.fw.sweep_ready_vz_climb_abs_max_mps | double | scalar | 3.0 |
| system_param.transition.fw.sweep_ready_altitude_loss_max_m | double | scalar | 6.0 |
| system_param.transition.fw.sweep_ready_confirm_time_s | double | scalar | 0.5 |
| system_param.transition.fw.complete_tilt_min_rad | double | scalar | 1.53588974175501 |
| system_param.transition.fw.complete_tilt_diff_max_rad | double | scalar | 0.13962634015954636 |
| system_param.transition.fw.complete_airspeed_min_mps | double | scalar | 15.0 |
| system_param.transition.fw.complete_hold_time_s | double | scalar | 0.5 |
| system_param.transition.fw.abort_return_tilt_abs_max_rad | double | scalar | 0.034906585039886591 |
| system_param.transition.fw.abort_return_tilt_diff_max_rad | double | scalar | 0.13962634015954636 |
| system_param.transition.fw.tilt_sweep_target_rad | double | scalar | 1.5707963267948966 |
| system_param.transition.fw.tilt_slew_rate_up_rad_s | double | scalar | 0.15 |
| system_param.transition.fw.tilt_slew_rate_down_rad_s | double | scalar | -0.15 |
| system_param.transition.fw.motor.front_blend_start_rad | double | scalar | 0.3490658503988659 |
| system_param.transition.fw.motor.front_blend_end_rad | double | scalar | 1.5707963267948966 |
| system_param.transition.fw.motor.front_full_fw_min_rad | double | scalar | 1.53588974175501 |
| system_param.transition.fw.motor.rear_fade_start_rad | double | scalar | 0.52359877559829882 |
| system_param.transition.fw.motor.rear_fade_end_rad | double | scalar | 1.5707963267948966 |
| system_param.transition.fw.motor.rear_zero_min_rad | double | scalar | 1.53588974175501 |
| system_param.manual_control.sample_time_s | double | scalar | 0.01 |


## 5.4 Actuator Control & Mixing

### 5.4.1 구동기 제어 구조

CSC-04는 MC/FW Control Allocation, VTOL Actuator Mixer 및 VTOL Actuator Interface로 구성된다. CSC-03이 모드·천이 정책을 결정하고 CSC-04가 후단 구동기 출력을 혼합한다. 모터는 4개이며 모델의 1-based Index에서 1·3번은 전방, 2·4번은 후방이다. 틸트 출력은 Front-Right와 Front-Left의 2개 채널이다.

![그림 11. Actuator Allocation & Mixing](figures/fig_11_actuator_mixing.svg)

그림 11: MC와 FW의 Control Allocation 결과는 모드·천이 정책에 따라 모터 속도, 틸트 및 제어면 명령으로 선택·혼합된다. 모델의 1-based 채널과 Gazebo의 0-based motorNumber를 구분하여 실제 로터 배치를 표시하였다.

### 5.4.2 로터 추력 명령 생성

MC Control Allocation은 총 추력 Tcol과 Roll·Pitch·Yaw 모멘트에 전·후방의 비대칭 Arm 길이 및 thrust_alpha를 적용한다. 따라서 식 (12)의 배분계수를 단순 대칭 Quad Mixer 계수로 대체하지 않는다.

**식 12. MC 로터별 추력 배분**


$$
\mathbf F=\boldsymbol\alpha T_{col}+\frac14
\begin{bmatrix}
-\tau_x/l_y+\tau_y/l_f+\tau_z/k_m\\
\tau_x/l_y-\tau_y/l_r+\tau_z/k_m\\
\tau_x/l_y+\tau_y/l_f-\tau_z/k_m\\
-\tau_x/l_y-\tau_y/l_r-\tau_z/k_m
\end{bmatrix}.\tag{12}
$$

식 (12)의 입력은 총 추력[N]과 Body 모멘트[N·m], 출력은 각 로터 추력 F[N]이다. Arm 길이는 m 단위이며 전·후방 비대칭 길이와 추력 배분계수 alpha를 사용한다. km은 actuator_param.moment_constant에 해당한다. 구현 근거는 system_651과 D-VTOL-ACT-001이며, 파라미터 명칭만으로 다른 공력계수를 대입하지 않는다.

**식 13. 모터 추력에서 각속도 명령 변환**


$$
\omega_i=\operatorname{clip}\left(\sqrt{\frac{\operatorname{clip}(F_i,0,k_f\omega_{max}^2)}{k_f}},\omega_{min},\omega_{max}\right).\tag{13}
$$

식 (13)의 F는 로터 추력[N], kf는 motor_constant, omega는 모터 각속도[rad/s]이다. system_194의 Saturation/Divide/Sqrt 연산은 추력 제한 후 제곱근을 계산하여 Gazebo 모터 계약에 맞는 속도를 생성한다. 음수 추력을 제곱근 입력으로 사용하지 않는다. 회전 방향을 나타내는 출력 부호 매핑은 이 변환과 구별한다.

### 5.4.3 틸트각 명령 생성

TiltCommandMixer는 TiltPolicy.candidate_rad를 [FR, FL]의 동일한 목표값으로 확장한다. Phase는 상위 정책에서 결정하며 이 함수가 모드를 다시 판정하지 않는다. 틸트 변화율 제한은 정천이 ±0.15 rad/s, 역천이 ±0.3 rad/s이다. Joint 순서와 메시지 배열 순서는 Actuator Interface 및 Bridge의 연결을 따른다.

### 5.4.4 고정익 제어면 명령 생성

FW Control Allocation은 동압에 따른 효율계수, Roll·Pitch 모멘트 및 Trim Lookup을 사용한다. 저장된 동압 상한은 500 Pa이고, Roll과 Pitch 효율계수의 제한 범위는 각각 8~80과 1.5~18이다. Trim 표에서 Va 11~20 m/s에 대응하는 Elevator 각을 보간하며, Surface Enable 정책에 따라 제어면 출력을 선택한다. 제어면 할당과 제한은 현행 모델의 계산 순서를 따른다. 실제 출력을 일률적인 Rudder/Aileron 규약으로 바꾸어 설명하지 않는다.

### 5.4.5 모드별 구동기 명령 혼합 및 제한

**식 14. 천이 중 전·후방 모터 속도 혼합**


$$
\omega_{1,3}=w_{MC}\omega_{MC,1,3}+w_{FW}\omega_{FW,1,3},\qquad
\omega_{2,4}=w_{rear}\omega_{MC,2,4},\qquad 0\le w\le1.\tag{14}
$$

식 (14)의 입력은 모터 각속도[rad/s]와 무차원 정책 가중치이며 출력은 혼합된 모터 각속도[rad/s]이다. chart_401에 구현된 혼합은 추력이 아닌 각속도 공간의 선형 혼합이다. FWMode에서는 전방 FW 출력을 선택하고 후방 출력은 0으로 설정한다. MC Spool은 Idle 추력 [1.28, 1.23, 1.28, 1.23] N과 상승·하강 각각 2 s 설정을 사용한다. 모든 Phase에서 혼합 가중치의 합이 항상 1이라고 가정하지 않는다.


**표 18. 구동기·기체 공통 저장 파라미터 — param.sldd data/chunk0.xml**


| 항목 | 형 | 배열 크기 | 저장 값 |
|---|---|---|---|
| actuator_param.limit.motor_max | double | scalar | 1500.0 |
| actuator_param.limit.tilt_max_rad | double | scalar | 1.5707963267948966 |
| actuator_param.limit.surface_max_rad | double | scalar | 0.78539816339744828 |
| actuator_param.limit.motor_min | double | scalar | 0.0 |
| actuator_param.limit.tilt_min_rad | double | scalar | 0.0 |
| actuator_param.limit.surface_min_rad | double | scalar | -0.78539816339744828 |
| actuator_param.motor_constant | double | scalar | 2.0E-5 |
| actuator_param.moment_constant | double | scalar | 0.06 |
| vehicle_param.gravity_mps2 | double | scalar | 9.81 |
| vehicle_param.mass_kg | double | scalar | 5.135 |


## 5.5 Path Generation & Management

### 5.5.1 경로 생성 소프트웨어의 구성 및 입력 데이터

CSC-05는 coverage.cpp, recon_config.cpp, recon.cpp, terrain.cpp 및 ROS2 recon_interface를 사용한다. 공통 진입점은 `prepare_recon_config(json,root,origin,home,offline_audit)`이다. `mission_plan`은 Preview 실행 경로이며 MissionNode의 Configure Callback은 비동기로 경로를 준비한다. 두 경로는 같은 수학적 구현을 사용하며 Preview와 APPLY에 별도의 알고리즘을 복제하지 않는다.

경로계획 입력은 GUI에서 지정한 두 꼭짓점으로 구성한 직사각형의 네 모서리, 관측된 Home·원점, 지형 Profile 및 기본 임무 설정이다. 최종 GUI는 영역 지정·경로 계산·시작·수동비행·RTH를 제공하며 이득·속도·반경을 직접 입력받지 않는다. 기본 파일의 World 영역은 ±800 m, 즉 1.6×1.6 km이며 전체 지형 2×2 km와 구별한다. APPLY 경로에는 polygon_wgs84와 World 변환이 필요하므로 JSON을 함수에 직접 전달하는 절차와 실제 운용 경로를 혼동하지 않는다.

**표 19. 경로 자료구조와 불변성**


| 실제 자료형 | 필드 | 의미/수명 |
|---|---|---|
| Point3 | x,y,z | World 좌표[m] 또는 명시된 문맥의 3성분 |
| PathPose | x,y,heading | World XY, +X 기준 반시계 방향 [rad] |
| RoutePoint | world,heading,scan,lane | 경로 위치·접선·스캔 여부·Lane ID(-1: 비Scan) |
| CoverageConfig | agl_m,airspeed_mps,radius_m,bank_limit_rad 등 | 기하·광학·제약 |
| CoveragePlan | route,distance_m,spacing_m,coverage_fraction,uncovered_samples,coverage_cell_m | 계획 및 기하 평가 |
| ReconMission | terrain,frame,config,scan,return_route,home_world,lookahead_m 등 | APPLY 후 공유되는 읽기 전용 임무 |
| PreparedRecon | mission,snapshot_json 등 | 준비 결과 및 GUI 표시 계약 |

![그림 12. 직사각형 입력과 후보 경로 생성 구조](figures/fig_12_path_generation.svg)

그림 12는 반경 후보 100/95/90/85/81 m와 진입·복귀 조건을 평가하여 가능한 후보 중 예상 임무시간이 가장 짧은 경로를 선택하는 구조이다. 후보의 최소 반경은 81 m이며 80 m 고정값이 아니다. Scan Lane은 ROI 안쪽 U-turn으로 연결하고 진입·복귀 경로는 별도로 생성한다. 전역 최적해나 완전 촬영 Coverage를 보장하는 절차로 해석하지 않는다.

### 5.5.2 경로 생성 알고리즘 및 수학적 정의

입력 직사각형은 짧은 변 600 m 이상, 긴 변 800 m 이상, 두 변 모두 2,000 m 이하인지 검사한다. 이어 지형 범위, 최소 직선 길이 300 m, Lane 수 2~100개 및 단일 U-turn의 기하 조건을 평가한다. 크기 조건을 만족하더라도 경로 조건을 충족하지 못하면 후보를 채택하지 않는다. 일반 Polygon/Contour 전략은 소스에 남아 있으나 현재 배포 설정은 직사각형 경로계획을 사용한다.

**식 15. 직사각형 로컬 좌표 변환과 lane 배치**


$$
\mathbf q=R(-\theta)\mathbf p_{XY},\quad x_0=x_{min}+m+R_t,\quad x_1=x_{max}-m-R_t,\quad
n=\left\lfloor\frac{y_{max}-y_{min}-2m}{2R_t}\right\rfloor+1,\quad
y_j=\frac{y_{min}+y_{max}-2R_t(n-1)}2+2R_tj.\tag{15}
$$

식 (15)은 선회가 ROI 내부에 배치되도록 직선 양 끝을 반경만큼 안쪽으로 이동시킨다. p, q, x, y, m, Rt의 단위는 m, theta의 단위는 rad이며 j=0..n−1이다. m은 기본 ROI 여유 60 m, Rt는 선회반경이다. 구현은 coverage.cpp의 직사각형 분기(D-VTOL-PATH-001)에 대응하며 최종 경로는 R(theta)를 적용하여 World 좌표로 변환한다.

**식 16. 인접 lane 사이 단일 반원 연결**


$$
x(t)=x_e+dR_t\sin t,\qquad y(t)=y_c-vR_t\cos t,\qquad 0\le t\le\pi.\tag{16}
$$

xe는 직선 끝의 x 좌표, yc는 인접 Lane 사이의 y 좌표이며 d와 v는 ±1의 방향 부호이다. 좌표 단위는 m, 각 t의 단위는 rad이다. 식 (16)은 Lane 간 한 번의 180° U-turn을 생성하며 coverage.cpp에 대응한다. Lane 간격을 2Rt로 정하므로 추가 소원형 선회 없이 연결한다. ROI 여유 60 m는 경로계획 여유이며 진입·복귀 Corridor는 Scan ROI 밖에 위치할 수 있다.

**식 17. 계획 bank 한계에 따른 선회반경 필터**


$$
R_{min}=\frac{V_a^2}{g\tan\phi_{max}}.\tag{17}
$$

**B: 정상 수평 선회 이론을 경로계획 필터에 적용한 식이다.** Va는 m/s, g는 m/s², R은 m 단위이며 phi_max=18°이다. 16 m/s에서 최소 반경은 약 80.3 m이므로 자동 후보는 100/95/90/85/81 m, 대응 Lane 간격은 200/190/180/170/162 m이다. 요청 규칙의 하한 80 m와 실제 자동 후보 최소값 81 m를 구별한다. 20 m/s에서는 같은 Bank 한계에 더 큰 반경이 필요하므로 선회 전에 감속한다.

진입·복귀 연결은 curvature_connector의 LSL/RSR/LSR/RSL 형상을 사용하며, CCC 형상까지 포함한 모든 Dubins 후보를 평가하는 구현은 아니다. 외부 후보 평가는 5개 반경 × 3개 진입 조건 × 3개 복귀 조건의 45개 조합이다. 내부에서는 경로 방향, Lane 순서 및 출발 방향을 비교한다. Corridor 대안은 지형 경계에서 250 m 안쪽에 두며, 현재 2 km 지형에서는 대략 ±750 m에 해당한다.

**식 18. 후보 임무시간 비용**


$$
J=\sum_i\frac{2\Delta s_i}{v_i+v_{i+1}}+T_{MC,up}+25.90+21.30+T_{MC,return}+10.\tag{18}
$$

식 (18)의 ds는 거리[m], v는 속도[m/s], 각 T와 상수 시간은 s 단위이다. recon_config.cpp의 route_duration_s를 근거로 실행 가능한 후보 중 예상 시간이 가장 짧은 경로를 선택한다. 전·역천이 시간은 현행 시뮬레이션 계획값이다. MC 시간은 상승 1 m/s, 수평 접근 2 m/s, 하강 0.3 m/s의 계획 조건으로 계산한다. 이 비교 결과는 평가한 후보 집합 내 선택이다.

고도계획은 지형 이격 하한과 순항·상승·하강 Profile을 결합한다. 현행 설정의 Scan 하한은 지형 높이+50 m, 이동 구간 하한은 지형 높이+30 m이며 최소 이격과 여유는 각각 20 m, 5 m이다. 순항 World Z 목표는 290 m이므로 Scan AGL 50 m가 전 구간의 일정 AGL을 의미하지 않는다. MC 이륙 후의 상승과 복귀 중 하강은 FW 구간에서 수행한다.

**식 19. 전후방 terrain altitude envelope**


$$
z_i\leftarrow\max(z_i,z_{i+1}-k_{up}\Delta s_i)\quad(역방향),\qquad
z_{i+1}\leftarrow\max(z_{i+1},z_i-k_{down}\Delta s_i)\quad(정방향).\tag{19}
$$

식 (19)의 z는 World 고도[m], ds는 수평거리[m], k는 기울기[m/m]이다. 현재 계획은 상승률 1 m/s와 속도 20 m/s에 대응하는 기울기 0.05를 사용한다. recon.cpp의 altitude_profile은 미래 지형 높이에 맞춰 미리 상승하고 하강 가능 거리도 확보하도록 지형 하한을 전후방으로 전파한다. 지형 하한을 임의 높이로 잘라내지 않는다.

**식 20. 단계형 순항 고도 의도값**


$$
z_d(s)=\min\{z_{cruise},z_{start}+k_{up}s,z_{end}+k_{down}\max(0,S-s-100)\}.\tag{20}
$$

식 (20)의 s와 S는 각각 경로 진행거리와 총 수평거리[m], z는 World 고도[m]이다. recon_config.cpp의 순항 Profile은 MC 운용시간을 줄이도록 FW 상승·하강 구간을 배치한다. 최종 고도는 이 의도값에 지형 하한과 식 (19)의 Envelope를 함께 적용한 결과이다. 마지막 100 m는 높이 안정 구간이며 종단 높이 +0.5 m 조건과 단계 사이의 연결 가능성을 검사한다. 현재 allow_climb_circles=false 설정에서는 연결이 불가능한 후보를 거부하고 별도의 상승 원형선회를 생성하지 않는다.

### 5.5.3 경유점·경로 구간 관리

경로는 5 m 간격의 기하 표본으로 생성하며 중간 지형은 1 m 간격으로 검사한다. 전·역천이 Corridor는 별도로 검사한다. normalize_route는 위치뿐 아니라 고도, Heading 및 Scan 의미가 같은 중복점만 제거한다. 수직으로만 변하는 FW 종단 Segment는 거부하며, scan=false인 연결 구간은 촬영 진행 구간과 구별한다.

![그림 13. RoutePoint·Lane·Segment Cursor와 경로 갱신](figures/fig_13_route_cursor.svg)

그림 13: Cursor는 현재 Segment의 통과 조건과 진행 방향을 바탕으로 순차 증가한다. 기체가 다른 평행 Lane에 가까워졌다는 이유만으로 해당 Lane을 임의 선택하지 않는다.

Coverage 라이브러리는 Polygon 내부의 지형 Cell과 Camera FOV, 차폐 Ray 교차를 평가하여 촬영된 Cell의 합집합을 계산한다. 중복 Cell은 한 번만 계수한다. 이는 기하학적 표본 계산이며 실제 획득 영상의 평가가 아니다. 최종 설정은 evaluate_geometric_coverage=false, minimum_geometric_coverage=0이므로 완전 촬영을 후보 선택 조건으로 요구하지 않는다.

### 5.5.4 경로 갱신 및 도달 판단

APPLY 후에는 임무 ID와 설정이 고정된다. 자동 RTH 또는 수동 개입 후 RTH는 현재 위치와 Course에서 연결 경로를 생성하고 지형·반경 조건을 검사한다. Scan 말단에서는 후속 복귀 경로까지 Lookahead 목표를 이어 계산하여 불필요한 끝점 선회를 줄인다. Backend에 Continue Scan 기능이 남아 있더라도 최종 GUI의 수동 개입 후 자동 운용은 RTH를 사용한다.

## 5.6 Guidance Command Generation

### 5.6.1 유도 알고리즘 전체 구조 및 입출력

CSC-06은 coverage.cpp의 route_guidance와 supervisor_recon.cpp, supervisor_flight.cpp에서 구현된다. 경로, 현재 NED/World 위치, 속도, Cursor, 지형, 실제 모드 및 시뮬레이션 시간을 입력받는다. 출력은 MC의 N/E/D/Yaw 또는 FW의 Va/h/L1/Eta 목표이며 구동기 출력은 생성하지 않는다. 위치·속도가 유한하지 않거나 지상속도가 0.1 m/s 미만이면 FW 유도 계산을 거부한다.

### 5.6.2 경로 및 기체 상태의 좌표계 정의

**식 21. World 와 local NED 및 고도 관계**


$$
X=o_X+E,\quad Y=o_Y+N,\quad Z=o_Z-D,\qquad h=-D=Z-o_Z,\qquad AGL=Z-H(X,Y).\tag{21}
$$

식 (21)의 위치와 고도 단위는 m이다. o는 EngineOff 상태에서 관측한 NED 원점의 World 위치이고 H는 Heightmap의 World 높이이다. terrain.cpp의 GeographicFrame과 chart_48에 근거하여 Gazebo, ROS2 및 제어기 좌표를 일치시킨다. World Z=290 m를 제어기 고도 h=290 m로 그대로 전달하지 않고 원점 높이를 빼서 변환한다.

**식 22. Heading 변환과 지상 course**


$$
\psi_{world}=\frac\pi2-\psi_{NED},\qquad
\chi_{NED}=\operatorname{atan2}(V_E,V_N),\qquad
(v_X,v_Y)=(V_E,V_N).\tag{22}
$$

식 (22)의 각은 rad, 속도는 m/s이다. World Heading은 +X 기준 반시계 방향이며 NED Course는 North 기준 시계 방향이다. coverage.hpp, coverage.cpp 및 supervisor_recon.cpp의 변환과 대응한다. Course는 지상 속도 벡터의 방향이며 기체 자세의 Yaw와 구분한다.

WGS84 변환은 spherical_coordinates의 기준 위도·경도·고도로부터 ECEF 차를 계산하고 ENU로 회전한다. 지구 타원체 장반경은 6,378,137 m이며 이심률 제곱은 약 0.006694이다. 원점은 Odometry와 GNSS의 관계를 이용하여 관측하며 사용자 영역 좌표의 높이를 그대로 비행 목표로 사용하지 않는다.

### 5.6.3 멀티콥터 유도명령 생성 — NED 위치 및 Yaw

이륙 시 MCMode 진입 위치의 N/E를 포착하고 D 목표를 이륙 높이만큼 감소시킨다. 초기 절대 Yaw는 계획의 출발 Heading으로 정렬한다. MC 수동 비행 후 RTH는 이전 임무 목표를 재사용하지 않고 현재 위치와 Yaw를 Hold 목표로 포착한 뒤 Home에 접근한다. 현행 MC 복귀 절차에는 자동 MC→FW 재천이를 포함하지 않는다.

**식 23. MC Home 접근의 목표 이동과 동시 하강**


$$
\Delta\mathbf p_{XY}=\frac{\mathbf p_{home,XY}-\mathbf p_{sp,XY}}{\|\mathbf p_{home,XY}-\mathbf p_{sp,XY}\|}\min(2\Delta t,\|\mathbf p_{home,XY}-\mathbf p_{sp,XY}\|),\quad
\Delta Z=\operatorname{clip}(Z_{floor}-Z_{sp},-0.3\Delta t,1\Delta t).\tag{23}
$$

식 (23)은 World 좌표[m]와 갱신 간격 dt[s]를 사용한다. 수평 목표 이동은 2 m/s, 하강은 0.3 m/s, 상승은 1 m/s로 제한한다. supervisor_flight.cpp와 recon.cpp의 mc_home_corridor_floor에 대응하며 수평 접근과 하강을 함께 수행한다. 수평 잔여거리가 0이면 이동량도 0이다. 실제 고도가 하한−0.3 m 이상이고 수평 목표 추종오차가 2 m 미만일 때만 수평 목표를 전진시킨다. 고도 추종오차가 0.5 m 이상이면 하강 목표 갱신을 동결한다. 현재 고도를 하한값으로 재설정하지 않아 불필요한 재상승을 방지한다.

지형 하한은 현재 위치에서 Home까지의 Corridor를 1 m 간격과 측방 ±5 m 범위에서 조회하여 지형 높이 +25 m로 산출한다. Home 수평오차 0.3 m 조건과 안정 Hold를 확인한 뒤 수평 목표를 고정하고 D 목표를 증가시켜 착륙한다. dt 상한은 0.2 s이며 접촉 이후에는 추가 하강 목표를 계속 누적하지 않는다.

![그림 14. MC Home 접근 및 복귀 유도](figures/fig_14_mc_home_approach.svg)

그림 14: 식 (23)에 따라 현재 상태에서 수평 목표를 제한된 거리만큼 전진시키고 고도 목표를 함께 갱신한다. 지형 하한과 추종오차 Gate를 적용하며 Home 안정화 후 착륙 및 사용자 접촉 확인으로 이어진다.

### 5.6.4 고정익 유도명령 생성 — Va, h, L1, Eta

현재 기체 위치 p를 경로 구간 a–b에 투영한 후, 해당 투영점을 기준으로 경로를 따라 설정된 Lookahead 거리 90 m만큼 전방에 위치한 목표점 q를 계산한다. 경로가 꺾이는 경우 남은 Lookahead 거리를 다음 구간에 이어 적용한다. 마지막 끝점 이후에는 마지막 접선 방향으로 목표점을 연장하여 L1 거리가 0으로 수축하거나 뒤쪽 목표점을 추종하는 것을 방지한다. 경로 완료 여부는 이 가상 연장점이 아니라 실제 경로 끝점을 기준으로 판단한다.

**식 24. Segment 투영과 실제 L1·Eta**


$$
u=\operatorname{clip}\left(\frac{(\mathbf p-\mathbf a)\cdot(\mathbf b-\mathbf a)}{\|\mathbf b-\mathbf a\|^2},0,1\right),\quad
\mathbf p_\perp=\mathbf a+u(\mathbf b-\mathbf a),\quad
L_1=\max(\|\mathbf q-\mathbf p\|,1),\quad
\eta=\operatorname{wrap}_{[-\pi,\pi]}\{\operatorname{atan2}(q_X-p_X,q_Y-p_Y)-\operatorname{atan2}(v_X,v_Y)\}.\tag{24}
$$

식 (24)의 p, a, b, q는 World XY 좌표[m], u는 무차원 투영계수, Eta는 rad, L1은 m이다. q는 투영점에서 경로를 따라 90 m 앞에 있는 점이며 기체를 중심으로 한 반경 90 m의 점이 아니다. route_guidance(D-VTOL-GUID-002)에 따라 Lookahead 설정값 90 m는 고정되지만 실제 L1 거리는 매 갱신 시 변한다. 모델의 L1 하한 20 m는 ROS2 계산 하한 1 m와 구별되는 후단 제한이다.

**식 25. FW 목표 고도 preview 와 slew**


$$
s_{preview}=s+\max(V_{a,turn},V_{a,straight})T_{resp},\quad
h_{desired}=\max(z_{profile}(s_{preview}),H(X,Y)+20+5)-o_Z,\quad
h_{sp}^k=h_{sp}^{k-1}+\operatorname{clip}(h_{desired}-h_{sp}^{k-1},-\dot h_{max}\Delta t,\dot h_{max}\Delta t).\tag{25}
$$

식 (25)의 s는 m, Tresp는 기본 2 s, 속도는 m/s, h와 Z는 m, 고도 변화율은 기본 1 m/s이다. supervisor_recon.cpp의 profile_target 호출은 전방 고도 Profile과 현재 지형 하한을 함께 반영한다. Preview 거리는 측정 Vg가 아니라 설정된 직선·선회 속도의 최댓값에 2 s를 곱한 값으로, 현재 40 m이다. 계획의 terrain_lookahead 관련 200 m 설정을 곧바로 200 m 구간 최대고도 명령으로 해석하지 않는다.

**식 26. 선회 감속을 위한 속도 envelope**


$$
v_i\le\sqrt{v_{i+1}^2+2a\Delta s_i}\quad(후방감속검사),\qquad
v_{i+1}\le\sqrt{v_i^2+2a\Delta s_i}\quad(전방가속검사),\qquad
v_{cmd}^k=v_{cmd}^{k-1}+\operatorname{clip}(v_d-v_{cmd}^{k-1},-a\Delta t,a\Delta t).\tag{26}
$$

식 (26)은 속도 v[m/s], 가속도 a=0.5 m/s², 거리 ds[m], 시간 dt[s]를 사용한다. 직선 20 m/s, 선회 16 m/s의 기본 Profile 앞에 Lookahead 90 m와 Preview 40 m를 합한 감속 구간을 적용하고 전후방 Envelope를 계산한다. 20→16 m/s 등감속 거리 144 m는 해당 계획 조건의 계산값이다. 구현 근거는 recon.cpp의 route_speed_profile과 supervisor_recon.cpp(D-VTOL-GUID-004)이다.

![그림 15. FW L1·Eta의 기하와 고도·속도 Profile](figures/fig_15_l1_guidance.svg)

그림 15: Lookahead는 경로를 따라 전방 목표점을 찾는 설정거리이며 실제 L1은 기체와 해당 목표점 사이의 수평거리이다. Eta는 목표 방위와 실제 지상 Course의 차이다. 하단 속도·고도 Profile은 실측 결과가 아닌 형상 설명이다.


### 5.6.5 경로 오차 계산 및 경로 추종 조건

**식 27. 횡오차와 순차 segment 완료 조건**


$$
e_\perp=\frac{|(p_X-a_X)(b_Y-a_Y)-(p_Y-a_Y)(b_X-a_X)|}{\|\mathbf b-\mathbf a\|},\quad
e_\perp\le L_{ahead}/2,\quad (\mathbf p-\mathbf b)\cdot(\mathbf b-\mathbf a)\ge0,\quad\mathbf v\cdot(\mathbf b-\mathbf a)>0.\tag{27}
$$

식 (27)의 거리는 m, 속도는 m/s이다. coverage.cpp는 횡오차, 종단 평면 통과 및 진행 방향을 함께 검사한다. 기본 허용 횡오차는 45 m이며 마지막 Segment에는 끝점까지의 거리가 Lookahead 90 m 미만이라는 조건도 적용한다. 매번 전역 최근접 점을 선택하지 않으므로 인접 Lane으로 진행 대상이 바뀌는 것을 억제한다. 이 허용오차는 경로 통과 판정값이다.

잔여거리 remaining은 현재 Segment의 잔여 길이 (1−u)와 후속 Segment 길이의 합이다. Scan 진행률과 전체 임무 진행률은 서로 다른 지표이다. GUI 진행률 표시와 별도로 COMPLETE 및 실제 모드를 표시하여 최종 정지 완료를 확인한다.

### 5.6.6 유도명령 제한조건과 예외처리

비유한 상태, 유효한 수평 Segment 부재, 수직 방향만 있는 FW 종단 구간 및 지형 조회 실패는 구현된 예외 조건이다. 실행 중 실제 AGL이 20 m 미만이면 실패 조건으로 처리한다. FW Hold 분기는 가능한 경우 Eta=0과 현재 고도 목표를 유지한다. 명령 나이와 시뮬레이션 Epoch 검사는 이전 목표의 재사용을 제한한다.

## 5.7 Mission Sequencing & Automatic Mode Scheduling

### 5.7.1 자율비행 임무 단계 정의

**표 20. 실제 자동 E2E 단계와 전이 관측**


| 단계 | 목표/모드 | 다음 단계 판정 |
|---|---|---|
| READY | EngineOff, 준비상태 | 적용된 임무와 명시적 START |
| AUTHORITY_PREPARE/ACQUIRE | 현재 Hold 목표·Mission 제어원 | prepare/서비스결과와유효stream |
| ENGINE_START | op 1 | 실제 Idle 관측 |
| FLIGHT_START | op 3 | 실제 MCMode 관측 |
| MC_TAKEOFF/MC_STABILIZE | N/Ehold,D감소,yaw정렬 | 위치·속도·자세 안정 Hold |
| STAGE2_COMPLETE/FORWARD_TRANSITION_PREPARE | MC 고도 유지·출발 Heading | 전방 준비 조건 |
| FORWARD_TRANSITION | op 5 | 실제 FWTransition → FWMode |
| FW_STABILIZE | Va/h안정 | 안정 조건 |
| FW_ENTRY/SURVEY | 경로 유도 | scanflag/segment 진행 |
| FW_RETURN | 현재 상태 기반 또는 정규 복귀 경로 | 실제 경로 완료 |
| BACK_TRANSITION_PREPARE/TRANSITION | Va 20 m/s, op 6 | Guard 및 실제 MCMode |
| MC_STABILIZE_AFTER_BACK | 현재 위치 감속 Hold | 수평/수직/자세안정 |
| MC_HOME_APPROACH | 대각선 접근 | Home 오차·안정 |
| MC_LANDING | Home XY 유지·하강 | 접촉 후보 조건 |
| TOUCHDOWN_CONFIRM | hold | 사용자 확인 Service |
| FLIGHT_STOP/ENGINE_STOP | op 4 / op 2 | Idle→EngineOff |
| COMPLETE | Mode 0 | 완료 보고 |
| MANUAL_PAUSED | 진행 동결 | 사용자의 자동 RTH 요청 및 검증 |

![그림 16. Mission FSM과 실제 Flight Mode 관계](figures/fig_16_mission_flight_modes.svg)

그림 16: 상위 임무 단계는 필요한 목표와 모드를 요청한다. 하위 Flight Mode의 실제 관측 결과가 다음 임무 단계의 진행 조건으로 사용되므로 요청 전송만으로 천이 완료를 선언하지 않는다.

### 5.7.2 임무 단계별 비행모드 선정

이륙·최종 접근·착륙에는 MC를, 진입·스캔·장거리 복귀에는 FW를 사용한다. 현행 설정에서는 MC로 이륙 AGL 80 m에 도달한 뒤 FW로 순항 World Z 290 m까지 상승한다. 복귀에서는 FW로 Home 상대 약 55 m까지 하강한 후 역천이하여 MC 운용시간을 줄인다. 실제 연결 고도는 지형 Corridor 조건과 함께 결정한다.

### 5.7.3 MC/FW 자동 전환 요청 생성 조건

전방 요청 전에 MC 안정 상태, Heading 정렬 및 준비 Hold를 확인한다. 계획 공간은 전방 천이 450 m와 Runout 200 m로 구성되지만 실제 천이 완료는 모드 피드백으로 판단한다. 복귀 경로 완료 후에는 Va≥18 m/s 등 모델 Guard에 맞는 역천이 준비 상태를 확인한다. 역천이 계획 공간은 200 m, 감속 50 m 및 여유 50 m의 합이다. 기존 시험의 전방 25.90 s/345.64 m와 역방향 21.30 s/137.75 m는 현행 시뮬레이션 계획 보정값으로 사용한다.

### 5.7.4 비행모드 전환 결과에 따른 임무 진행

상위 요청 Timeout 4 s와 천이 Timeout 30 s는 별도로 관리한다. raw27의 실제 모드와 전·역천이 Phase를 관측한다. Source Service의 ACK=true는 제어권 요청 응답이며 모드 전환 완료와 같지 않다. 높이, 속도 및 Roll/Pitch/Yaw 등의 안정 조건이 정해진 시간 동안 지속되는지 판단한다. 표본 시간이 진행하지 않으면 정상 비행으로 간주하여 상태를 계속 적분하지 않는다.

### 5.7.5 전환 실패 및 임무 중단 처리

RTH는 유효한 복귀 경로로 임무를 전환하는 명령이며 즉시 엔진을 정지시키지 않는다. 수동 전환은 MANUAL_PAUSED 상태와 진행률 동결로 처리한다. MC에서의 자동 복귀는 MC Home 접근으로 수행하며 자동 전방 재천이를 포함하지 않는다. 착륙 종료는 사용자의 지면 접촉 확인 후 Flight Stop과 Engine Stop을 순차 수행한다.

## 5.8 Flight Authority & Command Processing

### 5.8.1 자동·수동 비행 운용개념

CSC-08은 ROS2 Wrapper와 모델의 ControlAuthorityManager, ManualController 및 MissionComputerCommandInterface를 포함한다. ROS2는 준비 절차와 서비스를 통해 제어권을 요청하고 모델이 실제 명령원을 선택한다. GUI에서 수동 비행 후 자동으로 복귀하면 잔여 Lane을 다시 스캔하지 않고 RTH를 수행한다. 관련 요구사항은 R-VTOL-SFR-015~017이며, 담당자는 제어권 전환과 수동 후 자동 RTH의 정상 수행을 확인하였다.

### 5.8.2 Mission Computer 제어권 관리

ControlAuthorityManager의 지속 상태 current_source는 uint8(0), 즉 수동 제어원으로 초기화된다. 새로운 요청이 있고 천이 잠금이 해제되면 수동 요청은 0으로, mission_ready를 만족한 자동 요청은 1로 반영한다. raw27에는 active_source가 없으므로 서비스 응답과 모델의 선택 로직으로 제어권 처리 관계를 설명한다. 서비스 응답을 지속적인 source Telemetry 필드로 해석하지 않는다.

### 5.8.3 Joystick 제어권 및 Override 관리

ManualController는 Joystick 축의 Deadband/Expo, Yaw Hysteresis, MC 속도·Hold 및 FW 목표 생성을 담당한다. MC Deadband 저장값은 XY 0.1, Z 0.12이고 Expo는 0.5/0.4이다. 수동 복귀에서는 현재 위치와 Yaw를 포착하여 이전 목표로의 급격한 회귀를 방지한다. 모드 3·5의 천이 중이거나 모드 값이 비유한·비정수·0~5 범위 밖이면 제어권 변경을 거부한다.

![그림 17. 자동·수동 제어권 전환](figures/fig_17_control_authority.svg)

그림 17: Joystick과 Mission Computer의 목표는 ControlAuthorityManager의 선택에 따라 제어기로 전달된다. 수동 개입 후 자동 복귀는 RTH 절차로 연결되며 raw27에 없는 active_source 필드를 추가하지 않는다.

### 5.8.4 비행명령 종류와 명령 해석

command10은 double 10개로 구성된다. 수신 길이와 현재 메시지 길이가 모두 10인지 확인하고, 각 값의 유한성 및 ID·op의 정수성과 범위를 검사한다. ID 범위는 0..2³²−1, op 범위는 0..7이다. 유효하지 않은 프레임은 last_cmd를 갱신하지 않는다.

**표 21. ModeRequest 명령과 허용 source mode**


| op | 명칭 | 모델이 허용하는 현재 모드 | 완료 관측 |
|---:|---|---|---|
| 0 | NONE | 지속 목표 | 이벤트 없음 |
| 1 | ENGINE_START | 0 | Idle (1) |
| 2 | ENGINE_STOP | 1 | EngineOff (0) |
| 3 | FLIGHT_START | 1 | MCMode (2) |
| 4 | FLIGHT_STOP | 2 | Idle (1), Guard 필요 |
| 5 | REQUEST_FW | 2 | FWTransition (3) 이후 FWMode (4) |
| 6 | REQUEST_MC | 4 | MCTransition (5) 이후 MCMode (2) |
| 7 | CANCEL_PENDING | Mission recent/source 조건 | Pending 해제, 엔진 정지 아님 |

ModeRequestManager는 last_id보다 큰 양의 새 ID를 처리한다. 진행 중인 Pending 요청과 다른 새 요청의 충돌, 제어권·통신 상실 및 Pending 5 s 초과를 처리한다. ID는 Simulink 세션의 Persistent 상태와 연결되므로 GUI만 재시작해도 기체 세션의 ID가 초기화되는 것으로 가정하지 않는다.

### 5.8.5 MC/FW 목표값 선택 및 전달

MissionSetpointAdapter는 MATLAB의 1-based 인덱스를 기준으로 last_cmd의 3~5번을 pos_sp_ned, 6번을 yaw, 7번을 Va, 8번을 h, 9번을 L1, 10번을 eta로 변환한다. MC vel_cmd는 3축 영벡터이다. 함수의 flight_mode 및 active_source 입력은 예약 입력이며, 목표값의 실제 사용 여부는 후속 제어원 선택과 ControllerFlags 계층에서 결정한다.

### 5.8.6 명령 상태 응답 및 오류 처리

MissionCommandRecent는 50 Tick Watchdog으로 명령의 최근성을 관리한다. Mission 제어권이나 Recent 상태가 상실되면 Pending을 취소한다. Prepared Command 검증, Relay의 동일 프레임 Echo 및 Backend 응답은 각각 별도의 확인 절차이다. 현재 raw27에는 Request Accepted/Completed ID 필드가 없으므로 diagnostic16 프로파일의 필드를 혼합하지 않는다. 연속 목표와 Event 요청을 분리하여 중복 시동·모드 요청을 억제한다.

## 5.9 ROS2 Communication & Telemetry

### 5.9.1 ROS2 통신 아키텍처

CSC-09는 MissionNode의 Publisher/Subscriber/Service, Python Relay/Gateway, 모델의 ROS2 Wrapper와 Bus 변환 및 실행 Manager를 포함한다. ROS_DOMAIN_ID=25와 FastRTPS 설정을 사용한다. 제어기와 ROS2 노드는 사용자 운용 절차상 별도로 시작하며, 각 통신·제어 흐름의 시간 기준을 구분한다.

### 5.9.2 ROS2 노드 및 패키지 구성


**표 22. 현재 배포 실행 구성**


| 패키지 | 노드/실행파일 | 역할 | 주기 |
|---|---|---|---|
| vtol_mission | mission_supervisor_node | MissionNode/Supervisor; planner·guidance·FSM | Live 10 Hz, 일반 Tick 20 Hz |
| vtol_mission | mission_plan | Preview 계산 실행파일, 상주 노드로 가정하지 않음 | 호출 시 |
| vtol_mission_interface | mission_command_interface_node | command10 Relay | 입력 callback |
| vtol_mission_interface | telemetry_gateway | raw27 변환 | callback/health1Hz |
| test_gcs | gcs_2d_map_node 실행파일 | 운용 화면 및 임무 입력 | GUI Timer; 실제 노드명은 소스 참조 |
| vtol_airspeed_bridge | vtol_airspeed_bridge_node | Gazebo airspeed→압력/온도 | 50 Hz 설정 |
| vtol_airspeed_bridge | vtol_motor_cmd_bridge_node | 모터 명령 전달·Joint 정규화 | callback |
| ros_gz_bridge | parameter_bridge 다중 인스턴스 | 센서/구동기/카메라 bridge | 원 메시지 주기 |
| joy | game_controller_node 실행파일 | 조이스틱 입력 | 장치/패키지 설정 |
| tiltrotor_telemetry_receiver | telemetry_udp_bridge_node | GMS JSON 송신 | 20 Hz 설정 |
| vtol_gimbal_control | gimbal_tracking_controller 등 실행파일 | CSCI-02, topic 준비 후 시작 | 내부 설계 범위 밖 |



![그림 18. ROS2 노드·Topic·Service 구성](figures/fig_18_ros2_graph.svg)

그림 18: Runtime 노드명과 명령·상태 흐름을 표시하였다. MissionNode는 경로계획과 Supervisor를 포함하며 명령 Relay 및 Telemetry Gateway와 역할을 나눈다. Source Service는 Topic과 별도의 요청·응답 경로이다.

### 5.9.3 Topic/Service 인터페이스


**표 23. Topic 데이터 계약**


| Topic | 형 | 방향 | 타이밍/QoS | ID |
|---|---|---|---|---|
| /tiltrotor/mission/command_input | std_msgs/msg/Float64MultiArray | MissionNode→Relay | 10 Hz live; reliable volatile depth 1 | II-0001 |
| /tiltrotor/mission/command | std_msgs/msg/Float64MultiArray | Relay→model 및 echo 관측 | callback; reliable volatile depth 1 | II-0001 |
| /tiltrotor/telemetry_to_missionComputer | std_msgs/msg/Float64MultiArray | model→MissionNode/Gateway | raw27; 수신 callback | II-0002 |
| /tiltrotor/mission/configure | std_msgs/msg/String | GCS→MissionNode | event; reliable depth 1 | II-0004 |
| /tiltrotor/mission/plan | std_msgs/msg/String | MissionNode→GCS | event; reliable transient_local depth 1 | II-0004 |
| /tiltrotor/mission/supervisor_status | std_msgs/msg/String | MissionNode→GCS | 일반 tick 기본 20 Hz | II-0004 |
| /tiltrotor/mission/transition_performance | std_msgs/msg/String | MissionNode→관측 | 천이 성능 기록 | II-0004 |
| /tiltrotor/odom | nav_msgs/msg/Odometry | bridge→MissionNode/model | SensorDataQoS 소비 | IE-0001 |
| /tiltrotor/joint_states | sensor_msgs/msg/JointState | 정규화 bridge→model/GCS | SensorDataQoS 소비 | IE-0001 |
| /tiltrotor/state/{navigation,velocity,attitude,actuator,battery,mode} | std_msgs/msg/Float64MultiArray | Gateway→GCS | 위 6개 실제 topic, depth 10 | II-0002 |
| /tiltrotor/v7/vehicle_state | std_msgs/msg/Float64MultiArray | Gateway→소비자 | raw27 보존 depth 10 | II-0002 |
| /tiltrotor/v7/gateway_health | std_msgs/msg/String | Gateway→진단 | 1 Hz, stale2 s | II-0002 |
| /tiltrotor/v7/mode_labels | std_msgs/msg/String | Gateway→진단 | callback | II-0002 |
| /tiltrotor/state/vehicle_status | std_msgs/msg/String | Gateway→표시 | callback | II-0002 |
| /tiltrotor/telemetry_to_gms | std_msgs/msg/Float64MultiArray | model→UDP bridge | GMS용 배열, raw27과 별도 | IE-0003 |
| /simulink/motor_speed_raw | std_msgs/msg/Float64MultiArray | model→motor bridge | 실제 타입은 bridge 정의와 대조 | IE-0002 |




**표 24. Service 계약**


| Service | 형 | 서버 | 처리 |
|---|---|---|---|
| /tiltrotor/control/request_source | std_srvs/srv/SetBool | MissionNode wrapper | false수동/trueMission, 전환 잠금 |
| /tiltrotor/control/select_source | std_srvs/srv/SetBool | Simulink backend | mission_ready 및 mode 검사 |
| /tiltrotor/mission/prepare | std_srvs/srv/Trigger | MissionNode | 현재 목표 준비 |
| /tiltrotor/mission/acquire_authority | std_srvs/srv/Trigger | MissionNode | 실제 source 획득 절차 |
| /tiltrotor/mission/start | std_srvs/srv/Trigger | MissionNode | 승인된 sequence 시작 |
| /tiltrotor/mission/land | std_srvs/srv/Trigger | MissionNode | 허용 phase 에서 착륙 요청 |
| /tiltrotor/mission/confirm_touchdown | std_srvs/srv/Trigger | MissionNode | 사용자 접촉 확인 |
| /tiltrotor/mission/return_to_base | std_srvs/srv/Trigger | MissionNode | 현재 상태에서 자동 RTH |
| /tiltrotor/mission/continue_scan | std_srvs/srv/Trigger | MissionNode | backend 잔여 Scan 재개; 최종 기본 GUI 숨김 |



Service는 주기적인 송수신 스트림이 아니라 이벤트 기반 요청·응답이다. String에 담긴 JSON의 Schema는 C++와 Python의 해석 계약이며 사용자 정의 .msg가 강제하는 구조가 아니다. 이름을 Parameter로 바꿀 수 있는 Topic은 현재 기본값과 Launch Override를 함께 관리한다.

### 5.9.4 ROS2–Simulink Wrapper 및 데이터 변환

수신한 Float64MultiArray는 유효 길이를 검사한 뒤 모델의 고정 Bus로 변환한다. Telemetry Builder 내부의 data128 버퍼와 실제 raw27 전송 길이 27을 구분한다. raw27의 틸트 입력은 일부 신호명에 deg가 포함되어 있으나 실제 Joint 위치 단위는 rad이며 Gateway에서 deg로 변환한다. Source 값은 raw27에 포함되지 않는다.

### 5.9.5 Telemetry 송신 및 비행상태 전달

Gateway는 raw27을 GUI용 Navigation, Velocity, Attitude, Actuator, Battery 및 Mode 배열로 변환한다. 제공되지 않는 Body Rate 등의 값은 NaN으로 표시한다. raw27 복제 Topic, Mode Label JSON 및 1 Hz Health 진단을 제공한다. GMS 전송은 별도의 UDP Bridge가 담당하며 CSCI-03 경계와 연결된다.

![그림 19. Telemetry 데이터 흐름](figures/fig_19_telemetry_flow.svg)

그림 19: Mission Computer용 raw27과 GMS용 유효 길이 12의 배열은 각각의 Builder에서 생성된다. Gateway의 GUI 상태 변환과 GMS UDP 직렬화를 서로 다른 데이터 흐름으로 표시하였다.

### 5.9.6 통신 유효성 및 예외처리

MissionCommandClient는 Reliable/Volatile/KeepLast(1) QoS를 사용한다. Plan은 Reliable/Transient Local/Depth 1로 제공하여 재접속한 GUI가 현재 계획을 받을 수 있도록 한다. Odometry와 Joint 상태는 SensorDataQoS로 소비한다. Topic마다 실제 설정에 따라 통신 특성을 구분한다.

## 5.10 인터페이스 대상과 상호연동 내역

### 5.10.1 외부 인터페이스 설계

#### 5.10.1.1 데이터요소 목록

IE-0001은 Gazebo 센서·상태, IE-0002는 구동기, IE-0003은 외부 GMS 상태, IE-0004는 Payload 상태 연계를 식별한다. 필드와 Topic 정의는 부록 B 및 노드 표에 연결한다. 외부 검출 정보 dx/dy/is_detected는 Payload 계약이며 비행유도 command10의 필드가 아니다.

#### 5.10.1.2 통신방법 특성

IEC-0001은 ROS2/Gazebo Bridge, IEC-0002는 UDP 단방향 상태 전송이다. 센서 데이터는 생성, Bridge 변환, 소비자 Callback의 단계를 거친다. 본 문서는 현행 시뮬레이션 환경의 연동을 기술한다.

#### 5.10.1.3 프로토콜 특성

IEP-0001은 SDF/Gazebo 메시지와 ROS2 메시지의 명시적 매핑, IEP-0002는 Telemetry UDP 직렬화이다. 목적지는 192.168.0.13:14550으로 설정되어 있으며 Compact JSON을 UTF-8로 인코딩하여 전송한다. 이 데이터는 DDS 배열이나 MAVLink 바이너리가 아니다.

#### 5.10.1.4 물리적 호환성 등 기타 특성

SITL의 Linux 네트워크와 ROS2 노드 호환성은 배포 설정에 따른다. 이 SDD에서는 실제 배포된 메시지의 좌표계·단위와 모델 Joint 순서를 기술하며, 소스에서 정의하지 않은 물리 커넥터·전압·실기 Servo PWM 사양을 추가하지 않는다.

### 5.10.2 내부 인터페이스 설계

#### 5.10.2.1 데이터요소 목록

II-0001은 command10, II-0002는 raw27, II-0003은 Source 요청·응답, II-0004는 Mission Config/Plan/Status, II-0005는 MCCommandBus, II-0006은 FWCommandBus, II-0007은 모드·천이 정책, II-0008은 구동기 명령을 식별한다. 상세 Index는 부록 B의 계약을 사용한다.

#### 5.10.2.2 통신방법 특성

IIC-0001은 ROS2 Topic, IIC-0002는 ROS2 Service, IIC-0003은 모델 내부 Bus·신호이다. Topic은 비동기 데이터 흐름, Service는 요청·응답, 모델 신호는 제어 실행 순서에 따라 처리된다. 서비스 응답 시간과 실제 천이 시간은 서로 다른 관리 대상이다.

#### 5.10.2.3 프로토콜 특성

IIP-0001은 command10, IIP-0002는 raw27, IIP-0003은 String JSON, IIP-0004는 SetBool/Trigger 표준 Service이다. command10은 길이 10과 유한성·열거값을, raw27은 길이 27과 좌표·SOC·열거값을 검사한다. 명령 취소는 Pending Event 해제이며 목표 초기화나 비행 강제 종료가 아니다.

#### 5.10.2.4 물리적 호환성 등 기타 특성

본 문서의 설계 기준은 최종 배포 프로젝트의 소스와 설정이다. command10, raw27 및 모델 Bus의 필드 순서·단위는 부록 B에 연결한다. 소스와 실행 바이너리의 추가 동등성 검사는 이번 문서 개정에 포함하지 않는다.

### 5.10.3 사용자 인터페이스 설계

사용자는 사각형 지정, 경로 계산, 시작 순서로 임무를 실행한다. GUI는 수동비행, 중단/RTH, 수동 개입 후 자동 RTH 및 착륙 접촉 확인 기능을 제공한다. 기본 운용 화면에서 로그와 고급 설정을 숨기더라도 Backend 진단은 유지한다. Footprint는 실제 짐벌 Joint 상태와 기체 자세를 지형에 투영한 시각 표현이다. GUI 표시와 START 허용 여부는 Backend의 현재 임무 상태에 따른다.


# 6. 요구사항 추적성

## 6.1 CSCI-01 요구사항 식별

### 6.1.1 비행제어 관련 기능 요구사항

본 장의 요구사항은 저장 구현과 사용자 운용 목적에서 **초안 도출**한 것이다. 승인된 요구사항명세서가 발견된 것으로 표현하지 않는다. MC의 위치·속도·자세·각속도 계층과 FW의 속도·고도·횡방향 제어를 각각 추적한다. 구현 확인은 성능 한계까지 검증되었다는 의미가 아니다.

### 6.1.2 VTOL 비행모드 및 천이 요구사항

모드 열거값, 전·역천이 Guard, phase, 완료 신호, 천이 중 source 잠금은 현재 모델과 소스의 근거를 가진다. 전방 abort와 역방향 phase를 같은 구조로 단순화하지 않는다. 특정 시험의 거리·시간은 계획 가정의 근거이고 요구 성능의 보장값으로 도출하지 않는다.

### 6.1.3 자동·수동 비행 운용 요구사항

자동 START의 명시성, 현재 상태 포착, 수동 중 진행 보존, 자동 복귀의 RTH 동작, 접촉 확인 이후 정지를 식별한다. 현재 배포 GUI는 Continue Scan을 기본 사용자 선택으로 제공하지 않는다. 기존 시험 로그는 해당 수행 시점의 관측 결과를 보존한다. 최종 수동 비행 후 자동 RTH의 정상 수행은 프로젝트 담당자의 완료 확인(EV-OWNER-005)으로 관리하며, EV-TEST-003의 마지막 관측 상태를 변경하지 않는다.

### 6.1.4 ROS2 경로계획 및 유도 요구사항

직사각형 범위와 내부 U-turn, 시간 최소 후보, 지형 floor와 고정 순항, 속도 16/20m/s, 순차 segment 유도, 모드 준비공간을 도출한다. 전체 polygon 촬영률 100%나 모든 입력영역의 비행 가능성은 현재 요구 만족으로 주장하지 않는다. coverage 계산 기능의 존재와 기본 비활성 설정을 분리한다.

### 6.1.5 통신 및 외부 인터페이스 요구사항

배열 길이·단위·좌표계·freshness·ID·source 서비스 계약을 추적한다. Domain 분리와 명령 형식 검증을 보안 인증으로 오인하지 않는다. 외부 GMS는 별도 소비자이며 command 권한 주체로 동일시하지 않는다.

## 6.2 요구사항 추적표

### 6.2.1 요구사항–설계식별자 추적표

아래 요구사항 29개는 기존 초안 도출 요구사항이다. 구현 근거와 과거 시험 ID는 유지한다. 최종 E2E 운용은 EV-OWNER-003, 자동·수동 제어권은 EV-OWNER-004, 수동 후 자동 RTH는 EV-OWNER-005의 담당자 확인으로 완료를 수용한다. 이 통합 운용 결과를 각 제한·예외 분기의 독립 단위시험 PASS로 확대하지 않는다.

아래 시험 표기는 이 문서에서 부여한 **근거 자료 식별자**이며 과거 정식 시험계획서의 승인된 시험 ID를 새로 주장하는 것이 아니다. 단위별 독립 시험 결과가 없으면 '미정'으로 표시한다. O 형상 통합 결과와 F 형상 구현 확인을 각 열에서 구별한다.


**표 25. 초안 도출 요구사항–설계–구현–시험 추적**


| 요구사항 ID | 요구사항 | CSC/CSU | 설계 ID | F 구현 근거 | 시험·담당자 확인 근거 ID | 검증 상태 |
|---|---|---|---|---|---|---|
| R-VTOL-SFR-001 | MC 위치 목표와 NED/Yaw를 제어한다 [초안 도출] | CSC-01 / CSU-01-01 | D-VTOL-MC-001 | simulink/main.slx | EV-TEST-001; EV-OWNER-003(담당자 확인) | 구현 확인 / 최종 E2E 통합 운용 완료 수용 |
| R-VTOL-SFR-002 | MC 속도·추력 포화를 처리한다 [초안 도출] | CSC-01 / CSU-01-02 | D-VTOL-MC-002 | simulink/main.slx | 미정 | 구현 확인 / 단위시험 결과 별도 배분 없음 |
| R-VTOL-SFR-003 | Quaternion 자세 오차를 rate 목표로 변환한다 [초안 도출] | CSC-01 / CSU-01-03 | D-VTOL-MC-003 | simulink/main.slx | 미정 | 구현 확인 / 단위시험 결과 별도 배분 없음 |
| R-VTOL-SFR-004 | MC 각속도 모멘트를 제한한다 [초안 도출] | CSC-01 / CSU-01-04 | D-VTOL-MC-004 | simulink/main.slx | 미정 | 구현 확인 / 단위시험 결과 별도 배분 없음 |
| R-VTOL-SFR-005 | FW Va PI로 추력을 생성한다 [초안 도출] | CSC-02 / CSU-02-01 | D-VTOL-FW-001 | simulink/main.slx | EV-TEST-001; EV-OWNER-003(담당자 확인) | 구현 확인 / 최종 E2E 통합 운용 완료 수용 |
| R-VTOL-SFR-006 | FW 고도·상승률로 pitch를 생성한다 [초안 도출] | CSC-02 / CSU-02-02 | D-VTOL-FW-002 | simulink/main.slx | EV-TEST-001; EV-OWNER-003(담당자 확인) | 구현 확인 / 최종 E2E 통합 운용 완료 수용 |
| R-VTOL-SFR-007 | 실제 L1/Eta/Vg 식으로 roll을 생성한다 [초안 도출] | CSC-02 / CSU-02-03 | D-VTOL-FW-003 | simulink/main.slx | EV-TEST-001; EV-OWNER-003(담당자 확인) | 구현 확인 / 최종 E2E 통합 운용 완료 수용 |
| R-VTOL-SFR-008 | 6개 실제 flight mode를 Guard로 전환한다 [초안 도출] | CSC-03 / CSU-03-01 | D-VTOL-TRN-001 | simulink/main.slx | EV-TEST-001; EV-OWNER-003(담당자 확인) | 구현 확인 / 최종 E2E 통합 운용 완료 수용 |
| R-VTOL-SFR-009 | 정천이 phase와 abort 복귀를 처리한다 [초안 도출] | CSC-03 / CSU-03-02 | D-VTOL-TRN-002 | simulink/main.slx | EV-TEST-001; abort 독립 미정; EV-OWNER-003(담당자 확인) | 구현 확인 / 최종 E2E 통합 운용 완료 수용 |
| R-VTOL-SFR-010 | 역천이·모터 혼합·완료를 처리한다 [초안 도출] | CSC-03 / CSU-03-03 | D-VTOL-TRN-003 | simulink/main.slx | EV-TEST-001; EV-OWNER-003(담당자 확인) | 구현 확인 / 최종 E2E 통합 운용 완료 수용 |
| R-VTOL-SFR-011 | 모드별 actuator 출력을 혼합한다 [초안 도출] | CSC-04 / CSU-04-03 | D-VTOL-ACT-003 | simulink/main.slx | EV-TEST-001; EV-OWNER-003(담당자 확인) | 구현 확인 / 최종 E2E 통합 운용 완료 수용 |
| R-VTOL-SFR-012 | 직사각형 내부 U-turn 경로를 생성한다 [초안 도출] | CSC-05 / CSU-05-01 | D-VTOL-PATH-001 | ros2_ws/src/vtol_mission/src/core/coverage.cpp | EV-TEST-001; EV-OWNER-003(담당자 확인) | 구현 확인 / 최종 E2E 통합 운용 완료 수용 |
| R-VTOL-SFR-013 | 가능 후보의 예상 임무시간을 비교한다 [초안 도출] | CSC-05 / CSU-05-02 | D-VTOL-PATH-002 | ros2_ws/src/vtol_mission/src/core/recon_config.cpp | EV-TEST-001; EV-OWNER-003(담당자 확인) | 구현 확인 / 최종 E2E 통합 운용 완료 수용 |
| R-VTOL-SFR-014 | 순차 segment로 L1/Eta를 생성한다 [초안 도출] | CSC-06 / CSU-06-02 | D-VTOL-GUID-002 | ros2_ws/src/vtol_mission/src/core/coverage.cpp | EV-TEST-001; EV-OWNER-003(담당자 확인) | 구현 확인 / 최종 E2E 통합 운용 완료 수용 |
| R-VTOL-SFR-015 | 수동 중 진행을 보존하고 RTH를 준비한다 [초안 도출] | CSC-07 / CSU-07-04 | D-VTOL-MSN-004 | ros2_ws/src/vtol_mission/src/core/supervisor_recon.cpp | EV-TEST-003(부분); EV-OWNER-005(담당자 확인) | 구현 확인 / 수동 후 자동 RTH 완료 수용 |
| R-VTOL-SFR-016 | 천이 중 source 전환을 거부한다 [초안 도출] | CSC-08 / CSU-08-01 | D-VTOL-AUTH-001 | simulink/main.slx | 미정; EV-OWNER-004(담당자 확인) | 구현 확인 / 제어권 운용 검증 완료 수용 |
| R-VTOL-SFR-017 | 명시 START·사용자 접촉 확인으로 운용한다 [초안 도출] | CSC-07 / CSU-07-01 | D-VTOL-MSN-001 | ros2_ws/src/vtol_mission/src/ros/live_sequence.cpp | EV-TEST-001/002; EV-OWNER-003(담당자 확인) | 구현 확인 / 최종 E2E 통합 운용 완료 수용 |
| R-VTOL-SFR-018 | 현재 상태에서 자동 RTH를 수행한다 [초안 도출] | CSC-07 / CSU-07-03 | D-VTOL-MSN-003 | ros2_ws/src/vtol_mission/src/core/supervisor_recon.cpp | EV-TEST-002; EV-OWNER-003(담당자 확인) | 구현 확인 / 최종 E2E 통합 운용 완료 수용 |
| R-VTOL-SFR-019 | 대각선 MC Home 접근 시 지형 floor를 사용한다 [초안 도출] | CSC-06 / CSU-06-03 | D-VTOL-GUID-003 | ros2_ws/src/vtol_mission/src/core/supervisor_recon.cpp | EV-TEST-001; EV-OWNER-003(담당자 확인) | 구현 확인 / 최종 E2E 통합 운용 완료 수용 |
| R-VTOL-SFR-020 | 직선20/선회16 속도와 고도 slew를 적용한다 [초안 도출] | CSC-06 / CSU-06-04 | D-VTOL-GUID-004 | ros2_ws/src/vtol_mission/src/core/supervisor_recon.cpp | EV-TEST-001; EV-OWNER-003(담당자 확인) | 구현 확인 / 최종 E2E 통합 운용 완료 수용 |
| R-VTOL-IEIR-001 | 10double 명령과 27double Telemetry 계약을 유지한다 [초안 도출] | CSC-09 / CSU-09-02 | D-VTOL-COMM-002 | ros2_ws/src/vtol_mission_interface/vtol_mission_interface/command_protocol.py | EV-TEST-001; EV-OWNER-003(담당자 확인) | 구현 확인 / 최종 E2E 통합 운용 완료 수용 |
| R-VTOL-IEIR-002 | SetBool source 요청과 실제 mode 관측을 분리한다 [초안 도출] | CSC-09 / CSU-09-01 | D-VTOL-COMM-001 | ros2_ws/src/vtol_mission/src/ros/mission_node.cpp | EV-TEST-003(부분); EV-OWNER-004(담당자 확인) | 구현 확인 / 제어권 운용 검증 완료 수용 |
| R-VTOL-IDR-001 | World/NED/h/AGL 단위를 일관되게 변환한다 [초안 도출] | CSC-06 / CSU-06-01 | D-VTOL-GUID-001 | ros2_ws/src/vtol_mission/src/core/terrain.cpp | 미정 | 구현 확인 / 단위시험 결과 별도 배분 없음 |
| R-VTOL-IDR-002 | APPLY 후 임무를 고정하고 경로를 보존한다 [초안 도출] | CSC-05 / CSU-05-02 | D-VTOL-PATH-002 | ros2_ws/src/vtol_mission/src/ros/recon_interface.cpp | EV-TEST-001; EV-OWNER-003(담당자 확인) | 구현 확인 / 최종 E2E 통합 운용 완료 수용 |
| R-VTOL-SSR-001 | terrain/profile 정합 실패 시 임무를 거부한다 [초안 도출] | CSC-05 / CSU-05-03 | D-VTOL-PATH-003 | ros2_ws/src/vtol_mission/src/core/terrain_profile.cpp | 미정 | 구현 확인 / 단위시험 결과 별도 배분 없음 |
| R-VTOL-SSR-002 | stale·불량 배열·중복 ID를 검증한다 [초안 도출] | CSC-08 / CSU-08-02 | D-VTOL-AUTH-002 | simulink/main.slx | 미정 | 구현 확인 / 단위시험 결과 별도 배분 없음 |
| R-VTOL-SSR-003 | 암호화·인증 부재를 운용제약으로 관리한다 [초안 도출] | CSC-09 / CSU-09-01 | D-VTOL-COMM-001 | scripts/environment.sh | 미정; 보안기능 구현 확인 아님 | 설계 정의; 현행 범위 수용 |
| R-VTOL-ECRR-001 | 배포 루트에서 의존 프로세스를 구성한다 [초안 도출] | CSC-09 / CSU-09-04 | D-VTOL-COMM-004 | scripts/manager.py | EV-TEST-004(보고) | 구현 확인 / 기존 배포 보고 참조 |
| R-VTOL-SQR-001 | 소스 형상과 검증 근거를 구분하여 추적한다 [초안 도출] | CSC-09 / CSU-09-04 | D-VTOL-COMM-004 | config/controller_hashes.json | 미정; 문서 관리 도출 | 설계 정의; 현행 범위 수용 |


### 6.2.2 설계식별자–시험식별자 추적표

표 26은 시험 자료의 실제 종료 상태를, 부록 C의 표 37은 전체 35개 설계식별자의 요구·시험 연결을 나타낸다.


**표 26. 실제 분석 파일의 종료 상태**


| 자료 식별자 | 원본 분석파일 | 최종 phase | mode | Home 수평오차 m | 관련 설계 | 제한 |
|---|---|---|---|---|---|---|
| EV-TEST-001 | /home/lab/VTOL_V7_E2E/logs/20261108_163421/rectangle_live_analysis.json | COMPLETE | 0 | 0.003657120451960299 | MC/FW/ACT/PATH/GUID/MSN 통합, 개별 성능시험 아님 | 과거 로그 관측; 최종 완료는 담당자 확인 근거로 구분 |
| EV-TEST-002 | /home/lab/VTOL_V7_E2E/logs/20261108_170840/auto_rth_live_analysis.json | COMPLETE | 0 | 0.004214203720821539 | MC/FW/ACT/PATH/GUID/MSN 통합, 개별 성능시험 아님 | 과거 로그 관측; 최종 완료는 담당자 확인 근거로 구분 |
| EV-TEST-003 | /home/lab/VTOL_V7_E2E/logs/20261108_175034/manual_rth_live_analysis.json | MC_HOME_APPROACH | 2 | 0.1559327934881032 | MC/FW/ACT/PATH/GUID/MSN 통합, 개별 성능시험 아님 | 과거 로그 관측; 최종 완료는 담당자 확인 근거로 구분 |


EV-TEST-004는 O/docs/mission_live_execution/FINAL_WORKSPACE_MIGRATION.md의 이전 검토 보고이다. 각 디자인 ID의 정확한 파일 연결은 [EVIDENCE_MATRIX_V3.md](../V3/EVIDENCE_MATRIX_V3.md)를 참조한다.


![그림 20. Gazebo E2E 통합 검증 및 근거 연결](figures/fig_20_e2e_evidence.svg)

그림 20: 기존 로그의 관측 결과(EV-TEST)와 프로젝트 담당자의 최종 완료 확인(EV-OWNER)을 별도로 연결하였다. 이 그림은 검증 구성과 자료의 관계를 나타내며 새로운 시험이나 합성된 Gazebo 시험 화면을 나타내지 않는다.

그림 20(a)는 위의 기존 검증 근거 도식이다. 아래 (b)~(d)는 담당자가 제공한 실제 Gazebo·임무 GUI 실행 화면이며 원본을 수정하지 않았다. 화면의 표시 상태만 설명하며 특정 EV-TEST 로그·촬영 시각과의 대응이나 착륙 완료를 이 이미지로 새롭게 판정하지 않는다.

![그림 20(b). Gazebo와 임무 GUI의 준비 상태](figures/assets/gazebo1.png)

그림 20(b)는 패드 위 기체와 GUI의 READY / Mode 0 표시를 보여준다. 관심영역과 운용 화면의 배치를 확인할 수 있다.

![그림 20(c). MC 이륙과 계산된 경로 표시](figures/assets/gazebo2.png)

그림 20(c)는 기체가 패드 위로 이륙한 장면과 MC_TAKEOFF / Mode 2 표시를 보여준다. 지도에는 직사각형 관심영역, 왕복 Scan Lane 및 연결 경로가 표시되어 있다.

![그림 20(d). 전방 천이 중 실행 화면](figures/assets/gazebo3.png)

그림 20(d)는 패드에서 이동한 기체와 FORWARD_TRANSITION / Mode 3 표시를 보여준다. 화면에 나타난 풋프린트는 시각화 자료이며 별도의 촬영 성능 검증 결과로 취급하지 않는다.

### 6.2.3 검증 상태 및 미완료 검증 항목

본 시스템은 Gazebo 기반 E2E 통합 시뮬레이션을 통해 비행제어 및 자율비행 운용 절차의 정상 수행을 확인하였다. 최종 E2E, 자동·수동 제어권 및 수동 비행 후 자동 RTH는 프로젝트 담당자 확인 결과로 완료를 수용한다. 해당 근거는 EV-OWNER-003, EV-OWNER-004, EV-OWNER-005로 관리한다.

표 26의 과거 로그 종료 상태와 측정값은 그대로 보존한다. 특히 EV-TEST-003의 마지막 기록과 최종 수동 RTH 완료 확인은 서로 다른 근거이다. 담당자 확인을 새 시험 실행, 로그의 미기록 구간 복원 또는 해시 일치의 증거로 사용하지 않는다. 개별 CSU 단위시험의 결과를 통합시험 완료로부터 임의로 도출하지 않는다.

기존 UV-001~020의 확정 처리 결과는 [V2 결정 기록](../V2/V2_DECISION_LOG.md)을 그대로 따른다. 그림 20개 제작을 완료하였으며 남은 작업은 A4 조판 및 사람 검토·승인이다. 이번 개정에서는 새로운 비행시험을 본 개정의 후속 조건으로 추가하지 않는다.

# 7. 참고사항

## 7.1 용어/약어 설명

### 7.1.1 VTOL 및 항공기 비행제어 관련 용어


**표 27. 비행 용어**


| 용어 | 정의 |
|---|---|
| VTOL | 수직이착륙 항공기 |
| MC/FW | 멀티콥터/고정익 모드 |
| Va / Vg | 대기속도 / 지상속도 |
| NED / ENU | North-East-Down / East-North-Up |
| AGL | 기체WorldZ와terrainWorldZ의 차 |
| h | 현재 제어기에서 −NED D |
| L1 | 기체와 전방유도점 사이 거리; lookahead와 구분 |
| Eta | ground course 대비 유도점 방향의 wrap 각도 |
| Transition | 기체 모드 및 출력 정책의 천이 |
| RTH/RTB | Home/Base 복귀 |
| Touchdown | 지면 접촉; 현재 사용자 확인 필요 |



### 7.1.2 ROS2 및 자율비행 관련 용어


**표 28. ROS2·임무 용어**


| 용어 | 정의 |
|---|---|
| Mission Computer | CSCI-01의 자율비행 상위 소프트웨어 |
| GMS | 외부 지상 모니터링, Mission Computer와 다름 |
| QoS | 메시지 전달정책, 실시간 deadline 보장과 다름 |
| APPLY | 경로/설정 적용·고정 |
| START | 명시적 임무 실행 요청 |
| ROI | 사용자 관심영역, 현재 직사각형 |
| Footprint | 카메라 시야의 지형 투영 |
| Coverage | 기하학적 추정 촬영 범위; 실제 영상획득과 다름 |
| ACK | 요청 처리 응답; 실제 source/mode 관측과 구분 |
| SITL | 소프트웨어 기반 통합 시뮬레이션 |
| Snapshot | 고정된 임무와 계산 결과 직렬화 |



### 7.1.3 CSCI/CSC/CSU 및 소프트웨어 설계 관련 용어


**표 29. 설계·형상 용어**


| 용어 | 정의 |
|---|---|
| CSCI | 소프트웨어 형상항목 |
| CSC | 논리적 소프트웨어 구성요소 |
| CSU | 실제 구현에 대응시킨 소프트웨어 단위 |
| SDD | 소프트웨어설계기술서 |
| SFR/IEIR/IDR | 기능/인터페이스/데이터 처리 요구 |
| SSR/ECRR/SQR | 안전·보안/환경·자원/품질 요구 |
| 구현 확인 | 정적 코드/모델에서 동작 근거 확인 |
| 통합 검증 확인 | 특정 형상·조건의 기록 확인; 모든 영역 보증 아님 |



## 7.2 기타 참고자료

### 7.2.1 프로젝트 기술자료

[소스 인벤토리](../SOURCE_INVENTORY.md)와 [읽기 전용 모델 분석](../MODEL_READONLY_ANALYSIS.md)은 파일 형상 및 모델·데이터 사전의 분석 근거이다. [V3 근거 연결표](../V3/EVIDENCE_MATRIX_V3.md)는 구현 근거와 담당자 확인 결과를 구분하여 연결한다.

### 7.2.2 개발도구 및 관련 참고문헌

ref.pdf의 제어 문서 형식은 유지하되 중복 절·표 번호와 군수사업 고유 관리 문구는 프로젝트에 맞게 정리하였다. 제품 온라인 문서, 논문, 정부 표준의 미확인 판·절을 임의로 인용하지 않았다. 최종 편집 시 검토자가 공식 도구 버전 및 필요한 이론 참고문헌을 확정해야 한다.

# 부록 A. CSCI-01 소프트웨어 형상항목 및 모델 파일 목록

다음 표는 주요 설계 기준 파일이다. 전체 조사 파일의 byte·mtime·SHA-256 및 O 대응은 [SOURCE_INVENTORY.md](../SOURCE_INVENTORY.md) 에서 확인한다. F의 main.slx 가 현행 기준이며 O는 보조 검증 자료이다. 명칭이 같은 파일의 동일성을 가정하지 않는다.


**표 30. 주요 현재 배포 형상**


| F 상대경로 | byte | SHA-256 |
|---|---|---|
| simulink/main.slx | 3669380 | 8a4f6ff7b784572f2a928257de9e316d44c0473b3ea3d7082a1f86e538751531 |
| simulink/data/param.sldd | 11565 | 434b724cc6024f551b0f502222ff252312074616b092faefa1da2c035ce0f6bc |
| simulink/VTOL_controller_v7.prj | 177 | 11cbc269a29f55c03fe26f4ef7aab61086ba1e9eb8b1ded30024ef4b169e1980 |
| config/mission.json | 1655 | e2b1e6e9b1334cb65cbd382970b172639b4a114d47969fd7cd7bc1827072087b |
| config/terrain_profiles.json | 856 | 65b4ad53d4e29e144bd5a48bff510c94e2fad30fd4130ba07a507e11ad7efa81 |
| config/controller_hashes.json | 192 | 440104758ea5ce9e7a41f6cae63c7d108bb9c1c5e89eb2d326acabffef39aa25 |
| run.sh | 612 | 9fdf7a3d515561d7afefcd6c80cbfec7b18d4d0800beef4f2ac793cff313bf6f |
| start_controller.m | 176 | 7218293c500aea097e60cc62d4fc4a9767a0464906c68a883cd078720702e606 |
| scripts/manager.py | 10951 | a37e816fc27f7e5f1ed4dd0ef304a58bba4197d8eb73115b5dd372edbaa39b24 |
| scripts/check_runtime.py | 2510 | 54712404f0b623dc0cc90cbbc42aa730369fb954adc5b12ff5246e0f34db25f1 |
| scripts/environment.sh | 1683 | 9abdfc680c090a2fd48b06640d20f2cd6b01173c402495e341b12076f2bca6b8 |
| gazebo/worlds/tiltrotor_alpine.sdf | 9538 | e854bd52415c52fbbb5d656f459879b881a013324d7f63760ad36d09b2173c1c |
| gazebo/models/tiltrotor_freeflight/model.sdf | 36481 | 9a5aa498e9e1c78e52be4aeb8a5ab130f856610f2c001e1ec8c78203d6cd0b35 |
| exports/terrain_alpine/metadata.json | 1364 | 88c37c6b440c762a67b8fc7b97e71322fcd63d238b758cfed1d952b708330874 |



최종 `main.slx`는 O와 바이트가 다르고 param.sldd는 동일하다. chart_158/257/286의 state·transition label은 대조 결과 동일하다. UI 관련 속성을 제외하고 직접 Block 속성과 Line의 Src/Dst를 비교한 결과, system_94(Odometry_State_Conversion)의 원점 진단용 global Goto 두 개(MissionDiagOriginValid, MissionDiagOrigin)가 최종본에서 제거되고 Terminator 가 추가 된 차이가 확인되었다. 저장 형상의 차이는 형상관리 기록이며, 담당자는 기능적 운용 동등성을 확인하였다(EV-OWNER-014). 생성 캐시와 metadata 도 다르다.

최종 C++ core 경로·유도 소스는 조사한 O/src_unattended 대응 파일과 동일한 해시가 다수 확인되었다. 실행 manager, 환경경로, terrain manifest, World 자산 경로, GUI의 terrain asset 참조 및 패키징 파일은 배포 위치에 맞게 달라졌다. 현재 설계는 F 파일을 우선한다. 최종본에 여러 world 이름이 parser 허용 문자열로 남아 있어도 실제 manifest와 자산에 없는 profile 까지 배포되었다고 기재하지 않는다.

# 부록 B. ROS2 명령·Telemetry 및 경로 데이터 정의

## B.1 command10 wire 계약

Python/C++는 0-based, MATLAB은 1-based Index를 사용한다. 표 31의 Index는 0-based이며 각 원소는 Float64 8 byte, 유효 데이터는 총 80 byte이다. DDS Envelope와 MultiArrayLayout 메타데이터의 크기는 별도이다. 경로의 실행 가능성 검사와 Relay의 메시지 형식 검증은 서로 다른 처리이다.


**표 31. command10 필드**


| index | 명칭 | 형·단위 | 규약 |
|---|---|---|---|
| 0 | REQUEST_ID | uint32 범위를 담은 double | 0..4294967295 정수, NONE0/그외양수 |
| 1 | MODE_REQUEST | enum double | 0..7 |
| 2 | POS_N | m NED | North 목표 |
| 3 | POS_E | m NED | East 목표 |
| 4 | POS_D | m NED | Down 목표 |
| 5 | YAW_SP | rad NED | 절대 yaw 목표 |
| 6 | AIRSPEED_SP | m/s | Va 목표 |
| 7 | ALTITUDE_SP | m | −D 목표 |
| 8 | L1_DIST | m | 기체→유도점 수평거리 |
| 9 | L1_ETA | rad | NED Course 대비 각 |



## B.2 raw27 wire 계약

표 32의 27개 원소는 총 216 byte의 유효 데이터를 구성한다. Builder 내부의 임시 data128을 전송 길이로 해석하지 않는다. Source, ACK 및 Request ID는 이 배열에 없으며 실제 비행모드와 전·역천이 Phase는 각각의 정수 열거값으로 전달한다.


**표 32. raw27 필드**


| index | 의미 | 단위/범위 |
|---|---|---|
| 0 | simulation_time | s |
| 1 | N | m NED |
| 2 | E | m NED |
| 3 | D | m NED |
| 4 | latitude | deg |
| 5 | longitude | deg |
| 6 | altitude LLA | m, WGS84 기준 |
| 7 | VN | m/s NED |
| 8 | VE | m/s NED |
| 9 | VD | m/s NED |
| 10 | groundspeed | m/s |
| 11 | course | rad |
| 12 | airspeed | m/s |
| 13 | roll | rad |
| 14 | pitch | rad |
| 15 | yaw | rad |
| 16 | heading | deg |
| 17 | tilt_left | rad: 이름 deg 불일치 |
| 18 | tilt_right | rad: 이름 deg 불일치 |
| 19 | SOC | 0..1 |
| 20 | operational SOC | 0..1 |
| 21 | voltage | V |
| 22 | current | A |
| 23 | low battery | 0/1 |
| 24 | flight_mode | 0..5 |
| 25 | forward_phase | 0..5 |
| 26 | back_phase | 0..4 |



## B.3 GMS 외부 상태 계약

`telemetry_udp_bridge_node.py`는 `/tiltrotor/telemetry_to_gms` 배열에서 최소 12개 필드를 읽고 Compact JSON을 UTF-8 UDP로 전송한다. 입력은 raw27과 별도의 배열이다. JSON에는 simtime, drone_id, lla, relative_altitude, va, heading, battery(soc, voltage) 및 vehicle_status가 포함된다. relative_altitude는 입력 Index 4의 부호를 반전한다. arm_flags와 flight_enable을 읽지만 독립적인 JSON 필드로 전송하지 않는다. 설정된 20 Hz 송신은 마지막 데이터를 재전송하므로 송신 주기를 새로운 측정값의 갱신 주기로 해석하지 않는다.

## B.4 경로 및 설정 계약

표 33은 최종 mission.json의 기본 설정을 기록한다. 사용자에게 고급 파라미터 입력을 요구하는 UI가 아니라 배포 설정의 형상 자료이다. World/NED 원점과 Home은 실행 시 관측값에 맞춰 정합한다.


**표 33. 현재 mission.json 기본값**


| 키 | 값 |
|---|---|
| mission_id | "alpine_staged_trajectory" |
| full_mission | true |
| polygon | [[-800, -800, 0], [800, -800, 0], [800, 800, 0], [-800, 800, 0]] |
| polygon_frame | "world" |
| ned_origin_world | [800.0, 800.0, 43.188901] |
| home_world | [800.0, 800.0, 43.188901] |
| takeoff_agl_m | 80 |
| scan_agl_m | 50 |
| airspeed_mps | 16 |
| turn_radius_m | 100 |
| altitude_slew_mps | 1.0 |
| minimum_agl_m | 20.0 |
| tracking_clearance_margin_m | 5.0 |
| transit_agl_m | 30 |
| return_via_entry | false |
| allow_climb_circles | false |
| transition.forward_reserve_m | 450 |
| transition.reverse_reserve_m | 200 |
| transition.braking_reserve_m | 50 |
| transition.margin_m | 50 |
| camera.spacing_reference | "center" |
| camera.hfov_rad | 1.0470055649788783 |
| camera.vfov_rad | 1.0470055649788783 |
| camera.pitch_down_rad | 0.5235987755982988 |
| camera.side_overlap | 0.05 |
| terrain_profile | "alpine" |
| auto_departure_heading | false |
| auto_entry_corridor | false |
| terrain_connector_weight_m_per_m | 0 |
| terrain_boundary_margin_m | 25 |
| minimum_geometric_coverage | 0 |
| scan_strategy | "rectangle" |
| offline_audit | false |
| fixed_lane_spacing_m | 200 |
| evaluate_geometric_coverage | false |
| cruise_world_z | 290 |
| straight_airspeed_mps | 20 |
| speed_slew_mps2 | 0.5 |
| transition_runout_m | 200 |
| return_agl_m | 55 |
| departure_heading_ned_deg | 270 |
| return_corridor_world_headings | [[-700, 750, 0]] |
| roi_margin_m | 60 |
| auto_rectangle_radius | true |



## B.5 시간·QoS·유효성 계약


**표 34. 명령·상태 전달의 실행 계층과 유효성 관리**

| 실행 계층 | 현행 동작 | 근거 |
|---|---|---|
| ROS2 임무 실행 | live sequence 10 Hz, 일반 tick 기본 20 Hz | live_sequence.cpp / mission_node.cpp |
| 명령 Relay | command10 검증 후 전달 | command_interface_node.py |
| 모델 명령 수신 | 유효 frame 수신과 recent 상태 관리 | chart_626 / chart_660 |
| 모드 요청 관리 | 요청 ID·pending·완료 상태 처리 | chart_637 |
| Telemetry | raw27 배열 → ROS2 상태 변환 | chart_477 / telemetry_gateway_node.py |
| 제어기 | 현행 모델의 갱신·reset·enable 구조 사용 | main.slx / param.sldd |



# 부록 C. 설계식별자별 변수·함수 및 설계자료 추적목록

## C.1 함수 및 Subsystem 설명표

표 35·36은 실제 함수명과 입출력을 기록한다. 모델 함수의 Chart 번호는 SLX의 ZIP 내부 식별자이다. 표는 CSC별 상세설계를 보완하며 독립 실행파일을 추가로 가정하지 않는다. C++ 공통 구현에서 발생한 예외는 호출자가 처리하여 준비 거부 또는 실패 사유로 전달한다.


**표 35. 실제 모델 함수의 입력·출력·처리**


| 함수명 | CSU | 설계 ID | main.slx 블록/ZIP위치 | 입력 | 출력 | 처리 순서 | 오류/제한 |
|---|---|---|---|---|---|---|---|
| PositionSetpointRateLimiter | CSU-01-01 | D-VTOL-MC-001 | Multicopter Controller/Position Controller for Multicopter/MATLAB Function / chart_60.xml | pos_sp_prev, pos_target, Vxy_ff_max, Vz_up_max, Vz_down_max, Ts, reset, ff_enable, pos_actual | [pos_sp_next, vel_ff] | reset→현재 위치, XY/D 제한→feedforward. Ts≤0이면 이전 목표 유지 | 소속 CSC의 제한/초기화·guard 정책 참조; 구현 구조 확인 |
| VecNorm2 | CSU-01-01 | D-VTOL-MC-001 | Multicopter Controller/Position Controller for Multicopter/MATLAB Function1 / chart_76.xml | v_max, v_in | v_out | 2D norm 계산→최대 Norm 제한; vmax≤0이면 출력 0 | 소속 CSC의 제한/초기화·guard 정책 참조; 구현 구조 확인 |
| AccelXYZSelector | CSU-01-02 | D-VTOL-MC-002 | Multicopter Controller/Velocity Controller for Multicopter/MATLAB Function / chart_84.xml | Accel_XYZ_cmd_raw, accel_gate | Accel_XYZ_cmd | mc/xy/z bool gate→축별 가속도 출력 | 소속 CSC의 제한/초기화·guard 정책 참조; 구현 구조 확인 |
| YawAndBodyZToRotM | CSU-01-03 | D-VTOL-MC-003 | Multicopter Controller/Acceleration to Thrust & Attitude/MATLAB Function2 / chart_106.xml | body_z_in, yaw_sp | RotM | Body Z 정규화→Yaw 기준 외적→회전행렬;작은norm/역전예외 | 소속 CSC의 제한/초기화·guard 정책 참조; 구현 구조 확인 |
| TiltLimit | CSU-01-02 | D-VTOL-MC-002 | Multicopter Controller/Acceleration to Thrust & Attitude/Thrust Saturation & Priority/AccelToThrustSetpoint/MATLAB Function1 / chart_121.xml | body_z_raw, tilt_max | [body_z_limited, body_z_limited_z] | dot clamp→acos→틸트 제한→벡터 재구성 | 소속 CSC의 제한/초기화·guard 정책 참조; 구현 구조 확인 |
| canonicalize | CSU-01-03 | D-VTOL-MC-003 | Multicopter Controller/Attitude Controller for Multicopter/Attitude Quaternion Controller/Quaternion Error Calculator/Subsystem/MATLAB Function1 / chart_137.xml | q_in | q_out | scalar Quaternion 스칼라가 음수이면 전체 부호 반전 | 소속 CSC의 제한/초기화·guard 정책 참조; 구현 구조 확인 |
| CoordinatedTurn_Rsp_Generator | CSU-02-04 | D-VTOL-FW-004 | Fixed Wing Controller/Attitude Controller for Fixed Wing/Attitude Controller/MATLAB Function / chart_236.xml | roll_pitch_rad, va, fw_param, vehicle_param | r_sp_rad_s | Va 하한→sin(roll)cos(pitch)참조→포화→slew | 소속 CSC의 제한/초기화·guard 정책 참조; 구현 구조 확인 |
| L1_RollSP_FromEta | CSU-02-03 | D-VTOL-FW-003 | Fixed Wing Controller/Attitude Setpoint Generator for Fixed Wing/MATLAB Function / chart_246.xml | L1_dist_m, eta_rad, fw_param, vehicle_param, Vg_mps | roll_sp_rad | Vg/L1하한→eta가속도→roll포화→slew | 소속 CSC의 제한/초기화·guard 정책 참조; 구현 구조 확인 |
| ForwardTransitionEntryGuard | CSU-03-02 | D-VTOL-TRN-002 | Transition Manager/Transition Enable & Abort Monitor/MATLAB Function / chart_196.xml | Ve, Euler, tilt_fr_rad, tilt_fl_rad, simulation_time_s, reset, system_param | fw_transition_entry_ready | mode/자세/속도/tilt→확인시간Guard | 소속 CSC의 제한/초기화·guard 정책 참조; 구현 구조 확인 |
| BackTransitionEntryGuard | CSU-03-03 | D-VTOL-TRN-003 | Transition Manager/Transition Enable & Abort Monitor/MATLAB Function1 / chart_209.xml | Va_mps, Ve, Euler, tilt_fr_rad, tilt_fl_rad, simulation_time_s, reset, system_param | mc_transition_entry_ready | FW 상태/Va18/tilt/속도조건→역천이Guard | 소속 CSC의 제한/초기화·guard 정책 참조; 구현 구조 확인 |
| ForwardTransitionAbortDetector | CSU-03-02 | D-VTOL-TRN-002 | Transition Manager/Transition Enable & Abort Monitor/MATLAB Function2 / chart_223.xml | Ve, Euler, tilt_fr_rad, tilt_fl_rad, simulation_time_s, reset, system_param | fw_transition_abort_detected | 전방 천이 이상 조건→시간 확인→abort flag | 소속 CSC의 제한/초기화·guard 정책 참조; 구현 구조 확인 |
| ForwardSweepReadyCondition | CSU-03-02 | D-VTOL-TRN-002 | Transition Manager/Forward Transition Condition Monitor/MATLAB Function / chart_309.xml | Va_mps, Ve, Xe, tilt_fr_rad, tilt_fl_rad, simulation_time_s, manager_enable, reset, system_param | tilt_sweep_ready | Va/tilt/고도손실/수직속도→sweep_ready | 소속 CSC의 제한/초기화·guard 정책 참조; 구현 구조 확인 |
| ForwardCompleteCondition | CSU-03-02 | D-VTOL-TRN-002 | Transition Manager/Forward Transition Condition Monitor/MATLAB Function1 / chart_324.xml | Va_mps, tilt_fr_rad, tilt_fl_rad, simulation_time_s, tilt_sweep_active, reset, system_param | fw_complete_condition | tilt/Va 조건 유지→fw_complete | 소속 CSC의 제한/초기화·guard 정책 참조; 구현 구조 확인 |
| MotorCommandMixer | CSU-04-03 | D-VTOL-ACT-003 | VTOL Actuator Mixer/MATLAB Function / chart_401.xml | motor_speed_mc_rad_s, motor_speed_fw_rad_s, ActuatorMixing | motor_speed_rad_s | 모드별 MC/FW/rear 가중치 포화→모터 속도 혼합 | 소속 CSC의 제한/초기화·guard 정책 참조; 구현 구조 확인 |
| TiltCommandMixer | CSU-04-03 | D-VTOL-ACT-003 | VTOL Actuator Mixer/MATLAB Function1 / chart_410.xml | ActuatorMixing | tilt_angle_rad | candidate tilt를FR/FL벡터로복제 | 소속 CSC의 제한/초기화·guard 정책 참조; 구현 구조 확인 |
| SurfaceCommandMixer | CSU-04-03 | D-VTOL-ACT-003 | VTOL Actuator Mixer/MATLAB Function2 / chart_417.xml | surface_angle_fw_rad, ActuatorMixing | surface_angle_rad | 정책에 따른 surface enable/출력선택 | 소속 CSC의 제한/초기화·guard 정책 참조; 구현 구조 확인 |
| MCMotorSpoolManager | CSU-04-03 | D-VTOL-ACT-003 | VTOL Actuator Mixer/MATLAB Function3 / chart_438.xml | flight_mode, motor_speed_mc_raw_rad_s, mc_param, actuator_param, system_param | motor_speed_mc_spooled_rad_s | MC/Idle상태와spool시간→회전속도명령 | 소속 CSC의 제한/초기화·guard 정책 참조; 구현 구조 확인 |
| ControlAuthorityManager | CSU-08-01 | D-VTOL-AUTH-001 | VTOL Command Source Manager/MATLAB Function / chart_597.xml | is_new, requested_mission, mission_ready, flight_mode | [success, active_source] | 초기 Manual→천이 잠금 검사→requested source/ready | 소속 CSC의 제한/초기화·guard 정책 참조; 구현 구조 확인 |
| MissionCommandDecoder | CSU-08-02 | D-VTOL-AUTH-002 | VTOL Command Source Manager/Mission Computer Command Interface/MATLAB Function / chart_626.xml | is_new, data, received_length, current_length | [cmd, frame_ok] | 길이10/finite/ID/enum검사→last_cmd갱신 | 소속 CSC의 제한/초기화·guard 정책 참조; 구현 구조 확인 |
| ModeRequestManager | CSU-08-02 | D-VTOL-AUTH-002 | VTOL Command Source Manager/Mission Computer Command Interface/MATLAB Function2 / chart_637.xml | cmd,frame_ok,recent,flight_mode,active_source | mode_cmd | Mission/recent→pendingtimeout→증가ID→허용 source mode | 소속 CSC의 제한/초기화·guard 정책 참조; 구현 구조 확인 |
| MissionSetpointAdapter | CSU-08-03 | D-VTOL-AUTH-003 | VTOL Command Source Manager/Mission Computer Command Interface/MissionSetpointAdapter / chart_648.xml | cmd,frame_ok,recent,flight_mode,active_source | [mc,fw] | 유효 last_cmd→MC/FW Bus;예약 입력은 선택에 미사용 | 소속 CSC의 제한/초기화·guard 정책 참조; 구현 구조 확인 |
| MissionCommandRecent | CSU-08-02 | D-VTOL-AUTH-002 | VTOL Command Source Manager/Mission Computer Command Interface/MATLAB Function1 / chart_660.xml | frame_ok | recent | frame_ok→counter0;실패tick증가→recent<50 | 소속 CSC의 제한/초기화·guard 정책 참조; 구현 구조 확인 |
| MissionComputerTelemetryBuilder | CSU-09-03 | D-VTOL-COMM-003 | Vehicle State & Telemetry Interface/MATLAB Function1 / chart_477.xml | simulation_time_s, Xe, LLA, Ve, ground_speed_mps, course_rad, Va_mps, euler_rad, heading_deg_360, tilt_angle_fl_deg, tilt_angle_fr_deg, soc_pack, soc_operational, pack_voltage_v, pack_current_a, low_batt, flight_mode, forward_transition_phase, back_transition_phase | data128 | 모델 상태→Mission Telemetry Builder; 유효 길이와 data128 구분 | 소속 CSC의 제한/초기화·guard 정책 참조; 구현 구조 확인 |



## C.2 신호·파라미터 추적과 검토 기준

모델의 제어 수식은 제5장의 함수·시스템 경로와 모델 분석자료의 SID·Line에 연결한다. SLDD 값은 최종 데이터 사전의 저장값이다. 소스에 남아 있으나 기본 운용에 사용하지 않는 Contour, Continue Scan, diagnostic16 및 시험 Sequence는 활성 운용과 구분한다. CSCI/CSC/CSU는 논리적 기능 분류이며 별도의 파일이나 실행 모듈과 일대일 대응하지 않을 수 있다.

## C.3 미확인 사항 및 후속 검토 연결

기존 [UNVERIFIED_ITEMS.md](../UNVERIFIED_ITEMS.md)는 Ver.0.1 형상으로 보존한다. 본 교열본에서도 [V2_DECISION_LOG.md](../V2/V2_DECISION_LOG.md)의 20개 확정 결정을 유지한다. 완료 수용, 현행 설계 수용, 범위 제외, 타 문서·편집 이관을 구분하며 신규 검증 결과로 취급하지 않는다. 요구사항 29개와 설계식별자 35개는 유지한다. 후속 편집에서는 그림 크기, 페이지 번호 및 검토·승인 정보를 확정한다.

**표 36. 주요 C++·Python 함수 설명**


| 함수/클래스 | 소스(F) | 소속 | 입력→출력 | 순서·예외 |
|---|---|---|---|---|
| prepare_recon_config | ros2_ws/src/vtol_mission/src/core/recon_config.cpp | CSU-05-02 / D-VTOL-PATH-002 | JSON/root/origin/home/audit→PreparedRecon | 좌표/terrain→후보→profile→비용; 불가능 시 예외 |
| plan_coverage | ros2_ws/src/vtol_mission/src/core/coverage.cpp | CSU-05-01 / D-VTOL-PATH-001 | TerrainGrid/polygon/config/entry→CoveragePlan | 영역/반경검사→lane/turn→connector; 부적합 시 예외 발생 |
| curvature_connector | ros2_ws/src/vtol_mission/src/core/coverage.cpp | CSU-05-01 / D-VTOL-PATH-001 | from/to/radius/step/terrain→route | 곡선-직선-곡선 후보→경계검사→선택; CCC 미포함 |
| altitude_profile | ros2_ws/src/vtol_mission/src/core/recon.cpp | CSU-05-03 / D-VTOL-PATH-003 | route/climb/descent slope→수정 route | 역방향 상승 하한→정방향 하강 하한 |
| route_guidance | ros2_ws/src/vtol_mission/src/core/coverage.cpp | CSU-06-02 / D-VTOL-GUID-002 | route/p/v/cursor/lookahead→PathGuidance | 순차 종단 평면 검사→투영→lookahead→L1/Eta; 부적합 상태 시 예외 발생 |
| route_speed_profile | ros2_ws/src/vtol_mission/src/core/recon.cpp | CSU-06-04 / D-VTOL-GUID-004 | ReconMission/route→speed vector | 곡률16/직선20→선행감속→전후envelope |
| mc_home_corridor_floor | ros2_ws/src/vtol_mission/src/core/recon.cpp | CSU-06-03 / D-VTOL-GUID-003 | mission/currentWorld→floorWorldZ | terrain Corridor 표본→floor; 현재 Z를 지형 하한으로 사용하지 않음 |
| MissionSupervisor::advance_recon | ros2_ws/src/vtol_mission/src/core/supervisor_recon.cpp | CSU-07-03 / D-VTOL-MSN-003 | VehicleState/time/fresh→목표/phase 갱신 | dt 검사→MC 또는 FW→profile/route→완료 |
| MissionCommandClient::prepare | ros2_ws/src/vtol_mission/src/ros/mission_node.cpp | CSU-09-01 / D-VTOL-COMM-001 | MissionCommand→prepared | Encode 검증→ID 관리; 동일 ID·다른 op이면 예외 |
| validate_command | ros2_ws/src/vtol_mission_interface/vtol_mission_interface/command_protocol.py | CSU-09-02 / D-VTOL-COMM-002 | iterable→10 float | 형/길이/finite/enum/ID관계;clamp하지않고ValueError |
| decode | ros2_ws/src/vtol_mission_interface/vtol_mission_interface/telemetry_gateway_node.py | CSU-09-03 / D-VTOL-COMM-003 | 27 values→dict | 길이/enum/SOC/LLA검사→단위변환/NaN필드 |



## C.4 전체 설계식별자별 검증 근거

**표 37. 전체 35개 설계식별자의 요구·시험 연결**

표 37은 요구가 아직 단위별로 배분되지 않은 설계도 누락 없이 표시한다. 미정은 시험 실패가 아니라 연결 가능한 독립 시험 근거가 확인되지 않았음을 뜻한다.

| 설계 ID | CSU | F 구현 | 요구 연결 | 시험 근거 | 상태 |
|---|---|---|---|---|---|
| D-VTOL-MC-001 | CSU-01-01 | simulink/main.slx | R-VTOL-SFR-001 | EV-TEST-001 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-MC-002 | CSU-01-02 | simulink/main.slx | R-VTOL-SFR-002 | 미정 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-MC-003 | CSU-01-03 | simulink/main.slx | R-VTOL-SFR-003 | 미정 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-MC-004 | CSU-01-04 | simulink/main.slx | R-VTOL-SFR-004 | 미정 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-FW-001 | CSU-02-01 | simulink/main.slx | R-VTOL-SFR-005 | EV-TEST-001 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-FW-002 | CSU-02-02 | simulink/main.slx | R-VTOL-SFR-006 | EV-TEST-001 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-FW-003 | CSU-02-03 | simulink/main.slx | R-VTOL-SFR-007 | EV-TEST-001 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-FW-004 | CSU-02-04 | simulink/main.slx | 상위 CSC 도출 요구에 포함 | 미정 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-TRN-001 | CSU-03-01 | simulink/main.slx | R-VTOL-SFR-008 | EV-TEST-001 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-TRN-002 | CSU-03-02 | simulink/main.slx | R-VTOL-SFR-009 | EV-TEST-001; abort 독립 미정 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-TRN-003 | CSU-03-03 | simulink/main.slx | R-VTOL-SFR-010 | EV-TEST-001 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-TRN-004 | CSU-03-04 | simulink/main.slx | 상위 CSC 도출 요구에 포함 | 미정 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-ACT-001 | CSU-04-01 | simulink/main.slx | 상위 CSC 도출 요구에 포함 | 미정 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-ACT-002 | CSU-04-02 | simulink/main.slx | 상위 CSC 도출 요구에 포함 | 미정 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-ACT-003 | CSU-04-03 | simulink/main.slx | R-VTOL-SFR-011 | EV-TEST-001 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-ACT-004 | CSU-04-04 | simulink/main.slx | 상위 CSC 도출 요구에 포함 | 미정 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-PATH-001 | CSU-05-01 | ros2_ws/src/vtol_mission/src/core/coverage.cpp | R-VTOL-SFR-012 | EV-TEST-001 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-PATH-002 | CSU-05-02 | ros2_ws/src/vtol_mission/src/core/recon_config.cpp | R-VTOL-SFR-013; R-VTOL-IDR-002 | EV-TEST-001 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-PATH-003 | CSU-05-03 | ros2_ws/src/vtol_mission/src/core/recon.cpp | R-VTOL-SSR-001 | 미정 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-PATH-004 | CSU-05-04 | ros2_ws/src/vtol_mission/src/core/coverage.cpp | 상위 CSC 도출 요구에 포함 | 미정 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-GUID-001 | CSU-06-01 | ros2_ws/src/vtol_mission/src/core/terrain.cpp | R-VTOL-IDR-001 | 미정 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-GUID-002 | CSU-06-02 | ros2_ws/src/vtol_mission/src/core/coverage.cpp | R-VTOL-SFR-014 | EV-TEST-001 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-GUID-003 | CSU-06-03 | ros2_ws/src/vtol_mission/src/core/supervisor_recon.cpp | R-VTOL-SFR-019 | EV-TEST-001 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-GUID-004 | CSU-06-04 | ros2_ws/src/vtol_mission/src/core/supervisor_recon.cpp | R-VTOL-SFR-020 | EV-TEST-001 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-MSN-001 | CSU-07-01 | ros2_ws/src/vtol_mission/src/ros/live_sequence.cpp | R-VTOL-SFR-017 | EV-TEST-001/002 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-MSN-002 | CSU-07-02 | ros2_ws/src/vtol_mission/src/core/supervisor_flight.cpp | 상위 CSC 도출 요구에 포함 | 미정 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-MSN-003 | CSU-07-03 | ros2_ws/src/vtol_mission/src/core/supervisor_recon.cpp | R-VTOL-SFR-018 | EV-TEST-002 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-MSN-004 | CSU-07-04 | ros2_ws/src/vtol_mission/src/core/supervisor_recon.cpp | R-VTOL-SFR-015 | EV-TEST-003(부분) | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-AUTH-001 | CSU-08-01 | simulink/main.slx | R-VTOL-SFR-016 | 미정 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-AUTH-002 | CSU-08-02 | simulink/main.slx | R-VTOL-SSR-002 | 미정 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-AUTH-003 | CSU-08-03 | simulink/main.slx | 상위 CSC 도출 요구에 포함 | 미정 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-COMM-001 | CSU-09-01 | ros2_ws/src/vtol_mission/src/ros/mission_node.cpp | R-VTOL-IEIR-002; R-VTOL-SSR-003 | EV-TEST-003(부분); 미정; 보안기능 구현 확인 아님 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-COMM-002 | CSU-09-02 | ros2_ws/src/vtol_mission_interface/vtol_mission_interface/command_interface_node.py | R-VTOL-IEIR-001 | EV-TEST-001 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-COMM-003 | CSU-09-03 | ros2_ws/src/vtol_mission_interface/vtol_mission_interface/telemetry_gateway_node.py | 상위 CSC 도출 요구에 포함 | 미정 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
| D-VTOL-COMM-004 | CSU-09-04 | scripts/manager.py | R-VTOL-ECRR-001; R-VTOL-SQR-001 | EV-TEST-004(보고); 미정; 문서 관리 도출 | 구현 확인; E2E 운용 완료는 담당자 확인 근거 참조 |
