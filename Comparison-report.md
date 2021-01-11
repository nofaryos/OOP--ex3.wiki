**Hp PC Specifications:** i7, Memory: 16.0GB, Processor: Intel (R) Core (Tm) i7-8565U CPU 1.80GHz 1.99GHz


**In this report we performed run times comparisons of 6 graphs in three different implementations: Jave, Phyton, NetworX.**
**For each of the graphs we checked the run times in each of the implementations mentioned above in the following functions:**

**1. ShortPhat** -function that finds the shortest route, we ran 100 times and selected src and dest at random each time.

**2. BFS** - a function that marks black the vertices to which we were able to reach from the src node. We ran this function 100 times in each of the implementations and selected a random src each time.

**3.Dijkstra**- A function that scans the graph using the weight and the info of each node, starting from the node associated with the key, returns a nodes dictionary of the shortest path from the resulting node. We ran this function 100 time in each of the implementations and selected a random src each time.

**4. Connected_components** - A function that finds all the connected_components in a graph. We ran this function once for each graph in each of the implementations.

**5. Connected_component** - A function that finds the strongly connected component (SCC) of which the resulting node is a part. We ran this function 100 times for each graph in each of the implementations and each time we chose a random key.

***

**You can see from the graphs:**

![](https://github.com/nofaryos/OOP--ex3/blob/master/wiki_images/BFS_1.png)

* BFS- In Python we have access to the in edges and out edges of the graph so when we want to "turn" the edges of the graph we do so within the BFS function, by using the in edges of each node.
In java, on the other hand, we only have access to the out edges, so when we want to turn the edges of the graph we have to create a new graph with inverted edges, we do this using an external function that tranposes the graph. This saves runtime within the BFS function in java.

![](https://github.com/nofaryos/OOP--ex3/blob/master/wiki_images/ShortPath_1.png)

* shortPath as you can see in NetworX it takes the least time to find the short path compared to Python where the Dijkstra algorithm is used.

![](https://github.com/nofaryos/OOP--ex3/blob/master/wiki_images/ConnectedComponent_1.png)

* connected_component as you can see in Python it takes less time to find strong binding components because in Python there is access to the edges compared to java which needs to access additional functions so it takes longer.

![](https://github.com/nofaryos/OOP--ex3/blob/master/wiki_images/ConnectedComponents_1.png)

* connected_components you can see that java takes longer than Python and NetworkX depending on the connected_component that java takes longer.

![](https://github.com/nofaryos/OOP--ex3/blob/master/wiki_images/Dijkstra_1.png)

* Dijkstra it can be seen that java takes less time than NetworkX because NetworkX has a calculation between the source and all the other accessible nodes.
*** 

**Correctness check for some Graph :**



1. Graph G_10_80_1:

* Find the shortest path between (0,9) including the length of the route:

**Python and NetworkX:**


![](https://github.com/nofaryos/OOP--ex3/blob/master/wiki_images/shortPathPython_10_80_(0%2C9).png)


**Java:**


![](https://github.com/nofaryos/OOP--ex3/blob/master/wiki_images/ShortPathJava_10_80(0%2C9)_1.png)


* Finding a connected_component (0):


**Python:**


![](https://github.com/nofaryos/OOP--ex3/blob/master/wiki_images/ConnectedComponentPython_10_80(0)_1.png)


**Java:**


![](https://github.com/nofaryos/OOP--ex3/blob/master/wiki_images/ConnectedComponentJava_10_80(0)_1.png)


* Finding a connected_components in a graph:


**Python and NetworkX:**


![](https://github.com/nofaryos/OOP--ex3/blob/master/wiki_images/ConnectedComponentsPython_10_80_1.png)


**Java:**


![](https://github.com/nofaryos/OOP--ex3/blob/master/wiki_images/ConnectedComponentsJava_10_80_1.png)


2.Graph G_100_800_1:


* Finding the shortest path between (3,20) including the length of the path:


**Python and NetworkX:**


![](https://github.com/nofaryos/OOP--ex3/blob/master/wiki_images/ShotrPathPython(3%2C20)_100_800_1.png)


**Java:**

![](https://github.com/nofaryos/OOP--ex3/blob/master/wiki_images/ShortPhatJava(3%2C20)_100_800_1.png)


* Finding a connected_component (2):


**Python:**


![](https://github.com/nofaryos/OOP--ex3/blob/master/wiki_images/ConnectedComponentPython(2)_100_800_1.png)


**Java:**


![](https://github.com/nofaryos/OOP--ex3/blob/master/wiki_images/ConnectedComponent(2)%20_100_800_1.png)


* Finding a connected_components in a graph:


**Python and NetworkX:**


![](https://github.com/nofaryos/OOP--ex3/blob/master/wiki_images/ConnectedComponensPython_100_800_1.png)


**Java:**


![](https://github.com/nofaryos/OOP--ex3/blob/master/wiki_images/ConnectedComponentsJava_100_800_1.png)





