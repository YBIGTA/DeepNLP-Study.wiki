https://arxiv.org/abs/1409.0473

# Summary

Alignment라는 이름으로 NLP에서 attention 개념을 처음으로 도입했다. 기존의 RNN encoder-decoder 모델이 fixed-length 벡터에 source sentence의 모든 정보를 담아야 했던 한계에서 벗어났다. 문장 길이가 길 때 번역 성능을 크게 향상시켰다.

# AS-IS

번역 모델에서 기존의 State-of-the-art는 여러 components로 이루어진 전통적인 phrase-based translation system이었다. Joshua Bengio가 2003년에 neural probabilistic language model을 발표한 뒤로, 뉴럴 네트워크도 번역 모델에 많이 쓰였다. 그러나 아직 뉴럴 네트워크는 기존 시스템에 서포트 모듈로 들어가거나 마지막 결과를 ranking or scoring 해주는 역할로 쓰일 뿐이었다.

Neural Machine Translation이라는 개념은 2013 ~ 2014년 경에 처음 등장했다. 기존 시스템에 비해 NMT는 하나의 모델로 번역 문제를 해결하겠다는 야망을 갖고 있다. 그러나 아직 기존 시스템의 성능을 뛰어넘는 결과를 내지는 못하였다.

# Problem

기존 NMT는 RNN encoder - decoder 모델이다. encoder는 source sentence의 정보를 fixed-length vector로 embedding하고, decoder는 이 embedding을 받아 번역 문장을 generate한다.

문제는 source sentence의 길이가 얼마나 길든 고정된 크기의 벡터로 embedding한다는 것이다. 문장이 길면 길어질 수록 담는 정보가 많은데, 이를 embedding할 때 정보의 손실이 발생할 것이다. 이 제약을 극복할 모델 아키텍쳐가 필요하다.

# Propose

