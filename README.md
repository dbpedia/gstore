# G(it|raph) Store

A web service for retrieving, validating and storing documents with rdf data (jsonld) in 
1. a SPARQL endpoint using filepath as graph 
2. a git-enabled storage.  

The G is an ORcronym for (git|graph).

You can find the documentation under: https://dbpedia.gitbook.io/databus/v/gstore/

You can find a test instance to try queries on your own under: http://gstore-playground.tools.dbpedia.org/
  
## Overview
![Gstore architecture](./documentation/gstore_dia.svg)

## SHACL patterns in Turtle

Turtle string escapes are processed before SHACL interprets a pattern as a
regular expression. To match a literal dot, escape the backslash in the
Turtle string:

```turtle
@prefix sh: <http://www.w3.org/ns/shacl#> .
@prefix ex: <https://example.org/> .

ex:CodeShape a sh:NodeShape ;
    sh:pattern "^[a-z]+\\.[a-z]+$" .
```

The resulting pattern is `^[a-z]+\.[a-z]+$`. A hyphen can be placed at
the end of a character class, such as `[a-z0-9_.-]`, without escaping it.
