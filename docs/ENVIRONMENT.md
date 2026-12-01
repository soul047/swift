# 실행 환경

## 호스트 및 셸
- 호스트 OS: Windows 11
- Linux: WSL2 Ubuntu
- 사용자/호스트: soulm@minhoo
- 실제 작업 셸: Ubuntu Bash (PowerShell 아님)

## 주요 경로
| 용도 | 경로 |
|---|---|
| 원본 SWIFT | /home/soulm/SWIFT |
| settling worktree | /home/soulm/SWIFT-settling-build |
| 정착/초기조건 작업 | /home/soulm/SWIFT-settling-build/examples/Planetary/DemoImpactInitCond |
| 기존 충돌 예제 | /home/soulm/SWIFT/examples/Planetary/DemoImpact |
| 새 충돌 실행 | /home/soulm/SWIFT/examples/Planetary/DemoImpactRun2 |
| 뷰어 | /home/soulm/SWIFT/universe_simulator |
| EOS 테이블 | /home/soulm/SWIFT/examples/Planetary/EoSTables |

## 하드웨어
- CPU: Intel Core i7-8700
- GPU: NVIDIA GTX 1060
- WSL 메모리: 약 32 GB
- 충돌 계산 목표 스레드: 8
- FFmpeg: 설치됨

## Python 및 .venv

.venv는 프로젝트별 Python 가상환경 디렉터리이며 시스템 Python과 별개다. 따라서 /usr/bin/python3 검사 결과를 .venv에 적용하지 않는다.

이전 기록상 venv 후보:
 /home/soulm/SWIFT/examples/Planetary/DemoImpact/.venv

2026-11-30에 이 정확한 경로의 bin/activate를 실행했을 때 파일 없음 오류가 났다. 이는 해당 경로의 현재 상태를 재검증해야 한다는 뜻이며, 다른 venv가 없다는 증거는 아니다.

2026-12-01 시스템 Python 검사:
- /usr/bin/python3, Python 3.14.4
- woma / seagen / numba / scipy: 시스템 Python에서 없음
- NumPy 2.3.5
- h5py 3.15.1

다음 단계는 /home/soulm 아래의 pyvenv.cfg 파일과 .venv/bin/python을 검색하고 각 venv Python으로 WoMa 및 종속성을 직접 검사하는 것이다. 기존 venv는 삭제·덮어쓰기하지 않는다.

## SWIFT 빌드 구분
- settling: /home/soulm/SWIFT-settling-build, planetary fixed entropy 활성화.
- impact: /home/soulm/SWIFT, planetary fixed entropy 비활성화.
- planetary hydro/EOS configure 옵션과 실제 바이너리 설정은 검증 필요.

## 뷰어
- Flask + Three.js
- 기본 포트 8765
- snapshots 디렉터리는 실제 충돌 출력 위치로 지정해야 함.
- 이전 연결 거부 문제는 스냅샷 유무와 별도로 서버 프로세스 및 포트 상태를 확인한다.


## 읽기 전용 venv 진단 스크립트

저장소의 scripts/diagnose_python_envs.sh는 /home/soulm 아래 pyvenv.cfg를 찾아 각 가상환경의 bin/python 또는 bin/python3로 패키지 존재 여부와 버전을 출력한다. 환경을 활성화하거나 수정·삭제·생성하지 않는다.

실행:
```bash
cd /home/soulm/SWIFT
bash scripts/diagnose_python_envs.sh
```

이 스크립트가 검색한 가상환경 각각의 결과를 보고 기존 .venv를 재사용할지 결정한다.
