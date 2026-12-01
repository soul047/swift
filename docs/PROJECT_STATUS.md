# 프로젝트 현황

기준일: 2026-12-01

## 현재 병목

현재 가장 중요한 단계는 **충돌 초기 조건 HDF5를 사용한 실제 충돌 계산의 재실행 및 정상 시작 확인**이다.

이전 실행 로그는 다음 오류로 중단됐다.

```text
Reading ICs from file 'demo_impact_n50.hdf5'
errno = 2
No such file or directory
Error while opening file 'demo_impact_n50.hdf5'.
```

원인은 SWIFT가 실행 디렉터리에서 상대 경로 `demo_impact_n50.hdf5`를 열려고 했으나 파일이 없었던 것이다.

이후 파일을 다음 경로에서 발견했다.

```text
/home/soulm/SWIFT/examples/Planetary/DemoImpact/demo_impact_n50.hdf5
```

다음 경로로 복사했다.

```text
/home/soulm/SWIFT/examples/Planetary/DemoImpactRun2/demo_impact_n50.hdf5
```

복사본 크기는 7.7 MB이며 Python h5py로 정상적으로 열렸다. 최상위 항목은 `Header`, `PartType0`, `RuntimePars`, `Units`다. Header의 `NumPart_ThisFile`에는 118,466개 입자가 기록되어 있다.

## 완료로 보고된 작업

- 표적 행성 정착 계산
- 충돌체 정착 계산
- 충돌 초기 조건 생성 준비

정착 계산의 상세 로그/최종 파일 검증은 아직 이 프로젝트 문서에서 첨부하지 않았으므로, '사용자 완료 보고'와 '현재 파일로 재검증 완료'를 구분한다.

## 진행 중 / 미완료

- [ ] 충돌 YAML 전체 검토
- [ ] EOS 테이블 경로 확인
- [ ] HDF5 내부 입자 위치·속도·질량의 물리적 검증
- [ ] SWIFT 충돌 계산 정상 시작 확인
- [ ] 첫 HDF5 스냅샷 생성 확인
- [ ] Flask 서버 기동 오류 수정
- [ ] 뷰어 API 데이터 반환 확인
- [ ] Three.js 렌더링 및 재생 확인
- [ ] MP4 녹화 후 파일 재생 확인

## 주의할 점

- HDF5가 열리는 것은 파일 형식이 읽힌다는 뜻이지, 두 천체의 질량·속도·충돌 기하가 목표와 일치함을 완전히 입증하는 것은 아니다.
- 이전 snapshots 폴더가 비어 있었다는 진단은 파일 복사 이전 상태다. 복사 후 재실행의 결과는 별도로 검사해야 한다.
- Flask 연결 거부는 서버가 포트를 수신하지 않는 문제이며, 스냅샷 부재와는 별도의 문제다.
