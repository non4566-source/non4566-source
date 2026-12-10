# 김영민

**건축시공 관리 · 현장 업무 자동화**

현장에서 반복되는 정산 대조, 하자 집계, 도면·물량 정리를 직접 스크립트와 작은 도구로 만들어 쓰는 기록을 모아 둡니다.

> Construction site manager turning repetitive site paperwork — settlement comparison and defect tracking — into simple tools.

## 프로젝트

예시 데이터는 모두 가상 자료이며, 실제 회사·현장·업체·단가와는 무관합니다.

### 1. 협력업체 정산·기성 내역 비교 자동화

[`subcontractor-settlement-diff`](https://github.com/non4566-source/subcontractor-settlement-diff) · Python · openpyxl

계약 내역서와 기성 청구 내역서를 품목 단위로 대조해 단가·수량·금액 차이, 누락 및 계약외 항목을 자동으로 추려 주는 스크립트입니다.

- 업체별 계약/청구 파일 자동 매칭 (CSV·Excel, CP949/UTF-8 지원)
- 판정 6종(정상 / 수량변경 / 단가변경 / 수량·단가변경 / 미청구 / 계약외 청구) 및 검토 포인트 자동 생성
- 요약·상세비교·이슈목록 3개 시트가 담긴 `settlement_summary.xlsx` 및 `report.md` 출력

### 2. 사전점검 하자 처리 현황 대시보드

[`defect-inspection-dashboard`](https://github.com/non4566-source/defect-inspection-dashboard) · Python · HTML/CSS/JS

사전점검 하자 목록을 읽어 공종별 처리율, 미처리 잔여, 지연 건수를 한 화면으로 정리해 주는 단일 HTML 대시보드 생성 도구입니다.

- 공종별 처리율 막대, 상태 분포 차트, 지연 TOP 5, 업체별 잔여 현황 시각화
- 공종·상태·업체·동 필터 및 검색 기능 포함 (외부 라이브러리 없이 로컬에서 바로 실행)

## 사용 툴

- **BIM · 도면**: Revit, Navisworks, AutoCAD
- **업무 · 자동화**: Python, Excel, Git/GitHub
