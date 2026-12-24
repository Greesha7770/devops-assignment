\# AWS Deployment Guide



\## Overview



For this assignment, I deployed my Flask application on an Ubuntu EC2 instance using Docker and Amazon ECR.



I used Amazon ECR to store my Docker image and an IAM role to give my EC2 instance permission to access the repository. I did not need to store AWS access keys on the server.



\## AWS Services Used



\- EC2: Used to run my application.

\- ECR: Used to store the Docker image.

\- IAM Role: Used to provide permission to access ECR.

\- Security Group: Used to allow HTTP traffic to the application.



\## Deployment Steps



\### 1. Create an EC2 Instance



I launched an Ubuntu EC2 instance in the Mumbai region (ap-south-1).



After launching the instance, I connected to it using PuTTY.



\### 2. Configure IAM Role



I created an IAM role named EC2-ECR-Pull-Role and attached the required ECR permissions.



I then attached this role to my EC2 instance so that it could access the ECR repository without using access keys.



\### 3. Create an ECR Repository



I created a private ECR repository named devops-assignment to store my Docker image.



Repository URI:



798413587010.dkr.ecr.ap-south-1.amazonaws.com/devops-assignment



\### 4. Build and Push the Docker Image



I built the Docker image for my Flask application, tagged it with my ECR repository URI, and pushed it to Amazon ECR.



\### 5. Log in to ECR from EC2



After pushing the image, I connected to my EC2 instance and logged in to the ECR repository using the AWS CLI.



I used the following command:



```bash

aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin 798413587010.dkr.ecr.ap-south-1.amazonaws.com

```



\### 6. Pull the Docker Image



Once the login was successful, I pulled the Docker image from my ECR repository using this command:



```bash

docker pull 798413587010.dkr.ecr.ap-south-1.amazonaws.com/devops-assignment:latest

```



\### 7. Run the Application



After pulling the image, I started the application container on my EC2 instance.



I mapped port 80 of the EC2 instance to port 5000 inside the container.



```bash

docker run -d --name devops-app --restart unless-stopped -p 80:5000 -e APP\_MESSAGE="Hello from AWS ECR Deployment" 798413587010.dkr.ecr.ap-south-1.amazonaws.com/devops-assignment:latest

```



\### 8. Configure Security Group



I updated the EC2 Security Group to allow inbound HTTP traffic on TCP port 80.



This allowed me to access the application through the EC2 public IP.



\### 9. Verify the Application



After starting the container, I checked both application endpoints using the following commands:



```bash

curl http://localhost/

curl http://localhost/health

```



I also opened the application using the EC2 public IP in my browser.



Both the home page and health endpoint returned the expected responses.



\## Result



The Flask application was running successfully on my EC2 instance. I was able to access the home page and health endpoint using both curl and my browser.



This helped me understand how to store a Docker image in Amazon ECR, access it from EC2, and run the application using Docker.


\## Application Verification



After deploying my Flask application on the AWS EC2 instance using Docker and Amazon ECR, I tested both application endpoints.



\### Home Endpoint



URL: http://13.127.104.52/



Response:



```json

{

&#x20; "message": "Hello from AWS ECR Deployment",

&#x20; "status": "Application is running"

}

```



\### Health Endpoint



URL: http://13.127.104.52/health



Response:



```json

{

&#x20; "status": "healthy"

}

```



Both endpoints returned the expected responses. This confirmed that my Flask application was running successfully on the EC2 instance and was accessible through its public IP address.

