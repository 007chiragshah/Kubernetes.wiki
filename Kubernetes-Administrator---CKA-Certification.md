# Core Concepts

## Cluster Architecture

![architecture_ship](https://github.com/007chiragshah/Kubernetes/assets/131476637/46200c2a-3376-4b27-a22b-dc2029a94e1f)

- We're going to use an analogy of ships to understand the architecture of Kubernetes. The purpose of Kubernetes is to host your applications in the form
  of containers in an automated fashion so that you can easily deploy as many instances of your application as required and easily enable communication 
  between different services within your application.
- So, there are many things involved that work together to make this possible.
- So, let's take a 10,000 feet look at the Kubernetes architecture.
- We have two kinds of ships in this example, Cargo ships, that does the actual work of carrying containers across the sea and control ships, that are 
  responsible for monitoring and managing the cargo ships.
- The Kubernetes cluster consists of a set of nodes, which may be physical or virtual, on premise or on cloud, that host applications in the form of 
  containers.
- This relate to the cargo ships in this analogy.
- The worker nodes in the cluster are ships that can load containers. But somebody needs to load the containers on the ships and not just load, plan how 
  to load, identify the right ships, store information about the ships, monitor and track the location of containers on the ships, manage the whole 
  loading process, etc. This is done by the control ships that host different offices and departments, monitoring equipments, communication equipments,
  cranes for moving containers between ships, etc.
- The control ships relate to the master node in the Kubernetes cluster. The master node is responsible for managing the Kubernetes cluster, storing 
  information regarding the different nodes, planning which containers goes where, monitoring the nodes and containers on them, etc.
- The master node does all of these using a set of components together known as the control playing components.
- We will look at each of these components now.
- Now, there are many containers being loaded and unloaded from the ships on a daily basis and so you need to maintain information about the different 
  ships, what container is on which ship and what time it was loaded, etc.
- All of these are stored in a highly available key value store, known as etcd. Etcd is a database that stores information in a key value format.
- We will look more into what etcd cluster actually is, what data is stored in it, and how it stores the data in one of the upcoming lectures.
- When ships arrive, you load containers on them using cranes. The cranes identify the containers that need to be placed on ships.
- It identifies the right ship based on its size, its capacity, the number of containers already on the ship and any other conditions such as the 
  destination of the ship, the type of containers it is allowed to carry, etc.
- So, those are schedulers in a Kubernetes cluster. A scheduler identifies the right node to place a container on based on the containers resource 
  requirements, the worker nodes capacity or any other policies or constraints, such as taints and tolerations or node affinity rules that are on them.
- We will look at these in much more detail with examples and practice tests later in this course. We have a whole section on scheduling alone.
- There are different offices in the dock that are assigned to special tasks or departments.
- For example, the operations team takes care of ship handling, traffic control, etc. They deal with issues related to damages, the route the different 
  ships take, etc.
- The cargo team takes care of containers. When containers are damaged or destroyed, they make sure new containers are made available.
- We have these services office that takes care of the IT and communications between different ships.
- Similarly, in Kubernetes, we have controllers available that take care of different areas. The node controller takes care of nodes.
- They're responsible for onboarding new nodes to the cluster, handling situations where nodes become unavailable or get destroyed, and the replication 
  controller ensures that the desired number of containers are running at all times in a replication group.
- So, you have seen different components like the different offices, the different ships, the data store, the cranes.
- But how do these communicate with each other? How does one office reach the other office? and who manages them all at a high level?
- The Kube API server is the primary management component of Kubernetes.
- The Kube API server is responsible for orchestrating all operations within the cluster.
- It exposes the Kubernetes API, which is used by external users to perform management operations on the cluster, as well as the various controllers to 
  monitor the state of the cluster and make necessary changes as required and by the worker nodes to communicate with the server.
- Now, we are working with containers here.
- Containers are everywhere, so we need everything to be container compatible. Our applications are in the form of containers.
- The different components that form the entire management system on the master node could be hosted in the form of containers. The DNS service 
  networking solution can all be deployed in the form of containers.
- So we need this software that can run containers and that's the container runtime engine, a popular one being Docker.
- So we need Docker, or it's supported equivalent installed on all the nodes in the cluster, including the master nodes, if you wish to host the 
  controlling components as containers.
- Now, it doesn't always have to be Docker.
- Kubernetes supports other runtime engines as well like ContainerD, a Rocket. Let us now turn our focus onto the cargo ships.
- Now, every ship has a captain. The captain is responsible for managing all activities on these ships.
- The captain is responsible for liaising with the master ships, starting with letting the mastership know that they're interested in joining the group, 
  receiving information about the containers to be loaded on the ship and loading the appropriate containers as required, sending reports back to the 
  master about the status of this ship and the status of the containers on the ship, et cetera.
- Now, the captain of the ship is the kubelet in Kubernetes.
- A kubelet is an agent that runs on each node in a cluster. It listens for instructions from the Kube API server and deploys or destroys containers on 
  the nodes as required.
- The Kube API server periodically fetches status reports from the kubelet to monitor the status of nodes and containers on them.
- The kubelet was more of a captain on the ship that manages containers on the ship but the applications running on the worker nodes need to be able
  to communicate with each other.
- For example, you might have a web server running in one container on one of the nodes and a database server running on another container on another 
  node.
- How would the web server reach the database server on the other node? Communication between worker nodes are enabled by another component that runs
  on the worker node known as the Kube Proxy Service.
- The Kube Proxy Service ensures that the necessary rules are in place on the worker nodes to allow the containers running on them to reach each other.

![kubernetes_Archi](https://github.com/007chiragshah/Kubernetes/assets/131476637/485f46cd-f50a-46bc-8525-3b8c7d75bd41)

- So to summarize, we have master and worker nodes. On the master, we have the etcd cluster, which stores information about the cluster.
- We have the cube scheduler that is responsible for scheduling applications or containers on nodes.
- We have different controllers that take care of different functions like the node controller, replication controller, et cetera.
- We have the Kube API server that is responsible for orchestrating all operations within the cluster.
- On the worker node, we have the kubelet that listens for instructions from the Kube API server and manages containers and the Kube Proxy that helps in 
  enabling communication between services within the cluster.
- So, that's a high level overview of the various components.

***
## Docker vs Container D
![docker](https://github.com/007chiragshah/Kubernetes/assets/131476637/a2a06495-66e0-42df-8075-4d99a4cf930e)

- So you're going to come across Docker and containerd many times going forward.
- So when you read older blogs or documentation pages you'll see Docker mentioned along with Kubernetes and when you read newer blogs, you'll see 
  containerd and you'll wonder what the difference is between the two. And there are a few CLI tools like ctr, ctl, or nerdctl and you'll wonder what are 
  these CLI tools and which ones should you be using.
- So that's what I'm going to explain in this video.
- So let's go back in time to the beginning of the container era and in the beginning there was just Docker and there were other tools like rkt, but 
  Docker's user experience made working with containers super simple and hence, Docker became the most dominant container tool.
- And then came Kubernetes to orchestrate Docker. So Kubernetes was built to orchestrate Docker specifically in the beginning.
- So Docker and Kubernetes were tightly coupled and back then, Kubernetes only worked with Docker and didn't support any other container solutions and 
  then Kubernetes grew in popularity as a container orchestrator.
- And now other container runtimes like rkt wanted in. So Kubernetes users needed it to work with container runtimes that are other than just Docker.
- And so Kubernetes introduced an interface called Container Runtime Interface or CRI.
- So CRI allowed any vendor to work as a container runtime for Kubernetes as long as they adhere to the OCI standards.
- So OCI stands for Open Container Initiative and it consists of an imagespec and a runtimespec.
  - Imagespec: It means the specifications on how an image should be built, so that's what it defined. An imagespec defined the specifications on how an 
               image should be buil.
  - run time spec: defined the standards on how any container runtime should be developed.
- So keeping these standards in mind, anyone can build a container runtime that can be used by anybody to work with Kubernetes. So that was the idea.
- So rkt and other container runtimes that adhere to the OCI standards were now supported as container runtimes for Kubernetes via the CRI.
- However, Docker wasn't built to support the CRI standards, 'cause remember Docker was built way before CRI was introduced, and Docker still was the 
  dominant container tool used by most, so Kubernetes had to continue to support Docker as well.
- And so Kubernetes introduced what is known as dockershim, which was a hacky but temporary way to continue to support Docker outside of the container 
  runtime interface.
- So while most other container runtimes worked through the CRI, Docker continued to work without it.
- So now you see, Docker isn't just a container runtime alone. Docker consists of multiple tools that are put together.
- For example, the Docker CLI, the Docker API, the build tools that help in building images.
- There was support for volumes, auths, security, and finally also the container runtime called runC and the daemon that managed runC and that was called 
  as containerd.
- So containerd is CRI-compatible and can work directly with Kubernetes as all other runtimes.
- So containerd can be used as a runtime on its own, separate from Docker. So now you have containerd as a separate runtime and docker separately.
- So Kubernetes continued to maintain support for Docker engine directly.
- However, having to maintain the dockershim was an unnecessary effort and added complications. So it was decided in version 1.24 release of Kubernetes 
  to remove dockershim completely and so support for Docker was removed but you see all the images that were built before Docker was removed, so all the 
  Docker images continue to work because Docker followed the imagespec from the OCI standard.
- So all the images built by Docker followed the standard. So they continue to work with continuity, but Docker itself was removed as a supported runtime 
  from Kubernetes.
- So that's kind of the whole story.
- And now let's look into containerd more specifically. So containerd, although is part of Docker, is a separate project on its own now and is a member 
  of CNCF with the graduated status.
- So you can now install containerd on its own without having to install Docker itself.
- So if you don't really need Docker's other features, you could ideally just install containerd alone.
- So typically we ran containers using the docker run command when we had Docker and if Docker isn't installed, then how do you run containers with just 
  containerd?
- Now, once you install containerd, it comes with a command line tool called ctr and this tool is solely made for debugging containerd and is not very 
  user-friendly as it only supports a limited set of features and this is what you can see in the documentation pages for this particular tool.
- Other than the limited set of features that it provides, any other way that you wanna interact with containerd, you'll have to rely on making API calls 
  directly, which is not the most user-friendly way for us to operate.
- So just to give you an idea, the ctr command can be used to perform basic container related activities such as pull images, for example, to pull a 
  redis image you will run the ctr images pull command followed by the address of the image and to run a container, we use the ctr run command and 
  specify the image address.
- But as I mentioned, this tool is solely made for debugging containerd and is not very user-friendly and not to be used for running or managing 
  containers on a production environment.
- So a better alternative recommended is the nerd control tool or nerdctl tool. So the nerdctl tool is a command line tool that's very similar to Docker.
- So it's like a Docker-like CLI for containerd. It kind of supports most of the options that Docker supports and apart from that, it has the added 
  benefit that it can give us access to the newest features implemented into containerd.
- So for example, we can work with the encrypted container images, or other new feature that will eventually be implemented into the regular Docker 
  commands in the future.
- It also supports lazy pulling of images, P2P image distribution, image signing and verifying, and namespaces in Kubernetes, which is not available in 
  Docker.
- So the nerdctl tool works very similar to Docker CLI.
- So instead of docker, you would ideally simply have to replace it with nerdctl.

![nerdctl](https://github.com/007chiragshah/Kubernetes/assets/131476637/d9eaebab-6870-4e45-84d8-032ffb400499)

- So you can run almost all docker commands that interact with containers like this So some examples are, instead of running the docker run command to 
  create a container, to run a container you could just use the nerdctl run command.
- And similarly, let's say you want to use some options for port mappings or exposing ports with the -p option for the docker run command, you could do 
  the same with nerdctl,
- simply replace docker with nerdctl. So that's pretty easy and straightforward.
- So now that we have talked about CTR and the nerdctl tool, it's important to talk about another command line utility known as C-R-I-C-T-L or crictl.
- So earlier we talked about the container runtime interface, or CRI, which is a single interface used to connect CRI-compatible container runtimes, like 
  containerd, rkt, and others.
- So the crictl is a command line utility that is used to interact with the CRI-compatible container runtimes.
- So this is kind of interaction from the Kubernetes perspective. So this tool is kind of developed and maintained by the Kubernetes community and this 
  tool works across all the different container runtimes, as opposed to earlier, you had the CTR and the nerdctl tool that were built by the containerd 
  community, specifically for containerd.
- This particular tool is from the Kubernetes perspective that works across different container runtimes.
- So it must be installed separately and it is used to inspect and debug container runtimes.
- So this again, is not ideally used to create containers, unlike Docker or the nerdctl utility.
- This again, a debugging tool. You can technically create containers with the crictl utility, but it's not easy.
- It's only to be used for some special debugging purposes and remember that it kind of works along with the kubelet.
- So we know that the kubelet is responsible for ensuring that the specific number of containers or pods are available on node at a time.
- So if you kind of go through the crictl utility and try and and create containers with it, then eventually kubelet is going to delete them because the 
  kubelet is unaware of some of those containers or pods that are created outside of its knowledge.
- So anything that it sees is going to go and delete it.
- So because of those things, remember that the crictl utility is only used for debugging purposes and getting into containers and all of that.
- So let's look at some of the command line examples.
- So you simply run the crictl, C-R-I-C-T-L, command for this and this can be used to perform basic container-related activities such as pull images or 
  list existing images, list containers, very similar to the docker command where you use the ps command.

![crictl4](https://github.com/007chiragshah/Kubernetes/assets/131476637/21711d57-dc64-4054-96a6-9d52f4e00cf5)

- So in Docker you would run the ps command, here you would run the crictl ps command and to run a command inside a container, in Docker, remember we use 
  the exec command, and it's the same here Along with the same options such as the -i and -t and then you specify the container ID and then the command 
  that needs to be run.
- To view the logs, again, you use the crictl logs command, very similar to docker command.
- And one major difference is that the crictl command is also aware of pods.
- So you can list pods by running the crictl pods command. So this wasn't something that Docker was aware of.
- So while working with Kubernetes in the past, we used docker commands a lot to troubleshoot containers and view logs, especially on the worker nodes.
- Now you're going to use the crictl command to do so. So the syntax is a lot similar, so it shouldn't be really hard.

![docker_vs_crictl](https://github.com/007chiragshah/Kubernetes/assets/131476637/0edfc52e-40c4-48ef-9c09-3000bbc9308c)

- So here's a chart that lists the comparison between docker and the crictl command line tool.
- So as you can see, a lot of commands such as attach, exec, images, info, inspect, logs, ps, stats, version, et cetera, work exactly the same way.
- And some of the commands to create, remove, and start and stop images work similarly too.
- So a full list of differences can be found in the link given below.
- So since, as I mentioned, crictl can be used to connect to any CRI-compatible runtime, remember to set the right endpoint if you have multiple 
  container runtimes configured, or if you want crictl to interact with a specific runtime, so for example if you haven't configured anything, by default 
  is going to connect to these sockets in this particular order.
- So it's gonna try and connect to dockershim first, and then containerd, and then crio, and then you have the cri-dockerd, that's kind of the order that 
  it follows.
- But if you wanna override that and set a specific endpoint, you use the runtime endpoint option with the crictl command line, or you could use the 
  CONTAINER_RUNTIME_ENDPOINT environment variable.
- Set the environment variable to the right endpoint.

![containerd_summary](https://github.com/007chiragshah/Kubernetes/assets/131476637/82e68d86-63b7-4805-9853-eca99528b1a9)

- So to summarize, we have the CTR command line utility that comes with containerd and works with containerd, which is used for debugging purposes only
  and has a very limited set of features.
- So ideally you wouldn't be using this at all, so you can kind of ignore this.
- Then we have the nerdctl CLI, which is again from the containerd community, but this is a Docker-like CLI for containerd, used for general purpose to 
  create containers and supports the same or more features than Docker CLI.
- So there's something that I think we'll be using a lot more going forward.
- And then we have the crictl utility, which is from the Kubernetes community, mainly used to interact with CRI-compatible runtimes.
- So it's not just for containerd, this can be used for all CRI supported runtimes.
- Again, this is mainly to be used for debugging purposes.
- So if you look at the comparisons here, you can see that ctr and crictl are used mainly for debugging purposes, whereas the nerdctl is used for general 
  purpose.
- The ctr and nerdctl are from the containerd community and works with containerd, whereas crictl is from the Kubernetes community and works across all 
  CRI-compatible runtimes.
- So our labs originally had Docker installed on all the nodes, so we use the docker commands to troubleshoot, but now it's all containerd, so remember 
  to use the crictl command instead to troubleshoot.

***
## ETCD for beginners
### What is ETCD ?
- It is a distributed reliable key-value store that is simple, secure, and fast.
- So let's break it up.
- So what is a key-value store?
- Traditionally, databases have been in a tabular format. You must have heard about SQL or relational databases that store data in the form of rows and 
  columns.
- For example, here is a table that stores information regarding few individuals.

![key_value_store_tabular](https://github.com/007chiragshah/Kubernetes/assets/131476637/c7f454f3-1fc9-4514-8be9-ea8cdc0af6d6)

- The row represents each person, and the column represents the type of information being stored.
- Now, say we want to add additional details about this individuals, say, for example, salary. So we add an additional column.
- Doing so impacts the entire table and all of the individuals in them.
- We then add salary details to this column. However, not all of them are working so those cells remain empty.
- We're then required to store grade information. So we add a new column and update the students with their respective grades.
- Again, only students have grades so the corresponding fields for adults are empty.
- Every time a new information needs to be added, the entire table is affected and leads to a lot of empty cells.

![Key_vale_Doc](https://github.com/007chiragshah/Kubernetes/assets/131476637/d5628446-97fb-4d8e-885c-628a609378a5)

- A key-value store stores information in the form of documents or pages.
- So each individual gets a document and all information about that individual is stored within that file.
- These files can be in any format or structure and changes to one file does not affect the others.
- The working individuals can have their files with salary fields, and the students can have their pages with grades only.
- You can add additional details to any of these documents without having to update other similar documents.
- While you could store and retrieve simple key and values, when your data gets complex, you typically end up transacting in data formats like JSON or 
  YANO.

### How to install ETCD ?
- It's easy to install and get started with ETCD.

![Install_ETCD](https://github.com/007chiragshah/Kubernetes/assets/131476637/adc38d4b-6236-43b6-bcac-d737669c4d44)

- Download the binary, extract it, and run.
- Download the relevant binary for your operating system from the GitHub releases pages, extract it, and run the ETCD executable.
- When you run ETCD, it starts a service that listens on port 2379 by default.

### Operate ETCD
![oprate_ETC](https://github.com/007chiragshah/Kubernetes/assets/131476637/78c691bc-1b93-480a-a7b9-13576d694995)

- You can then attach any clients to the ETCD service to store and retrieve information.
- A default client that comes with ETCD is the ETCD control client.
- The ETCD control client is a command line client for ETCD.
- You can use it to store and retrieve key-value pairs.
- To store a key-value pair, run the etcdctl set key1 command followed by the value, value1. This creates an entry in the database with the information.
- To retrieve the stored data, run the etcdctl get key1 command.
- To view more options, run the etcdctl command without any arguments.

### ETCD Versions

- You might come across different versions of commands while exploring ETCD and related articles online.
- So it's important to understand the history of ETCD releases so you know what changed when.
- So the first version of ETCD, version 0.1, was released in August 2013.
- The official stable version, version 2.0, was released in February 2015, and this is when the RAFT consensus algorithm was redesigned, and it supported
  more than 10,000 writes per second.
- And in January 2017, ETCD released version three with a lot more optimizations and performance improvements. And finally, in November 2018,that's when 
  the ETCD project was incubated in CNCF.
- So what's most important here is to note the change between version two and version three.
- So version two had been used a lot, and with version three there were a lot of changes made. So the API versions changed between version two and 
  version three, so that means the etcdctl commands changed as well.
- So that's what I'm gonna talk about next.

![ETC_Version](https://github.com/007chiragshah/Kubernetes/assets/131476637/c1ce94f5-12b5-4182-b56c-8d984c9923be)

- So the set and get commands I showed earlier were for version two and one worked for version three.
- Your etcdctl command is configured to work with V2 and V3 at the same time.
- So how do you find out what version etcdctl is configured to work with? Run the 'etcdctl --version' command and it should tell you if it's set to V2 or 
  v3. Now in this output you can see the etcdctl version itself, which is V3, so that's the first line. However, the API version is two.
- So remember that there are two types of versions, so one is the etcdctl utility itself, and the other is the API that it is configured to work with,
  which will either be two or three. So this means, in the current state, it means that it's configured to work with V2.
- And so if you run the 'etcdctl' command without any options, then it lists all the commands that it supports, and these are for version two.
- And note that with newer versions of ETCD, the default API version is set to V3, So you might want to check what version it is set to using this 
  version command before starting to run the etcdctl commands.
- So to change ETCDCTL to work with the API version three, either set the environment variable called ETCDCTL_API to three for each command with command 
  ETCCTL_API=3 ./etcdctl version, so right before you run the command, or you can export it as an environment variable for the entire session using the 
  export command export ETCDCTL_API=3 ./etcdctl version. 
- So that way you don't have to add it before each time the command is run.
- Now also note that, with V3, version is now a command and not an option as it was with V2 So in V2 you had to run --version, so that was an option and 
  now it's a command, so you just run version.

![version_command](https://github.com/007chiragshah/Kubernetes/assets/131476637/c8225a54-8034-4545-9c21-75516b133d3a)

- Now running etcdctl command now lists the command in the API version three.
- So with version three, now the command to set a value is etcdctl put, and the command to get a value is etcdctl get.

![get_put](https://github.com/007chiragshah/Kubernetes/assets/131476637/5721ffa1-e464-43bc-b12f-f79d6f1e8f7f)

- And there are many other changes as well in a number of other commands, but that's kind of a high level on how ETCD works and ETCDCTL works.
- All right, so that's all for now.