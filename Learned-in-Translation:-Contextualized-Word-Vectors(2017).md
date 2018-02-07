# Abstract
- contextualize word vectors하기 위하여 machine translation을 위한 attentinal seq2eq 모델의 deep-LSTM을 사용
- **contextualize = 문맥화하다
- 이렇게 만들어진 context vector(CoVe)가 NLP모델의 성능을 좋게 만들었다.
- 번역모델의 Encoder를 Featrue Extractor로 사용하자는 논문 by 조재민님

# Introduction
- 이미지 분야에서 pretrained 된 CNN이 다른 분야에 적용되어 더 좋은 성능을 낸 것처럼 pretrained된 NLP Encoder를 사용하면 어떨까?
- **(원문 :  the successful transfer of CNNs trained on ImageNet to other tasks in computer vision)
- large amounts of unlabeled training data로 부터 word vector형태의 information으로 바꾼 덕분에 다양한 연구가 가능했다.
- The ability to share a common representation of words in the context of sentences 
- 그렇다면, LSTM-based encoder는 다른 NLP모델에서 많이 사용하므로 이를 활용하자!
- 요약하자면, 한 곳에서 잘 trained된 Encoder는 다른 모델에 적용되어도 좋은 효과를 발휘할 것이다.

### 간략한 모델 설명
![architecture](https://files.slack.com/files-pri/T1J7SCHU7-F95FQ9EBC/1.png?pub_secret=cda280ac4b)
- 다른 번역모델에서 학습된 Encoder를 다른 NLP모델에 붙여줌을 통해서 CoVe를 만듦(Encoder가 context를 만드는 역할)
- **(원문 : We append the outputs of the MT-LSTMs, CoVe, to the word vectors typically used as inputs to these models)
- 단지 word2vec이나 GloVe를 통해서만 학습된 word vector를 사용하는 것보다 좋은 효과
- MT-LSTM(Encoder를 학습하는 번역 모델)의 data set이 많을수록, CoVe를 사용하는 다른 모델의 성능 개선
- MT가 text classification and question answering과는 관련없어 보이지만, 문맥을 이해한다는 점에서 효과적
- the state of the art!

# Model
## Architecture
![architecture](https://files.slack.com/files-pri/T1J7SCHU7-F95FQ9EBC/1.png?pub_secret=cda280ac4b)
- LSTM, char-CNN, highway Network 사용

### char-CNN
- input : embedding한 characters를 이어붙인 matrix 
- filter : n-gram의 역할, 100~1000개의 filter를 가짐
- max-pooling 사용

### highway network
![highway](https://files.slack.com/files-pri/T1J7SCHU7-F8Y783T3P/highway.png?pub_secret=978ef53ff1)
- residual network의 상위호환버전, LSTM의 memory cell과 비슷한 역할
- main path와 shortcut path의 반영비율을 조정

# Experimental Setup
![dataset](https://files.slack.com/files-pri/T1J7SCHU7-F8YUELVL6/dataset.png?pub_secret=c821de52a5)

- 평가척도 : PPL
    - PPL(Perplexity of a model over a sequence )
    - ![ppl](https://files.slack.com/files-pri/T1J7SCHU7-F8Y0D2Y91/ppl.png?pub_secret=09ccdf19be)
    - NLL(Negative log-likelihood)
    - ![nll](https://files.slack.com/files-pri/T1J7SCHU7-F8Y6T28A1/nll.png?pub_secret=c5d85f9b2f)
    - ![rnnlm](https://files.slack.com/files-pri/T1J7SCHU7-F8Y3G4Q1J/rnnlm.png?pub_secret=3c6ad31905)

- English Penn Treebank 를 사용하여 hyperparmeter를 조정한 후, 이것을 다른 언어에 적용
- singleton word 만 <unk>로 바꿈

### Optimization
![architecture2](https://files.slack.com/files-pri/T1J7SCHU7-F8Y3JUETC/architecture2.png?pub_secret=d34c04a649)
- stochastic gradient descent 방식으로 오차역전파 
- train for 25 epochs on non-Arabic and 30 epochs on Arabic data
- dropout 방식 사용
    - probability 0.5 on the LSTM input-to-hidden layers (except on the initial Highway to LSTM layer) and the hidden-to-output softmax layer.
- gradient norm <= 5
- cluster = ceiling(square_root(V))

# Result
![result](https://files.slack.com/files-pri/T1J7SCHU7-F8Y3PK2QJ/result_table.png?pub_secret=608c35e027)
- 같은 아키텍쳐에 word/morph-based input 보다 char-based input이 성능이 좋음

### English Penn Treebank
![result1](https://files.slack.com/files-pri/T1J7SCHU7-F8XCFANGG/result1.png?pub_secret=03e5bde7c4)
- Small Model의 경우 기존의 성능을 뛰어넘었다.(구체적인 지표는 보여주지 않음)
    - Small Model : 200개의 hidden unit(word embedding size = 200)
- Large Model의 경우 기존보다 paramter가 60% 줄어들었다.
    - Large Model : 650개의 hidden unit(word embedding size = 650)

### Other Language
![result2](https://files.slack.com/files-pri/T1J7SCHU7-F8Y5TRL1K/result2.png?pub_secret=45ebdd66a6)
- MLBL model(2014, Botha)와 비교했을 때도 확연히 적은 수의 parameter로 성능이 좋았다.
    - MLBL 모델도 역시 LSTM을 사용
- significant perplexity reductions even on English when V(vocabulary의 크기) is large
- do not observe significant differences going from word to morpheme LSTMs on Spanish, French, and English

# Discussion
### Learned Word Representation
![result3](https://files.slack.com/files-pri/T1J7SCHU7-F8XFVHEJV/result3.png?pub_secret=03eda553eb)
- highway layer가 있는 것이 학습을 더 잘했음
- OOV word도 학습을 잘함

### Learned Character N-gram Representation
![result4](https://files.slack.com/files-pri/T1J7SCHU7-F8Y2B0VCL/result4.png?pub_secret=f5d4c3139f)
- char-CNN 을 사용했을 때, 형태소가 잘못 tagging되는 경우가 많았음
- prefix, suffix, hypenated를 각각 구별함
    - **prefix = 접두사, suffix = 접미사, hyphenated = 하이픈으로 연결된 단어

### Highway Layer
![result5](https://files.slack.com/files-pri/T1J7SCHU7-F8Y2E2E3E/result5.png?pub_secret=dd3dfdf1ac)
- MLP의 성능은 정말 별로다.
- 1개의 highway layer만 가진 것이 제일 성능이 좋다.
- max-pooling 이전에 convolution layer를 더 쌓아도 성능이 좋아지지 않는다.
- CNN 없이 highway network만 사용하면 소용없다.

### Effect of Corpus/Vocab size
- corpus의 크기가 커지면, perplexity reduction비율이 줄어든다.
- 하지만, corpus의 크기가 커지면 모든 경우에서 char-CNN이 성능이 좋아진다.

### Further Observation
#### 이후 여러가지 시도에 대한 보고
- Combining word embeddings with the CharCNN’s output to form a combined representation of a word (to be used as input to the LSTM) resulted in slightly worse performance 
- 다른 모델보다 시간은 오래걸리지만, GPU사용 효율성이 증가한다.

# Reference
- https://www.aaai.org/ocs/index.php/AAAI/AAAI16/paper/viewFile/12489/12017
