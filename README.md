# Dacon Mosquito Prediction

데이콘 "모기 비행 궤적 예측 AI 경진대회" 참여를 위한 프로젝트입니다.

- 대회 링크: https://dacon.io/competitions/official/236716/overview/description

## 프로젝트 목표

LiDAR 센서 기준의 3차원 관측 시계열을 기반으로 마지막 관측 시점 이후 80ms 시점의 모기 좌표를 예측합니다.

## 데이터 설명

본 대회의 좌표는 방 기준 절대 좌표가 아니라 LiDAR 센서 기준의 sensor-local 3차원 좌표계입니다.

- 좌표 단위: 미터(m)
- 축 방향: `x` forward, `y` left, `z` up
- 입력 시계열 컬럼: `timestep_ms`, `x`, `y`, `z`
- 정답/제출 컬럼: `id`, `x`, `y`, `z`
- 예측 대상: 마지막 관측 시점 이후 80ms 시점의 실제 모기 좌표

현재 로컬 데이터 기준으로 `train/`과 `test/`에는 각각 10,000개의 샘플 CSV가 있으며, 파일명은 `TRAIN_00001.csv`부터 `TRAIN_10000.csv`, `TEST_00001.csv`부터 `TEST_10000.csv`까지입니다.

## 배포용 데이터 구조

대회 배포 파일(`open.zip`)의 기준 구조는 다음과 같습니다.

```text
open.zip
├── train/
│   ├── TRAIN_00001.csv
│   ├── TRAIN_00002.csv
│   ├── ...
│   └── TRAIN_10000.csv
├── test/
│   ├── TEST_00001.csv
│   ├── TEST_00002.csv
│   ├── ...
│   └── TEST_10000.csv
├── train_labels.csv
└── sample_submission.csv
```

현재 저장소의 로컬 배치는 다음과 같습니다.

```text
dacon-mosquito-prediction/
├── data/
│   ├── train/
│   │   ├── TRAIN_00001.csv
│   │   ├── ...
│   │   └── TRAIN_10000.csv
│   ├── test/
│   │   ├── TEST_00001.csv
│   │   ├── ...
│   │   └── TEST_10000.csv
│   └── train_labels.csv
└── sample_submission.csv
```

`sample_submission.csv`는 배포 구조와 달리 현재 로컬 저장소에서는 프로젝트 루트에 위치합니다.

## 파일별 세부 설명

- `data/train/`: 학습용 관측 시계열 샘플 폴더입니다. 각 CSV는 하나의 모기 샘플이며 컬럼은 `timestep_ms`, `x`, `y`, `z`입니다.
- `data/test/`: 평가용 관측 시계열 샘플 폴더입니다. 구조와 컬럼은 `data/train/`과 동일합니다.
- `data/train_labels.csv`: 각 `TRAIN_xxxxx.csv`에 대응되는 정답 파일입니다. 컬럼은 `id`, `x`, `y`, `z`입니다.
- `sample_submission.csv`: 제출 양식 파일입니다. 컬럼은 `id`, `x`, `y`, `z`입니다.

## 실제 데이터 확인 결과

- `data/train/`: CSV 10,000개
- `data/test/`: CSV 10,000개
- `data/train_labels.csv`: 헤더 포함 10,001행
- `sample_submission.csv`: 헤더 포함 10,001행
- 관측 CSV 예시: `timestep_ms`가 `-400`부터 `0`까지 40ms 간격으로 기록됨

## 작업 계획

- EDA 및 데이터 스키마 점검
- PyTorch 기반 시계열 베이스라인 구성
- Intel XPU 로컬 환경과 Colab CUDA 환경을 모두 지원하는 학습 코드 작성
- 시계열 기반 피처 엔지니어링 및 모델 비교
- 앙상블 및 하이퍼파라미터 튜닝
- 제출 파일 생성 및 리더보드 검증

## 모델링 방향

기본 모델은 PyTorch 기반 시계열 모델을 우선 사용합니다. 관측 궤적이 시간 순서를 가진 3차원 좌표 시퀀스이므로, GRU/LSTM/Transformer 계열 모델을 먼저 검토합니다.

트리 기반 모델(XGBoost, LightGBM 등)을 사용할 수 없는 것은 아닙니다. 다만 트리 모델은 시계열 순서를 직접 처리하지 않으므로 마지막 위치, 속도, 가속도, 이동 거리, 축별 변화량, 최근 구간 기울기 같은 요약 피처를 별도로 만들어야 합니다. 따라서 본 프로젝트에서는 PyTorch 시계열 모델을 주력으로 두고, 트리 기반 모델은 피처 엔지니어링 기반 보조 베이스라인 또는 앙상블 후보로만 검토합니다.

## 디바이스 전략

학습 코드는 `utils.resolve_device` 유틸리티를 통해 실행 환경에 맞는 장치를 선택하도록 작성할 예정입니다.

- 로컬 Intel GPU 환경: Intel XPU 사용
- Colab GPU 환경: CUDA 사용
- GPU/XPU가 없을 때: CPU fallback

권장 선택 순서는 `xpu -> cuda -> cpu`입니다. 단, Colab에서는 Intel XPU가 없으므로 CUDA가 선택되어야 합니다.

## 실행 환경

- Python 3.12
- 주요 공통 라이브러리: pandas, numpy, scikit-learn, tqdm
- 학습 프레임워크: PyTorch

의존성 파일은 실행 환경별로 두 개로 분리할 예정입니다.

- `requirements.txt`: Colab GPU/CUDA 환경용 기본 의존성
- `requirements-xpu.txt`: 로컬 Intel XPU 환경용 의존성

모든 소스 코드와 문서는 UTF-8 인코딩을 기준으로 관리합니다. Windows에서 한글 출력이 깨질 수 있으므로 터미널 명령은 가능하면 `cmd`에서 UTF-8 코드 페이지(`chcp 65001`)를 설정한 뒤 실행합니다.

## 메모

실험 기록과 커밋 메시지는 문서로 함께 관리합니다.
