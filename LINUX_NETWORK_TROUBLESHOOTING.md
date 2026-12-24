\# Linux and Networking Troubleshooting Guide



\## Overview



While working on this assignment, I used an Ubuntu EC2 instance to run my application. I also worked with Docker and checked whether the application was running properly.



Below are some Linux and networking commands that are useful for checking system status and troubleshooting common issues.



\## 1. Linux Commands



\### Check the current directory



```bash

pwd

```



This command displays the current working directory.



\### List files and directories



```bash

ls

ls -l

ls -la

```



These commands are used to view files and directories. The `-la` option also shows hidden files.



\### Check disk space



```bash

df -h

```



This command shows the available and used disk space in a readable format.



\### Check memory usage



```bash

free -h

```



This command displays the total, used, and available memory.



\### Check running processes



```bash

top

```



This command shows running processes and their CPU and memory usage.



\### Check system uptime



```bash

uptime

```



This command shows how long the system has been running.



\### Check service status



```bash

systemctl status docker

```



This command helps check whether the Docker service is running.



\### View system logs



```bash

journalctl -xe

```



This command helps check system logs when troubleshooting issues.



\## 2. Networking Commands



\### Check IP address



```bash

ip addr

```



This command displays the network interfaces and their IP addresses.



\### Check network routes



```bash

ip route

```



This command displays the routing information of the system.



\### Check connectivity



```bash

ping google.com

```



This command helps check whether the system can communicate with another host.



\### Check DNS resolution



```bash

nslookup google.com

```



This command checks whether a domain name can be resolved to an IP address.



\### Check application response



```bash

curl http://localhost/

```



This command sends a request to the application and displays its response.



\### Check listening ports



```bash

ss -tulpn

```



This command displays the ports on which services are listening.



\## 3. Docker Troubleshooting Commands



\### Check running containers



```bash

docker ps

```



This command displays the currently running containers.



\### Check all containers



```bash

docker ps -a

```



This command displays both running and stopped containers.



\### View container logs



```bash

docker logs devops-app

```



This command helps check the application logs if the container is not working as expected.



\### Check Docker service



```bash

systemctl status docker

```



This command checks whether the Docker service is active.



\## 4. Common Issues and Checks



\### Application is not accessible



\- Check whether the Docker container is running.

\- Check the application logs using `docker logs`.

\- Verify that the correct ports are mapped.

\- Check the EC2 Security Group rules.



\### Cannot connect to the server



\- Check whether the server is running.

\- Verify the IP address.

\- Check the network connection and security rules.



\### Docker container is stopped



\- Check the container status using `docker ps -a`.

\- Check the container logs to understand the issue.

\- Start the container again if required.



\### Application health check is failing



\- Check whether the application is running.

\- Verify the `/health` endpoint.

\- Check the container logs for errors.



\## Conclusion



These commands are useful for checking Linux system resources, network connectivity, Docker containers, and application status. They help identify common issues and make troubleshooting easier.

