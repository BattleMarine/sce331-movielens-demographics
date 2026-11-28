# 인구통계 정보(성별·연령·직업) 반영에 따른 영화 추천 시스템의 성능 개선 여부: MovieLens 100K와 1M 비교 분석

**Empirical Evaluation of Demographic Signals (Gender, Age, Occupation) in Movie Recommender Systems across Scale, History Length, and Subgroup Fairness**

- **Course:** Ajou University SCE331 Data Mining (2026학년도 2학기)
- **Repository:** https://github.com/BattleMarine/sce331-movielens-demographics

---

## Overview

협업 필터링 기반 추천 시스템은 효용 행렬의 극심한 희소성(93.7% ~ 95.7%)과 신규 사용자 콜드 스타트(Cold-Start) 문제에 취약하며, 이를 보완하기 위해 사용자 인구통계 정보(성별·연령·직업)를 사전 정보(Prior)로 결합하는 하이브리드 전략이 널리 제안되어 왔습니다. 본 연구는 **MovieLens 100K**(943명 / 1,682편 / 100,000건)와 10배 규모인 **MovieLens 1M**(6,040명 / 평가 영화 3,706편 / 1,000,209건)을 대상으로 성별(`Gender`), 연령(`Age`), 직업(`Occupation`)의 $2^3 = 8$개 조합이 평점 예측 정확도(RMSE, MAE)와 상위 10개 순위 추천 성능(HitRate@10, Recall@10, NDCG@10)을 실제로 개선하는지 체계적으로 검증합니다.

### 4대 연구 질문 (Research Questions)
- **RQ1 (전반적 성능 개선 여부):** 성별·연령·직업 정보의 추가는 평점 이력만 사용한 기준(`Rating Only`) 대비 평점 정확도와 Top-10 순위 추천 성능을 통계적으로 유의하게 개선하는가?
- **RQ2 (이력 길이 의존성 및 상대적 효용):** 과거 평점 이력 길이($H \in \{0, 5, 10, 20, 50\}$)가 증가할수록 인구통계 기여도는 어떻게 감쇠하며, 실제 개인 평점 5개를 확보할 때의 성능 향상 대비 상대적 크기는 어느 정도인가?
- **RQ3 (변수별 주효과 및 규모 확장 재현성):** 연령·성별·직업 중 순수 주효과(Factorial Main Effect)가 가장 큰 변수는 무엇이며, 데이터 규모를 100K에서 1M으로 확장할 때(21개 직업군 표본 안정화 포함) 결과가 일관되게 재현·강화되는가?
- **RQ4 (비지도 취향 구조 및 집단 공정성):** 추천 학습과 분리된 비지도 마이닝(Apriori, K-Means)으로 본 순수 장르 취향 구조는 인구통계 집단과 얼마나 일치하며, 인구통계 결합이 소수 집단에 불공정한 오차 편차를 초래하지 않는가?

### 핵심 발견 요약 (“조건부 긍정 및 실무적 신중론”)
- **규모에 따른 정반대 결과 (Table 5–6):** 전체 175개 비교 조건(`all_eligible`, 95% Paired User Bootstrap CI) 중 **1M**에서는 RMSE **103건(58.9%)**, NDCG@10 **152건(86.9%)**이 유의하게 개선되었고 `Age+Gender`가 5개 모델 × 5개 이력 구간 **25개 셀 전체에서 예외 없이 최저 RMSE**를 기록했습니다. 반면 소표본인 **100K**에서는 유의한 RMSE 개선이 **0건**이었고 `Regularized MF`는 전 구간에서 유의하게 악화되었습니다.
- **절대적 소규모성 (Table 11):** 1M에서 관찰된 최대 콜드 스타트 RMSE 개선폭(`-0.0044`, `-0.43%`)조차 실제 개인 평점 5개 확보($H=0 \to 5$) 시의 오차 감소폭(`-0.0410 ~ -0.0568`) 대비 **1/9 ~ 1/15 수준**에 불과합니다.
- **직업 변수의 다중공선성 및 과적합 (Table 10):** 1M 평점 오차는 `Age`, Top-10 순위는 `Gender`가 1순위 주효과를 보인 반면, 21개 `Occupation` 범주는 연령과의 다중공선성으로 인해 1M에서도 RMSE를 유의하게 악화시켰습니다(연령 정보가 부재한 경우에만 제한적 대리변수로 작동).
- **결합 아키텍처별 집단 공정성 차이 (Table 12):** 1M `H=0`, `Age+Gender` 기준 다수 집단(남성 71.7%, 18–34세 53.0%)이 지배하는 직접 결합 `DemoMF`(2 epoch 조기 종료)는 여성(`+0.0022`, NDCG `-0.0101`), 35세 이상 중장년층(`+0.0031 ~ +0.0119`), 최소 직업군 `farmer`(`+0.0142`)의 품질을 하락시킨 반면, 영화별 독립 Ridge 후처리 보정은 여성(`-0.0063`)과 7개 전 연령층의 RMSE를 고르게 개선했습니다.
- **낮은 비지도 취향 분리도 (Table 13):** K-Means Silhouette(`0.0490 ~ 0.0678`)과 Apriori 최대 Lift(`1M 1.3974`)는 집단 차이보다 개인 취향 분산이 압도적임을 독립적으로 뒷받침합니다.

