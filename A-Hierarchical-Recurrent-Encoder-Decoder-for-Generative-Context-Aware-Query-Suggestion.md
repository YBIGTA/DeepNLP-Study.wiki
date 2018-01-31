# 1. Introduction
- generative한 통계 모델을 제시했다.
- 많이 발생한 쿼리뿐만 아니라 training data에서 보지 못한 쿼리 역시 synthetic하고 맥락을 아는 모델이다. 
- 주어진 순차적인 쿼리를 prefix로 가정하고, prefix 다음에 올 가장 확률이 높은 순차적인 단어를 예측한다.
- 쿼리 suggestions은 주어진 하나 이상의 쿼리에 대해 가능성 있는 연속적인 단어를 샘플링해서 얻어낼 수 있다.
- 예를 들어, 유저 쿼리 세션이 cleveland grallery -> lake erie art와 같이 두 가지 쿼리로 이루어져 있다면, 모델은 순서대로 cleveland, indian, art, $$\circ$$을 예측한다. ($$\circ$$은 end-of-query symbol)
- suggestion은 첫번째 쿼리로 봤을 때 cleveland의 concept이 적절하기 때문에 contextual하다. 그래서 모델은 단지 최근의 쿼리에만 의존하지 않는다. 그리고 만들어진 쿼리는 training set에 있을 필요가 없기 때문에 synthetic하다.
- count-based 모델과 달리 하나의 단어들, 쿼리, 순차적인 쿼리를 임베딩에 할당해 data sparsity를 피했다.
- 우리 모델은 메모리를 많이 차지하지 않고 쿼리 세션에서 end-to-end 학습될 수 있다.


