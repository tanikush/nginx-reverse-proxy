# NGINX Reverse Proxy Project

This project demonstrates how to set up **NGINX as a Reverse Proxy** to serve multiple Flask applications (App1 and App2) using Docker.
This project showcases a basic microservices architecture, useful for learning how to route multiple containerized apps behind a single NGINX proxy.

## Project Structure

nginx-reverse-proxy/
│

├── app1/

 ├── app.py
   ├── Dockerfile


├── app2/

  ├── app.py
   ├── Dockerfile


├── nginx/


└── default.conf


├── docker-compose.yml

└── README.md



## How It Works

- **NGINX** acts as a reverse proxy.
- Routes:
  - `http://localhost:5001/app1` → App1
  - `http://localhost:5002/app2` → App2
- Each Flask app runs on a different port inside containers:
  - App1 → port **5001**
  - App2 → port **5002**

## How to Run

```bash
# Start all containers
docker-compose up --build -d
# Stop all containers
docker-compose down
```

## Access URLs
http://localhost:8080/app1

http://localhost:8080/app2

## Technologies Used
Docker

Docker Compose

NGINX

Flask (Python)


## Author

**Tanisha Kushwah**  
DevOps Engineer
