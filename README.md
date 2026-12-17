# GRAD-FLEET — 다중 이동로봇 Fleet 통합 운영·모니터링·분석 플랫폼

건국대학교 종합설계 1 제출 저장소다. 최종보고서와 주차별 산출물의 최종본을 담는다.

여러 대의 이동로봇을 하나의 Fleet으로 운영·모니터링하고 실행 원자료를 남기는 교육·연구용 플랫폼을 설계했다. Automation이 업무 의도에서 Task를 만들고, Queue Scheduler → MRTA → MAPF를 거쳐 Backend가 검증·적용한다. 로봇은 Unity Virtual Fleet에서 모사한다. 종합설계1에서는 요구사항 분석부터 설계, 시험 계획, 요구사항 추적까지 마쳤다. 구현과 시험 실행은 종합설계2(2026-12-20 ~ 2027-06-04)에서 진행한다.

## 최종보고서

- [GRAD-FLEET-FR-001 v1.0 최종보고서 (PDF)](%EC%B5%9C%EC%A2%85%EB%B3%B4%EA%B3%A0%EC%84%9C/GRAD-FLEET-FR-001_v1.0_%EC%B5%9C%EC%A2%85%EB%B3%B4%EA%B3%A0%EC%84%9C.pdf) · [DOCX](%EC%B5%9C%EC%A2%85%EB%B3%B4%EA%B3%A0%EC%84%9C/GRAD-FLEET-FR-001_v1.0_%EC%B5%9C%EC%A2%85%EB%B3%B4%EA%B3%A0%EC%84%9C.docx)

## 팀

| 이름 | 역할 | 담당 |
|---|---|---|
| 박지원 | A | Web HMI, Unity Virtual Fleet, Transport Automation |
| 정호균 | B | Fleet Backend, Automation Runtime, MRTA |
| 김형언 | C | Robot 연동, Queue·Resource·Time, Development Kit |
| 한성준 | PM · D | 프로젝트 관리, Simulator·Experiment, Reference MAPF, Patrol/Inspection |

## 산출물 (과제 주차 순)

