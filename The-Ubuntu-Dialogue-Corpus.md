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
코퍼스는 기본적으로 다자간의 대화로 이루어져 있어서 이를 dyadic conversation 형태로 뜯어내야 할 필요가 있음
대화는 각 채널에서 여러사람들이 특정 주제에 대해 실시간으로 이루어짐

<a href="https://imgur.com/KKA2FLX"><img src="https://i.imgur.com/KKA2FLX.png" title="source: imgur.com" /></a>


