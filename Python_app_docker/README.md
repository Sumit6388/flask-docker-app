# Dockerized Flask App

Small Python Flask application containerized using Docker and deployed on AWS EC2.

## How to Run Locally
python app.py

## How to Build Docker Image
docker build -t flask-app .

## Run Docker Container
docker run -p 5000:5000 flask-app
