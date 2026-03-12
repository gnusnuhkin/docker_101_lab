# Docker 101 Lab
This project follows the Docker 101 tutorial and demonstrates building and running a Docker container for a simple Todo application. 
## Build the Docker Image
sudo docker build -t getting-started .
## Run the Docker COntainer 
sudo docker run -dp 127.0.0.1:3000:3000 getting-started
## Access the Application
Open a browser and go to http://localhost:3000