| 주차 | 과제 마감 | 산출물 | 파일 | 기록된 상태 |
|---|---|---|---|---|
| 2주 | 09-12 | [사용자 요구사항 명세서](%EC%82%B0%EC%B6%9C%EB%AC%BC/01_%EC%82%AC%EC%9A%A9%EC%9E%90%EC%9A%94%EA%B5%AC%EC%82%AC%ED%95%AD%EB%AA%85%EC%84%B8%EC%84%9C) | [REQ Rev.0.5 (XLSX)](%EC%82%B0%EC%B6%9C%EB%AC%BC/01_%EC%82%AC%EC%9A%A9%EC%9E%90%EC%9A%94%EA%B5%AC%EC%82%AC%ED%95%AD%EB%AA%85%EC%84%B8%EC%84%9C/GRAD-FLEET-REQ-001_REV.0.5.xlsx) | 미승인 |
| 3주 | 09-19 | [유스케이스 명세서](%EC%82%B0%EC%B6%9C%EB%AC%BC/02_%EC%9C%A0%EC%8A%A4%EC%BC%80%EC%9D%B4%EC%8A%A4%EB%AA%85%EC%84%B8%EC%84%9C) | [UCS v0.11 (DOCX)](%EC%82%B0%EC%B6%9C%EB%AC%BC/02_%EC%9C%A0%EC%8A%A4%EC%BC%80%EC%9D%B4%EC%8A%A4%EB%AA%85%EC%84%B8%EC%84%9C/GRAD-FLEET-UCS-001_v0.11.docx) | 미승인 개정안 |
| 5주 · 6주 | 10-03 · 10-10 | [프로젝트 관리 계획서 · WBS](%EC%82%B0%EC%B6%9C%EB%AC%BC/03_%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%EA%B3%84%ED%9A%8D%EC%84%9C_WBS) | [PM v1.5 (DOCX)](%EC%82%B0%EC%B6%9C%EB%AC%BC/03_%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%EA%B3%84%ED%9A%8D%EC%84%9C_WBS/GRAD-FLEET-PM-001_v1.5.docx) · [WBS v0.2 (XLSX)](%EC%82%B0%EC%B6%9C%EB%AC%BC/03_%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%EA%B3%84%ED%9A%8D%EC%84%9C_WBS/GRAD-FLEET-PM-002-WBS_v0.2.xlsx) | 검토 대기 |
| 7주 | 10-17 | [클래스 설계서](%EC%82%B0%EC%B6%9C%EB%AC%BC/04_%ED%81%B4%EB%9E%98%EC%8A%A4%EC%84%A4%EA%B3%84%EC%84%9C) | [DCD v1.4 (DOCX)](%EC%82%B0%EC%B6%9C%EB%AC%BC/04_%ED%81%B4%EB%9E%98%EC%8A%A4%EC%84%A4%EA%B3%84%EC%84%9C/GRAD-FLEET-DCD-001_v1.4.docx) | 검토 대기 |
| 9주 | 10-31 | [사용자 인터페이스 설계서](%EC%82%B0%EC%B6%9C%EB%AC%BC/05_%EC%82%AC%EC%9A%A9%EC%9E%90%EC%9D%B8%ED%84%B0%ED%8E%98%EC%9D%B4%EC%8A%A4%EC%84%A4%EA%B3%84%EC%84%9C) | [UID v1.3 (DOCX)](%EC%82%B0%EC%B6%9C%EB%AC%BC/05_%EC%82%AC%EC%9A%A9%EC%9E%90%EC%9D%B8%ED%84%B0%ED%8E%98%EC%9D%B4%EC%8A%A4%EC%84%A4%EA%B3%84%EC%84%9C/GRAD-FLEET-UID-001_v1.3.docx) | 미승인 개정안 |
| 10주 | 11-07 | [컴포넌트 설계서](%EC%82%B0%EC%B6%9C%EB%AC%BC/06_%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8%EC%84%A4%EA%B3%84%EC%84%9C) | [CDD v1.1 (DOCX)](%EC%82%B0%EC%B6%9C%EB%AC%BC/06_%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8%EC%84%A4%EA%B3%84%EC%84%9C/GRAD-FLEET-CDD-001_v1.1.docx) | 미승인 · 검토 대기 |
| 11주 | 11-14 | [아키텍처 설계서](%EC%82%B0%EC%B6%9C%EB%AC%BC/07_%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98%EC%84%A4%EA%B3%84%EC%84%9C) | [ARC v1.3 (DOCX)](%EC%82%B0%EC%B6%9C%EB%AC%BC/07_%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98%EC%84%A4%EA%B3%84%EC%84%9C/GRAD-FLEET-ARC-001_v1.3.docx) | 팀 승인 대기 |
| 12주 | 11-21 | [인터페이스 설계서](%EC%82%B0%EC%B6%9C%EB%AC%BC/08_%EC%9D%B8%ED%84%B0%ED%8E%98%EC%9D%B4%EC%8A%A4%EC%84%A4%EA%B3%84%EC%84%9C) | [IFD v0.6 (DOCX)](%EC%82%B0%EC%B6%9C%EB%AC%BC/08_%EC%9D%B8%ED%84%B0%ED%8E%98%EC%9D%B4%EC%8A%A4%EC%84%A4%EA%B3%84%EC%84%9C/GRAD-FLEET-IFD-001_v0.6.docx) · [전송과 실행 계약 v0.3 (DOCX)](%EC%82%B0%EC%B6%9C%EB%AC%BC/08_%EC%9D%B8%ED%84%B0%ED%8E%98%EC%9D%B4%EC%8A%A4%EC%84%A4%EA%B3%84%EC%84%9C/GRAD-FLEET-IFD-001_%EC%A0%84%EC%86%A1%EA%B3%BC%EC%8B%A4%ED%96%89%EA%B3%84%EC%95%BD_v0.3.docx) | 팀 검토 대기 |
| 13주 | 11-28 | [총괄시험 계획서](%EC%82%B0%EC%B6%9C%EB%AC%BC/09_%EC%B4%9D%EA%B4%84%EC%8B%9C%ED%97%98%EA%B3%84%ED%9A%8D%EC%84%9C) | [STP v1.0 (PDF)](%EC%82%B0%EC%B6%9C%EB%AC%BC/09_%EC%B4%9D%EA%B4%84%EC%8B%9C%ED%97%98%EA%B3%84%ED%9A%8D%EC%84%9C/GRAD-FLEET-STP-001_v1.0.pdf) · [DOCX](%EC%82%B0%EC%B6%9C%EB%AC%BC/09_%EC%B4%9D%EA%B4%84%EC%8B%9C%ED%97%98%EA%B3%84%ED%9A%8D%EC%84%9C/GRAD-FLEET-STP-001_v1.0.docx) | 승인 |
| 14주 | 12-05 | [통합시험 시나리오 · 단위시험 케이스](%EC%82%B0%EC%B6%9C%EB%AC%BC/10_%ED%86%B5%ED%95%A9%EC%8B%9C%ED%97%98%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4_%EB%8B%A8%EC%9C%84%EC%8B%9C%ED%97%98%EC%BC%80%EC%9D%B4%EC%8A%A4) | [IT v0.8 (PDF)](%EC%82%B0%EC%B6%9C%EB%AC%BC/10_%ED%86%B5%ED%95%A9%EC%8B%9C%ED%97%98%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4_%EB%8B%A8%EC%9C%84%EC%8B%9C%ED%97%98%EC%BC%80%EC%9D%B4%EC%8A%A4/GRAD-FLEET-IT-001_v0.8_%ED%86%B5%ED%95%A9%EC%8B%9C%ED%97%98%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4.pdf) · [UT v0.8 (PDF)](%EC%82%B0%EC%B6%9C%EB%AC%BC/10_%ED%86%B5%ED%95%A9%EC%8B%9C%ED%97%98%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4_%EB%8B%A8%EC%9C%84%EC%8B%9C%ED%97%98%EC%BC%80%EC%9D%B4%EC%8A%A4/GRAD-FLEET-UT-001_v0.8_%EB%8B%A8%EC%9C%84%EC%8B%9C%ED%97%98%EC%BC%80%EC%9D%B4%EC%8A%A4.pdf) | 설계 검토본, 시험 미실행(Not Run) |
| 15주 | 12-12 | [요구사항 추적서](%EC%82%B0%EC%B6%9C%EB%AC%BC/11_%EC%9A%94%EA%B5%AC%EC%82%AC%ED%95%AD%EC%B6%94%EC%A0%81%EC%84%9C) | [RTM v1.1 (XLSX)](%EC%82%B0%EC%B6%9C%EB%AC%BC/11_%EC%9A%94%EA%B5%AC%EC%82%AC%ED%95%AD%EC%B6%94%EC%A0%81%EC%84%9C/GRAD-FLEET-RTM-001_v1.1.xlsx) | 확정 |

