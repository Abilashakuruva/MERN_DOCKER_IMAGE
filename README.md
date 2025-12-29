# MERN Dockerized Application
A full-stack MERN (MongoDB, Express, React, Node.js) application fully containerized using Docker & Docker Compose.
This project demonstrates how to run frontend, backend, and MongoDB together using Docker.

# Project Structure
MERN_DOCKER_IMAGE/
│
├── frontend/          # React (Vite) frontend
│   ├── Dockerfile
│   ├── package.json
│   └── src/
│
├── backend/           # Node.js + Express backend
│   ├── Dockerfile
│   ├── package.json
│   └── routes/
│
├── docker-compose.yml # Docker Compose configuration
└── README.md

# Tech Stack

Frontend: React (Vite), JavaScript

Backend: Node.js, Express.js

Database: MongoDB

Containerization: Docker, Docker Compose

Web Server: Nginx (for frontend production build)

# Prerequisites

Make sure you have installed:

Docker

Docker Compose

# Check versions:
docker --version
docker-compose --version

# Environment Variables

Frontend (frontend/.env)
API_URL=http://localhost:5005

Backend (Docker Compose)
environment:
  MONGO_URI: mongodb://mongo:27017/mern_db

# Run the Project Using Docker
Clone the Repository
git clone: https://github.com/Abilashakuruva/MERN_DOCKER_IMAGE
cd MERN_DOCKER_IMAGE

# Build & Start Containers
docker-compose up --build

# Access the Application

Frontend : http://localhost:5173

Backend API : http://localhost:5005/api

MongoDB : mongodb://localhost:27017

# video:https://www.youtube.com/watch?v=-x4GfDQLOB0