# Titanic 특성 공학(Feature Engineering) 파이프라인 비교

Titanic 승객 데이터로 생존 여부를 예측하는 모델을 만들고, 전처리 방법에 따라 성능이 어떻게 달라지는지 비교한 과제 코드입니다.

- 비교한 것: 결측치 처리, 범주형 인코딩, 스케일링, 파생 변수 생성, 변수 선택
- 사용한 모델: Logistic Regression(LR), Random Forest(RF)

## 폴더 구조

```
data/titanic.csv                    Kaggle Titanic train.csv (891행, 12열)
feature_engineering_titanic.ipynb   전체 코드와 실행 결과
figures/                            노트북이 저장한 그림 10개
results/                            노트북이 저장한 결과 표 (CSV)
requirements.txt                    필요한 라이브러리
```

## 실행 방법

```
pip install -r requirements.txt
jupyter notebook feature_engineering_titanic.ipynb
```

노트북을 연 뒤 전체 실행(Run All)을 하면 `figures/`와 `results/`가 다시 만들어집니다.
`random_state=42`로 고정해서 다시 실행해도 같은 결과가 나옵니다.
다만 AutoML 부분은 라이브러리 버전이나 컴퓨터가 다르면 다른 모델이 선택될 수 있습니다.

## 실험 구성

| 실험 | 결측치 처리 | 인코딩 | 스케일링 | Feature Selection |
|---|---|---|---|---|
| Base | 없음 | 없음 | 없음 | 없음 |
| Exp-1 | Mean | One-Hot | Standard | X |
| Exp-2 | Median | Label | MinMax | O (상위 8개) |
| Exp-3 | Most Frequent | One-Hot | Robust | O (상위 8개) |

- Base는 전처리 없이 바로 쓸 수 있는 변수(Pclass, SibSp, Parch, Fare)만 사용합니다.
- Exp-1 ~ Exp-3은 원본 변수 7개와 파생 변수 4개(FamilySize, IsAlone, FarePerPerson, Title)를 사용합니다.

## 결과

Train, CV(5-fold), Test는 정확도이고 Precision부터는 테스트 데이터(179개) 기준입니다.

| 실험 | 모델 | Train | CV | Test | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|---|---|---|
| Base | LR | 0.698 | 0.695 | 0.648 | 0.562 | 0.391 | 0.462 | 0.674 |
| Base | RF | 0.851 | 0.725 | 0.592 | 0.471 | 0.478 | 0.475 | 0.645 |
| Exp-1 | LR | 0.829 | 0.822 | 0.849 | 0.839 | 0.754 | 0.794 | 0.880 |
| Exp-1 | RF | 0.985 | 0.813 | 0.821 | 0.776 | 0.754 | 0.765 | 0.827 |
| Exp-2 | LR | 0.803 | 0.796 | 0.788 | 0.754 | 0.667 | 0.708 | 0.854 |
| Exp-2 | RF | 0.985 | 0.816 | 0.821 | 0.776 | 0.754 | 0.765 | 0.841 |
| Exp-3 | LR | 0.812 | 0.805 | 0.793 | 0.758 | 0.681 | 0.718 | 0.856 |
| Exp-3 | RF | 0.985 | 0.823 | 0.827 | 0.797 | 0.739 | 0.767 | 0.838 |

## 추가 실험

- GridSearchCV: LR, RF의 하이퍼파라미터 탐색
- Permutation Importance: 테스트 데이터에서 변수 값을 섞었을 때 정확도가 떨어지는 정도 (`figures/08_permutation_importance.png`)
- SHAP: Random Forest의 예측을 변수별 기여도로 분석 (`figures/09_shap_summary.png`, `figures/10_shap_waterfall.png`)
- AutoML: FLAML이 고른 모델과 직접 고른 모델 비교

| 모델 | 선택 방법 | Train | CV | Test | F1 | ROC-AUC |
|---|---|---|---|---|---|---|
| LR | GridSearchCV | 0.829 | 0.823 | 0.855 | 0.803 | 0.883 |
| RF | GridSearchCV | 0.830 | 0.830 | 0.804 | 0.724 | 0.847 |
| XGBoost | AutoML (FLAML) | 0.890 | 0.830 | 0.816 | 0.752 | 0.840 |

## 실행 환경

Python 3.13.18, pandas 3.0.5, numpy 2.5.3, scikit-learn 1.9.1, matplotlib 3.11.2, seaborn 0.13.2, shap 0.54.1, flaml 2.8.0, xgboost 2.1.4, lightgbm 4.7.0

## 데이터 출처

Kaggle, Titanic - Machine Learning from Disaster (https://www.kaggle.com/c/titanic) 의 train.csv