![architecture](https://files.slack.com/files-pri/T25783BPY-F9667R007/screenshot_2018-02-07_17.01.57.png?pub_secret=2d39cfe137)

- Decoder : RNN with alignment model
  - encoder의 hidden state를 annotation이라고 한다.
  - 각각의 annotation과 decoder의 이전 hidden state를 조합하여 다음에 생성될 글자가 source sentence의 어디와 매칭될 것인지 결정하는 것을 alignment model이라고 부른다. 이 모델은 feedforward neural network를 쓴다. 이 결과를 energy라고 부르자.
  - energy를 softmax한 것이 각 source sentence의 단어에 대한 weight가 된다.
  - 이 weight에 따라 annotation들의 가중 평균을 내면 context vector가 된다.
  - 1. context vector 2. decoder의 이전 hidden state 3. decoder의 이전 단어가 decoder의 다음 hidden state를 결정한다.

- Encoder : Bidirectional gated RNN
  - bidirectional을 쓰는 이유 : bidirectional RNN의 forward와 backward RNN의 hidden state를 concatenate한 것을 해당 단어의 annotation이라고 부른다. RNN은 최근의 input을 강하게 기억하므로 annotation은 해당 input의 주위를 더욱 반영할 것이다. 이 때문에 이를 annotation이라고 부를 수 있다.

# Advantage

- cost function의 gradient가 soft alignment를 통해 backpropagate될 수 있다. 이 gradient는 alignment model과 전체 translation model을 동시에 학습시킨다.

- 처음의 가설 대로 RNN encoder - decoder 모델에 비해서 더 긴 문장에 대해 성능이 월등히 높은 것을 알 수 있다.
![figure2](https://files.slack.com/files-pri/T25783BPY-F94F1AV9N/screenshot_2018-02-07_17.20.49.png?pub_secret=a4d11071a9)

- 더욱이, 이 모델은 원문과 번역문 간 어떤 단어끼리 (soft)매칭되는지 alignment model도 번역과 동시에 학습한다.
프랑스어와 영어이기 때문에 대부분 monotonic하지만, 그렇지 않은 경우도 잘 캐치한다.
![figure3](https://files.slack.com/files-pri/T25783BPY-F966EUGKZ/screenshot_2018-02-07_17.21.16.png?pub_secret=baad5ad07b)

- 특정 task에 대해서는 기존 state-of-the-art인 복잡한 conventional phrase-based translation system (Moses) 보다도 높았다.
Moses가 parallel corpus 외에 monolingual corpus (418M words)도 사용하는 것을 감안하면 굉장한 성과이다.
![table](https://files.slack.com/files-pri/T25783BPY-F958A3HKP/screenshot_2018-02-07_17.21.33.png?pub_secret=d588ce94c3)

# Math

## Translation
Finding a target sentence y that maximizes the conditional probability of y given a source sentence x  

<img src="https://latex.codecogs.com/gif.latex?argmax&space;_yP(y|x)" title="argmax _yP(y|x)" />  

- x : source sentence
- y : target sentence

## Encoder - Decoder

### Encoder
<img src="https://latex.codecogs.com/gif.latex?h_t&space;=&space;f(x_t,&space;h_{t-1})" title="h_t = f(x_t, h_{t-1})" />  
<br />
<img src="https://latex.codecogs.com/gif.latex?c&space;=&space;g(\{h_1,&space;h_2,&space;...,&space;h_{T_x}\})" title="c = q(\{h_1, h_2, ..., h_{T_x}\})" />  
<br />
LSTM as f, <img src="https://latex.codecogs.com/png.latex?q(\{h_1,&space;h_2,&space;...,&space;h_{T_x}\})&space;=&space;h_{T_x}" title="q(\{h_1, h_2, ..., h_{T_x}\}) = h_{T_x}" />  


### Decoder

<img src="https://latex.codecogs.com/gif.latex?p(y)&space;=&space;\prod_{t=1}^Tp(y_t|\{y_1,&space;...,&space;y_{t-1}\},&space;c)" title="p(y) = \prod_{t=1}^Tp(y_t|\{y_1, ..., y_{t-1}\}, c)" />
<br />


in RNN


<img src="https://latex.codecogs.com/gif.latex?p(y_t|\{y_1,&space;...,&space;y_{t-1}\},&space;c)&space;=&space;g(y_{t-1},&space;s_t,&space;c)" title="p(y_t|\{y_1, ..., y_{t-1}\}, c) = g(y_{t-1}, s_t, c)" />

<br />


## Learning to Align and Translate

### Decoder
<img src="https://latex.codecogs.com/gif.latex?p(y_t|\{y_1,&space;...,&space;y_{t-1}\},&space;c)&space;=&space;g(y_{t-1},&space;s_t,&space;c)" title="p(y_t|\{y_1, ..., y_{t-1}\}, c) = g(y_{t-1}, s_t, c)" />
<br />
<img src="https://latex.codecogs.com/gif.latex?s_i&space;=&space;f(s_{i-1},&space;y_{i-1},&space;c_i)" title="s_i = f(s_{i-1}, y_{i-1}, c_i)" />
<br />
<img src="https://latex.codecogs.com/gif.latex?c_i&space;=&space;\sum_{j=1}^{T_x}&space;\alpha_{ij}h_j" title="c_i = \sum_{j=1}^{T_x} \alpha_{ij}h_j" />
<br />
<img src="https://latex.codecogs.com/gif.latex?\alpha_{ij}&space;=&space;\frac{exp(e_{ij})}{\sum_{k=1}^{T_x}{exp(e_{ik})}}" title="\alpha_{ij} = \frac{exp(e_{ij})}{\sum_{k=1}^{T_x}{exp(e_{ik})}}" />
<br />
<img src="https://latex.codecogs.com/png.latex?e_{ij}&space;=a(s_{i-1},&space;h_j)" title="e_{ij} =a(s_{i-1}, h_j)" />