---

## Repository layout

### 현재 저장소 구조
```text
.
├── README.md                                                        # 프로젝트 개요 및 재현 가이드 (본 문서)
├── .gitignore                                                       # 대용량 원본 데이터(datasets/, *.zip), PDF, 로그 제외 규칙
├── SCE331_MovieLens_100K_Age_Gender_Occupation_Colab.ipynb         # Step 1: MovieLens 100K 전체 실험·시각화·탐색 노트북 (CPU 약 3.5분)
└── SCE331_MovieLens_1M_Age_Gender_Occupation_Colab.ipynb           # Step 2: MovieLens 1M 대용량 최적화 실험·시각화·탐색 노트북 (CPU 약 21.3분)
```

### Git에 포함하지 않은 파일 및 생성 산출물
- **원본 데이터 (`datasets/`, `*.zip`):** GroupLens 라이선스의 무단 재배포 금지 조항 및 파일 크기 관리 정책에 따라 `.gitignore`로 제외되어 있습니다. 노트북 실행 시 공식 URL에서 자동 다운로드되며, 로컬 ZIP 경로(`LOCAL_ZIP_PATH`) 지정도 지원합니다.
- **실행 산출물 (`ml100k_demographic_occupation_results/`, `ml1m_demographic_occupation_results/`):** 노트북 실행 시 타임스탬프 폴더(`YYYYMMDD_HHMMSS/`) 아래에 CSV, PNG, `experiment_config.json`, `README.txt` 및 전체 결과 `.zip` 아카이브가 생성됩니다.

---

## Environment/setup

보고서(Table 4)에 기재된 모든 수치는 아래의 검증된 CPU 단일 세션 환경에서 재현되었습니다. Google Colab과 로컬 Python/Jupyter 환경 모두 지원하며 CUDA GPU가 있으면 자동으로 활용합니다.

### 검증된 소프트웨어 및 실행 환경 (`experiment_config.json` 기준)
- **Python:** `3.13.18`
- **Core Packages:** `numpy==2.4.6`, `pandas==2.2.3`, `torch==2.14.1+cpu`, `scikit-learn==1.6.1`, `scipy==1.16.3`, `matplotlib`, `threadpoolctl`
- **CPU 실행 시간 (3-Fold 전체):** MovieLens 100K `202.82초` (약 3.5분) / MovieLens 1M `1,276.23초` (약 21.3분; 10배 평점 대비 6.3배 시간)

### 1. Google Colab 실행 (권장)
1. Google Colab에 실행할 노트북(`.ipynb`)을 업로드합니다.
2. 상단 메뉴에서 **런타임 → 모두 실행**을 선택합니다. (필수 패키지가 사전 설치되어 있으며 공식 MovieLens ZIP을 자동 다운로드합니다.)

### 2. 로컬 Python / Jupyter 환경 설정
```bash
# 1) 저장소 클론
git clone https://github.com/BattleMarine/sce331-movielens-demographics.git
cd sce331-movielens-demographics

# 2) 가상환경 생성 및 활성화
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS / Linux:
# source .venv/bin/activate

# 3) 필수 라이브러리 설치 (보고서 검증 버전 기준; 최신 호환 버전도 동작 가능)
pip install numpy==2.4.6 pandas==2.2.3 torch==2.14.1 scikit-learn==1.6.1 scipy==1.16.3 matplotlib threadpoolctl jupyter
```

> [!IMPORTANT]
> 로컬 실행 시 노트북 Cell 2의 `ROOT = Path('/content' if IS_COLAB else '/mnt/data')`를 로컬 디렉터리(예: `Path('.')`)로 조정하거나, Cell 1의 `LOCAL_ZIP_PATH`에 미리 받은 `ml-100k.zip` / `ml-1m.zip` 경로를 지정하세요. 실행 종료 시 실제 사용된 패키지 버전과 ZIP SHA-256이 `experiment_config.json`에 자동 기록됩니다.

---

## Data sources and acquisition

본 연구는 미네소타대학교 **GroupLens Research**가 연구·교육용으로 공개 배포하는 공식 MovieLens 벤치마크 데이터셋 두 종을 사용합니다 [1]–[3].

