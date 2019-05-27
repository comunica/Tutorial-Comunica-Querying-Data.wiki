# JSON-LD summary

This summary provides some extra details on JSON-LD to aid in the [[Querying Data tutorial|Comunica-tutorial:-Querying-Data]].

The given JSON-LD file corresponds to the following 4 triples:
```turtle
@prefix : <http://example.com/> .
@prefix dbpedia: <http://dbpedia.org/resource/> .
@prefix dbpprop: <http://dbpedia.org/property/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema> .

:joachimvh dbpprop:occupation dbpedia:Computer_scientist;
           rdfs:label "Joachim Van Herwegen"@en.
<http://www.rubensworks.net/#me> dbpprop:occupation dbpedia:Computer_scientist.
                                 rdfs:label "Ruben Taelman"@en.
```

Valid JSON-LD files are also valid JSON files,
meaning you can use existing JSON tooling on those files
(which is one of the reasons it's a useful format).
 
At the top of our data file you can see the `@context` field.
This field can be used to provide meaning for the keys and values that appear in the document.
In our case we are just going to use it to define some prefixes,
and the base prefix in case none is provided.

Besides that, there is also the `@graph` field which contains all our "triples".
In JSON-LD URIs are identified as JSON objects containing an `@id` field
which has as value the corresponding URI.
All the other keys in the same object correspond to predicates
that take the above URI as subject and their value as object.
This way it is possible to keep nesting objects to create more triples.

Literals are quite similar.
These can either be represented as a string,
or, in case the language or type have to be defined,
as an object where the `@value` key links to the value
and `@language` can be used to indicate the language of the string.