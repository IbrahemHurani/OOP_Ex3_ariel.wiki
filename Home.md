assignment for weighted directed graph:
![image](https://user-images.githubusercontent.com/86603326/147368829-54ef74ed-bdd5-452e-95d1-e2efc3327bfd.png)

an introduction for my algorthim:

my algorthim implements the weighted directed graph in python the important important classes in my algorthim:
* class Node:in the class implement the information for node the id and location the graph and weight.
* class DiGraph: this class implements GraphInterface the function implements in this class 
```python
1.def v_size(self) -> int:#this function return the size of nodes in the graph
2.def e_size(self) -> int:#this function return the size of edge in the graph
3.def get_all_v(self) -> dict:#this function return all the nodes in the graph
4.def all_in_edges_of_node(self, id1: int) -> dict:#this funtion return all the in edges for signal node
5.def all_out_edges_of_node(self, id1: int) -> dict:#this function return all the out edge for signal node
6.def get_mc(self) -> int:#this function  Returns the current version of this graph,on every change in the graph state 
7.def add_edge(self, id1: int, id2: int, weight: float) -> bool:#this fucntion to add edge for node to node in the garph
8.def add_node(self, node_id: int, pos: tuple = None) -> bool:#this function to add node in the graph
9.def remove_node(self, node_id: int) -> bool:#this funtion to reomve node in the graph
10.def remove_edge(self, node_id1: int, node_id2: int) -> bool:#this function to remove edge in the graph
``` 




