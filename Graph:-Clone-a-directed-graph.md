### Question:
> Clone an undirected graph. Each node in the graph contains a label and a list of its neighbors.

#### High Level Approach:
> Do a breadth first search of the input graph and while cloning individual graph nodes, check if you have already created that graph node or not. We can use a hashmap to keep track of already created graph nodes.


> * Time Complexity: O(V + E)
> * Space Complexity: O(V + E)

#### Working Solution:
[CloneGraphDriver.java](https://github.com/mbhushan/codique/blob/master/graph_CloneUndirectedGraph/src/com/manib/graph/CloneGraphDriver.java)

###### *Send me a pull request if you feel this solution can be improved further.*