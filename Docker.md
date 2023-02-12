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
