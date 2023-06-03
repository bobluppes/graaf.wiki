# Architecture Overview
The Graaf library consists of two components:

1) The graph datastructures
2) Algorithms and additional functionality

## Graph datastructures
The abstract `graph` class is the main datastructure of a graph and holds the adjacency list as well as containers for the vertices and edges.

There are two graph specializations which publicly inherit from `graph`:

- `directed_graph`
- `undirected_graph`

These specializations handle their edges differently and hence provide overrides for the pure virtual functions `do_has_edge`, `do_get_edge`, `do_add_edge`, and `do_remove_edge`. 

For undirected graphs, an edge between vertex *a* and vertex *b* is the same as an edge between vertex *b* and vertex *a*, but it his only stored once in memory.

### Weighted graphs
Certain algorithms (such as A*) operate on weighted graphs. To instantiate a weighted graph, construct one of the aforementioned graph specializations as pass an additional template parameter:

```c++
directed_graph<int, float, edge_type::WEIGHTED> my_graph{};
```

Weighted graphs can have both primitive numeric types and user defined classes for their edge types. To provide a common interface between the two, a user defined class must publicly inherit from `weighted_edge` and implement the pure virtual `get_weight` method. When a primitive numeric is used for the edge type, it is automatically wrapped in a `primitive_numeric_adapter`, which inherits from `weighted_edge`.

Since we rely on inheritance here, these edges are internally stored as `std::shared_ptr<weighted_edge<T>>`. Once an edge is retrieved by calling `get_edge`, the weight can be accesses like so:

```c++
const auto edge_weight{my_graph.get_edge(vertex_id_1, vertex_id_2)->get_weight()};
```

## Algorithms and additional functionality
Algorithms and other utilities are implemented as free functions. The idea is to keep the graph datastructures as general as possible and not implement too much usecase-specific logic in the form of methods.