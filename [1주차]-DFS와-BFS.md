
# 목차
1. [스택과 큐](#1-stack-queue) <br>
1-1. [스택](#스택이란) <br>
1-2. [큐](#큐란) <br>
2. [그래프](#2-그래프) <br>
3. [DFS](#3-DFS)<br>
3-1. [DFS 동작 과정](#dfs-동작-과정)<br>
3-2. [DFS 소스코드](#dfs-소스코드)<br>
4. [BFS](#4-BFS)<br>
4-1. [BFS 동작 과정](#bfs-동작-과정)<br>
4-2. [BFS 소스코드](#bfs-소스코드)<br>
5. [정리](#5-정리)<br>
5-1. [DFS와 BFS](#dfs와-bfs)<br>
5-2. [적용 문제](#적용-문제)<br>

***


## 1. Stack, Queue
### 스택이란? 
- 박스 쌓기처럼 아래에서부터 위로 차곡차곡 쌓는다. 그리고 위에 있는 박스부터 먼저 내려놓는다.
- `선입후출` 또는 `후입선출` 구조
![슬라이드0003](https://user-images.githubusercontent.com/70855011/201488500-cc586f11-8bf2-48ff-9ee0-ee66b4d372e7.jpg)
### 큐란?
- 놀이공원 입장과 같이 줄을 서는 예와 같다. 먼저 온 사람이 먼저 들어간다.
- `선입선출` 구조
![슬라이드0004](https://user-images.githubusercontent.com/70855011/201488502-ac728686-15f0-4088-8a93-5b0ca55e124f.jpg) <br>





## 2. 그래프
### 그래프란?
- 노드와 간선을 하나로 모아 놓은 자료구조
- 트리는 그래프의 한 종류이다.
- 크게 `인접행렬`과 `인접리스트`로 그래프를 표현할 수 있다.
- `인접행렬`은 모든 관계를 저장하여, 메모리 공간 낭비가 크다.
- 인접행렬은 두 노드가 연결되어 있는지에 대한 정보를 얻는 속도가 빠르다.
- `인접리스트`는 연결된 정보만을 저장하여, 메모리를 효율적으로 사용한다.
- 인접리스트는 연결된 데이터를 하나씩 확인해야 돼서, 두 노드가 연결되어 있는지에 대한 정보를 얻는 속도가 느리다.
![슬라이드0005](https://user-images.githubusercontent.com/70855011/201488503-8283428e-888f-4085-a30b-3a2f054d7f23.jpg)


## 3. DFS
### DFS란?
- 그래프에서 깊은 부분을 우선적으로 탐색하는 알고리즘
- 최대한 멀리 있는 노드를 우선으로 탐색하는 방식
- 즉, `깊이 우선 탐색` 알고리즘
- `스택`을 이용하는 알고리즘
- 따라서 `재귀 함수`를 이용하며, 시간 복잡도는 `O(n)`로 소요된다.
![슬라이드0006](https://user-images.githubusercontent.com/70855011/201488504-d3a29c76-e9f1-4d59-a6bc-4ebb6b6c8012.jpg)

### DFS 동작 과정
1. 탐색 시작 노드를 스택에 삽입하고 방문 처리한다.
2. 스택의 최상단 노드에 방문하지 않은 인접 노드가 있으면 그 인접 노드를 스택에 넣고 방문 처리한다. <br>
만약 방문하지 않은 인접 노드가 없으면 스택에서 최상단 노드를 꺼낸다.
3. 2번의 과정을 더 이상 수행할 수 없을 때까지 반복한다. <br>
![슬라이드0007](https://user-images.githubusercontent.com/70855011/201488505-eabe985d-129c-4059-8c5a-3b17f2efd9f8.jpg)
![슬라이드0008](https://user-images.githubusercontent.com/70855011/201488506-5fbef06d-85e0-41c9-989a-f7fd100befc4.jpg)
![슬라이드0009](https://user-images.githubusercontent.com/70855011/201488507-ab4c5090-60a0-4f0f-a711-20951695d1ef.jpg)
![슬라이드0010](https://user-images.githubusercontent.com/70855011/201488508-f7cac07c-e0c7-4c23-881f-9ebe61dedb4d.jpg)
![슬라이드0011](https://user-images.githubusercontent.com/70855011/201488510-aab695a6-f7aa-4761-bb75-b89d3e9ab02e.jpg)
![슬라이드0012](https://user-images.githubusercontent.com/70855011/201488511-1e0a7dc9-7bb4-4ac0-95fe-fc2eda7a5aad.jpg)
![슬라이드0013](https://user-images.githubusercontent.com/70855011/201488512-63a04d54-231e-4cb3-9d20-44d41ca840b0.jpg)

### DFS 소스코드
```python
# DFS 메서드 정의
def dfs(graph, v, visited):
	# 현재 노드를 방문 처리
	visited[v] = True
	print(v, end= ' ')
	# 현재 노드와 연결된 다른 정보를 재귀적으로 방문
	for i in graph[v]:
		if not visited[i]:
			dfs(graph, i ,visited)
```
<br>


## 4. BFS
- 그래프에서 가까운 노드부터 탐색하는 알고리즘
- 최대한 멀리 있는 노드를 우선으로 탐색하는 DFS와 반대인 방식
- 즉, `너비 우선 탐색` 알고리즘
- `큐`을 이용하는 알고리즘
- 따라서 `큐 자료구조`를 이용하며, 시간 복잡도는 `O(n)`로 소요된다.
![슬라이드0015](https://user-images.githubusercontent.com/70855011/201488515-840aa417-bd9b-48ad-a833-9dc34633ed1a.jpg)
### BFS 동작 과정
1. 탐색 시작 노드를 큐에 삽입하고 방문 처리한다.
2. 큐에서 노드를 꺼내 해당 노드의 인접 노드 중에서 방문하지 않은 노드를 모두 큐에 삽입하고 방문 처리한다.
3. 2번의 과정을 더 이상 수행할 수 없을 때까지 반복한다. <br>
![슬라이드0016](https://user-images.githubusercontent.com/70855011/201488516-75b4aed2-29af-4258-955d-d9411520e019.jpg)
![슬라이드0017](https://user-images.githubusercontent.com/70855011/201488517-b862ebda-3af4-4c8b-a80f-f7d014f6b2e5.jpg)
![슬라이드0018](https://user-images.githubusercontent.com/70855011/201488519-0224edb8-6cfa-4245-b857-e33c0d1e8251.jpg)
![슬라이드0019](https://user-images.githubusercontent.com/70855011/201488520-d23b21e0-3396-4051-9153-14c5a669ed38.jpg)
![슬라이드0020](https://user-images.githubusercontent.com/70855011/201488521-32b34ea4-1300-40f9-a3e8-0dbe4282e055.jpg)
![슬라이드0021](https://user-images.githubusercontent.com/70855011/201488522-305f848f-f8f2-4fe9-a62d-9ef1126dce22.jpg)
![슬라이드0022](https://user-images.githubusercontent.com/70855011/201488523-4d24a8d3-b692-4bdf-b155-d56754de841e.jpg)

### BFS 소스코드
```python
# BFS 메서드 정의
from collections import deque

def bfs(graph, start, visited):
	# 큐 구현을 위해 deque 라이브러리 사용
	queue = deque([start])
	# 현재 노드 방문 처리
	visited[start] = True
	# 큐가 빌 때까지 반복
	while queue:
		# 큐에서 하나의 원소를 뽑아 출력
		v = queue.popleft()
		print(v, end=' ' )
		# 해당 원소와 연결되고 아직 방문하지 않은 원소들을 큐에 삽입
		for i in graph[v]:
			if not visited[i]:
				queue.append(i)
				visited[i] = True
```



## 5. 정리
### DFS와 BFS
- DFS의 동작 원리는 `스택`으로 `재귀 함수`로 구현한다.
- BFS의 동작 원리는 `큐`로 `큐 자료구조`로 구현한다.
- DFS와 BFS 모두 시간 복잡도는 `O(n)`이지만, 실제 수행 시간은 DFS보다 BFS가 좋은 편이다.
![슬라이드0024](https://user-images.githubusercontent.com/70855011/201488525-1cc15bd3-2c53-457a-9ad6-027ffaa50c47.jpg)
### 적용 문제
다음 스터디 시간(11/21) 전까지 제출해주세요:)
- [백준] [1260번: DFS와 BFS](https://www.acmicpc.net/problem/1260) <br>
- [백준] [4963번: 섬의 개수](https://www.acmicpc.net/problem/4963) <br>
- [백준] [2606번: 바이러스](https://www.acmicpc.net/problem/2606) <br>
![슬라이드0025](https://user-images.githubusercontent.com/70855011/201488527-80616f55-0ebb-4792-a006-6dd0855e1858.jpg)

