# welcome to Wiki for assignment three in course OOP

![image](https://user-images.githubusercontent.com/86603326/147388533-f3677fd5-af2f-4e1f-8296-f27a041d3609.png)

# an introduction:
this is assignment three in course OOP.this assignment about the graph bulid the graph from zero and how to add nodes or edges and how to remove it can see this in class DiGraph,in class GraphAlgo have function to find graph center and TSP in the Graph and short path.you can show in this assignment all algorthims problem belongs for the directed weighted graph and the deffirence between the java and python.

# Explain about Algorthim:
the algorthim is complex with three classes and two interface
1. class Node with variable:
```python
* self.id 
* self.tag 
* self.weight 
* self.info
* self.pos 
```
2. class DiGraph implements GraphInterface and this class for bulid the graph like add node or remove node or add edge and remove edge

variables:

```python
* self.Nodes = {}
* self.Edges = {}
* self.in_edges = {}
* self.mc 
* self.size_of_nodes 
* self.size_of_edges 
```
and implements this methods:
```python
def v_size(self) -> int:
def e_size(self) -> int:
def get_all_v(self) -> dict:
def all_in_edges_of_node(self, id1: int) -> dict:
def all_out_edges_of_node(self, id1: int) -> dict:
def get_mc(self) -> int:
def add_edge(self, id1: int, id2: int, weight: float) -> bool:
def add_node(self, node_id: int, pos: tuple = None) -> bool:
def remove_node(self, node_id: int) -> bool:
def remove_edge(self, node_id1: int, node_id2: int) -> bool:
```
3.class GraphAlgo implemets GraphAlgoInterface and this class to know another information about the graph was build like a graph center or the short path in the graph and the Tsp 

variables:
```python
* self.graph
```
and implements this methods:
```python
def get_graph(self) -> GraphInterface:
def load_from_json(self, file_name: str) -> bool:
def save_to_json(self, file_name: str) -> bool:
def shortest_path(self, id1: int, id2: int) -> (float, list):
def TSP(self, node_lst: List[int]) -> (List[int], float):
def centerPoint(self) -> (int, float):
def plot_graph(self) -> None:
```
to another information about the methods go to my [Readme](https://github.com/IbrahemHurani/OOP_Ex3_ariel)