상태는 각 문서의 개정 이력과 팀 작업 저장소 README에 기록된 값을 그대로 옮겼다. 시험 문서는 구현 전 설계 산출물이며, 성능 수치는 종합설계2에서 검증할 목표값이다. DOCX·XLSX는 내려받아 열고, PDF는 GitHub에서 바로 볼 수 있다.

## 폴더 구성

```text
GRAD-FLEET-submission/
├── README.md
├── 최종보고서/        최종보고서 DOCX·PDF
└── 산출물/
    ├── 01_사용자요구사항명세서/
    ├── 02_유스케이스명세서/
    ├── 03_프로젝트계획서_WBS/
    ├── 04_클래스설계서/
    ├── 05_사용자인터페이스설계서/
    ├── 06_컴포넌트설계서/
    ├── 07_아키텍처설계서/
    ├── 08_인터페이스설계서/
    ├── 09_총괄시험계획서/
    ├── 10_통합시험시나리오_단위시험케이스/
    └── 11_요구사항추적서/
```

## 받는 방법

```bash
git clone https://github.com/KONKUK-GRAD-FLEET/GRAD-FLEET-submission.git
```

## 저장소 안내

- 이 저장소는 제출용이다. 산출물 파일은 팀 작업 저장소의 기준본·최신본·제출본 폴더에서 원래 파일명 그대로 옮겼다.
- 문서 작업과 검토 이력은 팀 작업 저장소 [KONKUK-GRAD-FLEET/DOCUMENT-WORKSPACE](https://github.com/KONKUK-GRAD-FLEET/DOCUMENT-WORKSPACE)(비공개)에 있다. 교재·양식, 기획 대화 기록, 작업 스크립트, 검토 메모는 이 저장소에 포함하지 않았다.
