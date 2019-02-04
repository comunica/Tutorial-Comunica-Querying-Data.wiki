This is a tutorial on creating a Web Service
making use of [Comunica](https://github.com/comunica/comunica)
in the backend to query the required data.

This tutorial focuses on the case where you want to set up a web service
that makes use of Comunica to stream the data that needs to be visualized.

## Requirements

You will need the following to follow this tutorial:

* [git](https://git-scm.com/)
* [Node.js](https://nodejs.org/en/) (version 8.0 or higher)
* Any kind of editor that be used to edit JavaScript files.

## Steps

This tutorial is based on a git repository
in which all steps are separate git _tags_.
This means that every step of the tutorial can be checked out,
so that you can start this tutorial from any step,
and any step can be skipped.

1. [Set up web service](#1-set-up-web-service)
1. [Query 5 people](#2-query-5-people)
1. [Stream the results](#3-stream-the-results)


### 1. Set up web service
(_Optional: skip this step by executing `git checkout tutorial-step/1`_)

To start the project, set up your project using `npm init`.
Now would also be a good time to create a git project and link it in your npm project.
You are free to choose the settings for your npm project.
We also added a README and LICENSE text to our repository.

#### 1.1 Express
Express is one of the most popular frameworks for setting up a web service in Node.js,
which is why we are also going to use it for this tutorial.
You can install it and add it to your npm config by running `npm install express`.
A tutorial on how to get started with Express can be found [here](https://expressjs.com/en/starter/hello-world.html).
Following that will give you a working web service that you can run using `node index.js`
(which is what we named our file),
after which you can see the response on http://localhost:3000 .

### 2. Query 5 people
(_Optional: skip this step by executing `git checkout tutorial-step/2`_)

For this step we will query 5 people born in Belgium and return their names.
Specifically, we want to query DBpedia with the following SPARQL query and return the values for `?name`:
```sparql
PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT ?name
{ 
    ?person dbpedia-owl:birthPlace <http://dbpedia.org/resource/Belgium>;
            foaf:name ?name.
}
LIMIT 5
```

#### 2.1 Comunica
To use Comunica to solve SPARQL queries in your application, there is the `@comunica/actor-init-sparql` npm package,
which is what we're going to use here.

Specifically, once installed, we're going to use the `newEngine` function: 
```javascript
const newEngine = require('@comunica/actor-init-sparql').newEngine;
const engine = newEngine();
```

This provides us with a Comunica engine we can use to solve SPARQL queries.
For DBpedia we are going to use its [TPF](http://linkeddatafragments.org/) endpoint: http://fragments.dbpedia.org/2016-04/en . Comunica requires an array of sources as an input besides the query:
```javascript
const sources = [
    { type: 'hypermedia', value: 'http://fragments.dbpedia.org/2016-04/en' }
];
```
The type indicates that this is a source that can be navigated through the use of hypermedia controls.
The type can also be set to `auto`, in that case Comunica automatically determines the type.

The engine can then be queried using the query function, which returns a 
[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises) containing the result:
```javascript
engine.query(query, { sources: sources }).then(result => {
    // use the result here
});
```
Note that `query` is a variable containing the SPARQL query here.

#### 2.2 Handling the result stream
Comunica returns its results as a [Stream](https://github.com/RubenVerborgh/AsyncIterator#readme),
meaning we will need to drain the results from this stream and then return them here.
Streams fire a `data` event if they have a result, and an `end` event if they're finished, 
so we will make use of these to get our results.
The results themselves are [Maps](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map),
with the keys being the variables of the query, in this case `?name`,
and the values being [RDF.js](https://rdf.js.org/) objects.

We can use the following code to collect the bindings:
```javascript
const bindings = [];
result.bindingsStream.on('data', data => bindings.push(data.get('?name').value));
```

Once we have all the results our server can respond with the array:
```javascript
result.bindingsStream.on('end', () => res.send(bindings));
```

When we start our server now, we get an array of 5 names when accessing http://localhost:3000 .

### 3. Stream the results
(_Optional: skip this step by executing `git checkout tutorial-step/3`_)

In the next step we want to return all the results instead of just the first 5. Since there might be a lot of results we don't want to wait until we get all of them though. Fortunately Comunica can stream the results it found so far even if it's not yet finished with the query. We will use this to directly stream the results to the user.

#### 3.1 Stream to the user
In the previous step we already saw how to use the result stream returned by Comunica. The biggest change here will be how to also use the Express response as a stream. For this there is the `write` function in the response object, which writes data to the response but doesn't close it yet.
```javascript
result.bindingsStream.on('data', data => res.write(data.get('?name').value + '\n'));
```
When we are done we have to manually close the response though using the `end` function:
```javascript
result.bindingsStream.on('end', () => res.end());
```

Don't forget to remove the `LIMIT 5` from the query so you get all the results!