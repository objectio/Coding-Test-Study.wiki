# Dynamic Programming (동적 계획법)
이번 주차는 최적화 문제를 풀기 위한 알고리즘, 동적 계획법에 대해 학습한다.

<br>

## 동적 계획법이란?
* 분할 정복과 같은 접근 방식을 의미함.
* 두 번 이상 반복 계산되는 부분 문제들의 답을 미리 저장함으로써 속도의 향상을 꾀하는 알고리즘 설계 기법이다.
<img src="https://user-images.githubusercontent.com/62444591/203031790-2556034e-98ca-4d17-a186-6267095b68e2.png" width=1000>

<br>

## 동적 계획법 vs 분할 정복법
* 동적 계획법
   * 가장 입력 크기가 작은 문제들의 해답을 구한 후, 해당 문제들의 해를 활용하여 가장 큰 문제들의 해를 도출하는 방법
   * 문제의 답을 여러 번 계산하는 대신 한 번만 계산하고 계산 결과를 재활용하는 메모이제이션(memoization) 적용으로 실행 속도를 향상시킬 수 있다.
   * 이미 계산한 값을 저장해 두는 메모리의 장소인 **캐시(cache)**를 이용해 구현
   * 두 번 이상 계산되는 부분 문제(overlapping subproblems)
* 분할 정복법
   * 문제를 나눌 수 없는 데까지 잘게 나눈 후, 각각을 풀면서 답을 합병하여 최종 문제의 답을 얻는 방법
   * 상위의 답을 구하기 위해 아래로 내려가면서 하위의 해답을 구하는 하향식 접근법
   * 일반적으로 재귀 함수를 이용하여 구현
   * 문제를 쪼갤 때, 부분 문제들은 서로 중복되지 않음 ex) 병합 정렬, 퀵 정렬 등등... 
<img src="https://user-images.githubusercontent.com/62444591/203032515-55b7d1e2-b715-4eba-948d-431f458e325e.png" width=1000>

<br>

## 동적 계획법 적용의 세가지 조건
동적계획법을 적용할 수 있는 문제임을 판별해보자!
* 문제가 더 작은 문제들로 나누어질 수 있을 때
* 이 하위 문제들의 해답들로 더 큰 단위의 문제의 답을 구할 수 있을 때
* 이 하위 문제들이 겹칠 때(중복될 때) 
<img src="https://user-images.githubusercontent.com/62444591/203032909-ab6542a2-6a60-4d68-b34a-ce2047cb6c4c.png" width=1000>

## 동적 계획법의 대표적인 예 - 피보나치 수열
<img src="https://user-images.githubusercontent.com/62444591/203033202-7b65b92f-556d-44bc-8e6c-c3adbc152851.png" width=1000>
<img src="https://user-images.githubusercontent.com/62444591/203033334-d4484917-e680-4058-8390-43bfc22dd781.png" width=1000>
<img src="https://user-images.githubusercontent.com/62444591/203033414-89c710df-bdf1-4e7f-a14c-bf3ea2456dc2.png" width=1000>
<img src="https://user-images.githubusercontent.com/62444591/203033520-05adaaa8-14ae-4f02-a541-feef142584b5.png" width=1000>
<img src="https://user-images.githubusercontent.com/62444591/203033564-34308726-8df0-4a47-85fe-4bb8ff05af18.png" width=1000>

## 코드로 표현한 피보나치
<img src="https://user-images.githubusercontent.com/62444591/203033750-69e991bc-6867-44d6-842f-76272f7ecb6d.png" width=1000>

## 메모이제이션의 구현 패턴
<img src="https://user-images.githubusercontent.com/62444591/203033857-c5b987e3-19dc-48d2-94fb-46ae6f57e5de.png" width=1000>


## 숙제
* [level 2] [땅따먹기](https://school.programmers.co.kr/learn/courses/30/lessons/12913)
* [level 3] [멀리뛰기](https://school.programmers.co.kr/learn/courses/30/lessons/12914)
* [level 3] [정수 삼각형](https://school.programmers.co.kr/learn/courses/30/lessons/43105)
<img src="https://user-images.githubusercontent.com/62444591/203033963-531a8c24-b8cf-4d78-85d3-768680e0fd94.png" width=1000>
