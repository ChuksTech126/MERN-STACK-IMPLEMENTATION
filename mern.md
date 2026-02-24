
---

# MERN To-Do Application

This project implements a **full-stack MERN To-Do application** hosted on **AWS**.
It includes:

* **MongoDB** – Database (Cloud via MongoDB Atlas)
* **ExpressJS & Node.js** – Backend API
* **ReactJS** – Frontend UI
* **RESTful API** – For communication between frontend and backend

---

## Table of Contents

- [MERN To-Do Application](#mern-to-do-application)
  - [Table of Contents](#table-of-contents)
  - [Prerequisites](#prerequisites)
  - [Step 1 – Backend Configuration](#step-1--backend-configuration)
  - [](#)
  - [Step 2 – Express \& Routes](#step-2--express--routes)
  - [Step 3 – Models \& Mongoose](#step-3--models--mongoose)
  - [](#-1)
  - [Step 4 – MongoDB Database Setup](#step-4--mongodb-database-setup)
  - [](#-2)
  - [‘Database connected successfully’ should be seen,](#database-connected-successfully-should-be-seen)
  - [](#-3)
  - [Step 5 – Testing Backend with Postman](#step-5--testing-backend-with-postman)
  - [](#-4)
  - [Step 6 – Frontend Creation (React)](#step-6--frontend-creation-react)
  - [](#-5)
  - [Step 7 – React Components](#step-7--react-components)
    - [Create Component Files:](#create-component-files)
    - [`Input.js`](#inputjs)
    - [`ListTodo.js`](#listtodojs)
    - [`Todo.js`](#todojs)
    - [`App.js`](#appjs)
    - [`App.css` \& `index.css`](#appcss--indexcss)
  - [](#-6)
  - [Step 8 – Running the App](#step-8--running-the-app)
  - [](#-7)
  - [✅ Congratulations](#-congratulations)

---

## Prerequisites

* AWS Account
* EC2 Instance (Ubuntu 24.04 LTS, t3.micro)
* Node.js 18
* MongoDB Atlas account (free cluster)
* Basic knowledge of JavaScript, Node.js, React

---

## Step 1 – Backend Configuration

1. **Update & Upgrade Ubuntu**:

 ssh into server
 ![](images/ssh.png)
```bash
sudo apt update
sudo apt upgrade -y
```
![](images/ssh.png)
1. **Install Node.js & npm**:

```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs
```
![](images/nodeSource.png)
![](images/nodeInstalled.png)
Verify:

```bash
node -v
npm -v
```
![](images/npm-v.png)

3. **Create Project Directory**:

```bash
mkdir Todo
cd Todo
npm init
```
![](images/Todo.png)
---

## Step 2 – Express & Routes

1. **Install Express & dotenv**:

```bash
npm install express dotenv
```
![](images/expressDotenv.png)

2. **Create `index.js`**:

```bash
touch index.js

vi index.js
```
![](images/vi.png)

3. **Basic Server Code**:

```js
const express = require('express');
require('dotenv').config();

const app = express();
const port = process.env.PORT || 5000;

app.use((req, res, next) => {
  res.header("Access-Control-Allow-Origin", "*");
  res.header(
    "Access-Control-Allow-Headers",
    "Origin, X-Requested-With, Content-Type, Accept"
  );
  next();
});

app.use((req, res) => {
  res.send('Welcome to Express');
});

app.listen(port, () => console.log(`Server running on port ${port}`));
```

![](images/vi-iindex.js.png)
Test

![](images/node-index.js.png)
I added port 5000
![](images/inbound.png)

Open your browser and access your server using its **Public IP** or **Public DNS name**, followed by port **5000**:

```
http://<Public-IP>:5000
```

or

```
http://<Public-DNS>:5000
```

![](images/IP5000.png)
4. **Create Routes**:

```bash
mkdir routes
cd routes
touch api.js
vim api.js
```
![](images/routes.png)
![](images/api.js.png)

`routes/api.js`:

```js
const express = require('express');
const router = express.Router();

// Placeholder routes
router.get('/todos', (req, res) => {});
router.post('/todos', (req, res) => {});
router.delete('/todos/:id', (req, res) => {});

module.exports = router;
```

---

## Step 3 – Models & Mongoose

1. **Install Mongoose**:

```bash
cd ..
npm install mongoose
```
![](images/mongoose.png)

2. **Create Models**:

```bash
mkdir models
cd models
touch todo.js
vim todo.js
```
![](images/models.png)

`models/todo.js`:

```js
const mongoose = require('mongoose');
const Schema = mongoose.Schema;

const TodoSchema = new Schema({
  action: { type: String, required: [true, 'The todo text field is required'] }
});

const Todo = mongoose.model('todo', TodoSchema);
module.exports = Todo;
```
![](images/todo.js.png)

3. **Update Routes to use Model** (`routes/api.js`):

```js
const express = require('express');
const router = express.Router();
const Todo = require('../models/todo');

router.get('/todos', (req, res) => {
  Todo.find({}, 'action')
      .then(data => res.json(data))
      .catch(err => res.status(500).json(err));
});

router.post('/todos', (req, res) => {
  if(req.body.action){
    Todo.create(req.body)
        .then(data => res.json(data))
        .catch(err => res.status(500).json(err));
  } else {
    res.json({ error: "The input field is empty" });
  }
});

router.delete('/todos/:id', (req, res) => {
  Todo.findOneAndDelete({"_id": req.params.id})
      .then(data => res.json(data))
      .catch(err => res.status(500).json(err));
});

module.exports = router;
```
![](images/api.js-update.png)
---

## Step 4 – MongoDB Database Setup

1. **MongoDB Atlas**
   
```link
https://www.mongodb.com/products/try-free/platform/atlas-signup-from-mlab
````

Follow the sign up process, select AWS as the cloud provider, and choose a region near you.

* Create free cluster and choose AWS
* Allow access from anywhere (0.0.0.0/0)
* Create database, collection.

1. **Add `.env` file**:

```bash
touch .env
```
![](IMAGES/env.png)
Content:

```
DB=mongodb+srv://<username>:<password>@cluster0.mongodb.net/tododb?retryWrites=true&w=majority
```
![](images/DB.png)

3. **Update `index.js` for MongoDB**:

```js
const express = require('express');
const bodyParser = require('body-parser');
const mongoose = require('mongoose');
const routes = require('./routes/api');
require('dotenv').config();

const app = express();
const port = process.env.PORT || 5000;

mongoose.connect(process.env.DB, {
  useNewUrlParser: true,
  useUnifiedTopology: true
})
.then(() => console.log('Database connected successfully'))
.catch(err => console.log(err));

mongoose.Promise = global.Promise;

app.use(bodyParser.json());
app.use('/api', routes);

app.listen(port, () => console.log(`Server running on port ${port}`));
```
![](images/updates.png)
---
 ‘Database connected successfully’ should be seen,
---
![](images/succesc.png)
---

## Step 5 – Testing Backend with Postman

Test the following endpoints:

* **POST /api/todos** – Add a new task
* **GET /api/todos** – Get all tasks
* **DELETE /api/todos/:id** – Delete a task

Ensure `Content-Type: application/json` in headers for POST requests.
 
![](images/post.png)
![](images/get.png)
![](images/del1.png)
![](images/del2.png)
---

## Step 6 – Frontend Creation (React)

1. **Scaffold React App**:

```bash
npx create-react-app client
```
![](images/reactApp.png)

2. **Install Dev Tools**:

```bash
npm install concurrently --save-dev
npm install nodemon --save-dev
```
![](images/install.png)

3. **Update Root `package.json`**:

```json
"scripts": {
  "start": "node index.js",
  "start-watch": "nodemon index.js",
  "dev": "concurrently \"npm run start-watch\" \"cd client && npm start\""
}
```

4. **Add Proxy** in `client/package.json`:

```json
"proxy": "http://<localhost>:5000"
```
![](images/first-react.png)
---

## Step 7 – React Components

### Create Component Files:

```bash
cd client/src
mkdir components
cd components
touch Input.js ListTodo.js Todo.js
```
![](images/cd.png)

### `Input.js`

```js
import React, { Component } from 'react';
import axios from 'axios';

class Input extends Component {
  state = { action: "" }

  addTodo = () => {
    const task = { action: this.state.action };
    if (task.action) {
      axios.post('/api/todos', task)
        .then(res => {
          if(res.data){ this.props.getTodos(); this.setState({action: ""}) }
        })
        .catch(err => console.log(err));
    } else console.log('input field required');
  }

  handleChange = (e) => { this.setState({ action: e.target.value }) }

  render() {
    let { action } = this.state;
    return (
      <div>
        <input type="text" onChange={this.handleChange} value={action} />
        <button onClick={this.addTodo}>add todo</button>
      </div>
    )
  }
}

export default Input;
```
![](images/Input.js.png)
### `ListTodo.js`

```js
import React from 'react';

const ListTodo = ({ todos, deleteTodo }) => (
  <ul>
    {todos.length ? todos.map(todo => (
      <li key={todo._id} onClick={() => deleteTodo(todo._id)}>{todo.action}</li>
    )) : <li>No todo(s) left</li>}
  </ul>
);

export default ListTodo;
```
![](images/ListTodo.js.png)
### `Todo.js`

```js
import React, { Component } from 'react';
import axios from 'axios';
import Input from './Input';
import ListTodo from './ListTodo';

class Todo extends Component {
  state = { todos: [] }

  componentDidMount(){ this.getTodos(); }

  getTodos = () => {
    axios.get('/api/todos')
      .then(res => { if(res.data) this.setState({todos: res.data}) })
      .catch(err => console.log(err));
  }

  deleteTodo = (id) => {
    axios.delete(`/api/todos/${id}`)
      .then(res => { if(res.data) this.getTodos() })
      .catch(err => console.log(err));
  }

  render() {
    return(
      <div>
        <h1>My Todo(s)</h1>
        <Input getTodos={this.getTodos}/>
        <ListTodo todos={this.state.todos} deleteTodo={this.deleteTodo}/>
      </div>
    )
  }
}

export default Todo;
```
![](images/Todos.png)
### `App.js`

```js
import React from 'react';
import Todo from './components/Todo';
import './App.css';

const App = () => (
  <div className="App">
    <Todo />
  </div>
);

export default App;
```

![](images/App.js.png)

### `App.css` & `index.css`
In Src folder 
```bash
vi App.css  # and paste the below
```

```js
.App {
text-align: center;
font-size: calc(10px + 2vmin);
width: 60%;
margin-left: auto;
margin-right: auto;
}

input {
height: 40px;
width: 50%;
border: none;
border-bottom: 2px #101113 solid;
background: none;
font-size: 1.5rem;
color: #787a80;
}

input:focus {
outline: none;
}

button {
width: 25%;
height: 45px;
border: none;
margin-left: 10px;
font-size: 25px;
background: #101113;
border-radius: 5px;
color: #787a80;
cursor: pointer;
}

button:focus {
outline: none;
}

ul {
list-style: none;
text-align: left;
padding: 15px;
background: #171a1f;
border-radius: 5px;
}

li {
padding: 15px;
font-size: 1.5rem;
margin-bottom: 15px;
background: #282c34;
border-radius: 5px;
overflow-wrap: break-word;
cursor: pointer;
}

@media only screen and (min-width: 300px) {
.App {
width: 80%;
}

input {
width: 100%
}

button {
width: 100%;
margin-top: 15px;
margin-left: 0;
}
}

@media only screen and (min-width: 640px) {
.App {
width: 60%;
}

input {
width: 50%;
}

button {
width: 30%;
margin-left: 10px;
margin-top: 0;
}
}
```js




```
Add styling.

![](images/App.css.png)

```bash
vi index.css
```

```js
body {
margin: 0;
padding: 0;
font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "Roboto", "Oxygen",
"Ubuntu", "Cantarell", "Fira Sans", "Droid Sans", "Helvetica Neue",
sans-serif;
-webkit-font-smoothing: antialiased;
-moz-osx-font-smoothing: grayscale;
box-sizing: border-box;
background-color: #282c34;
color: #787a80;
}

code {
font-family: source-code-pro, Menlo, Monaco, Consolas, "Courier New",
monospace;
}
```
![](images/index.css.png)
---

## Step 8 – Running the App

From **root Todo directory**:

```bash
npm run dev
```

* Backend: `http://localhost:5000`
* Frontend: `http://localhost:3000`

Ensure EC2 security group allows **TCP ports 5000 & 3000**.
![](images/livesite.png)
---

## ✅ Congratulations

* Full **MERN To-Do App** completed
* Backend tested via **Postman**
* Frontend React components connected
* MongoDB Atlas stores all tasks
* Ready for production deployment

