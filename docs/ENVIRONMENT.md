# 실행 환경

## 호스트 및 셸

- 호스트 OS: Windows 11
- Linux 환경: WSL2 Ubuntu
- 사용자: `soulm`
- 호스트명: `minhoo`
- 현재 작업 셸: Ubuntu Bash

PowerShell과 Ubuntu Bash는 별도 셸이다. 다음 형식의 프롬프트는 Ubuntu Bash다.

```text
soulm@minhoo:~/SWIFT/examples/Planetary/DemoImpactRun2$
```

## 주요 경로

| 용도 | 경로 |
|---|---|
| 원본 SWIFT | `/home/soulm/SWIFT` |
| 정착용 worktree | `/home/soulm/SWIFT-settling-build` |
| 기존 충돌 예제 | `/home/soulm/SWIFT/examples/Planetary/DemoImpact` |
| 새 충돌 실행 | `/home/soulm/SWIFT/examples/Planetary/DemoImpactRun2` |
| 3D 뷰어 | `/home/soulm/SWIFT/universe_simulator` |
| EOS 테이블 | `/home/soulm/SWIFT/examples/Planetary/EoSTables` |

## 하드웨어

- CPU: Intel Core i7-8700
- GPU: NVIDIA GTX 1060
- WSL 메모리: 약 32 GB
- 충돌 계산 목표 스레드 수: 8
- FFmpeg: 설치됨

## Python 및 WoMa

이전 작업 기록에는 `woma`가 Python 가상환경에 설치되어 있었다고 남아 있다. 하지만 아래 venv 후보 경로의 활성화 스크립트가 2026-11-30에 존재하지 않는다는 오류가 발생했다.

```text
/home/soulm/SWIFT/examples/Planetary/DemoImpact/.venv/bin/activate
```

따라서 WoMa가 설치된 기존 환경이 어디인지, 현재 사용하는 Python에서 import 가능한지, 어떤 버전인지 아직 확인되지 않았다.

반드시 확인할 항목:
- 실제 Python 실행 파일 경로
- 실제 가상환경 경로
- `python -m pip show woma` 결과
- `import woma` 성공 여부
- WoMa 버전 및 패키지 설치 위치
- WoMa가 필요로 하는 EOS 데이터와 경로
- WoMa를 사용한 초기 조건 생성 스크립트 및 출력 파일의 provenance
- Flask, h5py, numpy, scipy 버전

## 뷰어 서버

- 프레임워크: Flask + Three.js
- 기본 포트: 8765
- 스냅샷 폴더는 환경변수 `SWIFT_SNAPSHOT_DIR`로 지정할 수 있도록 기존 앱에 설정되어 있다고 이전 코드 확인 기록에 남아 있음.
- 앱 시작 방식과 실제 서버 리스닝 상태를 재검증해야 한다.


## 시스템 Python 진단 — 2026-12-01

사용자가 실행한 검사에서:

| 패키지 | 시스템 Python 3.14.4 |
|---|---|
| woma | 찾을 수 없음 |
| seagen | 찾을 수 없음 |
| numpy | 2.3.5 |
| numba | 찾을 수 없음 |
| h5py | 3.15.1 |
| scipy | 찾을 수 없음 |

Python executable: `/usr/bin/python3`.

이 결과는 시스템 Python에 대한 검사다. 다른 가상환경에 설치되어 있을 가능성과 별도 venv 검색 결과는 아직 확정하지 않는다. Python 3.14를 곧바로 버릴 필요는 없으며, WoMa 및 SEAGen의 현재 패키지 조합을 전용 venv에서 시험하고 프로젝트 스크립트로 검증한다.
