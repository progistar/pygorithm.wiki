# Graph Algorithms

***

<details><summary> <h2> Bellman-ford algorithm </h2> </summary>
Single source - all destinations (SSSP; single source shortest path)
* |V-1| 만큼 edges를 확인하면 최단경로를 구할 수 있음
* weight < 0 인 경우도 처리가 가능함
* negative cycle이 있는 경우, |V-1|에서 한 번 더 업데이트해서 여부를 판단할 수 있음 (최단경로가 변하면 negative cycle이 있는 것).
</details>

<details><summary> <h2> Constraint graph </h2> </summary>
x<sub>j</sub> - x<sub>i</sub> <= w<sub>ij</sub> 로 이루어진 constraint를 만족하는 X 집합을 찾는 문제.
Bellman-ford algorithm을 활용해서 풀 수 있음:
* each variable x<sub>i</sub> corresponds to a node v<sub>i</sub>
* each constraint x<sub>j</sub> - x<sub>i</sub> <= c<sub>ij</sub> corresponds to an edge v<sub>i->j</sub> with weight w<sub>ij</sub>
* a special node v<sub>0</sub>, where v<sub>0</sub>->v<sub>i</sub> with weight 0
* find single source shortest paths where the source node is v<sub>0</sub> using Bellman-ford algorithm
</details>

<details><summary> <h2> Dijkstra </h2> </summary>
Single source - all destinations (SSSP; single source shortest path)
* priority queue를 통해서, 현 상황에서 최단 경로인 노드를 방문해서 relaxation을 진행하면, 해당 노드는 다시 방문할 필요가 없다는 전제.
* weight < 0 인 경우는 처리가 불가능함. 노드를 다시 방문하는 경우가 발생하기 때문에, 알고리즘의 전제를 위배.
</details>