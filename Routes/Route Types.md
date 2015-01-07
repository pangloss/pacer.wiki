When talking about the type of route, we mean the types of the route's items.     
Pacer defines different types of routes that support different methods:
 * [`:vertex`](#vertex-routes)
 * [`:edge`](#edge-routes)
 * [`:mixed`](#mixed-routes) (vertices and/or edges)
 * [`:path`](#path-routes) (Array of alternating vertices and edges)
 * `:string` / `:object`
 * `:array`
 * `:hash`

You can get the type of a route, by calling the `element_type` method, which returns a symbol.

You can see how these routes are defined [`here`](https://github.com/pangloss/pacer/tree/master/lib/pacer/core) and [`here`](https://github.com/pangloss/pacer/tree/master/lib/pacer/core/graph).


----

## Common Methods

The following tables list methods that are supported by multiple route types.

#### Traversal

| Method | Vertex Route | Edge Route | Mixed Route | Path Route | Array Route | String Route |
| ------ |:------------:|:----------:|:-----------:|:----------:|:-----------:|:------------:|
| `out_e` | ![](img/checkmark.png) |  | ![](img/checkmark.png) |  |  |  |
| `in_e` | ![](img/checkmark.png) |  | ![](img/checkmark.png) |  |  |  |
| `both_e` | ![](img/checkmark.png) |  | ![](img/checkmark.png) |  |  |  |
| `out` | ![](img/checkmark.png) |  | |  |  |  |
| `in` | ![](img/checkmark.png) |  | |  |  |  |
| `both` | ![](img/checkmark.png) |  | |  |  |  |
| `out_v` | | ![](img/checkmark.png) | ![](img/checkmark.png) |  |  |  |
| `in_v` |  | ![](img/checkmark.png) | ![](img/checkmark.png) |  |  |  |
| `both_v` | |  ![](img/checkmark.png) | ![](img/checkmark.png) |  |  |  |


#### Range

| Method | Vertex Route | Edge Route | Mixed Route | Path Route | Array Route | String Route |
| ------ |:------------:|:----------:|:-----------:|:----------:|:-----------:|:------------:|
| `range(a,b)` | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) |
| `limit(n)` | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) |
| `offset(m)` | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) |
| `at(i)` | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) |

#### Predicates

| Method | Vertex Route | Edge Route | Mixed Route | Path Route | Array Route | String Route |
| ------ |:------------:|:----------:|:-----------:|:----------:|:-----------:|:------------:|
| `empty?` | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) |
| `edges_route?` | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) |
| `vertices_route?` | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) |
| `mixed_route?` | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) |



#### Informative

| Method | Vertex Route | Edge Route | Mixed Route | Path Route | Array Route | String Route |
| ------ |:------------:|:----------:|:-----------:|:----------:|:-----------:|:------------:|
| `count` | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) |
| `element_type` | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) |
| `properties` | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) |  |  | |
| `[:property_name]` | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) |  |  | |

#### Other


| Method | Vertex Route | Edge Route | Mixed Route | Path Route | Array Route | String Route |
| ------ |:------------:|:----------:|:-----------:|:----------:|:-----------:|:------------:|
| `uniq` | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) |
| `branch` | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) |
| `paths` | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) |
| `subgraph` | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | ![](img/checkmark.png) | | |
| `labels` | |  ![](img/checkmark.png) | ![](img/checkmark.png) |  |  |  |

## Vertex Routes

| Method | Description |
| ------ | ----------- |
| `out_e` | Return an edge route containing all outgoing edges from vertices in this route. |
| `in_e`  | Return an edge route containing all incoming edges to vertices in this route.|
| `both_e`  | Return an edge route containing all edges (incoming & outgoing) of vertices in this route. |
| `out` | Return a vertex route containing all outgoing neighbours of vertices in this route. Equivalent to `out_e.in_v` |
| `in`  | Return a vertex route containing all incoming neighbours of vertices in this route. Equivalent to `in_e.out_v` |
| `both`  | Return a vertex route containing all neighbours (incoming & outgoing) of vertices in this route. |

## Edge Routes

_Terminology:_ We say that an edge goes from an `out_vertex` to an `in_vertex`.

| Method | Description |
| ------ | ----------- |
| `out_v` | Return a vertex route containing all out vertices (i.e. "from vertices") of edges in this route. |
| `in_v`  | Return a vertex route containing all in vertices (i.e. "to vertices") of edges in this route.|
| `both_v`  | Return a vertex route containing all (in & out) vertices of edges in this route.|
| `labels` | Return a string route containing all edge labels of edges in this route.|


## Mixed Routes

Mixed (i.e. vertices and edges) routes can be created by merging vertex and edge branches.     
For example, the following route will contain one vertex and one edge
```ruby
g.v.branch {|r| r.out_e.limit(1)} .branch {|r| r.limit(1) } .merge
```

## Path Routes

This route contains paths through the graph, each path is an array of objects.    
Notice that not all objects in a path are necessarily graph elements. For example, consider the following traversal:
```ruby
g.v.out_e.labels.paths
```
Each path in this traversal is an array with 3 objects - A vertex, an edge and a string.

For example, with our [test data](Quick-Start#create-and-populate-a-graph), the traversal above returns a route with the following paths:
```
[#<V[1]>, #<E[5]:1-flies_to-3>, "flies_to"] 
[#<V[1]>, #<E[4]:1-flies_to-3>, "flies_to"] 
[#<V[1]>, #<E[3]:1-flies_to-4>, "flies_to"]
[#<V[2]>, #<E[1]:2-flies_to-4>, "flies_to"] 
[#<V[2]>, #<E[0]:2-flies_to-1>, "flies_to"] 
[#<V[4]>, #<E[2]:4-flies_to-2>, "flies_to"]
```



----

<sub>
Icon made by [Alessio Atzeni](http://www.alessioatzeni.com) from [www.flaticon.com](http://www.flaticon.com), licensed under [Creative Commons BY 3.0](http://creativecommons.org/licenses/by/3.0/).
</sub>
