Classes:

Node: represents a vertex in a graph and contains its GeoLocation which is represented by tuple and key.

Edge: represents an edge in a graph and contains source, destination, and the weight of the edge.

DiGraph: represents the whole graph. we implemented it using a dict of nodes and a dict of dict of edges.

GraphAlgo: Functions explanation:
 
shortestPath: in this function we used Dijkstra's Algorithm with the help of another matrix so we can use her to save our path in the list and then return it.
  
centerPoint: in this function we used Floyd Warshall Algorithm to get our matrix of shortest paths from each vertex to each vertex, then we saved the shortest distance of each vertex in a temp array and returned the max value in this array.
  
TSP: in this function we also used Floyd Warshall Algorithm.
  
save: saves our graph object into a JSON file.
  
load: reads a JSON file and loads it as graph.
  
plot_graph:in this function we used matplotlib to be able to present the graph.