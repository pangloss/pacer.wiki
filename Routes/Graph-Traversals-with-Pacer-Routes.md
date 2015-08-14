Pacer is all about graph traversals. To traverse the graph with Pacer, you create a **Route**.

A Route is built of a chain of **Steps**. Each step is treated as immutable in that once it is created it should not be changed, and you can create
multiple different routes by building on any existing route because adding steps to a route does not change the existing steps in that route. You can
likewise drop steps off of a route, a useful trick especially for debugging a route that isn't behaving as you expect it to.

When you build a route, no work is done on the graph until you execute it. You can also execute a route repeatedly - they are reusable.

When you do execute a route, it internally builds a single-use pipe to do the work. Most pipes are written in Java and consequently run very
efficiently.

### Difference between Routes and Ruby's Arrays

The most fundamental differentiators a Route has over other Ruby data types are that a Route is **composeable** and that it is **lazy**. Despite these
differences, Routes do still implement Ruby's [Enumerable] module, with certain exceptions. That means that all of the standard ruby functions you are
used to using to manipulate collections are still present. The caveat is that functions like `map` and `select` or `reject` are overridden to create
steps in a lazy route rather than execute immediately as they would by default. A good rule of thumb is that if the Enumerable method would produce another
Array, then it will produce a new Route in Pacer, but if it produces something else, then it works the same. Here's a quick guide to the more commonly
used Enumerable methods:

| Method | Produces a Route | Extended Behaviour | Produce an Array |
|--------|------------------|---------------------------------|---|
| `all?` |   | | <sub>n/a</sub> |
| `any?` |   | | <sub>n/a</sub> |
| `count` |  | | <sub>n/a</sub> |
| `drop` | X | | append `to_a` |
| `first` |  | | <sub>n/a</sub> |
| `flat_map` | X | X | append `to_a` |
| `group_by` |   | | <sub>n/a</sub> |
| `include?` |   | | <sub>n/a</sub> |
| `last` |  | | <sub>n/a</sub> |
| `map` | X | X | `collect` |
| `reduce` | | | <sub>n/a</sub>  |
| `reject` | X | X | negate `find_all` block |
| `select` | X | X | `find_all` |
| `take` | X | | append `to_a` |
| `to_a` |  | | `to_a` |

[Enumerable]: http://ruby-doc.org/core-1.9.3/Enumerable.html

### Getting Results from a Route

To get an array of results from a route, the `to_a` method is the usual way, but any of the techniques in the table above work well. To get a single
element from the route, use the `first` method. For either of these, you may use any filtering method, `take`, or `drop` get the exact elements you
need.

## Graph Traversal

When traversing a graph, you generally start with some collection of Vertices (or one Vertex). If those vertices are part of a graph, then they will
have some edges which connect in turn to other vertices, which have edges to yet more vertices, etc. The basic pattern of graph traversal therefore,
is `vertices.out_e.in_v.out_e.in_v`, or `vertices.in_e.out_v.in_e.out_v`, where you alternate between vertices and edges as you traverse the graph.

Despite working with collections of edges and collections of vertices, it is best to generally think of the individual vertices that each operation is
applied to. Each traversal is just a convenient way of expressing those individual operations against whole populations of graph elements, which don't
generally interact with one another as they flow through the route sequentially.

<a name="out_e" />
### Basic Steps: Stepping onto a collection of Edges

**`out_e`** Step onto all edges that point out of the vertices `v`: `(v)-->()`. This is the 'natural' direction of graph traversal.

**`in_e`** Step onto all edges that point into the vertices `v`: `(v)<--()`. This is the 'reverse' direction of graph traversal.

Usage:

- `v.out_e(:edge_label)` only with a given edge label.
- `v.out_e(:edge_label, :alternate_edge_label)` only with one of the given edge labels.
- `v.out_e(edge_property: "matching value")` only with the exact matching properties.
- `v.out_e { |edge| }` only when the block returns a [truthy] value.
- `v.out_e(Extension)` Extend results with the given extension.
- `v.out_e(:edge_label, Extension, edge_property: "matching value") { |edge| }` combined

[truthy]: https://gist.github.com/jfarmer/2647362

<a name="in_v" />
### Basic Steps: Stepping onto a collection of Vertices

