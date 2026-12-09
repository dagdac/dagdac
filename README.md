# 고은채 (dagdac)

연락: koeun0503@gmail.com

멀티 에이전트 시스템과 그 주변의 검증·라우팅 로직을 주로 만듭니다.
팀 프로젝트 저장소 대부분이 비공개라, 맡았던 작업을 아래에 정리했습니다.

## 팀 프로젝트

### RISE · NewsMemory — 멀티 에이전트 기업 정보 검증 (2026 하반기)

기업 뉴스·공시에서 주장(Claim)을 뽑아 원문과 대조하고, 시간에 따른 변화를 추적하는 시스템입니다.
기자(Reporter) · 팩트체커 · 편집장 · 심의위원회 에이전트가 공통 규약으로 협업합니다.
저장소는 조직 `ohapjijol` 소속이며 비공개입니다.

| 작업 | 내용 | 규모 | 상태 |
|---|---|---|---|
| **Fact Checker v0.2** (`agent-hub` PR #2) | Reporter 출력을 원문과 대조해 Ledger 반영 / 심의위원회 / 반려 / 보류로 분기하는 규약과 결정론 규칙 구현. 테스트 16개 | +2,365줄, 13개 파일 | 병합 |
| **Perception Agent** (`newsmemory-app` PR #9) | 수집기 출력에서 기업·출처·문서 유형·정정 여부를 식별하고 Reporter로 라우팅. 판단 결과를 SQLite 원장에 기록해 중복 처리 방지 | +1,892줄 | `develop` 병합 |

- 사용 기술: Python, FastAPI, SQLite, pytest

### LIBRA — 금융 에이전트 의사결정 서비스 (2026 상반기)

여러 에이전트의 토론과 중재, 최종 판정 과정을 사용자가 따라가며 볼 수 있는 서비스의 프론트엔드를 맡았습니다.
저장소: [KW-Libra/libra-frontend](https://github.com/KW-Libra/libra-frontend) (공개)

| 작업 | 내용 | 규모 | 상태 |
|---|---|---|---|
| **Run 플로우 목업** ([PR #2](https://github.com/KW-Libra/libra-frontend/pull/2)) | FOMC 시나리오 기반 실행 화면, 단계 표시(stepper), 의사결정 이력, 결과 분기 4종과 시나리오 선택기 | +3,070줄 | 병합 |
| **Run 화면 디자인 개편** ([PR #7](https://github.com/KW-Libra/libra-frontend/pull/7)) | 전체 대화 기록·중재·최종 판정을 담은 리포트 페이지와 화면 재디자인 | +6,678줄 | 미병합 (프로젝트 종료) |

- 사용 기술: Vue, TypeScript, CSS

## 개인 작업

- **Huffman 엔트로피 코더** — canonical 코드와 비트맵 헤더를 쓰는 압축기 (C++, 비공개)
- **페이지 교체 정책 시뮬레이터** — 운영체제 과제 (C, 비공개)

## 주 사용 언어

Python · C / C++ · TypeScript
