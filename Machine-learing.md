## 1. 정의
> A computer program is said to learn  
>   from experience E  
>   with respect to some class of tasks T  
>   and performance measure P  
>   if its performance at tasks in T, as measured by P, improves with experience E. - Tom M. Mitchell

위를 의역하면 다음과 같다.

> 어떤 작업 T에 대해,  
> 그 작업의 정확도를 측정할 수 있는 척도 P,  
> 그 작업과 관련된 경험 E가 있다고 했을 때,  
> E가 증가함에 따라 P의 측면에서 T에 대한 작업 능력이 향상되는 컴퓨터 프로그램은  
> '학습한다' 고 할 수 있다.

---
## 2. 분류
### 2.1 Supervised learning
  개발자가 정답을 알려줄 경우에 해당한다. (Label을 붙인다고도 표현한다)
  즉 조건과 결과를 모두 지닌 Data set을 통해 학습을 진행한 후, 특정 조건에 대해 예상되는 결과를 예측하고자 할 때 사용한다.

  예측하고자 하는 결과의 특성에 따라 다음과 같이 다시 분류할 수 있다.
#### 2.1.1 Regression problem
  예측하고자 하는 결과가 연속적인 경우 (주로 숫자와 관련)
#### 2.1.2 Classification problem
  예측하고자 하는 결과가 비연속적인 경우 (주로 분류 체계와 관련)

* Regression problem은 특정 값, Classification problem은 특정 분류에 속할 확률을 얻는 것 같다.

---
### 2.2 Unsupervised learning
  개발자가 정답을 알려주지 않을 경우에 해당한다.  
  주어진 Data set을 비슷한 특성을 가진 '군 (Cluster)'로 분류하고자 할 때 사용한다.

---
참고자료  
https://en.wikipedia.org/wiki/Machine_learning  
https://www.coursera.org/learn/machine-learning

---
메모
```
용어를 마음대로 의역해서 사용하고 있는데, 기계학습에 대해 이미 번역된 내용들을 접하면서 용어를 통일시켜 가는 것이 좋겠다.
```