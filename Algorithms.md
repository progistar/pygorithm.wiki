# Graph Algorithms

***

## Constraint graph
x<sub>j</sub> - x<sub>i</sub> <= w<sub>ij</sub> 로 이루어진 constraint를 만족하는 X 집합을 찾는 문제.
Bellman-ford algorithm을 활용해서 풀 수 있음:
* each variable x<sub>i</sub> corresponds to a node v<sub>i</sub>
* each constraint x<sub>j</sub> - x<sub>i</sub> <= c<sub>ij</sub> corresponds to an edge v<sub>i->j</sub> with weight w<sub>ij</sub>
* a special node v<sub>0</sub>, where v<sub>0</sub>->v<sub>i</sub> with weight 0
* find single source shortest paths where the source node is v<sub>0</sub> using Bellman-ford algorithm
