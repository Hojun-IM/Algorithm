# BFS (Breadth-First Search)

> BFS는 그래프나 트리 구조에서 시작 노드로부터 가까운 노드부터 순차적으로 탐색하는 알고리즘이다.

---

## 🧠 개념 설명

- 시작 노드(Node)에서 출발
- 인접한 노드들을 먼저 모두 방문 
- 그 다음 레벨(거리)의 노드들을 순차적으로 탐색 
- 가까운 노드 → 먼 노드 순으로 탐색 진행

***큐(Queue)** 구조를 통해 구현 가능

![BFS](https://velog.velcdn.com/images/gusdh2/post/85667c54-7a99-4540-a9f9-8b283bc1e519/image.gif)

## ⏱️ 시간 복잡도

- 인접 리스트(Adjacency List) → `O(V+E)`
- 인정 행렬(Adjacency Matrix) → `O(V²)`

*V: 정점 수, E: 간선 수

## 🎯 사용 문제

- 최단 거리 탐색 (가중치 없는 그래프)
- 최소 이동 횟수 (미로, 게임 맵)
- 네트워크 전파 / 확산 문제 
- 레벨 탐색 (트리 depth 계산)
- 연결 요소 탐색

***"가까운 경로부터 탐색"** 한다는 특징 때문에 최단 거리 문제에 자주 사용

--- 

## 💻 구현 방식

### 1. 큐(Queue)

- 함수 호출 스택을 활용하는 방식
- 코드가 간결하고 직관적

```python
def bfs(graph, start, visited):
    queue = deque([start])

    while queue:
        node = queue.popleft()
        
        if node not in visited:
            visited.append(node)
        
            for next_node in graph[node]:
                queue.append(next_node)

    return visited
```

### 📚 요약

- BFS는 너비 우선 탐색 알고리즘
- 가까운 노드부터 순차적으로 탐색 
- 시간복잡도: O(V + E)
- 구현: 큐(Queue)
- 활용: 최단 거리, 레벨 탐색 등

### 📝 핵심 포인트

- [ ] 큐(Queue) 사용 (popleft)
- [ ] 방문 여부 체크 필수 (무한루프 방지)
- [ ] DFS와 다르게 거리 개념이 중요
- [ ] 최단 거리 문제는 BFS 먼저 고려
