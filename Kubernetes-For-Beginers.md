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

### Install Docker 
- Login to Linux terminal or VM with root user
- Run the command - 'apt-get install docker.io' to install the docker
- To verify run the below commands:
   - docker version
   - docker run hello-world
   - docker run docker/whalesay cowsay boo

## Container Orchestration
- We have seen that we can run the single instance by running the simple docker run command but it will be the single instance on the single host.
- What happens if the number of users increases then that single instance is not able to handle the load and we need to deploy multiple instances by 
  running the 'docker run command multiple times.
- This is what we need to do manually and also we need to keep watch on the load and performance and need to increase the instance as required.
- What if the host is not accessible or destroyed then the containers of that host also get inaccessible or destroyed. To resolve this issue we need to 
  keep one dedicated engineer to keep an eye on this who can check performance and health and also can take action in such a situation.
- But when we have large no of apps of 1000's containers then this resolution is also not possible. Then we can build some script that can help in this 
  type of situation.
- container orchestration is just a solution for that. It is the solution that consists of a set of tools & scripts that can help host containers in a 
  production environment.
- Typically containers consist of multiple docker hosts so even if one host fails application is still accessible to others.
- container orchestration allows you to create 1000's of instance of your application with a single command: 'docker service create replicas=1000 nodejs'
  Some orchestration helps you to scale your instance automatically when the user increases and scale down when the user decreases also helps to add some 
  additional hosts.
- It will also support for advance networking between this container across the different hosts.
- Also provide support for sharing the same storage between hosts.
- Multiple solutions available: 1. Docker Swarm, 2. Kubernetes from Google, and 3. mesos.

### Advantages of container orchestration
- Application is highly available now as hardware failure not brings your application down because you are running multiple instances running on different nodes.
- user traffic is load balanced across various containers.
- When demand increases increase the instances seamlessly within a matter of seconds.

- And this is Kubernetes, it is the container orchestration technology used to orchestrate the deployment and management of 100's of 1000's of 
  containers in a clustered environment.

***
## Kubernetes architecture
- Before setting up the Kubernetes architecture lets understand some basic concepts. These are the terms that come across while configuring the 
  Kubernetes architecture.

