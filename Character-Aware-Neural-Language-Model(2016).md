# Abstract
- CNN, highway Netwook, LSTM, RNN-LM 모델 사용
- 형태소가 많은 언어에 유리(아랍어, 체코어, 프랑스어, 독일어, 스페인어, 러시아어 등)
- character 단위의 모델링은 semantic, orthographic information을 동시에 알아낼 수 있음

# Introduction
- Penn Treebank corpus 분석시에 parameter를 60% 줄일 수 있었다.
- 형태소가 많은 언어에서 이 모델이 더 적은 parameter로도 성능이 좋았다.

# Model
### Architecture
![architecture](https://files.slack.com/files-pri/T1J7SCHU7-F8Y07F6R2/1.png?pub_secret=dbbe3eb60e)
### RNN
### LSTM
### RNN-LM
### char-CNN
### highway network

# Experimental Setup
### Optimization

# Result
### English Penn Treebank
### Other Language

# Discussion
### Learned Word Representation
### Learned Character N-gram Representation
### Highway Layer
### Effect of Corpus/Vocab size
### Further Observation

# Reference
- https://www.aaai.org/ocs/index.php/AAAI/AAAI16/paper/viewFile/12489/12017
