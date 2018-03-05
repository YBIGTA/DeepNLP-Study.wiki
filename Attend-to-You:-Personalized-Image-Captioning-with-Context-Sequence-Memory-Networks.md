# 1. Introduction
- 이미지에 대한 알고리즘 뿐만 아니라 자연스러운 문장을 만들기 위해 이미지에 대한 해석과 언어 모델을 연결시켜야 됐다.
- 해당 논문은 image captioning에서 개인화 문제를 다룬다.
- 논문에서는 **유저가 사용하는 단어와 문체**를 고려해 이미지에 대한 묘사를 만들어낸다. 
- 초점을 맞춘 task는 **해쉬 태그 예측**과 **포스트 생성**이 되겠다. (이모티콘도 포함)
- *context sequence memory network* 즉 *CSMN*을 제시하겠다.
- 두 task 모두 word sequence 예측으로 볼 수 있기 때문에 dict만 바꾸면서 같은 model을 사용했다.
- 다만, 해쉬 태그를 순서가 없다고 간주하지 않고 게시글과 같이 순서가 있다고 전제했다.

# 4. The Context Sequence Memory Network
![Imgur](https://i.imgur.com/NdPFKhP.png)
- 인풋은 특정 유저의 query image $$I_q$$이고 아웃풋은 문장이다. $${y_t}=y_1,...,y_T$$
- 즉, $${y_t}$$는 해쉬 태그와 게시글에 대응한다.
- 선택적인 인풋은 메모리에 더해지는 해당 유저의 활성 단어들과 같은 context 정보이다.
## 4.1. Construction of Context Memory
- 세 가지 종류의 context 정보를 저장하기 위해 메모리를 만들었다. 
 1. 쿼리 이미지에 대한 표현을 위한 *image memory*
 2. 유저의 이전 게시글을 기반으로 하고 TF-IDF로 가중치를 둔 D개의 빈번한 단어들에 대한 *user context memory*
 3. 이전에 생성된 단어들에 대한 *word output memory*
- 메모리에 대한 각각의 인풋은 인풋과 아웃풋 memory representation으로 임베딩된다. 이에 대해 위첨자 a와 c를 각각 쓰겠다.

**Image Memory**
- ImageNet 2012 dataset에 대해 pretrained된 ResNet101을 이용해 이미지를 표현했다.
- 두 개의 다른 description을 사용했는데 하나는 res5c layer의 feature maps와 pool5 feature vectors이다.
- res5c의 feature map $$I^{r5c}$$은 모델이 spatial attention을 사용할 때 유용했고 pool5의 feature $$I^{p5}$$는 이미지의 feature vector로 사용됐다.
- 그래서 pool5는 single memory cell에 삽입되었지만 rec5c feature map은 49개의 cell들을 차지한다.
- 이미지 memory vector $$m_{im}$$은 다음과 같다.

$$m_^{a/c}_{im,j}=ReLU(W^{a/c}_{im}I^{r5c/p5}_j+b^{a/c}_{im})$$

- input memory와 output memory 모두 같고 r5c와 p5 모두 같아서 편의상 위와 같이 한번에 썼다. (논문에서도 약간 이런 식으로 함...)
- 아래 나오는 식들은 res5c feature를 사용한다는 걸 가정한다.

**User Context Memory**
- $${u_i}^D_{i=1}$$을 유저의 이전 게시글에서 가장 빈번한 D개의 단어들이라고 정의한다.
- $${u_i}^D_{i=1}$$을 점수를 감소시키면서 user context memory에 인풋으로 넣는다.(CNN을 나중에 더 효과적으로 사용하기 위해서라고 한다.)
- context memory는 유저의 활성 단어들 혹은 해쉬 태그를 이용한 문체에 좀 더 집중해서 모델의 성능을 향상시킨다.
- $${u_i}^D_{i=1}$$을 만들 때는 단순히 가장 빈번한 단어만 고려하지 않았다. TF-IDF 점수를 이용했다. 즉, 많은 유저들이 흔하게 사용하는 단어는 사용하지 않았다는 뜻이다. 이렇게 한 이유는 그런 단어들이 개인화에 도움이 되지 않기 때문이다.
- user context memory vector $$m^{a/c}_us$$는 다음과 같다.

$$u^a_j=W^a_e u_j, u^c_j = W^c_e;y_j; j \in 1,...,D$$
$$m_^{a/c}_{us,j}=ReLU(W_h[u^{a/c}_j]+b_h)$$

- 