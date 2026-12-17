<div align="center">

<img src="assets/photo.jpg" width="150" alt="장태윤">

# 장태윤 · Jang Tae Youn

**차량 SW 개발 · 검증(테스트) 엔지니어를 준비하고 있습니다**

자동차 산업 기술영업 2년 2개월 동안 고객사의 개발 현장과 툴체인을 가까이에서 봤고,<br>
지금은 요구사항 분석부터 테스트까지 V-Model 흐름으로 차량 SW를 직접 만들고 검증하고 있습니다.

[![P01](https://img.shields.io/badge/P01_AUTOSAR-2E7D55?style=flat-square&logo=github&logoColor=white)](https://github.com/James-Recon40/P01_AUTOSAR-Classic-Seat-Heater-Control)
[![P02](https://img.shields.io/badge/P02_Body_Control-1F3A5F?style=flat-square&logo=github&logoColor=white)](https://github.com/James-Recon40/P02_Virtual-Vehicle-Body-Control-SW)

</div>

<br>

## 📌 대표 프로젝트

### [P01 · AUTOSAR Classic 기반 열선 시트 강도 제어](https://github.com/James-Recon40/P01_AUTOSAR-Classic-Seat-Heater-Control)

MPC5606B 교육용 보드에서 가변저항의 ADC 입력을 읽고, 열선 강도 4단계를 LED4의 PWM 밝기로 표현한 프로젝트입니다. (2026.09.29 ~ 2026.10.05)

| 내가 한 일 | 내용 |
|---|---|
| ECU 구성 | SW-C·Port 구성, RTE 연결, 10 ms Runnable의 OS Task Mapping |
| 제어 로직 | ADC 입력을 4구간으로 나눠 강도별 PWM 듀티 설정 |
| 보드 검증 | CodeWarrior로 다운로드하고 LED4 밝기 4단계 확인. 후속 빌드의 S-record가 기존 시연용 펌웨어와 일치 |

### [P02 · 가상 차량 Body Control SW 개발 및 검증](https://github.com/James-Recon40/P02_Virtual-Vehicle-Body-Control-SW)

차체 편의 기능(전조등 · 와이퍼 · 도어 잠금 · 계기판 경고)을 C로 구현하고, 웹 UI에서 블랙박스 테스트로 검증한 **5인 팀 프로젝트** (2026.10.06 ~ 2026.10.13, 팀장)

<img src="https://raw.githubusercontent.com/James-Recon40/P02_Virtual-Vehicle-Body-Control-SW/main/docs/demo/VBC_%EC%8B%9C%EC%97%B0.gif" width="720" alt="웹 UI 시연">

| 내가 한 일 | 내용 |
|---|---|
| 개발 프로세스 총괄 | V-Model 단계 · 산출물 계획, 역할 분담, 브랜치 · 리뷰 규칙 |
| 요구사항 분석 | 분석 양식 설계, 팀과 21개 공동 분석, 공통 규칙 C1~C5 상세 분석 |
| SW 아키텍처 설계 | 모듈끼리 직접 통신하지 않고 모든 값이 Vehicle Controller를 거치는 구조 (AUTOSAR RTE 개념 차용) |
| 테스트케이스 작성 | 요구사항 21개 → 블랙박스 TC 42개 (경계값 · 결정 테이블 · 상태전이) |

| 결과 | |
|---|---|
| 요구사항 | **21 / 21 충족** · 추적표로 요구사항 ↔ TC ↔ 판정 연결 |
| 검증 중 발견 · 수정 | **13건** (문서 모순 · 테스트케이스 오류 · 시험 환경 · 프로세스) |
| 블랙박스 테스트 | 42 / 42 PASS · 증거 기록 CSV 43개 |

> 구현은 상세설계서를 기준으로 AI(Claude Code)가 작성했고, 팀이 빌드 · 리뷰 · 테스트로 검증했습니다.<br>
> 처음에는 요구사항 분석 없이 시작했다가 통합에 실패해 처음부터 다시 시작했습니다. 이 경험이 이 프로젝트에서 가장 크게 배운 점입니다.

<br>

## 🚗 경력 · 자동차 산업 2년 2개월

| 기간 | 회사 | 내용 |
|---|---|---|
| 2023.10 – 2025.05 | **엠디에스테크** · 기술영업 | Tier 2 · 3 중심 고객에 TRACE32 · Green Hills 등 임베디드 개발 도구 제안, 고객 MCU · 개발환경 요구사항 정리, SDV 재직자 교육 국책과제 운영 |
| 2022.01 – 2022.06 | **보쉬전장 (Tier 1)** · 국내기술영업 인턴 | 현대 · 기아 RFQ · 수주 현황 취합, 주간 보고 · 독일 본사 공유, 판매예측 · 시장 자료 조사 |

<br>

## 📚 교육 · 자격

| 기간 | 내용 |
|---|---|
| 2026.07.20 – 2027.01.04 | **멀티캠퍼스 AI.M 지능형 모빌리티 과정** — AUTOSAR Classic(MPC5606B, mobilgene) · CAN(AURIX TC375) · MBD(MATLAB/Simulink, SIL · PIL) · ISO 26262 · A-SPICE · SW 테스팅 |
| 2026.09 | **정보처리기사** |
| 2016.03 – 2023.02 | 명지대학교 기계공학과 (연계전공 스마트임베디드기계시스템) |

<br>

## 🛠 기술

**차량 SW**<br>
![AUTOSAR](https://img.shields.io/badge/AUTOSAR_Classic-1F3A5F?style=flat-square)
![CAN](https://img.shields.io/badge/CAN_·_UDS-1F3A5F?style=flat-square)
![MBD](https://img.shields.io/badge/MBD_·_SIL_·_PIL-1F3A5F?style=flat-square)
![V-Model](https://img.shields.io/badge/V--Model-1F3A5F?style=flat-square)
![Black-box](https://img.shields.io/badge/블랙박스_테스트-2E7D55?style=flat-square)

**개발 환경**<br>
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB_/_Simulink-E16737?style=flat-square)
![mobilgene](https://img.shields.io/badge/mobilgene-0B7FD4?style=flat-square)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white)

**교육과정에서 학습**<br>
![ISO 26262](https://img.shields.io/badge/ISO_26262-6B7078?style=flat-square)
![A-SPICE](https://img.shields.io/badge/A--SPICE-6B7078?style=flat-square)
