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

## Algorithms and additional functionality
Algorithms and other utilities are implemented as free functions. The idea is to keep the graph datastructures as general as possible and not implement too much usecase-specific logic in the form of methods.