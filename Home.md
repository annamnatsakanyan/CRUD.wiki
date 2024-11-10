## **API Endpoints**
# 1. Create a User

URL: `http://localhost:3000/users`

Method: `POST`

Request Body:
`{`
  `"username": "john_doe",`
  `"email": "john@example.com"`
`}`

Response:

`{`
  `"user_id": 1,`
  `"username": "john_doe",`
  `"email": "john@example.com"`
`}`

# 2. Create a Task

URL: `http://localhost:3000/tasks`

Method: `POST`

Request Body:

`{`
  `"task_name": "Task 1",`
  `"description": "Sample task",`
  `"status": "pending"`
`}`

Response:

`{`
  `"task_id": 1,`
  `"task_name": "Task 1",`
  `"description": "Sample task",`
  `"status": "pending"`
`}`

# 3. Assign a Task to a User

URL: `http://localhost:3000/assignments`

Method: `POST`

Request Body:

`{`
  `"user_id": 1,`
  `"task_id": 1`
`}`

Response:

`{`
  `"assignment_id": 1,`
  `"user_id": 1,`
  `"task_id": 1`
`}`

# 4. Get Tasks Assigned to a User

URL: `http://localhost:3000/tasks/user/:user_id`

Method: `GET`

Response:
`[`
  `{`
    `"task_id": 1,`
    `"task_name": "Task 1",`
    `"status": "pending"`
  `}`
`]`

# 5. Update Task Status

URL: `http://localhost:3000/tasks/:task_id/status`

Method: `PUT`

Request Body:

`{`
  `"status": "in_progress"`
`}`

Response:

`{`
  `"task_id": 1,`
  `"status": "in_progress"`
`}`

# 6. Delete a Task

URL: `http://localhost:3000/tasks/:task_id`

Method: `DELETE`

Response: `204 No Content` (If task is deleted successfully)
