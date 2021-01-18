Built Authentication REST APIs using expressJS, MySQL, Sequelize and JWT. We will use following dependencies to built authentication APIs

### Required Tool
Let’s take a moment to review the tools we’re going to be using:
- [NodeJS](https://nodejs.org/en/) : We’re going to use this to run JavaScript code on the server. I’ve decided to use the latest version of Node, v6.3.0 at the time of writing, so that we’ll have access to most of the new features introduced in ES6.
- [Express](https://expressjs.com/) : As per their website, Express is a “Fast, unopinionated, minimalist web framework for Node.js”, that we’re going to be building our Todo list application on.
- [NPM](https://www.npmjs.com/) : for the package management (both server, frontend, and development packages). It’ll be easier to maintain one package management system, than using NPM and Bower together.
- [MySQL](https://www.mysql.com/) : This is a powerful open-source database that we’re going to use to store our Todos.
- [Sequelize](https://sequelize.org/) : In addition, we’re going to use Sequelize, which is a database ORM that will interface with the Mysql database for us.
- [Postman](https://www.postman.com/) : A Chrome app that we’ll use to practically test our API.

### Create Project
Let’s begin by setting up our workspace. 
You all are familiar with NPM. Before setup the project, open the terminal and check node and npm version. If version is displaying its means node and npm installed. If not then you must have to install the node and npm.
- Open CLI and go to the project directory
- Now type `npm init` to initialize the node project.

This command prompts you for a number of things, such as the name and version of your application. For now, you can simply hit RETURN to accept the defaults for most of them, with the following exception:

> entry point: (index.js)

Enter `app.js`, or whatever you want the name of the main file to be. If you want it to be index.js, hit RETURN to accept the suggested default file name.
This command will generate `package.json` file in the project folder. 

### Setup Express
Initially I will make routes for the project. Install Express and a few of it’s dependencies.
- Open CLI and go to the project directory
- Type `npm i --save express cors body-parser`

The `--save` flag will save these packages to the dependencies section of your package.json file.
- Create a file in the root folder and call it `app.js`.
- In this file, let’s create our Express application.
```
const express = require("express"),
    bodyParser = require('body-parser'),
    cors = require('cors'),
    PORT = 8080;

const app = express()
app.use(cors())
app.use('/', express.static(path.join(__dirname, 'public')))
app.use(bodyParser.json())

app.get("/status", (req, res) => {
    res.json({ "status": "ok" })
})
app.listen(PORT, async () => {
    console.log(`App is running on http://localhost:${PORT}`);
})
```

The application will be run scuccessfully on `http://localhost:8080`    
We’ll need a way to restart the server every time we change something in our code. For that, we’ll use nodemon npm package.
> `npm i nodemon`

Then, open up your `package.json` file and create a command to run the server. That command will be created under the scripts section. Edit your package.jsonin the scripts section as follows:
```
...
"scripts": {
    "dev": "nodemon app.js"
},
...
```
Now try running the application by executing following command in cli. 
>  `npm run dev`

and visiting `http://localhost:8080/status`. You should see 
```
{
  "status": "ok"
}
```
At this point in time, your project structure should look like:
```
root
├── app.js
├── package.json
└── node_modules
```
### Sequelize Setup

For this part, we are going to install MySQL.
Next, we will require Sequelize. This is an ORM that will interface with the MYSQL database for us.
We will use of the Sequelize CLI package to bootstrap the project for us. It will also help us generate database migrations.

So Let’s install Sequelize CLI package.following command will install sequelize-cli globally
> `npm install -g sequelize-cli`

- Now we will install Sequelize package, alongside its dependencies. Sequelize is an easy-to-use multi SQL dialect ORM for Node.js. We gonna use MySQL as our database. So let install Sequelize ORM and mysql2 dialect.
> `npm i sequelize mysql2`








