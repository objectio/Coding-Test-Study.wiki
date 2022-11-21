# Dynamic Programming (동적 계획법)
이번 주차는 최적화 문제를 풀기 위한 알고리즘, 동적 계획법에 대해 학습한다.

<br>

## 동적 계획법이란?
* 분할 정복과 같은 접근 방식을 의미함.
* 두 번 이상 반복 계산되는 부분 문제들의 답을 미리 저장함으로써 속도의 향상을 꾀하는 알고리즘 설계 기법이다.
<img src="https://user-images.githubusercontent.com/62444591/203031790-2556034e-98ca-4d17-a186-6267095b68e2.png" width=1000></img>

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
<img src="https://user-images.githubusercontent.com/62444591/203032515-55b7d1e2-b715-4eba-948d-431f458e325e.png" width=1000></img>

<br>

## 동적 계획법 적용의 세가지 조건
동적계획법을 적용할 수 있는 문제임을 판별해보자! </br>
* 문제가 더 작은 문제들로 나누어질 수 있을 때
* 이 하위 문제들의 해답들로 더 큰 단위의 문제의 답을 구할 수 있을 때
* 이 하위 문제들이 겹칠 때(중복될 때)
<img src="https://user-images.githubusercontent.com/62444591/203032909-ab6542a2-6a60-4d68-b34a-ce2047cb6c4c.png" width=1000></img>

<br>

## 동적 계획법의 대표적인 예 - 피보나치 수열
우리가 익히 알고 있듯이, 피보나치 수열의 점화식은 다음과 같다. <br>
어떠한 피보나치 수`F(n)`을 구하기 위해서는 `F(n-1)`과 `F(n-2)`의 값을 구해야 한다. <br>
<img src="https://user-images.githubusercontent.com/62444591/203033202-7b65b92f-556d-44bc-8e6c-c3adbc152851.png" width=1000></img> <br><br>
예로, F(7)을 구하기 위해 필요한 피보나치 수들을 그래프 형식으로 나타내보자. <br>
위에서 보았던 동적계획법의 적용을 위한 세가지 조건 중 `문제가 더 작은 문제들로 나누어질 수 있을 때` `이 하위 문제들의 해답들로 더 큰 단위의 문제의 답을 구할 수 있을 때` 두 가지 조건을 충족한 것을 확인할 수 있다.
<img src="https://user-images.githubusercontent.com/62444591/203033334-d4484917-e680-4058-8390-43bfc22dd781.png" width=1000></img> <br><br>
아래 그림에서는 쪼개어진 subproblem들 중 중복되는 문제들을 각각 다른 색깔로 칠해보았다. <br>
이로써 동적계획법 적용을 위한 마지막 조건, `하위 문제들이 겹칠 때(중복될 때)` 또한 충족한 것을 볼 수 있다. 
<img src="https://user-images.githubusercontent.com/62444591/203033414-89c710df-bdf1-4e7f-a14c-bf3ea2456dc2.png" width=1000></img> <br><br>
재귀적인 방법으로 풀었을 경우 시간복잡도는 O(2n)이다. <br>
큰 피보나치 수를 구하는 문제의 경우, 스택에 한계가 있기 때문에 프로그램이 터질 수도 있기 때문에 메모이제이션을 최우선으로 고려하자!
<img src="https://user-images.githubusercontent.com/62444591/203033520-05adaaa8-14ae-4f02-a541-feef142584b5.png" width=1000></img> <br><br>
동적 계획법으로 풀었을 경우 시간복잡도는 O(n)이다. <br>
계산을 딱 한 번만 하고 배열에 저장해놓은 후, 필요할 때마다 피보나치 수를 배열에서 가져오는 방식을 반복하기 때문에 수행 시간이 획기적으로 줄어든다!
<img src="https://user-images.githubusercontent.com/62444591/203033564-34308726-8df0-4a47-85fe-4bb8ff05af18.png" width=1000></img>

<br>

## 코드로 표현한 피보나치
### 재귀 함수로 구현한 코드
```c++
#include <iostream>
using namespace std;

int fibo(int n) {
    if (n <= 1)
        return n;
    else
        return fibo(n-1) + fibo(n-2);
}

int main() {
    // n은 30 이하의 자연수
    int n;
    cin >> n;

    cout << fibo(n);
    return (0);
}
```

### DP로 구현한 코드
```c++
#include <iostream>
using namespace std;

int fibo[30];
int main() {
    // n은 30 이하의 자연수
    int n;
    cin >> n;

    fibo[0] = 0;
    fibo[1] = 1;

    for(int i = 2; i <= n; i++)
        fibo[i] = fibo[i-1] + fibo[i-2];

    cout << fibo(n);
    return (0);
}

int main() {
    // n은 30 이하의 자연수
    int n;
    cin >> n;

    cout << fibo(n);
    return (0);
}
```
<img src="https://user-images.githubusercontent.com/62444591/203033750-69e991bc-6867-44d6-842f-76272f7ecb6d.png" width=1000></img>

<br>

## 메모이제이션의 구현 패턴
TIP: 본인만의 한 가지 패턴을 정해두고 항상 같은 형태로 구현하는 습관을 들이면 작성하기도, 버그를 찾기도 쉬워진다.
```c++
int cache[2500][2500];
int someFunction(int a, int b)
{
     // 기저 사례를 가장 처음에 처리한다.
     if (...) return ... ;

     // (a, b)에 대한 답을 구한 적이 있으면 곧장 반환한다.
     int& ret = cache[a][b];
     if (ret != -1) return ret;
     // 문제를 풀기 위한 점화식을 사용하여 답을 계산한다.
      ...
 
     return ret;
}
```
<img src="https://user-images.githubusercontent.com/62444591/203033857-c5b987e3-19dc-48d2-94fb-46ae6f57e5de.png" width=1000></img>

<br>

## 숙제
다음주 월요일까지 아래 세 문제들을 풀어서 깃허브에 올려주세요 😘
1. [level 2] [땅따먹기](https://school.programmers.co.kr/learn/courses/30/lessons/12913)
2. [level 3] [멀리뛰기](https://school.programmers.co.kr/learn/courses/30/lessons/12914)
3. [level 3] [정수 삼각형](https://school.programmers.co.kr/learn/courses/30/lessons/43105)
<img src="https://user-images.githubusercontent.com/62444591/203033963-531a8c24-b8cf-4d78-85d3-768680e0fd94.png" width=1000></img>
