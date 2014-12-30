Routes
======

Pacer is all about graph traversals. To traverse the graph with Pacer, you create a __Route__.

## What is a route?

A route is a __collection__ of items that is __composable__, __lazily-loaded__ and __reusable__:

 * Routes implement Ruby's [Enumerable](http://ruby-doc.org/core-1.9.3/Enumerable.html) module (with certain exceptions).
 * We define routes by composing them with one another.
 * When you build a route, no work is done on the graph until you execute it. 
 * You can execute a route repeatedly.

#### Example

Let's define a route that finds all flights, with 1 connection, from NYC to LA:
 * Start with a route that finds all airports (i.e. vertices) in NYC.
 * Compose it with a route that finds all outgoing flights (i.e. out-edges).
 * Compose it with a route that finds all destination airports (i.e. in-vertices).
 * Compose it with a route that finds all outgoing flights (i.e. out-edges) again.
 * Compose it with a route that finds all destination airports (i.e. in-vertices) in LA.

<br /><br />

![Routes Example](img/Routes1.png)

<br /><br />

In Pacer, the code that creates (and executes) this route will look like this:
```ruby
g.v(city: 'NYC').out_e.in_v.out_e.in_v(city: 'LA').paths
```

## The Basics

#### Traversing

The most commonly used routes in Pacer are 
 * _Vertex routes_ that support the `out_e` and `in_e` methods.
 * _Edge routes_ that support the `in_v` and `out_v` methods.

The common usage patterns are:
```ruby
# Traversing the graph by following outgoing edges
vertices.out_e.in_v
```

```ruby
# Traversing the graph by following incoming edges
vertices.in_e.out_v
```

```ruby
# Traversing the graph in both directions
vertices.out_e.in_v.in_e.out_v
```


#### Filtering

Both, vertex and edge, routes can be filtered based on properties value(s).
In addition to that, edge routes can be filtered by the label of the edge.

For example, we can define the following routes in a social network graph.
```ruby

# Find users by name
graph.v(type: 'user', name: 'Bob')

# Find users that Bob follows
graph.v(type: 'user', name: 'Bob').out_e(:follows).in_v(type: 'user')

# Find followers of users that Bob follows
graph.v(type: 'user', name: 'Bob').out_e(:follows).in_v(type: 'user').in_e(:follows).out_v(type: 'user')
```



## Route Types

The methods supported by a routes depend on the type of its items.
Pacer defines the following commonly-used route types:
 * Vertex
 * Edge
 * Mixed (vertices and/or edges)
 * Path (Array of alternating vertices and edges)
 * Array
 * String

You can see how these routes are defined [`here`](https://github.com/pangloss/pacer/tree/master/lib/pacer/core) and [`here`](https://github.com/pangloss/pacer/tree/master/lib/pacer/core/graph).




