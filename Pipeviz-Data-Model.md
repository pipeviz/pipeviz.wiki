The first version of Pipeviz models data as an integer-mapped directed multigraph with sets of arbitrary key/value pairs on both edges and vertices. This structure is very nearly what is conventionally known as a [property graph](https://github.com/tinkerpop/gremlin/wiki/Defining-a-Property-Graph). It is expected that this basic structure will change, significantly, in the near future, but we still document how the data appears (to a frontend client) here, for clarity. 

## Vertex Tuples

Vertices and their in- and out-edges are stored as a 4-tuple, consisting of:

* **id** - A `uint64` id. This is the vertex's unique identifier.
* **vertex** - The actual vertex data itself.
* **outEdges** - An unordered list of the out-edges associated with the vertex.
* **inEdges** - An unordered list of the in-edges associated with the vertex.

Note that, while the value of the identifier is arbitrary, changes to the value are not: the semantic layer is built in such a way that, if the id remains the same, the expectation should be that the contained data *refers* to the "same" state that exists in the world. Exactly what "sameness of state" means is a question resolved at the semantic layer. (Further note: this very may well be a terrible design idea!)

## Vertices

Vertices all have the following properties and structure:

* **type** - a string identifier of the vertex's type. Type indicates which semantic concept the vertex expresses. In practice, these these line up strongly with the 'schemas' we have for such types, but this may become a looser association in the future.
* **props** - an unordered map of string keys to "Properties."

A **Property** is a crucial concept used throughout pipeviz. Each is a 2-tuple, where `value` is an arbitrary value, and `msgsrc` is a number (`uint64`) indicating the last incoming message that modified that property. Properties will continue, probably largely unchanged, throughout any changes we make to the data model.

## Edges

Edges all have the following properties and structure:

* **id** - A `uint64` id. This is the edge's unique identifier. These numeric identifiers for vertices and edges are both drawn from the same integer space. In other words, vertex identifiers are unique not only with respect to other vertices, but also to edges - and vice-versa, necessarily.
* **etype** - a string identifier of the edge's type. As with vertices, type indicates which semantic concept the vertex expresses - particularly the constraints on vertex types that they can connect. Also as with vertices, the properties of edges align strongly with our existing 'schemas,' but this association may loosen in the future.
* **props** - as with vertices, an unordered map of string keys to properties.
* **source** - the `uint64` identifier of the "source" vertex to which this edge attaches. This is sometimes also called the "tail", "base", or the *u* when an edge is expressed as *(u,v)* in conventional symbolic notation.
* **target** - the `uint64` identifier of the "target" vertex to which this edge attaches. Also called the "head," or *v* of *(u,v)*.
