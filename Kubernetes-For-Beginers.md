# Kubernetes Overview
- To understand Kubernetes we need to understand the container + orchestration, by understanding these 2 terms we can easily get an understanding of what Kubernetes is capable of.

## Containers Overview

- There is one famous technology that is working with containers which are docker.
### Why do we need docker?
- Suppose we are making one web application in which we need different components like a webserver node JS, databases like MongoDB, messaging tool like 
  reddis, and orchestration like Ansible.
- So each of these components has its own dependencies and it's possible that all or not compatible with the running OS so we need to find the OS which 
  is compatible with each of these components or do we need to install the tools version which is supported to OS.
- Then if something changed then we had to go through the same process of checking the compatibility between these various components and the 
  underlying infrastructure.  
- If any new developer is onboarded we found it very difficult to set up a new environment. The new developer had to follow a large set of instructions 
  and run hundreds of commands to finally set up their environments. They have to make sure they are using the right OS, and the right version of each 
  of these components, and each developer had to set all that up by himself each time.
- We have different environments for development, testing, and production, and each developer is comfortable with different OS so we could not be 
  guaranteed that the application we are building will behave the same in different environments.
- So all of this made our life in developing, building, and shipping the application really difficult.
- So we need something that could help us with the compatibility issue. Something that would allow us to modify or change these components without 
  affecting the other components and even modifying the underlying OS.

  ![docker](https://github.com/007chiragshah/Kubernetes/assets/131476637/f787c7c3-d1ec-4812-af54-bb9e5062b44d)

- Here Docker comes into the picture, So with Docker, we are able to run different applications in different containers with their own library and 
  dependencies on the same VM or OS.
- Now we only need to make a docker configuration only once and then any developer can now be started by simply running the docker run command.
- No matter what underlying OS is running all they need to confirm is docker is installed on it.

### Now what are containers?
- Containers are completely isolated environments with their own processes or services, their own network 
  interfaces, and their own mounts just like the VM except they all share the same OS kernel.

![containers](https://github.com/007chiragshah/Kubernetes/assets/131476637/441e99f9-e69b-4384-91ee-bac7bc01c69a)

- There are different types of containers like LXC, LXD, LXCFS, etc. Docker utilizes LXC containers.
- setting up the containers is very difficult as they are at a low level but the docker provides some powerful tools that make setting up this container 
  very easy for end users like us.

### How docker Works?
- To understand this first we need to understand some basic concepts of the OS.
- If you see OS like Ubuntu, Linux, Fedora, etc. they all consist of 2 things, 1. OS kernel, and 2. set of software.
- OS Kernal is responsible for interacting with the underlying hardware while the OS kernel remains the same which is Linux in this case. It's the 
  software above this that makes these OS different.
- So we have a common Linux kernel shared across all OS and some custom software that differentiates OS from each other.

### Sharing the kernel
 
![sharing the kernal](https://github.com/007chiragshah/Kubernetes/assets/131476637/9e4e1c2e-8193-4f06-aae9-1802bff15a83)

- Suppose we have Ubuntu OS with docker installed in it. Docker can run any flavor of OS on top of it as long as they are based on the same kernel in 
  this case it is Linux.
- Each docker container only has additional software that makes this OS different & docker is utilizing the underline Kernal of the docker host which 
  will work with all the OS above.
- So here which OS is not sharing the same kernel as Windows, so we cannot run the Windows-based container on the docker which has Linux as the kernel 
  for this, we need a docker installed on a Windows server.
- when you installed the docker on a Windows machine and run the software or a kernel that is Linux-based then in actuality you are not running that on a 
  Windows machine but you are running it in a VM that has the Linux-based kernel.
- So it's not a disadvantage that we cannot run the different kernels on a single OS because unlike hypervisor docker is not meant to virtualize and run 
  different OS and kernels on the same system. The main purpose of docker is to containerize the application and ship them and run them.

### Docker V/S Virtual Machine

![container_vs_VM](https://user-images.githubusercontent.com/131476637/236395333-d9ee9692-aad7-477e-97b9-45504e99b003.png)

![difference](https://user-images.githubusercontent.com/131476637/236404708-c2bae67d-e9ab-4104-a92e-f5bab814d253.png)


### Container and Virtual Machine

![container_and_VM](https://user-images.githubusercontent.com/131476637/236404876-632c65b6-281d-4b1a-b56f-87c1e84276f3.png)

- As you can see in the image in a large organization for 1000 containers we need 100s of docker, so they are using both technologies to get 
  the advantage of both the technology.
- For VM we can use multiple OS on single hardware and from docker we can run different applications with different containers on a single OS.

### Container vs Image
![container_vs_Image](https://user-images.githubusercontent.com/131476637/236409115-2f170e54-dc37-4933-a2c5-a1187c5713a1.png)

- Image is a template or a packet just like a VM template which is used to create one or more containers.
- Containers running instances of images that are isolated having their own environment and set of processes.
- As we mentioned earlier there are so many products dockerized already.
- If you couldn't find any image you want then you can create your own image and push it to the docker hub and make it available for 
  the public.

### Docker in DevOps -

- Developer provides a build to the Operation team install on the production environment with a set of instructions like how to install the 
  host. what prerequisites should be installed before installing the build or how to resolve the dependencies.
- As the operation team has not built the app on their own they might do some mistakes in the installation or also when any hidden issues  
  came they need to work with the developer to resolve it.
- So what docker helps in this is the developer creates one docker file and makes an image of it then gives it to the Ops team and they can 
  install it as it is.  It will work the same as it is working on the dev environment as the ops team hasn't made any changes in it.
- This gives a guarantee that the image will work the same way in any docker.
- So like this way developer and operation teams work hand in hand and it is called the DevOps team.