| 비교 항목 (Attribute) | MovieLens 100K [2] | MovieLens 1M [3] |
| --- | --- | --- |
| **공식 페이지** | https://grouplens.org/datasets/movielens/100k/ | https://grouplens.org/datasets/movielens/1m/ |
| **다운로드 URL** | https://files.grouplens.org/datasets/movielens/ml-100k.zip | https://files.grouplens.org/datasets/movielens/ml-1m.zip |
| **배포 버전 / 수집 기간 / 접근일** | 1998년 배포 (1997–98년 수집) / `2026-11-24` | 2003년 배포 (2000년경 수집) / `2026-11-24` |
| **원본 형식** | `ml-100k.zip` (`u.data` `\t`, `u.user`/`u.item` `\|`, `latin-1`) | `ml-1m.zip` (`ratings.dat`/`users.dat`/`movies.dat` `::`, `latin-1`) |
| **SHA-256 (검증 완료)** | `50d2a982c66986937beb9ffb3aa76efe955bf3d5c6b761f4e3a7cd717c6a3229` | `a6898adb50b9ca05aa231689da44c217cb524e7ebd39d264c56e2832f2c54e20` |
| **사용자 수 / 영화 수** | 943명 / 1,682편 (전편 평점 존재) | 6,040명 / 3,883편 (평가 영화 3,706편, 미평가 177편) |
| **총 평점 수 / 중복·결측** | 100,000건 / 중복 0건 · 결측 0건 | 1,000,209건 / 중복 0건 · 결측 0건 |
| **효용 행렬 밀도 / 평균 평점** | 6.3047% (희소도 93.70%) / 3.5299점 | 4.2647% (희소도 95.74%) / 3.5816점 |
| **성별 (`Gender`) 분포** | 남성(M) 670명(71.1%) / 여성(F) 273명(28.9%) | 남성(M) 4,331명(71.7%) / 여성(F) 1,709명(28.3%) |
| **연령 (`Age`) 속성 및 분포** | 7–73세 연속 정수 (18–34세 비중 53.9%) | 공식 7개 구간 코드 (`1,18,25,35,45,50,56`; 18–34세 53.0%) |
| **직업 (`Occupation`) 21종** | 6개 직업군 15명 미만 (`doctor` 7, `homemaker` 7 등) | 21개 전 직업군 15명 이상 (최소 `farmer` 17명, 최대 `college/grad student` 759명) |
| **영화 장르 벡터** | 고정 19개 이진 열 (`unknown` 포함) | 다중 장르 파싱 18개 (`\|` 구분자) |
| **이력 코호트 규모 (`H`별)** | `H=0/5/10`: 943명, `H=20`: 744명, `H=50(common)`: 497명 | `H=0/5/10`: 6,040명, `H=20`: 5,289명, `H=50(common)`: 3,938명 |
| **Test Cold-Item 비율** | 0.35% (`H=0~10`) ~ 0.46% (`H=50`) | 0.03% (`0.0003`; 100K 대비 1/10 미만) |

### 획득 및 자동 무결성 검증
- 각 노트북의 Cell 4에서 Python 표준 `urllib.request.urlretrieve`로 공식 ZIP을 내려받아 임시 파일(`.part`) 경유 후 원자적으로 저장하고 SHA-256을 계산해 `dataset_profile.csv`와 `experiment_config.json`에 기록합니다.
- 적재 직후 `assert`로 ① 평점 범위 `[1, 5]`, ② `user_id`/`movie_id` 유일성, ③ 평점–메타데이터 참조 무결성, ④ 인구통계 결측 부재를 전수 검증합니다.
- **데이터 한계 및 라이선스:** 1997–2000년 미국 중심 적극 평가자(최소 20편 이상)의 자가 보고 데이터이며 남성(71%+)·청년층(53%+) 편중이 존재합니다. 1M의 미평가 영화 177편이 음성 후보 풀에 일부 혼입되며, `NEG_N=200`의 전체 카탈로그 대비 비율 차이(100K 약 12% vs. 1M 약 5%) 때문에 데이터셋 간 절대 NDCG보다 내부 `Rating Only` 대비 변화량($\Delta$)을 중심으로 해석합니다. GroupLens 라이선스에 따라 원본 데이터는 재배포하지 않으며, 인구통계 정보가 없는 `ml-32m`은 실험에서 제외했습니다.

---

## Preprocessing

아래 정제·인코딩·정규화 단계는 SCE331 평가 지침에 따라 주요 데이터 마이닝 알고리즘 개수(최소 3개)에 포함하지 않으며, 누수 방지와 통계적 타당성을 보장하기 위한 전처리로 엄격히 분리합니다.

