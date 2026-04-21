# DFS (Depth-First Search)

> DFS는 그래프나 트리 구조에서 한 방향으로 최대한 깊게 탐색한 뒤, 더 이상 갈 곳이 없으면 되돌아와 다른 경로를 탐색하는 알고리즘이다.

---

## 🧠 개념 설명

- 시작 노드(Node)에서 출발
- 한 경로를 따라 연결된 노드들을 방문하며 끝까지 탐색
- 더 이상 방문할 노드가 없으면 다른 경로가 있는 노드가 나올때까지 되돌아감
- 이후 다른 경로의 노드들을 동일하게 탐색

***스택(Stack)** 또는 **재귀(Recursive)** 구조를 통해 구현 가능

![DFS](https://velog.velcdn.com/images/gusdh2/post/39a06f87-7153-40c0-925d-2a3b52daeeab/image.gif)

## ⏱️ 시간 복잡도

- 인접 리스트(Adjacency List) → `O(V+E)`
- 인정 행렬(Adjacency Matrix) → `O(V²)`

*V: 정점 수, E: 간선 수

## 🎯 사용 문제

- 모든 경로 탐색이 필요할 때 (미로 탐색, 백트래킹)
- 사이클 탐지
- 연결 요소 찾기
- 위상 정렬
- 트리 순회

***"경로 끝까지 탐색"** 한다는 특징 때문에 경로 기반 문제에 자주 사용

--- 

## 💻 구현 방식

### 1. 재귀(Recursive)

- 함수 호출 스택을 활용하는 방식
- 코드가 간결하고 직관적

```python
def dfs(graph, start, visited):
    visited.append(node)

    for next_node in graph[node]:
        if next_node not in visited:
            dfs(graph, next_node, visited)

    return visited
```

### 2. 스택(Stack)

```python
def dfs(graph, start, visited):
    stack = deque([start])

    while stack:
        node = stack.pop()

        if node not in visited:
            visited.append(node)

            for next_node in graph[node]:
                stack.append(next_node)

    return visited
```

### 📚 요약

- DFS는 깊이 우선 탐색 알고리즘
- 한 경로를 끝까지 탐색 후 다른 경로 탐색
- 시간복잡도: O(V + E)
- 구현: 재귀 or 스택
- 활용: 경로 탐색, 백트래킹, 사이클 검사 등

### 📝 핵심 포인트

- [] 방문 여부 체크 (무한루프 방지)
- [] 범위 체크 (IndexOutOfBounds, StackOverflow)
- [] 그래프 방향성 여부
