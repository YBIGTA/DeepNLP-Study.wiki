https://www.evernote.com/l/Adml-hMBX2NJ6qmjfps3tRnaGUOdXO1ENos

1. Intro

    - CNN을 이용하여 문장의 label을 분류하는 모델입니다.
      (**Ex. 감정분류에서 긍정/부정 등의 label)

    - word2vec을 이용합니다.
        - word2vec은 단어의 semantic한 특성을 공간에 표현합니다.

        - 따라서 의미적으로 비슷한 단어가 가까운 공간에 위치합니다(cosine similarity).

    - 매우 간단한 모델입니다. 따라서 바로 간단하게 끝내겠습니다.

2. Model

    - n개의 단어를 가진 문장

    - 단어 각각은 k차원 vector

    - 위 둘을 합쳐서 n*k의 matrix로 표현
    - window size h(단어 갯수)
    - ci = f(w · xi:i+h−1 + b).

        - 이때 함수 f는 non linear 함수(예를 들면 tanh)

    - 위 그림에서 가운데에 위치한 vector를 filter라고 한다.
        - window size를 바꿔가면서 여러 개의 filter 를 만들어낸다.

        - 이렇게 만들어낸 각 filter를 max-over-time-pooling한다.
          (**max-pooling = 각 값 중에서 최댓값만을 뽑아내는 것)

        - 이를 통해 각 filter  별로 가장 중요한 특성을 뽑아내자는 의미이다.

    - 마지막으로 fully connected layer에 집어넣어서 label에 대한 예측을 한다.
- 2.1 Regularization

    - dropout과 weight vector에 대한 L2-정규화 사용
    - dropout
        - dropout을 통해 hidden unit의 일부를 확률적으로 버림으로써, hidden unit간에 correlated 되는 걸 막음.
        - z = [ˆc1, . . . , cˆm]
            - m개의 filter를 통해 얻은 max pooled 된 값을 성분으로 하는 벡터
        - y = w · (z ◦ r) + b
            - r의 성분은 Bernouli(p)를 따른다.
            - **즉, 마지막 값을 다 넣는 것이 아니라 p의 확률로 베르누이분포를 따르는 것만 선택

        - 따라서 unmasked된 unit을 통해서만 back propagation이 이뤄진다.
        - test 할 때도, wˆ = pw을 이용한다.
    - L2-Normalization
        - ||w|| > s인 경우, ||w|| = s 가 되도록 rescale한다.(**너무 비중이 커지지 않도록)

    - **질문 : 뒤에서 p의 확률로 선택을 하기 때문에 test할때도 p값을 곱해준다고 하는데, 왜 그런가? 
               그리고 원래 dropout이 그런가?

3. Datasets and Experimental Setup

    - **MR, SST1, SST2, CR은 무비데이터의 감정분류, 나머지는 의미적 분류


- 3.2 Pre-trained Word Vector

    - 이미 공개된 word2vec을 활용했다.

        - 구글 뉴스를 통해 학습된 word2vec
- 3.3 Model Variations

    - CNN-rand

        - 모든 단어가 random으로 세팅되며, 학습과정에서 수정된다.
    - CNN-static

        - 모든 단어를 미리 학습된 word2vec 이용한다. 학습 과정에서 word vector는 수정되지 않는다.

        - 기존 corpus에 없는 단어는 임의의 vector를 부여한다.
    - CNN-non-static

        - 미리 학습된 word2vec 이용하지만, 학습과정에서 fine-tuning 된다.
    - CNN-multichannel
        - static과 non-static을 함께 이용한다. 즉, CNN의 channel 개념을 적용한다.
        - back propagation은 두 개의 채널 중에서 non-static channel만 학습된다.

4. Results and Discussion

    - random initialize model은 성능이 좋지 않았다.

    - 기본 static model도 성능이 꽤나 좋아서, word2vec이 단어의 semantic한 특성을 잘 담고 있다고 생각된다.

    - 학습과정에서 fine tuning을 하는 것이 역시 대부분의 경우에 가장 성능이 좋았다.
- 4.1 Multichannel vs. Single Channel Models
    - multichannel이 overfitting 방지하면서 데이터 셋에 적절히 fitting 될 것이라고 생각하였다.

    - 생각과는 달랐으며, single channel로 non static 모델 쓰는게 더 괜찮은 경우도 많았다.

    - **질문 : 채널의 의미가 무엇?
               채널을 word translation할 때 사용?? 
               
- 4.2 Static vs. Non-static Representations

    - **corpus에 없는 단어에 임의의 벡터를 준 것이 좋은 성능을 보일 때도 있지만,
        대체적으로 static과 nonstatic이 더 좋은 성능
    - non-static을 쓰는 것이 주어진 task에 좀더 적절하게 word vector를 바꿔주었다.
    - word2vec 모델 자체가 문맥적인 것을 학습하기 때문에 의미가 반대여도 가까운 공간에 존재할 수 있다.

        - 이러한 부분이 non-static 모델에서는 수정된다.

    - 또한, 기존에 학습된 word2vec에는 없던 token들도 의미적인 특성을 갖도록 학습된다.