1. **중복 정제 및 시계열 정렬:** 동일 `(user_id, movie_id)` 쌍이 있을 경우 최신 `timestamp`만 유지하도록 구현(실행 결과 100K·1M 모두 중복 0건)하고, `0`-기반 연속 인덱스(`u`, `i`) 부여 후 `(u, timestamp, i)` 순으로 정렬합니다.
2. **비의미 식별자 및 우편번호 제외:** 순서 의미가 없거나 고차원 과적합을 유발하는 `user_id` 수치 크기와 미국 `zip` 코드는 feature에서 제외합니다.
3. **연령 인코딩 및 민감도 조건:**
   - **100K 기본 (`Age`, 6차원):** 연속 나이 $a$에 대해 표준화 선형항 $(a-35)/20$과 5개 고정 매듭점($k \in \{18, 25, 35, 45, 55\}$)의 힌지 기저 $\max(0, a-k)/20$로 구성된 piecewise-linear 인코딩 적용.
   - **100K 민감도 (`AgeBucket`, 7차원):** 1M과 비교하기 위해 7개 연령 구간 one-hot을 별도 병행 평가($2^3$ factorial 주효과 계산에는 미포함).
   - **1M (`Age`, 7차원):** 공식 연령 코드(`1, 18, 25, 35, 45, 50, 56`)를 연속 수치가 아닌 7개 구간 one-hot으로 인코딩.
4. **성별·직업 인코딩 및 Fold별 누수 차단 중심화:** `Gender`(2차원)와 `Occupation`(21차원)을 one-hot 인코딩한 뒤, 매 fold마다 `SOURCE` 사용자 평균만 계산해 $d_u = x_u - \bar{x}_{\text{SOURCE}}$로 중심화하여 `TARGET` 분포 누수를 원천 차단합니다. 명시적 `Age × Gender × Occupation` 교호항은 배제하고 선형 주효과 결합을 기본 가정으로 둡니다.
5. **영화 장르 L2 정규화:** 각 영화의 이진 장르 벡터 $g_i$를 $G_i = g_i / \max(1, \|g_i\|_2)$로 L2 정규화하여 복합 장르 영화의 과도한 노름 가중치를 방지합니다.
6. **보조 비지도 탐색용 전처리 (추천 학습과 완전 분리):** 최소 3편 이상 평가한 장르에 대해 사용자 개인 전체 평균 대비 상대 선호도(`relative = genre_mean - user_mean`)를 산출합니다. Apriori는 `relative >= +0.25`를 `Likes=<Genre>` 토큰으로 변환하고, K-Means는 미관측 장르를 중립 `0`으로 대체 후 `StandardScaler`로 표준화합니다(인구통계 변수 미입력).

---

## Algorithms

| 구분 | 적용 알고리즘 | 핵심 메커니즘 및 역할 | 고정 설정 / 구현 주체 |
| --- | --- | --- | --- |
| **base line (미계산)**  | Regularized Bias Baseline | 전역 평균 $\mu$, 사용자 편향 $b_u$, 아이템 편향 $b_i$의 정규화 교대 추정 ($b_{ui} = \mu + b_u + b_i$). | `ITEM_REG=15`, `USER_REG=12`, 8회 교대 갱신 (자체 구현) |
| **주요 알고리즘 1**  | Content-based Filtering | L2 정규화 장르 행렬 $G$에 대해 `TARGET` 사용자 이력 잔차 $q_u$를 Ridge 회귀로 적합해 개인 장르 계수 추정 ($H=0$이면 Bias fallback). | `CONTENT_REG=6` (`NumPy` / `SciPy` 자체 구현) |
| **주요 알고리즘 2**  | Baseline-adjusted CF (User-CF & Item-CF) | 기준선 잔차 기반 양(+)의 Centered Cosine(Pearson) 유사도 + 공통 평가 수축(Item: $\frac{n}{n+7}$, User: $\frac{n}{n+4}, n \ge 2$) + Top-30 이웃 가중 평균. | `KNN=30` (`NumPy` / 1M은 `SciPy CSR` 희소 최적화 자체 구현) |
| **주요 알고리즘 3**  | Regularized Latent-Factor MF (`DemoMF`) | 인구통계 벡터 $d_u$를 편향 및 24차원 잠재 공간에 직접 결합: $\hat{r}_{ui} = \mu + b_i + b_u + d_u^\top w + (p_u + d_u^\top W)^\top q_i$. 신규 사용자는 공동 Ridge fold-in으로 $b_u, p_u$ 추론. | `MF_RANK=24`, `AdamW(lr=0.012, wd=0.003)`, `FOLDIN_REG=8`, L2 `0.01` (`PyTorch` + `SciPy`) |
| **보조 알고리즘 4** (Frequent Itemsets [7]) | Apriori (추천 분리) | 인구통계 토큰 $\to$ 상대 선호 장르(`Likes=<Genre>`) 연관 규칙 탐색(Support, Confidence, Lift). | 최대 크기 3, `min_conf=0.15`, `min_sup` 20명(100K) / 129명(1M) (자체 구현) |
| **보조 알고리즘 5** (Clustering [8]) | K-Means (추천 분리) | 인구통계 배제 순수 장르 상대 선호 기반 군집화 및 Silhouette·인구통계 교차표 검증. | $k \in \{3, 4, 5, 6\}$, `n_init=10`, `SEED=42` (`scikit-learn`) |

