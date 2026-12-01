# SWIFT 행성 충돌 시뮬레이션 프로젝트

이 저장소는 SWIFT를 이용한 **중력 + SPH 기반 원시지구(proto-Earth)와 테이아(Theia)의 거대 충돌 시뮬레이션** 진행 상황, 재현 절차, 실행 실패 및 재실행 기록을 관리합니다.

## 최종 목표

1. WoMa를 포함한 물성·초기조건 생성 환경을 검증한다.
2. 정착(settling)된 원시지구와 테이아의 초기 조건을 검증한다.
3. SWIFT로 원시지구와 테이아의 실제 거대 충돌을 계산한다.
4. 충돌 과정의 HDF5 스냅샷을 생성하고 검사한다.
5. 기존 Three.js 기반 3D 뷰어에서 실제 입자 데이터를 재생한다.
6. 결과를 MP4 영상으로 출력한다.

## 현재 작업 환경

| 항목 | 값 |
|---|---|
| OS | Windows 11 + WSL2 Ubuntu |
| 셸 | Ubuntu Bash (PowerShell 아님) |
| WSL 사용자 / 호스트 | soulm / minhoo |
| SWIFT 버전 | 2026.04 |
| 원본 SWIFT 소스 | `/home/soulm/SWIFT` |
| 정착 계산용 worktree | `/home/soulm/SWIFT-settling-build` |
| 기존 3D 뷰어 | `/home/soulm/SWIFT/universe_simulator` |
| 새 충돌 실행 폴더 | `/home/soulm/SWIFT/examples/Planetary/DemoImpactRun2` |
| CPU | Intel Core i7-8700 |
| GPU | NVIDIA GTX 1060 |
| 권장 실행 스레드 | 8 |

### 빌드 역할 구분

- `/home/soulm/SWIFT-settling-build`: planetary fixed entropy 활성화. 원시지구·테이아의 내부 정착 계산용.
- `/home/soulm/SWIFT`: planetary fixed entropy 비활성화. 거대 충돌 계산용.

두 빌드는 목적이 다르므로 바이너리나 설정을 서로 덮어쓰지 않는다.

## 물리 시뮬레이션 설정

| 항목 | 목표 |
|---|---:|
| 표적 천체 | 원시지구(proto-Earth) |
| 충돌 천체 | 테이아(Theia) |
| 원시지구 질량 | 0.887 지구 질량 |
| 테이아 질량 | 0.133 지구 질량 |
| 충돌 각도 | 45도 |
| 상대 속도 | 상호 탈출 속도 |
| 시작 시점 | 최초 접촉 약 1시간 전 |
| 명목 해상도 | n50 (약 10^5 입자 규모) |

주의: 현재 결합 초기 조건 HDF5의 Header에는 **118,466개 입자**가 기록되어 있다. 명목 해상도 표기와 실제 파일의 입자 수는 별도로 기록하며, 이 해상도를 수렴된 고해상도 과학 모델로 간주하지 않는다.

## WoMa 의존성 상태

이전 작업 기록에는 Python 가상환경에 `woma`가 설치되어 있었다고 남아 있다. 그러나 2026-11-30에 알려진 가상환경 후보 경로의 `bin/activate`가 존재하지 않는다는 오류가 발생했다. 따라서 현재 충돌 작업에서 사용하는 Python 환경에 WoMa가 설치·사용 가능한지는 **미검증**이다.

WoMa는 원시지구와 테이아의 행성 구조 및 SPH 초기 조건 생성 경로에서 사용되는 핵심 Python 의존성으로 관리한다. 설치 여부뿐 아니라 실제 import, 버전, 설치 위치, 사용한 EOS와 초기 조건 생성 스크립트까지 확인한다. 자세한 내용은 `docs/DEPENDENCIES.md`와 GitHub Issue #9를 참고한다.

## 현재 상태 — 2026-12-01

