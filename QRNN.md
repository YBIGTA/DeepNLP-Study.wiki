# Abstract

## lstm 에서 속도를 높인 모델

RNN 특히 LSTM 은 문서 분류나 언어 번역처럼 굉장히 긴 sequence도 학습할 수 있습니다. CNN 은 주로 이미지 처리에 쓰이지만 filter function 을 통해서 sequence가 있는 task에도 적용할 수 있습니다. 하지만 RNN 모델과 함꼐 쓸 떄 그 능력은 배가 됩니다.

이 논문에서는 nearal sequnce modeling 을 위한 QRNN의 개념을 제시했는데 내용은 아래와 같습니다. QRNN 은 CNN에서의 병렬처리 개념과 순서를 잘 반영하는 RNN의 개념을 이용하였씁니다. 그래서 LSTM 같은 좋은 모델보다도 계산 능력을 향상 시켰습니다.

## Model 설명

![model](https://preview.ibb.co/kDrsww/Quasi_Recurrent_Neural_Networks_The_Neural_Perspective_2018_01_24_23_26_14.png)

QRNN 의 각각의 layer는 CNN 에서의 convolution과 pooling layer 이 두개의 subcomponents로 구성되어 있습니다.


* Convolution layer - allows fully parallel computation across both minibatches and  sequence dimension

* pooling layer - lacks trainable parameters and allows fully parallel computation across minibatch and feature dimensions like pooling layers in CNNs

<a href="https://ibb.co/d3xw6w"><img src="https://preview.ibb.co/n34LYb/image.png" alt="image" border="0"></a>

input X 는 x1, ... xT 까지 n차원 벡터를 timestep T 만큼 정렬해놓은 sequence입니다.

<a href="https://imgbb.com/"><img src="https://image.ibb.co/dYyKRw/image.png" alt="image" border="0"></a><br />


<a href="https://imgbb.com/"><img src="https://image.ibb.co/dYyKRw/image.png" alt="image" border="0"></a><br />

그럼 T timesteps 와 m차원을 가진 sequence Z가 생깁니다.



다음 token을 예측하는 모델을 만드려면 filter는 다음 timestep들의 정보에 접근하면 안됩니다. -- 즉 미래를 맞추는데에 미래의 정보에 의존하면 안 된다!!

<a href="https://ibb.co/f1Hztb"><img src="https://preview.ibb.co/dUgQYb/image.png" alt="image" border="0"></a><br />

위의 그림에서 보듯이 넓이 k짜리 필터로 convolutioning을 하면서
 각 Zt는  x(t-k+1) through xt 에만 의존 합니다. 이 개념을 **masked convolution**(van den Oord et al., 2016) 이라고 합니다.

 * masked convolution - padding the input to the left by the convolution’s filter size minus one
https://theneuralperspective.com/2016/12/16/quasi-recurrent-neural-networks/


 Convolution filters of larger width effectively compute higher n-gram features at each timestep; thus
larger widths are especially important for character-level tasks.


**zone out?** https://www.google.co.kr/search?q=zone+out+deep+learning&client=safari&rls=en&dcr=0&source=lnms&sa=X&ved=0ahUKEwizt8aWv-7YAhVKHJQKHZ4GDfsQ_AUICSgA&biw=887&bih=886&dpr=2


skip connection : a **DenseNet** with L layers has feed-forward or convolutional connections between every pair of layers, for a total of L(L−1). 


deep voice http://research.baidu.com/deep-voice-production-quality-text-speech-system-constructed-entirely-deep-neural-networks/