# 2. Key Idea
- suggestion 모델은 쿼리 사이의 근본적인 유사도를 알아내야 한다.
- 해당 논문에서는 문법적인이고 의미적인 특성을 인코딩하는 임베딩을 이용해서 어떻게 쿼리의 유사도와 쿼리 term의 유사도를 알아내는지에 초점을 맞췄다.
- 모델로 학습시킨 임베딩의 벡터들은 유사한 주제일 수록 가까이에 있다.
- 일반적으로 구절에 대한 벡터 표현은 단어들의 벡터를 평균내서 얻지만, 쿼리에서 단어의 순서는 중요하기 때문에 RNN을 이용했다.
- RNN을 이용한 인코딩과 디코딩은 이전 쿼리에 대해 다음 쿼리를 예측하는데 쓰일 수 있다.
![Imgur](https://i.imgur.com/Qile1ni.png)<p>
모델은 연속적인 쿼리인 cleveland gallery와 lake erie art 사이의 mapping을 학습한다.
- 테스트 시 유저의 쿼리는 인코딩 되고 가능성 있는 연속적인 단어로 디코딩 된다.
- 비록 강력하지만...그런 mapping은 pairwise해서 쿼리의 context를 잃게 된다. 
- 쿼리의 예측을 조건화하기 위해 session-level RNN을 query-level RNN encoder에 추가했다.<p>
**The hierarchical recurrent encoder-decoder (HRED) for query suggestion**<p>
![Imgur](https://i.imgur.com/VMSD3OD.png)<p>
- query-level RNN은 쿼리를 인코딩하고, session-level RNN은 쿼리 인코딩을 인풋으로 받아 자신의 recurrent state를 업데이트한다.
- session-level recurrent state는 과거 쿼리를 학습한 요약이다.
- decoder RNN은 session-level recurrent state를 인풋으로 받아서 다음에 나올 쿼리를 contextual하게 만들어낸다.

- query-level encoder RNN은 비슷한 쿼리를 임베딩 공간에서 비슷한 벡터로 mapping한다.
- mapping은 쿼리에서 나오는 단어들이 model의 vocabulary에 나타나는 한, training data에서 보지 못했던 쿼리를 일반화한다. (training에 없던 것도 맞출 수 있게 해준다는 소리인 듯)
- 이러한 방법은 모델이 드문 쿼리에 대해 단순히 동시에 발생했던 쿼리를 예측했던 걸 넘어서 더 유용하고 일반적인 formulation에 mapping하게 만들어준다.


# 3. Mathematical Framework

## 3.2 Architecture
- hierarchical recurrent encoder-decoder는 위의 그림과 같다.
- forward에서 query-level encodings, session-level recurrent states, 각각의 쿼리에서 log-likelihood를 계산한다.
- backward에서는 gradients가 계산되고, parameter들이 업데이트된다.

### 3.2.1 Query-Level Encoding
- training session S에 있는 각각의 쿼리 $$Q_m = {w_{m,1},...,w_{m,N_m}}$$($$m$$은 쿼리의 순서, $$N_m은 쿼리의 길이$$)에 대해 query-level RNN은 쿼리의 단어를 순차적으로 읽고 hidden state를 GRU를 이용해 업데이트 한다.
- 요약하자면, query-level RNN encoder는 쿼리를 고정된 길이의 벡터로 mapping한다.
- parameter들은 공유되므로 recurrent state는 쿼리에 대해 general하고 contextual한 representation을 갖게 된다.

### 3.2.2 Session-Level Encoding
- session-level RNN은 쿼리 representation의 sequence(query-level RNN의 가장 마지막에 있는 recurrent state)를 인풋으로 받아서 session-level recurrent states를 계산한다.
- 역시 GRU를 사용한다.
- session-level recurrent state $$s_m$$는 m번째까지의 쿼리에 대해 요약한다.
- $$s_m$$은 이전 쿼리의 순서에 대해 민감하기 때문에 순서에 의존하는 reformulation을 인코딩한다.
- 게다가 query vector를 인풋으로 받기 때문에 쿼리 내에 있는 단어의 순서에도 민감하다.

### 3.2.3 Next-Query Decoding
- RNN decoder는 $$Q_{1:m-1}$$이 주어졌을 때 다음 쿼리$$Q_m$$을 예측한다.<p>
$$P(Q_m|Q_{1:m-1})=\prod^{N_m}_{n=1}P(w_n|w_{1:n-1},Q_{1:m-1})$$
- 이전 쿼리에 대한 조건화는 RNN decoder의 recurrence를, $$s_{m-1}$$의 non-linear transformation을 통해 초기화함으로써 이루어진다.<p>
$$d_{m,0}=tanh(D_{0S_{m-1}}+b_0)$$<p>
$$d_{m,0}$$은 decoder의 초기 recurrent state<p>
- recurrence는 다음과 같은 form을 갖는다.<p>
$$d_{m,n}=GRU_{dec}(d_{m,n-1},w_{m,n}), n=1,...,N_m$$<p>
$$GRU_{dec}$$는 decoder GRU, recurrent state $$d_{m,n-1}$$는 다음 단어 $$w_{m,n}$$의 확률을 계산하는데 사용된다.
- 다음 단어 $$w_{m,n}$$에 대한 확률은 다음의 식으로 계산된다.<p>
![Imgur](https://i.imgur.com/MtCWJou.png)<p>
$$o_v$$는 v의 embedding, $$\omega$$는 함수이다.<p>
$$\omega(d_{m,n-1},w_{m,n-1})=H_o d_{m,n-1}+E_o w_{m,n-1}+b_0$$<p>
$$H_o$$와 $$E_o$$은 parameter, 만약 $$o_v$$가 vector $$\omega(d_{m,n-1},w_{m,n-1})$$과 가까이 있다면 모델 내에서 $$w_{m,n}은 높은 확률을 갖는다.$$

## 3.3 Learning
- model의 parameter들은 encoder GRU, decoder GRU, session GRU 3개의 GRU의 parameter들로 구성되어있다.
- output parameter들은 $$H_o,E_o,b_o,o_i$$이다.
- 위의 parameter들은 session S의 log-likelihood를 최대화하도록 학습된다.
![Imgur](https://i.imgur.com/auwd8PB.png)

## 3.4 Generation and Rescoring
**Generation**<p>
- 유저가 쿼리를 순서대로 입력하면, 쿼리 suggestion은 쿼리 $$Q\*$$이다.<p>
$$Q\*=argmax_{Q\in \mathcal{Q}}P(Q|Q_{1:M}$$<p>
$$\mathcal{Q}$$는 가능한 쿼리 공간<p>
*Example*<p>
![Imgur](https://i.imgur.com/VMSD3OD.png)<p>
- 유저가 cleveland gallery -> lake erie artist라는 쿼리를 입력했다고 해보자.
- 쿼리 내에 있는 단어들은 GRU를 통해 query-level encoding이 된다. 따라서 쿼리 vector인 $$q_{cleveland gallery}$$와 $$q_{lake erie art}$$를 얻게 된다.
- 그 다음, 쿼리 벡터에 GRU를 이용해 session-level recurrent state를 계산한다. 이를 통해, 두 개의 session-level recurrent state인 $$s_{cleveland gallery}$$와 $$s_{lake erie art}$$를 얻는다.
- 마지막 session-level recurrent state를 초기 decoder input으로 넣는다.(tanh 이용)
- beam search 크기가 1이라고 가정하자.
- 첫번째 단어인 $$w_1$$이 나올 확률은 softmax를 이용해서 계산되는데, 이때 $$d_0$$와 $$w_0$$는 null vector이다. (논문에서 언급은 안했지만 b_0는 1로 초기화해서 $$O_v$$를 거의 그대로 유지하는 것 같다.) 
- 가장 높은 확률을 가진 단어인 cleveland는 beam에 추가된다.
- 그 다음 decoder recurrent state인 $$d_1$$은 $$d_0$$와 $$w_1=cleveland$$를 이용해 decoder GRU에 의해 계산된다.
- $$d_1$$을 이용해 가장 가능성 있는 두번째 단어로 $$w_2=indian$$를 고를 수 있다.
- 과정은 반복되고 모델은 art를 고르고 $$\circ$$를 고를 것이다.
- $$\circ$$ 즉, end-of-query symbol이 나오게 되면 user에게 *cleveland*을 유저에게 보여주게 된다.




 

       
