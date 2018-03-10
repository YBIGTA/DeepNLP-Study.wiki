# 1. Abstract
- QA, 즉 document(문서)를 읽고, 그 내용에 대해서 질문하는 것, 을 해결하기 위한 방법을 사용
- Knowledge Base를 사용하는 것이 추세인데, 특정 대답은 못하거나 데이터가 sparse하다는 문제가 존재
- 따라서, FreeBase를 사용하지 않고 wikipedia를 사용  
   - FreeBase : "practical, scalable tuple database used to structure general human knowledge."

-----

# 2. Introduction
- 최근에는 질문을 logical form으로 변환하여 KB(Knowledge Base)에서 검색을 하는 방식을 채택
- 하지만 다양한 형태의 대답을 내놓지는 못한다는 한계점
    - 지식들이 structured되어 있음
    - 이미 KB에 대답이 정해져있으므로 표현이 fixed 되어있음
    - KB에 없는 것에는 대답할 수가 없음
    - missing information문제를 해결하려는 시도도 있었지만, 성능은 좋지 않음
    - 따라서, KB를 그냥 사용하는 것은 any topic에 대한 general question에 대응하는 것이 어려움 
- KB에 없는 대답을 하기위해서는 우선, KB에 접근하여 비슷한 domain을 찾아내야 함
- key를 사용하여 질문과 관련 있는 memory에 접근
    - 모델에 먼저 key-value structured memory를 저장함
    - raw data를 embedding하여 key와 value로 나타내지는 형태로 저장됨
    - 알맞은 key를 학습하는 모델


-----

# 3. Related Work
- Memory Network

-----

# 4. Key-Value Memory Networks
# 4.1 Model Description
# 4.2 Key-Value Memories

-----

# 5. The WikiMovies Benchmark
# 5.1 Knowledge Representations
# 5.2 Question-Answer Pairs

-----

# 6. Experiments
# 6.1 WikiMovies
# 6.2 WikiQA

-----

# 7. Conclusion

-----

# 8. Reference
- https://arxiv.org/pdf/1606.03126.pdf