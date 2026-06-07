**한국어** | [English](README_en.md)

> GitHub 저장소 메인 README입니다. 상세 내용은 [README_ko.md](README_ko.md) 또는 [README_en.md](README_en.md)를 참고하세요.

# 14th EDA Sports — KBO vs NPB 리그 역량 분석

KBO(한국 프로야구)와 NPB(일본 프로야구)의 **2005–2024년** 시계열 데이터를 바탕으로, 두 리그의 투·타 지표 격차, 한·일 대표팀 Elo 레이팅, 그리고 **리그 품질 지수(PCA)**와 **국가대표 Elo 변화**의 관계를 탐색한 EDA 프로젝트입니다.

---

## 프로젝트 개요

| 항목 | 내용 |
|------|------|
| **분석 기간** | 2005 – 2024 (일부 분석은 2015 – 2024) |
| **대상 리그** | KBO, NPB |
| **보조 데이터** | 한·일 국제대회 경기 (Elo 산출용) |
| **주요 방법** | EDA, 연도별 집계, Min-Max 스케일링, Elo Rating, PCA, 회귀 분석 |
| **실행 환경** | Python 3, Jupyter Notebook / Google Colab |

---

## 핵심 질문

1. **Q1.** KBO·NPB의 투·타 지표는 20년간 어떻게 변했는가?
2. **Q2.** 한·일 대표팀 Elo 레이팅은 국제대회 결과에 따라 어떻게 변동하는가?
3. **Q3.** 리그 품질 지수(PCA)와 국가대표 Elo 변화량 사이에 관계가 있는가?

---

## 디렉터리 구조

```
14th_EDA_sports/
├── Code/
│   ├── q1-1_finaldata.ipynb   # KBO 데이터 전처리 및 20년 트렌드 분석
│   ├── q1-2_finaldata.ipynb   # KBO·NPB 리그 격차(NPB−KBO) 분석
│   ├── q2_ELO.ipynb           # 한·일 대표팀 Elo 레이팅 산출
│   └── q3_FINAL.ipynb         # PCA 리그 품질 지수 + Elo 변화 상관 분석
├── Dataset/
│   ├── NPB_투구_05-24.csv     # NPB 투수 규정 이닝 데이터 (2005–2024)
│   └── NPB_타격_05-24.csv     # NPB 타자 규정 타석 데이터 (2005–2024)
├── README_ko.md
└── README_en.md
```

---

## 노트북별 설명

### Q1-1 — KBO 데이터 전처리 & 트렌드 (`q1-1_finaldata.ipynb`)

- KBO 타·투수 Excel 원본을 로드하고 연도 형식을 통일
- 타자 `ev`(타구 속도), 투수 `FAv`(구속) 등 지표 병합
- 연도별 평균 산출 후 **Min-Max 스케일링(0–1)** 적용
- 투·타 주요 지표의 20년 시계열 그래프 시각화

### Q1-2 — 리그 격차 분석 (`q1-2_finaldata.ipynb`)

- KBO·NPB 4개 데이터셋(타·투)을 연도별 평균으로 집계
- 동일 연도 **NPB − KBO** 차이(`*_diff`) 계산  
  - 양수 → NPB 우위 / 음수 → KBO 우위
- Min-Max 스케일링 후 투·타 지표별 시계열 플롯

**주요 분석 지표**

| 구분 | 지표 | 설명 |
|------|------|------|
| 투수 | K-BB%, ERA, FAv | 삼진-볼넷 지배력, 평균자책, 평균 구속 |
| 타자 | BB/K, IsoP, ev | 볼넷/삼진 비, 장타력, 타구 속도 |

**핵심 인사이트 (요약)**

- **투수력**: K-BB%, FIP- 등에서 KBO가 NPB에 근접·일부 연도 역전 → 격차 축소
- **타격력**: wRC+, ev 등에서 NPB가 최근 뚜렷한 우위 → 격차 확대
- **결론**: 투수력은 양 리그가 비슷해졌으나, 타격력(파워·득점 효율)은 NPB가 다시 앞서는 추세

### Q2 — Elo 레이팅 (`q2_ELO.ipynb`)

한·일 국제대회 경기 데이터(`한일전_데이터_정리.xlsx`)를 기반으로 Elo 레이팅을 산출합니다.

**모델 파라미터**

