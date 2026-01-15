<h1>Todo CRUD API (Express + MongoDB)</h1>

<p>A RESTful Todo CRUD API built using Node.js, Express, and MongoDB (Mongoose).</p>
<p>This project supports full CRUD operations, pagination, filtering by status, and bulk inserts using modern ES6 syntax and async/await.</p>

<h4>Features:</h4>
<ul>
    <li>Create, Read, Update, Delete todos</li>
    <li>Bulk insert todos</li>
    <li>Pagination support</li>
    <li>Filter todos by status (active, inactive)</li>
    <li>Mongoose schema validation</li>
    <li>Clean RESTful API design</li>
    <li>ES6 modules (import / export)</li>
    <li>Compatible with Mongoose 7+</li>
</ul>

<h4>Tech Stack:</h4>
<ul>
    <li>Express.js</li>
    <li>Mongoose</li>
    <li>ES6 Modules</li>
</ul>

<h4>Project Structure:</h4>
src/
├── model/
│   └── Todo.js
├── schema/
│   └── todoSchema.js
├── routeHandler/
│   └── todoHandler.js
├── app.js
└── package.json

<h4>Installation:</h4>

Clone the repository:

git clone https://github.com/your-username/todo-crud-api.git
cd todo-crud-api

<h4>Install dependencies:</h4>

npm install

Start MongoDB
Make sure MongoDB is running locally:

mongodb://127.0.0.1:27017/todos


<h4>Run the server:</h4>
npm start

<h4>Server will run at:</h4>
http://localhost:3000

<h4>API Endpoints></h4>
Create Todo
POST /todo

Body:

{
  "title": "Learn MongoDB",
  "description": "Practice MongoDB with Express"
}

Create Multiple Todos
POST /todo/all

Body:

[
  {
    "title": "Task One",
    "description": "First task"
  },
  {
    "title": "Task Two",
    "description": "Second task"
  }
]

Get All Todos
GET /todo

Pagination
GET /todo?page=1&limit=5

Get Todo by ID
GET /todo/:id

Get Todos by Status
GET /todo/status/active
GET /todo/status/inactive

Update Todo
PUT /todo/:id

Body:

{
  "title": "Updated Title",
  "description": "Updated Description"
}

Delete Todo
DELETE /todo/:id

Sample Response:
{
  "message": "Todo has been updated successfully!",
  "todo": {
    "_id": "64f1...",
    "title": "Updated Title",
    "description": "Updated Description",
    "status": "active",
    "date": "2024-01-01T10:00:00.000Z"
  }
}

Mongoose Schema:
{
  title: String (required),
  description: String,
  status: active | inactive,
  date: Date
}