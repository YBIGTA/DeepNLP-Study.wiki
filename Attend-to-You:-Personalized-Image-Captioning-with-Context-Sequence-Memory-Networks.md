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
