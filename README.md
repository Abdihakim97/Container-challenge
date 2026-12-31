CoderCo Container Challenge

Objective

Build a simple multi-container application using Python, Flask, Redis, Docker, and Docker Compose.
The Flask application displays a welcome page and uses Redis to keep track of how many times the `/count` endpoint has been visited.

Project Overview

This project demonstrates how to:

- Build a Python Flask application.
- Use Redis as a key-value store to track visits.
- Package the Flask application into a Docker image.
- Run Flask and Redis in separate containers.
- Connect multiple containers using Docker Compose networking.

Project Structure

Container-challenge/

- app.py
- requirements.txt
- Dockerfile
- redis.Dockerfile
- docker-compose.yml
- .dockerignore
- README.md

Technologies Used

- Python 3.8 – Application runtime.
- Flask – Lightweight Python web framework.
- Redis – Stores and tracks the visit counter.
- Docker – Packages applications into containers.
- Docker Compose – Builds and manages multiple containers.

How It Works

1. A user opens the Flask application in a web browser.
2. Flask handles the incoming request.
3. When the `/count` endpoint is visited, Flask sends an increment command to Redis.
4. Redis increments the `visitor_count` value.
5. Flask returns the updated visit count to the browser.

Running the Application

Build and start the containers:

docker compose up --build -d

Check running containers:

docker compose ps

View container logs:

docker compose logs -f

Troubleshooting and Problems Encountered

Problem 1: "Incorrect Docker Image Name"
Attempted to run a Docker image using an incorrect image name.
Solution: Used the correct image name.

Problem 2: "Part already allocated"
Solution:
Identified the running container, stopped it, and restarted the application using Docker Compose.

Commands used:

docker ps

docker stop <container-id>

docker compose up --build

Useful Docker Commands

Check running containers:

docker ps

Stop a running container:

docker stop <container-id>

Rebuild and restart the application:

docker compose up --build