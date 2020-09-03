## DEPRECATED: This guide has been replaced with several [getting started with querying guides](https://comunica.dev/docs/query/getting_started/)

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
using `git clone https://github.com/comunica/Tutorial-Comunica-Querying-Data.git`, 
and go in the resulting folder to run `npm install`.
Unless otherwise noted in the tutorial,
you're assumed to be in the root folder of the project.

## Steps

1. [Querying from the command line](#1-querying-from-the-command-line)
2. [Querying from different sources](#2-querying-from-different-sources)
3. [Querying from JavaScript applications](#3-querying-from-javascript-applications)
4. [Setting up a SPARQL endpoint](#4-setting-up-a-sparql-endpoint)
5. [Setting up a Web client](#5-setting-up-a-web-client)

### 1. Querying from the command line

Comunica is a fully _modular framework_,
which means that modules can be _added_ or _removed_ to achieve the functionality you want.
Since the need for certain combinations of functionality is quite standard,
there are several pre-configured packages available.
The most important one is
[@comunica/actor-init-sparql](https://github.com/comunica/comunica/tree/master/packages/actor-init-sparql),
which combines all Comunica modules necessary to execute SPARQL queries over a diverse set of sources.

You can install this on your system by running the following command:

```bash
npm install -g @comunica/actor-init-sparql
```

By installing this, you will be given access to several commands, the important one here being `comunica-sparql`,
which will allow you to execute SPARQL queries from the command line.
While there are several options you can use, 
the basic use is to define one or more sources (such as the [DBpedia TPF entrypoint](https://fragments.dbpedia.org/2016-04/en)) followed by a SPARQL query string:

```bash
comunica-sparql https://fragments.dbpedia.org/2016-04/en -q "SELECT * WHERE { ?s <http://dbpedia.org/property/occupation> <http://dbpedia.org/resource/Computer_scientist> }"
```

If you try this out, you should get a list of all Computer Scientists on DBpedia:

```
[
{"?s":"http://dbpedia.org/resource/Alex_Fielding"},
{"?s":"http://dbpedia.org/resource/Andy_Hertzfeld"},
{"?s":"http://dbpedia.org/resource/Barry_Leiba"},
...
```

> Note: If you don't want to install things globally, 
> or you are having problems with your global npm packages,
> you can replace `comunica-sparql` with `npm run comunica-sparql`,
> which will run the version you installed globally with `npm install` above.
> 
> You will need to add a double dash after the command for additional parameters so the example above becomes 
> ```bash
> npm run comunica-sparql -- https://fragments.dbpedia.org/2016-04/en -q "SELECT * WHERE { ?s <http://dbpedia.org/property/occupation> <http://dbpedia.org/resource/Computer_scientist> }"
> ```

You can see more of the options with the `-h` parameter,
which will give you the following:
```bash
comunica-sparql evaluates SPARQL queries

Usage:
  comunica-sparql http://fragments.dbpedia.org/2016-04/en [-q] 'SELECT * WHERE { ?s ?p ?o }'
  comunica-sparql http://fragments.dbpedia.org/2016-04/en [-q] '{ hero { name friends { name } } }' -i graphql
  comunica-sparql http://fragments.dbpedia.org/2016-04/en [-f] query.sparql'
  comunica-sparql http://fragments.dbpedia.org/2016-04/en https://query.wikidata.org/sparql ...
  comunica-sparql hypermedia@http://fragments.dbpedia.org/2016-04/en sparql@https://query.wikidata.org/sparql ...

Options:
  -q            evaluate the given SPARQL query string
  -f            evaluate the SPARQL query in the given file
  -c            use the given JSON configuration file (e.g., config.json)
  -t            the MIME type of the output (e.g., application/json)
  -i            the query input format (e.g., graphql, defaults to sparql)
  -b            base IRI for the query (e.g., http://example.org/)
  -l            sets the log level (e.g., debug, info, warn, ... defaults to warn)
  -d            sets a datetime for querying Memento-enabled archives'
  --help        print this help message
  --listformats prints the supported MIME types
  --version     prints version information
```

The `--listformats` option can be useful to help decide which output format you want.
For example, we can also output the results of a CONSTRUCT query to JSON-LD by adding `-t application/ld+json`:
```bash
comunica-sparql https://fragments.dbpedia.org/2016-04/en -q "CONSTRUCT WHERE { ?s <http://dbpedia.org/property/occupation> <http://dbpedia.org/resource/Computer_scientist> }" -t application/ld+json
```

We will cover one of the other installed commands later in the tutorial.

### 2. Querying from different sources

The modules in our pre-configured Comunica instance provide support for querying all kinds of data _(SPARQL endpoints, TPF entrypoints, RDF files, ...)_.
In this step, we will query an RDF file that we can modify locally.

#### 2.1 Creating a JSON-LD file 

We are going to work with the [JSON-LD](https://json-ld.org/) format.
We also use this format typically for configuration files within Comunica, as this works well together with JavaScript.

If you are not familiar with JSON-LD, some more details can be found on a separate wiki [[page|JSON‐LD-summary]].

Start by creating a file called `data.jsonld` in the root folder of the project.
In this file we are going to add our RDF data.
For our tutorial, we are going to add the following triples:
```json
{
  "@context": {
    "@base": "http://example.com/my-ontology#",
    "dbpedia": "http://dbpedia.org/resource/",
    "dbpprop": "http://dbpedia.org/property/",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
    "foaf": "http://xmlns.com/foaf/0.1/"
  },
  "@graph": [
    {
      "@id": "joachimvh",
      "rdfs:label": { "@value": "Joachim Van Herwegen", "@language": "en"},
      "dbpprop:occupation": { "@id": "dbpedia:Computer_scientist"}
    },
    {
      "@id": "http://www.rubensworks.net/#me",
      "rdfs:label": { "@value": "Ruben Taelman", "@language": "en"},
      "dbpprop:occupation": { "@id": "dbpedia:Computer_scientist"}
    }
  ]
}
```
Feel free to use different names (but if you change the @ids you will have to keep this into account for the next steps).

#### 2.2 Querying our local file

In order to query the RDF triples from our file,
we have to make it available on a dereferencable URL 
_(unless you use [the Comunica instance that queries from local files](https://github.com/comunica/comunica/tree/master/packages/actor-init-sparql-file#readme))_.

We are going to use a simple http server module for that called [http-server](https://www.npmjs.com/package/http-server).
After installing this module globally with `npm install -g http-server` you can host your data file by simply running `http-server --cors`
in the root folder of the project.
This will host all files there on port 8080, meaning you should find your file at http://localhost:8080/data.jsonld.
The `--cors` flag will be necessary for one of the later steps in the tutorial.

> Note: As before, the project also contains a local version of `http-server`
> which you can run with `npm run http-server -- --cors`.

While this is running, 
open a new terminal window to execute the following query over our new source of data:

```bash
comunica-sparql http://localhost:8080/data.jsonld -q "SELECT * WHERE { ?s <http://dbpedia.org/property/occupation> <http://dbpedia.org/resource/Computer_scientist> }"
```

This will show you the 2 computer scientists stored in the given document:
```json
[
{"?s":"http://example.com/joachimvh"},
{"?s":"http://www.rubensworks.net/#me"}
]
```
Notice how Comunica could immediately handle this new source,
without us telling it that it is now a JSON-LD file instead of a TPF endpoint.

#### 2.3 Querying over multiple sources

The real power of Linked Data becomes apparent when you can combine data from _multiple sources_,
which is possible with Comunica.

To illustrate this, we are going to add some more triples to our document that describe links to other sources.
Concretely, we are going to add the fact that the two people in our document
are a member of IMEC (http://dbpedia.org/resource/IMEC)
using the foaf (http://xmlns.com/foaf/0.1/) ontology.

Since we're going to use foaf we add it in our JSON-LD context with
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
If your http server is still running you can see the difference by accessing http://localhost:8080/data.jsonld again.

If you are less experienced with JSON-LD,
note that multiple values for the same predicate get added in an array,
since it is impossible to have duplicate keys in the same JSON object.

With this new information,
we can find out how many Computer scientists are working in every country using the following query:
```sparql
SELECT ?country (COUNT(?country) as ?members) WHERE { 
  ?s <http://dbpedia.org/property/occupation> <http://dbpedia.org/resource/Computer_scientist>.
  ?org <http://xmlns.com/foaf/0.1/member> ?s;
       <http://dbpedia.org/ontology/locationCountry> ?country.
}
GROUP BY ?country
```

Since this is a larger query, let's create a separate file for it.
Create a file called `query.sparql` and copy the above query in there.
You can then use that file to execute the query over our local file and the DBpedia TPF entrypoint as follows:

```
comunica-sparql http://localhost:8080/data.jsonld https://fragments.dbpedia.org/2016-04/en -f query.sparql
```

Since there are no foaf links in DBpedia, only the two people from our local file are found.
Using DBpedia, we were able to link the organization of these two people to Belgium.

### 3. Querying from JavaScript applications
(_Optional: skip this step and see the results by executing `git checkout tutorial/code`_)

You can also use Comunica's querying capabilities inside JavaScript applications.
To illustrate this, we are going return the results of a query through a Web API.
The basics for this API are already available in `index.js`,
we only have to add the parts that are relevant to querying.

#### 3.1 Using Comunica

`index.js` contains a `handleData` function stub that we will implement in this tutorial.
It takes no input arguments and returns an array of results in a
[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise).

The required Comunica imports are available at the top of the file:

```javascript
const newEngine = require('@comunica/actor-init-sparql').newEngine;
const engine = newEngine();
```

The code above creates a (default) Comunica engine that can be used for SPARQL querying.
Just as with the CLI examples above,
the engine requires one or more sources and a query.
These can be defined as follows (inside the `handleData` function):

```javascript
    const query = `
    PREFIX dbpedia: <http://dbpedia.org/resource/>
    PREFIX dbbprop: <http://dbpedia.org/property/>
    
    SELECT * WHERE {
        ?s dbpprop:occupation dbpedia:Computer_scientist
    }`;
    const sources = [
        { type: "file", value: "http://localhost:8080/data.jsonld" },
        { type: "hypermedia", value: "https://fragments.dbpedia.org/2016-04/en" },
    ];
```

In this case, we tell the engine what kind of sources we have 
(`auto` would let Comunica automatically detect the source type, at some performance cost).
Our local file is of the type `file`,
while the TPF endpoint is of `hypermedia`,
which is a catch-all type for sources that are self-descriptive using hypermedia.

To execute queries using the newly constructed engine,
we can use the `engine.query(query, context)` function,
with query being a query string and context a javascript object containing extra information.
In our case, we only want to add the sources,
so our context object looks like `{ sources }`.
This function then returns a Promise with the query results,
which will be the promise we return from our function.
```javascript
    const result = await engine.query(query, { sources });
```

#### 3.2 Data streams

Before we can start handling the results, we first have to explain the concept of _streams_.
Internally, Comunica works asynchronously using lazy streams that only process results that are requested.
This also means that you immediately get results once they're processed
to avoid waiting for everything to be finished before you can continue.
As such, the result of our query is a _stream_ of bindings.
A full documentation of Node.js streams can be found [here](https://nodejs.org/api/stream.html).

For our (and most) cases, it's important to know that these streams fire "events"
that you can listen to with the `on` function.
The relevant events are the `data` event, which triggers every time there is a new result,
and the `end` event when the stream is finished.

If you know that `bindingsStream` is the name of the stream in our result object,
we can add code like this to handle each result that comes in:

```javascript
    result.bindingsStream.on('data', data => {
        /* USE BINDINGS */
    });
```


#### 3.3 RDF.js

Every data result in the stream is an [Immutable](https://github.com/immutable-js/immutable-js)
[Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map),
which contains a collection of [RDF.js](https://rdf.js.org/data-model-spec/) terms.
RDF.js is a standard for representing RDF triples and terms in JavaScript.

Without going too much in-depth into the spec,
all terms have a `value` field containing the URI, blank node label or raw literal value,
where the term type is available in the `termType` field.
For example, if we want to store all results in an array before we return them to our API code,
we could do this as follows:
```javascript
    const results = [];
    result.bindingsStream.on('data', data => {
        results.push(data.get('?s').value);
    });
```

Since we are working with Promises,
we will need to create one that only resolves when our stream is done sending data.
We can do this as follows:
```javascript
    return new Promise(resolve => {
        result.bindingsStream.on('end', () => {
            resolve(results);
        })
    });
```

To summarize, the following code is needed in our `handleData` function:
```javascript
async function handleData () {
    const query = `
    PREFIX dbpedia: <http://dbpedia.org/resource/>
    PREFIX dbbprop: <http://dbpedia.org/property/>
    
    SELECT * WHERE {
        ?s dbpprop:occupation dbpedia:Computer_scientist
    }
    `;
    const sources = [
        { type: "file", value: "http://localhost:8080/data.jsonld" },
        { type: "hypermedia", value: "https://fragments.dbpedia.org/2016-04/en" },
    ];
    const result = await engine.query(query, { sources });
    const results = [];
    result.bindingsStream.on('data', data => {
        results.push(data.get('?s').value);
    });
    return new Promise(resolve => {
        result.bindingsStream.on('end', () => {
            resolve(results);
        })
    });
}
```

If you start your server you can see the results at http://localhost:4000.
(The port can be changed in the code should this be required for your system but also change this in the next steps then).
Make sure your http-server hosting your data file is also still running!

### 4. Setting up a SPARQL endpoint

In some cases, it may be required to expose your data through a SPARQL endpoint.
In such cases Comunica can be used to set up a SPARQL endpoint in front
of whatever data source(s) you want.
In this step, we are going to expose a SPARQL endpoint over our own data file.

For this we use a different command that we got by installing `@comunica/actor-init-sparql` in step 1,
specifically `comunica-sparql-http`.
As before, you can also use `npm run comunica-sparql-http` if you don't have a working global install.

The command takes a _context object_ as input,
the same kind as was used in the query function above.
As such, we have to pass a JSON string to this command.

Let's set up our SPARQL endpoint using the following command:
```bash
comunica-sparql-http "{ \"sources\": [{ \"type\": \"file\", \"value\" : \"http://localhost:8080/data.jsonld\" }]}"
```

You now have a hosted SPARQL endpoint at http://localhost:3000/sparql .
SPARQL endpoints can be queried by doing a GET request,
with the SPARQL query provided in the `query` parameter.
This means that you can see your endpoint providing results by going to 
[http://localhost:3000/sparql?query=SELECT * WHERE {?s ?p ?o}](http://localhost:3000/sparql?query=SELECT%20*%20WHERE%20%7B%3Fs%20%3Fp%20%3Fo%7D).

Note that you can add any number of sources by adding new sources to the JSON array.
This makes this an easy way to easily offer federated querying over any number of sources through a SPARQL endpoint, either public or locally.

### 5. Setting up a Web client

As a final step we are going to set up our own Web-based SPARQL client,
powered by Comunica, just like on http://query.linkeddatafragments.org/.
This can be useful if you want to provide visitors of your website easy access
to your data by providing several pre-defined queries and data sources,
or if you want to expose a query engine with specific functionality.

For this, we will use the Comunica JQuery widget https://github.com/comunica/jQuery-Widget.js/.
Outside of your current project, set up this project somewhere by running the following:

```bash
git clone https://github.com/comunica/jQuery-Widget.js.git
cd jQuery-Widget.js
npm install
```

There are 2 important files in the folder that are necessary
to set up the web client just as you want it: `settings.json` and `queries.json`.

#### 5.1 `settings.json`

`settings.json` contains all the preset datasources for the widget,
together with the prefixes it can recognize.
We'll just make a small change here,
so our datasource is one of the presets.
We'll add it as the first one in the list:
```json
    {
      "name": "Our own JSON-LD file",
      "url": "http://localhost:8080/data.jsonld"
    },
```
Of course our HTTP server still needs to be running so we can access that file.

#### 5.1 `queries.json`

`queries.json` contains the list of suggested queries provided in the Web interface,
and has to be generated from all the queries found in the `queries` folder.

For now, let's add our own query to the queries folder by adding a
file called `computer-scientists.sparql` with the following contents:
```sparql
# 0. Countries with computer scientists
# Datasource: http://localhost:8080/data.jsonld https://fragments.dbpedia.org/2016-04/en

SELECT ?country (COUNT(?country) as ?members) WHERE {
  ?s <http://dbpedia.org/property/occupation> <http://dbpedia.org/resource/Computer_scientist>.
  ?org <http://xmlns.com/foaf/0.1/member> ?s;
       <http://dbpedia.org/ontology/locationCountry> ?country.
}
GROUP BY ?country
```

The first 2 lines are metadata about the query.
The first line contains where the query should be positioned in the list and its name.
We use 0 so it will be in front of the others.
The second one contains all the datasources which are necessary for this query.
These will be pre-selected when the query is chosen.
After adding this file you still need to run the script
that generates the `queries.json` file that will be used by the application.
Run `node queries-to-json` in the root folder of the project to do so.

#### 5.3 Start the Web client

Now that both the datasources and queries have been configured,
it's time to start up the app.
The command `npm dev` will do all the necessary and start up the web server,
which you should be able to see at http://localhost:8080 
(this will take a while before it loads due to Webpack building everything for the browser).
Make sure your http-server is still running with the data file.
(If you are having port problems, you can change the port the web client is running on
by adding `--port 4000` to the start command in its `package.json` file) 

If your server hosting the data file is still running,
you should now be able to execute the query in the Web client and see the results.

If you ever want to deploy this on your server,
there is also the command `npm run build`
which will generate a production version of the site in the `build` folder.
