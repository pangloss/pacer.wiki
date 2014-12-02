Pacer is a JRuby library that enables very expressive graph traversals.

It currently supports all of the major graph databases including [OrientDB](http://orientdb.com), [Neo4j](http://neo4j.org)
and [Dex](http://www.sparsity-technologies.com/dex) thanks to the
[Tinkerpop](http://tinkerpop.com) graphdb stack. Plus there's a very
convenient in-memory graph called [TinkerGraph](https://github.com/tinkerpop/blueprints/wiki/TinkerGraph) which is part of
[Blueprints](http://blueprints.tinkerpop.com).


Pacer allows you to create, modify and traverse graphs using very fast
and memory efficient stream processing thanks to the very cool
[Pipes](http://pipes.tinkerpop.com) library. That also means that almost
all processing is done in pure Java, so when it comes the usual Ruby
expressiveness vs. speed problem, you can have your cake and eat it too,
it's very fast!

This wiki will be the main source of documentation for **developers** working with Pacer.

## Quick navigation

| Overview           |  Development               |
|--------------------|----------------------------|
| [[Getting Started]]| [[Supported Graph Databases]] |
| [[Fundamentals]]   | [[Contributing]]          |


## Questions or need help?

Pacer has a [mailing list][ml], you are welcome to join or start a discussion!

Check out our site at [XN Logic][xnlogic] for different ways of getting in touch, scheduling training or obtaining support or professional services. XN Logic
has created an application framework built on top of Pacer that provides an excellent and extensive REST API with Security and powerful Data Modelling
capabilities. It's a great way to go from prototype to production for business applications in a very short timeframe.

[xnlogic]: http://xnlogic.com
[neo4j]: http://www.neotechnology.com
[JRuby]: http://jruby.org
[ml]: https://groups.google.com/forum/#!forum/pacer-users