### 하이브리드 결합 구조의 비대칭성 및 1M 대용량 최적화 (Table 3)
- **후처리 잔차 보정 (Bias / Content-based / User-CF / Item-CF):** `SOURCE` 잔차 행렬에 대해 영화별 인구통계 joint Ridge 회귀(`DEMO_REG=25`) 가중치 $W_{\text{demo}}$를 추정하고 $d_u^\top W_{\text{demo}}$를 가산합니다($H > 0$일 때 프로필 평균 보정값의 $\frac{H}{H+\lambda_u}$만큼 상쇄해 이중 계산 방지).
- **직접 잠재 결합 (`DemoMF`):** 잠재 요인 학습 자체에 인구통계 투영($W, w$)이 직접 참여합니다.
- **100K $\to$ 1M 수학적 등가 최적화:** 1M 노트북은 `scipy.sparse.csr_matrix` 희소 유사도, `np.bincount` 고속 편향 갱신, 32청크 분할(Chunked) Bootstrap을 적용하여 CPU 환경에서 메모리 초과 없이 21.3분 만에 전체 3-fold를 완료합니다.

---

## Experiment commands/configurations

### 노트북 실행 순서
1. **Step 1 — MovieLens 100K 전체 실행:** `SCE331_MovieLens_100K_Age_Gender_Occupation_Colab.ipynb` Cell 1에서 `SMOKE_TEST = False` 확인 후 전체 셀 순차 실행 (CPU 약 3.5분, 산출물 54개 파일 + ZIP).
2. **Step 2 — MovieLens 1M 전체 실행:** `SCE331_MovieLens_1M_Age_Gender_Occupation_Colab.ipynb` Cell 1에서 `DATASET = '1m'`, `SMOKE_TEST = False` 확인 후 전체 셀 순차 실행 (CPU 약 21.3분, 산출물 55개 파일 + ZIP).
3. *(선택)* 1M 노트북에서 `DATASET = '100k'`로 설정하면 1M과 동일한 7구간 연령 원-핫 기준의 100K 스키마 통제 비교를 수행할 수 있습니다.

로컬 커맨드라인 비대화형 실행 예시(`ROOT` 경로를 로컬에 맞게 조정한 뒤):
```bash
jupyter nbconvert --to notebook --execute "SCE331_MovieLens_100K_Age_Gender_Occupation_Colab (1).ipynb" --output executed_100k.ipynb
jupyter nbconvert --to notebook --execute "SCE331_MovieLens_1M_Age_Gender_Occupation_Colab (1).ipynb" --output executed_1m.ipynb
```

### 고정 하이퍼파라미터 및 실험 설정 (Table 4)

| 설정 구분 | 파라미터 | 고정값 (100K / 1M 공통) | 설명 |
| --- | --- | --- | --- |
| **분할 / 재현성** | `SEED`, `N_FOLDS` | `42`, `3` | 전역 시드 및 User-Disjoint 3-Fold CV |
| **이력 / 테스트** | `HISTORY_LEVELS`, `TEST_N` | `[0, 5, 10, 20, 50]`, `10` | 마지막 10개 고정 Test, 이전 최근 $H$개 프로필 |
| **순위 평가** | `NEG_N`, `TOP_K`, `POSITIVE` | `200`, `10`, `4.0` | 미관측 200편 음성 후보, 평점 $\ge 4.0$ 관련 항목 |
| **정규화 / 이웃** | `ITEM_REG`, `USER_REG`, `CONTENT_REG`, `DEMO_REG`, `FOLDIN_REG`, `KNN` | `15`, `12`, `6`, `25`, `8`, `30` | 편향·장르·인구통계·Fold-in Ridge 계수 및 CF 이웃 수 (Item 수축 7, User 수축 4) |
| **Regularized MF** | `MF_RANK`, `MF_EPOCHS`, `MF_BATCH` | `24`, `24`, `4096` | `AdamW(lr=0.012, weight_decay=0.003)`, 페널티 `0.01*(W.square().mean()+w.square().mean())` |
| **통계 / 공정성** | `BOOTSTRAP`, `MIN_GROUP_USERS` | `1000`, `15` | 사용자 단위 1,000회 Paired Bootstrap 95% CI, 15명 미만 집단 마스킹 |
| **모드 / 저장** | `AGE_BUCKET_SENSITIVITY`, `SAVE_PREDICTIONS`, `SMOKE_TEST` | `True`(100K), `True`(100K)/`False`(1M), `False` | `SMOKE_TEST=True`는 코드 검증 전용이며 보고서 수치 산출에 사용 금지 |

