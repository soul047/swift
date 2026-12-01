# 프로젝트 현황

기준일: 2026-12-01

## 프로젝트 목표

SWIFT를 사용해 **원시지구(proto-Earth)와 테이아(Theia)의 거대 충돌**을 중력 + SPH로 계산하고, HDF5 스냅샷을 3D 뷰어에서 재생한 뒤 MP4로 제작한다.

## 현재 병목

현재 작업은 WoMa/Python 실행 환경의 실제 상태를 확인하고, 충돌 초기 조건의 물리량 및 YAML/EOS 경로를 검증하는 단계다. 이 검증이 끝나기 전에는 장시간 충돌 계산을 재실행하지 않는다.

이전 충돌 실행은 다음 오류로 입력 단계에서 중단됐다.

```text
Reading ICs from file 'demo_impact_n50.hdf5'
errno = 2
No such file or directory
Error while opening file 'demo_impact_n50.hdf5'.
```

원인은 실행 폴더에 상대경로 입력 파일이 없었던 것이다. 이후 아래 파일을 발견하고 새 실행 폴더에 복사했다.

- 원본: `/home/soulm/SWIFT/examples/Planetary/DemoImpact/demo_impact_n50.hdf5`
- 복사본: `/home/soulm/SWIFT/examples/Planetary/DemoImpactRun2/demo_impact_n50.hdf5`

복사본 크기는 7.7 MB이며 h5py로 정상적으로 열렸다. 최상위 항목은 `Header`, `PartType0`, `RuntimePars`, `Units`이고 Header의 `NumPart_ThisFile`에는 118,466개 입자가 기록되어 있다.

## 물리 조건

| 천체/항목 | 목표 |
|---|---:|
| 원시지구(proto-Earth) | 0.887 지구 질량 |
| 테이아(Theia) | 0.133 지구 질량 |
| 충돌각 | 45도 |
| 상대속도 | 상호 탈출 속도 |
| 시작 시점 | 최초 접촉 약 1시간 전 |
| 명목 해상도 | n50 |

## 완료로 보고된 작업

- 원시지구 정착 계산 — 사용자 완료 보고
- 테이아 정착 계산 — 사용자 완료 보고
- 충돌 초기 조건 생성 준비 — 사용자 완료 보고
- 초기 조건 HDF5 파일 발견·복사 및 파일 열기 검사 — 현재 대화에서 검증

## 미검증 / 미완료

- [ ] 현재 Python 환경의 WoMa 설치 여부·버전·import 검증 (과거 설치 기록은 있으나 venv 경로 오류가 있어 미확정)
- [ ] WoMa 및 EOS로 원시지구·테이아 초기 구조를 생성한 스크립트와 파라미터 provenance 확인
- [ ] HDF5 내부 입자 위치·속도·질량으로 원시지구와 테이아 물리량 검증
- [ ] 충돌 YAML 전체 검토
- [ ] EOS 테이블 경로 확인
- [ ] SWIFT 충돌 계산 정상 시작 확인
- [ ] 첫 HDF5 스냅샷 생성 확인
- [ ] Flask 서버 기동 오류 수정
- [ ] 뷰어 API 데이터 반환 확인
- [ ] Three.js 렌더링 및 재생 확인
- [ ] MP4 녹화 후 파일 재생 확인

## 주의할 점

- HDF5가 열리는 것은 파일 형식이 읽힌다는 뜻이지, 두 천체의 질량·속도·충돌 기하가 목표와 일치함을 완전히 입증하는 것은 아니다.
- HDF5의 입자 수 118,466은 실제 확인값이다. 명목 n50 설정과 혼동하지 않는다.
- WoMa가 과거 설치되었다는 기록과 현재 가상환경 경로의 activate 실패를 모두 보존한다. 현재 실행 환경에서 재확인하기 전에는 설치 완료로 표시하지 않는다.
- 이전 snapshots 폴더가 비어 있었다는 진단은 입력 복사 이전 상태다. 파일 복사 후 실제 충돌 재실행 결과는 아직 확인하지 않았다.
- Flask 연결 거부는 서버가 포트를 수신하지 않는 문제이며 스냅샷 부재와 별개다.


## Python / WoMa 추가 진단 — 2026-12-01

시스템 Python은 `/usr/bin/python3`, Python 3.14.4다. 해당 인터프리터에서 `woma`, `seagen`, `numba`, `scipy`는 발견되지 않았다. `numpy 2.3.5`, `h5py 3.15.1`은 시스템 경로에서 발견됐다.

이는 시스템 Python의 상태이며 다른 venv까지 설치되어 있지 않다는 뜻은 아니다. 가상환경 검색 출력은 아직 공유되지 않았으므로, 먼저 그 결과를 받아 기존 환경을 재사용할 수 있는지 판단한다.

SWIFT 공식 Planetary Initial Conditions 문서가 WoMa와 SEAGen을 사용 도구로 안내하므로 WoMa 의존성 검증을 충돌 전 필수 작업으로 유지한다.