**`in_v`** Step onto all vertices from edges that that point at them `v`: `()-->(v)`. This is the 'natural' direction of graph traversal.

**`out_v`** Step onto all vertices from edges that point away from them `v`: `()<--(v)`. This is the 'reverse' direction of graph traversal.

Usage:

- `e.in_v(vertex_property: "matching value")` only with the exact matching properties.
- `e.in_v { |vertex| }` only when the block returns a [truthy] value.
- `e.in_v(Extension)` Extend results with the given extension.
- `e.in_v(Extension, vertex_property: "matching value") { |vertex| }` combined

See [`filter`](#filter) for extended usage details on the filter options available.
See [`indices`](#indices) for details on index auto-selection.

<a name="both" />
#### The special cases of `both_e` and `both_v`

The **both** steps are interesting for exploring unknown graphs because they can traverse edges regardless of their direction. Their use in production
is likely a sign of a data modelling problem though, because you should always know which direction your edges are pointing from your current position
in the graph. These steps take the same arguments as their directional cousins.

<a name="in-out" />
#### When not to use the `out` and `in` methods

The convenience methods `out` and `in` are nearly equivalent to using `out_e.in_v` and `in_e.out_v`.

> While useful for exploration in the console, they are often not a good idea in production. They don't preserve information about which edge was
> followed in the traversal, making it impossible to use certain useful tools like `subgraph` or the graph export tool rely on that information.

Usage:

- `v.in(:edge_label)` only with the given edge label.
- `v.in(:edge_label, :alternate_edge_label)` only with one of the given edge labels.
- `v.in(vertex_property: "matching value")` only with the exact matching properties.
- `v.in { |vertex| }` only when the block returns a [truthy] value.
- `v.in(Extension)` Extend results with the given extension.
- `v.in(:edge_label, Extension, vertex_property: "matching value") { |vertex| }` combined

See [`filter`](#filter) for extended usage details on the filter options available.
See [`indices`](#indices) for details on index auto-selection.

## Paths

When a traversal walks through the graph, Pacer can keep track of what it encounters on each step along the way. You can access that with the Paths
Route.

Paths are a powerful debugging tool, and also allow you to turn a traversal into a `subgraph` export or output your query for external visualisation using a tool like [yEd]. 

[yEd]: http://www.yworks.com/en/products_yed_about.html

Usage:

The `paths` method takes no arguments, but does return a [Paths Route](Route-Types#path-routes) which has several useful operations.

## Filtering Traversals

After basic traversals, filtering is the most fundamental graph traversal operation. In fact you are already filtering. When you choose to follow only
`out_e(:pizza)` edges, you are filtering out all incoming edges as well as all outgoing edges not labelled 'pizza'. The traversal methods also have
property and block filters built in for convenience. Beyond those simple filters, there are many powerful filters built in to Pacer.

<a name="filter" />
### The `filter` statement

`filter` works exactly like [out_e] or [in_v] for vertex routes or edge routes, except that it does not combine the filtering with traversing. Any
time you traverse with `out_e(some_args)`. you could produce the identical traversal with `out_e.filter(some_args)`.

[out_e]: #out_e
[in_v]: #in_v

#### Filtering by property

Usage:

- `filter(property: value)` exact match one property
- `filter(property: value, other_property: x)` exact match multiple properties
- `filter(property: Set[value1, value2])` Exact match on any one member of the set

#### Filtering with arbitrary code

This is the most powerful form of filtering, but at the expense of speed. Most operations are executed in pure Java and can skip Pacer's element
wrapping steps. Because they are not skipped here, filtering large collections could be several times slower. For smaller collections the impact is
negligible, however.

Usage:

- `filter { |element| }` same as select
- `select { |element| }` keep elements when the block result is [truthy].
- `reject { |element| }` eliminate elements when the block result is [truthy].

Example:

```ruby
graph.v.filter { |v| v[:name] == v[:name].reverse } # find palindromic names.
```

### The `where` statement

With `where` you can produce more sophisticated conditions against an individual element. The where method uses JRuby's own parser for fast and
robust parsing, but reinterprets the expressions in the where clause to build graph traversals instead of Ruby code. The where method only uses a
subset of Ruby's syntax features, and any unsupported expression will raise an exception. No code may be executed through where statements, and they
also can not be used to modify data (unlike SQL or Cypher).

Usage:

- `where("age = 27")`
- `where("age = :age", age: 27)` always use this with user input to avoid [injection attacks].
- `where("age")`
- `where("not age")`

[injection attacks]: http://pic.dhe.ibm.com/infocenter/sprotect/v2r8m0/index.jsp?topic=%2Fcom.ibm.ips.doc%2Fconcepts%2Fwap_injection_attacks.htm

The following pieces of Ruby syntax are valid in a where clause:

```ruby
< > <= >= == !=       # comparisons
=                     # used as a comparison where syntactically allowed
and or not && || !    # boolean logic
+ - * / %             # simple mathematical expressions
( )                   # expression grouping
:symbol               # symbols are replaced by user values
123 123.45            # numeric constants
"abc" 'abc'           # string constants
true false nil [] {}  # boolean, nil, array, or hash constants
```

### The `lookahead` statement

The lookahead is my favourite. Lookaheads allow you to filter based on the context of the node you are traversing, without including those contextual
elements in the results of your traversal.

Usage:

- `lookahead { |route| route.out_e(:is_ok) }` keep only vertices that have at least 1 result for the route in the block
- `lookahead(min: 2) { |route| }` keep only vertices that have at least 2 results for the route in the block
- `lookahead(max: 5) { |route| }` keep only vertices that have between 0 and 5 results for the route in the block
- `lookahead(min: 4, max: 6) { |route| }` min and max can be used in combination

The route in the block does not need to be a traversal. It can also be a filter, another lookahead, a loop, a branch, or any arbitrarily complex
route.

Example:

```ruby
# Find people who are holding at least three jobs

def min_three_jobs(people)
  people.lookahead(min: 3) do |v| 
    v.out_e(:job, current: true)
  end
end
```

### The `neg_lookahead` statement

The most useful thing about `neg_lookahead` is that it can be used to reverse any other filter.

Usage:

- `neg_lookahead { |route| }` keep only vertices that do not have any results for the route in the block

The `min` and `max` arguments can technically be used with `neg_lookahead`, but only if you like your code to be confusing.

Example:

```ruby
  def less_than_three_jobs(people)
    people.neg_lookahead do |v|
      min_three_jobs(v) # see lookahead section above
    end
  end
```

### The `only` and `except` collection filters

If you have a collection of elements or a route to some elements that you want to include or exclude from a traversal, you can do that with these
methods.

Usage:

- `r.only(collection)` 
- `r.only(route)` 
- `r.except(collection)`
- `r.except(route)`

If you pass a route to these methods, it will be evaluated immediately and the results will be turned into a standard Set of elements to filter
against.

### The `is` and `is_not` item filters

Usage:

- `is(element)`
- `is_not(element)`

### Using `as` togther with `is` or `is_not`

Usage:

- `as(:a_name)`, traverse, then `is(:a_name)`
- `as(:a_name)`, traverse, then `is_not(:a_name)`

Example: 

```ruby
# Eliminate repetition of nodes that have circular edges (the node itself is not eliminated)
v.as(:originator).out_e.in_v.is_not(:originator)

# Remove all nodes that have any circular edges
v.as(:originator).lookahead do |route|
  route.out_e.in_v.is_not(:originator)
end
```

### The `random` filter

Useful for sampling and for random walks.

Usage:

- `random(0.01)` randomly keep approximately 1% of elements 
- `random(1000)` given an integer, uses its inverse ie. `random(1.0/n)`

### The `uniq` filter

Remove all duplicate elements from the traversal. Uses a Set internally to keep track of previously seen elements.

Usage:

- `uniq`

### Limit and offset with `take` and `drop`

It is best to use drop before take in most cases or you will end up with a smaller than expected or empty result set.

Usage:

- `route.drop(100).take(100)` the second set of 100 results
- `route[101..200]` equivalent to above

## Sections within Traversals

Sections allow you to manage subtrees of data within a larger graph within the context of a larger traversal. At the level that you mark as the start
of a section, each time the current element at that level changes, the current section changes.

Usage:

- `section(:section_name)`
- `as(:section_name)`

Example:

Consider the following graph, where we start a traversal with a route to `x`:

```
  (x)-->(a)-->(a1)-->(a4)
    \     \-->(a2)-->(a5)
     \     \->(a3)-->(a6)
      \           \->(a7)
       \
        \->(b)-->(b1)-->(b2)
                    \...
```

```ruby
x.out.section(:level1).out.out
```

We traverse first from `x` to `a`, then out further until we get to `a4`. Then we get the next result `a5`, but we are still in the `:level1` section under
`a` because that part of the traversal does not have to change. We can use this fact to limit or sort within a section. If we limit the the section to
2 elements, we can have a traversal that returns only `a4`, `a5`, then `b2`, ... We can also sort the elements within the `:level1` section, which can
bypass some fundamental problems of sorting extremely large datasets when you are dealing with either very large graphs, or any graph traversal
through even a few very high-degree elements which can explode the number of elements that you may otherwise need to touch.


### Sorting a `section` with `sort_section`

When querying a very large data set, most times the data may be sorted structurally without requiring all data to be loaded before being sorted.
Pacer facilitates that with `sort_section`.

Usage:

- `sort_section(:section_name)`
- `sort_section(:section_name) { |element| value_to_sort_by(element) }`

For example, imagine a tree structure with a 32-way branch factor. If you traverse 4 levels deep, you need to load over 1M elements to sort them. Or
if you sort on every second level, you only need to load 1024 elements at each level.

Example:

```ruby
level2 = level1.as(:level1).out.out.sort_section(:level1) { |v| v[:key] }
result = level2.as(:level2).out.out.sort_section(:level2) { |v| v[:key] }
```

### Limiting number of elements in a `section` with `limit_section`

If you want to get some elements from various sections of the graph, especially when the sections can be radically different sizes, `limit_section`
can be very useful.

Usage:

- `limit_section(:section_name, 2)` only include 2 elements from each section

Example:

```ruby
level1.as(:level1).out.out.limit_section(:level1, 1)
```

### Unique elements within a `section` with `uniq_in_section`

Often the simple `uniq` method is useful, but if you need to see how each element is represented within each section of the graph, you can use this
tool to achieve that. The results are not completely unique, but within each section they are.

Usage:

- `uniq_in_section(:section_name)`

Example:

```ruby
level1.as(:level1).out.out.uniq_in_section(:level1)
```

### Collections of the elements in each section with `gather_section`

Sometimes you need to do a job where you are working with the items related to an element via a complex traversal. To do that for a single element is a simple matter of executing a regular route off of that element. When you want to do that for each item in a large collection, you don't want to incur the overhead of rebuilding that route inside a loop. That's where `gather_section` and its related utilities comes in.

The following will produce a route with an array of all products ever ordered by each customer:

```ruby
areas.customers.as(:customer).out(:invoice).out(:line_item).out(:product).gather_section(:customer)
```

This route is especially useful together with `.paths`. It is slightly different from regular paths though, because the path will not contain (in this example) the invoice or line item vertices needed to get from the customer to the products, but could rather look something like this:

```
[<area 51>, <customer 1>, [<product 11>, <product 12>, <product 11>]]
[<area 51>, <customer 2>, [<product 12>, <product 12>]]
...
```

To make this even more useful, there are 2 helper methods:

* `to_hash` executes the route and returns the data as a hash of customer vertices to product vertices:

  ```ruby
  areas.customers.as(:customer).out(:invoice).out(:line_item).out(:product).gather_section(:customer).to_hash
  ```

  ```ruby
  {<customer 1> => [<product 11>, <product 12>, <product 11>],
   <customer 2> => [<product 12>, <product 12>]}
  ```

* `to_ids_hash` executes the route and returns the data as a hash of customer vertex ids to product vertex ids:

  ```ruby
  areas.customers.as(:customer).out(:invoice).out(:line_item).out(:product).gather_section(:customer).to_ids_hash
  ```

  ```ruby
  {"1" => ["11", "12", "11"],
   "2" => ["12", "12"]}
  ```

## Looping Through Repeating Graph Structures

Graphs are frequently structured with repeating elements. For instance if you think of a family tree, you may want to traverse up the ancestry to look
for a specific ancestor. Also, often when time is represented in a graph it is as a succession of points in time that you will want to traverse back
and forth over.

<a name="all" />
### Getting every element in a structure with `all`

Usage:

- `all { |route| arbitrary_steps(route) }`

Example:

Imagine that we have a date structure that looks like this, but we want to get the first of each month, despite the days not being marked as such.

```
      ...-->(December)--------->(January)-->...
            ^   ^    ^          ^   ^   ^
           /    |     \        /    |    \
...-->(363)-->(364)-->(365)-->(1)-->(2)-->(3)-->...
```

```ruby
def first_of_each_month(route)
  route.all do |r|
    next_month = r.in(:month).out(:next_month).as(:m)
    next_month.
      out(:days).
      sort_section(:m) { |d| d[:day_of_year] }.
      limit_section(:month, 1)
  end
end
```

We see here a route taking advantage of several advanced features and making a structured traversal, all within a repeating route section. It is also
worth noting that there is no ambiguity in the construction of the repeating section of the route. Most query languages are limited by their syntax to
only very simple repeat patterns.

<a name="deepest" />
### Jumping to the first or last element with `deepest`

Usage:

- `deepest { |route| arbitrary_steps(route) }`

Example:

```ruby
def earliest_known_ancestors(route)
  route.deepest do |r|
    r.in(:ancestor)
  end
end
```

In this example, we may get a large collection of ancestors, but they will all share the quality of having no incoming ancestor edges while being
ancestors of at least one of the elements in the given route.

### Breadth-first search through a structure

Traversals typically work through the graph in depth-first order. Pacer allows you to do breadth-first searches with repeating traversals by
implementing a simple hack to do them quite efficiently. You can use the same types of traversals as illustrated in [all] and [deepest] examples.

Usage:

- `breadth_first { |route| arbitrary_steps(route) }`

### Custom `loop` / `while` logic

The previously described [all] and [deepest] traversals are just wrappers over this. When those simple patterns aren't quite what you need, this will give you maximum flexibility.

Unlike most steps, a custom loop requires 2 blocks. The traversal logic for how to perform each repeating step is given to `loop`. The control logic
that determines what to do with each element after it is produced by the traversal logic and before it is fed back into it is given to `while`.

Usage:

- `loop { |route| arbitrary_steps(route) }.while { |element, depth| }`
- `loop { |route| arbitrary_steps(route) }.while { |element, depth, path| }`

See [all] or [deepest] for examples of traversals inside the loop block.

The `while` block controls the loop by returning either `:loop`, `:emit`, or `:loop_and_emit`.

Some elements passed to the while block will be source elements. They have a depth of 0, and have never run through the loop traversal at all.

- `:loop` = do not emit the element into the results of this traversal, but feed it back through the loop
- `:emit` = emit the element into the results of this traversal, but do not feed it back through the loop
- `:loop_and_emit` = both emit the element and feed it back through the loop
- `:emit_and_loop` = same as `:loop_and_emit` because I could never remember which to use
- `nil` or `false` = don't emit this element and don't feed it back through the loop

## Pursuing alternate paths using Branching

Branching is very useful when your graph data is imperfect, either for legacy reasons, because it comes from various sources, or for a variety of
other reasons. 

<a name="branch" />
### The `branch` statement

Usage:

- `branch { |route| }.branch { |route| }.merge`

> The addition of `merge` is not strictly necessary, but is a good idea because otherwise if you try to do two 2-way branches in a row, without a
> merge statement between them, you will accidentally produce one 4-way branch. This is an easy mistake to make if you build the branches with helper
> methods.

Example:

```ruby
def all_linked_bank_accounts(person)
  person.branch do |b|
    b.out(:bank_accounts)
  end.branch do |b|
    b.out(:company).out(:bank_accounts)
  end.branch do |b|
    b.in(:trust_for).out(:bank_accounts)
  end.merge
end
```

Branches are very useful when combined with filters:

```ruby
person.branch do |b|
  b.filter(gender: 'female').out(:mother)
end.branch do |b|
  b.filter(gender: 'male').out(:father).out(:mother)
end.merge
```

### The `merge` and `merge_exhaustive` statements

Both of these statements achieve the same goal of terminating a branch declaration. `merge` is the default behaviour and is technically optional, but
recommended as explained [above](#branch).

Usage:

- `merge` round-robin strategy (default)
- `merge_exhaustive` completely exhaust each branch in order before starting on the next one.

## Summarizing data

### `count` 

### `frequencies`

Returns a map from distinct items in the route to the number of times they appear.