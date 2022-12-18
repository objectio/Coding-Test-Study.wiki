# Dijkstra Algorithm (다익스트라 알고리즘)
이번 주차는 다익스트라 알고리즘을 이해하고 동작과정을 분석하여 소스코드로 구현해보도록 하자.
***
# 목차
1. [최단경로 알고리즘 종류](#1-최단경로-알고리즘-종류)<br>
1. [다익스트라 알고리즘](#2-다익스트라-알고리즘) <br>
1. [다익스트라 동작과정](#3-다익스트라-동작과정) <br>
1. [다익스트라 구현](#4-다익스트라-구현)<br>
1. [dijkstra와 bfs 비교](#5-dijkstra와-bfs-비교)<br>
1. [숙제](#6-숙제)<br><br><br>


## 1. 최단경로 알고리즘 종류
최단 경로 알고리즘은 크게 3가지가 있다.<br>
다익스트라 알고리즘은 한 시작점에서 모든 정점까지의 최단거리를 구하는 알고리즘 중 가장 유용한 알고리즘이다.<br>
벨만-포드 알고리즘은 다익스트라 알고리즘과 같으나, 음수 간선이 있는 그래프에서도 최단경로를 찾을 수 있으며 음수 사이클이 있는 경우 최단거리가 제대로 정의되지 않는 다는 점도 알려준다.<br>
플로이드-워셜을 모든 쌍 간의 최단 거리를 구하는 알고리즘이다.<br>
![015](https://user-images.githubusercontent.com/78337047/207025200-660dce23-5864-464b-9412-001bbc162dc0.png)


## 2. 다익스트라 알고리즘
### 다익스트라 알고리즘이란?
* 다익스트라 알고리즘이란 `단일시작 최단경로 알고리즘`으로, 시작 정점 s에서 부터 다른 정점까지의 거리를 계산한다.
* 음선 간선이 없는 경우에는 사용할 수 없다.
![002](https://user-images.githubusercontent.com/78337047/207015145-2044c743-b5c6-4467-9354-97818f51bdf5.png)<br><br>


## 3. 다익스트라 동작과정
### 동작과정 순서
- 다익스트라 알고리즘의 동작과정을 나열하면 다음과 같다.
1. 출발노드를 설정한다.
1. 출발노드를 기준으로 각 노드의 최소비용을 저장한다.
1. 방문하지 않은 노드 중 가장 적은 비용의 노드를 선택한다.
1. 해당 노드를 거쳐 특정 노드로 가는 최소 비용을 갱신한다.
1. 3~4를 반복한다.

![003](https://user-images.githubusercontent.com/78337047/207016062-c8204cc3-b262-48cd-85d8-18c99ed65f0d.png)<br>

### 동작과정
1번 노드를 출발 노드라고 설정하고, 1번 노드를 기준으로 각 노드의 거리를 저장한다.<br>
5와 6번 노드는 1번 노드와 직접적으로 연결되어 있지 않으므로 무한의 값을 저장한다.<br>
![005](https://user-images.githubusercontent.com/78337047/207016748-609a7f21-17ee-43d9-a305-60eaf5e0303c.png)<br><br>

방문하지 않은 노드 중에서 가장 거리가 짧은 노드는 1의 값을 가진 4번 노드이다.<br>
4번 노드를 거치면서 특정 노드로 가는 가장 짧은 거리의 값을 갱신한다.<br>
3, 5번 노드의 값이 4번 노드를 거칠 때 기존의 값보다 작으므로 갱신한다.<br>
![006](https://user-images.githubusercontent.com/78337047/207016921-92d31cb6-e389-49ef-b879-3875a5281f8f.png)<br><br>

방문하지 않은 노드 중에서 가장 거리가 짧은 노드는 2의 값을 가진 2번과 5번 노드이다. 순서대로 2번 노드부터 방문하도록 하자.<br>
2번 노드를 거치면서 특정 노드로 가는 가장 짧은 거리의 값을 갱신한다.<br>
갱신할 값이 없으므로 다음 단계로 넘어간다.<br>
![007](https://user-images.githubusercontent.com/78337047/207017417-a6fa0f55-83e8-4840-b303-52c09442de6e.png)<br><br>

방문하지 않은 노드 중에서 가장 거리가 짧은 노드는 2의 값을 가진 5번 노드이다.<br>
5번 노드를 거치면서 특정 노드로 가는 가장 짧은 거리의 값을 갱신한다.<br>
3, 6번 노드의 값이 5번 노드를 거칠 때 기존의 값보다 작으므로 갱신한다.<br>
![008](https://user-images.githubusercontent.com/78337047/207018372-0c515b3a-b3cd-4433-80ce-2b5a55319c0a.png)<br><br>

방문하지 않은 노드 중에서 가장 거리가 짧은 노드는 3의 값을 가진 3번 노드이다.<br>
3번 노드를 거치면서 특정 노드로 가는 가장 짧은 거리의 값을 갱신한다.<br>
갱신할 값이 없으므로 다음 단계로 넘어간다.<br>
![009](https://user-images.githubusercontent.com/78337047/207018458-716a3817-a341-4f14-81ab-83d200cdb7e0.png)<br><br>

방문하지 않은 노드 중에서 가장 거리가 짧은 노드는 4의 값을 가진 6번 노드이다.<br>
6번 노드를 거치면서 특정 노드로 가는 가장 짧은 거리의 값을 갱신한다.<br>
갱신할 값이 없고 더 이상 방문하지 않은 노드가 없으므로 동작과정을 마무리한다.<br>
![010](https://user-images.githubusercontent.com/78337047/207018552-6c81e9c3-d781-40a9-b527-cb145a4ad518.png)<br><br>



## 4. 다익스트라 구현
### 선형탐색으로 다익스트라 알고리즘 구현
다익스트라 알고리즘은 선형탐색으로 구현할 수 있다. 보기에는 직관적이지만 시간 복잡도가 O(N^2)이다.
![011](https://user-images.githubusercontent.com/78337047/207018991-8eaeffcd-f0a6-4e1a-ae17-cbf945a1182e.png)
![012](https://user-images.githubusercontent.com/78337047/207019004-5137ee36-745b-4061-a01d-7387c51b9a72.png)


### 우선순위 큐를 이용한 다익스트라 알고리즘 구현
우선순위 큐를 이용해 구현하면 시간복잡도가 O(N* logN)이다.<br>
우선순위큐는 가장 큰 원소가 위로 가기 때문에 가중치에 부호를 바꿔 우선순위 큐에 넣는다.<br>
우선순위 큐에서 값을 꺼내서 사용할 때 다시 부호를 바꿔주면 그 값이 가장 최소 비용이 된다.<br>
<br><br>
최소비용의 결과는 dist배열에 담기게 된다.<br>

![013](https://user-images.githubusercontent.com/78337047/207019232-c638759b-8819-4dcb-9893-43475b380687.png)<br><br>
```c++
int INF = 10000000;	//무한
int n;	//정점 개수
vector<pair<int,int>> map[100001];    //그래프(연결된 정점 번호, 간선 가중치)

void dijkstra(int v) {
	vector<int> dist(n, INF);
	dist[v] = 0;
	priority_queue<pair<int, int>> pq;	//정점까지의 거리, 정점의 번호
	pq.push(make_pair(0, v));

	while (!pq.empty()) {
		int cost = -pq.top().first;	
		int current = pq.top().second;
		pq.pop();

		//만약 지금 꺼낸 노드보다 더 짧은 거리 있다면 지금 꺼낸 것을 무시한다.
		if (dist[current] < cost) continue;

		//인접한 노드들을 모두 검사한다.
		for (int i = 0; i < map[current].size(); i++) {
			int there = map[current][i].first;
			int nextDist = cost + map[current][i].second;

			//더 짧은 경로를 발견하면 dist를 갱신하고 우선순위 큐에 넣는다.
			if (dist[there] > nextDist) {
				dist[there] = nextDist;
				pq.push(make_pair(-nextDist, there));
			}
		}
	}
}
```
map 구조는 다음과 같다<br>
![image](https://user-images.githubusercontent.com/78337047/207057281-b3e65d3e-5ff5-4895-a79e-0ae21311d4c4.png)


## 5. dijkstra와 bfs 비교
다익스트라 알고리즘은 우선순위 큐를 사용한다는 점을 제외하면 너비우선 탐색과 구조는 비슷하다.<br>
연관 문제: 백준-지름길 https://www.acmicpc.net/problem/1446<br>
![016](https://user-images.githubusercontent.com/78337047/207025357-9a804892-2389-46cd-b9f6-72ba8c683cd8.png)


## 6. 숙제
[LEVEL2] 프로그래머스 - 배달<br>
https://school.programmers.co.kr/learn/courses/30/lessons/12978<br>
![017](https://user-images.githubusercontent.com/78337047/207025252-6372f526-a370-4d27-b956-3b5c1eb4bc9b.png)

