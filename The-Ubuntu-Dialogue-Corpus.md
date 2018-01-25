# A Large Dataset for Research in Unstructured Multi Turn Dialogue Systems


대화 시스템 개발에 Ubuntu Dialogue Corpus를 사용한 이유와
이 코퍼스를 어떻게 활용하였는지에 대해 설명하는 논문
TF-IDF와 RNN과 LSTM로 siamese network를 구성하여 모델 구축
<br></br>

## Ubuntu Dialogue Corpus

* Ubuntu 채팅 로그 1에서 추출
* 한 약 1 백만 명의 2 인 대화로 구성
* 다양한 우분투 관련 문제에 대한 기술 지원 대화
* 대화는 평균 8 턴, 최소 3 턴
<br></br>

### 장점
* multi-participant가 아닌 dyadic conversation (두명의 사람만이 참여하는 대화)
* 많은 양의 데이터
* 여러 턴 동안 지속되는 대화
* Task-specific domain
<br></br>

### Dataset Creation
코퍼스는 기본적으로 다자간의 대화로 이루어져 있어서 이를 dyadic conversation(일대일 대화) 형태로 뜯어내야 할 필요가 있음
대화는 각 채널에서 여러사람들이 특정 주제에 대해 실시간으로 이루어짐

<a href="https://imgur.com/KKA2FLX"><img src="https://i.imgur.com/KKA2FLX.png" title="source: imgur.com" /></a>

* 첫 번째 단계는 모든 메시지를 (시간, 발신자, 수신자, 발언자)의 4 개 튜플로 분리.<br></br> 하지만 메시지의 받는 사람을 찾는 것이 항상 쉬운 것은 아님. <br></br>대부분의 경우 수신자가 발화의 첫 번째 단어이지만, 때로는 초기 질문의 경우에는 끝 부분에 위치하거나 전혀 위치하지 않음.<br></br> 이 문제를 해결하기 위해 현재와 이전 날짜의 사용자 이름 사전을 만들고 각 단어의 첫 번째 단어와 해당 단어를 비교.<br></br> 일치하는 단어가 발견되고 단어가 매우 일반적인 영어 단어와 일치하지 않으면 이 사용자는 메시지의 수신자로 간주됨.<br></br> 일치하는 항목이 없으면 메시지가 초기 질문이고받는 사람 값이 비어 있다고 가정.

### Dataset Creation

* 사용자가 초기 질문을 게시하고 여러 사람이 답변을 다르게 응답하는 경우가 종종 있음.<br></br> 이 경우 첫 번째 사용자와 회신 한 사용자 간의 각 대화는 별도의 대화로 처리됨.<br></br> 이것은 몇 가지 대화 상자에서 초기 질문을 여러 번 표시하는 부작용이 있음.<br></br> 그러나 이러한 경우의 수는 데이터 세트의 크기에 비해 매우 작음.

* 또 다른 문제는 두 사용자간에 대화를 구분할 때 발언 시간이 고려되지 않는다는 것.<br></br> 두 명의 사용자가 여러 시간 또는 며칠에 걸친 대화를 가지고 있더라도 단일 대화로 처리됨.<br></br> 그러나 그러한 대화는 거의 없음.

### TestSet Generation

* 우분투 대화 코퍼스 대화의 2 %를 무작위로 선택
* 각 대화에서 한 쌍의 (context, response, flag) 트리플을 추출하도록 추가 처리
* flag는 응답이 주어진 문맥 다음의 실제 다음 발화 였는지 여부를 나타내는 부울 변수
* response는 정확하게 식별하려는 목표(출력) 발언
* context는 응답 이전에 대화에 나타나는 발화의 순서로 구성

다른 트리플은 테스트 세트에서 다른 곳으로부터 무작위로 샘플링 된 잘못된 응답을 포함하는 한 쌍의 트리플을 생성한다.<br></br> flag는 첫 번째 경우에는 1로 설정되고 두 번째 경우에는 0으로 설정된다.
<br></br>

닫는 문장과는 달리 대화의 모든 부분을 예측하는 것을 학습하기를 원하므로 테스트 세트의 대화에 대한 다양한 컨텍스트를 고려한다.<br></br> 
문맥 크기는 간단한 공식을 사용하여 확률 적으로 결정된다.

<a href="https://imgur.com/TO7p1wX"><img src="https://i.imgur.com/TO7p1wX.png" title="source: imgur.com" /></a>

* C는 최대 문맥 크기 (20)
* t는 해당 대화의 실제 길이 (c < t-1)
* n은 무작위로 샘플링 된 문맥 길이에 상응하는 난수, C에 반비례하도록 선택됨

