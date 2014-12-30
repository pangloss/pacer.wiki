Routes
======

Pacer is all about graph traversals. To traverse the graph with Pacer, you create a __Route__.

## What is a route?

A route is a collection of items that is composable, lazily-loaded and reusable:

 * Routes implement Ruby's [Enumerable](http://ruby-doc.org/core-1.9.3/Enumerable.html) module (with certain exceptions).
 * They are composed of immutable steps (i.e. atomic routes).
 * When you build a route, no work is done on the graph until you execute it. 
 * You can also execute a route repeatedly - they are reusable.

#### Example

In order to find all flights, with 1 connection, from NYC to LA.
You will define the following route:
 * A route that finds all airports (i.e. vertices) in NYC.
 * Compose it with a route that finds all outgoing flights (i.e. out-edges).
 * Compose it with a route that finds all destination airports (i.e. in-vertices).
 * Compose it with a route that finds all outgoing flights (i.e. out-edges) again.
 * Compose it with a route that finds all destination airports (i.e. in-vertices) in LA.

In Pacer, the code that creates (and executes) this route will look like this:
```ruby
g.v(city: 'NYC').out_e.in_v.out_e.in_v(city: 'LA')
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




