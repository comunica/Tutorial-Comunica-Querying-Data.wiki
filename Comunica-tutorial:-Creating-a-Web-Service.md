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
2. [Query 5 people](#2-query-5-people)
3. [Stream the results](#3-stream-the-results)
4. [Add a parameter](#4-add-a-parameter)
5. [Federated querying](#5-federated-querying)
6. [Streaming HTML](#6-streaming-html)
7. [Add more fields](#7-add-more-fields)


### 1. Set up web service
(_Optional: skip this step by executing `git checkout tutorial-step/1`_)

In this first step, we are going to set up the basics for our Web service.

#### 1.1. Initialize the project

To start the project, set up your project with npm as follows:

```
$ npm init
```

You are free to choose the settings for your npm project.

Optionally, you can initialize a new git project, and add README and LICENSE files.

#### 1.2. Installing Express

Express is one of the easiest and most popular frameworks for setting up a Web service in Node.js,
which is why we are also going to use it for this tutorial.

Let's install it and add it to our project:

```
$ npm install express
```

#### 1.3. Setting up a Web service with Express

Next, we can start writing the code for our Web service.

Let's create a file called `index.js` with the following contents:

```javascript
const express = require('express');
const app = express();
const port = 3000;

app.get('/', (req, res) => {
  res.send('Hello World!');
});

app.listen(port, () => console.log(`Example app listening on port ${port}!`));
```

We can now start our service by running:

```
$ node index.js
```

This will start our service on http://localhost:3000/, which you can visit in your browser.
Pressing `Ctrl+C` will stop the service.

_After making changes to your `index.js` file throughout this tutorial, make sure you properly restart the service by stopping it (`Ctrl+C`) and starting it again (`node index.js`)._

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

#### 2.1. Install and initialize Comunica

We provide a default Comunica engine that contains most of the existing SPARQL features in the npm package `@comunica/actor-init-sparql`.

Add it to your package by running:

```
$ npm install @comunica/actor-init-sparql
```

Once this package is installed, let's instantiate a new engine in our Web service by adding the following code into our `index.js` file, before the express service is started: 
```javascript
const newEngine = require('@comunica/actor-init-sparql').newEngine;
const engine = newEngine();
```

This gives us a Comunica engine (`engine`) that we can use to execute SPARQL queries.

#### 2.2. Query using Comunica

Now that we have a query engine, we can start executing queries.
Let's execute a query each time a request is being handled, by modifying our `app.get` callback.

In this tutorial, we will use [DBpedia](https://wiki.dbpedia.org/) as a query source. More specifically, we are going to use its [TPF](http://linkeddatafragments.org/) endpoint: https://fragments.dbpedia.org/2016-04/en. 

Comunica requires an array of sources as an input besides the query, so add the following constant sources array somewhere at the start your `index.js` file:
```javascript
const sources = [
    { type: 'hypermedia', value: 'https://fragments.dbpedia.org/2016-04/en' }
];
```
The type indicates that this is a source that can be navigated through the use of _hypermedia controls_, which is what powers TPF endpoints.
The type can also be set to `auto`, in that case Comunica automatically tries to determine the type, at the cost of an additional HTTP request.

In order to start a query, add the following code into our `app.get` callback:
```javascript
const query = `
PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT ?name
{ 
    ?person dbpedia-owl:birthPlace <http://dbpedia.org/resource/Belgium>;
            foaf:name ?name.
}
LIMIT 5
`;
engine.query(query, { sources: sources }).then(result => {
    // use the result here
});
```
_The return value of `engine.query` is a [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises). Instead of using `.then` to get its result, you can also [`await`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function) its value._

#### 2.3. Collecting the streaming results

Comunica returns results in a _streaming_ way.
This allows results to be processed as soon as they become available, even if the query execution takes a very long time.

Result streams fire a `data` event if they have a result, and an `end` event if they're finished, 
so we will make use of these to get our results.
Each result is a [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map),
which binds variable names (e.g. `?name`) to values.
Each value is an [RDF.js](https://rdf.js.org/) term.

Let's collect the query results by adding the following code in our `.then` callback:
```javascript
const bindings = [];
result.bindingsStream.on('data', data => bindings.push(data.get('?name').value));
```

Once we have all the results our server can respond with the array:
```javascript
result.bindingsStream.on('end', () => res.send(bindings));
```

When we start our server now, we get an array of 5 names when accessing http://localhost:3000/.

### 3. Stream the results
(_Optional: skip this step by executing `git checkout tutorial-step/3`_)

In this next step, we will return _all results_ instead of just the first 5. As there might be _a lot_ of results, we don't want to wait until the query is completely finished before showing them. Fortunately Comunica _streams_ the results it found so far, even if it's not yet finished with the query. We will use this to directly stream the results to the user.

#### 3.1. Stream to the user

In the previous step we already saw how to use the result stream returned by Comunica. The biggest change here is that we will use the Express response as a stream. For this, we can use the `write` function on the response object, which writes data to the response but doesn't close it yet.

Let's replace our old `data` handler by the following:

```javascript
result.bindingsStream.on('data', data => res.write(data.get('?name').value + '\n'));
```

Next, remove our old `end` handler, and replace it with the following:
```javascript
result.bindingsStream.on('end', () => res.end());
```

This will manually close the response stream once all query results have been pushed.

_Don't forget to remove the `LIMIT 5` from the query so you get all the results!_

If you now visit you service on http://localhost:3000/, you should see a page that loads immediately, and continuously grows with new results.

### 4. Add a parameter
(_Optional: skip this step by executing `git checkout tutorial-step/4`_)

This step will show how your query results can be adapted based on API parameters.
For this we are going to allow users to add a query parameter to the request URL,
so that the API can be called like this: http://localhost:3000/?city=Ghent .

These query parameters can be accessed in Express by accessing the `query` property of the response object.
For this, let's add the following code at the _start_ of our `app.get` callback:

```javascript
const city = req.query.city;
```

#### 4.1. Dynamic SPARQL queries

When you want to insert user data into queries, it is important to sanitize that data.
Otherwise, data can be [injected](https://xkcd.com/327/) causing your query to suddenly destroy your own database.
You can either go through the effort of doing this yourself, or use libraries that allow you to inject data safely.

In our case we're still quite safe since we embed the input in a string,
so we are just going to make sure that that string can't be escaped by forbidding the use of `"` and `\` in our input:
```javascript
function cleanInput(str) {
    return str.replace(/["\\]/g, '');
}
```
We then have to update the line from before to clean the input:

```javascript
const city = cleanInput(req.query.city);
```

Let's add our `city` parameter into our query using
a special string that will be replaced with the given city name every time the API is called.
Replace your `query` variable with the following:

```sparql
const queryTemplate = `
PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?name
{ 
    ?person dbpedia-owl:birthPlace <http://dbpedia.org/resource/Belgium>;
            foaf:name ?name.
    
    %CITY%
}
`;
```

For every `app.get` call we will replace `%CITY%` with the correct triple pattern,
and if there is no query parameter we will just ignore it.
```javascript
let query = queryTemplate.replace('%CITY%', city ? `?person dbpedia-owl:birthPlace [ rdfs:label "${city}"@en ].` : '');
```

Now try calling your API with some (Belgian) city names as parameter: http://localhost:3000/?city=Ghent

### 5. Federated querying
(_Optional: skip this step by executing `git checkout tutorial-step/5`_)

So far we have been querying _a single source_ (https://fragments.dbpedia.org/2016-04/en) for our results.
However, one of the advantages of linked data is being able to easily combine results from _different sources_,
so we want to make use of that in our Web service.

Comunica supports querying over multiple sources out of the box,
and has a querying algorithm that guarantees full correctness and completeness.
Adding additional sources to Comunica is simple, since our `sources` variable is an array,
so we just have to add additional elements to that array.

In this case we are also going to add data from the [Harvard Library](http://data.linkeddatafragments.org/harvard)
and [VIAF](http://data.linkeddatafragments.org/viaf), which can be used to match library data to DBpedia entries.
Replace your `sources` constant with the following:

```javascript
const sources = [
    { type: 'hypermedia', value: 'https://fragments.dbpedia.org/2016-04/en' },
    { type: 'hypermedia', value: 'http://data.linkeddatafragments.org/viaf' },
    { type: 'hypermedia', value: 'http://data.linkeddatafragments.org/harvard' }
];
```

We are going to change our query slightly by looking for books that are written by Belgian authors.
This query will combine the data from these three sources.

Concretely, the Harvard dataset contains triples of book contributors:
```sparql
?book dc:contributor [ foaf:name ?name ];
      dc:title ?title.
```
and the VIAF dataset can be used to link them to the Belgian people we already had previously:
```sparql
?viafID schema:sameAs ?person;
        schema:name ?name.
```

Combining this gives us the following query template:
```sparql
PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>
PREFIX dc: <http://purl.org/dc/terms/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX schema: <http://schema.org/>
SELECT ?name ?title
{ 
    ?person dbpedia-owl:birthPlace <http://dbpedia.org/resource/Belgium>.
    %CITY%
    
    ?viafID schema:sameAs ?person;
            schema:name ?name.
    ?book dc:contributor [ foaf:name ?name ];
          dc:title ?title.
}
```

Now we still need to return the new results to the user,
which are now stored in the new binding variable `?title`.
You can return these in any style you prefer, we did it as follows:

```javascript
result.bindingsStream.on('data', data => res.write(`${data.get('?name').value}: ${data.get('?title').value}\n`) );
```

Restart your service, and try it our by visiting http://localhost:3000/?city=Ghent.

### 6. Streaming HTML
(_Optional: skip this step by executing `git checkout tutorial-step/6`_)

Up until now, we were just dumping raw data on the user as a response.
Besides just streaming SPARQL results,
we can also stream _HTML_ output.
This allows us to still stream the results,
but also provide a nicer view to the end user.

These days, most browsers support chunked HTML transfer,
we can make use of this by sending partial HTML results back to the browser based on our SPARQL result stream.

#### 6.1 HTML

The header of the HTML is not going to change, so that can already be sent initially,
This includes a title based on the chosen city, and a link to your css (that we're going to write later).
Remove all calls to `res` in your `app.get` callback, and replace them with the following:

```javascript
res.set('content-type', 'text/html; charset=utf-8');

res.write(`
    <!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
    <html>
    <head>
        <title>Belgian writers${city ? ' from ' + city : ''}</title>
        <link rel="stylesheet" href="style.css">
    </head>
    <body>
    <ul>
`);
```

After that we can send list items for every SPARQL query result:

```javascript
result.bindingsStream.on('data', data => {
    res.write('<li>');
    res.write(`<h3>${data.get('?title').value}</h3>`);
    res.write(`<emph>Author: ${data.get('?name').value}</emph>`);
    res.write('</li>');
} );
```

And finally we can return the end of our HTML document when finished
```javascript
result.bindingsStream.on('end', () => res.end('</ul></body></html>'));
```

#### 6.2 CSS

As mentioned above, let's create a CSS document called `public/style.css` to enhance the appearance of our results.

```css
* {margin: 0; padding: 0;}

div {
    margin: 20px;
}

ul {
    list-style-type: none;
}

h3 {
    font: bold 20px/1.5 Helvetica, Verdana, sans-serif;
}

li p {
    font: 200 12px/1.5 Georgia, Times New Roman, serif;
}

li {
    padding: 10px;
    overflow: auto;
}

li:hover {
    background: #eee;
    cursor: pointer;
}
```

Now, we have to tell Express that it has to expose this CSS file.
Let's do this by adding the following line before our `app.get` call.

```javascript
app.use(express.static('public'));
```

This will cause all files in that folder to be available on our server after restarting,
their path being relative to the root path of the server.

### 7. Add more fields
(_Optional: skip this step by executing `git checkout tutorial-step/7`._)

For the final step, we are going to add a few more fields in our output result,
showcasing some of the possibilities when linking multiple datasets together.

First, include the following into the query template to fetch the publisher of the book:
```sparql
?book dc:publisher ?publisher.
```

Since DBpedia contains images of authors,
let's query that as well:
```sparql
?person dbpedia-owl:thumbnail ?thumbnail.
```

This gives us the following final SPARQL query:
```sparql
PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>
PREFIX dc: <http://purl.org/dc/terms/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX schema: <http://schema.org/>
SELECT ?name ?title ?publisher ?thumbnail
{ 
    ?person dbpedia-owl:birthPlace <http://dbpedia.org/resource/Belgium>.
    %CITY%
    
    ?viafID schema:sameAs ?person;
            schema:name ?name.
    ?book dc:contributor [ foaf:name ?name ];
          dc:title ?title;
          dc:publisher ?publisher.
  
    ?person dbpedia-owl:thumbnail ?thumbnail.
}
```

Now, we are going to include these in our HTML results as follows:

```javascript
result.bindingsStream.on('data', data => {
    res.write('<li>');
    res.write(`<img src="${data.get('?thumbnail').value}" />`);
    res.write(`<h3>${data.get('?title').value}</h3>`);
    res.write(`<emph>Author: ${data.get('?name').value}</emph>`);
    res.write(`<p>Publisher: ${data.get('?publisher').value}</p>`);
    res.write('</li>');
} );
```

Additionally, we also update our CSS file to style the images:
```css
li img {
    float: left;
    margin: 0 15px 0 0;

    max-width: 100px;
    max-height: 100px;
    height: auto;
    width:auto;
}
```

Restart your Web service one last time, and view it by visiting http://localhost:3000/?city=Ghent.