---

## Evaluation

### 1. 3층위 비교 기준선 및 평가 지표
- **알고리즘 기준선:** `Bias Baseline`
- **인구통계 절제 기준선:** 각 모델 내부의 `Rating Only`
- **순위 하한 기준선 (`random_ranking_baseline.csv`):**
  - **100K:** HitRate@10 `0.2264`, Recall@10 `0.0452`, NDCG@10 `0.0357`
  - **1M:** HitRate@10 `0.2575`, Recall@10 `0.0484`, NDCG@10 `0.0394`
- **평점 지표:** `[1, 5]` 클리핑 예측값 기준 **RMSE**, **MAE** ($\Delta\text{RMSE} < 0$이 개선).
- **Top-10 순위 지표:** Unclipped 점수 기준 **HitRate@10**, **Recall@10**, **NDCG@10** ($\Delta\text{NDCG@10} > 0$이 개선). 동점 왜곡 방지를 위해 모든 모델·조건에 공통 무작위 tie-breaking 키를 적용했으며 단위 테스트(`assert`, 기대 NDCG `0.0815`)로 검증했습니다.

### 2. 누수 차단 프로토콜 및 이중 코호트 설계
- **3-Fold User-Disjoint CV:** 각 사용자는 정확히 1회만 `TARGET`으로 평가되며(100K Fold당 SOURCE 약 629 / TARGET 314명; 1M 약 4,027 / 2,013명), `TARGET` 평점과 인구통계는 `SOURCE` 학습·중심화·편향 추정에 일절 노출되지 않습니다(`assert` 강제).
- **Model Selection과 Test 완전 분리:** `DemoMF` 최적 checkpoint는 `SOURCE` 사용자별 최신 10% 내부 validation RMSE로만 선택합니다(100K: epoch 4–5, 1M: 전 24회 epoch 2).
- **이중 코호트(Dual Cohort) 집계:** $H$ 증가에 따른 표본 구성 변화(Selection Shift, Table 9)를 통제하기 위해 `all_eligible`와 모든 $H$에 공통 참여하는 고정 집단 `common_history`(총 평점 $\ge 60$, 100K 497명 / 1M 3,938명)를 병행 집계합니다.
- **통계 검정 및 공정성 감사:** 1,000회 Paired User Bootstrap 95% CI가 0을 포함하지 않을 때 통계적 유의성(`*` 개선 / `!` 악화)을 판정하고, $2^3$ 요인 주효과와 집단별 오차(`subgroup_metrics.csv`, 15명 미만 마스킹)를 산출합니다.

### 3. 한계 및 정직한 실패 진단 요약 (보고서 5.5절 & 6.2절)
- 100K `Regularized MF`의 전면 악화(소표본 고차원 과적합 + `.mean()` 페널티), `Item-CF`/`User-CF`의 저이력 오차·순위 급락(가중 평균 분모 수축 항 부재), 1M `DemoMF`의 2 epoch 조기 종료 및 소수 집단 공정성 역효과, 조건부 Bootstrap(재학습 분산·FDR 미반영) 한계를 코드 수준에서 투명하게 진단했습니다.

---

## Reproducing tables/figures

두 노트북을 `SMOKE_TEST = False`로 실행하면 타임스탬프 출력 폴더(`OUT`)에 100K 54개, 1M 55개 파일이 저장되고 전체 결과 `.zip` 아카이브가 생성됩니다. 아래 표는 보고서의 **Table 1–13** 및 시각화 그래프(PNG 12종)와 원본 산출 파일 간의 1:1 재현 매핑입니다.

