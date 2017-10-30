## DFS

### Description
   * DFS is algorithm for traversing or searching tree or graph data structure.
     One starts at the root node and explores as far as possible along each branch before backtracking
    (DFS는 tree나 graph에서 root노드나 자신이 정한 시작점에서 자신이 거치지 않은 노드나 자식노드를 거치며 더이상 갈 노드가 없을 
     때까지 계속해서 깊이 탐색하고 목표노드가 아니라면 다시 최근의 첨가된 부모노드나 갈림길로 돌아와 계속해서 깊이 탐색하는 탐색하는 
     알고리즘 입니다. 다시 말해 다음 레벨의 노드를 탐색하며 목표에 도달할 때까지 반복합니다.)
   * DFS uses stack structure.

### Advantage 
   * DFS is relatively less space complexity.
    (공간복잡도가 상대적으로 적다.)
   * If target node is deep, you can find faster.
    (목표지점이 깊을 수록 더 빠르게 찾을 수 있다.)
### Disadvantage
   * There is no guarantee that the route obtained is the shortest route.
    (구해진 길이 최적의 값이라는 보장이 없다. 경로가 여러개일 경우 목표에 다다르면 탐색을 끝내기에 이 값이 최적이 아닐 수도 있습니
     다.)
   * There is a possibility that fall deep where no target node. therefore we make depth bound that can find a new 
     path.
    (해가 없는 곳에 깊이 빠질 확률이 있기에 깊이 제한(depth bound)을 두어 어느정도 들어가면 새로운 경로를 찾게 해줍니다.) 