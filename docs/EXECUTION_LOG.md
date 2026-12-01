# 실행 기록 및 재실행 장부

이 문서는 계산을 반복한 이유, 당시 상태, 변경 사항을 기록한다. 확인되지 않은 성공은 성공으로 기록하지 않는다.

## E-001 — 원시지구 정착

- 상태: 사용자 완료 보고
- 작업 폴더: `/home/soulm/SWIFT-settling-build/examples/Planetary/DemoImpactInitCond`
- 목적: 테이아와 충돌하기 전 원시지구 내부 구조를 정착 계산
- 검증 자료: 완료 로그/스냅샷의 현재 문서 첨부는 없음

## E-002 — 테이아 정착

- 상태: 사용자 완료 보고
- 작업 폴더: 위와 동일한 정착 작업 영역
- 목적: 원시지구와 충돌할 테이아 내부 구조를 정착 계산
- 검증 자료: 완료 로그/스냅샷의 현재 문서 첨부는 없음

## E-003 — 충돌 초기 조건 생성

- 상태: 사용자가 초기 조건 준비 완료 보고
- 기대 파일: `demo_impact_n50.hdf5`
- 나중에 확인된 원본 위치: `/home/soulm/SWIFT/examples/Planetary/DemoImpact/demo_impact_n50.hdf5`
- WoMa 기록: 이전 메모에는 `woma`가 Python venv에 설치되었다고 남아 있으나 현재 실행 가능한 환경과 버전은 검증되지 않음.

## E-004 — 첫 충돌 실행 시도

- 실행 폴더: `/home/soulm/SWIFT/examples/Planetary/DemoImpactRun2`
- YAML: `demo_impact_n50.yml`
- 입력 파일 설정: `demo_impact_n50.hdf5`
- 결과: 실패
- 로그 핵심 오류: `errno = 2`, `No such file or directory`
- 원인: 상대경로 입력 파일이 실행 폴더에 존재하지 않았음
- 결과: 충돌 계산은 입력 파일을 읽는 단계에서 중단. 정상 충돌 계산으로 간주하지 않음.

## E-005 — 입력 HDF5 복사 및 검사

- 원본: `/home/soulm/SWIFT/examples/Planetary/DemoImpact/demo_impact_n50.hdf5`
- 대상: `/home/soulm/SWIFT/examples/Planetary/DemoImpactRun2/demo_impact_n50.hdf5`
- 복사 결과: 성공, 7.7 MB
- h5py 검사: 성공
- 확인 그룹: `Header`, `PartType0`, `RuntimePars`, `Units`
- Header 입자 수: 118,466
- 주의: 이 검사는 파일 구조 검증이며 물리적 초기 조건 전체 검증은 아님.

## E-006 — Python venv 경로 확인 시도

- 실행한 활성화 경로: `/home/soulm/SWIFT/examples/Planetary/DemoImpact/.venv/bin/activate`
- 결과: 해당 경로 없음
- 참고: 같은 명령 묶음의 시스템 Python에서는 h5py import 및 HDF5 열기가 성공함.
- WoMa 상태: 과거 설치 기록은 있으나 이 환경이 확인되지 않아 현재 import/버전/실행 가능 여부는 미확정.
- 후속 조치: 실제 venv 위치를 찾고 `woma`, Flask, h5py, numpy, scipy를 확인.

## E-007 — Flask 뷰어 연결 실패 (과거)

- 대상 앱: `/home/soulm/SWIFT/universe_simulator`
- 포트: 8765
- 관찰: 포트 미수신, Flask 프로세스 없음, 브라우저 ERR_CONNECTION_REFUSED
- 상태: 미해결
- 주의: 이는 HDF5 입력 누락과 별개의 서버 기동 문제임.

## 재실행 정책

충돌 계산을 다시 시작하기 전 반드시 다음을 기록한다.

- 실행 ID
- 시작 시각
- 사용 바이너리의 절대 경로 및 빌드 옵션
- YAML 파일의 Git commit 또는 SHA256
- 초기 조건 HDF5 경로 및 SHA256
- WoMa/Python 버전과 초기 조건 생성 provenance
- 출력 디렉터리
- 로그 파일명
- 종료 코드
- 생성된 스냅샷 수와 파일 크기

이전 출력 폴더나 원본 HDF5를 덮어쓰지 않고 새 실행 폴더/고유 로그를 사용한다.
