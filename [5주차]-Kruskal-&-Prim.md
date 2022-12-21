# Kruskal & Prim
이번 주차는 최소신장트리(Minimum Spannig Tree)를 이해하고 이를 구하는 알고리즘인 크루스칼과 프림의 동작과정을 살펴보며 코드를 구현해보고자한다.
***
# 목차
1. [최소신장트리](#1-최소신장트리)<br>
1. [크루스칼과 프림 비교](#2-크루스칼과-프림-비교) <br>
1. [크루스칼 동작과정](#3-크루스칼-동작과정) <br>
1. [크루스칼 구현 및 코드분석](#4-크루스칼-구현-및-코드분석)<br>
1. [프림 동작과정 및 구현](#5-프림-동작과정-및-구현)<br>
1. [연습문제](#6-연습문제)<br><br><br>


## 1. 최소신장트리
![002](https://user-images.githubusercontent.com/78337047/208380380-67a1ed02-de29-42f3-914c-e7a4a4cb7406.png)

## 2. 크루스칼과 프림 비교
![003](https://user-images.githubusercontent.com/78337047/208380402-643cd128-27b6-416b-960b-54a530369a0f.png)

## 3. 크루스칼 동작과정
<img src="https://user-images.githubusercontent.com/78337047/208380457-a061e311-d13e-4989-a49f-7deff58c74e8.png" width="600"/>
<img src="https://user-images.githubusercontent.com/78337047/208380465-e28e69ee-f845-4435-85c8-b3fafae5c43a.png" width="600"/>
<img src="https://user-images.githubusercontent.com/78337047/208380465-e28e69ee-f845-4435-85c8-b3fafae5c43a.png" width="600"/>
<img src="https://user-images.githubusercontent.com/78337047/208380468-9d1110f3-052a-4d64-8cee-979c6c640190.png" width="600"/>
<img src="https://user-images.githubusercontent.com/78337047/208380470-a01b232d-b96c-469d-a13e-30bf0948fc33.png" width="600"/>
<img src="https://user-images.githubusercontent.com/78337047/208380471-a302b374-46b8-4aa9-9065-6e4bb21ea42d.png" width="600"/>
<img src="https://user-images.githubusercontent.com/78337047/208380473-0674feda-693f-44c8-8569-396a426c9984.png" width="600"/>
<img src="https://user-images.githubusercontent.com/78337047/208380474-3342d81b-7510-419e-9b10-fb72f9c8d872.png" width="600"/>
<img src="https://user-images.githubusercontent.com/78337047/208380475-80061172-353b-4a75-909b-5b6736f3a7b6.png" width="600"/>
<img src="https://user-images.githubusercontent.com/78337047/208380477-1a3e5596-7ccb-42aa-9a3c-2461f1335749.png" width="600"/>
<img src="https://user-images.githubusercontent.com/78337047/208380478-0a4e3b87-da64-4a43-9bef-6fcb9a389a05.png" width="600"/>
<img src="https://user-images.githubusercontent.com/78337047/208380481-cefd5442-b661-4f7e-8b2b-f57cc5d66c92.png" width="600"/>
<img src="https://user-images.githubusercontent.com/78337047/208380483-7dd3c7ae-94da-47cc-900a-f2ccf23633b3.png" width="600"/>


## 4. 크루스칼 구현 및 코드분석

```c++
#include<iostream>
#include<vector>
#include <algorithm>

using namespace std;

//각 정점마다 하나의 부모(parent) 정점으로 연결됨을 표시한다.
int parent[6];

//정점에 연결된 부모 정점을 반환
int getParent(int x) {
	if (parent[x] == x) return x;
	// 연결되어있는 부모 정점을 반환하는 동시에, 연결되어있는 정점들의 부모 정점을 갱신
	return parent[x] = getParent(parent[x]); 
}

//두 정점을 연결
void unionParent(int a, int b) {
	a = getParent(a);
	b = getParent(b);
	//a와 b중 부모 정점이 작은 쪽으로 합치기
	if (a < b) parent[b] = a;
	else parent[a] = b;
}

//두 정점이 연결되어있는지 확인
bool findParent(int a, int b) {
	a = getParent(a);
	b = getParent(b);
	if (a == b) return 1;	//연결되어 있음
	else return 0;
}

int main() {
	//가중치의 합
	int answer = 0;

	//각 정점의 부모 정점을 본인으로 초기값 설정
	for (int i = 0; i < 6; i++) {
		parent[i] = i;
	}

	//pair.first = 가중치
	//pair.second.first, pair.second.second = 간선으로 이어진 a,b 정점
	vector<pair<int, pair<int, int>>> edge;
	//간선 저장
	edge.push_back({ 16, {0, 1 } });
	edge.push_back({ 21, {0, 2 } });
	edge.push_back({ 19, {0, 4 } });
	edge.push_back({ 11, {1, 2 } });
	edge.push_back({ 5, {1, 3 } });
	edge.push_back({ 6, {1, 5 } });
	edge.push_back({ 33, {2, 4 } });
	edge.push_back({ 14, {2, 5 } });
	edge.push_back({ 10, {3, 5 } });
	edge.push_back({ 18, {4, 5 } });

	//간선을 가중치 기준 오름차순으로 정렬
	sort(edge.begin(), edge.end());

	//모든 간선을 가중치가 낮은 순서대로 검사
	for (int i = 0; i < edge.size(); i++) {
		//간선의 두 정점이 연결되지 않았다면 두 정점을 연결
		if (!findParent(edge[i].second.first, edge[i].second.second)) {
			//가중치의 합에 사용된 간선의 가중치를 누적
			answer += edge[i].first;
			//간선의 두 정점을 연결
			unionParent(edge[i].second.first, edge[i].second.second);
			//cout << "가중치 : " << edge[i].first << " 두 정점 : " << edge[i].second.first << ' ' << edge[i].second.second << '\n';
		}
	}
	cout << "가중치의 합" << answer;

	return 0;
}
```

<img src="https://user-images.githubusercontent.com/78337047/208380536-c6af20c3-1950-45ae-97a2-7f82f1cdfcc6.png" width="600"/>
<img src="https://user-images.githubusercontent.com/78337047/208380542-ffa17684-9636-4250-8763-1e24996e74da.png" width="600"/>
<img src="https://user-images.githubusercontent.com/78337047/208380545-67ffc270-8e9f-47c3-b1b4-ee8e5749975e.png" width="600"/>
<img src="https://user-images.githubusercontent.com/78337047/208380549-44e0f20d-5665-446f-90f5-052ebfe8011a.png" width="600"/>
<img src="https://user-images.githubusercontent.com/78337047/208380554-4e92bdcd-b896-412b-98f2-058d0cc00eac.png" width="600"/>
<img src="https://user-images.githubusercontent.com/78337047/208380558-039a8442-1c96-4caf-8ca7-7f0d6cc58bfa.png" width="600"/>
<img src="https://user-images.githubusercontent.com/78337047/208380562-262c2c3d-2449-4ea4-840a-857c32d8b5ec.png" width="600"/>
<img src="https://user-images.githubusercontent.com/78337047/208380564-350b700e-9a0d-477b-ba49-e337b241093f.png" width="600"/>
<img src="https://user-images.githubusercontent.com/78337047/208380566-45a8a51a-6373-4347-bb42-23290d7bd666.png" width="600"/>
<img src="https://user-images.githubusercontent.com/78337047/208380569-686faaf0-5772-4b75-a98a-d07e26530e16.png" width="600"/>
<img src="https://user-images.githubusercontent.com/78337047/208380572-3007e815-762c-4e9d-8953-7df6c87a1681.png" width="600"/>
<img src="https://user-images.githubusercontent.com/78337047/208380575-06d40bbd-9453-4011-9c2f-662d55b1d619.png" width="600"/>


## 5. 프림 동작과정 및 구현
```c++
#include<iostream>
#include<vector>
#include <queue>

using namespace std;

vector<pair<int, int>> edge[6];

//연결된 정점인지 저장
bool visited[6];

//사용한 가중치들의 합 저장
int answer;
void prim() {

	//pq.first = 가중치
	//pq.second = 정점
	priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq;
	//임의의 정점에서 시작
	pq.push({ 0,0 });

	while (!pq.empty()) {

		//pq의 탑은 현재 연결된 정점들의 집합에서 갈 수 있는 정점 중 가장 가중치가 적은 정점
		//가장 가까운 정점을 저장 후 pop
		int curNode = pq.top().second;
		int curDis = pq.top().first;
		cout << "pop: " << curDis << ", "  << curNode << endl;

		pq.pop();
		//이 정점이 이미 연결되어있다면 스킵
		if (visited[curNode]) continue;
		//이 정점이 연결되어있지 않다면 연결
		visited[curNode] = true;
		answer += curDis;

		cout << "연결된 정점들 : ";
		for (int i = 0; i < 6; i++) {
			if (visited[i])
				cout << i << ' ';
		}

		cout << "    사용한 가중치 : " << curDis << '\n';

		//새로 연결된 정점에서 갈 수 있는 정점들을 추가
		for (int i = 0; i < edge[curNode].size(); i++) {
			int nextNode = edge[curNode][i].second;
			int nextDis = edge[curNode][i].first;

			//현재 정점에서 갈 수 있는 정점이 이미 연결되어있다면 추가하지 않고 스킵
			if (visited[nextNode]) continue;

			//아직 연결되지 않은 정점,가중치를 모두 pq에 삽입

			cout << "push: " << nextDis << ", " << nextNode << endl;
			pq.push({ nextDis,nextNode });

		}

	}

	cout << "가중치의 합 : " << answer << '\n';
}


int main() {
	ios::sync_with_stdio(false);
	cin.tie(NULL);
	cout.tie(NULL);

	//양방향 간선 저장
	edge[0].push_back({ 16,1 });
	edge[1].push_back({ 16,0 });
	edge[0].push_back({ 21,2 });
	edge[2].push_back({ 21,0 });
	edge[0].push_back({ 19,4 });
	edge[4].push_back({ 19,0 });
	edge[1].push_back({ 11,2 });
	edge[2].push_back({ 11,1 });
	edge[1].push_back({ 5,3 });
	edge[3].push_back({ 5,1 });
	edge[1].push_back({ 6,5 });
	edge[5].push_back({ 6,1 });
	edge[2].push_back({ 33,4 });
	edge[4].push_back({ 33,2 });
	edge[2].push_back({ 14,5 });
	edge[5].push_back({ 14,2 });
	edge[3].push_back({ 10,5 });
	edge[5].push_back({ 10,3 });
	edge[4].push_back({ 18,5 });
	edge[5].push_back({ 18,4 });

	prim();

	return 0;
}
```


<img src="https://user-images.githubusercontent.com/78337047/208380796-a78c7786-f9ff-4459-b68c-acaaef77f802.png" width="600"/>
<img src="https://user-images.githubusercontent.com/78337047/208380803-8893d5bb-d3d9-445f-871c-04c3d08a285a.png" width="600"/>
<img src="https://user-images.githubusercontent.com/78337047/208380809-53a4e049-162c-4144-af96-e4ff91a4bb3c.png" width="600"/>
<img src="https://user-images.githubusercontent.com/78337047/208380811-cba1494d-9aa1-47d6-aa8a-736aa5b6b9b1.png" width="600"/>
<img src="https://user-images.githubusercontent.com/78337047/208380813-873d236e-74b2-4a37-8c7f-ca23847d0bab.png" width="600"/>
<img src="https://user-images.githubusercontent.com/78337047/208380816-7ca09559-17bc-4beb-af77-a27153f004d0.png" width="600"/>
<img src="https://user-images.githubusercontent.com/78337047/208380820-e0f0f8c7-79fe-4f01-bc95-347992a3f730.png" width="600"/>
<img src="https://user-images.githubusercontent.com/78337047/208380823-02f81bb4-89b9-4fb5-9406-c199e082e8a6.png" width="600"/>

## 6. 연습문제
[LEVEL3] 프로그래머스 - 섬 연결하기<br>
https://school.programmers.co.kr/learn/courses/30/lessons/42861<br>

![036](https://user-images.githubusercontent.com/78337047/208380841-89b61e13-1abc-4d92-a86b-f4ac48fd17a2.png)
