<h1>Todo CRUD API (Express + MongoDB)</h1>

<p>A RESTful Todo CRUD API built using Node.js, Express, and MongoDB (Mongoose).</p>
<p>This project supports full CRUD operations, pagination, filtering by status, and bulk inserts using modern ES6 syntax and async/await.</p>

<h3>Features:</h3>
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

<h3>Tech Stack:</h3>
<ul>
    <li>Express.js</li>
    <li>Mongoose</li>
    <li>ES6 Modules</li>
</ul>

<h3>Project Structure:</h3>
src/
├── model/
│   └── Todo.js
├── schema/
│   └── todoSchema.js
├── routeHandler/
│   └── todoHandler.js
├── app.js
└── package.json

<h3>Installation:</h3>

Clone the repository:

git clone https://github.com/your-username/todo-crud-api.git
cd todo-crud-api

<h3>Install dependencies:</h3>

npm install

Start MongoDB: Make sure MongoDB is running locally.

mongodb://127.0.0.1:27017/todos

<h3>Run the server:</h3>
npm start

<h3>Server will run at:</h3>
http://localhost:3000

<h3>API Endpoints:</h3>
<em>Create Todo</em>
POST /todo

Body:

{
  "title": "Learn MongoDB",
  "description": "Practice MongoDB with Express"
}

<em>Create Multiple Todos</em>
POST /todo/all

<em>Body:</em>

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
</br>

<em>Get All Todos</em>
GET /todo

</br>

<em>Pagination</em>
GET /todo?page=1&limit=5

</br>

<em>Get Todo by ID</em>
<ul>
  <li>GET /todo/:id</li>
  <li>Get Todos by Status</li>
  <li>GET /todo/status/active</li>
  <li>GET /todo/status/inactive</li>
</ul>

</br>

<em>Update Todo</em>
PUT /todo/:id

<em>Body:</em>

{
  "title": "Updated Title",
  "description": "Updated Description"
}

</br>

<em>Delete Todo</em>
DELETE /todo/:id

</br>

<em>Sample Response:</em>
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

</br>

<em>Mongoose Schema:</em>
{
  title: String (required),
  description: String,
  status: active | inactive,
  date: Date
}