# CSV를 이용한 부분 성능 평가

전체 DB의 모든 비교쌍 대신, CSV에 지정한 이미지 쌍만 실행하는 방법입니다. CSV에는 이미지 파일명과 Genuine/Impostor 구분을 적으며, 유사도 점수와 평가 지표는 선택한 DLL을 실제로 실행한 뒤 계산합니다.

## 1. 예제 파일과 평가 범위

| 파일 | 사용하는 화면 | 내용 |
|---|---|---|
| [enrollment_selection.csv](enrollment_selection.csv) | Step 2 · 등록 이미지 선택 | `101_1.tif` 한 장을 등록 대상으로 선택 |
| [partial_pairs.csv](partial_pairs.csv) | Step 5 · 비교 규칙 선택 | Genuine 2쌍 + Impostor 2쌍, 총 4쌍 지정 |

두 파일을 같은 폴더에 내려받고, Windows에서 빌드하거나 설치한 **Fingerprint Evaluator**를 실행합니다. 예제는 기본 제공 DB `FVC2000_DB3_B`, `FVC2002_DB3_B`, `FVC2004_DB1_B` 각각에서 사용할 수 있습니다. 한 번의 평가에서는 DB 하나를 선택합니다.

예제에서 사용하는 이미지는 다음과 같습니다.

| 등록 이미지 | 비교 이미지 | 구분 | 의미 |
|---|---|---|---|
| `101_1.tif` | `101_2.tif` | Genuine | 같은 지문, 다른 촬영 이미지 |
| `101_1.tif` | `101_3.tif` | Genuine | 같은 지문, 다른 촬영 이미지 |
| `101_1.tif` | `102_1.tif` | Impostor | 다른 지문 |
| `101_1.tif` | `103_1.tif` | Impostor | 다른 지문 |

기본 DB의 `101_2.tif`에서 `101`은 지문 ID, `2`는 촬영 번호입니다. 이 예제는 부분 평가 기능을 확인하는 작은 시연용 구성으로, 결과 지표의 평가 대상도 이 4쌍입니다.

## 2. GUI 실행 순서

### Step 1 — DB 선택

**Select a fingerprint DB**에서 기본 제공 DB 하나를 선택합니다. 처음에는 `FVC2000_DB3_B`를 사용하면 됩니다.

### Step 2 — 등록 이미지 선택

1. **Multiple enrollment (Ctrl / Shift to select)**를 선택합니다.
2. 나타난 **Batch selection**의 **Rule**을 **Image list from CSV**로 바꿉니다.
3. **Browse CSV...**로 `enrollment_selection.csv`를 불러옵니다.
4. **Apply selection**을 누릅니다.
5. `101_1.tif` 한 장만 선택되었는지 확인합니다.

CSV 선택 기능은 Multiple enrollment 모드에서 제공하며, 이 모드에서도 등록 이미지를 한 장만 선택할 수 있습니다. CSV를 사용하지 않을 때는 Single enrollment에서 `101_1.tif`를 직접 선택해도 동일한 예제를 실행할 수 있습니다.

**All images**는 등록 이미지를 전체 선택하는 규칙입니다. 실제 비교쌍을 일부로 제한하는 설정은 Step 5에서 따로 합니다. 비교에 사용할 `101_2.tif`, `101_3.tif`, `102_1.tif`, `103_1.tif`는 DB에 존재하면 되며, Step 2의 등록 대상으로 선택할 필요는 없습니다.

### Step 3 — DLL 로드와 등록 템플릿 생성

1. 평가할 K-NBTC DLL을 선택합니다. 이 프로젝트의 DLL은 `FingerprintAlgorithm.dll`입니다.
2. Worker 수와 timeout을 설정합니다. 이 예제는 Worker 1개로 시작할 수 있습니다.
3. **Load selected DLL with these settings**를 누릅니다.
4. `Loaded` 표시를 확인하고 **Create enrollment templates**를 누릅니다.
5. `101_1.tif`의 템플릿 생성이 성공했는지 확인합니다.

DLL이나 Worker·timeout 설정을 바꾸면 Load를 다시 누릅니다. 등록 이미지를 바꾸면 템플릿과 비교 결과를 다시 생성해야 합니다.

### Step 4 — 비교 종류 선택

**Both**를 선택합니다. Genuine와 Impostor를 모두 실행하므로 FMR·FNMR·EER를 함께 확인할 수 있습니다. EER 표시 가능 여부는 실행 결과와 점수 분포에 따라 달라집니다.

### Step 5 — 평가할 비교쌍 선택

Genuine와 Impostor 패널에서 각각 아래 작업을 수행합니다.

1. **Comparison selection**을 **Comparison pairs from CSV**로 바꿉니다.
2. **Load pairs CSV...**를 누릅니다.
3. 양쪽 모두 **같은 `partial_pairs.csv` 파일**을 선택합니다.

`type` 열을 보고 각 패널이 해당하는 행만 읽습니다. 정상적으로 불러오면 다음 건수가 표시됩니다.

| 패널 | 예상 표시 |
|---|---|
| Genuine | `Planned pairs: 2.` |
| Impostor | `Planned pairs: 2.` |

Step 2에는 등록 이미지 목록 CSV를, Step 5에는 비교쌍 CSV를 불러와야 합니다. 두 파일의 형식은 서로 다릅니다.

### Step 6 — 선택한 비교 실행

