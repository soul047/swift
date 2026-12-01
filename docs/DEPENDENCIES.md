# 의존성 관리 — WoMa 및 Python 패키지

## WoMa 상태

프로젝트 이전 기록에는 Python 가상환경에 `woma`가 설치되었다고 남아 있다. 그러나 현재 확인된 가상환경 후보 경로 `/home/soulm/SWIFT/examples/Planetary/DemoImpact/.venv/bin/activate`는 존재하지 않는다는 오류가 발생했다.

따라서 현재 사용하는 Python 환경에서 WoMa가 설치되어 있고 실행 가능한지는 **확인되지 않았다**. 설치 여부를 추측해 완료 처리하지 않는다.

## WoMa가 필요한 이유

SWIFT 행성 초기 조건 문서는 WoMa와 SEAGen을 행성 프로파일 생성, 행성 내부 구조 계산, SPH 입자 배치 및 충돌체 초기 위치·속도 설정에 사용하는 도구로 안내한다. WoMa는 정수압 평형을 푸는 행성 모델을 만들고, 그 프로파일에 맞는 SPH 초기 조건 입자를 생성한다. 이 프로젝트의 원시지구(proto-Earth)와 테이아(Theia) 초기 구조를 재현하기 위해 설치·버전·EOS 연결·스크립트 사용 여부를 확인해야 한다.

공식 참고자료:
- SWIFT Initial Conditions: https://swift.strw.leidenuniv.nl/docs/Planetary/initial_conditions.html
- SWIFT Planetary Simulations: https://swift.strw.leidenuniv.nl/docs/Planetary/index.html
- WoMa 소스 및 예제: https://github.com/srbonilla/WoMa
- PyPI 패키지: https://pypi.org/project/woma/

## 필수 검증

- [ ] 현재 Python 실행 파일과 prefix 확인
- [ ] `python -m pip show woma` 결과 확인
- [ ] `import woma` 성공 여부 확인
- [ ] WoMa 버전 및 패키지 설치 위치 기록
- [ ] `seagen`, `numpy`, `numba`, `h5py` 등 실제 필요한 종속성도 같은 Python 환경에서 확인
- [ ] 프로젝트 초기 조건 생성 스크립트에서 실제 WoMa 호출 여부 확인
- [ ] WoMa가 사용하는 EOS 파일/데이터 경로 확인
- [ ] 원시지구 및 테이아 생성 파라미터 보존
- [ ] 생성된 HDF5와 생성 스크립트·로그·버전의 연결 관계 기록

## 설치 정책

WoMa가 현재 실행 환경에 없다면 기존 프로젝트가 사용하는 Python 버전과 의존성 요구사항을 먼저 확인한 후 설치한다. SWIFT의 행성 초기 조건 문서와 WoMa 패키지 요구사항을 기준으로 WoMa와 필요한 SEAGen/수치 계산 라이브러리 호환성을 확인한다. 시스템 Python에 무작정 설치하지 않는다. 기존 SWIFT 소스 트리나 다른 가상환경을 손상시키지 않도록 전용 venv 또는 이미 프로젝트에서 쓰는 검증된 환경을 선택한다.

설치 후 단순 import만으로 완료 처리하지 않는다. 초기 조건 생성 스크립트가 필요한 EOS와 함께 실행되는지 검증한다.

## 재현 정보 기록

각 초기 조건 생성 작업에 다음을 기록한다.

- WoMa 버전
- Python 버전 및 가상환경 경로
- EOS 모델/파일 이름과 버전
- 원시지구 질량·조성·열역학 초기 상태
- 테이아 질량·조성·열역학 초기 상태
- 입자 수 및 입자 배치 파라미터
- 사용한 생성 스크립트의 Git commit/SHA256
- 출력 HDF5의 SHA256


## 진단 결과 — 2026-12-01

사용자가 실행한 시스템 Python 진단 결과:

- Python: `/usr/bin/python3`
- Python 버전: 3.14.4
- `woma`: 현재 시스템 Python에서 찾을 수 없음
- `seagen`: 현재 시스템 Python에서 찾을 수 없음
- `numba`: 현재 시스템 Python에서 찾을 수 없음
- `scipy`: 현재 시스템 Python에서 찾을 수 없음
- `numpy`: 2.3.5, `/usr/lib/python3/dist-packages/numpy`
- `h5py`: 3.15.1, `/usr/lib/python3/dist-packages/h5py`

가상환경 검색 명령의 마지막 출력은 사용자 메시지에 포함되지 않았다. 따라서 별도 venv가 존재하는지 여부는 아직 미확정이다.

### 기술 참고

SWIFT 공식 문서는 행성 초기 조건 생성 도구로 WoMa와 SEAGen을 명시한다. PyPI의 WoMa 설명은 WoMa가 행성의 정수압 평형 프로파일을 만들고 그 프로파일에 맞는 SPH 입자 초기 조건을 생성하며, 의존성으로 SEAGen, NumPy, Numba, h5py를 든다. 현재 PyPI 메타데이터는 Python >=3.8을 요구한다. Numba 공식 지원표의 최신 계열은 Python 3.14 지원을 명시한다. 따라서 Python 3.14 자체가 즉시 배제되는 것은 아니지만, 이 프로젝트 스크립트와 종속성 조합의 실제 설치·실행 테스트가 필요하다.

- SWIFT Initial Conditions: https://swift.strw.leidenuniv.nl/docs/Planetary/initial_conditions.html
- WoMa PyPI: https://pypi.org/project/woma/
- Numba support matrix: https://numba.readthedocs.io/en/stable/user/installing.html
