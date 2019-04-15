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

[@comunica/actor-init-sparql](https://github.com/comunica/comunica/tree/master/packages/actor-init-sparql)
is a package that combines the necessary Comunica modules to execute SPARQL queries.

To add the related commands to your system path you can install that package globally using
`npm install -g @comunica/actor-init-sparql`.

This will give you access to several commands, the important one here being `comunica-sparql`.
While there are several extra options you can use, 
the basic use is one or more sources followed by the query.
```bash
comunica-sparql http://fragments.dbpedia.org/2016-04/en "SELECT * WHERE { ?s <http://dbpedia.org/property/occupation> <http://dbpedia.org/resource/Computer_scientist> }"
```

> Note: If you don't want to install things globally during this tutorial, you can replace `comunica-sparql` with `npm run comunica-sparql` which will run the version you installed globally with `npm install` above.