# James-Recon40

**차량 임베디드 SW 개발 및 검증**

자동차 산업에서 2년 2개월 동안 차량용 개발도구 기술영업과 부품사 기술영업을 경험했습니다. 교육 프로젝트에서는 AUTOSAR Classic ECU 설정과 제어 로직 구현, V-Model 기반 SW 설계와 검증을 수행했습니다.

## 대표 프로젝트

### [P01. AUTOSAR Classic 기반 열선 시트 강도 제어](https://github.com/James-Recon40/P01_AUTOSAR-Classic-Seat-Heater-Control)

**2026.09.29 ~ 2026.10.05 | MPC5606B, mobilgene C Studio, CodeWarrior, C**

- **직접 수행** — SW-C와 Port 구성, RTE 연결, ECU 설정과 Code Generation, 10 ms Runnable의 OS Task Mapping, ADC·PWM 제어 로직 적용
- **확인 결과** — 가변저항 입력에 따른 LED4 밝기 4단계를 교육용 보드에서 확인. 후속 재현 빌드에서 PowerPC ELF 생성과 Runnable 3개 링크 확인

### [P02. V-Model 기반 가상 차량 Body Control SW 개발 및 검증](https://github.com/James-Recon40/P02_Virtual-Vehicle-Body-Control-SW)

**2026.10.06 ~ 2026.10.13 | 5인 팀장 | C, Python, GitHub, Claude Code**

- **직접 수행** — V-Model 산출물 관리, 요구사항 분석, SW 아키텍처 설계, 블랙박스 테스트케이스 42개 직접 작성 및 팀 시험 결과 통합
- **팀 결과** — 요구사항 21/21 충족, 블랙박스 시스템 시험 42/42 PASS, 검증 과정에서 문제 13건 발견·수정
- **구현 범위** — Claude Code가 상세설계 기반 C 코드를 구현했고, 팀이 리뷰와 시스템 시험을 수행

## 기술 및 실습

| 분야 | 수행 내용 |
| --- | --- |
| AUTOSAR Classic | SW-C, RTE, Runnable·OS Task Mapping, ADC 입력과 PWM 제어 |
| 차량 통신 실습 | AURIX TC375, CAN ID Filtering, RX Interrupt, CAN TP, UDS ReadDataByIdentifier (0x22) |
| MCU·MBD 실습 | AURIX TC275, MATLAB/Simulink, Embedded Coder, SIL/PIL 실행 결과 비교 |
| SW 설계·검증 | 요구사항 추적성, V-Model, 블랙박스 시험 설계, GitHub PR 기반 협업 |

## 자동차 산업 경력

| 기간 | 조직 | 주요 업무 |
| --- | --- | --- |
| 2023.10 ~ 2025.05 | 엠디에스테크 · 기술영업 | 차량용 MCU·개발환경 요구 확인, TRACE32·Green Hills 개발도구 제안, SDV 재직자 교육 기획·운영 |
| 2022.01 ~ 2022.06 | 보쉬전장 · 국내기술영업 인턴 | RFQ·수주 현황 정리, SAP 데이터 조회, 판매예측 및 주간 보고 지원 |

## 교육 및 자격

- 멀티캠퍼스 / AI.M 부트캠프 지능형모빌리티 892시간 수료. ISO 26262 및 Automotive SPICE 교육 포함
- 정보처리기사
- 명지대학교 기계공학과, 스마트임베디드기계시스템 연계전공
