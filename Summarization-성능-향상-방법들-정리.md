## 1. Model 관련
* 모델 크기 증가: 파라미터 수가 많은 모델(ex: BART-large, T5-large, PEGASUS-lage 등)을 사용하면 일반적으로 성능이 좋아진다.
* 모델 아키텍처 다양화
    1. Decoder only(ex: GPT)
    2. Encoder-Decoder(ex: BART, T5, etc...)
* 사전학습 기반 추가 pre-training
    1. DAPT(Domain-Adaptive Pretraining): 데이터의 주된 domain의 대규모 언어 데이터를 추가적으로 학습한다
    2. TAPT(Task-Adaptive PreTraining): 실체 task 데이터(train dataset)으로 pre-training을 진행한다.

> 모델 선택/확장/사전학습 전략 ➡ 성능 개선의 핵심적인 요소

## 2. Data 관련
* 데이터 증강(Augmentation):
    1. Back Translation: 한국어 ➡ 영어 ➡ 한국어(같은 의미이지만 다른 문장으로 작성됨)
    2. EDA(Easy Data Augmentation): synonym replacement(유의어 교체), random insertion(임의 단어 삽입), random deletion(임의 단어 삭제), random swap(두 단어 위치 변경)
    3. AEDA(An Easier Data Augmentation): 문장부호 삽입 등 간단한 증강. ➡ 적용하기도 쉽고 특정 task or dataset에서 EDA보다 좋은 성능개선을 이루기도 함
    4. LLM을 활용한 증강: LLM에 원문 데이터를 입력하여 유사한 문장으로 변환하여 증강 ➡ 프롬프트 작성이 중요!
* External Data 활용: 공개 요약 데이터셋을 추가 pre-training에 사용

## 3. Training 관련
* Sequence Length 증가: 긴 입력 문장을 다룰 수 있게 설정한다.(단,GPU 메모리 고려 필요!!)
* Batch Size 증가: RoBERTa 논문에서 큰 batch가 일반화 성능에 유리함을 보였음.
* 학습 스케줄링 설정
    1. Warmup + Learning Rate Decay 
    2. Gradient Accumulation ➡ batch size 효과적으로 키우기
* Label Smoothing: 모델이 과도하게 정답 토큰에만 집중하지 않도록 완화 ➡ 정답 토큰만 1 나머지는 토큰은 0인 경우 모델이 오직 정답에만 집중하게됨 정답 토큰 확률을 1 - epsilon으로 낮추고 나머지 단어 사전크기에 대해 epsilon / (Vocab size - 1) 만큼 균등 분배. 즉 기존 cross entropy에 label 1 0 0 ➡ 0.98 0.01 0.01
* Mixed Precision 사용하기 ➡ 일반적으로 파라미터, 입력, 출력 등은 보통 32bit로 저장된다. 모든 계산을 32bit로 할 필요가 없고 일부러 더 낮은 16bit로 연산해도 결과의 큰 차이가 없는 경우가 많기 때문에 주요 계산은 16bit, 중요한 계산(ex. weight update, loss accumulation)은 32bit를 사용 ➡ 메모리 절약으로 인해 더 큰 batch size로 학습 가능!! and 학습 속도 up!!
* 더욱 다양한 pre-trained model 찾아보기 ➡ PEGASUS, Longformer/LED
* Multi-task Learning: 요약 task만 수행하는 것이 아닌 관련된 task를 함께 학습!


* Adversarial Training: 입력에 작은 교란(noise)추가 ➡ 모델 강건성 강화
* Regularization: Drop out, weight decay 최적화
* Curriculum Learning: 쉬운 문장에서 점점 어려운 문장으로 학습


## 4. Evaluation and Ensemble 관련
* Early stopping 기준 변경: 일반적으로 사용하는 validation loss score대신 실제 평가 지표를 사용(metric ex. ROUGE, BLEU, METEOR, MSE etc...) ➡ 최적 stopping 시점 개선
* K-Fold Cross validation + Ensemble: Fold별 모델을 학습 한 후 예측(soft or hard voting)
* 다양한 모델 앙상블: 서로 다른 아키텍처(BART, T5, GPT, etc...)를 사용하요 예측(soft or hard voting) ➡ 단일 모델 한계를 넘는 성능을 낼 수도 있다. * 아닐수도 있음

* Decoding 기법 최적화: Beam Search, Top-k, Top-p, Temperature
* 길이 보정(length penalty) 적용 ➡ 너무 짧거나 긴 요약 방지!!
* TTA(Test Time Augmentation): 입력에 약한 변형 증강 후 결과 앙상블

## 5. LLM 관련
* LLM API를 통해 요약 task를 실행. 다만 LLM성능을 높이기 위해 prompt 작성과 few shot을 제공하는 등 여러가지 고려할 점을 주의해야한다.

