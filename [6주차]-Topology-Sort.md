# Topology Sort (위상 정렬)
순서를 정하는 알고리즘인 위상 정렬에 대해서 알아보자. <br>
<br>

## 목차
<br> <br>


## 위상 정렬이란?
* 위상 정렬은 정렬 알고리즘의 일종으로, 순서가 정해져 있는 작업들을 차례대로 수행해야 할 때 그 순서를 결정해주기 위해 사용되는 알고리즘이다.
* 비순환 방향 그래프(DAG, Directed acyclic graph)를 선형으로 나타내는 작업이라 할 수 있다.
* 위상 정렬의 대표적인 활용 예는 선수과목이다.
* 위상 정렬은 여러 개의 해(답)이 존재할 수 있다.
* 그래프에 사이클이 있는 경우에는 적용이 불가능하다. 시작 지점을 정할 수 없기 때문이다.
![슬라이드3](https://user-images.githubusercontent.com/62444591/208903841-9b72c8c8-0eda-404e-a671-fca12ce2a07a.JPG)
![슬라이드4](https://user-images.githubusercontent.com/62444591/208903929-48b3db7b-d5b1-4df5-a242-82e626596b0d.JPG)
<br> <br>

## DFS를 이용한 위상 정렬의 동작 원리
![슬라이드5](https://user-images.githubusercontent.com/62444591/208904034-3e1063ef-1172-40d2-8435-a3a7c5bd11b1.JPG)
![슬라이드6](https://user-images.githubusercontent.com/62444591/208904077-ecf32114-363f-4199-a3f0-bdb33e5435f7.JPG)
![슬라이드7](https://user-images.githubusercontent.com/62444591/208904266-81a20348-d695-425c-b8f2-5a0916d93c11.JPG)
![슬라이드8](https://user-images.githubusercontent.com/62444591/208904287-c56cb07c-37e9-4473-b256-194df546950f.JPG)
![슬라이드9](https://user-images.githubusercontent.com/62444591/208904313-c20d3a1d-a3c2-451e-9c89-fcf79bfa7675.JPG)
<br> <br>

## BFS를 이용한 위상 정렬의 동작 원리
![슬라이드10](https://user-images.githubusercontent.com/62444591/208904531-d9e60514-6ab1-4e29-8cf3-de1a5f036226.JPG)
![슬라이드11](https://user-images.githubusercontent.com/62444591/208904547-86a26bb3-d514-48ba-b20f-8b0fcbab64c9.JPG)
![슬라이드12](https://user-images.githubusercontent.com/62444591/208904567-13d6a7d5-7e8f-47a4-b0be-52e8081dc5bb.JPG)
![슬라이드13](https://user-images.githubusercontent.com/62444591/208904577-b79821ca-1d23-4ac8-ac2b-c1780fd600a5.JPG)
![슬라이드14](https://user-images.githubusercontent.com/62444591/208904581-d246952e-4843-4b4f-9eb7-936875fbcfe8.JPG)
![슬라이드15](https://user-images.githubusercontent.com/62444591/208904598-08675b14-e917-4e3b-a5d0-7a292612f594.JPG)
![슬라이드16](https://user-images.githubusercontent.com/62444591/208904609-cb4ff7b8-c5a7-4976-af86-89c9f671469c.JPG)
![슬라이드17](https://user-images.githubusercontent.com/62444591/208904642-889477e3-6cc9-4c52-89a7-30e79ef3b082.JPG)
![슬라이드18](https://user-images.githubusercontent.com/62444591/208904651-814c0f39-d5cb-4cbb-9ccb-b852253bee79.JPG)
![슬라이드19](https://user-images.githubusercontent.com/62444591/208904660-3b61d39e-0a48-4dda-9813-8c387eba67ff.JPG)
![슬라이드20](https://user-images.githubusercontent.com/62444591/208904678-2af3665f-368f-4069-b933-ef55c36a5893.JPG)
![슬라이드21](https://user-images.githubusercontent.com/62444591/208904692-8a14d931-7df9-47e4-bb5e-ef9960757d89.JPG)


## 코드 구현
![슬라이드22](https://user-images.githubusercontent.com/62444591/208904733-cce0586b-5ad2-4d40-a353-2fd903ddc5c4.JPG)

