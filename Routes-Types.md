When talking about the type of route, we mean the types of the route's items.     
Pacer defines different types of routes that support different methods:
 * [Vertex](#vertex-routes)
 * [Edge](#edge-routes)
 * Mixed (vertices and/or edges)
 * Path (Array of alternating vertices and edges)
 * Array
 * String

You can see how these routes are defined [`here`](https://github.com/pangloss/pacer/tree/master/lib/pacer/core) and [`here`](https://github.com/pangloss/pacer/tree/master/lib/pacer/core/graph).

----

## Vertex Routes

| Method | Description |
| ------ | ----------- |
| `out_e` | Get an edge route containing all outgoing edges |
| `in_e`  | Get an edge route containing all incoming edges |
| `both_e`  | Get an edge route containing both incoming & outgoing edges |
| `out` | Get a vertex route containing all outgoing neighbours. Equivalent to `out_e.in_v` |
| `in`  | Get a vertex route containing all incoming neighbours. Equivalent to `in_e.out_v` |
| `both`  | Get a vertex route containing all neighbours (incoming & outgoing). |

## Edge Routes

_Terminology:_ We say that an edge goes from an `out_vertex` to an `in_vertex`.

| Method | Description |
| ------ | ----------- |
| `out_v` | Get a vertex route containing all out vertices (i.e. "from vertices") |
| `in_v`  | Get a vertex route containing all in vertices (i.e. "to vertices") |
| `both_v`  | Get a vertex route containing both in & out vertices |




