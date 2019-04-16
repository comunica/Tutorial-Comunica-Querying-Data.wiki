This is a tutorial showcasing in which ways you can query data using
[Comunica](https://github.com/comunica/comunica).

There will be several (mostly) separate parts in this tutorial,
some of them requiring programming,
and others requiring configuration of existing solutions.

## Requirements

You will need the following to follow this tutorial:

* [git](https://git-scm.com/)
* [Node.js](https://nodejs.org/en/) (version 8.0 or higher)
* Any kind of editor that be used to edit JavaScript files.

Before we start, clone this repository somewhere 
using `git clone git@github.com:comunica/Tutorial-Comunica-Web-Service.git`, 
and go in the resulting folder to run `npm install`.
Unless otherwise noted in the tutorial,
you're assumed to be in the root folder of the project.

## Steps

1. [Using the Comunica CLI](#1-using-the-comunica-cli)
2. [Adding local data](#2-adding-local-data)
3. [Integrating Comunica in your code](#3-integrating-comunica-in-your-code)
4. [Creating a SPARQL endpoint](#4-creating-a-sparql-endpoint)
5. [Setting up the Web Client](#5-setting-up-the-web-client)

### 1. Using the Comunica CLI

Comunica is a fully modular framework,
meaning any valid components can be added or removed to create the functionality you want.
Since this requires knowledge about existing packages and how to combine them,
there are several pre-configured packages available.
The most important one is
[@comunica/actor-init-sparql](https://github.com/comunica/comunica/tree/master/packages/actor-init-sparql),
which combines all Comunica modules necessary to execute SPARQL queries over a diverse set of sources.

You can install this on your system using `npm install -g @comunica/actor-init-sparql`.
This will give you access to several commands, the important one here being `comunica-sparql`,
which will allow you to execute SPARQL queries.
While there are several extra options you can use, 
the basic use is one or more sources followed by the query:
```bash
comunica-sparql http://fragments.dbpedia.org/2016-04/en -q "SELECT * WHERE { ?s <http://dbpedia.org/property/occupation> <http://dbpedia.org/resource/Computer_scientist> }"
```

Try this out now, you should get a list of all Computer Scientists on dbpedia.
This query uses the TPF endpoint of DBpedia.

> Note: If you don't want to install things globally, 
> or you are having problems with your global npm packages,
> you can replace `comunica-sparql` with `npm run comunica-sparql`,
> which will run the version you installed globally with `npm install` above.

We will cover one of the other installed commands later in the tutorial.

### 2. Adding local data

The modules in our pre-configured Comunica provide support for querying all kinds of data,
not just TPF endpoints.
We will try this out by querying a file containing data of our own.
In the `public` folder of this project you can find the file `data.jsonld`,
which already contains some triples to start from.

#### 2.1 JSON-LD

The data is provided in the [JSON-LD](https://json-ld.org/) format.
This is also the format we use internally for Comunica,
although other RDF formats are also supported,
and will also be used in the second tutorial.

This subsection contains a (really) basic explanation of how the format works,
so if you already know this you can skip to [2.2](#5-querying-the-local-file).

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

#### 2.2 Querying the local file

To query the triples in our file,
we will have to host it somewhere.
(There actually is a module that can also query local files but this is not included in the default install).
Fortunately this project has already been configured to do just that,
which you can start by executing `node index.js`.
This will start a local server,
hosting the data file at http://localhost:3000/data.jsonld.

While this is running, 
you can now use a different terminal to execute the same query over our new source of data:
```bash
comunica-sparql http://localhost:3000/data.jsonld -q "SELECT * WHERE { ?s <http://dbpedia.org/property/occupation> <http://dbpedia.org/resource/Computer_scientist> }"
```
This will show you the 2 computer scientists stored in the given document.
Note that Comunica could immediately handle this new source,
without us telling it that it is now a JSON-LD file instead of a TPF endpoint.

Since we are working with Linked Data,
we want to link our data to already existing datasets so we can execute more advanced queries.
For this we are first going to add some more triples to our document.
Feel free to add your own triples in there meanwhile.
We are going to add the fact that the two people in there
are a member of IMEC (http://dbpedia.org/resource/IMEC)
using the foaf (http://xmlns.com/foaf/0.1/) ontology.

Since we're going to use foaf we add it in our context with
```json
    "foaf": "http://xmlns.com/foaf/0.1/"
```
and then we use `foaf:member` to add the members to the organisation object,
which we also have to add.
```json
    {
      "@id": "dbpedia:IMEC",
      "foaf:member": [
        { "@id": "joachimvh" },
        { "@id": "http://www.rubensworks.net/#me" }
      ]
    }
```

If you are less experienced with JSON-LD,
note that multiple values for the same predicate get added in an array,
since it is impossible to have duplicate keys in the same JSON object.

If we now want to find out for every country how many Computer scientists are working there,
we can execute the following query:
```sparql
SELECT ?country (COUNT(?country) as ?members) WHERE { 
  ?s <http://dbpedia.org/property/occupation> <http://dbpedia.org/resource/Computer_scientist>.
  ?org <http://xmlns.com/foaf/0.1/member> ?s;
       <http://dbpedia.org/ontology/locationCountry> ?country.
}
GROUP BY ?country
```
with the following command
```
comunica-sparql http://localhost:3000/data.jsonld http://fragments.dbpedia.org/2016-04/en -q "SELECT ?country (COUNT(?country) as ?members) WHERE { ?s <http://dbpedia.org/property/occupation> <http://dbpedia.org/resource/Computer_scientist>. ?org <http://xmlns.com/foaf/0.1/member> ?s; <http://dbpedia.org/ontology/locationCountry> ?country. } GROUP BY ?country"
```

Which shows that there are two such people in Belgium!
(And that there are no other foaf links in DBpedia).
Again, Comunica managed to combine these two sources without having any problems with their different formats.
As can be seen, aggregate queries are also supported.


