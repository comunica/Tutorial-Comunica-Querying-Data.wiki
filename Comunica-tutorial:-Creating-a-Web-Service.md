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

1. [Set up web service](#1-set-up web-service)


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
