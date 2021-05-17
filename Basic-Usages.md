
## Background
- ExGremlin inspired and rewritten from Gremlex
- So the basic usages are the same as Gremlex's usages.
- The `*` marked usages are ex_gremlin specific functionalities.

*(from Gremlex's README.md)*

The two main modules that you'll want to use are `ExGremlin.Graph` and `ExGremlin.Client`.

`ExGremlin.Graph` is the module that hosts all the functions needed to build a Gremlin query.
The DSL is a simple set of functions that carries over a graph for every step. Once you've
defined your query, you can simply call `ExGremlin.Client.query/1` to perform it.

## [Gremlin Client Query](Gremlin-Client-Query)

## [Gremlin Management Query(*)](Gremlin-Management-Query)