# AI Coding Agent Instructions

## Project Overview
This is a **Dockerized Flask web application** designed for deployment on AWS EC2. The project demonstrates containerization best practices with Python 3.11, Flask, and Docker Compose for local orchestration.

## Architecture & Components

### Core Application (`Python_app_docker/app.py`)
- Simple Flask application exposing a single HTTP endpoint (`GET /`)
- Runs on `0.0.0.0:8000` to be accessible from outside the container
- Minimal dependencies: only Flask (see `requirements.txt`)

### Docker Strategy
- **Dockerfile**: Multi-stage approach using `python:3.11-slim` (lightweight base image)
- Key optimization: `--no-cache-dir` flag in pip install to reduce image size
- Port mapping: Container internal 8000 → Host 8000
- Working directory: `/app` inside container

### Docker Compose (`Docker-compose.yml`)
- Service name: `python_app` (builds from `./Python_app_docker` directory)
- Container name: `Python_flask` (fixed for easy reference)
- Single service orchestration for local development/testing

## Critical Workflows

### Building & Running Locally
```bash
# Local development (without Docker)
python Python_app_docker/app.py

# Build Docker image (from project root)
docker build -t flask-app ./Python_app_docker

# Run Docker container
docker run -p 8000:8000 flask-app

# Using Docker Compose (orchestrates the above)
docker-compose up --build
```

### Deployment Considerations
- Application is AWS EC2-ready; no additional setup required beyond Docker/Docker Compose
- Default Flask development server is used; for production, consider WSGI server (gunicorn)
- Port 8000 hardcoded in both app.py and docker-compose.yml—coordinate changes across files

## Key Conventions & Patterns

1. **Port Consistency**: Port 8000 is used everywhere. Do not change without updating:
   - `app.py`: `app.run(..., port=8000)`
   - `Dockerfile`: `EXPOSE 8000`
   - `docker-compose.yml`: `ports: - "8000:8000"`

2. **Dockerfile Best Practices** (already implemented):
   - Use `python:3.11-slim` for reduced footprint
   - Copy `requirements.txt` separately before full copy to leverage Docker layer caching
   - `--no-cache-dir` in pip install to minimize image size

3. **Flask Configuration**:
   - Bind to `0.0.0.0` (not `localhost`) to accept external connections
   - No custom middleware or configuration needed currently

## File Structure & Responsibilities
```
├── Docker-compose.yml          # Local orchestration
├── Python_app_docker/
│   ├── app.py                  # Flask application entry point
│   ├── Dockerfile              # Container build definition
│   ├── requirements.txt         # Python dependencies (Flask only)
│   └── README.md               # Local documentation
```

## Dependencies
- **Flask** (single production dependency in `requirements.txt`)
- Python 3.11
- Docker & Docker Compose

## Integration Points
- **Docker Hub Registry** (implied for image distribution, not configured)
- **AWS EC2** (deployment target—application runs in standard Docker runtime)
- No external APIs or databases currently integrated

## Common Tasks

- **Add dependencies**: Update `Python_app_docker/requirements.txt` and rebuild Docker image
- **Change Flask routes**: Modify `Python_app_docker/app.py` with `@app.route()` decorators
- **Modify ports**: Coordinate changes across `app.py`, `Dockerfile`, and `Docker-compose.yml`
- **Local testing**: Run `docker-compose up --build` and test on `http://localhost:8000`