| 파라미터 | 값 | 설명 |
|----------|-----|------|
| 초기 레이팅 | 1500 | 팀 초기값 |
| 홈 어드밴티지 | +30 | 홈팀 보정 |
| 연도 Decay | 0.75 | 시즌 전환 시 레이팅 회귀 |

- 대회 등급(WBC, 올림픽, 프리미어12 등)별 **K-factor** 차등 적용
- 로스터 티어(A/B/C)에 따른 가중치 반영
- 결과: `elo_history.csv`, 한·일 Elo 격차 시계열 그래프

### Q3 — PCA + Elo 통합 분석 (`q3_FINAL.ipynb`)

- 6개 리그 지표(`IsoP`, `EV`, `BB/K`, `ERA`, `FAv`, `K-BB%`)로 **1차 주성분(리그 품질 지수)** 산출
- 연말 Elo 레이팅 및 **전년 대비 Elo 변화량**과 병합
- KBO·NPB 각각 **품질 지수 vs Elo 변화** 산점도 + 회귀선 시각화

---

## 데이터셋

### 저장소에 포함된 파일

| 파일 | 설명 |
|------|------|
| `Dataset/NPB_투구_05-24.csv` | NPB 규정 이닝 투수 스탯 (ERA, FIP, FAv, K-BB% 등) |
| `Dataset/NPB_타격_05-24.csv` | NPB 규정 타석 타자 스탯 (OPS, IsoP, ev, wRC+ 등) |

### 노트북 실행 시 별도 준비 필요

KBO 관련 원본 및 보조 파일은 노트북 내 경로에 따라 **로컬/Colab에 별도 배치**가 필요합니다.

- `KBO_타격_05-24_규정*.csv` / `.xlsx`
- `KBO_투구_05-24_규정*.csv` / `.xlsx`
- `KBO_타격_ev.csv`, `KBO_투구_FAv.csv`
- `한일전_데이터_정리.xlsx` (Q2)
- `elo_history.csv` (Q2 산출물, Q3 입력)

> 데이터 출처: FanGraphs, Baseball Savant, Listly 등 (수집·가공 후 분석에 사용)

---

## 실행 방법

### 1. 환경 설정

```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl jupyter
```

### 2. 노트북 실행 순서

```
q1-1 → q1-2 → q2 → q3
```

1. **Q1-1, Q1-2**: KBO·NPB Excel/CSV 경로를 본인 환경에 맞게 수정
2. **Q2**: `한일전_데이터_정리.xlsx` 경로 수정 후 실행 → `elo_history.csv` 생성
3. **Q3**: Colab 사용 시 Google Drive 마운트 후 `base_path` 수정

### 3. 경로 수정 예시

```python
# 로컬 예시
df = pd.read_csv('../Dataset/NPB_타격_05-24.csv')

# Colab 예시 (q3_FINAL.ipynb)
base_path = "/content/drive/MyDrive/your_folder/"
```

---

## 사용 라이브러리

- `pandas`, `numpy` — 데이터 처리
- `matplotlib`, `seaborn` — 시각화
- `scikit-learn` — MinMaxScaler, PCA, LinearRegression
- `openpyxl` — Excel 파일 읽기

---

## 분석 결과물 (노트북 실행 시 생성)

| 파일 | 생성 노트북 | 설명 |
|------|-------------|------|
| `elo_history.csv` | Q2 | 한·일 팀별 Elo 시계열 |
| `pca_quality_trend.png` | Q3 | 리그 품질 지수 추이 |
| `scatter_plot_with_years.png` | Q3 | 품질 지수 vs Elo 변화 산점도 |

---

## 주의사항

- 노트북 일부 셀은 **개인 로컬 경로**(`/Users/...`, Google Drive 등)를 참조합니다. 실행 전 반드시 경로를 수정하세요.
- KBO 원본 Excel 파일은 저장소에 포함되어 있지 않을 수 있습니다.
- Elo 모델 파라미터(K-factor, Decay 등)는 분석 목적에 맞게 튜닝된 값입니다.

---

## 라이선스

본 프로젝트는 교육·분석 목적으로 작성되었습니다.  
데이터의 저작권 및 이용 약관은 각 출처(FanGraphs, Baseball Savant 등)를 따릅니다.

---

## 문의

이슈(Issues) 탭을 통해 버그 제보 및 개선 제안을 남겨 주세요.
