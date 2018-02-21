# 1. Abstract
- MC(Machine Comprehension) : answering a query about a given context paragraph
    - 문장의 흐름을 이해하고, 주어진 맥락에서 질문에 대답하는 것
    - query와 context의 복잡한 상호관계를 이해해야함
    - ex) 현우는 동영이에게 1000원을 줬다. 동영이는 우정이에게 다시 1000원을 줬다. 이때, 동영이가 가진 돈은?

- 최근에 Attention 모델이 MC에 사용되기 시작함
    - 문맥의 작은 부분에 집중 가능하며, 그 정보를 fixed-size vector로 표현

- BiDAF : Bi-Directional Attention Flow
    - multi-stage hierarchical process
    - context의 서로 다른 수준의 세분성(granularity)을 represenet
    - context 요약 없이 query-aware context를 represent
    - query-aware context : 질문과 관련된 context

# 2. Introduction
- Attention mechanism은 target의 context paragraph를 잘 이해하게 해준다.
- Attention mechanism이 과거에 가졌던 특징
    - context를 fixed-size vector로 요약하여 attention weight 계산(질문에 가장 관계된 문맥정보를 추출)
    - attention vector는 계속 update
    - uni-directional

- BiDAF
    - hierarchical multi-stage architecture
    - context의 서로 다른 수준의 세분성을 represenet
    - char/word/contextual embedding 사용

- BiDAF의 장점
1. attention layer가 문맥을 fixed-size vector로 요약하는 것에 사용되지 않음. 
    - 과거의 모델은 data iteration으로 학습했지만, BiDAF는 이전 time step의 attention layer를 사용
    - 이전 layer에서 계산된 attended vector를 다음 모델로 flow하게 해줌. 이 방법을 통해 요약으로 인한 정보손실이 줄어들게 됨
2. memory-less attention
    - attention 학습에 이전 attention layer를 사용하므로 효율적
    - 따라서 그 자원을 query와 context의 attention 학습, 모델이 query-aware context 학습하는 것에 더 집중할 수 있음. 
    - 또한, 이전의 잘못된 attention의 영향을 받지 않게 됨

# 3. Model
###6개의 layer로 이루어진 hierarchical multi-stage process
![model](https://files.slack.com/files-pri/T1J7SCHU7-F9DKE1BK9/m1.png?pub_secret=6b08024f7b)
- Character Embedding Layer 
    - charCNN을 이용하여 word를 vector로 만들어줌
    - character에 ID vector를 부여하고 CNN에 넣어서 word를 예측하는 방식으로 학습.
    - CNN output을 pooling으로 차원을 줄여 embedding으로 사용

- Word Embedding Layer 
    - pre-trained word embedding model러 word를 vector로 만들어줌
    - 논문에서는 GloVe 사용

- Contextual Embedding Layer 
    - char embedding과 word embedding을 concatenate한 후 2 layer highway network를 통과시킴
    - word 주변의 contextual cues(문맥적 단서)를 사용하여 단어의 embedding을 재정의 
    - BLSTM을 통해 주변 문맥을 파악할 수 있게 함
    - $$H$$ = Context의 context matrix, $$U$$ = Query의 context matrix

- Attention Flow Layer
    - query와 context vector를 연결시키고, 각 단어마다 문맥 속의 query-aware feature vectors를 만듦
- Modeling Layer 
    - RNN을 통하여 context scan
- Output Layer
    - query에 대한 answer을 ouput

# 4. Related work
# 5. Question Answering Experiment
![result1](https://files.slack.com/files-pri/T1J7SCHU7-F9CH8EC9J/r1.png?pub_secret=511e9eb39c)
![result2](https://files.slack.com/files-pri/T1J7SCHU7-F9CMDH6LD/r2.png?pub_secret=a327e1776b)
![result3](https://files.slack.com/files-pri/T1J7SCHU7-F9C1NCXT3/r3.png?pub_secret=f63c00f2e4)
![result4](https://files.slack.com/files-pri/T1J7SCHU7-F9CHV2TQA/r4.png?pub_secret=4fac357147)

# 6. Cloze Test Experiment
![result5](https://files.slack.com/files-pri/T1J7SCHU7-F9CEY73NX/r5.png?pub_secret=e035b0a44a)
# 7. Conclusion

# 8. Reference
- [https://arxiv.org/abs/1611.01603](https://arxiv.org/abs/1611.01603)
- Ybigta deepNLP-study