| 보고서 표 / 그림 | 원본 산출 파일 (`OUT/` 내부) | 대상 노트북 |
| --- | --- | --- |
| **Table 1** (데이터셋 프로파일 및 기술 통계) | `dataset_profile.csv`, `population_{age_group,gender,occupation}.csv`, `history_cohort_sizes.csv` | 100K, 1M |
| **Table 2** (SCE331 알고리즘 매핑 및 설정) | `experiment_config.json`, `apriori_settings.csv` | 100K, 1M |
| **Table 3** (100K vs. 1M 최적화 및 실행 시간) | `split_log.csv`, 노트북 Cell 8·15 구현 코드 | 100K, 1M |
| **Table 4** (고정 하이퍼파라미터 및 환경 명세) | `experiment_config.json`, `split_log.csv` | 100K, 1M |
| **Table 5** (전체 175개 비교 조건 유의성 요약) | `paired_bootstrap_ci.csv` (`cohort == 'all_eligible'`, 7개 factorial 모드 × 5모델 × 5이력) | 100K, 1M |
| **Table 6** (5개 추천 모델 이력별 성능 비교) | `ablation_metrics.csv`, `paired_bootstrap_ci.csv` (`all_eligible`) | 100K, 1M |
| **Table 7** (`Regularized MF` 상세 절제 결과) | `ablation_metrics.csv`, `paired_bootstrap_ci.csv` (`model == 'Regularized MF'`) | 100K, 1M |
| **Table 8** (1M 3-Fold 재현성 및 MF Validation 궤적) | `fold_metrics.csv`, `mf_validation_history.csv` | 1M (및 100K epoch 대조) |
| **Table 9** (이중 코호트 Selection Shift 대조) | `ablation_metrics.csv` (`all_eligible` vs. `common_history`, 1M MF) | 1M |
| **Table 10** ($2^3$ 요인 변수별 순수 주효과) | `factorial_main_effects.csv` (`all_eligible`), `occupation_factorial_effect.csv` | 100K, 1M |
| **Table 11** (Cold-Start 인구통계 vs. 개인 평점 5개) | `ablation_metrics.csv` (1M `H=0` vs. `H=5`) | 1M |
| **Table 12** (1M Cold-Start 집단별 공정성 대조) | `subgroup_metrics.csv` (1M `H=0`, `Age+Gender`, `Bias Baseline` vs. `Regularized MF`), `occupation_group_metrics.csv` | 1M |
| **Table 13** (Apriori 연관규칙 & K-Means 군집화) | `apriori_demo_genre_rules.csv`, `apriori_settings.csv`, `cluster_quality.csv`, `cluster_k4_{gender,age_group,occupation}.csv` | 100K, 1M |
| **성능 곡선 PNG 10종** (Common Cohort) | `{Bias_Baseline,Content-based,User-CF,Item-CF,Regularized_MF}_{RMSE,NDCG10}.png` | 100K, 1M |
| **주효과 히트맵 PNG 2종** | `factorial_RMSE.png`, `factorial_NDCG10.png` | 100K, 1M |
| **기타 검증 로그 / 원자료** | `random_ranking_baseline.csv`, `genre_relative_*.csv`, `fold*_predictions.csv.gz` (100K) | 100K, 1M |

---

## References and external code