**Run selected comparisons**를 누릅니다. 선택된 Genuine 2쌍과 Impostor 2쌍, 총 4쌍을 실행합니다.

### Step 7 — 결과 확인과 저장

1. Genuine 결과 2행과 Impostor 결과 2행을 확인합니다.
2. **Metrics and report**에서 선택된 표본의 지표를 확인합니다.
3. 필요한 지표를 선택하고 보고서를 저장합니다.
4. 저장된 `run_N/comparisons.csv`에서 비교쌍 4행과 이미지 파일명을 확인합니다. 헤더를 포함하면 5줄입니다.

같은 DB와 CSV를 다른 DLL에도 적용하면 동일한 비교쌍으로 평가할 수 있습니다. 알고리즘을 바꾼 뒤에는 DLL을 다시 Load하고 등록 템플릿을 다시 생성합니다.

위 건수는 예제가 지정하는 평가 범위입니다. 유사도 점수, 오류 여부, FMR·FNMR·EER의 실제 값은 DLL 실행 결과로 결정됩니다. Stop으로 실행을 중단한 경우에는 미완료 결과를 버리므로, 선택한 4쌍을 끝까지 실행한 부분 평가와 구분합니다.

## 3. 직접 CSV를 작성하는 방법

### 등록 이미지 목록

`enrollment_selection.csv`는 `image` 열 하나만 사용합니다.

```csv
image
101_1.tif
```

등록 이미지를 늘리려면 파일명을 한 줄씩 추가합니다. 현재 선택한 DB의 파일명을 사용하고 같은 이미지를 중복해서 적지 않습니다. 직접 선택한 등록 목록은 Step 2의 **Save selected list CSV...**로 저장할 수도 있습니다.

### 비교쌍 목록

`partial_pairs.csv`는 다음과 같습니다.

```csv
enrollment,attempt,type
101_1.tif,101_2.tif,Genuine
101_1.tif,101_3.tif,Genuine
101_1.tif,102_1.tif,Impostor
101_1.tif,103_1.tif,Impostor
```

| 열 | 작성 내용 |
|---|---|
| `enrollment` | Step 2에서 등록 대상으로 선택한 이미지 파일명 |
| `attempt` | 비교할 이미지 파일명. 현재 DB에 존재해야 함 |
| `type` | 같은 지문이면 `Genuine`, 다른 지문이면 `Impostor` |

필수 열은 `enrollment,attempt`입니다. `type`은 선택 열이지만, 이 예제처럼 한 파일을 양쪽 패널에 불러오려면 유지해야 합니다. `type`이 없으면 Genuine 전용 파일과 Impostor 전용 파일을 나누어 각 패널에 맞게 불러옵니다.

작성 규칙은 다음과 같습니다.

- UTF-8 인코딩, 쉼표 구분, `.csv` 확장자로 저장합니다. UTF-8 BOM이 있어도 읽을 수 있습니다.
- 절대 경로나 이미지 인덱스가 아닌 현재 DB의 파일명을 적습니다.
- 자기 자신 또는 픽셀이 동일한 복제 이미지끼리의 비교는 허용하지 않습니다.
- 같은 방향의 `(enrollment, attempt)` 쌍을 중복해서 적지 않습니다.
- 지문 ID를 아는 DB에서는 파일명으로 확인되는 Genuine/Impostor 구분과 `type`이 일치해야 합니다.
- CSV 비교쌍의 순서는 그대로 유지됩니다.

## 4. CSV 없이 부분 평가하기

Step 5에서 비교 규칙을 **Random images per enrollment**로 선택하고 개수와 Seed를 지정해도 일부 비교만 실행할 수 있습니다.

예를 들어 등록 이미지가 1장이고, Genuine와 Impostor 모두 개수 2·Seed 42로 설정하면 후보가 충분한 경우 Genuine 2쌍 + Impostor 2쌍을 선택합니다. 개수는 **전체 비교쌍 수가 아니라 등록 이미지 한 장당 상한**이며, 후보가 부족하면 실제 선택 건수는 더 적습니다. 같은 DB 목록·등록 이미지·설정·실행 환경에서는 같은 선택을 재현할 수 있습니다.

비교할 대상을 정확하게 고정하거나 다른 DLL에 재사용하려면 비교쌍 CSV를 사용합니다. **Selected capture numbers**나 **One image per finger (first capture)**도 비교 대상을 줄이는 방법입니다.

## 5. 불러오기가 실패할 때

| 오류 또는 현상 | 확인할 내용 |
|---|---|
| `Selection CSV needs the header: image` | Step 2에는 `image` 열의 등록 목록 파일을 사용 |
| `CSV needs enrollment,attempt columns` | Step 5에는 비교쌍 파일을 사용 |
| `Image not found in this DB` | CSV 파일명이 현재 DB의 목록과 같은지 확인 |
| `CSV enrollment must be selected` | `enrollment` 열의 이미지를 Step 2에서 선택했는지 확인 |
| `CSV pair conflicts with the known Genuine/Impostor label` | 지문 ID와 `type`이 일치하는지 확인 |
| `CSV contains a duplicate pair` | 같은 등록·비교 이미지 조합의 중복 행 제거 |
| `0 pairs` 또는 비교쌍 없음 | 현재 패널에 해당하는 `type`의 행이 있는지 확인 |

관련 설명: [GUI·지표 안내](../../src/GUI/readme.md), [프로젝트 사용 안내](../../readme.md).
