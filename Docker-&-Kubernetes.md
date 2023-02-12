Docker is an open-source platform for building, shipping, and running distributed applications. It uses containerization technology to package applications and dependencies into isolated containers, which can be run on any host system that has Docker installed. This makes it possible to deploy applications consistently across different environments, from development to production.

# Docker vs Virtual Machine

Virtual machine requires a hypervisor to work. A hypervisor is a layer of software that creates and manages virtual machines. The hypervisor acts as a virtualization layer between the physical hardware and the guest operating systems running on the virtual machines. It allows multiple virtual machines to run on a single physical machine, each with its operating system and applications.

Docker does not rely on a hypervisor because it uses a containerization approach, which is different from traditional virtualization. In a containerization approach, the host machine's operating system creates isolated environments for each container rather than creating separate virtual machines for each container.

In short, Docker containers use the file system and runtime environment from the base image but use/share the host's kernel; however, virtual machines use a complete guest operating system.

<img width="1417" alt="image" src="https://user-images.githubusercontent.com/71403288/218286885-893792cb-f2c9-48ea-98dd-5b6989069639.png">


# Components
<img width="905" alt="image" src="https://user-images.githubusercontent.com/71403288/218294690-84dd010d-c28b-4cf9-9be9-ac027211d582.png">

Docker is a containerization platform that packages applications and their dependencies into isolated containers. The components of a Docker system are:

* Docker daemon: The Docker daemon (dockerd) listens for Docker API requests and manages Docker objects such as images, containers, networks, and volumes. A daemon can also communicate with other daemons to manage Docker services.

* Docker Client: The Docker client (docker) is the primary way that many Docker users interact with Docker. When you use commands such as docker run, the client sends these commands to dockerd, which carries them out. The docker command uses the Docker API. The Docker client can communicate with more than one daemon.

* Docker Image: A pre-configured file system and application environment used to create containers. Docker images are built from a set of instructions called a Dockerfile.

* Docker Container: An instance of a Docker image that runs as an isolated process in the host operating system. Containers share the host's kernel but have their file system, network, and resources.

* Docker Hub: A central repository for storing and sharing Docker images. It is a cloud-based platform that makes it easy to find, download, and use images from a centralized location.

* Docker Compose: A tool for defining and running multi-container Docker applications. It allows you to define the services that make up your application and configure their networking and volumes in a single file called a docker-compose.yml file.

* Docker Swarm: A native clustering solution for Docker that turns a group of Docker engines into a single, virtual Docker engine. It allows you to deploy and manage services across multiple nodes in a swarm, ensuring that they are highly available and can scale to meet demand.


# Dockerfile
A Dockerfile is a text file that contains instructions for building a Docker image. The Dockerfile is processed by the Docker engine, which creates an image based on the instructions in the Dockerfile.

A Dockerfile consists of a series of commands, each executed to build the image. Some common commands include:

* FROM: specifies the base image to use as the starting point for the image.
* WORKDIR: sets the current working directory for subsequent instructions.
* COPY: copies files or directories from the host file system into the image.
* RUN: runs a command in the image to install packages, configure the image, or perform other tasks.
* EXPOSE: specifies the network ports that the image should listen on.
* CMD: specifies the command to run when a container is started from the image.

```
# Use an official Python image as the base image
FROM python:3.8-slim-buster

# Set the working directory to /app
WORKDIR /app

# Copy the current directory contents into the container at /app
COPY . /app

# Install the required packages using pip
RUN pip install --no-cache-dir -r requirements.txt

# Specify the command to run when the container starts
CMD ["python", "app.py"]

```

To build an image from this Dockerfile, you would use the docker build command and specify the path to the Dockerfile. 
```
docker build -t my-web-server .
```

This tells Docker to build an image using the Dockerfile in the current directory and tag the resulting image with my-web-server.

# Docker Compose file
Docker Compose is a tool for defining and running multi-container Docker applications. It allows you to define the services that make up your application in a docker-compose.yml file and then start and stop those services using a single command.

A docker-compose.yml file is similar to a Dockerfile in that it provides instructions for building and running an application. However, instead of specifying how to build a single image, a docker-compose.yml file specifies how to build and run multiple containers that make up an application.

```
version: '3'
services:
  web:
    build: .
    ports:
      - "5000:5000"
  db:
    image: postgres
    environment:
      POSTGRES_PASSWORD: example

```
In this example, the docker-compose.yml file defines two services, web and db. The web service is built from the current directory and maps port 5000 on the host to port 5000 in the container. The db service uses the official PostgreSQL image and sets the POSTGRES_PASSWORD environment variable to an example.

To start/stop the services defined in this docker-compose.yml file, you can use the following commands:
```
docker-compose up (or down)
```

# Kubernetes
Kubernetes is an open-source platform for automating the deployment, scaling, and management of containerized applications. It was originally developed by Google and is now maintained by the Cloud Native Computing Foundation (CNCF). Kubernetes provides a unified way to manage and deploy containers across a cluster of machines. This makes deploying, scaling, and managing containerized applications easier, particularly in large, complex production environments.

The key components of Kubernetes include the

* API server: exposes the Kubernetes API
* Controller manager: runs controllers that make changes to the cluster state
* etcd database: stores the cluster state. 

Additionally, Kubernetes includes a number of extensions and plugins, such as ingress controllers, volume plugins, and network plugins, that can be used to enhance the platform's functionality.

<img width="753" alt="image" src="https://user-images.githubusercontent.com/71403288/218330893-1b6317c2-18a5-4e31-b511-328d05408e63.png">

Cluster is an instance of Kubernetes. Each cluster has at least one worker node and a control plane from where everything is monitored/managed.

# Creating a docker image and orchestrating it using Kubernetes (minikube)

Simple Dockerfile
```
FROM openjdk:latest
VOLUME /tmp
COPY ./build/libs/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java","-jar","/app.jar"]
```

BUILD: docker build . -t nidjosep/grocerycart 
RUN: docker run -d -p <host-port>:<container-port> nidjosep/grocerycart

Creating a namespace
```
apiVersion: v1
kind: Namespace
metadata:
  name: development
```

Creating a deployment.yml with both deployment and service definition (to expose port 80):
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: grocerycart
  namespace: development
spec:
  replicas: 3
  selector:
    matchLabels:
      app: grocerycart
  template:
    metadata:
      labels:
        app: grocerycart
    spec:
      containers:
      - name: grocerycart
        image: nidjosep/grocerycart:latest
        ports:
        - containerPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: grocerycart
  namespace: development
spec:
  selector:
    app: grocerycart
  ports:
  - name: http
    port: 80
    targetPort: 8080
  type: LoadBalancer

```

minikube tunnel enables a load balancer through which we can publicly access the service. Type can be set to ClusterIP also.