### References (IEEE Style — 보고서 [1]–[12]와 번호 일치)
[1] F. M. Harper and J. A. Konstan, "The MovieLens Datasets: History and Context," *ACM Transactions on Interactive Intelligent Systems (TiiS)*, vol. 5, no. 4, pp. 1–19, Dec. 2015.  
[2] GroupLens Research, "MovieLens 100K Dataset," University of Minnesota, 1998. [Online]. Available: https://grouplens.org/datasets/movielens/100k/ (Accessed: Nov. 24, 2026).  
[3] GroupLens Research, "MovieLens 1M Dataset," University of Minnesota, 2003. [Online]. Available: https://grouplens.org/datasets/movielens/1m/ (Accessed: Nov. 24, 2026).  
[4] J. Leskovec, A. Rajaraman, and J. D. Ullman, *Mining of Massive Datasets*, 3rd ed. Cambridge, U.K.: Cambridge University Press, 2020, ch. 9, "Recommendation Systems."    
[5] Y. Koren, "Collaborative Filtering with Temporal Dynamics," in *Proc. 15th ACM SIGKDD Int. Conf. Knowledge Discovery and Data Mining (KDD '09)*, Paris, France, 2009, pp. 447–456.  
[6] R. Agrawal and R. Srikant, "Fast Algorithms for Mining Association Rules in Large Databases," in *Proc. 20th Int. Conf. Very Large Data Bases (VLDB '94)*, Santiago, Chile, 1994, pp. 487–499.  
[7] S. P. Lloyd, "Least Squares Quantization in PCM," *IEEE Transactions on Information Theory*, vol. 28, no. 2, pp. 129–137, Mar. 1982.  
[8] C. R. Harris *et al.*, "Array programming with NumPy," *Nature*, vol. 585, pp. 357–362, Sep. 2020 (Software version: NumPy 2.4.6).  
[9] W. McKinney, "Data Structures for Statistical Computing in Python," in *Proc. 9th Python in Science Conf. (SciPy 2010)*, Austin, TX, USA, 2010, pp. 56–61 (Software version: Pandas 2.2.3).  
[10] A. Paszke *et al.*, "PyTorch: An Imperative Style, High-Performance Deep Learning Library," in *Advances in Neural Information Processing Systems (NeurIPS)*, vol. 32, pp. 8024–8035, 2019 (Software version: PyTorch 2.14.1+cpu).  
[11] F. Pedregosa *et al.*, "Scikit-learn: Machine Learning in Python," *Journal of Machine Learning Research*, vol. 12, pp. 2825–2830, 2011 (scikit-learn 1.6.1); P. Virtanen *et al.*, "SciPy 1.0: Fundamental Algorithms for Scientific Computing in Python," *Nature Methods*, vol. 17, pp. 261–272, 2020 (SciPy 1.16.3).  
[12] J. D. Hunter, "Matplotlib: A 2D graphics environment," *Computing in Science & Engineering*, vol. 9, no. 3, pp. 90–95, 2007.

### External Code & Attribution
- **팀 자체 구현 코드:** 데이터 수집·SHA-256 무결성 검증기, 3-Fold User-Disjoint 분할기, 정규화 Bias Baseline, Content-based Ridge 회귀, User-CF·Item-CF 유사도 및 수축 추론(1M 희소 CSR 최적화 포함), 영화별 후처리 Ridge 인구통계 보정기, `DemoMF` 구조 및 공동 Ridge fold-in 추론, Apriori 탐색기, 동점 보정 Top-10 평가기, Paired Bootstrap(32청크 최적화 포함) 및 $2^3$ 요인 주효과 분석기는 팀이 `NumPy`, `Pandas`, `SciPy`, `PyTorch` 기반으로 직접 구현했습니다.
- **외부 오픈소스 라이브러리:** `DemoMF`의 자동 미분 및 AdamW 최적화에는 `PyTorch` [11]를, K-Means 군집화·표준화·Silhouette·KFold 분할에는 `scikit-learn` [12]을, 희소 행렬 연산 및 선형 방정식 풀이에는 `SciPy` [12]를, 시각화에는 `Matplotlib` [13]을 공식 API 형태로 사용했으며 외부 추천 저장소 코드를 복사·수정하여 사용하지 않았습니다.

---

## AI-use statement

> [!IMPORTANT]
> 아래 문구는 최종 보고서 초안(p. 19)의 **AI-Use Disclosure**와 일관되게 정리한 초안입니다. 제출 전 실제 사용 기간과 사용한 모든 AI 도구·모델(예: 노트북 Cell 메타데이터에 기재된 `OpenAI ChatGPT`, 보고서 초안의 `Google Gemini 3.1 Pro`, 본 `README.md` 작성에 사용한 `Google Antigravity` 등)을 사실대로 통합 확정하여 보고서와 `README.md`가 100% 일치하도록 맞춰 주세요.

본 팀은 2026년 11월 13일부터 2026년 12월 5일까지의 기간 동안 실험 프로토콜 구조화, MovieLens 1M 대용량 희소 행렬 연산 최적화 초안 작성, 실험 결과 CSV 파일의 정량 교차 분석, 보고서 문장 다듬기, 5분 발표 슬라이드 초안 구성 및 `README.md` 문서 구조화를 위해 생성형 AI 도구(**Google Gemini 3.1 Pro**, **Google Gemini 4 Neon**, **Google Antigravity**, **OpenAI ChatGPT 6.2 Astra**, **OpenAI Codex**)를 보조적으로 활용하였다. 도움을 받은 대상은 실험 노트북(`SCE331_MovieLens_100K_Age_Gender_Occupation_Colab.ipynb`, `SCE331_MovieLens_1M_Age_Gender_Occupation_Colab.ipynb`)의 일부 유틸리티 코드, 최종 보고서 1–6장 초안 및 본 `README.md` 초안이다.

본 팀은 모든 실험 노트북을 직접 실행하여 실제 MovieLens 100K 및 1M 데이터셋에서 생성된 원본 CSV 산출물(`dataset_profile.csv`, `ablation_metrics.csv`, `paired_bootstrap_ci.csv`, `factorial_main_effects.csv`, `fold_metrics.csv`, `subgroup_metrics.csv`, `apriori_demo_genre_rules.csv`, `cluster_quality.csv`, `random_ranking_baseline.csv`)과 보고서에 기재된 모든 수치를 수동 대조하여 검증하였다. 또한 데이터 누수 차단 `assert` 테스트, 동점 처리 무작위 기준선(`0.0815`) 검증, 원출처 참고문헌 확인을 직접 수행하였으며, 100K MF 과적합·저이력 CF 오차 급등·1M MF 2 epoch 조기 종료 및 집단 공정성 역효과 등 기대에 미치지 못한 결과의 원인을 코드 수준에서 직접 점검하고 수정·서술하였다. 제출된 보고서와 GitHub 저장소의 모든 내용에 대한 최종 책임은 본 팀에 있다.
