Task Tracker API
This project is an API designed to help create, track, adn delete and task a user has.

Main Features: A token creation "roll" system that gives a unique token to each user, a CRUD system to create, update, assign and delete each task, and an activity log on MongoDB
Technologies used: Node.js, Express, MongoDB, and to test Thunder Client

Install:
In terminals 

git clone -> URL -> cd task-tracker-api -> npm install -> cp .env.example .env ->  npm start

Required! Keys in the .env file:

PORT=port_number
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key

API route overview:
Ststus: GET /api/health
Register User: POST /api/auth/register
Login: POST /api/auth/login
Get Tasks: GET /api/tasks
Create: POST /api/tasks
Update: PUT  /api/tasks/:id
Delete: DELETE /api/tasks/:id

Testing notes:



One known issue I had was with the delete request. I can see in my MongoDB that I have the task, and I copied the id that was associated with it, but I cannot delete it for an un known reason. I want to continue looking into this error and figuring out what happened and what I can improve on. 

