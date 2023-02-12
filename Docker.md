Docker is an open-source platform for building, shipping, and running distributed applications. It uses containerization technology to package applications and dependencies into isolated containers, which can be run on any host system that has Docker installed. This makes it possible to deploy applications consistently across different environments, from development to production.

# How it differs from a virtual machine

Virtual machine requires a hypervisor to work. A hypervisor is a layer of software that creates and manages virtual machines. The hypervisor acts as a virtualization layer between the physical hardware and the guest operating systems running on the virtual machines. It allows multiple virtual machines to run on a single physical machine, each with its operating system and applications.

Docker does not rely on a hypervisor because it uses a containerization approach, which is different from traditional virtualization. In a containerization approach, the host machine's operating system creates isolated environments for each container rather than creating separate virtual machines for each container.

In short, Docker containers use the file system and runtime environment from the base image but use/share the host's kernel; however, virtual machines use a complete guest operating system.

<img width="1417" alt="image" src="https://user-images.githubusercontent.com/71403288/218286885-893792cb-f2c9-48ea-98dd-5b6989069639.png">


# Components
<img width="924" alt="image" src="https://user-images.githubusercontent.com/71403288/218286984-137048ba-a50b-4232-8fe5-b06dfb2ec85d.png">
