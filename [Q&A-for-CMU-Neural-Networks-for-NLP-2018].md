## Lecture 1: A Simple (?) Exercise: Predicting the Next Word in a Sentence

### Q. What is perplexity?

Perplexity(이하 PPL)는 어떤 시점에서 정답을 선택하기 위해 선택해야 하는 후보의 평균 갯수를 의미합니다. PPL이 60이라면 매 순간마다 60개의 후보를 내야 정답을 고를 수 있다는 말이죠. 정보 이론에서, PPL은 어떤 확률 분포나 확률 모델이 하나의 실제 관측치를 얼마나 잘 예측하는 지를 보여주는 척도로 쓰입니다. 

우리가 해결해야 할 문제가 문장을 읽고 다음에 나올 단어를 예측하는 문제이고, 우리가 가진 단어의 갯수가 20,000개라고 가정해 봅시다. 만약 모든 단어의 출현 확률이 같다면(그럴리는 없겠지만) 다음 단어의 선택 가능의 수는 모두 동일하므로 20,000개를 후보로 둬야 정답이 나오게 됩니다. 이 때의 PPL은 20,000이 되는 것이죠. 다만 우리가 좀더 나은 Language model을 만들어서 다음에 선택할 수 있는 단어의 갯수가 평균적으로 30개정도 나왔을 때 정답을 찾을 수 있다면, PPL은 30이 되고, 더 나은 모델이라고 평가할 수 있죠. 

수식으로 생각하면 더 쉬워집니다. PPL은 다음과 같은 식인데요,

<img src="https://latex.codecogs.com/gif.latex?\inline&space;PPL&space;=&space;2^{H(p)}&space;=&space;2^{-\sum_{x}p(x)\log_2p(x)}" title="PPL = 2^{H(p)} = 2^{-\sum_{x}p(x)\log_2p(x)}" />

여기서 <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;x" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;x" title="x" /></a> 는 선택가능한 하나의 경우의 수이고, <img src="https://latex.codecogs.com/gif.latex?\inline&space;p(x)" title="p(x)" />는 해당 probability model이 예측하는 <img src="https://latex.codecogs.com/gif.latex?\inline&space;x" title="x" />의 확률입니다. 모든 <img src="https://latex.codecogs.com/gif.latex?\inline&space;p(x)" title="p(x)" />가 단순 random picking인 <img src="https://latex.codecogs.com/gif.latex?\inline&space;1/x" title="1/x" />이라면 PPL은 <img src="https://latex.codecogs.com/gif.latex?\inline&space;x" title="x" />가 되지만, 완벽한 모델이 만들어져서 <img src="https://latex.codecogs.com/gif.latex?\inline&space;p(x)" title="p(x)" />가 1개 빼고 다 0이 된다면 1이 됩니다.

* perplexity vs cross-entropy?

    간단합니다. 위의 식에서 $H(p)$가 곧 cross-entropy 값입니다. 즉 다음과 같습니다.

    <img src="https://latex.codecogs.com/gif.latex?\inline&space;PPL&space;=&space;2^{-cross&space;entropy}" title="PPL = 2^{-cross entropy}" />


* perplexity가 낮다 == 모델의 성능이 좋다?
    
    이는 probability distribution의 PPL을 볼 것이냐와 probability model의 PPL을 볼 것이냐에 따라 조금 달라집니다. 해당 task 자체의 난이도를 평가하기 위해서 probability distribution의 PPL을 보게 되는데, 예를 들면 "다음 주사위의 숫자를 맞추기" vs "다음 동전의 면을 맞추기" 라고 두 개의 task를 비교할 때, 전자는 PPL이 최대 6이고, 후자는 PPL이 최대 2이므로 후자가 더 쉬운 task입니다. 다른 관점에서, 같은 task 내에 여러 probability model들이 있을 때, A라는 모델이 B라는 모델보다 PPL이 더 낮다면, A라는 모델이 B라는 모델보다는 성능이 좋다고 할 수 있죠.

# [Section 1] Models of Words

## Lecture 2: Distributional Semantics and Word Vectors

### Q. What is PMI?

Pointwise Mutual Information(PMI)는 두 단어 사이의 관계 정도를 재는 척도입니다.

<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;PMI(x,&space;y)&space;=&space;log{\frac{p(X=x,&space;Y=y)}{p(X=x)p(Y=y)}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;PMI(x,&space;y)&space;=&space;log{\frac{p(X=x,&space;Y=y)}{p(X=x)p(Y=y)}}" title="PMI(x, y) = log{\frac{p(X=x, Y=y)}{p(X=x)p(Y=y)}}" /></a>

두 단어가 독립적이라면 결합확률은 개별확률의 곱과 같아지기 때문에 PMI(x, y) = 0이 됩니다. 반대로 두 단어가 함께 출현하는 빈도가 잦다면 PMI는 1보다 커집니다. 예컨대, ("ice", "cream"), ("New, York") 같은 단어쌍들은 PMI가 높죠.

PMI는 Information theory의 Mutual information에서 온 개념인데요. Mutual Information이 모든 가능한 경우의 평균을 말한다면 Pointwise Mutual Information은 하나의 경우만을 말합니다.

<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;I(X;Y)&space;=&space;\sum_{X,Y}p(X=x,&space;Y=y)&space;log{\frac{p(X=x,&space;Y=y)}{P(X=x)P(Y=y)}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;I(X;Y)&space;=&space;\sum_{X,Y}p(X=x,&space;Y=y)&space;log{\frac{p(X=x,&space;Y=y)}{P(X=x)P(Y=y)}}" title="I(X;Y) = \sum_{X,Y}p(X=x, Y=y) log{\frac{p(X=x, Y=y)}{P(X=x)P(Y=y)}}" /></a>

더 알아보고 싶으시다면 다음 자료를 참고해주세요.

[PMI.pdf](https://github.com/YBIGTA/DeepNLP-Study/files/2221815/PMI.pdf)


### Q. How is PMI related to Word2Vec?

## Lecture 3: Convolutional Neural Nets for Text
### Q. How can wide convolution be used?
![convolution](http://www.wildml.com/wp-content/uploads/2015/11/Screen-Shot-2015-11-05-at-9.47.41-AM.png)
wide convolution이란 input size에 비하여 큰 사이즈의 filter를 쓰고 싶을 때, 앞뒤로 padding을 함으로써 원래의 input size보다 더 큰 size의 output을 만드는 것입니다. 위의 그림은 1d narrow convolution과 wide convolution의 예시를 보여줍니다. 이 때 output size를 구하는 공식은 ![](http://s0.wp.com/latex.php?zoom=1.5&latex=n_%7Bout%7D%3D%28n_%7Bin%7D+%2B+2%2An_%7Bpadding%7D+-+n_%7Bfilter%7D%29+%2B+1+&bg=ffffff&fg=000&s=0)

### Q. What is dynamic pooling?