### Evaluation Matrix
recall and precision metrics <br></br>
R@k -> 가장 가능성있는 k 개의 응답을 선택하고, 실제 응답이 k 개의 후보 중 하나 인 경우 정답으로 인정

## Model
<br></br>

훈련 데이터도 테스트 세트와 동일한 형식으로 Ubuntu Dialogue 코퍼스 전체를 처리하여 대화에서 (컨텍스트, 응답, 플래그) 트리플을 추출한다.<br></br> 훈련 세트의 경우, 문맥 길이를 샘플링하지 않고 대신 이전 발화를 문맥으로하여 잠재적인 응답으로 각 발화 (3번째 발언에서 시작)를 고려.<br></br> 그래서 길이 10의 대화는 8 가지 훈련 예제를 산출한다.<br></br> 중복되는 부분이 있어 분명히 독립적이지는 않지만 데이터 세트의 크기를 감안할 때 사소한 문제로 간주
<br></br>

### TF-IDF
<a href="https://imgur.com/uGkuszS"><img src="https://i.imgur.com/uGkuszS.png" title="source: imgur.com" /></a>
* f (w, d)는 단어 w가 문맥 d에 나타난 횟수
* N은 총 대화 수
* 분모는 단어 w가 나타나는 대화 수의 수
<br></br>
분류를 위해, TF-IDF 벡터는 문맥 및 후보 응답 각각에 대해 먼저 계산된다.<br></br> 후보 응답 벡터들의 세트가 주어지면, 문맥 벡터와 가장 유사한 코사인 유사성을 갖는 것이 출력으로 선택된다.

### RNN
<a href="https://imgur.com/lbwcgMH"><img src="https://i.imgur.com/lbwcgMH.png" title="source: imgur.com" /></a>

* Use RNNs for an encoder and decoder
* The ﬁrst RNN is used to encode the given context
* The second RNN generates a response by using beam-search, where its initial hidden state is biased using the ﬁnal hidden state from the ﬁrst RNN.

Utilize a siamese network consisting of two RNNs with tied weights to produce the embeddings for the context and response. 
<br></br>
The hidden state of the RNN is updated at each step, and the ﬁnal hidden state represents a summary of the input utterance.
<br></br>
Using the ﬁnal hidden states from both RNNs, we then calculate the probability that this is a valid pair.

<a href="https://imgur.com/FaXigI1"><img src="https://i.imgur.com/FaXigI1.png" title="source: imgur.com" /></a>
<a href="https://imgur.com/Ka4NVYd"><img src="https://i.imgur.com/Ka4NVYd.png" title="source: imgur.com" /></a>

where the bias b and the matrix M ∈ R^d×d are learned model parameters. <br></br>
This can be thought of as a generative approach; given some input response, we generate a context with the product c_0 = Mr, and measure the similarity to the actual context using the dot product. <br></br>
This is converted to a probability with the sigmoid function.<br></br> 
The model is trained by minimizing the cross entropy of all labeled (context, response) pairs: where||θ||F 2 is the Frobenius norm of θ ={M,b}. In our experiments, we use λ = 0 for computational simplicity. 


* Siamese NNs are popular among tasks that involve finding similarity or a relationship between two comparable things.
* Siamese architectures are good in these tasks because
    * Sharing weights across subnetworks means fewer parameters to train for, which in turn means less data required and less tendency to overfit.
    * Each subnetwork essentially produces a representation of its input. (“Signature Feature Vector” in the picture.) If your inputs are of the same kind, like matching two sentences or matching two pictures, it makes sense to use similar model to process similar inputs. This way you have representation vectors with the same semantics, making them easier to compare.


### LSTM
RNN 모델과 같은형태에서 hidden model만 LSTM으로 변경<br></br>
hyper-parameter configuration은 RNN 모델과 독립적으로 optimized


## Result
<a href="https://imgur.com/UIVNq4H"><img src="https://i.imgur.com/UIVNq4H.png" title="source: imgur.com" /></a>
<a href="https://imgur.com/pRoNzl9"><img src="https://i.imgur.com/pRoNzl9.png" title="source: imgur.com" /></a>


# Presentation Note

- siamese network
  - 데이터셋도 비슷하고 모델도 비슷한데 독립적으로 학습시켜서 비교를 할 때 사용된다. 
  - 데이터셋은 독립적이지만 파라미터는 공유를 한다. 
  - 적은 데이터셋으로도 좀 더 효율적으로 학습할 수 있다.

- Frobenius norm : L2 norm이랑 같다. (추측)