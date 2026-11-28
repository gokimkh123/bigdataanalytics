# 스트리밍 알고리즘 2종 구현: Bloom Filter, Count-Min Sketch

MovieLens 1M 평점 데이터를 스트림처럼 한 줄씩 처리하면서 Bloom Filter와 Count-Min Sketch를 직접 구현하고,
정확한 방법(set, dict)과 정확도, 메모리, 처리 시간을 비교한 과제 코드입니다.

- Bloom Filter: 사용자가 이미 평가한 영화인지 판정 (키: `사용자ID:영화ID`)
- Count-Min Sketch: 영화별 평점 수 추정 (키: `영화ID`)

## 폴더 구조

```
streaming_algorithms.ipynb   전체 코드와 실행 결과
figures/                     노트북이 저장한 그림 6개
results/                     노트북이 저장한 결과 표 (CSV)
requirements.txt             필요한 라이브러리
```

## 데이터

- MovieLens 1M (https://files.grouplens.org/datasets/movielens/ml-1m.zip), 평점 1,000,209건
- 데이터 파일은 재배포가 제한되어 있어서 저장소에 넣지 않았습니다.
- 노트북을 실행하면 `data/` 폴더에 자동으로 내려받습니다.

## 실행 방법

```
pip install -r requirements.txt
jupyter notebook streaming_algorithms.ipynb
```

- Python 3.10 이상이 필요합니다.
- 노트북을 연 뒤 전체 실행(Run All)을 하면 `figures/`와 `results/`가 다시 만들어집니다. 4~5분 정도 걸립니다.
- 두 알고리즘은 난수를 쓰지 않으므로 정확도와 메모리 결과는 다시 실행해도 같습니다. 처리 시간은 컴퓨터에 따라 달라집니다.

## 구현 내용

- `hash_pair`: MD5를 한 번 계산해서 정수 두 개(h1, h2)로 나누고, i번째 해시 위치를 `(h1 + i * h2) % 크기`로 계산합니다.
- `BloomFilter`: 비트 배열(`bytearray`)과 `add`, `contains`
- `CountMinSketch`: 4바이트 정수 배열(`array('I')`) d개와 `add`, `estimate`
- 외부 라이브러리는 결과 정리(pandas)와 그림(matplotlib)에만 사용했습니다.

## 결과 (기본 설정)

| 알고리즘 | 설정 | 정확도 | 메모리 | 삽입 처리량 |
|---|---|---|---|---|
| Bloom Filter | m = 8,000,000비트, k = 7 | FPR 0.805%, False Negative 0건 | 977 KB (set은 71,448 KB) | 초당 약 43만 건 |
| Count-Min Sketch | w = 2,048, d = 4 | 평균 절대 오차 56.1 | 32.3 KB (dict는 365 KB) | 초당 약 76만 건 |

파라미터 비교 결과는 `results/bloom_grid.csv`, `results/cms_grid.csv`, `results/cms_budget.csv`에 있습니다.

## 실행 환경

Linux x86_64, CPU 2코어, Python 3.13.18, pandas 3.0.5, matplotlib 3.11.2