| 작업 | 상태 | 확인 근거 |
|---|---|---|
| 원시지구 정착 | 완료로 보고됨 | 사용자가 표적 행성 정착 계산 완료를 확인 |
| 테이아 정착 | 완료로 보고됨 | 사용자가 충돌체 정착 계산 완료를 확인 |
| WoMa 설치 | 과거 설치 기록 있음 / 현재 환경 미검증 | 이전 가상환경에 설치되었다는 기록과 activate 경로 오류가 함께 존재 |
| 충돌 초기 조건 파일 찾기 | 완료 | 기존 DemoImpact 폴더에서 파일 발견 |
| 초기 조건 복사 | 완료 | DemoImpactRun2로 복사됨, 7.7 MB |
| HDF5 파일 열기 검사 | 성공 | Header, PartType0, RuntimePars, Units 확인 |
| 입력 누락 문제 | 수정됨 | 실행 폴더에 입력 파일이 없었던 것이 이전 실패 원인 |
| 충돌 YAML / EOS 검증 | 미완료 | 전체 YAML 및 테이블 경로 확인 필요 |
| 실제 충돌 재실행 | 미검증 | 입력 복사 이후 실행 로그 확인 필요 |
| 충돌 스냅샷 | 미생성 확인 상태 | 이전 진단에서 snapshots 내 HDF5 0개 |
| Flask 서버 | 미해결 | 이전에 8765 포트 미수신 및 ERR_CONNECTION_REFUSED |
| 3D 재생 | 대기 | 충돌 스냅샷 검증 후 수행 |
| MP4 제작 | 대기 | 뷰어 재생 검증 후 수행 |

## 주요 경로와 파일

- 정착 디렉터리: `/home/soulm/SWIFT-settling-build/examples/Planetary/DemoImpactInitCond`
- 기존 충돌 예제: `/home/soulm/SWIFT/examples/Planetary/DemoImpact`
- 새 충돌 실행 디렉터리: `/home/soulm/SWIFT/examples/Planetary/DemoImpactRun2`
- 초기 조건 원본: `/home/soulm/SWIFT/examples/Planetary/DemoImpact/demo_impact_n50.hdf5`
- 초기 조건 복사본: `/home/soulm/SWIFT/examples/Planetary/DemoImpactRun2/demo_impact_n50.hdf5`
- 충돌 YAML: `DemoImpactRun2/demo_impact_n50.yml`
- 이전 충돌 로그: `DemoImpactRun2/output_impact_n50.txt`
- 3D 뷰어: `/home/soulm/SWIFT/universe_simulator`

## 작업 규칙

1. 충돌 실행 전에 입력 HDF5의 존재, 크기, 읽기 가능 여부를 확인한다.
2. 장시간 계산을 다시 실행하기 전 YAML, 로그, 기존 스냅샷을 확인한다.
3. 기존 소스 트리의 사용자 변경사항, 백업 스크립트, `universe_simulator/`를 보존한다.
4. 각 실행은 구분 가능한 로그 파일과 실행 기록을 남긴다.
5. 정착 계산과 충돌 계산은 별도 작업으로 추적한다.
6. 로그와 결과 파일로 확인된 단계만 완료 처리한다.
7. 이전 실행을 반복할 때는 실패 원인과 변경점을 기록한다.
8. 대용량 HDF5 결과는 Git에 무조건 커밋하지 않는다. Git에는 코드, 설정, 문서, 메타데이터를 우선 저장하고 결과 데이터는 별도 저장 방식을 검토한다.
9. GitHub 토큰, 비밀번호, 개인 인증 정보는 저장소에 올리지 않는다.

## 티켓 운영

GitHub Issues를 작업 티켓으로 사용한다. 각 티켓은 목표, 선행 조건, 실행 방법, 완료 기준, 결과/로그를 기록한다. 전체 진행 상황은 `docs/PROJECT_STATUS.md`, 실행 내역은 `docs/EXECUTION_LOG.md`에서 관리한다.

## 현재 우선순위

**WoMa와 Python 환경 검증 → 초기 조건의 원시지구·테이아 물리량 검증 → 충돌 YAML 및 EOS 검증 → 실제 거대 충돌 계산** 순서로 진행한다.
