# TrendFit AI Design Studio

> 트렌드를 읽고, 애슬레저 디자인 아이디어로 연결하다

Google Trends에서 발굴한 키워드를 디자인 요소로 변환하고, Stable Diffusion XL로 컨셉 이미지를 생성하는 프로젝트입니다.

---

## 왜 만들었나?

애슬레저 시장의 경우 Google Trends에서 트렌드 키워드를 발견해도, 이걸 실제 디자인 아이디어로 연결하기까지 시간이 걸립니다.

- 검색 트렌드 데이터와 디자인 정보가 분산되어 있음
- 스케치 → 디지털화 → 수정의 긴 사이클
- 샘플 제작 전에 여러 옵션을 빠르게 비교하기 어려움

## 어떻게 해결했나?

이 프로젝트는 트렌드 분석부터 디자인 이미지 생성까지를 자동화했습니다.

```
Google Trends → 키워드 추출 → 디자인 요소 분류 → SDXL 이미지 생성 → 결과 확인
```

### 주요 기능

**1. 트렌드 데이터를 디자인 요소로 변환**
- Google Trends 키워드를 스타일/디테일/패턴/색상으로 분류
- 트렌드 점수 기반으로 우선순위 부여

**2. 초기 컨셉을 빠르게 시각화**
- Stable Diffusion XL로 디자인 이미지 생성
- 180개 조합 중 원하는 옵션 선택 가능

**3. 데이터 기반 의사결정 지원**
- 주관적 판단이 아닌 시장 데이터 근거 제시
- 트렌드 상승률 +300% 키워드 활용

---

## 시스템 구조

```
01 ANALYSIS  →  02 MAPPING  →  03 CONDITION  →  04 INFERENCE  →  05 SERVICE
```

| 단계 | 설명 | 도구 |
|------|------|------|
| 01 | Google Trends 키워드 분석 | pytrends, pandas |
| 02 | TOP 10을 디자인 요소로 변환 | 사전 정의 카테고리 |
| 03 | 디자인 조건 선택 | 스타일, 디테일, 패턴, 색상 |
| 04 | AI 모델로 이미지 생성 | SDXL Base 1.0 |
| 05 | 웹 UI로 서비스 제공 | Gradio |

---

## 주요 결과

### 트렌드 분석
Google Trends에서 발견한 급상승 키워드 TOP 5:

| 순위 | 키워드 | 상승률 |
|------|--------|--------|
| 1 | Cross waist leggings | +383.3% |
| 2 | Ruched leggings | +366.3% |
| 3 | Side pocket leggings | +354.3% |
| 4 | Strappy sports bra | +283.3% |
| 5 | Crop top athletic | +278.8% |

### 생성 가능한 조합
- 3개 스타일 × 3개 디테일 × 5개 패턴 × 4개 색상 = **180개 조합**
- 각 조합당 여러 배리에이션 생성 가능

---

## 기술 스택

**데이터**
- Python 3.10, pandas, numpy
- pytrends (Google Trends API)
- matplotlib

**AI 모델**
- Stable Diffusion XL Base 1.0
- Diffusers, Transformers
- Pillow

**인터페이스**
- Gradio

**개발 환경**
- Google Colab (T4 GPU)

---

## 📂 프로젝트 구조

```
trendfit-ai/
├── 01_trend_analysis.ipynb      # Google Trends 키워드 분석
├── 02_data_collection.ipynb     # 트렌드 이미지 수집
├── 03_design_generation.ipynb   # AI 디자인 생성
├── 04_gradio_demo.ipynb         # 인터랙티브 데모
├── screenshots/                 # AI 생성 디자인 샘플 (4장)
├── README.md
├── QUICKSTART.md                # 빠른 시작 가이드
└── GITHUB_UPLOAD.md             # GitHub 업로드 가이드
```

---

## 실행 방법

### 준비물
- Google Colab 계정
- Unsplash API Key ([무료 발급](https://unsplash.com/developers))
- Google Drive 연동

### 순서

**1. 트렌드 분석** (~5분)
- `01_trend_analysis.ipynb` 실행
- Google Trends에서 TOP 10 키워드 추출

**2. 데이터 수집** (~30분)
- `02_data_collection.ipynb` 실행
- Unsplash에서 이미지 수집

**3. 디자인 생성** (~20분)
- `03_design_generation.ipynb` 실행
- SDXL로 디자인 이미지 24장 생성

**4. 데모 실행** (실시간)
- `04_gradio_demo.ipynb` 실행
- 웹에서 실시간 생성 테스트

---

## 데모 인터페이스

Gradio로 구현한 웹 인터페이스:

<img src="./screenshots/demo_interface.jpg" alt="Demo Interface" width="100%"/>

---

## 생성 샘플

트렌드 요소를 조합하여 생성한 디자인 예시:

<table>
<tr>
<td width="50%" align="center">
<img src="./screenshots/design_sample_1.webp" alt="Design 1" width="100%"/>
<br><i>Color blocking leggings - Sage green</i>
</td>
<td width="50%" align="center">
<img src="./screenshots/design_sample_2.webp" alt="Design 2" width="100%"/>
<br><i>Leopard print leggings - Dusty pink</i>
</td>
</tr>
<tr>
<td width="50%" align="center">
<img src="./screenshots/design_sample_3.webp" alt="Design 3" width="100%"/>
<br><i>Ruched detail leggings - Dusty pink</i>
</td>
<td width="50%" align="center">
<img src="./screenshots/design_sample_4.webp" alt="Design 4" width="100%"/>
<br><i>Seamless sports bra set - Navy blue</i>
</td>
</tr>
</table>

---

## 기술적 세부사항

### 트렌드 점수 계산
```python
trend_score = (
    avg_interest * 0.3 +      # 평균 관심도
    trend_slope * 0.5 +        # 최근 3개월 vs 이전 기울기
    current_interest * 0.2     # 현재 관심도
)
```

### 이미지 품질 관리
- Laplacian variance 기반 흐림 감지 (threshold=100)
- 최소 512×512 해상도 필터링
- 중앙 크롭 후 리사이즈

### 모델 설정
- Base Model: Stable Diffusion XL 1.0
- Resolution: 1024×768
- Inference Steps: 30~40
- Guidance Scale: 7.5

---

## 개발 정보

**개발자**: 김지민 ([@ailab001](https://github.com/ailab001))
**이메일**: ailab.jimin@gmail.com
**개발 기간**: 1주 (2026.11)
**개발 환경**: Google Colab (T4 GPU), Python 3.10+

---

## 한계점

이 프로젝트는 PoC(Proof of Concept) 수준입니다:

- Base SDXL만 사용 (Fine-tuning 미포함)
- Unsplash API 무료 플랜 (50 requests/hour)
- 초기 컨셉 탐색용, 최종 디자인 결정은 전문가 판단 필요

---

## 라이센스

MIT License - 자유롭게 사용 가능합니다.

사용된 오픈소스:
- [Stable Diffusion XL](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0) - CreativeML Open RAIL++-M
- [Diffusers](https://github.com/huggingface/diffusers) - Apache 2.0
- [Gradio](https://github.com/gradio-app/gradio) - Apache 2.0
- [pytrends](https://github.com/GeneralMills/pytrends) - Apache 2.0
