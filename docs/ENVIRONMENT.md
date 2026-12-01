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

## Python

이전에 알려진 venv 후보 경로는 다음과 같다.

```text
/home/soulm/SWIFT/examples/Planetary/DemoImpact/.venv
```

그러나 2026-11-30 실행 시 이 경로의 `bin/activate`가 존재하지 않는다는 오류가 발생했다. 따라서 이 경로는 검증 완료로 간주하지 않는다.

검증할 항목:
- 실제 venv 위치
- Flask 설치 여부
- h5py / numpy 설치 여부
- 현재 `python3`가 어떤 환경의 실행 파일인지

## 뷰어 서버

- 프레임워크: Flask + Three.js
- 기본 포트: 8765
- 스냅샷 폴더는 환경변수 `SWIFT_SNAPSHOT_DIR`로 지정할 수 있도록 기존 앱에 설정되어 있다고 이전 코드 확인 기록에 남아 있음.
- 앱 시작 방식과 실제 서버 리스닝 상태를 재검증해야 함.
