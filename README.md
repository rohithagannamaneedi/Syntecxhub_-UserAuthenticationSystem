# User Authentication System

## Overview

This project is a **User Authentication System** built using **Node.js, Express.js, MongoDB, and JWT**. It allows users to securely sign up, log in, and access protected routes.

## Tech Stack

* Node.js
* Express.js
* MongoDB + Mongoose
* bcryptjs
* jsonwebtoken
* dotenv

## Features

* User Signup & Login
* Password hashing using bcrypt
* JWT-based authentication
* Protected routes with middleware
* Error handling for invalid credentials and tokens

## Setup

### 1. Install dependencies

npm install


### 2. Create `.env`

PORT=5000
MONGO_URI=mongodb://localhost:27017/authsystem
JWT_SECRET=your_secret_key


### 3. Run server

npm run dev

## API Endpoints

### Signup

POST `/api/auth/signup`

json
{
  "username": "rohitha",
  "email": "rohitha@gmail.com",
  "password": "123456"
}


### Login

POST `/api/auth/login`

### Protected Route

GET `/api/protected`
Header:

Authorization: JWT_TOKEN

## Testing

Tested using **Bruno API Client**:

1. Signup → create user
2. Login → get token
3. Use token to access protected route

## Author

Backend Internship Task – Syntecx Hub
