Quicksort big O random partitioning에서 증명
- Randomized quick sort의 expected runtime이 어떻게 되는지 도출.
- 10% 90% partitioning의 runtime과 그 이유

DAG 증명 -> topological sort가 왜 DAG 일수밖에 없는지.
- 주어진 그래프의 topological sort 결과 작성
- 작성한 결과를 포함한 서로 다른 결과 수
- topological sort와 DAG가 필요충분 조건이 성립함을 증명. Lemma 증명 포함.

Floyd warshall 단계
- floyd-warshall의 결과를 value, predecessor matrix 구하기
- 가중치가 같은 간선이 있을 때 Floyd–Warshall로 최단 거리 배열 D와 같은 거리의 최단 경로들을 기록하는 배열 M을 함께 갱신하는 방법 복습

Dijkstra graph traversal node 순서
- 중간까지 전개한 dijkstra algorithm의 표와 weighted graph를 보여주고,
	1. first 4 entries 순서대로 적기
	2. weighted graph의 미지수 weight인 x, y의 가능한 값들 작성
	3. 다음 visit 되는 vertex는?
	4. c 문제의 vertex visit 후 update 되는 vertex의 갱신 정보 (distance, previous) 작성
- 두 dijkstra의 중복 vertex 구하기

prim's algorithm 순서
- Prim's algorithm으로 MST 그리기
- Prim's algorithm으로 도출된 MST 내의 미지수 weight x의 possible range 구하기

kruskal's algorithm 순서
- Kruskal algorithm에 disjoint set을 결합했을 때 time complexity와 그 도출 과정, 답
- edge sorting, cycle 판별 후 알맞은 MST 그리기

T/F kruskal BigO가 nlgn 이다 (X)

T/F NP-hard, NP-complete true false

T/F Dijkstra 음수 간선 가능?
- Negative edge가 있고, negative cycle은 없을 경우 dijkstra가 가능한가?

T/F prim's algorithm과 krukal의 알고리즘의 결과값은 항상 같은가?

어떤 np complete 문제를 reduce 했을 때 np complete 인가?

어떤 np complete 문제가 polynomial time 안에 NP complete 문제로 reduce 될 수 있는가.

Graph에서 최적의 소방서 위치 찾기

전구 문제
- 시간복잡도 상수로 나오는것 말고도 nlogn 으로 증명하는것

Euclidean distance가 왜 guiding map에서 admissible heuristic을 만족하는가

3-SAT의 NP-완전성 증명 복습

음수 간선이 주어졌을 때 사용할 수 있는 최단거리 알고리즘과 사용할 수 없는 알고리즘

P와 NP 문제가 무엇인지 설명하기

P, NP, NP-hard, NP-complete 관계를 다이어그램으로 표현

최단거리 알고리즘에서 특정 자료구조를 사용했을 시 시간복잡도 비교
