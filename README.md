# 🚨 Korean Illegal Job Posting Detection
### (Fine-Tuned Transformer-Based Classification Model)

## 📌 1. Project Overview

본 프로젝트는 불법·사기성 구인 공고를 자동으로 탐지하는 한국어 텍스트 분류 모델을 개발하는 것을 목표로 합니다.

최근 해외 감금·노동 착취 사건, 미성년자 대상 문자 알바 사기, 텔레그램 기반 범죄 가담 유도 등 다양한 피해 사례가 발생하고 있습니다.
이러한 범죄는 “고수익 보장”, “재택근무”, “하루 10~30만 원” 등의 문구를 활용하여 사회적 취약계층을 유인합니다.

본 연구는 이러한 공고를 Transformer 기반 사전학습 언어모델을 파인튜닝(Fine-Tuning) 하여 탐지합니다.

### 🔥 핵심 차별성: Fine-Tuning 기반 문맥 이해 모델

기존 플랫폼은: 금칙어 기반 필터링, 수작업 검수방식을 사용합니다.

그러나 본 연구는:\
✅ 한국어 사전학습 언어모델을 실제로 Fine-Tuning 하여\
✅ 문맥적 의미를 이해하는 딥러닝 기반 탐지 시스템을 구축하였습니다.

단순 키워드 탐지가 아닌, 문맥 기반 의미 판단 모델이라는 점이 가장 큰 차별성입니다.\
(민감정보는 마스킹하였음)

## 📊 2. Dataset
### 📁 데이터셋 직접 구축

현재 한국어 불법 구인 공고 데이터셋은 존재하지 않습니다.
따라서 본 연구에서는 데이터를 직접 수집·구축했습니다.

### 🔹 정상 데이터
알바몬, 알바천국, 사람인, 잡코리아, 원티드 등

### 🔹 불법 데이터
뉴스 기사, 피해 사례, 블로그 공개 자료

### 📈 Dataset 구성
|구분	|Train	|Test	|Total|
|---|---|---|---|
|정상	|52	|26|78|
|불법	|29	|14	|43|
|Total	|81	|40	|121|

## 🤖 3. Model Architecture
### 🎯 Binary Text Classification

입력: 한국어 구인 공고 텍스트\
출력: 정상(0) / 불법(1)

### 🔥 Fine-Tuned Models

본 연구는 단순 feature extraction이 아닌,
Pretrained Transformer를 직접 Fine-Tuning 했습니다.

### 실험 모델:
skt/kobert-base-v1\
microsoft/deberta-v3-base\
klue/roberta-large\
monologg/koelectra-base-v3-discriminator

모든 모델은 HuggingFace의
AutoModelForSequenceClassification 기반으로 파인튜닝했습니다.

### ⚙ Training Strategy (과적합 방지)

데이터가 적기 때문에 다음 전략을 적용했습니다:

1️⃣ Data Augmentation
* 단어 치환
* 문장 구조 변경
* 단어 삭제
* 단어 순서 이동
* 클래스 균형 맞춤

→ 각 클래스 300개 수준까지 확장

2️⃣ Encoder Freeze + Classification Head Fine-Tuning

Transformer Encoder는 freeze 분류 헤드만 학습\
사전학습된 언어 이해 능력 유지 및 과적합 방지

👉 의미 보존 + 안정적 파인튜닝

## 🏆 4. Experimental Results
### 📊 Model Comparison
|Model| Recall	|F1-score|
|---|---|---|
|KoBERT|	0.7857|	0.4987|
|DeBERTa-v3-base|	0.8571|	0.6000|
|KLUE-RoBERTa-large	|0.9286|	0.7714|
|KoELECTRA	|0.9286	|0.7234|
### 🚀 Best Model: KLUE-RoBERTa-large (Fine-Tuned)

* 불법 샘플 Recall: 0.9286

* F1-score: 0.7714


### 🎯 6. Expected Impact

본 모델은 구인 플랫폼 자동 모니터링 시스템, SNS 위험 공고 사전 차단, 미성년자·취약계층 보호, 인력 검수 비용 절감, 실시간 위험 감지 시스템으로 확장 가능합니다.

🔮 7. Future Work

* 대규모 한국어 불법 구인 데이터 구축

* 은폐·변형 표현 대응 강화

* 멀티모달 모델 (이미지+텍스트) 확장

* 실서비스 적용 실험

