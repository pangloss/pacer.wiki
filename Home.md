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

This wiki is the main source of documentation for **developers** working with Pacer.

## Pacer in 60 seconds

Pacer is graph traversal library.     
It defines traversals by chaining [Pipes](http://pipes.tinkerpop.com) together.

<br />

![Diagram 1](wiki/img/PacerHome_img1.png)

<br />

Pacer introduces the notion of [Routes](Routes) to make it easier to work with chains of pipes.

<br />

![Diagram 2](wiki/img/PacerHome_img2.png)

<br />

Pacer allows you to extend graph elements with arbitrary functionality.

<br />

![Diagram 3](wiki/img/PacerHome_img3.png)

<br />

Pacer's flexible Extension model allows you to, effectively, extend the library with your own domain-specific language.

```ruby
# Your graph queries will start looking like this ...

# Get trending posts that were liked by your friends
user_vertex.friends.liked.posts.trending

# Get all faulty hard-drive in some region of your data center.
data_center.region('A').hard_drives.faulty

# Count the number of traffic lights on your drive to the office
home.directions_to('Queen & Spadina).count_traffic_lights
```


## Questions or need help?

[xnlogic] makes a graph database application framework built with Pacer technology.      
If you think a graph database is appropriate for your problem space, the team at XN can provide you the help you need. The XN framework has extremely powerful data modelling capabilities, tight security and
allows you to deliver an incredible domain-specific API to your data with ease.

Pacer also has a [mailing list] where you can go for community support to get you past whatever problems you encounter.

[mailing list]: https://groups.google.com/forum/?hl=en#!forum/pacer-users

Finally, there are great meetup groups like [GraphTO] in Toronto which meets periodically, and conferences like [GraphConnect], held in San Francisco
and other American cities.

[GraphConnect]: http://www.graphconnect.com/
[GraphTO]: http://www.meetup.com/graphTO/


[xnlogic]: http://xnlogic.com
[neo4j]: http://www.neotechnology.com
[JRuby]: http://jruby.org
[ml]: https://groups.google.com/forum/#!forum/pacer-users
