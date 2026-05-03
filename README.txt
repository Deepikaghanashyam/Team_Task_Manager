Team Task Manager - Full Stack Assessment Project

Project Overview
Team Task Manager is a full-stack web application where users can create projects, assign tasks to team members, and track task progress. The application includes authentication, role-based access control, project management, task assignment, status tracking, and a dashboard summary.

Features

1. User signup and login using JWT authentication
2. Role-based access control with Admin and Member roles
3. Admin can create projects and assign members
4. Admin can create tasks and assign them to members
5. Members can view assigned tasks and update task status
6. Dashboard showing total tasks, pending tasks, in-progress tasks, completed tasks, and overdue tasks
7. REST API with MongoDB database relationships
8. Validations for required fields and task status
9. Fully deployed online with frontend on Vercel and backend on Render

Technology Stack
Frontend: React, Vite, CSS
Backend: Node.js, Express.js
Database: MongoDB Atlas
Authentication: JWT, bcryptjs
Deployment: Vercel frontend + Render backend

Live Application URL
https://team-task-manager-assessment.vercel.app

Backend API URL
https://team-task-manager-assessment.onrender.com

GitHub Repository
https://github.com/ChaitanyaB789/team-task-manager-assessment

Folder Structure

team-task-manager-assessment/
client/        React frontend
server/        Express backend
README.txt     Project documentation
package.json   Root project scripts
.env.example   Environment variable sample

API Endpoints

Authentication
POST /api/auth/signup - Register a new user
POST /api/auth/login - Login user
GET /api/auth/me - Get logged-in user profile
GET /api/auth/users - Get all users

Projects
POST /api/projects - Create project (Admin only)
GET /api/projects - Get projects based on role
PUT /api/projects/:id/members - Update project members (Admin only)

Tasks
POST /api/tasks - Create task (Admin only)
GET /api/tasks - Get tasks based on role
PUT /api/tasks/:id/status - Update task status
GET /api/tasks/dashboard/summary - Dashboard task summary

Local Setup Instructions

1. Clone the repository:
   git clone https://github.com/ChaitanyaB789/team-task-manager-assessment.git

2. Install dependencies:
   npm install
   npm install --prefix client

3. Create a .env file in the root folder:

MONGO_URI=your_mongodb_atlas_connection_string
JWT_SECRET=your_secret_key
PORT=5000

4. Run the project in development mode:
   npm run dev

5. Build frontend for production:
   npm run build

6. Start production server:
   npm start

Deployment Steps

1. Push the project to GitHub.

2. Deploy the backend on Render.

3. Add environment variables in Render:
   MONGO_URI=mongodb://chaitugowda789_db_user:uWGwsgQpJeXDTDPu@ac-fd7kiu6-shard-00-00.luqo9qc.mongodb.net:27017,ac-fd7kiu6-shard-00-01.luqo9qc.mongodb.net:27017,ac-fd7kiu6-shard-00-02.luqo9qc.mongodb.net:27017/teamtaskmanager?ssl=true&authSource=admin&retryWrites=true&w=majority
   JWT_SECRET=mysecretkey
   PORT=5000

4. Deploy the frontend on Vercel.

5. Add frontend environment variable in Vercel:
   VITE_API_URL=https://team-task-manager-assessment.onrender.com

6. Redeploy the frontend after adding environment variables.

7. Open the live application URL and test all features.

Demo Credentials

Create one Admin account and one Member account using the Signup page.

Example:
Admin: [admin@example.com](mailto:admin@example.com) / admin123
Member: [member@example.com](mailto:member@example.com) / member123

Demo Flow

1. Signup as Admin.
2. Signup as Member.
3. Login as Admin.
4. Create a project and add the member.
5. Create a task and assign it to the member.
6. Check dashboard counts.
7. Login as Member.
8. View assigned task and update status from Pending to In Progress or Completed.
9. Login as Admin again and verify the updated task status.

Submitted By

Name: Chaitanya B
Course: B.Tech CSE - Cyber Security