### Nodes:
 ![nodes](https://github.com/007chiragshah/Kubernetes/assets/131476637/6eeda610-ba78-4d87-897e-0f6a802ac499)

- a node is a machine physical or virtual on which Kubernetes is installed.
- a node is a worker machine that is where containers are launched by Kubernetes. 
- Nodes are also known as minions in the past.
- What if the node on which the application is running fails then our application comes down? So we need to have more than one node.

### Cluster
![cluster](https://github.com/007chiragshah/Kubernetes/assets/131476637/31d55664-2229-4153-9c9f-c30f1d66275d)

- A cluster is a set of nodes grouped together. So this way if one node is failed even though your application will be accessible from the other nodes.
- Multiple nodes help for sharing the loads as well.

### Master
![Master](https://github.com/007chiragshah/Kubernetes/assets/131476637/0f5d4111-df3a-48f6-9bc2-b6810bf7c355)

- Now we're having the cluster but who is responsible for managing the cluster?
- Where is the information about members of the cluster stored?
- How are the nodes monitored?
- When a node fails how do you move the workload of the field node to another worker node?
- That's where the Master comes in.
- The Master is another node with Kubernetes installed in it and is configured as a Master.
- The master watches over the nodes in the cluster and is responsible for the actual orchestration of
- containers on the worker nodes.

### Components
![components](https://github.com/007chiragshah/Kubernetes/assets/131476637/abc62820-3fa3-48bd-9e02-ccc5bfe25dc7)

- When you install Kubernetes on a system, you're actually installing the following components. 
- An API server and etcd service, a kubelet service, a Container Runtime, Controllers, and Schedulers. The API servers act as the front end for 
  Kubernetes. The users, management devices, and command line interfaces, all talk to the API server to interact with the Kubernetes cluster. 
- Next is the etcd key store. etcd is a distributed reliable key-value store used by Kubernetes to store all data used to manage the cluster.
- Think of it this way. When you have multiple nodes and multiple Masters in your cluster, etcd stores all that information on all the nodes in the 
  cluster in a distributed manner. etcd is responsible for implementing locks within the cluster to ensure that there are no conflicts between the 
  Masters. 
- The Scheduler is responsible for distributing work or containers across multiple nodes. It looks for newly created containers and assigns them to 
  nodes.
- The controllers are the brain behind orchestration. They are responsible for noticing and responding when nodes, containers, or endpoints go down.
  The controllers make decisions to bring up new containers in such cases. The Container Runtime is the underlying software that is used to run 
  containers.  
- In our case, it happens to be Docker. But there are other options as well.
- And finally, Kubelet is the agent that runs on each node in the cluster. The agent is responsible for making sure that the containers are running on 
  the nodes as expected.

### Master V/S Nodes
![Master_vs_nodes](https://github.com/007chiragshah/Kubernetes/assets/131476637/ed9c81f0-c463-4e22-8110-6972a0b315a0)

- So far we saw two types of servers. Master and Worker and a set of components that make up Kubernetes. But how are these components distributed across 
  different types of servers?
- In other words, how does one server become a master and the other the slave? The worker node or minion as it is also known is where the containers are 
  hosted. 
- For example, Docker containers. And to run Docker containers on a system, we need container runtime installed and that's where the container runtime 
  falls. 
- In this case, it happens to be Docker. This doesn't have to be Docker. There are other container runtime alternatives available such as Rocket or Cryo.
  But throughout this course, we are going to use Docker as our container runtime engine.
- The master server has the kube API server and that is what makes it a master. Similarly, the worker nodes have the kubelet agent that is responsible 
  for interacting with a master to provide health information about the worker node and carry out actions requested by the Master on the worker nodes.
- All the information gathered is stored in a key-value store on the master. The key value store is based on the popular etcd framework as we just 
  discussed.
- The master also has the control manager and the Scheduler.
- There are other components as well. But we will stop there for now. The reason we went through this is to understand what components constitute the 
  master and worker nodes. This will help us install and configure the right components on different systems when we set up our infrastructure. 

### Kubectl
![kubectl](https://github.com/007chiragshah/Kubernetes/assets/131476637/8b191761-a819-4495-9703-06c3c41d6c3c)

- And finally, we also need to learn a little bit about one of the command line utilities known as the kube command line tool or kubectl or kube control 
  as it is also called.
- The kubectl tool is used to deploy and manage applications on a Kubernetes cluster. To get cluster information, to get the status of other nodes in the 
  cluster, and manage many other things.
- The kubectl run command is used to deploy an application on the cluster.
- The kubectl cluster-info command is used to view information about the cluster
- and the kubectl get nodes command is used to list all the nodes part of the cluster.
- That's all we need to know for now and we will keep learning more commands throughout this course.
- We will explore more commands with kubectl when we learn the associated concepts.
- For now, just remember the run cluster info and get nodes command and that will help us get through the first few laps.

***
# Kubernetes Concepts
## Pods:
![pods](https://github.com/007chiragshah/Kubernetes/assets/131476637/f67039cf-fe6e-478d-bcab-595173c23801)

- Before we head into understanding pods, we would like to assume that the following have been set up already.
- At this point, we assume that the application is already developed and built into Docker images and  it is available on a Docker repository like Docker 
  Hub. So Kubernetes can pull it down.
- We also assume that the Kubernetes cluster has already been set up and is working. This could be a single-node setup or a multi-node setup that doesn't 
  matter.
- All the services need to be in a running state.
- As we discussed before with Kubernetes, our ultimate aim is to deploy our application in the form of containers on a set of machines that are 
  configured as worker nodes in a cluster.
- However, Kubernetes does not deploy containers directly on the worker nodes. The containers are encapsulated into a Kubernetes object known as pods.
- A pod is a single instance of an application.
- A pod is the smallest object that you can create in Kubernetes.
- Here we see the simplest of simplest cases where you have a single node Kubernetes cluster with a single instance of your application running in a 
  single Docker container encapsulated in a pod.

![Multiple_Nodes](https://github.com/007chiragshah/Kubernetes/assets/131476637/f65d78a4-26af-4aff-97fc-8184759542b1)

- What if the number of users accessing your application increase and you need to scale your application?
- You need to add additional instances of your web application to share the load.
- Now, where would you spin up additional instances?
- Do we bring up new container instances within the same pod? No. We create a new pod altogether with a new instance of the same application.
- As you can see, we now have two instances of our web application running on two separate pods on the same Kubernetes system or Node.
- What if the user base further increases and your current node has no sufficient capacity? Well, then you can always deploy additional pods on a new 
  a node in the cluster.
- You will have a new node added to the cluster to expand the cluster's physical capacity.
- So what I'm trying to illustrate in this slide is that pods usually have a 1 to 1 relationship with containers running your application to scale up, 
  you create new pods and to scale down you delete existing pods. You do not add additional containers to an existing pod to scale your application.
- Also, if you're wondering how we implement all of this and how we achieve load balancing between the containers, etc. We will get into all of that in a 
  later lecture. For now, we are only trying to understand the basic concepts.

### Multi-Container pods
![Multi-container_pods](https://github.com/007chiragshah/Kubernetes/assets/131476637/604eeaaf-fb1c-4efe-81f9-b75532003581)

- We just said that pods usually have a 1 to 1 relationship with the containers, but are we restricted to having a single container in a single pod? No. 
  A single pod can have multiple containers except for the fact that they're usually not multiple containers of the same kind.
- As we discussed earlier, if our intention was to scale our application, then we would need to create additional pods.
- But sometimes you might have a scenario where you have a helper container that might be doing some kind of supporting tasks for our web application, 
  such as processing user-entered data processing a file uploaded by the user, etc.
- And you want these helper containers to live alongside your application container?
- In that case, you can have both of these containers part of the same pod so that when a new application the container is created, the helper is also 
  created. And when it dies, the helper also dies since they are part of the same pod.
- The two containers can also communicate with each other directly by referring to each other as local hosts since they share the same network space. 
  Plus, they can easily share the same storage space as well.
- We could take another shot at understanding pods from a different angle.
- Let's for a moment keep Kubernetes out of our discussion and talk about simple Docker containers.
- Let's assume we were developing a process or a script to deploy our application on a Docker host.

![pods_with_docker](https://github.com/007chiragshah/Kubernetes/assets/131476637/a48451f4-f2d4-42b5-876b-19d574d08b6d)

- Then we would first simply deploy our application using a simple Docker run Python app command, the application runs fine and our users are able to 
  access it.
- When the load increases, we deploy more instances of our application by running the Docker run commands many more times.
- This works fine and we are all happy now. Sometime in the future, our application is further developed, undergo architectural changes, and grow and 
  gets complex.
- We now have a new helper container that helps our web application by processing or fetching data from elsewhere. These helper containers maintain a 1 
  to 1 relationship with our application container and thus needs to communicate with the application containers directly and access data from those 
  containers.
- For this, we need to maintain a map of what app and helper containers are connected to each other. We would need to establish network connectivity 
  between these containers, ourselves using links and custom networks.
- We would need to create shareable volumes and share them among the containers. We would need to maintain a map of that as well. And most importantly, 
  we would need to monitor the state of the application container. And when it dies, manually kill the helper container as well as it's no longer 
  required. When a new container is deployed, we would need to deploy the new helper container with pods.
- Kubernetes does all of this for us automatically.
- We just need to define what containers a pod consists of and the containers in a pod by default will have access to the same storage, the same network 
  namespace, and the same fate as in they will be created together and destroyed together.
- Even if our application didn't happen to be so complex and we could live with a single container, Kubernetes still requires you to create pods, but 
  this is good in the long run as your application is now equipped for architectural changes and scale in the future.
- However, also note that multi Containers ports are a rare use case and we're going to stick to single containers per pod in this course.

### Kubectl
![kubectl](https://github.com/007chiragshah/Kubernetes/assets/131476637/69594456-0580-4e31-bded-8b4d28857f24)

- Let us now look at how to deploy pods.
- Earlier, we learned about the Kube Control Run command.
- What this command really does is it deploys a Docker container by creating a pod. So it first creates a pod automatically and deploys an - - - instance of the Nginx docker image. But where does it get the application image from?
- For that you need to specify the image name using the image parameter. The application image.
- In this case, the Nginx image is downloaded from the Docker Hub Repository.
- Docker Hub, as we discussed, is a public repository where latest Docker images of various applications are stored.
- You could configure Kubernetes to pull the image from the public Docker hub or a private repository within the organization.
- Now that we have a pod created, how do we see the list of pods available? The kube control get Pods Command helps us see the list of pods in         our cluster.
- In this case, we see the pod is in a container creating state and soon changes to a running state when it is actually running.
- Also remember that we haven't really talked about the concepts on how a user can access the Nginx web server.
- And so in the current state, we haven't made the web server accessible to external users.
- You can access it internally from the node, but for now we will just see how to deploy a pod and later in a later lecture, once we learn           about networking and services, we will get to know how to make this service accessible to end users.

### How to create node?
- In this demo, we're going to deploy a pod in our mini cube cluster.
- As we discussed, a pod is the most basic and the smallest unit in Kubernetes.
- So we will use the cube color command line utility to interact with the Kubernetes cluster.
- Now, if you followed our demo earlier of deploying a cluster using mini cube, then you already have the cube command line utility configured to work with the cluster.
- We will run the command kubectl run nginx, which is the name of the pod  followed by the --image=nginx.

 ![kubectl_pod](https://github.com/007chiragshah/Kubernetes/assets/131476637/e27f52c8-0745-464b-8ca8-25c803568a0f)

- Now here is where we specify the Docker image to be used. While the pod name could be anything, the image name has to be the name of an  image available at Docker Hub or any other container registry.
- You can additionally specify a tag for the image name or a different address to an image hosted on another registry.
- If the image is hosted in a place that's other than Docker Hub.
- So once we run this command, we see a port by the name and X has been created and you can check the status using the Q to get Pods command.
- Now here you can see the column name, which is nginx, the status is running and we see that there is a ready column which shows the number of containers in a ready state.
- We also see if the container has restarted since it was created and how long has the pod been running? We can get more information related to the pod by running the cube kettle.
- Describe Pod nginx Command and you'll notice that this provides a lot more information as compared to the get command.

![nod_describe](https://github.com/007chiragshah/Kubernetes/assets/131476637/a3a213e8-459e-47bc-8438-c076f9e7d273)

- So for example, the name of the pod is nginx. It shows any labels that has been assigned to this pod.
- So this was created by default when we ran the run command. It shows when it was started.
- It shows the node that is that it is assigned to along with the IP address of the node.
- So in this case, we just have a single node cluster set up using mini cube and the node name is Mini Cube and that is the IP address of this worker node. Secondly, it also shows the IP address of the port itself.
- So in this case, the port is assigned an IP of one 72.16, 0.3.
- We'll cover more about the IP addresses of the port later in the networking section.
- Now, moving on, we can see that it displays information related to the container. So we know that there is a single container which uses the image nginx. If there were multiple containers, we would list them here.
- we will get explaination about creating a port with multiple containers in the upcoming lectures. But here we can also see that the nginx image was pulled from Docker Hub, and if you scroll all the way to the bottom, you'll see additional information called events. And here you see the list of events that occurred since the port was created.
- It went through multiple stages before it started.
- We can see that the port was assigned to the mini cube node.
- If there were multiple nodes you would see which node the port was assigned to here.
- And then it entered the pulling phase where the engine X image was pulled down from Docker Hub successfully, and then the container called nginX was created and started.
- Now there is one other command that we can use to check the status of the port, and that is the same command as before.
![kubectl_wide](https://github.com/007chiragshah/Kubernetes/assets/131476637/a3c25dc7-73e9-4a6c-b403-9b23e34d56cf)

- The code will get port command, but with the dash wide option and this provides additional information such as the node where the port is running and the IP address of the port as well.
- So this is the internal IP address of the port itself.
- So each port gets an internal IP of its own within the within the Kubernetes cluster. But more on that later.

***
# YAML Introduction
## What is YAML?
![yaml](https://github.com/007chiragshah/Kubernetes/assets/131476637/3a13bc13-758e-47bb-ab23-0a6e5445ad2a)

- A YAML file is used to represent data. This case configuration data here is a quick comparison of sample data in three different formats.
- The one on the left is XML where we display a list of servers and their information the same data is represented in Json format in the   middle and finally in YAML format to the right.
- Take a minute to compare the three formats. Let's take a close look at YAML.

## YAML
![YAAML](https://github.com/007chiragshah/Kubernetes/assets/131476637/83b6b506-6e3b-4249-aae9-9fcf6333749d)

- If you take the data in its simplest form such as key value pair. This is how you would define it in YAML .Key and value separated by a colon.
- The keys are fruit, vegetable, liquid and meat and the values are Apple, carrot, water and chicken.
- Remember you must have a space followed by a colon Differentiating the key and the value.
- Let's take a look at how an array is represented.
- We would like to list some fruits and vegetables.
- We would say fruits followed by a colon on the next line Enter each item with a dash in the front.
- The dash indicates that it's an element of an array.
- How about a dictionary? A dictionary is a set of properties grouped together under an item.
- Here we try to represent the nutritional information of two fruits The calories, fat, and carbs are different for each fruit Notice the blank space 
  before each item.
- You must have an equal number of blank spaces before the properties of a single item So they are all aligned together.

## Spaces
![spaces](https://github.com/007chiragshah/Kubernetes/assets/131476637/cf5423f7-43c6-4550-b5ef-e733538b853e)

- Let's take a closer look at spaces in YAML. Here we have a dictionary representing the nutrition information of banana.
- The total amount of calories fat and carbs are shown.
- Notice the number of spaces before each property that indicates these key value pairs fall within banana But what if we had extra spaces for fat and 
  carbs then they will fall under calories and thus become properties of calories Which doesn't make any sense.
- This will result in a syntax error which will tell you that mapping values are not allowed here because calories already have a value set which is 105.
- You can either set a direct value or a hash map You cannot have both.
- So the number of spaces before each property is key in YAML. You must ensure you're in the right form to represent your data correctly.

## YAML - ADVANCED
![YAML_Advance](https://github.com/007chiragshah/Kubernetes/assets/131476637/812fd02b-020d-462f-bf0b-4cde624bb666)


- Let's take it to another level you can have a list containing dictionaries containing list.
- In this case I have a list of fruits and the elements of the list are banana and grape. But each of these elements are further dictionaries containing 
  nutrition information.

## Dictionary vs List vs List of Dictionaries
### Dictionary
![dictionary](https://github.com/007chiragshah/Kubernetes/assets/131476637/b53a50d9-0584-4386-b0c7-b6fc0e48263e)

- First of all, it is important to understand that all of what we discussed so far such as XML, JSON, or YAML are used to represent data.
- It could be data about an organization and all of its employees and their personal details or it could be data about a school and all of its students 
  and their grades or it could be data about an automobile manufacturing company and all of its cars and its details. It could be anything.
- Let's take an example of a car.
- A car is a single object and it has properties such as color, model, transition, and price, to store different information or properties of a single 
  object.
- We use a dictionary in this simple dictionary.
- I have properties of the card defined in a key: value format. This need not be as simple as this.
- For example, in case we need to split the model further into model, name, and make either you could then represent this as a dictionary within another 
  dictionary.
- In this case, the single value of the model is now replaced by a small dictionary with two properties name and year.
- So this is a dictionary within another dictionary.

### List
![List](https://github.com/007chiragshah/Kubernetes/assets/131476637/c4403fd0-dedd-4ad7-9e29-cee843d7d027)

- Lets say we would like to store the name of six cars.
- The names are formed by the color and the model of the car to store this, we would use a list or an array as it is multiple items of the same type of object since we are only storing the names we have a single list of strings.

### List of dictionary
![list_dict](https://github.com/007chiragshah/Kubernetes/assets/131476637/aab93e69-8014-4a65-b82c-ceee730a969c)

- What if we would like to store all information about each car.
- Everything that we listed before such as the color model transition and price we will then modify the array from a list of strings to a list of 
  dictionaries.
- So we expand each item in the array and replace the name with the dictionary we built earlier.
- This way we are able to represent all information about multiple cars in a single YAML file using a list of dictionaries.

- So that's the difference between a dictionary, list and list of dictionaries.

### YAML Notes
![YAML_Notes](https://github.com/007chiragshah/Kubernetes/assets/131476637/bdab8740-9245-46a5-897c-ca8bc04aa63f)

- Dictionary is an unordered collection whereas lists are ordered collection. So what does that mean, The two dictionaries that you see here have the 
  same properties for bananas.
- However, you can see that the order of properties fat and carbs do not match in the first dictionary fat is defined before carbs and in the second 
  dictionary carbs comes first followed by fat, but that doesn't really matter.
- The properties can be defined in any order but the two dictionaries will still be the same.
- As long as the values of each property match. This is not the same for lists or arrays. Arrays are ordered collection.
- So the order of items matter the tool list shown are not the same because apple and banana are in different positions.
- This is something to keep in mind while working with data structures.
- Also remember any line beginning with a hash is automatically ignored and considered as a comment.

***
# Kubernetes Concepts - Pods, ReplicaSets, Deployments
## Pods with YAML
![Yaml_pods](https://github.com/007chiragshah/Kubernetes/assets/131476637/99e6b380-d38f-4026-b4d8-ca6ca6782d34)

- Now we will learn how to develop YAML files specifically for Kubernetes. Kubernetes uses YAML files as inputs for the creation of objects such as POD's, replicas, deployment services, etc. All of these follow similar structure Kubernetes definition file always contains 4 top level fields.
- The API version, kind, metadata, and spec.
- These are the top level or root level properties.
- These are also required fields so you must have them in your configuration file.
- Let's just look at each one of them.
  1. API Version: 
                  - The first one is the API version.
                  - This is the version of the Kubernetes API you're using to create the objects.
                  - Depending on what we are trying to create we must use the right API version. For now since we are working on part.
                  - We will set the API version as we want.
                  - Few other possible values for this field are apps/v1, extensions/v1Beta, etc.
                  - We will see what these are for later in this course.

  2. kind:
          - The kind refers to the type of object we are trying to create which in this case happens  to be a POD.
          - So we will set it as POD. 
          - Some other possible values here could be replica set or deployment or service which is what you see in the kind field in the table 
            on the right the next is metadata.
  
  3. Metadata:
              - The metadata is data about the object like its name labels etc. As you can see unlike the first two where you have specified a 
                string value, this is in the form of a dictionary.
              - So, everything under metadata is intended to the right a little bit and so names and labels are children of metadata.
              - The number of spaces before the two properties name and labels doesn't matter. 
              - But they should be the same as they are siblings.
              - In this case labels has more spaces on the left than name and so it is now a child of the name property instead of a sibling
                Which is incorrect.
              - Also the two properties must have more spaces than its parent which is metadata so that it's intended to the right a little 
                bit. In this case all three of them have the same number of spaces before them and so they are all siblings Which is not
                correct. 
              - Under metadata the name is a string value so you can name your part my app part and the labels is a dictionary.
              - So labels is a dictionary within the metadata dictionary and it can have any key value pairs as you wish.
              - For now I have added a label app with the value my app. Similarly you could add other labels as you see fit.
              - Which will help you identify these objects at a later point in time.
              - Say for example there are hundreds of pods running a front end application and hundreds of pods running a backend application 
                or a database. It will be difficult for you to group these parts once they are deployed.
              - If you label them now as frontend backend or database you will be able to filter the parts.
              - Based on this label at a later point in time it's important to note that under metadata you can only specify name or labels or 
                anything else that Kubernetes expects to be under metadata.
              - You cannot add any other property as you wish under this.
              - However, under labels you can have any kind of key or value pairs as you see fit.
              - So it's important to understand what each of these parameters expect.
              - So far we have only mentioned that type and name of the object we need to create which happens to be a part with a name.
              
  4. Spec: 
          - My app part, but we haven't really specified the container or image we need in the part.
          - The last section in the configuration file is the specification section which is written as spec. Depending on the object we are 
            going to create.
          - This is where we would provide additional information to Kubernetes pertaining to that object.
          - This is going to be different for different objects so it's important to understand or refer to the documentation section to get 
            the right format for each since we are only creating a pod with a single container in it. It is easy. 
          - Spec is a dictionary. So add a property under it called containers. Containers is a list or an array.
          - The reason this property is a list is because the parts can have multiple containers within them.
          - As we learned in the lecture earlier in this case though we will only add a single item in the list
          - since we plan to have only a single container in the part that - right before the name indicates that this is the first item in 
            the list the item in the list is a dictionary.
          - So add a name and image property the value for image is nginx, which is the name of the docker image in the docker repository.
          - Once the file is created from the command 'kubectl create -f file_name' which pod-definition.yml in our case and Kubernetes 
            creates the pod.

- Once we create the pod How do you see it? Use the 'kubectl get pods' command to see a list of pods available.
- In this case, it's just want to see detailed information about the pod. Run the 'kubectl Describe pod pod_name' command.
- This will tell you information about the part when it was created.
- What labels are assigned to it?
- What containers are part of it and what are the events associated with that part?

***
## Replication Controllers and ReplicaSets

- Controllers are the brain behind Kubernetes. They are the processes that monitor Kubernetes objects and respond accordingly.
- In this lecture, we will discuss one controller in particular, and that is the replication controller.
- So why do we need a replication controller?
- There are mainly two reasons why we need a replication controller
  1. High Availability:
     ![replication_controller](https://github.com/007chiragshah/Kubernetes/assets/131476637/5a2f244e-71e5-43f3-935b-d39728fb3e00)

   - Let's go back to our first scenario where we had a single pod running our application.
   - What if, for some reason our application crashes and the pot fails, users will no longer be able to access our application?
   - To prevent users from losing access to our application, we would like to have more than one instance or pot running at the same time.
   - That way, if one fails, we still have our application running on the other one.
   - The replication controller helps us run multiple instances of a single pot in the Kubernetes cluster, thus providing high availability.
   - So does that mean you can't use a replication controller if you plan to have a single pod? No. Even if you have a single pod, the replication 
     a controller can help by automatically bringing up a new pod when the existing one fails.
   - Thus, the replication controller ensures that the specified number of pods are running at all times, even if it's just one or 100.
  
  2. Load Balancing:
     ![Load_Balancing](https://github.com/007chiragshah/Kubernetes/assets/131476637/d07a35e5-377a-4ebd-b045-8d0a193e9701)
  
   - Another reason we need a replication controller is to create multiple ports to share the load across them.
   - For example, in this simple scenario, we have a single pod serving a set of users.
   - When the number of users increases, we deploy additional POD to balance the load across the two pods.
   - If the demand further increases and if we were to run out of resources on the first node, we could deploy additional parts across the other nodes in 
     the cluster.
   - As you can see, the replication controller spans across multiple nodes in the cluster.
   - It helps us balance the load across multiple paths on different nodes as well as scale our application when the demand increases. 

- It's important to note that there are two similar terms replication controller and replica set.
- Both have the same purpose, but they are not the same.
- The replication controller is the older technology that is being replaced by a replica set.
- A replica set is the new recommended way to set up replication. However, whatever we discussed in the previous few slides remain applicable to both of 
  these technologies.
- There are minor differences in the way each works and we will look at that in a bit.
- As such, we will try to stick to replica sets in all of our demos and implementations going forward.

### Replication Controller
![RC_Creation](https://github.com/007chiragshah/Kubernetes/assets/131476637/78525f41-e785-4cc9-9dfb-180a9824cac3)

- Let us now look at how we create a replication controller.
- As with the previous lecture, we start by creating a replication controller definition file.
- We will name it rc dash definition dot yaml.
- As with any Kubernetes definition file, we have four sections the API version, kind, metadata and spec.
- The API version is specific to what we are creating.
- In this case, the Replication controller is supported in Kubernetes API version V1.
- So we will set it as V1, the kind, as we know is a replication controller.
- Under metadata, we will add a name and we will call it my AB dash RC, and we will also add a few labels, app and type and assign values to them.
- So far it has been very similar to how we created a pod in the previous section.
- The next is the most crucial part of the definition file and that is the specification written as spec.
- For any Kubernetes definition file The spec section defines what's inside the object we are creating.
- In this case, we note that the replication controller creates multiple instances of a part. But what part?
- We create a template section under spec to provide a pod template to be used by the replication controller to create replicas.
- Now, how do we define the pod template? It's not that hard because we have already done that in the previous exercise. Remember, we created a pod 
  definition file in the previous exercise. We could reuse the contents of the file to populate the template section. Move all the contents of the pod 
  definition file into the template section of the replication controller, except for the first few lines which are API version and kind.
- Remember, whatever we move must be under the template section, meaning they should be intended to the right and have more spaces before them than the 
  template line itself. They should be children of the template section.
- Looking at our file now, we now have two metadata sections. One is for the replication controller and another for the pod. And we have two spec 
  sections, one for each.
- We have nested two definition files together, the replication controller being the parent and the pod the definition being the child.
- Now there is something still missing. We haven't mentioned how many replicas we need in the replication controller for that.
- Add another property to the spec called replicas and input the number of replicas you need under it.
- Remember that the template and replicas are direct children of spec sections, so they are siblings and must be on the same vertical line, which means 
  having an equal number of spaces before them.
- Once the file is ready, run the 'kubectl create' command and input the file using the dash F parameter.
- The replication controller is created. When the replication controller is created, it first creates the part using the part definition template as many 
  as required, which is three In this case, to view the list of created replication controllers, run the 'kubectl get replicationController' command and you will see the replication controller listed.

- We can also see the desired number of replicas or pods, the current number of replicas, and how many of them are ready in the output.
- If you would like to see the pods that were created by the replication controller, run the 'kubectl get Pods' command and you will see three pods running.
- Note that all of them are starting with the name of the replication controller, which is my AB dash
- RC, indicating that they are all created automatically by the replication controller.

### Replicaset Controller
![replicaset](https://github.com/007chiragshah/Kubernetes/assets/131476637/921cd25e-dd6c-4cf0-adf0-01a21f3d2bb3)

- It is very similar to a replication controller as usual.
- First we have API version kind metadata and spec. The API version though is a bit different.
- It is apps/v1, which is different from what we had before for application controller, which was just v1.
- If you get this wrong, you are likely to get an error that would say no match for kind replica set because the specified Kubernetes API  
  version has no support for replica set.
- The kind would be replica set and we add name and labels in the metadata.
- The specification section looks very similar to a replication controller.
- It has a template section where we provide pod definition as before and we have a number of replicas which is set to three.
- However, there is one major difference between replication controller and replica set. Replica set requires a selector definition.
- The selector section helps the replica set identify what pods fall under it.
- But why would you have to specify what parts fall under it if you have provided the contents of the definition file itself in the template?
- It's because replica set can also manage pods that were not created as pods of the replica set creation. Say for example, the reports 
  created before the creation of the replica set that match labels specified in the selector.
- The replica set will also take those pods into consideration when creating the replicas.
- But before we get into that, I would like to mention that the selector is one of the major differences between replication controller and 
  replica set.
- The selector is not a required field in case of a replication controller, but it is still available when you skip it, as we did in the 
  previous slide.
- It assumes it to be the same as the labels provided in the pods definition file.
- In case of replica set, a user input is required for this property and it has to be written in the form of match labels as shown here.
- The match labels selector simply matches the labels specified under it to the labels on the pod.
- The replica set selector also provides many other options for matching labels that were not available in a replication controller.
- And as always, to create a replica set, run the cube CTL, create command providing the definition file as input and to see the created   
  replicas run the 'kubectl get replicaset' command to get list of pods.
- Simply run the 'kubectl get pods' command.

### Labels and Selectors
![Labels_Selector](https://github.com/007chiragshah/Kubernetes/assets/131476637/1b70f824-0ce7-42b6-914a-ef830ab6cba4)

- Let us look at a simple scenario.
- Say we deployed three instances of our front end web application as three parts.
- We would like to create a replication controller or replica set to ensure that we have three active Pods at any time. And yes, that is one 
  of the use case of replica sets.
- You can use it to monitor existing Pods if you have them already created as it is in this example.
- In case they were not created, the replica set will create them for you.
- The role of the replica set is to monitor the pods and if any of them were to fail deploy new ones.
- The replica set is in fact a process that monitors the Pods.
- Now how does the replica set know what Pods to monitor? There could be hundreds of other parts in the cluster running different applications
- This is where labeling our pods during creation comes in handy. We could now provide these labels as a filter for replica set.
- Under the selector section we use the match labels filter and provide the same label that we used while creating the pods.
- This way the replica set knows which pods to monitor.
- The same concept of labels and selectors is used in many other places throughout Kubernetes.
- Now, let me ask you a question along the same lines in the replica set specification section.
- We learned that there are three sections template replicas and the selector, we need three replicas and we have updated our selector based 
  on our discussion in the previous slide.
- Say, for instance, we have the same scenario as in the previous slide where we have three existing Pods that were created already and we 
  need to create a replica set to monitor the parts to ensure there are a minimum of three running at all times when the replication 
  controller is created.
- It is not going to deploy a new instance of POD as three of them with matching labels are already created.
- In that case, do we really need to provide a template section in the replica set specification since we are not expecting the replica set to 
  create a new pod on deployment? Yes, we do.
- Because in case one of the paths were to fail in the future, the replica set needs to create a new one to maintain the desired number of 
  pods. And for the replica set to create a new pod, the template definition section is required.

### Scale
![Scale](https://github.com/007chiragshah/Kubernetes/assets/131476637/c937ed5c-1b68-4c23-9bee-2a36a450a3d8)

- Let's now look at how we scale the replica set.
- Say we started with three replicas and the future. We decided to scale to six.
- How do we update our replica set to scale to six replicas? Well, there are multiple ways to do it.
  1. Update the number of replicas in the definition file to six.
     Then run the 'kubectl replace -f replicaset_filename.yaml' command and that will update the replica set to have six replicas.
  2. Run the 'kubectl scale --replicas=6 -f replicaset_filename.yaml' command. Use the replicas parameter to provide the new number of 
     replicas and specify the same file as input.
  3. Run the 'kubectl scale --replicas=6 replicaset myapp-replicaset' You may either input the definition file or provide the replica set name
     in the type name format.
- However, remember that using the file name as input will not result in the number of replicas being updated automatically in the file.
- In other words, the number of replicas in the replica set definition file will still be three, even though you scaled your replica set to
  have six replicas using the cube control scale command and the file as input.
- There are also options available for automatically scaling the replica set based on load, but that is an advanced topic and we will discuss 
  it at a later time.

***
## Deployments
![Deployment](https://github.com/007chiragshah/Kubernetes/assets/131476637/6622617c-f7c2-4554-a07a-4dfb4b64e698)

- we will discuss about Kubernetes deployments. For a minute, let us forget about pods and replica sets and other Kubernetes concepts and talk 
  about how you might want to deploy your application in a production environment.
- Say for example you have a web server that needs to be deployed in a production environment.
- You need not one but many such instances of the web server running. For obvious reasons.
- Secondly, whenever newer versions of application builds become available on the docker registry, you would like to upgrade your docker 
  instances seamlessly.
- However, when you upgrade your instances you do not want to upgrade all of them at once as we just did.
- This may impact users accessing your applications so you might want to upgrade them one after the other and that kind of upgrade is known as 
  rolling updates.
- Suppose one of the upgrades you performed resulted in an unexpected error and you're asked to undo the recent change, you would like to be 
  able to roll back the changes that were recently carried out.
- Finally say for example you would like to make multiple changes to your environment such as upgrading the underlying Web Server versions as
  well as scaling your environment and also modifying the resource allocations etc.
- You do not want to apply each change immediately after the command is run, instead you like to apply a pause to your environment, make the 
  changes and then resumes so that all the changes are rolled out together.
- All of these capabilities are available with the Kubernetes deployments. So far in this course. We discussed about pods which deploy single 
  instances of our application such as the web application. in this case. Each container is encapsulated in pods.
- Multiple such pods are deployed using replication controllers or replica sets and then comes deployment which is a Kubernetes object that 
  comes higher in the hierarchy, the deployment provides us with the capability to upgrade the underlying instances seamlessly using rolling 
  updates.
- Undo changes and pause and resume changes as required.

### How to create deployment?
![deployement_create](https://github.com/007chiragshah/Kubernetes/assets/131476637/ac87b140-e9f0-4108-8c23-ff6533c2f3cc)

- As with the previous components we first create the deployment definition file, the contents of the deployment definition file are exactly 
  similar to the replica set definition file, except for the kind which is now going to be deployment.
- If we walk through the contents of the file it has an API version which is apps/v1, metadata which has a name and labels and a spec that has 
  a template, replicas and selector.
- The template has a pod definition inside it once the file is ready run the 'kubectl create' command and specify the deployment definition 
  file. Then run the 'kubectl get deployments' command to see the newly created deployment. 
- The deployment automatically creates a replica set.
- So if you run the 'kubectl get replica set' command you will be able to see a new replica set in the name of the deployment.
- The replica sets ultimately create pods. So if you run the kubectl get pods command.
- You will be able to see the pod with the name of the deployment and the replica set so far there hasn't been much of a difference between 
  replica set and deployments, except for the fact that deployment created a new Kubernetes object called deployments.
- We will see how to take advantage of the deployment using the use cases we discussed in the previous slide in the upcoming lectures.
- And one more note before we end this lecture to see all the created objects at once run the 'kubectl get all' command and in this case we 
  can see that the deployment was created and then we have the replica set followed by three parts that were created as part of the 
  deployment.

### Deployments - Update and Rollback
![deployment_rollout](https://github.com/007chiragshah/Kubernetes/assets/131476637/2cb67aeb-9193-4733-ab63-a73ae741b8c9)

- Before we look at how we upgrade our application, let's try to understand rollout and versioning in a deployment.
- When you first create a deployment, it triggers a rollout, a new rollout creates a new deployment revision. Let's call it revision one.
- In the future when the application is upgraded, meaning when the container version is updated to a new one, a new rollout is triggered and a 
  new deployment revision is created named Revision two.
- This helps us keep track of the changes made to our deployment and enables us to roll back to a previous version of deployment if necessary.
- You can see the status of your rollout by running the command 'kubectl rollout status deployment/deployment_name'.
- To see the revisions and history of rollout run, the 'kubectl rollout history deployment/deployment_name'.
- And this will show you the revisions and history of our deployment.

### Deployment Strategies
![deployment_stratagy](https://github.com/007chiragshah/Kubernetes/assets/131476637/90ae155d-46fe-48e9-ae60-bdf4ba6c0d06)

- There are two types of deployment strategies: 1. Recreate Strategy, and 2. Rolling Update Strategy
  1. Recreate Strategy:
     - Say, for example, you have five replicas of your web application instance deployed.
     - So in this way to upgrade these to a newer version is to destroy all of these and then create newer versions of application instances, 
       meaning first destroy the five running instances, and then deploy five new instances of the new application version.
     - The problem with this, as you can imagine, is that during the period after the older versions are down and before any newer version is 
       up, the application is down and inaccessible to users.
     - This strategy is known as the recreate strategy and thankfully this is not the default deployment strategy.

  2. Rolling Update Strategy:
     - In this strategy is where we do not destroy all of them at once.
     - Instead, we take down the older version and bring up a newer version one by one.
     - This way the application never goes down and the upgrade is seamless.
     - Remember, if you do not specify a strategy while creating the deployment, it will assume it to be rolling Update.
     - In other words, rolling update is the default deployment strategy.

### How to update deployment?
![deployment_update](https://github.com/007chiragshah/Kubernetes/assets/131476637/a032c24c-0f85-4c72-afd3-e24af7f53be0)

- How exactly do you update your deployment?
- When I say update, it could be different things, such as updating your application version by updating the version of Docker containers 
 used, updating their labels or updating the number of replicas, etc.
- Since we already have a deployment definition file, it is easy for us to modify this file once we make the necessary changes.
- We run the 'Kubectl apply' command to apply the changes.
- A new rollout is triggered and a new revision of the deployment is created.
- But there is another way to do the same thing. You could use the 
  'Kubectl set image deployment/deployment_name \pod-container_name=new_image_name' command to update the image of your application.
- But remember, doing it this way will result in the deployment definition file having a different configuration.
- So you must be careful when using the same definition file to make changes in the future.

### Difference between Recreate and Rolling Update
![difference](https://github.com/007chiragshah/Kubernetes/assets/131476637/4ab0de98-7a4a-417d-998a-ba4a6e0c48ec)

- The difference between the recreate and rolling update strategies can also be seen when you view the deployments in detail Run the command 
  'kubectl describe deployment' command to see the detailed information regarding the deployments.
- You will notice when the recreate strategy was used, the events indicate that the old replica set was scaled down to zero first and then the 
  new replica set scaled up to five.
- However, when the rolling update strategy was used, the old replica set was scaled down one at a time, simultaneously scaling up the new 
  replica set one at a time.

### Upgrades
![Upgrades](https://github.com/007chiragshah/Kubernetes/assets/131476637/5bc90835-1827-40b7-9eb9-6653995bf721)

- Let's look at how a deployment performs an upgrade under the hood.
- When a new deployment is created, say, to deploy five replicas, it first creates a replica set automatically, which in turn creates the 
  number of pods required to meet the number of replicas.
- When you upgrade your application, as we saw in the previous slide, the Kubernetes deployment object creates a new replica set.
- Under the hood and starts deploying the containers there at the same time taking down the pods in the old replica set following a rolling 
  update strategy.
- This can be seen when you try to list the replica sets using the 'kubectl get replicasets' command.
- Here we see the old replica set with zero pods and the new replica set with five pods.

### Rollback
![rollback](https://github.com/007chiragshah/Kubernetes/assets/131476637/321ad67b-cb48-4587-bcd3-49b64e098f58)

- Say, for instance, once you upgrade your application, you realize something isn't very right.
- Something's wrong with the new version of build you use to upgrade. So you would like to roll back your update.
- Kubernetes deployments allow you to roll back to a previous revision to undo a change.
- Run the 'Kubectl, roll out, undo command followed by the name of the deployment.
- The deployment will then destroy the pods in the new replica set and bring the older ones up in the old replica set and your application is 
  back to its older format.
- When you compare the output of the 'kubectl get replicasets' command before and after the rollback, you will be able to notice this 
  difference before the rollback.
- The first replica set had zero pods and new replica set had five pods and this is reversed after the rollback is finished.

***
# Networking in Kubernetes
![kubernetes_network](https://github.com/007chiragshah/Kubernetes/assets/131476637/eb574e91-9796-462c-b06f-0dddf8bfd4d4)

- Let us look at the very basics of networking in Kubernetes. We will start with a single node, Kubernetes cluster.
- The node has an IP address, Say it is 192.168.1.2
- In this case, this is the IP address we use to access the Kubernetes node, SSH into it, etc..
- On a side note, remember, if you're using a mini cube setup, then I'm talking about the IP address of the mini cube virtual machine inside 
  your hypervisor.
- Your laptop may be having a different IP like one 182.168.1.10
- So it's important to understand how your VMs are set up. So on the single node Kubernetes cluster, we have created a single pod.
- As you know, a pod hosts a container, unlike in the Docker world where an IP address is always assigned to a Docker container.
- In the Kubernetes world, the IP address is assigned to a pod. Each pod in the Kubernetes gets its own internal IP address.
- In this case, it's in the range ten point to 44 series, and the IP assigned to the pod is 10.240.0.2.
- So how is it getting this IP address? When Kubernetes is initially configured?
- We create an internal private network with the address 10.244.0.0 and all the ports are attached to it.
- When you deploy multiple pods, they all get a separate IP assigned from this network.
- The pods can communicate to each other through this IP, but accessing the other parts using this internal IP address may not be a good idea 
  as it's subject to change.
- When ports are recreated, we will see better ways to establish communication between ports in a while.
- For now, it's important to understand how the internal networking works in Kubernetes.
- So it's all easy and simple to understand when it comes to networking on a single node.

### Cluster Networking
![cluster_networking](https://github.com/007chiragshah/Kubernetes/assets/131476637/ccf2652f-855d-4635-bf37-999c010a1c18)

- But how does it work when you have multiple nodes in your cluster?
- In this case, we have two nodes running Kubernetes and they have IP addresses 192.168.1.2 and 1.3 assigned to them.
- Note that they are not part of the cluster yet.
- Each of them has a single part deployed as discussed in the previous slide.
- These parts are attached to an internal network and they have their own IP addresses assigned.
- However, if you look at the internal network addresses, you can see that they are the same.
- The two networks have an address 10.244.0.0 and the paths deployed have the same address.
- This is not going to work well When the nodes are part of the same cluster, the parts have the same IP addresses assigned to them, and that 
  will lead to IP conflicts in the network.
- Now, that's one problem. When a Kubernetes cluster is set up, Kubernetes does not automatically set up any kind of networkingto handle these 
  issues.
- As a matter of fact, Kubernetes expects us to set up networking to meet certain fundamental requirements.
- Some of these are that all the containers or pods in a Kubernetes cluster must be able to communicate with one another without having to 
  configure Nat.
- All nodes must be able to communicate with containers and all containers must be able to communicate with the nodes in the cluster.
- Kubernetes expects us to set up a networking solution that meets these criteria.
- Fortunately, we don't have to set it up all on our own as there are multiple pre-built solutions available.
- Some of them are the Cisco ACI networks psyllium, big cloud, fabric, flannel, VMware and Zest and Calico, depending on the platform you're 
  deploying your Kubernetes cluster on.
- You may use one of these solutions.
- For example, if you were setting up a Kubernetes cluster from scratch on your own systems.
- You may use any of the solutions like calico or flannel, etc. If you were deploying on a VMware environment, NSX t may be a good option.
- If you look at the play with Kids Labs, they use Wi-Fi Net as their networking solution.
- So back to our cluster with the custom networking either flannel or calico set up.
- It now manages the networks and IPS in my notes and assigns a different network address for each network in the node.
- This creates a virtual network of all pods and nodes where they are all assigned a unique IP address and by using simple routing techniques, 
  the cluster networking enables communication between the different pods or nodes to meet the networking requirements of Kubernetes.
- Thus, all the pods now can communicate to each other using the assigned IP address.

![networking](https://github.com/007chiragshah/Kubernetes/assets/131476637/a35fdd60-4530-4de3-b560-c37dcf93d07e)

***
# Services
![services](https://github.com/007chiragshah/Kubernetes/assets/131476637/1f94a615-d8e4-4f79-81d0-a4087dacf269)

- Kubernetes services enable communication between various components within and outside of the application.
- Kubernetes Services helps us connect applications together with other applications or users.
- For example, our application has groups of parts running various sections, such as a group for serving a front end load to users and other group for 
  running back end processes, and a third group connecting to an external data source.
- It is services that enable connectivity between these groups of parts.
- Services enable the front end application to be made available to end users.
- It helps communication between back end and front end parts and helps in establishing connectivity to an external data source.
- Let's take a look at one use case of services.
- So far. We talked about how pods communicate with each other through internal networking.
- Let's look at some other aspects of networking in this lecture.
- Let's start with external communication.
- So we deployed our pod, having a web application running on it.
- How do we, as an external user access the web page? First of all, let's look at the existing setup.
- The Kubernetes node has an IP address, and that is 192.168.1.2, My laptop is on the same network as well, so it has an IP address 192.168.1.10
- The internal pod network is in the range 10.244.0.0 and the port has an IP 10.244.0.2.
= Clearly I cannot ping or access the port at address 10.244.0.2 as it's in a separate network. So what are the options to see the web page?
- First, if we were to search into the Kubernetes node at one 92.1, 68 .1.2 from the node, we would be able to access the pod's web page by doing a curl.
  Or if the node has a die, we would fire up a browser and see the web page in a browser following the address http://10.244.0.2 but this is from inside
  the Kubernetes node, and that's not what I really want.
- I want to be able to access the web server from my own laptop without having to switch into the node and simply by accessing the IP of the Kubernetes 
  node. So we need something in the middle to help us map requests to the node from our laptop through the node to the pod running the web container.
- This is where the Kubernetes service comes into play.

![service_example](https://github.com/007chiragshah/Kubernetes/assets/131476637/abba3a60-55e2-42f8-8f7d-98a0b86e5586)

- The Kubernetes service is an object, just like parts replica set or deployments that we worked with before.
- One of its use cases is to listen to a port on the node and forward requests on that port to a port on the port running the web application.
- This type of service is known as a node port service because the service listens to a port on the node and forward requests to the port.
- There are other kinds of services available which we will now discuss. The first one is what we discussed already.

## Service Types
![service_types](https://github.com/007chiragshah/Kubernetes/assets/131476637/f924b3d7-dbd9-44da-9013-c9641964e4e2)

- There are 3 types of services: 
  1. Node port: where the service makes an internal port accessible on a port on the node.
  2. cluster IP: in this case, the service creates a virtual IP inside the cluster to enable communication between different services, such as a set of
                 front and servers to a set of backend servers.
  3. load balancer: where it provisions a load balancer for our application in supported cloud providers. A good example of that would be to distribute
                    load across the different web servers in your frontend tier.

### NodePort Service
![node-port-service](https://github.com/007chiragshah/Kubernetes/assets/131476637/6bfd92c8-5ba5-457c-866b-097e1d3be8b0)

- Getting back to Node port, a few slides back we discussed about external access to the application. We said that a service can help us by mapping a 
  port on the node to a port on the pod.
- Let's take a closer look at the service. If you look at it, there are three ports involved.
- The port on the pod where the actual web server is running is 80 and it is referred to as the target port, because that is where the service forwards.
- The request to the second port is the port on the service itself. It is simply referred to as the port.
- Remember, these terms are from the viewpoint of the service.
- The service is in fact like a virtual server inside the node, inside the cluster, it has its own IP address, and that IP address is called the cluster 
  IP of the service. And finally, we have the port on the node itself, which we use to access the web server externally, and that is known as the node 
  port.
- As you can see, it is set to 30008, That is because node ports can only be in a valid range, which by default is from 30000 to 32767.
- Let's now look at how to create the service, just like how we created a deployment replica set or pod in the past.

- How to create service?
  ![node_port_creation](https://github.com/007chiragshah/Kubernetes/assets/131476637/d3a6afce-5a7d-4a6b-88a7-f01557995d60)

  - Let's now look at how to create the service, just like how we created a deployment replica set or pod in the past.
  - We will use a definition file to create a service. The high level structure of the file remains the same as before.
  - We have the API version, kind metadata and spec sections.
  - The API version is going to be v1.
  - The kind is, of course, service.
  - The metadata will have a name and that will be the name of the service. It can have labels, but we don't need that for now.
  - Next we have spec and as always, this is the most crucial part of the file as this is where we will be defining the actual services and this is the 
    part of a definition file that differs between different objects.
  - In the spec section of a service, we have type and ports.
  - The type refers to the type of service we are creating. As discussed before, it could be cluster IP, node, port or load balancer.
  - In this case, since we are creating a node port, we will set it as node port.
  - The next part of the spec is ports. This is where we input information regarding what we discussed earlier.
  - The first type of port is the target port, which we will set to 80.
  - The next one is simply port, which is the port on the service object, and we will set that to 80 as well.
  - The third is node port, which we will set to 30,008 or any number in the valid range.
  - Remember that out of these the only mandatory field is port.
  - If you don't provide a target port, it is assumed to be the same as port and if you don't provide a known port, a free port in the valid range 
    between 30,030 2000 767 is automatically allocated.
  - Also note that ports is an array, so note the dash under the port section that indicates the first element in the array.
  - You can have multiple such port mappings within a single service. So we have all the information in, but something is really missing.
  - There is nothing here in the definition file that connects the service to the pod.
  - We have simply specified the target port, but we didn't mention the target port on which pod.
  - There could be hundreds of other pods with web services running on port 80. So how do we do that?
  - As we did with the replica sets previously and a technique that you will see very often in Kubernetes. We will use labels and selectors to link these 
    together.
  - We know that the pod was created with a label. We need to bring that label into the service definition file.
  - So we have a new property in the spec section and that is called selector, just like in the replica set and deployment definition files under the 
    selector provide a list of labels to identify the pod.
  - For this, Refer to the pod definition file used to create the pod. Pull the labels from the pod definition file and place it under the selector 
    section. This links the service to the pod.
  - Once done, create the service using the 'kubectl Create' command and input the service definition file and there you have the service created to see 
   the created service run the 'kubectl get services' command that lists the service, the cluster IP and the mapped ports.
 - The type is node port as we created and the port on the node is set to 30008 because that's the port that we specified in the definition file.
 - We can now use this port to access the web service using curl or a web browser. So curl http://192.168.1.2:30008, which is the IP of the node and then 
   use the port 30008 to access the web server.
 - So far, we talked about a service mapped to a single pod, but that's not the case all the time.

- What do you do when you have multiple pods? In the production environment, you have multiple instances of your web application running for high
  availability and load balancing purposes.

![Multi_node](https://github.com/007chiragshah/Kubernetes/assets/131476637/39c0e4d0-2d43-4f6b-97e7-bd3353a81c77)

- In this case, we have multiple similar pods running our web application. They all have the same labels with a key app and set to a value of my app.
- The same label is used as a selector during the creation of the service.
- So when the service is created, it looks for a matching pod with the label and finds three of them.
- The service then automatically selects all the three pods as endpoints to forward the external request coming from the user.
- You don't have to do any additional configuration to make this happen and if you're wondering what algorithm it uses to balance the load across the 
  three different parts, it uses a random algorithm.
- Thus the service acts as a built in load balancer to distribute load across different parts.
- And finally, let's look at what happens when the parts are distributed across multiple nodes.
- In this case, we have the web application on part on separate nodes in the cluster.
- When we create a service without us having to do any additional configuration, Kubernetes automatically creates a service that spans across all the 
  nodes in the cluster and maps the target port to the same node port on all the nodes in the cluster.
- This way you can access your application using the IP of any node in the cluster and using the same port number, which in this case is 30,008.
- As you can see, using the IP of any of these nodes and I'm trying to curl to the same port and the
- same port is made available on all the nodes part of the cluster.
- To summarize in any case, whether it be a single port on a single node, multiple parts on a single node or multiple pods on multiple nodes, the service 
  is created exactly the same without you having to do any additional steps during the service creation.
- When pods are removed or added, the service is automatically updated, making it highly flexible and adaptive.
- Once created, you won't typically have to make any additional configuration changes.

### ClusterIP Service
![cluster_IP_service](https://github.com/007chiragshah/Kubernetes/assets/131476637/0b28c626-03b0-4df2-8f2c-e85da1d696fd)

- A full stack web application typically has different kinds of parts hosting different parts of an application.
- You may have a number of parts running a frontend web server, another set of parts running a backend server, a set of parts running a key    
  value store like Redis and another set of parts maybe running a persistent database like my SQL.
- The Web frontend server needs to communicate to the backend servers and the backend servers need to communicate to the database as well as 
  the ready services, etc.
- So what is the right way to establish connectivity between these services or tiers of my application?
- The pods all have an IP address assigned to them, as we can see on the screen. But these IPS, as we know, are not static.
- These pods can go down any time and new pods are created all the time and so you cannot rely on these IP addresses for internal 
  communication between the application.
- Also, what if the first front end pod at 10.244.0.3 need to connect to a backend service?
- Which of the three would it go to and who makes that decision?
- A Kubernetes service can help us group the pods together and provide a single interface to access the pods in a group.
- For example, a service created for the back end pods will help group all the back end pods together and provide a single interface for other 
  pods to access this service.
- The requests are forwarded to one of the pods under the service randomly.
- Similarly, create additional services for Redis and allow the back end pods to access the ready systems through the service.
- This enables us to easily and effectively deploy a microservices based application on Kubernetes cluster.
- Each layer can now scale or move as required without impacting communication between the various services.
- Each service gets an IP and name assigned to it inside the cluster, and that is the name that should be used by other paths to access the 
  service.
- This type of service is known as cluster IP.

- How to create service?
   ![cluster_IP_Creation](https://github.com/007chiragshah/Kubernetes/assets/131476637/6cbfa805-bbbc-4bb8-b925-49c8134768a5)

  - To create such a service, as always, use a definition file in the service definition file.
  - First, use the default template which has API version kind metadata and spec.
  - The API version is V, one kind is service and we will give a name to our service.
  - We will call it back end under specification.
  - We have type and ports. The type is cluster IP. In fact, cluster IP is the default type, So even if you didn't specify it, it will 
    automatically assume the type to be cluster IP under port.
  - We have a target port and port. The target port is the port where the back end is exposed, which in this case is 80, and the port is where 
    the service is exposed, which is 80 as well.
  - To link the service to a set of ports we use selector.
  - We will refer to the port definition file and copy the labels from it and move it under selector and that should be it.
  - We can now create the service using the 'kubectl create' command and then check its status using the 'kubectl get services' command.
  - The service can be accessed by other pods using the cluster IP or the service name.

### Load Balancer 
![Load_Balancer](https://github.com/007chiragshah/Kubernetes/assets/131476637/2c91382f-c125-40eb-8934-5a3dffecd34a)

- Let us now look at another type of service known as the load balancer type.
- So we have seen the node port service that helps us make an external facing application available on a port on the worker nodes.
- So let's turn our focus to the front end applications, which are the voting app and the result app.
- Now we know that these pods are hosted on the worker nodes in a cluster.
- So let's say we have a four node cluster and to make the applications accessible to external users, we create the services of type node 
  port.
- Now the services with type node port help in receiving traffic on the ports, on the nodes and routing the traffic to the respective pods.
- But what URL would you give your end users to access the applications?
- You could access any of these two applications using IP of any of the nodes and the high port. The service is exposed on.
- So that would be for IP and port combinations for the voting app and for IP and port combination for the result app.
- So note that even if your ports are only hosted on two of the nodes, they will still be accessible on the IP Of all the nodes in the 
  cluster, say the parts for the voting app are only deployed on the nodes with IP 70 and 71.
- They would still be accessible on the ports of all the nodes in the cluster.
- So that's how a service is configured.
- So you would share these URLs to your users to access the application, but that's not what the end users want.
- They need a single URL like example, voting ABC.com or the example result ABC.com to access the application. So how do you achieve that?
- Now, one way to achieve this is to create a new VM for load balancer purpose and install and configure a suitable load balancer on it like 
  proxy or nginx, etc. Then configure the load balancer to root traffic to the underlying nodes.
- Now setting all of that external load balancing and then maintaining and managing that can be a tedious task.
- However, if we were on a supported cloud platform like Google Cloud or AWS or Azure, I could leverage the native load balancer of that cloud 
  platform.
- Kubernetes has support for integrating with the native load balancers of certain cloud providers and configuring and configuring that for 
  us.
- So all you need to do is set the service type for the front end services to load balancer instead of node port.
- Now remember that this only works with supported cloud platforms, So GCP, AWS and Azure are definitely supported.
- So if you set the type of service to load balancer.
- In an unsupportive environment like VirtualBox or any other environments, then it would have the same effect as setting it to node port, 
  where the services are exposed on a high end port on the nodes there.
- It just won't do any kind of external load balancer configuration.
- So later on, when we walk through the demos of deploying our application on cloud platforms, we will see this in action.

- How to create the service?
   ![Load_Balancer_service](https://github.com/007chiragshah/Kubernetes/assets/131476637/ffdbfead-3f3b-4340-8dfa-5ee408bbc738)

  - It is the same as node-port service just change the type to LoadBalancer.
  - In depth we will see in later videos.

***
# Microservices Architecture
## Microservices Application
![sample_webapp](https://github.com/007chiragshah/Kubernetes/assets/131476637/63c54526-2c8b-4182-8f73-1bbe3ab145e6)

- In this lecture we will try and understand microservices architecture using a simple web application.
- We will then try and deploy this web application on multiple different Kubernetes platforms, such as Google Cloud Platform.
- I'm going to use a simple application developed by Docker to demonstrate the various features available in running and application stack on 
  Docker.
- So let's first get familiarized with the application because we will be working with the same application in different sections through the 
  rest of this course.
- This is a sample voting application which provides an interface for a user to vote and another interface to show the results.
- The application consists of various components such as the voting app, which is a web application developed in Python to provide the user 
  with an interface to choose between two options a cat and a dog.
- When you make a selection, the vote is stored in Redis.
- For those of you who are new to read, this read is in this case serves as a database in memory.
- This vote is then processed by the worker, which is an application written in dot net.
- The worker application takes the new vote and updates the persistent database, which is a PostgreSQL.
- In our case, the PostgreSQL simply has a table with a number of votes for each category cats and dogs.
- In this case, it increments the number of votes for cats as our vote was for cats.
- Finally, the result of the vote is displayed in a web interface, which is another web application developed in Node.js.
- This resulting application rates the count of votes from the Postgres SQL database and displays it to the user.
- So that is the architecture and data flow of this sample voting application stack.
- As you can see, this sample application is built with a combination of different services, different development tools and multiple 
  different development platforms such as Python, Node.js, dot, net, etc..
- This sample application will be used to showcase how easy it is to set up an entire application stack consisting of diverse components in 
  Docker.

### How to put all together with docker
![sample_webapp](https://github.com/007chiragshah/Kubernetes/assets/131476637/66f3c47a-42d0-4a9d-90c1-2c3c73a451d4)

- Let us assume that all images of applications are already built and are available on Docker Repository.
- Let us start with the data layer.
- First, we run the Docker run command to start an instance of Redis.
- By running the 'docker run -d --name=redis redis' command, We will add the dash parameter to run this container in the background and we 
  will also name the container redis.
- Now naming the containers is important. Why is that important? Hold that thought. We will come to that in a bit.
- Next we will deploy the PostgreSQL database by running the docker run -d --name=db postgres:9.4' Command. This time too We will add the 
  -d option to run this in the background and name this container db for database.
- Next, we will start with the application services.
- We will deploy a front end app for voting interface by running an instance of voting app image.
- Run the 'docker run -d --name=vote -p 5000:80 voting-app' command and name the instance vote Since this is a web server, it has a web UI 
  instance running on Port 80. We will publish that port to 5000 on the host system so we can access it from a browser.
- Next, we will deploy the results web application that shows the results to the user.
- For this, we deploy a container using 'docker run -d --name=result -p 5001:80 result-app' command the results app image and publish port 80 
  to port 5001 on the host 'docker run -d --name=result -p5001:80 result-app.
- This way we can access the web UI of the resulting app on a browser. Finally, we deploy the worker by running an instance of the worker 
  image with 'docker run -d --name=worker worker' command.
- Now this is all good and we can see that all the instances are running on the host. But there is some problem. It just does not seem to 
  work.

![webapp_error](https://github.com/007chiragshah/Kubernetes/assets/131476637/1e831f3c-a4ad-4572-a101-79a729bdd84e)

- The problem is that we have successfully run all the different containers, but we haven't actually linked them together.
- As in, we haven't told the voting web application to use this particular reddest instance. There could be multiple red instances running.
- We haven't told the worker and the resulting app to use this particular PostgreSQL database that we ran. So how do we do that?
- That is where we use links. Link is a command line option which can be used to link to containers together.

![webapp_link](https://github.com/007chiragshah/Kubernetes/assets/131476637/6eae37e7-e952-4d07-a120-4d8508996b15)

- For example, the voting app web service is dependent on the reader service when the web server starts.
- As you can see in this piece of code on the web server.
- It looks for a ready service running on host Redis, but the voting app container cannot resolve a host by the name Redis.
- To make the voting app aware of the list service.
- We add a link option while running the voting app container to link it to the red disk container, adding a dash dash link option to the 
  Docker run command and specifying the name of the red container, which is which in this case is Redis, followed by a colon and the name of 
  the host that the voting app is looking for, which is also read this in this case.
- Remember that this is why we named the container when we ran it the first time so we could use its name while creating a link.
- What this is in fact doing is it creates an entry into the Etsy host file on the voting app container, adding an entry with the host name.
- Read this with the internal IP of the red disk container.
- Similarly, we add a link for the result app to communicate with the database by adding a link option to refer the database by the name DB.
- As you can see in this source code of the application, it makes an attempt to connect to a Postgres database on host DB.
- Finally, the worker application requires access to both the red list as well as the Postgres database.
- So we add two links to the worker application, one link to link the list and the other link to link PostgreSQL database.
- Note that using links this way is deprecated and the support may be removed in future in Docker.
- This is because, as we will see in some time, advanced and newer concepts in Docker Swarm and networking
- supports better ways of achieving what we just did here with links. But I wanted to mention that anyway.
- So you learn the concept from the very basics.

***
## Microservices Application on Kubernetes
![microservice_kubernetes](https://github.com/007chiragshah/Kubernetes/assets/131476637/fe8d0b52-1b00-400f-aafb-5cd2cd1b14d1)

- So it's important to have a clear idea of what we are trying to achieve and plan accordingly before we get started.
- So we already know how the application works and it's a good idea to write down what we plan to do.
- So our goal is to deploy these containers, these applications as containers on a Kubernetes cluster, and then enable connectivity between 
  the containers so that the applications can access each other and  the databases and then enable external access for the external facing 
  applications which are the voting and the result app so that the users can access the web browser.
- So how do we go about this?
- Now we know that we cannot deploy containers directly on Kubernetes.
- We learned that the smallest object that we can create on a Kubernetes cluster is a pod.
- So we must first deploy these applications as a pod on our Kubernetes cluster. Or we could deploy them as replica assets or deployments as 
  we have seen through throughout this course but at first, for the sake of simplicity, we will stick to pods in this lecture, and later we 
  will see how to easily convert that to a deployment.
- So once the pods are deployed, the next step is to enable connectivity between the services.
- So it's important to know what the connectivity requirements are.
- So we must be very clear about what application requires access to what services.
- We know that the redis database is accessed by the voting app and the worker app.
- The voting app saves the vote to the Redis database, and the worker app reads the vote from the Redit database.
- We know that the PostgreSQL database is accessed by the Worker app to update it with the total count of votes, and it's also accessed by the 
  result app to read the total count of votes to be displayed in the resulting web page in the browser.
- So we know that the voting app is accessed by the external users, the voters, and the result app is also accessed by the external users to 
  view the results.
- So most of the components are being accessed by another component except for the worker app so Note that the worker app is not being  
  accessed by anyone.
- You can see arrows going into all of these components, but there are no arrows going into worker, which means none of the other components 
  or external users are accessing the worker app.
- The worker app simply reads the count of votes from the database and then updates the total count of votes on the PostgreSQL database.
- So none of the other components nor the external users ever access the worker app.
- Now, while the voting app has a Python web server that listens on Port 80 and the result app also has a Nodejs based server that listens on 
  Port 80, and the Red is database has a service that listens on Port 6379 and the PostgreSQL database has a service that listens on Port 
  5432.
- The worker app has no service because it's just a worker and it's not accessed by any other service or external users. So keep that in mind.
- So how do you make one component accessible by another? Say, for example, how do you make the Redis database accessible by the voting 
  app? Should the voting app use the IP address of the redid? Perhaps no, because that can change. 
- The IP of the port can change if the port restarts and you may also run into issues when you try to scale your applications in the future, 
  the right way to do it is to use a service.
- Now we learned that a service can be used to expose an application to other applications or users for external access.
- So we will create a service for the red spot so that it can be accessed by the voting app and the worker app and we will call it a red this 
  service and it will be accessible anywhere within the cluster by the name of the service red.
- So why is that name important? The source code within the voting app and the worker app are hardcoded to point to a Redis database running 
  on a host by the name Redis. So it's important to name your service as Redis.

  ![source_code](https://github.com/007chiragshah/Kubernetes/assets/131476637/1409e72f-ae8f-4b01-a56f-df98e1c7b260)

- So that these applications can connect to the Redis database and this is not a best practice to hard code stuff like this within the source 
  code of an application. Instead, you should be using environment variables or something, but for the sake of simplicity, we will just follow 
  this application as it is developed.
- Right now, these services are not to be accessed outside the cluster, so they should just be of type cluster IP.
- So we will follow the the same approach of creating a service for the PostgreSQL pod so that the PostgreSQL DB can be accessed by the worker 
  and the result app.
- So what should we name the PostgreSQL Service?
 
 ![source_code_db](https://github.com/007chiragshah/Kubernetes/assets/131476637/a902131a-5310-4a68-999f-ee703ddaccc4)

- If you look at the source code of the result app and the worker app, you will see that they are looking for a database at the address DB So 
  the service that we create for PostgreSQL should be named DB.
- Also note that while connecting to the database, the worker and the result apps passing a username and password to connect to the database, 
  both of which are set to Postgres.
- So when we deploy the Postgres DB pod, we must make sure that we set the these credentials for it as the initial set of credentials to while 
  creating the database.
- Now the next task is to enable external access.
- So for this we saw that we could use a service with a type set to node port.
- So we create services for voting app and the result app and set their type to node port.
- Now we could decide on what port we are going to make them available on and it would be a high port with a port number greater than 30000.
- So we'll do that when we create the service.
- So we are done and we have the high level steps ready.
- So to summarize, we will be deploying five ports in total and we have four services, one for Redis, another for PostgreSQL, both of which 
  are internal services.
- So they are of type cluster IP and we then have external facing services for voting app and the result app.
- However, we have no service for the worker pod and this is because it is not running any service that must be accessed by another 
  application or external users.
- So it is just a worker process that reads from one database and updates another. So it's not going to require a service.
  
 ![voting_app](https://github.com/007chiragshah/Kubernetes/assets/131476637/253dfea2-3fed-4ad7-b2c0-61216bab295c)

- Now I say that again as that's a common question that I get when we talk about services. Why does this worker not require a service? Right.
- So a service is only required if the application has some kind of process or database service or web service that needs to be exposed, that 
  needs to be accessed by others in this case, that's that's not true for the worker app.
- Now, before we we get started with the deployment node that we will be using the following Docker images for these applications.
- So these images are built from a fork of the original developed at the Docker Samples repository.
- The image names are called cloud slash example voting app underscore vote with a tag of V1 and then again worker v1 result v1 And for the 
  databases we will use the official Redis and PostgreSQL releases that are available.

***
# Kubernetes on cloud
## Introduction
![cloud](https://github.com/007chiragshah/Kubernetes/assets/131476637/67f71bf1-2aef-40c5-8200-087d7b8a628a)

- In this section, we will look at the various options available for deploying a Kubernetes cluster on the cloud.
- In the scope of this beginner's course, we will look at the simplest form of getting started with Kubernetes in each of these cloud platforms Google 
  Cloud and Azure.
- So for production purposes, there are many ways to get started with a Kubernetes cluster, both in a private or a public cloud environment and I would 
  categorize them as either self-hosted or turnkey solutions and hosted or managed solutions.  
- So turnkey solutions are where you provision the required VMs and use some kind of tools or scripts to configure the Kubernetes cluster on them. So at 
  the end of the day, you are responsible for maintaining those VMs and patching them and upgrading them, etc. But provisioning the cluster itself and 
  managing the lifecycle of the cluster are mostly made easy using certain tools and scripts.
- For example, deploying a Kubernetes cluster on AWS can be made easy using tools like copse or cube one, etc. In the certified Kubernetes 
  administrator's course, we explore setting up Kubernetes clusters using the the  kubadm tool.
- Hosted solutions or managed solutions are more like Kubernetes as a service solution, where the cluster, along with the required VMs, are deployed by 
   the provider and Kubernetes is configured by them by the provider. So the VMs are maintained by the provider.
- For example, the Google container engine lets you or the Google Kubernetes engine lets you provision a Kubernetes cluster in a matter of minutes with 
  just a few clicks without having to perform any kind of configuration by yourself.
- So in these environments, mostly you won't have access to the master nodes, or you you would most likely not have access to the VMs themselves to 
  perform any kind of configuration changes on the master nodes.
- The version of Kubernetes and the master nodes are all managed by the by the provider.
- There are 3 cloud providing the hosted solution:
  1. GCP (service: Google Kubernetes engine - GKE), 
  2. AWS (Service: Elastic kubernetes service - EKS), and 
  3. Azure (Azure Kubernetes Service - AKS)

***
## GCP (service: Google Kubernetes engine - GKE)
