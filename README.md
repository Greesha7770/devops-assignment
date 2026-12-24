\# DevOps Engineer Assignment – Flask Application Deployment



\## About the Project



As part of this assignment, I developed a simple Python Flask application and worked on deploying it using different DevOps tools and technologies.



I started by creating the Flask application and testing its endpoints. After that, I created a Docker image, configured a GitHub Actions pipeline, and deployed the application on a local Kubernetes cluster using Kind.



I also worked on deploying the application on AWS using EC2 and ECR.



The main purpose of this project was to understand how an application moves from development to deployment using DevOps tools.



\## Technologies I Used



\- Python and Flask

\- Pytest

\- Docker

\- Git and GitHub

\- GitHub Actions

\- Kubernetes and Kind

\- AWS EC2

\- AWS ECR

\- Ubuntu Linux



\## Project Structure



```text

devops-assignment/

│

├── app.py

├── test\_app.py

├── requirements.txt

├── Dockerfile

├── .dockerignore

├── .gitignore

├── README.md

├── AWS\_DEPLOYMENT.md

├── LINUX\_NETWORK\_TROUBLESHOOTING.md

│

├── .github/

│   └── workflows/

│       └── ci.yml

│

└── k8s/

&#x20;   ├── configmap.yaml

&#x20;   ├── deployment.yaml

&#x20;   └── service.yaml

```
  

\## 1. Flask Application



I created a Flask application with two endpoints.



\- `/` – Displays a welcome message and application status.

\- `/health` – Returns the health status of the application.



I also used an environment variable named `APP\_MESSAGE` so that the application message can be changed without modifying the Python code.



\## 2. Testing



I used Pytest to write and execute basic test cases for both application endpoints.



To run the tests:



```bash

pytest -v

```



Both test cases passed successfully.



\## 3. Docker



I created a Dockerfile to package the Flask application along with its dependencies.



I used the Python 3.12 slim base image and configured the application to run on port 5000.



To build the image:



```bash

docker build -t devops-assignment:local .

```



To run the container:



```bash

docker run -d --name devops-app -p 5000:5000 devops-assignment:local

```



I verified the container using:



```bash

docker ps

```



\## 4. GitHub Actions



I pushed my project code to GitHub and created a GitHub Actions workflow for continuous integration.



The workflow performs the following tasks:



1\. Checks out the source code.

2\. Sets up Python 3.12.

3\. Installs the required dependencies.

4\. Runs the Pytest test cases.

5\. Builds the Docker image.



I verified the workflow in the GitHub Actions tab, and the pipeline completed successfully.



\## 5. Kubernetes Deployment



For Kubernetes deployment, I installed Docker Desktop, Kind, and kubectl on my Windows system.



I created a local Kubernetes cluster using Kind and deployed my Flask application.



I created the following Kubernetes resources:



\### ConfigMap



Created `configmap.yaml` to store the application message as an environment variable.



\### Deployment



Created `deployment.yaml` with two replicas of the Flask application.



I also configured readiness and liveness probes using the `/health` endpoint.



\### Service



Created `service.yaml` using NodePort to expose the application.



The application uses port 5000, and the NodePort is 30080.



\### Kubernetes Commands



To apply the configuration files:



```bash

kubectl apply -f k8s/configmap.yaml

kubectl apply -f k8s/deployment.yaml

kubectl apply -f k8s/service.yaml

```



To check the deployment:



```bash

kubectl get deployments

kubectl get pods

kubectl get services

```



I verified that both application pods were running successfully.



I also tested the application using port forwarding:



```bash

kubectl port-forward service/devops-service 8080:5000

```



The application and health endpoint were accessible through my browser.



\## 6. AWS Deployment



I also deployed the application on AWS using EC2 and ECR.



\### Amazon EC2



I created an Ubuntu EC2 instance to host the application.



I installed and configured Docker on the instance.



\### Amazon ECR



I created a private ECR repository named `devops-assignment` to store my Docker image.



I pushed the application image to the ECR repository and pulled it from the EC2 instance.



\### IAM Role



I created an IAM role named `EC2-ECR-Pull-Role` and attached the required ECR permissions to allow the EC2 instance to access the repository.



\### Running the Application



I ran the Docker container on EC2 with the following configuration:



\- Container port: 5000

\- Public port: 80



I configured the EC2 security group to allow HTTP traffic.



Finally, I accessed the application using the EC2 public IP and verified both endpoints.



\## 7. What I Learned



While working on this assignment, I got hands-on experience with:



\- Creating and testing a Flask application.

\- Writing a Dockerfile and building Docker images.

\- Managing code using Git and GitHub.

\- Creating a basic CI pipeline using GitHub Actions.

\- Creating a Kubernetes cluster using Kind.

\- Deploying applications using Kubernetes.

\- Working with ConfigMaps, Deployments, Services, and probes.

\- Creating an ECR repository and pushing Docker images.

\- Using IAM roles with EC2.

\- Deploying and testing an application on an AWS EC2 instance.



This assignment helped me understand the basic DevOps workflow, from writing application code to deploying and accessing it.






\## GitHub Repository



\[devops-assignment](https://github.com/Greesha7770/devops-assignment)






