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

***
## ETCD On Kubernetes
![etcd on kubernetes](https://github.com/007chiragshah/Kubernetes/assets/131476637/7fa62c5e-4263-4cd9-9eb4-95a7f209b76e)

- The etcd data store stores information regarding the cluster such as the notes, pods, convicts, secrets, accounts, roles, role bindings, and others.
- Every information you see when you run the 'kubectl get' command is from the etcd server.
- Every change you make to your cluster such as adding additional nodes, deploying pods or replica sets are updated in the etcd server.
- Only once it is updated in the etcd server is the change considered to be complete.
- Depending on how you set up your cluster, etcd is deployed differently. Throughout this section,
- we discuss about two types of Kubernetes deployments, one deployed from scratch and other using the kubeadm tool.
- The practice test environments are deployed using the kubeadm tool, and later in those course when we set up a cluster, we set it up from scratch.
- So it's good to know the difference between the two methods.

### Setup from strach - Manual
![setup_from_Scratch](https://github.com/007chiragshah/Kubernetes/assets/131476637/6a851847-1179-4b05-a1b9-c72cea35a8ae)

- If you set up your cluster from scratch, then you deploy etcd by downloading the etcd binaries yourself, installing the binaries and configuring etcd
  as a service in your master node yourself.
- There are many options passed into the service. A number of them relate to certificates.
- We will learn more about these certificates, how to create them, and how to configure them later in this course.
- We have a whole section on TLS certificates. The others are about configuring etcd as a cluster.
- We will look at those options when we set up high availability in Kubernetes.
- The only option to note for now is the advertised client URL.
- This is the address on which etcd listens.
- It happens to be on the IP of the server and on port 2379, which is the default port on which etcd listens.
- This is the URL that should be configured on the kube API server when it tries to reach the etcd server.
- If you set up your cluster using kubeadm, then kubeadm deploys the etcd server for you as a pod in the kube system namespace.

![kubeadm](https://github.com/007chiragshah/Kubernetes/assets/131476637/cfa5e482-bb28-4d8b-be95-bc4d4182bbee)

- You can explore the etcd database using the etcdctl utility within this pod.
- To list all keys stored by Kubernetes, run the etcdctl get command like this.
- Kubernetes stores data in the specific directory structure.
- The root directory is a registry, and under that, you have the various Kubernetes constructs, such as minions or nodes, pods, replica sets, 
  deployments, etc.

### ETCD in HA environment
![ETCD_In_HA](https://github.com/007chiragshah/Kubernetes/assets/131476637/469a17f0-a370-4c4b-86e0-040fe519d6a0)

- In a high availability environment, you will have multiple master nodes in your cluster.
- Then you will have multiple etcd instances spread across the master nodes.
- In that case, make sure that the etcd instances know about each other by setting the right parameter in the etcd service configuration.
- The initial cluster option is where you must specify the different instances of the etcd service.
- We talk about high availability in much more detail later in this course, but I thought it's worthwhile to point it out here.

***
## Kube API server
![kubeapi server](https://github.com/007chiragshah/Kubernetes/assets/131476637/da8bed67-6377-473c-9508-5a27b32157ad)

- we will talk about the kube-apiserver in Kubernetes. Earlier, we discussed that the kube-apiserver is the primary management component in Kubernetes.
- When you run a kubectl command, the kubectl utility is in fact reaching to the kube-apiserver.
- The kube-apiserver first authenticates the request and validates it. It then retrieves the data from the etcd cluster and responds back with the 
  requested information.
- You don't really need to use the kubectl command line. Instead, you could also invoke the APIs directly by sending a POST request like this.
- Let's look at an example of creating a pod. When you do that, as before, the request is authenticated first and then validated.
- In this case, the API server creates a pod object without assigning it to a node. Updates the information in the etcd server, updates the user that the 
  pod has been created.
- The scheduler continuously monitors the API server and realizes that there is a new pod with no node assigned.
- The scheduler identifies the right node to place the new pod on and communicates that back to the kube-apiserver.
- The API server then updates the information in the etcd cluster.
- The API server then passes that information to the kubelet in the appropriate worker node.
- The kubelet then creates the pod on the node and instructs the container runtime engine to deploy the application image.
- Once done, the kubelet updates the status back to the API server and the API server then updates the data back in the etcd cluster.
- A similar pattern is followed every time a change is requested.
- The kube-apiserver is at the center of all the different tasks that needs to be performed to make a change in the cluster.
- To summarize, the kube-apiserver is responsible for authenticating and validating requests, retrieving and updating data in the etcd data store.
- In fact, kube-apiserver is the only component that interacts directly with the etcd data store.
- The other components, such as the scheduler, kube-controller-manager and kubelet uses the API server to perform updates in the cluster in their 
  respective areas.

***
## Kube Controller Manager
![kube controller_ship](https://github.com/007chiragshah/Kubernetes/assets/131476637/b586bdc4-f156-44a1-84db-7ba433108e22)

- As we discussed earlier the Kube controller manager, manages various controllers in Kubernetes.
- A controller is like an office or department within the mastership, that have their own set of responsibilities, such as an office for the ships would 
  be responsible for monitoring and taking necessary actions about the ships.
- Whenever a new ship arrives or when a ship leaves or gets destroyed.
- Another office could be one that manages the container on the ships.
- They take care of containers that are damaged or fall off ships.
- So these offices are: 1. continuously on the lookout for the status of the ships, and 2. takes necessary actions to remediate the situation.

![kube controller](https://github.com/007chiragshah/Kubernetes/assets/131476637/783161ca-fc4e-414e-8e0c-b59ff831ec05)

- In the Kubernetes terms a controller is a process that continuously monitors the state of various components within the system and works towards 
  bringing the whole system to the desired functioning state.
- For example, Node controller and Replica Controller

 1. Node Controller
   ![node_controller](https://github.com/007chiragshah/Kubernetes/assets/131476637/5a941579-0e67-485a-8fc4-0431ec9a747a)

   - For example, the note controller is responsible for monitoring the status of the notes and taking necessary actions to keep the applications 
     running.
   - It does that through the Kube API server. The node controller tests the status of the node every five seconds.
   - That way the node controller can monitor the health of the nodes. If it stops receiving heartbeat from a node the node is marked as unreachable but 
     it waits for 40 seconds before marking it unreachable.
   - After a node is marked unreachable it gives it five minutes to come back up. If it doesn't, it removes the PODs assigned to that note and provisions 
     them on the healthy ones if the PODs are part of a replica set.

 2. Replica Controller
   ![Replica_Controller](https://github.com/007chiragshah/Kubernetes/assets/131476637/1bef4bc3-5532-4d2f-8231-82247c0a8899)

   - It is responsible for monitoring the status of replica sets and ensuring that the desired number of PODs are available at all times within the set.
   - If a POD dies, it creates another one.

- Now, those were just two examples of controllers.
- There are many more such controllers available within Kubernetes.
- Whatever concepts we have seen so far in Kubernetes, such as deployment, services, name spaces or persistent volumes and whatever intelligence is built 
  into these constructs it is implemented through these various controllers.
- As you can imagine, this is kind of the brain behind a lot of things in Kubernetes.
- Now, how do you see these controllers and where are they located in your cluster? They're all packaged into a single process known as the Kubernetes 
  Controller Manager.
- When you install the Kubernetes controller manager the different controllers get installed as well.
- So how do you install and view the Kubernetes controller manager?
- Download the Kube controller manager from the Kubernetes release page, extract it and run it as a service. 
- When you run it, as you can see there are a list of options provided.
- There are many more such controllers available within Kubernetes.
- Whatever concepts we have seen so far in Kubernetes, such as deployment, services, name spaces or persistent volumes and whatever intelligence is built 
  into these constructs it is implemented through these various controllers.
- As you can imagine, this is kind of the brain behind a lot of things in Kubernetes.
- This is where you provide additional options to customize your controller.
- Remember some of the default settings for node controller we discussed earlier such as the node monitor period, the grace period and the eviction 
  timeout. These go in here as options.
- There is an additional option called controllers that you can use to specify which controllers to enable.
- By default, all of them are enabled but you can choose to enable and select few.
- So in case any of your controllers don't seem to work or exist this would be a good starting point to look at.
- So how do you view the Kube controller managers server options?
- Again, it depends on how you set up your cluster. If you set it up with the Kube admin tool, Kube admin deploys the Kube controller manager as a POD in 
  the Kube system namespace on the master node.
- You can see the options within the POD definition file located at /etc/Kubernetes/Manifest folder.
- In a non Kube admin setup, you can inspect the options by viewing the Kube Controller Managers service located at the services directory.
- You can also see the running process and the effective options by listing the process on the master node and searching for Kube Controller Manager.

***
## Kube Schedular
![schedular](https://github.com/007chiragshah/Kubernetes/assets/131476637/2e72cf05-c957-4456-88f8-5d0a15a066e8)

- Earlier, we discussed that the Kubernetes scheduler is responsible for scheduling pods on nodes.
- Now don't let the graphic mislead you. Remember, the scheduler is only responsible for deciding which pod goes on which node.
- It doesn't actually place the pod on the nodes. That's the job of the kubelet.
- The kubelet, or the captain on the ship, is who creates the pod on the ships.
- The scheduler only decides which pod goes where.
- Let's look at how the scheduler does that in a bit more detail.
- First of all, why do you need a scheduler?
- When there are many ships and many containers, you wanna make sure that the right container ends up on the right ship.
- For example, there could be different sizes of ships and containers. You wanna make sure the ship has sufficient capacity to accommodate those 
  containers.
- Different ships may be going to different destinations. You wanna make sure your containers are placed on the right ships so they end up in the right 
  destination.
- In Kubernetes, the scheduler decides which nodes the pods are placed on depending on certain criteria.
- You may have pods with different resource requirements. You can have nodes in the cluster dedicated to certain applications.
- So how does the scheduler assign these pods? The scheduler looks at each pod and tries to find the best node for it.

***
## Pods and Pods with YAML
- Already done in beginners course - https://github.com/007chiragshah/Kubernetes/wiki/Kubernetes-For-Beginers#pods-with-yaml

***
## Replica Set
- Already done in beginners course - https://github.com/007chiragshah/Kubernetes/wiki/Kubernetes-For-Beginers#replication-controllers-and-  
  replicasets

***
## Deployment
- Already done in beginners course - https://github.com/007chiragshah/Kubernetes/wiki/Kubernetes-For-Beginers#deployments

***
## NameSpaces
![name_spaces](https://github.com/007chiragshah/Kubernetes/assets/131476637/1f4c546a-6f4a-420c-9c48-3a28260f1b15)

- Let us begin with an analogy. There are two boys named Mark.
- To differentiate them from each other, we call them by their last names, Smith and Williams.
- They come from different houses. Of course, the Smiths and the Williams.
- There are other members in the house.
- The individuals within the house address each other simply by their first names.
- For example, the father addresses Mark, simply as Mark.
- However, if the father wishes to address the Mark in the other house, he would use the full name.
- Someone outside of these houses would also use the full name to refer to the boys or anyone within these houses.
- Each of these houses have their own set of rules that defines who does what.
- Each of these houses have their own set of resources that they can consume.
- Now, let's get back to Kubernetes. These houses correspond to name spaces in Kubernetes.

![name_space](https://github.com/007chiragshah/Kubernetes/assets/131476637/76813025-eebf-4b69-ac5e-f3203962c622)

- So far in this course, we've created objects such as pods, deployments, and services in our cluster.
- Whatever we have been doing, we have been doing within a name space.
- We were inside a house all this while.
- This name space is known as the default name space and it is created automatically by Kubernetes when the cluster is first set up.
- Kubernetes creates a set of pods and services
- for its internal purpose, such as those required by the networking solution, the DNS service, etcetera.
- To isolate these from the user and to prevent you from accidentally deleting or modifying these services, Kubernetes creates them under 
  another name space created at cluster startup named kube-system.
- A third name space created by Kubernetes automatically is called kube-public.
- This is where resources that should be made available to all users are created.
- If your environment is small or you're learning and playing around with a small cluster, you shouldn't really have to worry about name   
  spaces.
- You could continue to work in the default name space.
- However, as in when you grow and use a Kubernetes cluster for enterprise or production purposes, you may want to consider the use of name 
  spaces.
- You can create your own name spaces as well.
- For example, if you wanted to use the same cluster for both dev and production environment, but at the same time, isolate the resources 
  between them, you can create a different name space for each of them.
- That way, while working in the dev environment, you don't accidentally modify resources in production.
- Each of these name spaces can have its own set of policies that define who can do what.
- You can also assign quota of resources to each of these name spaces.
- That way, each name space is guaranteed a certain amount and does not use more than its allowed limit.

### DNS
![DNS](https://github.com/007chiragshah/Kubernetes/assets/131476637/6dff94fe-9920-4a13-9157-8a6710b91613)

- Going back to the default name space that we have been working on.
- Just like how the members within a house refer to each other by their first names, the resources within a name space can refer to each other 
  simply by their names.
- In this case, the web app pod can reach the DB service simply using the host name DB service.
- If required, the web app pod can reach a service in another name space as well.
- For this, you must append the name of the name space to the name of the service.
- For example, for the web pod in the default name space to connect to the database in the dev environment or namespace, use the 
 'servicename.namespace.svc.cluster.local' format. That would be 'dbservice.dev.svc.cluster.local'.
- You're able to do this because when the service is created, a DNS entry is added automatically in this format.

![dns_name_space](https://github.com/007chiragshah/Kubernetes/assets/131476637/83814e52-8350-4c55-b59f-68f1208e1e3a)

- Looking closely at the DNS name of the service, the last part, cluster.local, is the default domain name of the Kubernetes cluster.
- SVC is the sub domain for service followed by the name space, and then the name of the service itself.

![commands_namespace](https://github.com/007chiragshah/Kubernetes/assets/131476637/ff2a2f5a-8a69-4161-9e8c-1321c71d432b)

- Let us now look at some of the operational aspects of name spaces.
- Let us start with the kube control commands.
- For example, this command 'kubectl get pods' is used to list all the pods but it only lists the pods in the default name space.
- To list pods in another name space, use the name space option in the command along with the name of the name space In this case, kube-
  system 'kubectl get pods --namespace=kube-system'.

![pod_def_namespace](https://github.com/007chiragshah/Kubernetes/assets/131476637/755e3e3f-94a8-46d4-9f2a-fa43594d67b3)

- Here, I have a pod definition file. When you create a pod using this file, the pod is created in the default name space.
- To create the pod in another name space, use the namespace option 'kubectl create -f pod-definition.yaml --namespace=name_of_namespace'
- If you want to make sure that this pod gets created in the dev environment all the time, even if you don't specify the name space in the 
  command-line, you can move the name space definition into the pod definition file.
- Like this, under the metadata section. This is a good way to ensure your resources are always created in the same name space.

### Create NameSpace
![create_namespace](https://github.com/007chiragshah/Kubernetes/assets/131476637/b469b704-4d69-489a-8de4-7b93f9628e64)

- So, how do you create a new name space?
- Like any other object, use a name space definition file.
- The API version is V1, kind is name space, and under metadata, specify the name. In this case, dev.
- Run the 'kubectl crate -f namespace-dev.yaml' comaand to create the name space.
- Another way to create a name space is by simply running the command 'kubectl create namespace dev', followed by the name of the name space  
  which is dev in our case.

### Switch another NameSapce to Default
![switch_namespace](https://github.com/007chiragshah/Kubernetes/assets/131476637/5c944b03-aaaa-4614-b41a-ef62bc847293)

- Now, say we are working in three name spaces.
- As we discussed before, by default, we are in the default name space.
- Which is why we can see the resources inside the default name space using the 'kubectl get pods' command and to view those in the dev name 
  space, we have to use the name space option.
- But what if we want to switch to the dev name space permanently, so that we don't have to specify the name space option anymore?
- Well in that case, use the 'kubectl config set-context $(kubectl config current-context) --namespace=dev' command to set the name space in  
  the current context to dev.
- You can then simply run the 'kubectl get pods' command without the name space option to list pods in the dev environment.
- But you will need to specify the option for other environments, such as default or prod.
- Similarly, you can switch to the prod name space the same way.
- Finally, to view pods in all name spaces, use the all name spaces option in the command 'kubectl get pods --all=namespaces'.
- This will list all the pods in all of the name spaces.

### Resource Quota
![Resource_Quota](https://github.com/007chiragshah/Kubernetes/assets/131476637/42405c2c-f430-4676-bee3-6ba231067abd)

- To limit resources in a name space, create a resource quota.
- To create one, start with a definition file for resource quota, specify the name space for which you want to create the quota, and then 
  under spec, provide your limits such as 10 pods, 10 CPU units, 10 GB byte of memory, etc.

***
## Service
- Already Done in Beginners level - https://github.com/007chiragshah/Kubernetes/wiki/Kubernetes-For-Beginers#services

### Cluster-IP
- Already Done in Beginners level - https://github.com/007chiragshah/Kubernetes/wiki/Kubernetes-For-Beginers#clusterip-service

### Load Balancer
- Already Done in Beginners level - https://github.com/007chiragshah/Kubernetes/wiki/Kubernetes-For-Beginers#load-balancer

***
## Imperative vs Declarative
![imperative_vs_Declarative](https://github.com/007chiragshah/Kubernetes/assets/131476637/e61e374f-ce19-4a67-ab52-15f1e8be805a)

- we will talk about some tips that you can use in the exam.
- So far, we have seen different ways of creating and managing objects in Kubernetes.
- We created objects directly by running commands as well as using object configuration files.
- Now in the infrastructure-as-code world, there are different approaches in managing the infrastructure, and they are classified into 
  imperative and declarative approaches.
- Let's understand these with an analogy.
- Let's say you want to visit a friend's house located at Street B.
- Now in the past, you would hire a taxi and give step-by-step instructions to the driver on how to reach the destination, like take right to 
  street B, then take left to go to street C, and then take another left and then right to go to Street D, and stop at the house.
- Specifying what to do and how to do, more importantly, is the imperative approach.
- On the other hand, today, when you book a cab, say through Uber, you just specify the final destination, like drive to Tom's house,and this 
  is the declarative approach.
- In this case, we're not giving step-by-step instructions.
- Instead, we're just specifying the final destination.
- We're declaring the final destination, and the system figures out the right path to reach the destination.
- Specifying what to do, not how to do, is the declarative approach.

![infra_as_a_code](https://github.com/007chiragshah/Kubernetes/assets/131476637/aa238556-5075-41f3-938a-f01a3d603cdf)

- So what's that got to do with what we are learning? In the infrastructure-as-code world, an example of an imperative approach of 
  provisioning infrastructure would be a set of instructions written step by step, such as provisioning a VM named a web server, installing 
  the NGINX software on it, editing configuration file to use port 8080, and setting the path to web files, downloading source code of 
  repositories from Git, and finally starting the NGINX server.
- So here we're saying what is required and also how to get things done.
- In the declarative approach, we declare our requirements.
- For instance, all we say is that we need a VM by the name "web server," with the NGINX software on it, with a port set to 8080 and the path   
  to the web files defined, and where the source code of the application is stored.
- And everything that's needed to be done to get this infrastructure in place is done by the system or the software.
- You don't have to provide step-by-step instructions.
- Orchestration tools like Ansible, Puppet, or Chef, or Terraform fall into this category.
- In the imperative approach, what happens if the first time only half of the steps were executed? What happens if you provide the same set of 
  instructions again to complete the remaining step?
- To handle such situations, there will be many additional steps involved, such as checks to see if something already exists and taking an 
  action based on the results of that check.

![kubernetes_imp_decl](https://github.com/007chiragshah/Kubernetes/assets/131476637/fe5b42ba-c316-4d25-9757-e42abfd34a5e)

- For instance, while provisioning a VM, what would happen if a VM by the name "web server" already exists?
- The same goes with creating a database or importing data.
- Should it fail or should it continue, since the VM is already there?
- What if we decide to upgrade the version of software to, say, NGINX 1.18 in the future?
- It should be as simple as updating the version of NGINX in the configuration file and the system should take care of the rest. Ideally, the 
  system should be intelligent enough to know what has already been done and apply the necessary changes only.
- That's the declarative way of doing things.
- In the Kubernetes world, the imperative way of managing infrastructure is using commands like the kubectl run command to create a pod.
- The kubectl create deployment command to create a deployment.
- The kubectl expose command to create a service, to expose a deployment.
- And the kubectl edit command may be used to edit an existing object.
- For scaling a deployment or replica set, use the kubectl scale command.
- And updating the image on a deployment, we use the kubectl set image command.
- Now we have also used object configuration files to manage objects, such as creating an object using the kubectl create -f command, with the   
  f option to specify the object configuration file.
- And editing an object using the kubectl replace command.
- And deleting an object using the kubectl delete command.
- All of these are imperative approaches to managing objects in Kubernetes.
- We're saying exactly how to bring the infrastructure to our needs by creating, updating, or deleting objects.
- The declarative approach would be to create a set of files that defines the expected state of the applications and services on a Kubernetes 
  cluster.
- And with a single kubectl apply command, Kubernetes should be able to read the configuration files and decide by itself what needs to be 
  done to bring the infrastructure to the expected state.
- So in the declarative approach, you will run the kubectl apply command for creating, updating, or deleting an object.
- The apply command will look at the existing configuration and figure out what changes need to be made to the system.

### Imperative Object
![imperative commands](https://github.com/007chiragshah/Kubernetes/assets/131476637/f3bf2618-eea9-47df-889b-a571f3211417)

- Now within the imperative approach, there are two ways.
- The first is using imperative commands, such as the run, create, or expose commands to create new objects, and the edit, scale, and set 
  commands to update existing objects.
- Now these commands help in quickly creating or modifying objects, as we don't have to deal with YAML files and these are helpful during the 
  certification exams.
- However, they are limited in functionality and will require forming long and complex commands for advanced use cases, such as creating a 
  multi-container pod or deployment.
- Secondly, these commands are run once and forgotten.
- They are only available in the session history of the user who ran these commands.
- So it's hard for another person to figure out how these objects were created. So it is hard to keep track of.
- And so it's difficult to work with these commands in large or complex environments.
- And that's where managing objects with the object configuration files can help.
- Creating object definition files or configuration files or manifest files, as it's also called, can help us write down exactly what we need 
  the object to look like in a YAML format and use the kubectl create command to create the object.
- We now have the YAML file with us always, and it can be saved in a code repository like Git.

![imperactiv_yaml](https://github.com/007chiragshah/Kubernetes/assets/131476637/6275cef6-ddf0-46eb-8c64-83c282310999)

- We can put together a change review and approval process around these files so that a change made is reviewed and approved before it is 
  applied to a production environment.
- In the future, if a change is to be made, for instance, editing the image name to another version, there are different ways to go about it.
- One way is to use the kubectl edit command and specify the object name. So when this command is run, it opens a YAML definition file, 
  similar to the one you used to create the object but with some additional fields, such as the status fields that you see here, which are 
  used to store the status of the pod
- This is not the file you used to create the object.
- This is a similar pod definition file within the Kubernetes memory.
- You can make changes to this file, and save and quit, and those changes will be applied to the live object.
- However, note that there is a difference between the live object and the definition file that you have locally.
- The change you made using the kubectl edit command is not really recorded anywhere.
- After the change is applied, you're only left with your local definition file, which in fact has the old image name in it.
- In the future, say you or a teammate decide to make a change to this object, unaware that a change was made using the kubectl edit command, 
  when the new change is applied, the previous change to the image is lost.
- So you can use the kubectl edit command if you are making a change and you're sure that you're not going to rely on the object configuration 
  file in the future.
- But a better approach to that is to first edit the local version of the object configuration file, with the required changes, that is, by 
  updating the image name here, and then running the kubectl replace command to update the object.
- This way, going forward, the changes made are recorded and can be tracked as part of the change review process. 
- So at times, you may want to completely delete and recreate objects.
- In such cases, you may run the same command, but with the force option, like this.
- Now, this is still the imperative approach, because you're still instructed Kubernetes how to create or update these objects.
- First, you run the kubectl create command to create the object, and then you run the replace command to replace the object, or delete 
  command to delete the object.
- And what if you run the create command if the object already exists? Now, then it would fail with an error that says the pod already exists.
- When you update an object, you should always make sure that the object exists first before running the replace command. If an object does 
  not exist, the replace command fails with an error message.
- So the imperative approach is very taxing for you as an administrator, as you must always be aware of the current configurations and perform 
  checks to make sure that things are in place before making a change.

### Declarative Approach
![declarative_aproach](https://github.com/007chiragshah/Kubernetes/assets/131476637/d465309b-4815-4e5e-b977-852ce2c07908)

- The declarative approach is where you use the same object configuration files that we've been working on.
- But instead of the create or replace commands, we use the kubectl apply command to manage objects.
- The kubectl apply command is intelligent enough to create an object if it doesn't already exist. If there are multiple object configuration 
  files, as you would usually, then you may specify a directory as the path instead of a single file.
- That way, all the objects are created at once.
- Now when changes are to be made,
- we simply update the object configuration file and run the kubectl apply command again.
- And this time, it knows that the object exists.
- And so it only updates the object with the new changes.
- So it never really throws an error that says the object already exists or the updates cannot be applied.
- It will always figure out the right approach to updating the object.
- So going forward, any changes made on the application, whether they are updating images or fields of existing configuration files, or adding 
  new configuration files altogether for new objects, all we do is simply update our local directory with the changes and then the kubectl 
  apply command take care of the rest.
- So we will discuss more about how the kubectl apply command works exactly in the backend in the next lecture.

### Exam tips
![exam tips](https://github.com/007chiragshah/Kubernetes/assets/131476637/7a04926a-61a9-49f0-955c-fe060efd9cf6)

- For now, let me give you some tips as part of the exam.
- So from an exam perspective, you could use the imperative approach to save time as much as possible.
- For example, if a question is to just create a pod or a deployment with a given image, then one of these imperative commands can help you 
  achieve that quickly.
- So it's important to practice the imperative commands.
- If you need to edit a property of an existing object, then using the kubectl edit command may be the quickest way, right?
- If you have a complex requirement, say, for example that requires multiple containers, environment variables, commands, init containers, 
  etc, then using an object configuration file to create the object would be preferred.
- This way, if you see that you made a mistake, you can easily update the file and apply it again.
- And using the kubectl apply command in that case would be a better option.
- So for more details on the different approaches to managing a Kubernetes cluster, get yourself familiarized with the Kubernetes 
  documentation pages.

***
## Kube apply command
![kube_apply](https://github.com/007chiragshah/Kubernetes/assets/131476637/a528529e-d07b-4ada-85fc-393510daab48)

- we saw how a kubectl apply command can be used to manage objects in a declarative way.
- In this lecture, we will see a bit more about how the command works internally.
- The apply command takes into consideration the local configuration file, the live object definition on Kubernetes, and the last applied configuration 
  before making a decision on what changes are to be made.
- So when you run the apply command, if the object does not already exist the object is created.
- When the object is created, an object configuration, similar to what we created locally is created within Kubernetes but with additional fields to 
  store status of the object.
- This is the live configuration of the object on the Kubernetes cluster.
- This is how Kubernetes internally stores information about an object, no matter what approach you use to create the object.
- But when you use the kubectl apply command to create an object, it does something a bit more.
- The YAML version of the local object configuration file we wrote is converted to a json format, and it is then stored as the last applied onfiguration.
- Going forward, for any updates to the object, all the three are compared to identify what changes are to be made on the live object.
- For example, say when the nginX image is updated to 1.19 in our local file and we are on the kubectl apply command, this value is compared with the 
  value in the live configuration and if there is a difference, the live configuration is updated with the new value.
- After any change, the last applied json format is always updated to the latest so that it's always up to date.
- So, why do we then really need the last applied configuration, right? 
- So if a field was deleted, say for example the type label was deleted, and now when we run the kubectl apply command, we see that the last applied 
  configuration had a label but it's not present in the local configuration.
- This means that the field needs to be removed from the live configuration.
- So if a field was present in the live configuration and not present in the local or the last applied configuration, then it will be left as is, but if 
  a field is missing from the local file and it is present in the last applied configuration, so that means that in the previous step, or whenever the 
  The last time we ran the kubectl apply command, that particular field was there and it is now being removed.
- So the last applied configuration helps us figure out what fields have been removed from the local file, right?
- So that field is then removed from the actual, live configuration.

![kube_apply_last](https://github.com/007chiragshah/Kubernetes/assets/131476637/0f4d4311-744c-4def-ae87-1aa98921d3db)

- so we saw the three sets of files, and we know that the local file is what's stored on our local system.
- The live object configuration is in the Kubernetes memory but where is this json file that has the last applied configuration stored?
- Well, it's stored on the live object configuration on the Kubernetes cluster itself as an annotation named a last applied configuration.
- So remember that this is only done when you use the apply command.
- The kubectl create or replace command do not store the last applied configuration like this.
- So you must bear in mind not to mix the imperative and declarative approaches while managing the Kubernetes objects.
- So once you use the applied command, going forward, whenever a change is made the apply command compares all three sections.
- The local part definition file, the live object configuration, and the last applied configuration stored within the live object configuration file, for 
  deciding what changes are to be made to the live configuration, similar to what we saw in the previous slide.

***
# Schedulers
## Manual Scheduling
![how scheduler works](https://github.com/007chiragshah/Kubernetes/assets/131476637/e7994a5a-49c8-4273-b7e3-872759252b66)

- What do you do when you do not have a scheduler in your cluster?
- You probably do not want to rely on the built-in scheduler, and instead want to schedule the pod yourself.
- So how exactly does a scheduler work in the backend?
- Let's start with a simple pod definition file.
- Every pod has a field called Node Name that, by default, is not set.
- You don't typically specify this field when you create the pod manifest file. Kubernetes adds it automatically.
- The scheduler goes through all the pods and looks for those that do not have this property set.
- Those are the candidates for scheduling. It then identifies the right node for the pod by running the scheduling algorithm.
- Once identified, it schedules the pod on the node by setting the node name property to the name of the node by creating a binding object.

### No Schedular
![no schedular](https://github.com/007chiragshah/Kubernetes/assets/131476637/8b1c0463-7e82-48a4-9e7e-5c0a5818965c)

- So if there is no scheduler to monitor and schedule nodes, what happens?
- The pods continue to be in a pending state. So what can you do about it?
- You can manually assign pods to nodes yourself.
- Well, without a scheduler, the easiest way to schedule a pod is to simply set the node name field to the name of the node in your pod specification 
  file while creating the pod.
- The pod then gets assigned to the specified node.
- You can only specify the node name at creation time.

![no schedular_post](https://github.com/007chiragshah/Kubernetes/assets/131476637/5b343972-58f9-4331-88d7-9b5a21fc03a2)

- What if the pod is already created and you want to assign the pod to a node? Kubernetes won't allow you to modify the node name property of a pod, so 
  another way to assign a node to an existing pod is to create a binding object and send a POST request to the pod's binding API, thus mimicking what the 
  actual scheduler does.
- In the binding object, you specify a target node with the name of the node, then send a POST request to the pod's binding API with the data set to the 
  binding object in a JSON format.
- So you must convert the YAML file into its equivalent JSON form.

***
## Labels and Selector
- Labels and selectors are a standard method to group things together.
- Say, you have a set of different species a user wants to be able to filter them based on different criteria, such as based on their class or kind
  if they are domestic or wild or say, by their color.
- And not just group, you want to be able to filter them based on criteria such as all green animals or with multiple criteria such as everything green
  that is also a bird.
- Whatever that classification may be, you need the ability to group things together and filter them based on your needs and the best way to do that is 
  with labels.
- Labels are properties attached to each item so you add properties to each item for their class, kind, and color.
- Selectors help you filter these items.
- For example, when you say class equals mammal, we get a list of mammals, and when you say color equals green, we get the green mammals.
- We see labels in selectors used everywhere, such as the keywords you tag to YouTube videos or blogs that help users filter and find the right content.
= We see labels added to items in an online store that help you add different kinds of filters to view your products.
- So, how are labels and selectors used in Kubernetes?

![labels_selector](https://github.com/007chiragshah/Kubernetes/assets/131476637/6fab0902-cce6-4496-8532-9b7c59658da2)

- We have created a lot of different types of objects in Kubernetes, pods, services, replica sets, deployments, et cetera.
- For Kubernetes, all of these are different objects. Over time, you may end up having hundreds or thousands of these objects in your cluster.

![filters](https://github.com/007chiragshah/Kubernetes/assets/131476637/dc63cd65-1fd9-4722-8768-5132c400d41f)

- Then you will need a way to filter and view different objects by different categories, such as to group objects by their type or view objects by 
  application or by their functionality.
- Whatever it may be, you can group and select objects using labels and selectors.
- For each object, attach labels as per your needs, like app, function, et cetera.

![Labels](https://github.com/007chiragshah/Kubernetes/assets/131476637/524235cb-c63b-454b-af7c-834902f0e718)

- Then, while selecting, specify a condition to filter specific objects.
- For example, app equals app one.
- So how exactly do you specify labels in Kubernetes?

![labels_yamlfil](https://github.com/007chiragshah/Kubernetes/assets/131476637/69e51cd5-7ab0-42aa-914c-35678d9bec20)

- In a pod definition file, under metadata, create a section called labels.
- Under that, add the labels in a key value format like this.
- You can add as many labels as you like.

![select_kubectl](https://github.com/007chiragshah/Kubernetes/assets/131476637/3b7518c6-6c6e-4d14-8a8a-912dc811c355)

- Once the pod is created, to select the pod with the labels, use the cube control get pods command along with the selector option and specify the 
  condition like app equals app one.
- Now, this is one use case of labels and selectors.
- Kubernetes objects use labels and selectors internally to connect different objects together.

![replica_set](https://github.com/007chiragshah/Kubernetes/assets/131476637/6933f3cf-58b4-4f09-bf18-b2150d1139bf)

- For example, to create a replica set consisting of three different pods, we first label the pod definition and use selector in a replica set to group 
  the pods.
- In a replica set definition file, you will see labels defined in two places.
- Note that this is an area where beginners tend to make a mistake.
- The labels defined under the template section are the labels configured on the pods.
- The labels you see at the top are the labels of the replica set itself.
- We are not really concerned about the labels of the replica set for now because we are trying to get the replica set to discover the pod.
- The labels on the replica set will be used if you were to configure some other object to discover the replica set. 
- In order to connect the replica set to the pod, we configure the selector field under the replica set specification to match the labels defined on the 
  pod.
- A single label will do if it matches correctly.
- However, if you feel there could be other pods with the same label but with a different function, then you could specify both the labels to ensure that 
  the right parts are discovered by the replica set.
- On creation, if the labels match, the replica set is created successfully.
- It works the same for other objects like a service.
- When a service is created, it uses the selector defined in the service definition file to match the labels set on the pods in the replica set 
  definition file.
- Finally, let's look at annotations.
- While labels and selectors are used to group and select objects, annotations are used to record other details for informatory purpose.
- For example, tool details like name, version, build information, et cetera, or contact details, phone numbers, email IDs, et cetera that may be used 
  for some kind of integration purpose.

***
## Taints and Tolerations
- we will discuss about the pod-to-node relationship and how you can restrict what pods are placed on what nodes.
- The concept of taints and tolerations can be a bit confusing for beginners.
- So we will try to understand what they are using an analogy of a bug approaching a person.
- Now, my apologies in advance, but this is the best I could come up with.
- To prevent the bug from landing on the person, we spray the person with a repellent spray or a taint as we will call it in this lecture.
- The bug is intolerant to the smell so on approaching the person, the taint applied on the person throws the bug off.
- However, there could be other bugs that are tolerant to this smell, and so the taint doesn't really affect them and so they end up landing 
  on the person.
- So there are two things that decide if a bug can land on a person: 1. the taint on the person, and 2. the bug's toleration level to that   
  particular taint.

![taint_tolerant](https://github.com/007chiragshah/Kubernetes/assets/131476637/93ea2158-dfce-48c8-b3c3-96ac909a8b97)

- Getting back to Kubernetes the person is a node and the bugs are pods.
- Now, taints and tolerations have nothing to do with security or intrusion on the cluster.
- Taints and tolerations are used to set restrictions on what pods can be scheduled on a node.
- Let us start with a simple cluster with three worker nodes.
- The nodes are named one, two, and three. We also have a set of pods that are to be deployed on these nodes.
- Let's call them A, B, C, and D.
- When the pods are created, Kubernetes scheduler tries to place these pods on the available worker nodes.
- As of now, there are no restrictions or limitations and as such, the scheduler places the pods across all of the nodes to balance them out 
  equally.
- Now, let us assume that we have dedicated resources on node one for a particular use case or application.
- So we would like only those pods that belong to this application to be placed on node one.
- First, we prevent all pods from being placed on the node by placing a taint on the node.


- Let's call it blue. By default, pods have no tolerations, which means unless specified otherwise, none of the pods can tolerate any taint.
- So in this case, none of the pods can be placed on node one, as none of them can tolerate the taint blue.
- This solves half of our requirement. No unwanted pods are going to be placed on this node.
- The other half is to enable certain pods to be placed on this node.
- For this we must specify which pods are tolerant to this particular taint.
- In our case, we would like to allow only pod D to be placed on this node. So we add a toleration to pod D. pod D is now tolerant to blue.
- So when the scheduler tries to place this pod on node one, it goes through.
- Node one can now only accept pods that can tolerate the taint blue. So with all the taints and tolerations in place, this is how the pods  
  would be scheduled.
- The scheduler tries to place pod A on node one, but due to the taint it is thrown off and it goes to node two.
- The scheduler then tries to place pod B on node one, but again, due to the taint, it is thrown off and is placed on node three, which 
  happens to be the next free node.
- The scheduler then tries to place pod C to the node one.
- It is thrown off again and ends up on node two.
- And finally the scheduler tries to place pod D on node one.
- Since the pod is tolerant to node one, it goes through.
- So remember, taints are set on nodes and tolerations are set on pods.

### How to apply taints ?
![How_taints](https://github.com/007chiragshah/Kubernetes/assets/131476637/91573d32-f473-489e-9e1b-d8eb7055114f)

- Use the kubectl taint nodes command to taint a node specify the name of the node to taint followed by the taint itself, which is a key value 
  pair.
- For example, if you would like to dedicate the node to pods in application blue, then the key value pair would be app=blue.
- The taint effect defines what would happen to the pods if they do not tolerate the taint.
- There are three taint effects:
  1. no schedule - which means the pods will not be scheduled on the node, which is what we have been discussing. 
  2. Prefer no schedule - which means the system will try to avoid placing a pod on the node, but that is not guaranteed.
  3. no execute - which means that new pods will not be scheduled on the node and existing pods on the node, if any, will be evicted
                  if they do not tolerate the taint.
- These pods may have been scheduled on the node before the taint was applied to the node.
- An example command would be to taint node one with the key value pair app=blue and an effect of no schedule.

### How to apply tolerations ?
![tolerance](https://github.com/007chiragshah/Kubernetes/assets/131476637/b813a87d-a845-412c-9b23-41fadace5c46)

- To add a toleration to a pod, first pull up the pod definition file.
- In the spec section of the pod definition file, add a section called, 'tolerations', move the same values used while creating the taint.
- Under this section, the key is app operator is equal value is blue, and the effect is no schedule.
- And remember, all of these values need to be encoded in double codes.
- When the pods are now created or updated with the new tolerations, they are either not scheduled on nodes or evicted from the existing nodes
  depending on the effect set.
- Let us try to understand the no execute taint effect in a bit more depth.
- In this example, we have three nodes running some workload.
- We do not have any taints or tolerations at this point,
- so they're scheduled this way.
- We then decided to dedicate node one for a special application, and as such, we taint the node with the application name and add a 
  toleration to the pod that belongs to the application, which happens to be pod D in this case. While tainting the node, we set the taint 
  effect to no execute, and as such, once the taint on the node takes effect, it evicts pod C from the node, which simply means that the pod 
  is killed.
- The pod D continues to run on the node as it has a toleration to the taint blue.
- Now, going back to our original scenario where we have taints and tolerations configured.
- Remember taints and tolerations are only meant to restrict nodes from accepting certain pods.

![taint_blue](https://github.com/007chiragshah/Kubernetes/assets/131476637/ff17d2f1-74f2-4b09-8e7c-a72961a1e733)

- In this case, node one can only accept pod D, but it does not guarantee that pod D will always be placed on node one.
- Since there are no taints or restrictions applied on the other two nodes, pod D may very well be placed on any of the other two nodes.
- So remember, taints and tolerations does not tell the pod to go to a particular node.
- Instead, it tells the node to only accept pods with certain tolerations.
- If your requirement is to restrict a pod to certain nodes, it is achieved through another concept called as node affinity, which we will 
  discuss in the next lecture.
- Finally, while we are on this topic, let us also take a look at an interesting fact.
- So far we have only been referring to the worker nodes.
- But we also have master nodes in the cluster, which is technically just another node that has all the capabilities of hosting a pod, plus it 
  runs all the management software.
- Now, I'm not sure if you noticed the scheduler does not schedule any pods on the master node. Why is that?

![Master_Node](https://github.com/007chiragshah/Kubernetes/assets/131476637/642b76c0-44f6-4686-b30e-76223731b216)

- When the Kubernetes cluster is first set up, a taint is set on the master node automatically that prevents any pods from being scheduled on 
  this node.
- You can see this, as well as modify this behavior, if required.
- However, a best practice is to not deploy application workloads on a master server.
- To see this taint, run a kubectl describe node command with cube master as the node name and look for the taint section.
- You will see a taint set to not schedule any pods on the master node.

***
## Node Selectors
![node_Selector](https://github.com/007chiragshah/Kubernetes/assets/131476637/0f52cdea-a0da-456d-bf89-5861513681fa)

- we will talk about node selectors in Kubernetes. Let us start with a simple example.
- You have a three node cluster of which two are smaller nodes with lower hardware resources, and one of them is a larger node configured with 
  higher resources.
- You have different kinds of workloads running in your cluster.
- You would like to dedicate the data processing workloads that require higher horsepower to the larger node as that is the only node that 
  will not run out of resources in case the job demands extra resources.
- However, in the current default setup, any pods can go to any nodes.
- So, pod C in this case, may very well end up on nodes two or three, which is not desired. To solve this, we can set a limitation on the pods 
  so that they only run on particular nodes.
- There are two ways to do this. The first is using node selectors which is the simple and easier method.
- For this, we look at the pod definition file we created earlier.

![Node_select_yml](https://github.com/007chiragshah/Kubernetes/assets/131476637/84c220c3-64cc-4b7b-81a2-c73307f90fd4)

- This file has a simple definition to create a pod with a data processing image.
- To limit this pod to run on the larger node, we add a new property called node selector to the spec section and specify the size as large.
- But wait a minute, where did the size large come from and how does Kubernetes know which is the large node?
- The key value pair of size and large are in fact labels assigned to the nodes.
- The scheduler uses these labels to match and identify the right node to place the pods on.
- Labels and selectors are a topic we have seen many times throughout this Kubernetes course
- such as with services, replica sets, and deployments.
- To use labels in a node selector like this, you must have first labeled your nodes prior to creating this pod.
- So, let us go back and see how we can label the nodes.

![Label_nodes](https://github.com/007chiragshah/Kubernetes/assets/131476637/be2a5975-6de5-4188-9d4f-b2bd80379f4e)

- To label a node, use the command cube control label nodes followed by the name of the node and the label in a key value pair format.
- In this case, it would be cube control label nodes node one followed by the label in a key value format such as size=large.
- Now that we have labeled the node, we can get back to creating the pod.
- This time with the node selector set to a size of large.
- When the pod is now created, it is placed on node one as desired.

### Node Selector Limitations
![Node_selector_def](https://github.com/007chiragshah/Kubernetes/assets/131476637/cf9eefb1-7dd3-44d9-b658-15a4d5caf87c)

- Node selectors served our purpose, but it has limitations. We used a single label and selector to achieve our goal here.
- But what if our requirement is much more complex?
- For example, we would like to say something like place the pod on a large or medium node, or something like place the pod on any notes
  that are not small.
- You cannot achieve this using node selectors.
- For this, node affinity and anti-affinity features were introduced and we will look at that next.

***
## Node Affinity
![NodeAffinity](https://github.com/007chiragshah/Kubernetes/assets/131476637/2db56d77-5ecf-4de6-abe4-99c26e107b35)

- The primary purpose of node affinity feature is to ensure that pods are hosted on particular nodes, in this case to ensure the large data 
  processing pod ends up on node one.
- In the previous lecture, we did this easily using node selectors.
- We discussed that you cannot provide advanced expressions like or or not with node selectors.
- The node affinity feature provides us with advanced capabilities to limit pod placement on specific nodes. With great power comes great 
  complexity, so the simple node selector specification will now look like this with node affinity although both does exactly the same thing.
- Place the pod on the large node.
- Let us look at it a bit closer. Under spec you have affinity and then node affinity under that And then you have a property that looks like 
  a sentence called, required during scheduling, ignored during execution. 
- No description needed for that.
- And then you have the node selector terms, that is an array, and that is where you will specify the key and value pairs.
- The key value pairs are in the form key, operator and value, where the operator is in.
- The in operator ensures that the pod will be placed on a node whose label size has any value in the list of values specified here?
- In this case, it is just one called large.
- If you think your pod could be placed on a large or a medium node, you could simply add the value to the list of values like this.
- You could use the node in operator to say something like, size not in small,
- where node affinity will match the nodes with a size not set to small.
- We know that we have only set the label size to large and medium nodes.
- The smaller nodes don't even have the label set so we don't really have to even check the value of the label.
- As long as we are sure we don't set a label size to the smaller node, using the exist operator will give us the same result.

![Exist_operator](https://github.com/007chiragshah/Kubernetes/assets/131476637/173d58f0-98e1-4893-acf0-f6a26f7fc600)

- The exist operator will simply check if the label size exists on the nodes, and you don't need the value section for that as it does not 
  compare the values.
- There are a number of other operators as well.
- Check the documentation for specific details.

### Node Affinity Types
![Node_Affinity_Types](https://github.com/007chiragshah/Kubernetes/assets/131476637/9591a3f5-b4ff-41b6-a046-e0cd3d433b04)

- Now, we understand all of this and we're comfortable with creating a pod with specific affinity rules.
- When the pods are created, these rules are considered and the pods are placed onto the right nodes.
- But what if node affinity could not match a node with a given expression?
- In this case, what if there are no nodes with the label called size? Say we had the labels and the pods are scheduled.
- What if someone changes the label on the node at a future point in time? will the pod continue to stay on the node?
- All of this is answered by the long sentence like property under node affinity, which happens to be the type of node affinity.
- The type of node affinity defines the behavior of the scheduler with respect to node affinity and the stages in the life cycle of the pod.
- There are currently two types of node affinity available required during scheduling, ignored during execution and preferred during 
  scheduling, ignored during execution.
- And there are additional types of node affinity planned as of this recording. Required during scheduling, required during execution.
- We will now break this down to understand further.
- We will start by looking at the two available affinity types.

![Node_afinity_type_avail](https://github.com/007chiragshah/Kubernetes/assets/131476637/55476c61-4f76-4c70-a384-5d8fab8afa2c)

- There are two states in the lifecycle of a pod when considering node affinity, during scheduling and during execution.
- During scheduling is the state where a pod does not exist and is created for the first time.
- We have no doubt that when a pod is first created the affinity rules specified are considered to place the pods on the right nodes.
- Now, what if the nodes with matching labels are not available? For example, we forgot to label the node as large.
- That is where the type of node affinity used comes into play.
- If you select the required type, which is the first one, the scheduler will mandate that the pod be placed on a node with a given affinity   
  rules.
- If it cannot find one, the pod will not be scheduled. This type will be used in cases where the placement of the pod is crucial. If a 
  matching node does not exist the pod will not be scheduled.
- But let's say the pod placement is less important than running the workload itself. In that case, you could set it to preferred and in cases 
  where a matching node is not found, the scheduler will simply ignore node affinity rules and place the pod on any available node.
- This is a way of telling the scheduler, "Hey, try your best to place the pod on matching node." But if you really cannot find one, just 
  place it anywhere.
- The second part of the property or the other state is during execution.
- During execution is the state where a pod has been running and a change is made in the environment that affects node affinity, such as a 
  change in the label of a node.
- For example, say an administrator removed the label we set earlier called size equals large from the node.
- Now what would happen to the pods that are running on the node?
- As you can see, the two types of node affinity available today has this value set to ignored, which means pods will continue to run and any 
  changes in node affinity will not impact them once they are scheduled.
- The new types expected in the future only have a difference in the during execution phase.
- A new option called required during execution is introduced which will evict any pods that are running on nodes that do not meet affinity 
  rules.

![node_affinity_type3](https://github.com/007chiragshah/Kubernetes/assets/131476637/a7de3aea-4dc3-497f-8662-0b457dfd6cff)

- In the earlier example, a pod running on the large node will be evicted or terminated if the label large is removed from the node.

***
## Node affinity vs Taints and tolerations
- Now that we have learned about taints, and tolerations, and node affinity, let us tie together the two concepts through a fun exercise.
- We have three nodes and three pods each in three colors, blue, red, and green.
- The ultimate aim is to place the blue pod in the blue node, the red pod in the red node, and likewise for green.
- We are sharing the same Kubernetes cluster with other teams.
- So there are other pods in the cluster as well as other nodes.
- We do not want any other pod to be placed on our node Neither do we want our pods to be placed on their nodes.

### Let us first try to solve this problem using taints and tolerations.

![Taints_tolerations](https://github.com/007chiragshah/Kubernetes/assets/131476637/70ecc248-4a22-46ae-8f40-d4b8d1b123b3)

- We apply a taint to the nodes marking them with their colors, blue, red, and green, and we then set a toleration on the pods to tolerate the respective
  colors.
- When the pods are now created, the nodes ensure they only accept the pods with the right toleration.
- So the green pod ends up on the green node, and the blue pod ends up on the blue node.
- However, taints and tolerations does not guarantee that the pods will only prefer these nodes.
- So the red node ends up on one of the other nodes that do not have a taint or toleration set.
- This is not desired.

### Let us try to solve the same problem with node affinity.
- With node affinity, we first label the nodes with their respective colors, blue, red, and green.

![NodeAffinity](https://github.com/007chiragshah/Kubernetes/assets/131476637/9332b388-7a68-48c8-b828-3a9c5d427996)

- We then set node selectors on the pods to tie the pods to the nodes.
- As such, the pods end up on the right nodes.
- However, that does not guarantee that other pods are not placed on these nodes.
- In this case, there is a chance that one of the other pods may end up on our nodes.
- This is not something we desire.

### combined Node Affinity and Taints Tolerations
![TT_NA](https://github.com/007chiragshah/Kubernetes/assets/131476637/4fb111a4-d9c3-4c9b-b500-e4ca8ac38f18)

- As such, a combination of taints, and tolerations, and node affinity rules can be used together to completely dedicate nodes for specific pods.
- We first use taints and tolerations to prevent other pods from being placed on our nodes, and then we use node affinity to prevent our pods from being
  placed on their nodes.

***
## Resource Requirement
- Let us start by looking at a three node Kubernetes cluster.
- Each node has a set of CPU and memory resources available.
- Now every pod requires a set of resources to run.
- In this case, for example, this pod requires two CPUs and one memory unit.

![2CPU](https://github.com/007chiragshah/Kubernetes/assets/131476637/ee1305ad-6e12-4ab7-bfcc-1296945c69be)

- Now whenever a pod is placed on a node, it consumes the resources available on that node.
- Now as we have discussed before, it is the Kubernetes scheduler that decides which node a pod goes to.
- The scheduler takes into consideration the amount of resources required by a pod and those available on the nodes and identifies the best node to place 
  a pod on.

![2NodeFull](https://github.com/007chiragshah/Kubernetes/assets/131476637/a08b2eff-c754-440f-88f6-e8a0012072b5)

- In this case, the scheduler schedules a new pod on node two because there are sufficient resources available on that node.
- If nodes have no sufficient resources available, the scheduler avoids placing the pod on those nodes and instead places the pod on one where sufficient 
  resources are available.

![pod_pending](https://github.com/007chiragshah/Kubernetes/assets/131476637/827ab70c-311e-4208-a570-f1a6f4e64802)

- And if there is no sufficient resources available on any of the nodes, then the scheduler holds back scheduling the pod.
- And you will see the pod in a pending state.
- And if you look at the events using the kubectl describe pod command, you will see there is an insufficient CPU.

### resource Request
![REsource_request](https://github.com/007chiragshah/Kubernetes/assets/131476637/48cb588b-5945-415b-94ea-12c59ca476ef)

- Now let us now focus on the resource requirements for each pod.
- So what are these blocks and what are their values?
- Now you can specify the amount of CPU and memory required for a pod when creating one.
- For example, it could be one CPU and one gibibyte of memory.
- And this is known as the resource request for a container.
- So the minimum amount of CPU or memory requested by the container.
- So when the scheduler tries to place the pod on a node, it uses these numbers to identify a node which has sufficient amount of resources available.
- So to do this in the sample pod-definition file, all you need to do is add a section called resources under which add requests and specify the new 
  values for memory and CPU usage.
- In this case, I studied to four gibibyte of memory and two counts of CPU.

### Resource CPU
![resource_cpu](https://github.com/007chiragshah/Kubernetes/assets/131476637/6ae0336d-2a37-4020-a182-2c9d0d6d40f5)

- So when the scheduler gets a request to place this pod, it looks for a node that has this amount of resources available.
- And when the pod gets placed on a node, the pod gets a guaranteed amount of resources available for it.
- So what does one count of CPU really mean?
- Now you can specify any value as low as 0.1.
- So 0.1 CPU can also be expressed as 100m, where m stands for milli. And you can go as low as 1m, but not lower than that.
- Now one count of CPU is equivalent to one vCPU. So that's one vCPU in AWS.
- So if you're looking at the AWS cloud or it could be referred to as one core in GCP or Azure or one hyperthread on other systems.
- And you could request a higher number of CPUs for the container provided your nodes are sufficiently funded.
- In this example, I have set it to five.

### Resource Memory
![resource_memory](https://github.com/007chiragshah/Kubernetes/assets/131476637/1dc2c2d4-4f78-481b-a609-7b853b8843ea)

- Now similarly with memory, you could specify 256 mebibyte using the Mi suffix or specify the same value in memory like this.
- Does the full number, the whole number, and/or specify the same value in memory like this as m, or use the suffix G for gigabyte.
- So note the difference between G and Gi.
- So G is gigabyte and it refers to 1,000 megabytes, whereas Gi refers to gibibyte and that would be equal into 1,024 mebibytes.
- So the same applies to megabyte and mebibyte, and kilobyte and kibibyte.

### Resource Limit
![resource_Limit](https://github.com/007chiragshah/Kubernetes/assets/131476637/62ab5f01-66b9-46d2-a767-0bbca950a53c)

- Now let's look at a container running on a node And by default, a container has no limit to the resources it can consume on a node.
- So say a container that's part of a pod starts with one CPU on a node, it can go up and consume as much resources as it requires and that suffocates 
  the native processes on the node or other containers of resources.
- However, you can set a limit for the resource usage on these pods.
- For example, if you set a limit of one vCPU to the containers, a container will be limited to consume only one vCPU from that node. So the same goes 
  with memory.
- For example, you can set a limit of 512 mebibyte on containers like this.
- Now you can specify the limits under the limits section, under the resources section in your pod-definition file.
- So here, specify the new limits for memory and CPU like this.
- Now when the pod is created, Kubernetes sets new limits for the container.
- And remember that the limits and requests are set for each container within a pod.
- So if there are multiple containers, then each container can have a request or limit set for its own.

### Limit Exceed
![Exceed_limit](https://github.com/007chiragshah/Kubernetes/assets/131476637/d4e3293f-779a-4284-b1cd-d1ca8ba7f581)

- So what happens when a pod tries to exceed resources beyond its specified limit?
- In case of the CPU, the system throttles the CPU so that it does not go beyond the specified limit.
- A container cannot use more CPU resources than its limit.
- However, this is not the case with memory.

![pod_terminates](https://github.com/007chiragshah/Kubernetes/assets/131476637/541f7fb0-adbd-40aa-8fed-c6ecade57426)

- A container can use more memory resources than its limit.
- So if a pod tries to consume more memory than its limit constantly, the pod will be terminated and you'll see that the pod terminated with an OOM error 
  in the logs or in the output of the described command when you run it.
- So that's what is OOM refers to out of memory kill.

### Default Behaviour
![default_behave](https://github.com/007chiragshah/Kubernetes/assets/131476637/bb0b8df9-037e-43fd-bda4-244a3896acda)

- So by default, Kubernetes does not have a CPU or memory request or limit set.
- So this means that any pod can consume as much resource as required on any node and suffocate other pods or processes that are running on the node of 
  resources.
- So this is very, very important to note.

### Behaviour - CPU
![CPU _behave](https://github.com/007chiragshah/Kubernetes/assets/131476637/9b378d67-cfbc-4733-99fd-bc991794d5e9)

- Let's say there are two pods competing for CPU resources on the cluster.
- And when I say pod, I mean a container within a pod, right?
- So just keep that in mind.
- So without a resource or limit set, one pod can consume all the CPU resources on the node and prevent the second part of required resources.
- So of course this is not ideal.
- Now let's look at another case where we have no request specified, but we do have limits specified.
- In this case, Kubernetes automatically sets requests to the same as limits.
- For example, request and limits are assumed to be three, in this case, and each pod is guaranteed three vCPUs and no more than that as 
  limits are also set to the same.
- The next one is where requests and limits are set.
- In this case, each pod gets a guaranteed number of CPU requests, which is one vCPU and can go up to the limits that are defined
  which is three vCPU, but not more.
- So this might look to be the most ideal scenario.
- However, the issue is that if pod one needs more CPU cycles for some reason and pod two isn't really consuming that many CPU cycles, then we 
  don't want to limit pod one of CPU, right?
- So we'd like to allow pod one to use the available CPU cycles as long as pod two doesn't really need it.
- So if there are sufficient CPU cycles available on the system, then why not let the pods use them, right?
- So we don't want to unnecessarily limit resources of CPU cycles.
- So that is not really the ideal scenario and that's where the last scenario comes in.
- So setting requests but no limits.
- In this case, because requests are set, each pod is guaranteed one vCPU.
- However, because limits are not set when available, any pod can consume as many CPU cycles as available.
- But at any point in time, if pod two is requires additional CPU cycles or whatever it has requested, then it will be guaranteed it's 
  requested CPU cycle.
- So this is the most ideal setup.
- Of course, there are cases where you absolutely may want to limit a pod of resources and in that case you may set limits.
- For example, a good use case for setting limits is our labs themselves where all the labs that you guys have been going through and 
  accessing in as part of this course, they are hosted as containers on a cluster, right?
- And since it's made accessible to public and users can run any kind of workload that they want, we set limits to prevent a user from 
  misusing the infrastructure to let's say perform Bitcoin mining or other resource consuming activities.
- So that works for us in that case.
- But in your case, if you don't want to restrict your application to consume additional CPU if needed, then you could consider not setting 
  limits.
- But remember, if you were to do that, you need to make sure that all the pods have some requests set because that's the only way a pod will 
  have resources guaranteed when there are no limits set for other pods, right?
- So if there is any pod that has no request set and there are no limits set for all the other pods, then it's possible that any pod could 
  consume all of the memory, all the CPU that's available on the node and starve the pod that has no request defined.
- So just make sure that you'll have set requests for all the nodes.
- So a couple of things to note, the requests then limits may be different for each pod, but for the sake of simplicity, we are assuming that  
  it's the same for both pods in these examples that I'm sharing here, right?
- But you can have absolutely different requests or limits set for each containers within each pod.
- So also note that these recommendations are just for CPU.

### Behaviour Memory

![Memory Behaviour](https://github.com/007chiragshah/Kubernetes/assets/131476637/5b814c97-38e1-4920-8b2a-3298f8daf4e7)

- So let's look at how it works for memory next.
- So it's kind of similar.
- So if you look at the memory, let's say there are two, in the first case, there are two pods competing for memory resources on the cluster.
- And without a resource or limit set, one pod can consume all the memory resources on the node and prevent the second part of required 
  resources. So this is not ideal.
- Now let's look at the case where we have no requests specified, but we do have limits specified. And in this case, container is  
  automatically sets request to the same as limits.
- So for example, our request and limits are assumed to be three gibibytes in this case.
- And each pod is guaranteed three gibibytes and no more as limits is also the same.
- The next one is where requests and limits are set.
- In this case, each pod gets a guaranteed amount of memory which is one gibibyte and can go up to the limits defined which is three 
  gibibytes, but not more.
- And the last one is setting requests but no limits.
- In this case, because requests are set, each pod is guaranteed one gibibyte.
- However, because limits are not set when available, any pod can consume as much memory as available.
- And if pod two requests more memory to free up pod one, the only option available is to kill it.
- You know, because unlike CPU, we cannot throttle memory.
- Once memory is assigned to a pod, the only way to kind of retrieve it is to kill the pod and free up all the memory that are used by it.

### Limit Range
![LimitRange](https://github.com/007chiragshah/Kubernetes/assets/131476637/326b31a5-f788-4f28-b4e7-a5afda6a5a3f)

- Okay, so now as we discussed before, by default, Kubernetes does not have resource requests or limits configured for pods.
- But then how do we ensure that every pod created has some default set?
- Now this is possible with limit ranges.
- So limit ranges can help you define default values to be set for containers in pods that are created without a request or limit specified in 
  the pod-definition files.
- This is applicable at the name space level. So remember that. And this is an object.
- So you create a definition file with the apiVersion set to v1, kind set to LimitRange, and we'll give it a name cpu-resource-constraint.
- We then set the default limit to 500m, defaultRequests to the same as well.
- We will also specify a max cpu as one and a minimum as 100m.
- So the max refers to the maximum limit that can be set on a container in a pod and minimum refers to the minimum request a container in a 
  pod can make.
- So these are of course some example values, not a recommendation or anything.
- So you must set whatever is best for your applications.
- So the same goes for memory.
- Use memory instead of CPU and specify the defaults and max and main values in this form.
- Note that these limits are enforced when a pod is created.
- So if you create or change a limit range, it does not affect existing pods.
- It'll only affect newer pods that are created after the limit range is created or updated.

### Resource Quota
![Resource_quota](https://github.com/007chiragshah/Kubernetes/assets/131476637/32bd7b50-7138-4b01-9a70-156941e9e140)

- And finally, is there any way to restrict the total amount of resources that can be consumed by applications deployed in a Kubernetes 
  cluster For example, if we had to say that all the pods together shouldn't consume more than this much of CPU or memory, what we could do is 
  create quotas at a namespace level.
- So a resource quota is a namespace level object that can be created to set hard limits for requests and limits.
- In this example, this resource quota limits the total requested CPU in the current namespace to four and memory to four gibibyte.
- And it defines a maximum limit of CPU consumed by all the pods together to be 10 and memory to be 10 gibibyte as well, right?
- So that's another option that can be explored.

***
## Deamon Sets
![daemon_set](https://github.com/007chiragshah/Kubernetes/assets/131476637/ad51bcdd-b486-40f2-9856-dfe6d0523ddf)


- So far we have deployed various pods on different nodes in our cluster.
- With the help of ReplicaSets and deployments we made sure multiple copies of our applications are made available across various different worker nodes.
- DaemonSets are like ReplicaSets, as in it helps you deploy multiple instances of pods. But it runs one copy of your pod on each node in your cluster.
- Whenever a new node is added to the cluster, a replica of the pod is automatically added to that node and when a node is removed the pod is 
  automatically removed.
- The DaemonSet ensures that one copy of the pod is always present in all nodes in the cluster.


### Daemon Set - Use Cases
- So what are some use cases of DaemonSets?

![Daemon-Use-cases](https://github.com/007chiragshah/Kubernetes/assets/131476637/005485bc-a69e-4876-b7f0-9c7f2dabb364)

- Say you would like to deploy a monitoring agent or log collector on each of your nodes in the cluster, so you can monitor your cluster better.
- A DaemonSet is perfect for that as it can deploy your monitoring agent in the form of a pod in all the nodes in your cluster.
- Then you don't have to worry about adding or removing monitoring agents from these nodes when there are changes in your cluster as the DaemonSet will 
  take care of that for you.
- Earlier, while discussing the Kubernetes architecture, we learned that one of the worker node components that is required on every node in the cluster
  is a kube-proxy.
- That is one good use case of DaemonSets.
- The kube-proxy component can be deployed as a DaemonSet in the cluster.
- Another use case is for networking. Networking solutions like Vivenet requires an agent to be deployed on each node in the cluster.
- We will discuss about networking concepts in much more detail later during this course, but I just wanted to point it out here for now.

### Definition file for Daemon Sets
![deamonset-definition](https://github.com/007chiragshah/Kubernetes/assets/131476637/053a6bd0-543a-4d76-a345-57fcc2b9eaaf)

- Creating a DaemonSet is similar to the ReplicaSet creation process.
- It has nested pod specification under the template section and selectors to link the DaemonSet to the pods.
- A DaemonSet definition file has a similar structure.
- We start with the API version, kind, metadata and spec.
- The API version is apps we want, kind is DaemonSet instead of ReplicaSet.
- We will set the name to Monitoring Daemon.
- Under spec, you have a selector and a pod specification template.
- It's almost exactly like the ReplicaSet definition, except that the kind is a DaemonSet.
- Ensure the labels in the selector matches the ones in the pod template.
- Once ready, create the DaemonSet using the kube control, Create DaemonSet command.
- To view the create DaemonSet run the kube control, Get DaemonSet command. And of course, to view more details, run the kube control, 
  Describe DaemonSet command.

### how does a DaemonSet work?
![deamon_Set_work](https://github.com/007chiragshah/Kubernetes/assets/131476637/994b8eba-6acf-45b8-a52a-9d6d116ef9b6)

- How does it schedule pods on each node and how does it ensure that every node has a pod?
- If you were asked to schedule a pod on each node in the cluster, how would you do it?
- In one of the previous lectures in this section we discussed that we could set the node name property on the pod to bypass the scheduler
  and get the pod placed on a node directly.
- So that's one approach. On each pod set the node name property in its specification before it is created.
- And when they are created they automatically land on the respective nodes.
- So that's how it used to be until Kubernetes version 1.12.
- From version 1.12 onwards the DaemonSet uses the default scheduler and node affinity rules that we learned in one of the previous lectures 
 to schedule pods on nodes.

***
## Static Pods
![Static-Node](https://github.com/007chiragshah/Kubernetes/assets/131476637/31c57274-fc16-41ee-a763-1db201516b2d)

- Earlier in this course, we talked about the architecture and how the kubelet functions as one of the many control plane components in 
  Kubernetes.
- The kubelet relies on the kube API server for instructions on what parts to load on its node, which was based on a decision made by the 
  kube scheduler which was stored in the etcd data store.
- What if there was no kube API server and kube scheduler and no controllers and no etcd cluster?
- What if there was no master at all? What if there were no other nodes?
- What if you're all alone in the sea by yourself, not part of any cluster?
- Is there anything that the kublet can do as the captain on the ship? Can it operate as an independent node?
- If so, who would provide the instructions required to create those pod?
- Well, the kubelet can manage a node independently. 
- On the ship host we have the kubelet installed, and of course we have Docker as well to run containers.
- There is no Kubernetes cluster, so there are no kube API server or anything like that.
- The one thing that the kubelets knows to do is create pods.
- But we don't have an API server here to provide pod details.
- By now we know that to create a pod you need the details of the pod in a pod definition file.
- But how do you provide the pod definition file to the kubelet without a kube API server?
- You can configure the kubelet to read the pod definition files from a directory on the server designated to store information about pods.
- Place the pod definition files in this directory.
- The kubelet periodically checks this directory for files, reads these files, and creates pods on the host.
- Not only does it create the pod, it can ensure that the pod stays alive.
- If the application crashes, the kubelet attempts to restart it.
- If you make a change to any of the file within this directory, the kubelet recreates the pod for those changes to take effect.
- If you remove a file from this directory, the pod is deleted automatically.
- So these pods that are created by the kubelet on its own, without the intervention from the API server or rest of the Kubernetes cluster 
  components, are known as static pods.
- Remember, you can only create pods this way. You cannot create replica sets or deployments or services by placing a definition file in the 
  designated directory.
- They're all concepts part of the whole Kubernetes architecture that requires other cluster plane components like the replication and 
  deployment controllers, etc.
- The kubelet works at a pod level and can only understand pods, which is why it is able to create static pods this way.
- So what is that designated folder and how do you configure it?
- It could be any directory on the host, and the location of that directory is passed in to the kubelet as an option while running the   
  service.

![manifest_path](https://github.com/007chiragshah/Kubernetes/assets/131476637/bfc1ab7c-3361-4c76-89c5-38821b2d162e)

- The option is named pod manifest path and here it is set to etsy Kubernetes manifest folder.
- There's also another way to configure this.

![static-pod-path](https://github.com/007chiragshah/Kubernetes/assets/131476637/66d95304-6d1a-4775-8d09-1163111bdb95)

- Instead of specifying the option directly in the kubelet.service file, you could provide a pod to another config file using the config option and 
  define the directory path as static pod path in that file.
- Clusters set up by the kube admin tool uses this approach.
- If you're inspecting an existing cluster, you should inspect this option of the kubelet to identify the path to the directory.
- You will then know where to place the definition file for your static pods.
- So keep this in mind when you go through the labs.
- You should know to view and configure this option irrespective of the method used to set up the cluster.
- First, check the option pod manifest path in the kubelet service file. If it's not there, then look for the config option and identify the file used as 
  the config file, and then within the config file, look for the static pod path option.
- Either of this should give you the right path.
- Once the static pods are created, you can view them by running the Docker ps command.
- So why not the kube control command as we have been doing so far? Remember, we don't have the rest of the Kubernetes cluster yet.
- So the kube control utility works with the kube API server.
- Since we don't have an API server now, no kube control utility, which is why we are using the Docker command.
- So then how does it work when the node is part of a cluster, when there is an API server requesting the kubelet to create pods?
- Can the kubelet create both kinds of pods at the same time? Well, the way the kubelet works is it can take in requests for creating pods from different 
  inputs.
- The first is through the pod definition files from the static pods folder, as we just saw.
- The second is through an ACDP API endpoint. And that is how the kube API server provides input to kubelet.
- The kubelet can create both kinds of pods, the static pods and the ones from the API server at the same time.
- Well, in that case, is the API server aware of the static pods created by the kubelet? Yes, it is.
- If you run the kube control, get pods command on the master node, the static pods will be listed as any other pod.
- Well, how is that happening? When the kubelet creates a static pod, if it is a part of a cluster, it also creates a mirror object in the kube API 
  server.
- What you see from the kube API server is just a read only mirror of the pod.
- You can view details about the pod but you cannot edit or delete it like the usual pods.
- You can only delete them by modifying the files from the nodes manifest folder.
- Note that the name of the pod is automatically appended with the node name, in this case, node 01.

### Use Cases
![sp_uc](https://github.com/007chiragshah/Kubernetes/assets/131476637/49a07ffb-6dff-4933-a1bc-82f63e7aa1b5)

- Since static pods are not dependent on the Kubernetes control plane, you can use static pods to deploy the control plane components itself 
  as pods on a node.
- Well, start by installing kubelet on all the master nodes then create pod definition files that uses Docker images of the various control 
  plane components such as the API server controller at cd, etc.
- Place the definition files in the designated manifest folder, and the kubelet takes care of deploying the control plane components 
  themselves as pods on the cluster.
- This way, you don't have to download the binaries configure services, or worry about the services crashing.
- If any of these services were to crash, since it's a static pod, it will automatically be restarted by the kubelet needs and symbol.
- That's how the kube admin tool sets up a Kubernetes cluster. Which is why when you list the pods in the kube system namespace, you see the 
  control plane components as pods in a cluster setup by the kube admin tool.

### Difference between Daemon Set and Static Pods
![difference_sp_ds](https://github.com/007chiragshah/Kubernetes/assets/131476637/46b7152d-174d-4ad9-b0a0-906b85b538e4)

- Daemon sets, as we saw earlier, are used to ensure one instance of an application is available on all nodes in the cluster.
- It is handled by a daemon set controller through the kube API server.
- Whereas static pods, as we saw in this lecture, are created directly by the kubelet without any interference from the kube API server or 
  rest of the Kubernetes control plane components.
- Static pods can be used to deploy the Kubernetes control plane components itself.
- Both static pods and pods created by daemon sets are ignored by the kube scheduler.
- The kube scheduler has no effect on these pods.

***
## Multiple Schedulers
![multiple_scheduler](https://github.com/007chiragshah/Kubernetes/assets/131476637/14a1bb27-1884-47c5-a45b-9c345112e6e4)

- Now, we have seen how the default scheduler works in Kubernetes in the previous lectures.
- It has an algorithm that distributes pods across nodes evenly, as well as takes into consideration various conditions we specify through 
  tains and tolerations and node affinity, et cetera.
- But what if none of these satisfies your needs? Say you have a specific application that requires its components to be placed on nodes  
  after performing some additional checks?
- So you decide to have your own scheduling algorithm to place pods on nodes so that you can add your own custom conditions and checks in it.
- Kubernetes is highly extensible. You can write your own Kubernetes scheduler program, package it and deploy it as the default scheduler or 
  as an additional scheduler in the Kubernetes cluster.
- That way all of the other applications can go through the default scheduler.
- However, some specific applications that you may choose can use your own custom scheduler.
- So your Kubernetes cluster can have multiple schedulers at a time. When creating a pod or a deployment, you can instruct Kubernetes to have 
  the pod scheduled by a specific scheduler.

### How it done?
![how_schedule_create](https://github.com/007chiragshah/Kubernetes/assets/131476637/eb654397-1b23-47fe-b0ae-8bf5f5d94270)

- Now, when there are multiple schedulers, they must have different names so that we can identify them as separate schedulers.
- So the default scheduler is named default scheduler. And this name is configured in a kube-scheduler configuration file that looks like  
  this.
- Now, the default scheduler doesn't really need one because if you don't specify a name, it sets the name to a default scheduler.
- But this is how it would look if you were to create one. And for the other schedulers,
- we could create a separate configuration file and set the scheduler name like this.

### Deploy Additional Schedular
![deploy_add_scheuler](https://github.com/007chiragshah/Kubernetes/assets/131476637/5bce5f4a-453d-4990-80d2-a4a90f638515)

- So let's start with the most simplest way of deploying an additional scheduler.
- Now, we earlier, we saw how to deploy the Kubernetes kube-scheduler.
- We download the kube-scheduler binary and run it as a service with a set of options.
- Now, to deploy an additional scheduler, you may use the same kube-scheduler binary or use one that you might have built for yourself,
- which is what you would do if you needed the scheduler to work differently.
- In this case, we're going to use the same binary to deploy the additional scheduler. And this time, we point the configuration to the 
  custom configuration file that we created.
- So each scheduler uses a separate configuration file and with each file having its own scheduler name.
- And note that there are other options to be passed in, such as the kubeconfig file to authenticate into the Kubernetes API but I'm just 
  skipping that for now just to keep it super simple.
- This is not how you would deploy a custom scheduler 99% of the time today because with kubeadm deployment, all the control plane components  
  run as a pod or a deployment within the Kubernetes cluster.
- So let's look at another way.
 
![deploy_sched_another_way](https://github.com/007chiragshah/Kubernetes/assets/131476637/89a116fb-1a4e-4da8-babb-bbb7d9ac54d7)

- So let's look at how it works if you were to deploy the scheduler as a pod.
- So we create a pod definition file and specify the kubeconfig property, which is the path to the scheduler conf file that has the 
  authentication information to connect to the Kubernetes API server.
- We then pass in our custom kube-scheduler configuration file as a config option to the scheduler.
- Note that we have the scheduler name specified in the file.
- So that's how the name gets picked up by the scheduler.
- Now, another important option to look here is the leader elect option And this goes into the kube-scheduler configuration.
- The leader elect option is used when you have multiple copies of the scheduler running on different master nodes as a high-availability  
  setup where you have multiple master nodes with the Kubernetes scheduler process running on both of them.
- If multiple copies of the same scheduler are running on different nodes, only one can be active at a time, and that's where the leader  
  elect option helps in choosing a leader who will lead the scheduling activities.
- So we will discuss more about HA setup in another section.
- In case you do have multiple masters, just remember that you can pass in this additional parameter to set a log object name, and this is to 
  differentiate the new custom scheduler from the default election process.

### Use Custome Scheduler
![custom_sched](https://github.com/007chiragshah/Kubernetes/assets/131476637/33de3b85-1ba6-4161-a6ca-12f40698b9b9)

- So when you run the get pods command in the kube-system namespace, you can then see the new custom scheduler running.
- So this is if you ran it as a pod, and if you run as a deployment, then you'll probably see a slightly different naming convention but 
  you'll be able to see the pod there.
- Just make sure you're checking the right namespace.
- Now, once we have deployed that custom scheduler, the next step is to configure a pod or a deployment to use this new scheduler.
- So how do you use our custom scheduler? So here we have a pod definition file and what we need to do is add a new field called scheduler 
  name and specify the name of the new scheduler, and that's basically it.
- This way when the pod is created, the right scheduler gets picked up and the scheduling process works.
- Now, we now create the pod using the kubectl create command.
- If the scheduler was not configured correctly, then the pod will continue to remain in a pending state.
- And if everything is good, then the pod will be in a running state.
- So if the pod is in a pending state, then you can look at the logs under the pod describe command, the kubectl describe command.
- And you'll mostly notice that the scheduler isn't configured correctly.

***
## Scheduler Profile
![scheduler_profile](https://github.com/007chiragshah/Kubernetes/assets/131476637/0b763a48-fdcf-4039-a74a-6e0c217f87d6)

- So let's first recap how the Kubernetes scheduler works using this simple example of scheduling a pod to one of these four nodes that you 
  can see here that are part of the Kubernetes cluster.
- So here, we have our pod definition file and there's our pod.
- It is waiting to be scheduled on one of these four nodes.
- Now, it has a resource requirement of 10 CPU so it's only gonna be schedule on a node that has 10 CPU remaining.
- And you can see the available CPU on all of these nodes that are listed here.
- Now, it is not alone, there are some other pods that are waiting to be scheduled as well.
- So the first thing that happens is that when these pods are created, the pods end up in a scheduling queue.
- So this is where the pods wait to be scheduled.
- So at this stage, pods are sorted based on the priority defined on the pods.
- So in this case, our pod has a high priority set.
- So, to set a priority, you must first create a priority class that looks like this and you should set it a name and set it a priority value.
- In this case, it's set to 1 million so that's really high priority.
- So, this is how pods with higher priority gets to the beginning of the queue to be scheduled first.
- And so that sorting happens in this scheduling phase.
- Then, our pod enters the filter phase.

![filtering_phase](https://github.com/007chiragshah/Kubernetes/assets/131476637/f165ba0d-a7a3-4e74-be96-b93e5cbde865)

- This is where nodes that cannot run the pod are filtered out.
- So, in our case, the first two nodes do not have sufficient resources so do not have 10 CPU remaining so they are filtered out.
- The next phase is the scoring phase.

![scoring_phase](https://github.com/007chiragshah/Kubernetes/assets/131476637/31b5b86b-6021-4452-99d9-d8b076ee0d55)

- So this is where nodes are scored with different weights. From the two remaining nodes, the scheduler associates a score to each node based 
  on the free space that it will have after reserving the CPU required for that pod.
- So, in this case, the first one has two left and the second node will have six left.
- So, the second node gets a higher score. And so, that's the node that gets picked up.

![Binding_Phase](https://github.com/007chiragshah/Kubernetes/assets/131476637/f820ae3e-65f2-4220-9f05-34910c626370)

- And finally, in the binding phase,this is where the pod is finally bound to a node with the highest score.

### Scheduling Plugins
![sheduling_plugins](https://github.com/007chiragshah/Kubernetes/assets/131476637/daa92528-5c04-45a0-b499-54650b0215ac)

- Now, all of these operations are achieved with certain plugins.
- For example, while in the scheduling queue, it's the priority sort plugin that sorts the pods in an order based on the priority configured 
  on the pods.
- This is how parts with priority class gets higher priority over the other pods when scheduling.
- In the filtering stage, it's the node resources fit plugin that identifies the notes that has sufficient resources required by the pods and 
  filters out the nodes that doesn't.
- Now, some other plugin examples that come into this particular stage are the node name plugin that checks if a pod has a node name mentioned 
  in the pods spec and filters out all the nodes that does not match this name.
- Another example is the node unschedulable plugin that filters out nodes that has the unschedulable flag set to true.
- So, this is when you're on the drain, the cordon command on a node, which we will discuss later. But all the notes that has the   
  unschedulable flags set are true, it's this particular plugin that makes sure that no pods are set on those nodes.
- Now, in the scoring phase, again, the node resources fit plugin associates a score to each node based on the resource available on it and 
  after the pod is allocated to it.
- So, as you can see, a single plugin can be associated in multiple different phases. Another example of a plugin in this stage would be the 
  image locality plugin that associates a high score to the nodes that already has the container image used by the pods among the different 
  nodes.
- Now, note that at this phase, the plugins do not really reject the pod placement on a particular node.
- For example, in case of the image locality node, it ensures that pods are placed on a node that already has the image but if there are no 
  nodes available, it will anyway place the pod on a node that does not even have the image.
- So, it's just a scoring that happens at this stage.
- And finally, in the binding phase, you have the default binder plugin that provides the binding mechanism.

### Extension Points
![Extension_Points](https://github.com/007chiragshah/Kubernetes/assets/131476637/9e67e6e7-cee7-41e1-9266-f92214a7079f)

- Now, the highly extensible nature of Kubernetes makes it possible for us to customize what plugins go where and for us to write our own 
  plugin and plug them in here.
- And that is achieved with the help of what is called as extension points.
- So, at each stage, there is an extension point to which a plugin can be plugged to.
- In the scheduling queue, we have a queue sort extension to which the priority sort plugin is plugged to.
- And then we have the filter extension, the score and the bind extension to which each of these plugins that we just talked about are plugged  
  to.
- As a matter of fact, there's more.
- So, there are extensions before entering the filter phase called the pre-filter extension and after the filter phase called post filter.
- And then there are pre-score before the score extension point and reserve after the extension point, the score extension point.
- And then there's permit and pre-bind before the bind and post bind after the binding phase.
- So, there are so many options available.
- Basically you can get a custom code of your own to run anywhere in these points by just creating a plugin and plugging it into the  
  respective kind of point that you want to plug it to.
- And here is a little bit more details on some additional plugins that come by default that are associated with the different extension  
  points.
- As you can see, some of the plugins span across multiple extension points.
- Some of them are just within a specific extension point.
- So, that's what scheduling plugins and extension points are.
- So the highly extensible nature of Kubernetes allows us to customize the way that these plugins are called and write our own scheduling 
  plugin if needed.

### Scheduler Profile Work
![schedule+prof_worl](https://github.com/007chiragshah/Kubernetes/assets/131476637/381f4e52-3abb-4a4f-a442-44b50156d5e9)

- let's look at how we can change the default behavior of how these plugins are called and how we can get our own plugins in there if it's 
  really needed.
- So, taking a step back, earlier we talked about deploying three separate schedulers each with a separate scheduler binary. So we have the  
  the default scheduler and then the my scheduler and then the my scheduler 2.
- Now, all of these are three separate scheduler binaries that are run with a separate scheduler config file associated with each of them.
- Now, that's one way to deploy multiple schedulers.
- Now the problem here is that since these are separate processes there is an additional effort required to maintain these separate processes
  and also, more importantly, since they are separate processes, they may run into race conditions while making scheduling decisions.
- For example, one scheduler may schedule a workload on a node without knowing that there's another scheduler scheduling a workload on that 
  same node at the same time.
- So, with the 1.18 release of Kubernetes, a feature to support multiple profiles in a single scheduler was introduced.

![kube_new_rel_1_18](https://github.com/007chiragshah/Kubernetes/assets/131476637/9ab38a05-a480-4368-a832-b20e8dc2f970)

- So now you can configure multiple profiles within a single scheduler in the configuration file by adding more entries to the list of  
  profiles and for each profile, specify a separate scheduler name.
- So this creates a separate profile for each scheduler which acts as a separate scheduler itself, except that now multiple schedulers are run 
  in the same binary as opposed to creating separate binaries for each scheduler.
- Now, how do you configure these different scheduler profiles to work differently?
- Because right now, all of them just simply have different names.
- So they're gonna work just like the default scheduler.
- How do you configure them to work differently?

![profile_conf](https://github.com/007chiragshah/Kubernetes/assets/131476637/804e372b-11a7-493d-bdb4-9d08db919b54)

- Under each scheduler profile, we can configure the plugins the way we want to. For example, for the my scheduler 2 profile, I'm going to 
  disable certain plugins like detained and toleration plugin and enable my own custom plugins.
- For the my scheduler 3 profile, I'm going to disable all the pre score and score plugins.
- So this is how that's going to look under the plug-in section, specify the extension point and enable or disable the plug-ins by name or a 
  pattern as as shown in this case.
- So, yeah, so that's about it.
- I hope that gives you an overview of how schedulers and scheduler profiles work and how you can configure multiple scheduler profiles
  in Kubernetes. 

***
# Logging and Monitoring
## Monitor Cluster Components
- So how do you monitor resource consumption on Kubernetes? Or more importantly, what would you like to monitor?
- I'd like to know node-level metrics, such as the number of nodes in the cluster, how many of them are healthy, as well as performance 
  metrics such as CPU, memory, network, and disc utilization, as well as pod-level metrics, such as the number of pods, and the performance 
  metrics of each pod, such as the CPU and memory consumption on them.
- So we need a solution that will monitor these metrics, store them, and provide analytics around this data.
- As of this recording, Kubernetes does not come with a full-featured built-in monitoring solution.
- However, there are a number of open-source solutions available today such as Metrics Server, Prometheus, the Elastic Stack, and proprietary  
  solutions like Datadog and Dynatrace.
- Heapster was one of the original projects that enabled monitoring and analysis features for Kubernetes.
- You will see a lot of reference online when you look for reference architectures on monitoring Kubernetes. 

### Metrics Server
![Metrics_Server](https://github.com/007chiragshah/Kubernetes/assets/131476637/3f3d80ac-12b7-4ad3-b30c-aedc14651198)

- However, Heapster is now deprecated, and a slimmed-down version was formed, known as the Metrics Server.
- You can have one Metrics Server per Kubernetes cluster.
- The Metrics Server retrieves metrics from each of the Kubernetes nodes and pods, aggregates them, and stores them in memory.
- Note that the Metrics Server is only an in-memory monitoring solution and does not store the metrics on the disk.
- And as a result, you cannot see historical performance data.
- For that, you must rely on one of the advanced monitoring solutions we talked about earlier in this lecture.

### How Metrics Generated?
![How_Metrics_gen](https://github.com/007chiragshah/Kubernetes/assets/131476637/1b1eb4f8-b3bb-46b3-89f4-dfe9fc46b962)

- So how are the metrics generated for the pods on these nodes?
- Kubernetes runs an agent on each node known as the kubelet, which is responsible for receiving instructions from the Kubernetes API master 
  server and running pods on the nodes.
- The kubelet also contains a sub component known as the cAdvisor or Container Advisor.
- cAdvisor is responsible for retrieving performance metrics from pods and exposing them through the kubelet API to make the metrics available 
  for the Metrics Server.

### Metrics Server - Getting Started
![Metrics_getting_start](https://github.com/007chiragshah/Kubernetes/assets/131476637/ebaf8b51-71fe-4515-9101-1b749474a462)

- If you're using minikube for your local cluster, run the command, minikube addons enable metrics-server.
- For all other environments, deploy the Metrics Server by cloning the Metrics Server deployment files from the GitHub repository, and then 
  deploying the required components using the kubectl create command.
- This command deploys a set of pods, services, and roles to enable Metrics Server to pull for performance metrics from the nodes in the  
  cluster.
- Once deployed, give the Metrics Server some time to collect and process data. 

![view](https://github.com/007chiragshah/Kubernetes/assets/131476637/73bf994d-0131-4ac9-9af5-681a496dd9cf)

- Once processed, cluster performance can be viewed by running the command kubectl top node.
- This provides the CPU and memory consumption of each of the node.
- As you can see, 8% of the CPU on my master node is consumed which is about 166 millicores. 
- Use the kubectl top pod command to view performance metrics of pods in Kubernetes.

***
## Application Logs
![docker_run](https://github.com/007chiragshah/Kubernetes/assets/131476637/8320cf94-b555-4601-b8a4-6c62ee808e69)

- Let us start with logging In Docker.
- I run a Docker container called event-simulator, and all that it does is generate random events, simulating a web server.
- These are events streamed to the standard output by the application.
- Now, if I were to run the Docker container in the background in a detached mode using the -d option, I wouldn't see the logs.

![docker_detach](https://github.com/007chiragshah/Kubernetes/assets/131476637/a33202d5-c811-4ba7-9e5d-6712df6b0cf5)

- If I wanted to view the logs, I could use the docker logs command followed by the container id. The -f option helps us see the live log  
  trail
- Now back to Kubernetes, we create a pod with the same Docker image using the pod definition file.
- Once the pod is running, we can view the logs using the kubectl logs command with the pod name.

![log_Kubernetes](https://github.com/007chiragshah/Kubernetes/assets/131476637/d4675389-63c7-44ea-bab5-c374143c5897)

- Use the -f option to stream the log's life just like the Docker command.
- Now these logs are specific to the container running inside the pod.
- As we learned before, Kubernetes pods can have multiple Docker containers in them.
- In this case, I modify my pod definition file to include an additional container called image-processor.
- If you run the kubectl logs command now with the pod name, which containers logs would it show?

![mul_pod_run](https://github.com/007chiragshah/Kubernetes/assets/131476637/d695e56c-189a-4048-90ca-54550cb272df)

- If there are multiple containers within a pod, you must specify the name of the container explicitly in the command.
- Otherwise it would fail asking you to specify a name.
- In this case, I will specify the name of the first container event-simulator, and that prints the relevant log messages.
- Now that is the simple logging functionality implemented within Kubernetes, and that is all that an application developer really needs to 
  know to get started with Kubernetes, and that is all you really need to know as part of the certification program.

***
# Application Lifecycle Management
## Rollout and Versioning

- Already done in beginner cource - https://github.com/007chiragshah/Kubernetes/wiki/Kubernetes-For-Beginers#deployments---update-and-rollback

***
## Configure Applications
- Configuring applications comprises of understanding the following concepts:
  - Configuring Command and Arguments on applications
  - Configuring Environment Variables
  - Configuring Secrets
- We will see these next

***
## Commands
- Learned in Docker - 
   - https://github.com/007chiragshah/Docker/wiki/Docker-Beginners#docker-container-life
   - https://github.com/007chiragshah/Docker/wiki/Docker-Beginners#cmd-vs-entry-point

***
## commands and Arguments
![cmd_args_kubernetes](https://github.com/007chiragshah/Kubernetes/assets/131476637/34d3fad8-42d0-4c73-b3f9-8059f4c8c6a1)

- In the previous lecture, we created a simple docker image that sleeps for a given number of seconds.
- We named it Ubuntu sleeper and we ran it using the docker command: docker run ubuntu-sleeper.
- By default, it sleeps for five seconds but you can override it by passing a command line argument.
- We will now create a pod using this image.
- We start with a blank pod definition template, input the name of the pod, and specify the image name.
- When this pod is created, it creates a container from the specified image, and the container sleeps for five seconds before exiting.
- Now, if you need the container to sleep for 10 second, as in the second command, how do you specify the additional argument in the pod 
  definition file?
- Anything that is appended to the docker run command will go into the args property of the pod definition file, in the form of an array like 
  this.
- Let us try to relate that to the docker file we created earlier.
- The docker file has an entry point, as well as a cmd instruction specified.
- The entry point is the command that is run at startup, and the cmd is the default parameter passed to the command.
- With the args option in the pod definition file, we override the cmd instruction in the docker file.
- But what if you need to override the entry point, say from sleep to an imaginary sleep 2.0 command?
- In the Docker world, we would run the docker run command with the entry point option set to the new command.
- The corresponding entry in the pod definition file would be using a command field.
- The command field corresponds to entry point instruction in the docker file.
- So to summarize, there are two fields that correspond to two instructions in the docker file.
- The command field overrides the entry point instruction, and the args field overrides the command instruction in the docker file.
- Remember, it is not the command field that overrides the cmd instruction in the docker file.
- Well, that's it about commands and arguments in Kubernetes.

***
##  Environment Variables in kubernetes
![Env_Var_in_kubet](https://github.com/007chiragshah/Kubernetes/assets/131476637/c577dd68-768b-4e04-9ec7-6ad5333d29f2)

- In this lecture we will see how to set an environment variable in Kubernetes.
- Given a pod definition file, which uses the same image as the docker command we ran in the last lecture.
- To set an environment variable, use the ENV property.
- ENV is array, so every item under the ENV property starts with a dash indicating an item in the array.
- Each item has a name and a value property.
- The name is a name of the environment variable made available with the container, and the value is its value.
- What we just saw was a direct way of specifying the environment variables using your plain key value pair format.
- However, there are other ways of setting the environment variables such as using config maps and secrets.

![Env_Value_types](https://github.com/007chiragshah/Kubernetes/assets/131476637/715950dc-9025-4b65-bed7-bdbcc873539c)

- The difference in this case is that instead of specifying value, we say value from and then a specification of config map or secret.
- We will discuss about config maps and secret keys in the upcoming lectures.

***
## Config Maps
![config_map](https://github.com/007chiragshah/Kubernetes/assets/131476637/0873d643-d6ce-4978-ae86-051618309a9b)

- In this lecture, we will discuss how to work with configuration data in Kubernetes.
- In the previous lecture, we saw how to define environment variables In a pod definition file.
- When you have a lot of pod definition files, it will become difficult to manage the environment data stored within the query's files.

![pod_use_config_map](https://github.com/007chiragshah/Kubernetes/assets/131476637/7450fd5c-6b09-4199-8ec2-4f2da023cf56)

- We can take this information out of the pod definition file and manage it centrally using configuration maps.
- Config maps are used to pass configuration data in the form of key value pairs in Kubernetes.
- When a pod is created, inject the config map into the pod so the key value pairs are available as environment variables for the application 
  hosted inside the container in the pod.

### Create Config Map
![config_map_method](https://github.com/007chiragshah/Kubernetes/assets/131476637/635b0edc-fdfa-47f1-bbbb-6f968cedeb50)

- Just like any other Kubernetes object, there are two ways of creating a config map.
- The imperative way without using a config map definition file, and the declarative way, by using a config map definition file.
- If you do not wish to create a config map definition file, you could simply use the Kube control, create config map command, and specify the 
  required arguments.

### Imperative Way
![config_map_imperative](https://github.com/007chiragshah/Kubernetes/assets/131476637/fe35c292-500a-4d68-bdd7-9712a0d83315)

- With this method, you can directly specify the key valued pairs in the command line.
- To create a config map of the given values, run the Kube control create config map command.
- The command is followed by the config name and the option from literal.
- The from literal option is used to specify the key value pairs in the command itself.
- In this example, we are creating a config map by the name app config with a key value pair of app color equals blue.
- If you wish to add additional key value pairs, simply specify the from literal options multiple times.
- However, this will get complicated when you have too many configuration items.
- Another way to input configuration data is through a file.
- Use the from file option to specify a path to the file that contains the required data.
- The data from this file is read and stored under the name of the file.

### declarative Way

![declarative_config_map](https://github.com/007chiragshah/Kubernetes/assets/131476637/8d5d6abf-6e6f-459b-83c1-15c91361fc4f)

- Let us now look at the declarative approach.
- For this, we create a definition file, just like how we did for the pod.
- The file has a apiVersion, kind metadata, and instead of spec, here we have data.
- The apiVersion is V1, the kind is config map.
- Under metadata, we specify a name for the config map.
- We will call it app config.
- Under data, and the configuration data, in a key value format.
- Run the Kube control, create command and specify the configuration file name.
- So, that creates the app config, config map with the values
- we specify. You can create as many config maps as you need in the same way for various different purposes.

### View Config Map
![view _config Map](https://github.com/007chiragshah/Kubernetes/assets/131476637/aa6c4910-8ca6-4fdc-9c76-148601dd95b9)

- maps appropriately, as To view config maps, run the Kube control get config maps command.
- This lists the newly created config map named app config.
- The describe config maps command lists the configuration data as well under the data section.

### config map in pods 
![config_Maps_in_Pod](https://github.com/007chiragshah/Kubernetes/assets/131476637/1b3a65fb-83fb-4716-9fe1-d384980cfca8)

- Now that we have the config map created, let us proceed with step two, configuring it with a pod.
- Here I have a simple pod definition file that runs my simple web application.
- To inject an environment variable, add a new property to the container called ENV from.
- The ENV from property is a list.
- So, we can pass as many environment variables as required.

![configINpods](https://github.com/007chiragshah/Kubernetes/assets/131476637/0194b39b-f620-4026-a100-6589ab7d4a82)

- What we just saw was using config maps to inject environment variables.
- There are other ways to inject configuration data into pods.
- You can inject it as a single environment variable or, you can inject the whole data as files in a volume.
- Each item in the list corresponds to config map item.
- Specify the name of the config map we created earlier.
- This is how we inject a specific config map from the ones we created before.
- Creating the pod definition file now creates a web application with a blue background.

***
## Kubernetes Secrets
![mysql](https://github.com/007chiragshah/Kubernetes/assets/131476637/6cc5c9bc-cd2c-4cfa-a041-c73e1ef8cec4)

- Here we have a simple Python web application, that connects to MYSQL database. On success, the application displays a successful message.
- If you look closely into the code you will see the host name, username and password part coded.
- This is of course not a good idea.
- As we learn in the previous lecture, one option would be to move these values into a ConfigMap.
- The ConfigMap stores configuration data in plain text format.

![sq_with_config](https://github.com/007chiragshah/Kubernetes/assets/131476637/a192c53b-a404-4081-b378-d9887358cb4a)

- So while it would be okay to move the host name and username into a config map, it is definitely not the right place to store a password.
- This is where secrets come in.
- Secrets are used to store sensitive information like passwords or keys.
- They're similar to ConfigMaps except that they're stored in an encoded format.
- As with ConfigMaps there are two steps involved in working with secrets.

![secrete_ways](https://github.com/007chiragshah/Kubernetes/assets/131476637/eab7a344-4979-4099-98df-3258907fccb9)

- First, create the secret and second, inject it into pod.
- There are two ways of creating a secret, the imperative way, without using a secret definition file.
- And the declarative way, by using a secret definition file

### Imperative Way
![secret_imperative](https://github.com/007chiragshah/Kubernetes/assets/131476637/dad645d7-5d65-4bd6-8b37-b4aab1a5fc41)

- with the imperative method, you can directly specify the key value pairs in the command line itself.
- To create a secret of the given values, run the kubectl, create secret, generic command.
- The command is followed by the secret name and the option from literal.
- The from literal option is used to specify the key value pairs in the command itself.
- In this example, we are creating a secret by the name app secret with a key value pair DB_host=MySQL.
- If you wish to add additional key value pairs simply specify the from literal options multiple times.
- However, this could get complicated when you have too many secrets to pass in.
- Another way to input the secret data is through a file.
- Use the front file option to specify a path to the file that contains the required data.
- The data from this file is read and stored under the name of the file.

### Declarative Way
![secret_declarative](https://github.com/007chiragshah/Kubernetes/assets/131476637/19ad6889-dbb9-4b38-8e6c-75e604a0e8c3)

- Let us now look at the declarative approach.
- For this, we create a definition file, just like how we did for the ConfigMap.
- The file has API version, kind, metadata and data.
- The API version is V1, kind is secret.
- Under metadata, specify the name of the secret.
- We will call it app secret, under data add the secret data in a key value format.
- However, one thing we discussed about secrets was that they're used to store sensitive data and are stored in an encoded format.
- Here we have specified the data in plain text which is not very safe.
- So while creating a secret with a declarative approach, you must specify the secret values in an encoded format.

![declarative_encoded](https://github.com/007chiragshah/Kubernetes/assets/131476637/40d69fe1-389f-4689-a777-675f48a1a0a1)

- So you must specify the data in an encoded form like this.

### Encode Secret
![encode_secret](https://github.com/007chiragshah/Kubernetes/assets/131476637/4af369d6-978c-47a7-aad3-26142755b873)

- But how do you convert the data from plain text to an encoded format?
- On a Linux host, run the command echo -n, followed by the text you're trying to convert which is my SQL in this case.
- And pipe that to the base 64 utility.

### View Secret
![view_secret](https://github.com/007chiragshah/Kubernetes/assets/131476637/c2b9afa6-364f-4e55-aefe-a59cdf673619)

- To view secrets, run the kubectl Get Secrets Command.
- This lists the newly created secret along with another secret previously created by Kubernetes for its internal purposes.
- To view more information on the newly created secret run the kubectl, describe secret command.
- This shows the attributes in the secret but hides the value themselves.
- To view the values as well. 
- Run the kubectl, get secret command with the output displayed in a YAML format.
- Using the -O option. You can now see the hand coded values as well.

### Decode Secret
![decode_secret](https://github.com/007chiragshah/Kubernetes/assets/131476637/c9f07e44-f46c-467d-97d7-a0417ccc7bfe)

- Use the same base 64 command used earlier to encode it but this time add a decode option to it.

### Secret in Pod
![secret_in_pod](https://github.com/007chiragshah/Kubernetes/assets/131476637/f166e151-c2b1-44c7-bd8c-47166e32b24a)

- Here I have a simple pod definition file that runs my application. 
- To inject an environment variable add a new property to the container called ENV from.
- The ENV from property is a list so we can pass as many environment variables as required.
- Each item in the list corresponds to a secret item specify the name of the secret we created earlier.
- Creating the pod definition file now makes the data in the secret available as environment variables for the application.
- What we just saw was injecting secrets as environment variables into the pods.
- There are other ways to inject secrets into pods.

![secret_other_way](https://github.com/007chiragshah/Kubernetes/assets/131476637/a290fb5b-2376-4bee-b6f2-45ade0f450c8)

- You can inject as single environment variables or inject the whole secret as files in a volume.
- If you were to mount the secret as a volume in the pod.

![secret_as_vol](https://github.com/007chiragshah/Kubernetes/assets/131476637/641ddf61-7c51-4dd2-810b-a651c58117a3)

- Each attribute in the secret is created as a file with the value of the secret as its content.
- In this case, since we have three attributes in our secret three files are created, and if we look at the contents of the DB password file,  
  we see the  password in it.


### Note
![notes](https://github.com/007chiragshah/Kubernetes/assets/131476637/76c97c2c-69f9-4778-85ae-a4883681dd96)


***
## Encrypting Secret data at rest
- Now as we have studied earlier we know that the secret are actually encoded not encrypted so anyone can decode it.

![yaml_seret](https://github.com/007chiragshah/Kubernetes/assets/131476637/8b53446e-5c09-4ebb-99ea-62be47067220)

- For example we have create one secret with command 'kubectl create secret generic my-secret --from-literal=key1=mysecret" and when we debug  
  the file with command "kubectl get secret my-secret -o yaml" we can see that the value mysecret encoded as "bXlzZWNyZXQ=".
- So when we can simply decode it as "echo "bXlzZWNyZXQ=" | base64 --decode"
- So this is not we are looking here, our main focus is how this data stored in tha etcd server?
- when you go to the bottom of the page - https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/:

![etcdctl](https://github.com/007chiragshah/Kubernetes/assets/131476637/010f5d03-c93a-4fb1-bbfd-0ec6f77a29ef)

- you can see there is this command it uses the etcd called API version three. it runs the etcd catalog command passing the CS certificates 
  for authentication and we're gonna get this particular secret.
- So the way that it's stored in etcd it's stored in registry and secrets and default.
- So let me first see if we have the etcdctl command line.
- So we don't have that. So the first step is to get that installed.
- So I'm just gonna do a get installed, I think it's etcd client so we can install it as 'sudo apt-get install etcd-client'.
- So if you do not have the etcd on-
- so remember that the etcd server is running in a pod.
- So you can either search into the exec, into the pod and then runs etcdctl command from within that. Or if you wanna run it locally
  from your control plane node you could use the etcdctl client.
- Now, if the client command line utility is not available you have different options to install it on different systems.
- Once it done verify it by running 'etcdctl --version'.
- now check that the key for secret is available or not on path - /etc/kubernetes/pki/etcd/
- if done the run the below command with the secret you have created which is my-secret in our case
  - ETCDCTL_API=3 etcdctl --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd     
    /server.key get /registry/secrets/default/my_secret | hexdump -C
- Once you run the command you can see the secret as below:
  
![etcd_secret](https://github.com/007chiragshah/Kubernetes/assets/131476637/e1a31a3b-d40b-4a37-9395-b168222ea37a)

- So this is the data that's stored in etcd and if you look closely, you'll see that the secret that I have, the password or whatever it is
  that I've stored, is actually visible like this So the data is stored in etcd in an unencrypted format.
- So anyone with access to etcd will be able to just go through and get all the secrets and other confidential information stored as a secret 
  object. So that's the problem here.
- So this is the problem that we are trying to solve by enabling encryption at rest in etcd.
- Now, if you go through this document first thing that I would say is first we need to determine if encryption address is already enabled or 
  not.
- So this is done with a property called encryption provider config.
- So if I go to my cube API server, so let's say my cube API server is running as a process here and let me just grab for cube API server
  and I get to see the cube API server process running with all the options with command 'ps -aux | grep kube-api'.

![kubeapi_porc](https://github.com/007chiragshah/Kubernetes/assets/131476637/6bee01f5-ec41-4fc9-8405-c13a518cc5a7)

- Let's first see if it has the encryption provider config options with command 'ps -aux | grep kube-api | grep "encryption-provider-config'.   
  So that's the first thing that we'll do.
- This is to check if encryption at rest is already enabled.
- And if it is enable then you will get the result but if not then we will not get the result and in our case it is not enabled as you can see  
  in the image we have not get the result.
- So that means this option is not configured.
- We can also kind of verify this because this is a kubeadm setup.
- It uses our Kubernetes manifest. Yeah, it is a Kubernetes manifest.
- you can go to the path '/etc/kubernetes/manifest' And here you have the kubeapi server.
- So if configuration, so if you look at this particular file, let's do a 'cat kube-apiserver.yaml', we'll be able to see all the options 
  provided.

![kube-apiserver_options](https://github.com/007chiragshah/Kubernetes/assets/131476637/35a93101-136b-4214-9071-53b2020eb87f)

- And here you don't see the encryption option that we have talked about here.
- So this means that encryption at rest is not enabled.
- So that's the first step, and we've already verified that by creating the secrets object, okay?
- So the next step is to create a configuration file and then pass it in as this particular option. So that's it.
- So that's basically the steps required to enable encryption, right?
- You create a configuration file and you pass it in as an option.
- So let's look at the configuration file. You can see it in the document link which is given above.
- So you have the API version, you have this encryption configuration, and then you have resources.
- Now you can pick and choose which resources you want to encrypt, right?
- So you have pods and deployments and secrets and services.
- You want to store all of them as encrypted
- you might not because not everything is confidential, right?
- So you need not necessarily encrypt and save all the data about pods and deployments.
- Here our concern is just secrets. So under resources, you specify the targets.
- So this is secrets that means only the secret objects are going to be encrypted.
- Now you can encrypt something using a set of providers, right?
- So the default one is called identity.
- Now the identity provider just means that there's no encryption at all.
- So you can see the list of providers here, and it says the identity provider says there's no encryption
- Resources are written as is without any encryption.
- So, and then you have other providers which are aesgcm, aescbc, secretbox and those are listed here.
- So all of these are encryption algorithms, different encryption algorithms.
- And you can see the details about how they encrypt on the document.
- So you can choose whichever one you want and provide a key.
- as you can see in image You can provide multiple keys and secrets. And this secret is what will be used for the encryption by the encryption  
  algorithm, right?

![resources_provides](https://github.com/007chiragshah/Kubernetes/assets/131476637/65dcda2f-512e-4c66-af96-79069d957e0e)

- Now one thing to note here is the order.
- So this, as you can see provides us a list.
- So identity is the first in the list, second item in the list is aesgcm, third item is aescbc and fourth item is secretbox in the list.
- So this order matters because when the encryption happens it first uses first provider to encrypt and then it could use any of these to 
  decrypt, right?
- So always encryption happens like this. So if identity provider, which has no encryption is the first one then there's no encryption enabled 
  at all.
- So that's how it works.
- So if this is the first one that means this is what is going to be used for encryption.
- And since it's identity it's not going to encrypt anything at all.
- So if you really want to encrypt the data in etcd then other then identity should be at the top, okay?
- So whatever is the first one is what's going to be used for encryption.
- So let's just do this real quick.
- So we're gonna create a very simpler version of this file, which is you can see in below image, and this, as you can see, we have specified
  that all the secrets are gonna be encrypted.

![simpler_secret](https://github.com/007chiragshah/Kubernetes/assets/131476637/41d3fed3-138d-49f1-a470-3d14ead661e4)

- And we're gonna use the aescbc encryption provider and as you can see, identities at the bottom.
- So the first one is aescbc and this is what is going to be used for encryption.
- Now this requires a secret object.
- So we could generate a 32 by random key using command 'head -c 32 /dev/urandom | base64'.
- Place that value in the secret field of the EncryptionConfiguration struct.
- Once it done then we need to edit kube-apiserver manifest file and update the code as below.

![volume_mount](https://github.com/007chiragshah/Kubernetes/assets/131476637/ae1cd9e9-aeff-414f-9375-8263756d168e)

- Okay so as we have first check that our encryption at rest is not enable so we need to add that option also under command and at the end we 
  need to provide the name of yaml file which we have created or we can create the file with same name 'enc.yaml'.
- Now as you can see the volume path which will be mounted with voume Mounts so first create the directory 'enc' on same path and put the  
  encryption_object.yaml file over there.
- once it done after few time check the apiserver again with the same command 'ps -aux | grep kube-api | grep "encryption-provider-config' and  
  this time file will be there.
- now create the secret again with command - "kubectl create secret generic my-secret-2 --from-literal=key2=TopSecret" and then check again 
  with the command - ETCDCTL_API=3 etcdctl --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc 
                     /kubernetes/pki/etcd/server.key get /registry/secrets/default/my_secret | hexdump -C
- Then you can see that now we are not able to see the secrets anymore like we are able to see before.

![etcd_secret_2](https://github.com/007chiragshah/Kubernetes/assets/131476637/2d25a93d-e519-4a06-96a4-6de3b0411f27)

- So the value was top secret and I no longer see that here.
- That means encryption is enabled, okay? And if I do the same for the old one,
- I still see the super secret.
- Now this is because after encryption is enabled only things that you create newly will be encrypted.
- Everything that existed previously won't be re-encrypted. But if you update an existing configuration  with the below command then that will 
  be re-encrypted.
- kubectl get secrets --all-namespaces -o json | kubectl replace -f -

***
## Scale Application
- We have already discussed about scaling applications in the Deployments and Rolling updates and Rollback sections.

***
## Multi-Container PODs
- The idea of decoupling a large monolithic application into sub components known as microservices enables us to develop and deploy a set of 
  independent, small, and reusable code.
- This architecture can then help us scale up, down, as well as modify each service as required, as opposed to modifying the entire
  application.
- However, at times, you may need two services to work together, such as a web server and a logging service.
- You need one agent instance per web server instance paired together.
- You don't want to merge and load the code of the tool services, as each of them target different functionalities and you would still like 
  them to be developed and deployed separately.
- You only need the two functionality to work together.
- You need one agent per web server instance paired together that can scale up and down together and that is why you have multi container pods
  that share the same life cycle, which means they are created together and destroyed together.

![Multi_container_pod](https://github.com/007chiragshah/Kubernetes/assets/131476637/e330a5f3-79d9-4f6e-a682-2d11913bd661)

- They share the same network space, which means they can refer to each other as local host, and they have access to the same storage volumes.
- This way you do not have to establish volume sharing or services between the pods to enable communication between them.

### Create Multi-container Pod
![create_Multi_container](https://github.com/007chiragshah/Kubernetes/assets/131476637/e5b860fe-7048-485c-ba81-3599f6970cce)

- To create a multi-container pod, add the new container information to the pod definition file.
- Remember the container section under the spec section in a pod definition file is an array, and the reason it is an array, is to allow 
  multiple containers in a single pod.
- In this case, we add a new container named log agent to our existing pod.
- There are 3 common patterns, when it comes to designing multi-container PODs. The first and what we just saw with the logging service  
  example is known as a side car pattern. The others are the adapter and the ambassador pattern.

***
## Init Containers
- In a multi-container pod, each container is expected to run a process that stays alive as long as the POD's lifecycle. 
- For example in the   multi-container pod that we talked about earlier that has a web application and logging agent, both the containers are 
  expected to stay alive at all times. 
- The process running in the log agent container is expected to stay alive as long as the web application is running.
- If any of them fails, the POD restarts.
- But at times you may want to run a process that runs to completion in a container. 
- For example a process that pulls a code or binary from a repository that will be used by the main web application. 
- That is a task that will be run only  one time when the pod is first created. Or a process that waits  for an external service or database 
  to be up before the actual application starts. That's where initContainers comes in.
- An initContainer is configured in a pod like all other containers, except that it is specified inside a initContainers section,  like this:

![init_container](https://github.com/007chiragshah/Kubernetes/assets/131476637/d2c5d85b-8045-4d64-9430-f6858d7e0d07)

- When a POD is first created the initContainer is run, and the process in the initContainer must run to a completion before the real 
  container hosting the application starts. 
- You can configure multiple such initContainers as well, like how we did for multi-containers pod. 

![multiple_init](https://github.com/007chiragshah/Kubernetes/assets/131476637/59f52705-40c0-46b9-a045-9f54f932fada)

- In that case each init container is run one at a time in sequential order.
- If any of the initContainers fail to complete, Kubernetes restarts the Pod repeatedly until the Init Container succeeds.

***
# cluster Maintenance
## OS Upgrades
![pod_node_dwon](https://github.com/007chiragshah/Kubernetes/assets/131476637/cee35a61-144b-43f5-8dcb-d949151e4d56)

- In this lecture, we will discuss about scenarios where you might have to take down nodes as part of your cluster, say for maintenance  
  purposes, like upgrading a based software or applying patches, like security patches, et cetera, on your cluster.
- In this lecture, we will see the options available to handle such cases. 
- So you have a cluster with a few nodes and pods serving applications.
- What happens when one of these nodes go down? Of course, the pods on them are not accessible.
- Now depending upon how you deployed those pods, your users may be impacted.
- For example, since you have multiple replicas of the blue pod, the users accessing the blue application are not impacted as they are being 
  served through the other blue pod that's online.
- However, users accessing the green pod are impacted as that was the only pod running the green application.
- Now, what does Kubernetes do in this case? If the node came back online immediately, then the kubelet process starts and the pods come back 
  online.
- However, if the node was down for more than five minutes, then the pods are terminated from that node. Well, Kubernetes considers them as  
  dead.
- If the pods were part of your replica set, then they are recreated on other nodes.
- The time it waits for a pod to come back online is known as the pod-eviction-timeout and is set on the controller manager with a default 
  value of five minutes.
- So whenever a node goes offline, the master node waits for up to five minutes before considering the node dead.

![pod_node_come](https://github.com/007chiragshah/Kubernetes/assets/131476637/c497b543-f1b9-4bf8-b5fe-c3ea3c2ff382)

- When the node comes back online after the pod-eviction-timeout, it comes up blank without any pod scheduled on it.
- Since the blue pod was part of a replica set, it had a new pod created on another node. However, since the green pod was not part
  of a replica set, it's just gone.
- Thus, if you have maintenance tasks to be performed on a node, if you know that the workloads running on the node have other replicas, and 
  if it's okay that they go down for a short period of time, and if you're sure the node will come back online within five minutes, you can 
  make a quick upgrade and reboot.
- However, you do not for sure know if a node is going to be back online in five minutes.
- Well, you cannot for sure say it is going to be back at all, so there is a safer way to do it.

![drain_node](https://github.com/007chiragshah/Kubernetes/assets/131476637/5e62a03c-e31e-48bd-b57b-0dc490aef364)

- You can purposefully drain the node of all the workloads so that the workloads are moved to other nodes in the cluster.
- Well, technically, they're not moved.
- When you drain a node, the pods are gracefully terminated from the node that they're on and recreated on another.
- The node is also cordoned or marked as unschedulable, meaning no pods can be scheduled on this node until you specifically remove the 
  restriction.
- Now that the pods are safe on the other nodes, you can reboot the first node. When it comes back online, it is still unschedulable.
- You then need to uncordon it so that the pods can be scheduled on it again.
- Now, remember, the pods that were moved to the other nodes don't automatically fall back.
- If any of those pods were deleted or if new pods were created in the cluster, then they would be created on this node.
- Apart from drain and uncordon, there is also another command called cordon 'kubectl cordon node-2'.
- Cordon simply marks a node unschedulable. Unlike drain, it does not terminate or move the pods on an existing node.
- It simply makes sure that new pods are not scheduled on that node.

***
## Kubernetes releases
- In this lecture, we will discuss about the various Kubernetes releases and versions.
- So, what do we know about API versions in Kubernetes so far?
- We know that when we install a Kubernetes cluster,
- we install a specific version of Kubernetes.
- We can see that when we run the kubectl get nodes command.
- In this case, it's version 1.11.3.
- In this lecture, we will see how Kubernetes project manages the software releases.

![kubernete_version](https://github.com/007chiragshah/Kubernetes/assets/131476637/1f973f45-ea97-47ed-beac-fd451dde74e4)

- Let's take a closer look at that version number.
- The Kubernetes release versions consists of three parts.
- The first is the major version, followed by the minor version, and then the patch version.
- While minor versions are released every few months with new features and functionalities, patches are release more often with critical bug 
  fixes.
- Just like many other popular applications out there, Kubernetes follows a standard software release versioning procedure.
- Every few months, it comes out with new features and functionalities through a minor release.
- The first major version, 1.0, was released in July of 2015.
- As of this recording, the latest stable version is 1.13.0.
- Whatever we have seen here are stable releases of Kubernetes.
- Apart from these, you will also see alpha and beta releases.
- All the bug fixes and improvements first go into an alpha release, tagged alpha.
- In this release, the features are disabled by default, and may be buggy.
- Then from there, they make their way to beta release, where the code is well tested, the new features are enabled by default.
- And finally, they make their way to the main stable release.
- You can find all the releases in the releases page of the Kubernetes GitHub repository.
- Download the Kubernetes.tar.gz file and extract it to find executables for all the Kubernetes components.

![package](https://github.com/007chiragshah/Kubernetes/assets/131476637/1e231577-7ae1-4225-973e-51a2ab2663c3)

- The downloaded package, when extracted, has all the control plane components in it, all of them of the same version.
- Remember that there are other components within the control plane that do not have the same version numbers.
- The etcd cluster and CoreDNS servers have their own versions, as they are separate projects. 
- The release nodes of each release provides information about the supported versions of externally dependent applications, like etcd and 
  CoreDNS.
- Check out the links for some references.
- That was a quick overview of the release versions.

***
## Cluster Upgrade Process

- In this lecture, we discuss about cluster upgrade process in Kubernete.
- In the previous lecture, we saw how Kubernetes manages its software releases and how different components have their versions.
- We will keep dependency on external components, like ETCD and CoreDNS, aside for now and focus on the core control plane components.
- Is it mandatory for all of these to have the same version?
- No. The components can be at different release versions.
- Since the kube-apiserver is the primary component in the control plane, and that is the component that all other components talk to, none of the other 
  components should ever be at a version higher than the kube-apiserver.
- The controller-manager and scheduler can be at one version lower.
- So if kube-apiserver was at x, controller-managers and kube-schedulers can be at x-1, and the kubelet and kube-proxy components can be at two 
  versions lower, x-2.
- So if kube-apiserver was at 1.10, the controller-manager and scheduler could be at 1.10 or 1.9, and the kubelet and kube-proxy could be at 1.8. None of 
  them could be at a version higher than the kube-apiserver, like 1.11.
- Now, this is not the case with kubectl.
- The kubectl utility could be at 1.11, a version higher than the API server, 1.10, the same version as the API server, or at 1.9, a version lower than 
  the API server.
- Now, this permissible skew in versions allows us to carry out live upgrades.
- We can upgrade component by component if required.

### When should we upgrade ?
- Say you were at 1.10, and Kubernetes releases versions 1.11 and 1.12, at any time, Kubernetes supports only up to the recent three minor versions.
- So with 1.12 being the latest release, Kubernetes supports versions 1.12, 1.11, and 1.10.
- So when 1.13 is released, only versions 1.13, 1.12, and 1.11 are supported.
- Before the release of 1.13 would be a good time to upgrade your cluster to the next release.

### How to upgrade ?
- Do we upgrade directly from 1.10 to 1.13?  No, The recommended approach is to upgrade
- one minor version at a time, version 1.10 to 1.11, then 1.11 to 1.12, and then 1.12 to 1.13.
- The upgrade process depends on how your cluster is set up.
- For example, if your cluster is a managed Kubernetes cluster deployed on cloud service providers, like Google, for instance, Google Kubernetes Engine 
  lets you upgrade your cluster easily with just a few clicks.
- If you deployed your cluster using tools like kubeadm, then the tool can help you plan and upgrade the cluster.
- If you deployed your cluster from scratch, then you manually upgrade the different components of the cluster yourself.

### Option with Kubeadm

- In this lecture, we will look at the options by kubeadm.
- So you have a cluster with master and worker nodes, running in production, hosting pods, serving users.
- The nodes and components are at version 1.10.
- Upgrading a cluster involves two major steps.
- First, you upgrade your master nodes and then upgrade the worker nodes.
- While the master is being upgraded, the control plane components, such as the API server, scheduler, and controller-managers, go down briefly.
- The master going down does not mean your worker nodes and applications on the cluster are impacted.
- All workloads hosted on the worker nodes continue to serve users as normal.
- Since the master is down, all management functions are down.
- You cannot access the cluster using kubectl or other Kubernetes API.
- You cannot deploy new applications or delete or modify existing ones.
- The controller-managers don't function either.
- If a pod was to fail, a new pod won't be automatically created.
- But as long as the nodes and the pods are up, your applications should be up, and users will not be impacted.
- Once the upgrade is complete and the cluster is back up, it should function normally.
- We now have the master and the master components at version 1.11 and the worker nodes at version 1.10.
- As we saw earlier, this is a supported configuration.
- It is now time to upgrade the worker nodes.
- There are different strategies available to upgrade the worker nodes.
- One is to upgrade all of them at once.
- But then your pods are down, and users are no longer able to access the applications.
- Once the upgrade is complete, the nodes are back up, new pods are scheduled, and users can resume access.
- That's one strategy that requires downtime.
- The second strategy is to upgrade one node at a time.
- So going back to the state where we have our master upgraded and nodes waiting to be upgraded, we first upgrade the first node, where the workloads 
  move to the second and third node and users are served from there.
- Once the first node is upgraded and back up, we then update the second node, where the workloads move to the first and third nodes, and finally, the 
  third node, where the workloads are shared between the first two, until we have all nodes upgraded to a newer version.
- We then follow the same procedure to upgrade the nodes from 1.11 to 1.12 and then 1.13.
- A third strategy would be to add new nodes to the cluster, nodes with newer software version.
- This is especially convenient if you're on a cloud environment where you can easily provision new nodes and decommission old ones.
- Nodes with the newer software version can be added to the cluster, move the workload over to the new, and remove the old node until you finally have 
  all new nodes with the new software version.

### How it done ?
![kubeadm-upgrade](https://github.com/007chiragshah/Kubernetes/assets/131476637/c6c40d9d-25b2-48c9-92a7-18b0eab55a99)

- Say we were to upgrade this cluster from 1.11 to 1.13, kubeadm has an upgrade command that helps in upgrading clusters.
- With kubeadm, run the kubeadm upgrade plan command, and it will give you a lot of good information, the current cluster version, the kubeadm tool 
  version, the latest stable version of Kubernetes.
- Then it lists all the control plane components and their versions and what version these can be upgraded to.
- It also tells you that after we upgrade the control plane components, you must manually upgrade the kubelet versions on each node.
- Remember, kubeadm does not install or upgrade kubelets.
- Finally, it gives you the command to upgrade the cluster.
- Also, note that you must upgrade the kubeadm tool itself before you can upgrade the cluster.
- The kubeadm tool also follows the same software version as Kubernetes.
- So we're at 1.11, and we want to go to 1.13.
- But remember, we can only go one minor version at a time.
- Finally, it gives you the command to upgrade the cluster.
- Also, note that you must upgrade the kubeadm tool itself before you can upgrade the cluster.
- The kubeadm tool also follows the same software version as Kubernetes.
- So we're at 1.11, and we want to go to 1.13.
- But remember, we can only go one minor version at a time.
- So we first go to 1.12.

![cluster_upgrade](https://github.com/007chiragshah/Kubernetes/assets/131476637/03d0815a-5821-4ddb-8e6b-10aea71e14d9)

- First, upgrade the kubeadm tool itself to version 1.12.
- Then upgrade the cluster using the command from the upgrade plan output, kubeadm upgrade apply.
- It pulls the necessary images and upgrades the cluster components.
- Once complete, your control plane components are now at 1.12.
- If you run the kubectl get nodes command, you will still see the master node at 1.11.
- This is because in the output of this command, it is showing the versions of kubelets on each of these nodes registered with the API server and not the 
  version of the API server itself.
- So the next step is to upgrade the kubelets.
- Remember, depending on your setup, you may or may not have kubelets running on your master node.
- In this case, the cluster deployed with kubeadm has kubelets on the master node, which are used to run the control plane components as pod on the 
  master nodes.
- When we set up a Kubernetes cluster from scratch later during this course, we do not install kubelet on the master nodes.
- You will not see the master node in the output of this command in that case.
- So the next step is to upgrade kubelet on the master node if you have kubelets on them.
- Run the apt-get upgrade kubelet command for this.
- Once the package is upgraded, restart the kubelet service.
- Running the kubectl get nodes command now shows that the master has been upgraded to 1.12.
- The worker nodes are still at 1.11.
- So next, the worker nodes.

![worker_node_upgrade](https://github.com/007chiragshah/Kubernetes/assets/131476637/44630893-a18d-4947-aed2-4395a5fb2644)

- Let us start one at a time.
- We need to first move the workloads from the first worker node to the other nodes.
- The kubectl drain command
- lets you safely terminate all the pods from a node and reschedules them on the other nodes.
- It also cordons the node and marks it unschedulable.
- That way, no new pods are scheduled on it.
- Then upgrade the kubeadm and kubelet packages on the worker nodes as we did on the master node.
- Then using the kubeadm tool upgrade command, update the node configuration for the new kubelet version.
- Then restart the kubelet service.
- The node should now be up with the new software version.
- However, when we drain the node, we actually marked it unschedulable, so we need to unmark it by running the command kubectl uncordon node-1.
- The node is now schedulable.
- But remember that it is not necessary that the pods come right back to this node
- It is only marked as schedulable.
- Only when the pods are deleted from the other nodes or when new pods are scheduled do they really come back to this first node.
- Well, it will soon come when we take down the second node to perform the same steps to upgrade it, and finally, the third node.
- We now have all nodes upgraded.

***
## backup and restore
- we look at the various backup and restore methodologies.
- Let's start by looking at what you should consider backing up in Kubernetes cluster.
- So far in this course, we have deployed a number of different applications on our Kubernetes cluster using deployment, pods, and service definition 
  files.
- We know that the etcd cluster is where all cluster-related information is stored, and if your applications are configured with persistent storage, then 
  that is another candidate for backups.
- With respect to resources that we created in the cluster, at times we use the imperative way of creating an object by executing a command, such as 
  while creating a namespace, or a secret, or config map, or, at times, for exposing applications.
- And at times, we used the declarative approach by first creating a definition file and then running the kubectl apply command on that file.
- This is the preferred approach if you want to save your configuration, because now, you have all the objects required for a single application in the 
  form of object definition files in a single folder.
- This can easily be reused at a later time, or shared with others. 
- Of course, you must have a copy of these files saved at all times.
- A good practice is to store these on source code repositories, that way it can be maintained by a team.
- The source code repository should be configured with the right backup solutions. 
- With managed or public source code repositories like GitHub, you don't have to worry about this.
- With that, even when you lose your entire cluster, you can redeploy your application on the cluster by simply applying these configuration files on 
  them.
- While the declarative approach is the preferred approach, it is not necessary that all of your team members stick to those standards.
- What if someone created an object the imperative way without documenting that information anywhere?
- So a better approach to backing up resource configuration is to query the Kube API server.
- Query the Kube API server using the kubectl, or by accessing the API server directly, and save all resource configurations for all objects created on 
  the cluster as a copy.
- For example, one of the commands that can be used in a backup script is to get all pods, and deployments, and services in all namespaces using the 
  kubectl utility's get all command 'kubectl get -all -all-namepaces -o yaml > all-resources.yaml', and extract the output in a YAML format, then save 
  that file.
- And that's just for a few resource group.
- There are many other resource groups that must be considered.
- Of course, you don't have to develop that solution yourself.
- There are tools like Ark, or now called Velero, by Heptio, that can do this for you.
- It can help in taking backups of your Kubernetes cluster using the Kubernetes API.

### ETC Backup
![ETC Backup](https://github.com/007chiragshah/Kubernetes/assets/131476637/55ecd677-3e07-4c72-bbed-981c5167e47f)

- Let us now move on to etcd.
- The etcd cluster stores information about the state of our cluster.
- So information about the cluster itself, the nodes and every other resources created within the cluster, are stored here.
- So instead of backing up resource as before, you may choose to backup the etcd server itself.
- As we have seen, the etcd cluster is hosted on the master nodes.
- While configuring etcd, we specified a location where all the data would be stored, the data directory.
- That is the directory that can be configured to be backed up by your backup tool.
- Etcd also comes with a builtin snapshot solution.

![ETCD_Snapshot](https://github.com/007chiragshah/Kubernetes/assets/131476637/8520fe92-540e-4dd3-b3b4-a5cefc7c529e)

- You can take a snapshot of the etcd database by using the etcd control utility's snapshot save command.
- Give the snapshot a name, snapshot.db.
- A snapshot file is created by the name in the current directory.
- If you want it to be created in another location, specify the full path.
- You can view the status of the backup using the snapshot status command.

### Restoe ETCD
![restore_etcs](https://github.com/007chiragshah/Kubernetes/assets/131476637/a50bc38e-efda-47ba-8a70-15ba2c115427)

- To restore the cluster from this backup at a later point in time, first, stop the Kube API server service, as the restore process will require you to 
  restart the etcd cluster, and the Kube API server depends on it.
- Then, run the etcd controls snapshot restore command, with the path set to the path of the backup file, which is the snapshot.db file.
- When etcd restores from a backup, in initializes a new cluster configuration and configures the members of etcd as new members to a new cluster.
- This is to prevent a new member from accidentally joining an existing cluster.
- On running this command, a new data directory is created.
- In this example, at location var lib etcd from backup.
- We then configure the etcd configuration file to use the new data directory.
- Then, reload the service demon and restart etcd service.
- Finally, start the Kube API server service.
- Your cluster should now be back in the original state.

### Notes to keep in mind
![notes](https://github.com/007chiragshah/Kubernetes/assets/131476637/433bed6a-ea22-4a44-abf7-ab124af59849)

- A quick note before I let you go.
- With all the etcd commands, remember to specify the certificate files for authentication, specify the endpoint to the etcd cluster and the CS 
  certificate, the etcd server certificate, and the key.
- So we have seen two options, a backup using etcd, and a backup by querying the Kube API server.
- Now both of these have their pros and cons.
- Well, if you're using a managed Kubernetes environment, then, at times, you may not even access to the etcd cluster.
- In that case, backup by querying the Kube API server is probably the better way.

### Working with ETCD
- etcdctl is a command line client for [etcd](https://github.com/coreos/etcd).
- In all our Kubernetes Hands-on labs, the ETCD key-value database is deployed as a static pod on the master. The version used is v3.
- To make use of etcdctl for tasks such as back up and restore, make sure that you set the ETCDCTL_API to 3.
- You can do this by exporting the variable ETCDCTL_API prior to using the etcdctl client. This can be done as follows:
- export ETCDCTL_API=3 On the Master Node:
- To see all the options for a specific sub-command, make use of the -h or --help flag.
- For example, if you want to take a snapshot of etcd, use: etcdctl snapshot save -h and keep a note of the mandatory global options.
- Since our ETCD database is TLS-Enabled, the following options are mandatory:

- --cacert                      |  verify certificates of TLS-enabled secure servers using this CA bundle
- --cert                        |  identify secure client using this TLS certificate file
- --endpoints=[127.0.0.1:2379]  |  This is the default as ETCD is running on master node and exposed on localhost 2379.
- --key                         |  identify secure client using this TLS key file

- Similarly use the help option for snapshot restore to see all available options for restoring the backup - etcdctl snapshot restore -h
- For a detailed explanation on how to make use of the etcdctl command line tool and work with the -h flags, check out the solution video for  the Backup 
  and Restore Lab.

***
# Security
## Security Primitives
![Secure_Host](https://github.com/007chiragshah/Kubernetes/assets/131476637/7a76785e-2458-481d-8ac8-e7309419df03)

- In this lecture, we look at the security primitives in Kubernetes. 
- Kubernetes being the go-to platform for hosting production grid applications, security is of prime concern.
- In this lecture, we look at the various security primitives in Kubernetes at a high level before diving deeper into those in the upcoming 
  lectures.
- Let's begin with the host that form the cluster itself.
- Of course, all access to these hosts must be secured, route access disabled, password based authentication disabled and only SSH key based 
  authentication to be made available.
- And of course, any other measures you need to take to secure your physical or virtual infrastructure that hosts Kubernetes.
- Of course, if that is compromised, everything is compromised. Our focus in this lecture is more on Kubernetes related security.
- What are the risks and what measures do you need to take to secure the cluster?
- As we have seen already, the kube-apiserver is at the center of all operations within Kubernetes.
- We interact with it through the kube control utility or by accessing the API directly, and through that you can perform almost any operation 
  on the cluster.
- So that's the first line of defense. Controlling access to the API server itself.
- We need to make two types of decisions.

###  Authentication
- Who can access the cluster and what can they do? Who can access the API server is defined by the authentication mechanisms.

![Authentication](https://github.com/007chiragshah/Kubernetes/assets/131476637/6aee39be-7534-4287-b317-8a06ad1cf4ea)

- There are different ways that you can authenticate to the API server,
- starting with user IDs and passwords stored in static files or tokens, certificates, or even integration with external authentication  
  providers like LDAP.

### Authorisation
![authorization](https://github.com/007chiragshah/Kubernetes/assets/131476637/efad42c3-bd16-4d56-86ac-608c4f0da66c)

- Finally, for machines, we create service accounts.
- We will look at these in more detail in the upcoming lectures.
- Once they gain access to the cluster what can they do is defined by authorization mechanisms.
- Authorization is implemented using role-based access controls where users are associated to groups with specific permissions.
- In addition, there are other authorization modules like the attribute-based access control, Node authorizers, webhooks, et cetera.
- Again, we look at these in more detail in the upcoming lectures.

### TLS Certificates
![TLS_Certificate](https://github.com/007chiragshah/Kubernetes/assets/131476637/f97d26c5-356c-49eb-8aef-0b5dc0e99d38)

- All communication with the cluster between the various components such as the ETCD cluster, the kube-controller-manager, scheduler, API 
  server, as well as those running on the worker nodes such as the Kubelet and the kube-proxy is secured using TLS encryption.
- We have a section entirely for this where we discuss and practice how to set up certificates between the various components.
- What about communication between applications within the cluster?
- By default, all Pods can access all other Pods within the cluster.
- Now, you can restrict access between them using network policies. 
- We will look at how exactly that is done later in the network policy section.
- So that was a high level overview of the various security primitives in Kubernetes.

***
## Authentication
![Authentication_process](https://github.com/007chiragshah/Kubernetes/assets/131476637/880e0b48-96df-440f-9967-6573285d75da)

- As we have seen already, the Kubernetes cluster consists of multiple nodes, physical or virtual and various components that work together.
- We have users like administrators that access the cluster to perform administrative tasks, the developers that access the cluster to test or 
  deploy applications.
- We have end users who access the applications deployed on the cluster, and we have third party applications accessing the cluster for 
  integration purposes.
- Throughout this section, we will discuss how to secure our cluster, by securing the communication between internal components and securing 
  management access to the cluster through authentication and authorization mechanisms.

### Accounts
![accounts](https://github.com/007chiragshah/Kubernetes/assets/131476637/c3f27ec1-82fd-43a9-a49d-bd158cf578ac)

- So we talked about the different users that may be accessing the cluster.
- Security of end users, who access the applications deployed on the cluster is managed by the applications themselves, internally.
- So we will take them out of our discussion.
- Our focus is on users' access to the Kubernetes cluster for administrative purposes.
- So we are left with two types of users, humans such as the administrators and developers, and robots such as other processes or services or 
  applications that require access to the cluster.
- Kubernetes does not manage user accounts natively.
- It relies on an external source like a file with user details or certificates or a third party identity service, like LDAP to manage these  
  users.
- And so you cannot create users in a Kubernetes cluster or view the list of users like this.
- However, in case of service accounts, Kubernetes can manage them. 
- You can create and manage service accounts using the Kubernetes API.
- We have a section on service accounts exclusively, where we discuss and practice more about service accounts.

![authenticate_user](https://github.com/007chiragshah/Kubernetes/assets/131476637/a2e43bf8-31d3-4210-883e-3d1ff738540e)

- For this lecture, we will focus on users in Kubernetes.
- All user access is managed by the API server, whether you're accessing the cluster through Kubecontrol tool or the API directly.
- All of these requests go through the Kube API server.
- The Kube API server authenticates the request before processing it.

### Auth Mechanisms
![Auth_Mechanisms](https://github.com/007chiragshah/Kubernetes/assets/131476637/21d14724-aa63-4e6c-a5f5-2c6ba96cc7cd)

- So how does the Kube API server authenticate? There are different authentication mechanisms that can be configured.
- You can have a list of username and passwords in a static password file or usernames and tokens in a static token file or you can 
  authenticate using certificates.
- And another option is to connect to third party authentication protocols like LDAP, Kerberos et cetera.
- We will look at some of these next.
- Let's start with static password and token files as it is the easiest to understand.

### Auth Mechanism - Basic
![Auth_basic](https://github.com/007chiragshah/Kubernetes/assets/131476637/cdb03aee-cc1c-4a13-9cde-2c0c10dee5d3)

- Let's start with the simplest form of authentication.
- You can create a list of users and their passwords in a CSV file and use that as the source for user information.
- The file has three columns, password, username, and user ID. 
- We then pass the file name as an option to the Kube API server.
- Remember the Kube API server service and the various options we looked at earlier in this course.
- That is where you must specify this option.
- You must then restart the Kube API server for these options to take effect.
- If you set up your cluster using the Kubeadm tool, then you must modify the Kube API server POD definition file.

![kube-api-server-conf](https://github.com/007chiragshah/Kubernetes/assets/131476637/d715c983-f5e2-4aac-9dc1-36deb7762e92)

- The Kubeadm tool will automatically restart the Kube API server once you update this file.
- To authenticate using the basic credentials while accessing the API server, specify the user and password in a curl command like this.

![pass_cred_while_access](https://github.com/007chiragshah/Kubernetes/assets/131476637/9409eee3-c89c-47fc-9791-fdedd3e15fe2)

- In the CSV file with the user details that we saw, we can optionally have a fourth column with the group details to assign users to specific 
  groups.
- Similarly, instead of a static password file, you can have a static token file.

![static_file](https://github.com/007chiragshah/Kubernetes/assets/131476637/776b535a-015e-4299-92a8-b4bc3285f73a)

- Here instead of password, you specify a token.
- Pass the token file as an option, tokenauth file to the Kube API server. 
- While authenticating specify the token as an authorization barrier token to your request like this.
- That's it for this lecture.

### Notes
- Remember that this authentication mechanism that stores usernames, passwords, and tokens in clear text in a static file, is not a 
  recommended approach as it is insecure.
- But I thought this was the easiest way to understand the basics of authentication in Kubernetes.
- Going forward, we will look at other authentication mechanisms.
- I also wanna point out that if you were trying this out in a Kubeadm setup, you must also consider volume mounts

***
## TLS Basics
- In this video, we will look at the absolute basics of what TLS certificates are, why you need them, and how you can configure certificates
  to secure SSH or web servers.
- A certificate is used to guarantee trust between two parties during a transaction.
- For example, when a user tries to access a web server, TLS certificates ensure that the communication between the user and the server is 
  encrypted and the server is who it says it is.

### Symmetric Encryption
![symmetric_encryption](https://github.com/007chiragshah/Kubernetes/assets/131476637/b42f1c59-da35-402f-8677-5feb7942808a)

- Let's take a look at a scenario.
- Without secure connectivity, if a user were to access his online banking application, the credentials he types in would be sent in a plain 
  text format.
- The hacker sniffing network traffic could easily retrieve the credentials and use it to hack into the user's bank account. 
- Well, that's obviously not safe, so you must encrypt the data being transferred using encryption keys.
- The data is encrypted using a key, which is basically a set of random numbers and alphabets.
- You add the random number to your data and you encrypt it into a format that cannot be recognized.
- The data is then sent to the server.
- The hacker sniffing the network gets the data, but can't do anything with it.
- However, the same is the case with the server receiving the data.
- It cannot decrypt the data without the key, so a copy of the key must also be sent to the server so that the server can decrypt and read the 
  message.
- Since the key is also sent over the same network, the attacker can sniff that as well and decrypt the data with it.
- This is known as symmetric encryption.
- It is a secure way of encryption, but since it uses the same key to encrypt and decrypt the data, and since the key has to be exchanged 
  between the and the receiver, there is a risk of a hacker gaining access to the key and decrypting the data, and that's where asymmetric 
  encryption comes in.

### asymmetric Encryption
![asymmetric_encryption](https://github.com/007chiragshah/Kubernetes/assets/131476637/7f8cb113-2c0c-45c7-9fdf-f901fb7b6879)

- Instead of using a single key to encrypt and decrypt data, asymmetric encryption uses a pair of keys, a private key and a public key.
- Well, they are private and public keys, but for the sake of this example, we will call it a private key and a public lock.
- We will get back to that at the end, but for now think of it as a key and a lock pair.
- A key, which is only with me, so it's private, a lock that anyone can access, so it's public.
- The trick here is, if you encrypt or lock the data with your lock, you can only open it with the associated key.
- So your key must always be secure with you and not be shared with anyone else, it's private, but the lock is public and maybe shared with
  others, but they can only lock something with it.
- No matter what is locked using the public lock, it can only be unlocked by your private key.
- Before we go back to our web server example, let's look at an even simpler use case of securing SSH access to servers using key pairs.
- You have a server in your environment that you need access to.
- You don't want to use passwords as they're too risky so you decide to use key pairs.
- You generate a public and private key pair. You can do this by running the SSH keys and command.
- It creates two files, ID_RSA is the private key and ID_RSA.pub is the public key. Well, not a public key, a public lock.
- You then secure your server by locking down all access to it, except through a door that is locked using your public lock.
- It's usually done by adding an entry with your public key into the server's SSH authorized_keys file.
- So you see the lock is public and anyone can attempt to break through.
- But as long as no one gets their hands on your private key, which is safe with you on your laptop, no one can gain access to the server.
- When you try to SSH, you specify the location of your private key in your SSH command.
- What if you have other servers in your environment? How do you secure more than one server with your key pair?
- Well, you can create copies of your public lock and place them on as many servers as you want.
- You can use the same private key to SSH into all of your servers securely.
- What if other users need access to your servers? Well, they can do the same thing.
- They can generate their own public and private key pairs.
- As the only person who has access to those servers, you can create an additional door for them and lock it with their public locks, copy 
  their public locks to all the servers, and now other users can access the servers using their private keys.

### Symatric Key with asymetric encryption
![sym_asym](https://github.com/007chiragshah/Kubernetes/assets/131476637/b0ee07d6-19b8-4123-8754-8114a640b242)

- Let's go back to our web server example.
- You see, the problem we had earlier with symmetric encryption was that the key used to encrypt data had to be sent to the server over the 
  network along with the encrypted data, and so there is a risk of the hacker getting the key to decrypt the data.
- What if we could somehow get the key to the server safely?
- Once the key is safely made available to the server, the server and client can safely continue communication with each other using symmetric 
  encryption.
- To securely transfer the symmetric key from the client to the server, we use asymmetric encryption.
- So we generate a public and private key pair on the server.
- We're going to refer to the public log as public key going forward now that you have got the idea.
- The SSH key gen command was used earlier to create a pair of keys for SSH purposes, so the format is a bit different.
- Here we use the open SSL command to generate a private and public key pair, and that's how they look.
- When the user first accesses the web server using HTTPS, he gets the public key from the server.
- Since the hacker is sniffing all traffic, let us assume he too gets a copy of the public key.
- We'll see what he can do with it. The user, in fact, the user's browser then encrypts the symmetric key using the public key provided by the 
  server.
- The symmetric key is now secure.
- The user then sends this to the server.
- The hacker also gets a copy.
- The server uses the private key to decrypt the message and retrieve the symmetry key from it.
- However, the hacker does not have the private key to decrypt and retrieve the symmetric key from the message it received.
- The hacker only has the public key with which he can only lock or encrypt a message and not decrypt the message.
- The symmetric key is now safely available only to the user and the server.
- They can now use the symmetric key to encrypt data and send to each other.
- The receiver can use the same symmetric key to decrypt data and retrieve information.
- The hacker is left with the encrypted messages and public keys with which he can't decrypt any data.
- With asymmetric encryption, we have successfully transferred the symmetric keys from the user to the server, and with symmetric encryption
  we have secured all future communication between them. Perfect.

### Another Way of Hacking
![another_way_hack](https://github.com/007chiragshah/Kubernetes/assets/131476637/033e43b2-6d88-46e5-9488-056c9efda173)

- The hacker now looks for new ways to hack into your account, and so he realizes that the only way he can get your credential is by getting  
  you to type it into a form he presents.
- So he creates a website that looks exactly like your bank's website.
- The design is the same, the graphics are the same, the website is a replica of the actual bank's website.
- He hosts the website on his own server.
- He wants you to think it's secure too, so he generates his own set of public and private key pairs and configures them on his web server.
- And finally, he somehow manages to tweak your environment or your network to route your request going to your bank's website to his servers.
- When you open up your browser and type the website address in, you see a very familiar page, the same logging page of your bank that you are 
  used to seeing, so you go ahead and type in the username and password.
- You make sure you type in STPS in the URL to make sure the communication is secure and encrypted.
- Your browser receives a key, you send encrypted symmetric key and then you send your credentials encrypted with the key and the receiver  
  decrypts the credentials with the same symmetric key.
- You've been communicating securely in an encrypted manner, but with the hacker's server.
- As soon as you send in your credentials, you see a dashboard that doesn't look very much like your bank's dashboard.

![hacked](https://github.com/007chiragshah/Kubernetes/assets/131476637/cca19ce4-a7c0-4030-85c2-dc6c99207ac0)

### Certificate
![certificate](https://github.com/007chiragshah/Kubernetes/assets/131476637/345a1afb-939d-4bc5-ae06-1052f12e3e52)

- What if you could look at the key you received from the server and say if it is a legitimate key from the real bank server?
- When the server sends the key, it does not send the key along, it sends a certificate that has the key in it. If you take a closer look at 
  the certificate, you will see that it is like an actual certificate but in a digital format.
- It has information about who the certificate is issued to, the public key of that server, the location of that server, et cetera.
- On the right, you see the output of an actual certificate.
- Every certificate has a name on it, the person or subject to whom the certificate is issued to that is very important as that is the field 
  that helps you validate their identity.

- If this is for a web server, this must match what the user types in in the URL on his browser.
- If the bank is known by any other names, and if they'd like their users to access their application with the other names as well, then all 
  those names should be specified in this certificate under the subject as native name section.
- But you see, anyone can generate a certificate like this.
- You could generate one for yourself saying you're Google, and that's what the hacker did in this case.
- He generated a certificate saying he is your bank's website.
- So how do you look at a certificate and verify if it is legit?

### Certificate Varification
- That is where the most important part of the certificate comes into play.
- Who signed and issued the certificate?
- If you generated a certificate then you'll have to sign it by yourself.
- That is known as a self-signed certificate.
- Anyone looking at the certificate you generated will immediately know that it is not a safe certificate, because you have signed it.
- If you looked at the certificate you received from the hacker closely, you would've noticed that it was a fake certificate that was signed 
  by the hacker himself.
- As a matter of fact, your browser does that for you.

![web_auth](https://github.com/007chiragshah/Kubernetes/assets/131476637/96038c99-ce1e-4ff6-a3b0-438d33d236bc)

- All of the web browsers are built in with a certificate validation mechanism while in the browser text the certificate received from the  
  server and validates it to make sure it is legitimate.
- If it identifies it to be a fixed certificate, then it actually warns you.
- So then how do you create a legitimate certificate for your web servers that the web browsers will trust?

### certificate Authority - CA Cert 
- How do you get your certificates signed by someone with authority?
- That's where certificate authorities or CAs comes in.
- They're well known organizations that can sign and validate your certificates for you.
- Some of the popular ones are Symantec, DigiCert, Comodo, GlobalSign, et cetera.
- The way this works is, you generate a certificate signing a request or CSR using the key you generated earlier and the domain name of your 
  website.
- You can do this again using the open SSL command.
- This generates a My-Bank.CSR file, which is the certificate signing request that should be sent to the CA for signing. It looks like this.

![ca crt](https://github.com/007chiragshah/Kubernetes/assets/131476637/5b7df03c-0da9-4afb-b6f7-f3a4bf940b95)

- The certificate authorities verify your details and once it checks out, they sign the certificate and send it back to you.

![ca_auth_cert](https://github.com/007chiragshah/Kubernetes/assets/131476637/cb35a6e3-eb5f-499b-b3bf-88d73a5c7bb4)

- You now have a certificate signed by a CA that the browsers trust.
- If hacker tried to get his certificate signed the same way, he would fail during the validation phase and his certificate would be rejected 
  by the CA.
- So the website that he's hosting won't have a valid certificate. The CAs use different techniques to make sure that you are the actual owner  
  of that domain.
- You now have a certificate signed by a CA that the browsers trust.
- But how do the browsers know that the CA itself was legitimate?
- For example, one if the certificate was signed by a fake CA, in this case, our certificate was signed by Symantec.
- How would the browser know Symantec is a valid CA and that the certificate was in fact signed by Symantec and not by someone who says they  
  are Symantec?
- The CAs themselves have a set of public and private key pairs.
- The CAs use their private keys to sign the certificates.
- The public keys of all the CAs are built in to the browsers.

![browser_CA](https://github.com/007chiragshah/Kubernetes/assets/131476637/f6eb578e-9a97-40f9-bc86-563eb6b1f41b)

- The browser uses the public key of the CA to validate that the certificate was actually signed by the CA themselves. 
- Now, these are public CAs that help us ensure the public websites we visit, like our banks, emails, et cetera, are legitimate.
- However, they don't help you validate sites hosted privately, say within your organization.
- For example, for accessing your payroll or internal email applications.
- For that, you can host your own private CAs.
- Most of these companies listed here have a private offering of their services, a CA server that you can deploy internally within your 
  company.
- You can then have the public key of your internal CAs server installed on all your employees browsers and establish secure connectivity 
  within your organization.

### Summary
- So let's summarize real quick.
- We have seen why you may want to encrypt messages being sent over a network.
- To encrypt messages, we use asymmetric encryption with a pair of public and private keys.
- An admin uses a pair of keys to secure SSH connectivity to the servers.
- The server uses a pair of keys to secure a HTTPS traffic.
- But for this, the server first sends a certificate signing request to a CA, the CA uses its private key to sign the CSR.
- Remember, all users have a copy of the CAs public key.
- The signed certificate is then sent back to the server.
- The server configures the web application with the signed certificate. Whenever a user accesses the web application, the server first sends 
  the certificate with its public key.
- The user, or rather the user's browser reads the certificate and uses the CAs public key to validate and retrieve the server's public key.
- It then generates a symmetric key that it wishes to use going forward for all communication.
- The symmetric key is encrypted using the server's public key and sent back to the server.
- The server uses its private key to decrypt the message and retrieve the symmetric key.
- The symmetric key is used for communication going forward.
- So the administrator generates a key pair for securing SSH. 
- The web server generates a key pair for securing the website with HTTPS.
- The certificate authority generates its own set of keeper to sign certificates.
- The end user though only generates a single symmetric key.
- Once he establishes trust with the website, he uses his username and password to authenticate to the web server.
- But the server's keepers, the client was able to validate that the server is who they say they are, but the server does not for sure know 
  if the client is who they say they are.
- It could be a hacker impersonating a user by somehow gaining access to his credentials, not over the network for sure, as we have secured it 
  already with TLS, maybe by some other means.
- Anyway, so what can the server do to validate that the client is who they say they are?
- For this, as part of the initial trust building exercise the server can request a certificate from the client.
- And so the client must generate a pair of keys and a signed certificate from a valid CA.
- The client then sends the certificate to the server for it to verify that the client is who they say they are.
- Now, you must be thinking, you have never generated a client certificate to access a website.
- Well, that's because TLS client certificates are not generally implemented on web servers.
- Even if they are, it's all implemented under the hosts. So a normal user don't have to generate and manage certificates manually.
- So that was the final piece about client certificates.
- This whole infrastructure, including the CA, the servers, the people, and the process of generating, distributing and maintaining digital  
  certificates is known as public key infrastructure or PKI.

- Finally, let me clear up something before you leave.
- I been using the analogy of a key and lock for private and public keys.
- If I give you the impression that only the lock or the public key can encrypt data, then please forgive me as it's not true.
- These are, in fact, two related or paired keys. You can encrypt data with any one of them and only decrypt data with the other. 
- You cannot encrypt data with one and decrypt with the same. 
- So you must be careful what you encrypt your data with. If you encrypt your data with your private key, then remember anyone with your 
  public key, which could really be anyone out there, will be able to decrypt and read your message.

### Naming Conversion
- Finally, a quick note on naming convention.
- Usually certificates with public key are named crt or pem extension,
- so that's server.crt, server.pem for server certificates or client.crt, or client.pem for client certificates.
- And private keys are usually with extension .key or -key.pem.
- For example, server.key or server-key.pem.
- So Just remember private keys have the word key in them usually, either as an extension or in the name of the certificate And one that   
  doesn't have the word key in them is usually a public key or certificate.

***
## TLS in Kubernetes
![TLS_recap](https://github.com/007chiragshah/Kubernetes/assets/131476637/e868f99b-fae9-4b88-86c0-323d80dec52a)

- In this lecture we look at securing your Kubernetes cluster with TLS certificates.
- In the previous lecture we saw what public and private keys are.
- How a server uses public and private keys to secure connectivity.
- We will call them serving certificates.
- We saw what a Certificate Authority is.
- We learned that the CA has its own set of public and private keepers that it uses to sign server certificates.
- We will call them root certificates.
- We also saw how a server can request a client to verify themselves using client certificates.
- So, three types of certificates, server certificates configured on the servers, root certificate configured on the CA servers, and then client 
  certificates configured on the clients.
- A quick note on naming convention before we go forward.
- You're going to see a lot of certificate files in this lecture, and it could be very confusing.
- So use this technique to know which one is which.
- Usually certificates with public keys are named CRT or PEM extension, so that's server CRT or server.PEM for server certificates or client.CRT or 
  client.PEM for client certificates And private keys are usually with extension.key or with a '-key' in the file names.
- For example, server.key or server-key.PEM.
- So just remember, private keys have the word key in them usually, either as an extension or in the name of the certificate.
- And one that doesn't have the word key in them is usually a public key or certificate.

### Kubernetes TLS
![TLS in Kubernetes](https://github.com/007chiragshah/Kubernetes/assets/131476637/fb3c5ed4-5dc8-44b0-b9a0-85b161cf735b)

- We will now see how these concepts relate to a Kubernetes cluster.
- The Kubernetes cluster consists of a set of master and worker nodes.
- Of course, all communication between these nodes need to be secure and must be encrypted.
- All interactions between all services and their clients need to be secure.
- For example, an administrator interacting with the Kubernetes cluster through the kubectl utility or while accessing the Kubernetes API directly
  must establish secure TLS connection.
- Communication between all the components within the Kubernetes cluster also need to be secured.
- So the two primary requirements are to have all the various services within the cluster to use server certificates and all clients to use client 
  certificates to verify they are who they say they are.

### Different components in kubernetes
![kubernetes_crts](https://github.com/007chiragshah/Kubernetes/assets/131476637/e3095080-3b0f-4857-a51d-9af62e23c561)

- Let's look at the different components within the Kubernetes cluster and identify the various servers and clients and who talks to who.
- Let's start with a kube-apiserver.
- As we know already, the API server exposes an HTTPS service that other components, as well as external users, use to manage the Kubernetes cluster.
- So it is a server and it requires certificates to secure all communication with its clients.
- So we generate a certificate and key pair.
- We call it APIserver.cert and APIserver.key.
- We will try to stick to this naming convention going forward.
- Anything with a .CRT extension is the certificate and .key extension is the private key.
- Also remember, these certificate names could be different in different Kubernetes setups depending on who and how the cluster was set up.
- So these names may be different in yours.
- In this lecture, we will try to use names that help us easily identify the certificate files.
- Another server in the cluster is the etcd server.
- The etcd server stores all information about the cluster.
- So it requires a pair of certificate and key for itself.
- We will call it etcdserver.crt and etcdserver.key.
- The other server component in the cluster is on the worker nodes.
- They are the kubelet services. They also expose an HTTPS API endpoint that the kube-apiserver talks to to interact with the worker nodes.
- Again, that requires a certificate and key pair.
- We call it kubelet.cert and kubelet.key. Those are really the server components in the Kubernetes cluster.
- Let's now look at the client components.
- Who are the clients who access these services? The clients who access the kube-apiserver are us, the administrators through kubectl Arrest API.
- The admin user requires a certificate and key pair to authenticate to the kube-API server.
- We will call it admin.crt, and admin.key. The scheduler talks to the kube-apiserver to look for pods that require scheduling and then get the API 
  server to schedule the pods on the right worker nodes.
- The scheduler is a client that accesses the kube-apiserver.
- As far as the kube-apiserver is concerned, the scheduler is just another client, like the admin user.
- So the scheduler needs to validate its identity using a client TLS certificate.
- So it needs its own pair of certificate and keys.
- We will call it scheduler.cert and scheduler.key. The Kube Controller Manager is another client that accesses the kube-apiserver, so it also requires
  a certificate for authentication to the kube-apiserver.
- So we create a certificate pair for it. The last client component is the kube-proxy.
- The kube-proxy requires a client certificate to authenticate to the kube-apiserver, and so it requires its own pair of certificate and keys.
- We will call them kubeproxy.crt, and kubeproxy.key.
- The servers communicate amongst them as well.
- For example, the kube-apiserver communicates with the etcd server.
- In fact, of all the components, the kube-apiserver is the only server that talks to the etcd server.
- So as far as the etcd server is concerned, the kube-apiserver is a client, so it needs to authenticate.
- The kube-apiserver can use the same keys that it used earlier for serving its own API service. The APIserver.crt, and the APIserver.key files. Or, you 
  can generate a new pair of certificates specifically for the kube-apiserver to authenticate to the etcd server.
- The kube-apiserver also talks to the kubelet server on each of the individual nodes.
- That's how it monitors the worker nodes for this.
- Again, it can use the original certificates, or generate new ones specifically for this purpose.

![group_cert](https://github.com/007chiragshah/Kubernetes/assets/131476637/cef205ec-7481-4579-8199-09bedef6ae4b)

- So that's too many certificates.
- Let's try and group them.
- There are a set of client certificates, mostly used by clients to connect to the kube-apiserver and there are a set of server site certificates used by 
  the kube-apiserver, etcd server, and kublet to authenticate their clients.
- We will now see how to generate these certificates.
- As we know already, we need a certificate authority to sign all of these certificates. 
- Kubernetes requires you to have at least one certificate authority for your cluster.
- In fact, you can have more than one.
- One for all the components in the cluster and another one specifically for etcd.

![etcd_crt](https://github.com/007chiragshah/Kubernetes/assets/131476637/e98f63c6-5d9a-4b76-94fa-b756613224a9)

- In that case, the etcd servers certificates and the etcd servers client certificates, which in this case is the API server client certificate, will be 
  all signed by the etcd server CA.
- For now, we will stick to just one CA for our cluster.
- The CA, as we know, has its own pair of certificate and key.
- We will call it CA.crt and CA.key.
- That should sum up all the certificates used in the cluster.

***
## Generate Certificate in kubernetes
### CA Certificates
![ca_certificates](https://github.com/007chiragshah/Kubernetes/assets/131476637/fae4e02e-ed19-4222-9f9a-d432b7850483)

- we'll look at how to generate the certificates for the cluster.
- To generate certificates, there are different tools available such as Easy-RSA, OpenSSL, or CFSSL, et cetera, or many others.
- In this lecture we will use OpenSSL tool to generate the certificates.
- This is where we left off. We will start with the CA certificates.
- First we create a private key using the OpenSSL command: 'openssl genrsa -out ca.key 2048'
- Then we use the OpenSSL Request command along with the key we just created to generate a certificate signing request.
- The certificate signing request is like a certificate with all of your details, but with no signature.
- In the certificate signing request we specify the name of the component the certificate is for in the Common Name, or CN field.
- In this case, since we are creating a certificate for the Kubernetes CA, we name it Kubernetes-CA.
- Finally, we sign the certificate using the OpenSSL X509 command, and by specifying the certificate signing request we generated in the previous 
- Since this is for the CA itself it is self-signed by the CA using its own private key that it generated in the first step.
- Going forward for all other certificates we will use the CA key pair to sign them.
- The CA now has its private key and route certificate file. Great.

### Client Certificate

![admin_user](https://github.com/007chiragshah/Kubernetes/assets/131476637/66282da7-1c94-4ceb-8c93-5a16955fd8c1)

- Let's now look at generating the client certificates.
- We start with the admin user.
- We follow the same process where we create a private key for the admin user using the OpenSSL command.
- We then generate a CSR and that is where we specify the name of the admin user, which is Kube Admin.
- A quick note about the name, it doesn't really have to be Kube Admin.
- It could be anything, but remember, this is the name that Kube Control client authenticates with and when you run the Kube Control command.
- So in the audit logs and elsewhere, this is the name that you will see.
- So provide a relevant name in this field.
- Finally, generate a signed certificate using the OpenSSL X five zero nine command.
- But this time you specify the CA certificate and the CA key.
- You're signing your certificate with the CA key pair.
- That makes this a valid certificate within your cluster.
- The signed certificate is then output to admin dot crt file.
- That is the certificate that the admin user will use to authenticate to Kubernetes cluster.
- If you look at it, this whole process of generating a key and a certificate pair is similar to creating a user account for a new user.
- The certificate is the validated User ID and the key is like the password.
- It's just that it's much more secure than a simple username and password. So this is for the admin user.
- How do you differentiate this user from any other users?
- The user account needs to be identified as an admin user and not just another basic user.
- You do that by adding the group details for the user in the certificate.
- In this case, a group named System Masters exists on Kubernetes with administrative privileges.
- We will discuss about groups later, but for now it's important to note that you must mention this information in your certificate signing request.
- You can do this by adding group details with the OU parameter while generating a certificate signing request.
- Once it's signed, we now have our certificate for the admin user with admin privileges.
- We follow the same process to generate client certificates for all other components that access the Kube API server.
- The kube-scheduler.
- Now, the kube-scheduler is a system component, part of the Kubernetes control pane, so its name must be prefixed with the keyword system.
- The same with kube-controller-manager.
- It is again a system component so its name must be prefixed with the keyword system And finally, kube-proxy.
- We will follow the same procedure to create the remaining three client certificates for API servers and kubelets when we create the server certificates 
  for them.
- So we will set them aside for now.
- Now, what do you do with these certificates?

![whatdowithcert](https://github.com/007chiragshah/Kubernetes/assets/131476637/72e3b638-98b9-4dd6-be6c-eccff389835a)

- Take the admin certificate, for instance, to manage the cluster.
- You can use this certificate instead of a username and password in a REST API call you make to the Kube API server.
- You specify the key, the certificate, and the CA certificate as options.
- That's one simple way.
- The other way is to move all of these parameters into a configuration file called kubeconfig.
- Within that, specify the API server endpoint details, the certificates to use, et cetera.
- That is what most of the Kubernetes clients use.
- We will look at kubeconfig in depth in one of the upcoming lectures.
- Okay, so we are now left with the server site certificates but before we proceed, one more thing.
- Remember in the prerequisite lecture we mentioned that for clients to validate the certificates sent by the server and vice versa, they all need a copy 
  of the certificate authorities public certificate.
- The one that we said is already installed within the user's browsers in case of a web application.

![ca_crt_for_all](https://github.com/007chiragshah/Kubernetes/assets/131476637/df91dcc5-7087-4133-a9d5-6235868116c7)

- Similarly in Kubernetes for these various components to verify each other, they all need a copy of the CA's root certificate.
- So whenever you configure a server or a client with certificates, you will need to specify the CA root certificate as well.

### Server Side Certificate
![ETCD_Server](https://github.com/007chiragshah/Kubernetes/assets/131476637/ac708abc-fc75-4389-beaa-f83f3f25ecd1)

- Let's look at the server-side certificates now.
- Let's start with the ETCD server. We follow the same procedure as before to generate a certificate for ETCD.
- We will name it ETCD dash server. 
- ETCD server can be deployed as a cluster across multiple servers as in a high availability environment.
- In that case, to secure communication between the different members in the cluster, we must generate additional peer certificates.
- Once the certificates are generated specify them while starting the ETCD server.
- There are key and cert file options where you specify the ETCD server keys.

![ETCD_apply](https://github.com/007chiragshah/Kubernetes/assets/131476637/6fa97502-07f9-48f9-9988-9033e72999ae)

- There are other options available for specifying the peer certificates and finally, as we discussed earlier, it requires the CA root certificate to 
  verify that the clients connecting to the ETCD server are valid.

### Kube-API servr
![kubeapi server](https://github.com/007chiragshah/Kubernetes/assets/131476637/baab528b-d1ea-4345-995d-b88c0f507673)

- Let's talk about the Kube API server now.
- We generate a certificate for the API server like before.
- But wait, the API server is the most popular of all components within the cluster.
- Everyone talks to the Kube API server.
- Every operation goes through the Kube API server. Anything moves within the cluster, the API server knows about it.
- You need information, you talk to the API server and so it goes by many names and aliases within the cluster.
- It's real name is Kube API server but some call it Kubernetes because for a lot of people who don't really know what goes under the hoods of 
  Kubernetes, the Kube API server is Kubernetes.
- Others like to call it Kubernetes.default.
- Well, some refer to it as Kubernetes.default.svc and some like to call it by its full name Kubernetes.default.svc.cluster.local.
- Finally, it is also referred to in some places simply by its IP address.
- The IP address of the host running the Kube API server or the pod running it.
- So all of these names must be present in the certificate generated for the Kube API server.
- Only then those referring to the Kube API server by these names will be able to establish a valid connection.

![kube_api_pass_config](https://github.com/007chiragshah/Kubernetes/assets/131476637/f22ccc38-3838-4aec-97f4-5f4f55083c4e)

- So we use the same set of commands as earlier to generate a key.
- In the certificate signing request you specify the name Kube API server.
- But how do you specify all the alternate names?
- For that, you must create an OpenSSL config file.
- Create an OpenSSL dot CNF file and specify the alternate names in the Alt Name section of the file.
- Include all the DNS names the API server goes by as well as the IP address. 
- Pass this config file as an option while generating the certificate signing request.
- Finally, sign the certificate using the CA certificate end key.
- You then have the Kube API server certificate. It is time to look at where we are going to specify these keys.
- Remember to consider the API client certificates that are used by the API server while communicating as a client to the ETCD and kubelet servers.
- The location of these certificates are passed in to the Kube API servers executable or service configuration file.
- First, the CA file needs to be passed in, to remember every component needs the CA certificate to verify its clients.
- Then we provide the API server certificates under the TLS cert options.
- We then specify the client certificates used by Kube API server to connect to the ETCD server again with the CA file.
- And finally, the Kube API server client certificates to connect to the kubelets.

### kubelet server
![kubectl_server](https://github.com/007chiragshah/Kubernetes/assets/131476637/12c835a6-7d82-4b30-8da0-62f475a817c4)

- Next comes the kubelets server.
- The kubelets server is an ACTPS API server that runs on each node, responsible for managing the node.
- That's who the API server talks to to monitor the node as well as send information regarding what pods to schedule on this node.
- As such, you need a key certificate pair for each node in the cluster.
- Now, what do you name these certificates? Are they all going to be named kubelets? No.
- They will be named after their nodes.
- Node zero one, node zero two, and node zero three.
- Once the certificates are created, use them in the kubelet config file.

![how_to_defn_crt](https://github.com/007chiragshah/Kubernetes/assets/131476637/805ef491-198b-4f55-afac-56caced8f211)

- As always, you specify the root CS certificate and then provide the kubelet node certificates.
- You must do this for each node in the cluster.
- We also talked about a set of client certificates that will be used by the kubelet to communicate with the Kube API server.
- These are used by the kubelet to authenticate into the Kube API server.
- They need to be generated as well.
- What do you name these certificates? The API server needs to know which node is authenticating and give it the right set of permissions so it requires 
  the nodes to have the right names in the right formats.
- Since the nodes are system components like the kube-scheduler and the controller-manager we talked about earlier, the format starts with the system 
  keyword, followed by node, and then the node name.
- In this case, node zero one to node zero three. And how would the API server give it the right set of permissions?
- Remember we specified a group name for the admin user so the admin user gets administrative privileges?
- Similarly, the nodes must be added to a group named System Nodes.
- Once the certificates are generated, they go into the kubeconfig files as we discussed earlier.

***
## View Certificate Details
![view_cert](https://github.com/007chiragshah/Kubernetes/assets/131476637/51d53934-8412-4a20-8d8a-7718e47e8a5c)

- we see how we can view certificates in an existing cluster.
- So you join a new team to help them manage their Kubernetes environment.
- You're a new administrator to this team.
- You've been told that there are multiple issues related to certificates in the environment.
- So you're asked to perform a health check of all the certificates in the entire cluster.
- What do you do?
- First of all, it's important to know how the cluster was set up.
- There are different solutions available for deploying a Kubernetes cluster, and they use different methods to generate and manage certificates.
- If you were to deploy a Kubernetes cluster from scratch you generate all the certificates by yourself, as we did in the previous lecture.
- Or else, if you were to rely on an automated provisioning tool like Cube ADM, it takes care of automatically generating and configuring the cluster for 
  you.
- While you deploy all the components as native services on the notes in the hard way, the Cube ADM tool deploys these as pods.
- So it's important to know where to look at, to view the right information.
- In this lecture, we're going to look, at a cluster provision by Cube ADM, as an example.
- In order to perform a health check, start by identifying all the certificates used in the system.
- I've created a sample Excel spreadsheet for you.
- Check out the resources linked at the end of this lecture to access it.
- So the idea is to create a list of certificate files used.
- There are paths, the names configured on them.
- The alternate names configured, if any, the organization the certificate account belongs to, the issue of the certificate and the expiration date on 
  the certificate.
- So how do you get these? Start with the certificate files used.

![kube-api-server](https://github.com/007chiragshah/Kubernetes/assets/131476637/7e5d5c64-b5fc-4f55-b21f-543f015fc7b8)

- For this, in an environment set up by Cube ADM, look for the Cube API server definition file under /etc/kubernetes/manifests folder.
- The command used to start the API server has information about all the certificates it uses.
- Identify the certificate file used for each purpose and note it down.
- Next, take each certificate and look inside it to find more details about that certificate.

### API Servr Certificate
![api-server-cert](https://github.com/007chiragshah/Kubernetes/assets/131476637/b6c36f9d-d5d4-433f-9e31-b21b33138e25)

- For example, we will start with the API server certificate file.
- Run the open SSL X509 command and provide the certificate file as input to decode the certificate and view details.
- Start with a name on the certificate under the subject section.
- In this case, it's Cube-API Server.
- Then the alternate names the Cube API server has many, so you must ensure all of them are there.
- And then check the validity section of the certificate to, identify the expiry date, and then the issuer of the certificate.
- This should be the CA who issued the certificate. Cube ADM names the Kubernetes CA, as Kubernetes itself.
- Follow the same procedure to identify information about all the other certificates.
- Things to look for:
   - Check to make sure you have the right names,
   - the right alternate names,
   - make sure the certificates are part of
   - the correct organization, and 
   - most importantly, they're issued by the right issuer and that the certificates are not expired.
- The certificate requirements are listed in detail in the Kubernetes documentation page.

### check Logs
![service_log](https://github.com/007chiragshah/Kubernetes/assets/131476637/a14b5300-6a0d-42b5-9b57-151767024c31)

- When you're running to issues you wanna start looking at logs.
- If you set up the cluster from scratch by yourself and the services are configured as "native services" in the OS, you wanna start looking at the 
  service logs using the operating systems logging functionality.

![etcd_master_log](https://github.com/007chiragshah/Kubernetes/assets/131476637/316c6af0-8e37-4453-8e54-d6c27d93bb83)

- In case you set up the cluster with Cube ADM then the various components are deployed as pods.
- So you can look at the logs, using the cube control logs command followed by the pod name.
- Sometimes if the core components, such as, the Kubernetes API server or the NCD server are down, the cube control commands won't function.
- In that case, you have to go one level down to Docker to fetch the logs.

![docker_log](https://github.com/007chiragshah/Kubernetes/assets/131476637/6e9854f8-052a-4c89-b14f-440fbad05ae4)

- List all the containers using the Docker PS-A command and then view the logs using the Docker logs command followed by the container ID.

***
## Certificate API

- In this lecture, we look at how to manage certificates and what the certificate API is in Kubernetes.
- So what have we done so far?
- I, as an administrator of the cluster, in the process of setting up the whole cluster, have set up a CA server, and bunch of certificates for various 
  components.
- We then started the services using the right certificates and it's all up and working.
- I am the only administrator and user of the cluster and I have my own admin certificate and key.
- A new admin comes into my team.
- She needs access to the cluster.
- We need to get her a pair of certificate and key pair for her to access the cluster.
- She creates her own private key, generates a certificate signing request, and sends it to me.
- Since I'm the only admin, I then take the certificate signing request to my CA server, gets it signed by the CA server using the CA server's private 
  key and route certificate, thereby generating a certificate and then sends the certificate back to her.
- She now has her own valid pair of certificate and key that she can use to access the cluster.
- The certificates have a validity period.
- It ends after a period of time.
- Every time it expires, we follow the same process of generating a new CSR and getting it signed by the CA.
- So we keep rotating the certificate files.
- We keep talking about the CA server, what is the CA server and where is it located in the Kubernetes setup?
- The CA is really just the pair of key and certificate files we have generated.
- Whoever gains access to these pair of files can sign any certificate for the Kubernetes environment.
- They can create as many users as they want put whatever privileges they want.
- So these files need to be protected and stored in a safe environment.
- Say we place them on a server that is fully secure, now that server becomes your CA server.
- The certificate key file is safely stored in that server and only on that server.
- Every time you want sign a certificate you can only do it by logging into that server.
- As of now, we have the certificates place on the Kubernetes master node itself, so the master node is also our CA server.
- The Kubeadm tool does the same thing.
- It creates a CA pair of files and stores that on the master node itself.
- So far we have been signing requests manually, but as, and when the users increase and your team grows you need a better automated way to manage the 
  certificates, signing requests, as well as to rotate certificates when they expire.

![cert-api-server](https://github.com/007chiragshah/Kubernetes/assets/131476637/417c03b0-c793-44de-9788-054311230d81)

- Kubernetes has a built in certificates API that can do this for you. 
- With the certificates API, you now send a certificate signing request directly to Kubernetes through an API call.
- This time when the administrator receives a certificate signing request, instead of logging onto the master node and signing the certificate by 
  himself, he creates a Kubernetes API object called certificate signing request.
- Once the object is created all certificate signing requests can be seen by administrators of the cluster.
- The request can be reviewed and approved easily using Kube control commands.
- This certificate can then be extracted and shared with the user.

### How it done
![done-](https://github.com/007chiragshah/Kubernetes/assets/131476637/71eeccc2-97bd-4e6a-a2f5-a58d615cc16c)

- Let's see how it is done.
- A user first creates a key then generates a certificate signing request, using the key with her name on it, then sends the request to the 
  administrator.
- The administrator takes a key and creates a certificate signing request object.

![done- 2](https://github.com/007chiragshah/Kubernetes/assets/131476637/1059ab66-2b12-4cfa-9acc-0211b02f1e32)

- The certificate signing request object is created like any other Kubernetes object using a manifest file with the usual fields.
- The kind is certificate signing request.
- Under the spec section, specify the groups the user should be part of, and lists the usages of the account as a list of strings.
- The request field is where you specify the certificate signing request sent by the user but you don't specify it as plain text.
- Instead, it must be encoded using the base 64 command.
- Then, move the encoded text into the request field and then submit the request.
- Once the object is created all certificate signing requests can be seen by administrators by running the Kubectl, get CSR command.

![done-3](https://github.com/007chiragshah/Kubernetes/assets/131476637/628df9c2-5d0b-43ed-9b7e-5757f17e376c)

- Identify the new request and approve the request by running the Kubectl certificate approved command.
- Kubernetes signs the certificate using the CA key pairs and generates a certificate for the user.
- This certificate can then be extracted and shared with the user.

![done-4](https://github.com/007chiragshah/Kubernetes/assets/131476637/aee4a4e6-e4e2-4d14-b69b-cf3ba01ead3c)

- View the certificate by viewing it in a YAML format.
- The generated certificate is part of the output, but as before, it is in a base 64 and coded format.
- To decode it, take the text and use the base 64 utilities decode option.
- This gives the certificate in a plain text format.
- This can then be shared with the end user.

### Who does all this?
- Now that we have seen how it works
- Let's see who does all of this for us.
- If you look at the Kubernetes control plane you see the Kube-api server, the scheduler, the control manager, and CD server, et cetera.
- Which of these components is actually responsible for all the certificate related operations?
- All the certificate related operations are carried out by the controller manager.
- If you look closely at the controller manager, you will see that it has controllers in it called as CSR approving, CSR signing, et cetera, that are 
  responsible for carrying out these specific tasks.
- We know that if anyone has to sign certificates they need the CA servers route certificate and private key.

![kubecontrl-manage yaml](https://github.com/007chiragshah/Kubernetes/assets/131476637/c3e6b379-4a1a-4cdf-8272-25da4da573a5)

- The Controller Manager service configuration has two options where you can specify this.

![kubectrl-2](https://github.com/007chiragshah/Kubernetes/assets/131476637/2430c876-3437-48e5-8fd4-1bbb39fc841a)

![kubectrl-3](https://github.com/007chiragshah/Kubernetes/assets/131476637/08c2af14-c23b-4edc-a5ec-280b9583c3e1)

![kubectrl-4](https://github.com/007chiragshah/Kubernetes/assets/131476637/6c98ba07-77f1-4f6c-ad62-45662ef759b5)

![kubectrl-5](https://github.com/007chiragshah/Kubernetes/assets/131476637/c51e298e-09d8-4c51-a14c-fe77853198d8)

***
## kubeconfig
![kubeconf-1](https://github.com/007chiragshah/Kubernetes/assets/131476637/5ba0e38b-0651-4309-a493-4ec391132c31)

- In this lecture, we look at kubeconfigs in Kubernetes.
- So far, we have seen how to generate a certificate for a user.
- You've seen how a client uses the certificate file and key to query the Kubernetes REST API for a list of pods using cURL.
- In this case, my cluster is called my kube playground, so send a cURL request to the address of the kube-apiserver while passing in the bearer files, 
  along with the CA certificate as options.
- This is then validated by the API server to authenticate the user.
- Now, how do you do that while using the kubectl command?

![kubeconf-2](https://github.com/007chiragshah/Kubernetes/assets/131476637/54d8def6-263d-4f06-9130-fdaee12565aa)

- You can specify the same information using the options server, client key, client certificate, and certificate authority with the kubectl utility.
- Obviously, typing those in every time is a tedious task, so you move this information to a configuration file called as kubeconfig.
- And then specify this file as the kubeconfig option in your command.
- By default, the kubectl tool looks for a file named config under a directory.kube under the user's home directory.
- So if you clear the kubeconfig file there, you don't have to specify the path to the file explicitly in the kubectl command.
- That's the reason you haven't been specifying any options for your kubectl commands so far.
- The kubeconfig file is in a specific format.

### Kube-config file
![kubeconf-1](https://github.com/007chiragshah/Kubernetes/assets/131476637/12feca26-31e2-40d4-9c57-0058f11564ae)

- The kubeconfig file is in a specific format.
- Let's take a look at that.
- The config file has three sections: clusters, users, and contexts.
- Clusters are the various Kubernetes clusters that you need access to.
- Say you have multiple clusters for development environment or testing environment or prod or for different organizations or on different cloud 
  providers, et cetera. All those go there.
- Users are the user accounts with which you have access to these clusters.
- For example, the admin user, a dev user, a prod user, et cetera.
- These users may have different privileges on different clusters.
- Finally, contexts marry these together.
- Contexts define which user account will be used to access which cluster.
- For example, you could create a context named admin@production that will use the admin account to access a production cluster.
- Or I may want to access the cluster I have set up on Google with the dev user's credentials to test deploying the application I built.
- Remember, you're not creating any new users or configuring any kind of user access or authorization in the cluster with this process.
- You're using existing users with their existing privileges and defining what user you're going to use to access what cluster.
- That way you don't have to specify the user certificates and server address in each and every kubectl command you run.
- So how does it fit into our example?
- The server specification in our command goes into the cluster section.
- The admin user's keys and certificates goes into the user section.
- You then create a context that specifies to use the my kube admin user to access the my kube playground cluster.

![kube-config-file-2](https://github.com/007chiragshah/Kubernetes/assets/131476637/ae15361b-0b9c-4de1-8378-bae95d3a1bd5)

- Let's look at a real kubeconfig file now.
- The kubeconfig file is in a YAML format.
- It has API version set to v1.
- The kind is config. And then it has three sections as we discussed:
- one for clusters, one for contexts and one for users.
- Each of these is an array format.
- That way you can specify multiple clusters, users or contexts within the same file.
- Under clusters, we add a new item for our kube playground cluster.
- We name it my kube playground and specify the server address under the server field.
- It also requires the certificate of the certificate authority.
- We can then add an entry into the user's section to specify details of my kube admin user.
- Provide the location of the client certificate and key pair so we have now defined the cluster and the user to access the cluster.
- Next, we create an entry under the context section to link the two together.
- We will name the context my kube admin at my kube playground.
- We will then specify the same name we used for cluster and user.

![kube-config-file-3](https://github.com/007chiragshah/Kubernetes/assets/131476637/f5c57380-1fe1-427c-a081-ac8edae4cd8d)

- Follow the same procedure to add all the clusters you daily access, the user credentials you use to access them, as well as the context.
- Once the file is ready, remember, you don't have to create any object, like you usually do for other Kubernetes objects.
- The file is left as is and is read by the kubectl command and the required values are used.
- Now, how does kubectl know
- which context to choose from? We've defined three contexts here.
- Which one should it start with?
- You can specify the default context used by adding a field current context to the kubeconfig file, specify the name of the context to use.
- In this case, kubectl will always use the context dev user at Google to access the Google clusters using the dev user's credentials.
- There are command line options available

### View and Modify the config
![kube-config-file-4](https://github.com/007chiragshah/Kubernetes/assets/131476637/8fa1ac18-d9ed-4615-9e71-486a9e146fc4)

- There are command line options available within kubectl to view and modify the kubeconfig files.
- To view the current file being used, run the kubectl config view command.
- It lists the cluster's contexts and users, as well as the current context that is set.
- As we discussed earlier, if you do not specify which kubeconfig file to use, it ends up using the default file located in the folder .kube in the 
  user's home directory.
- Alternatively, you can specify a kubeconfig file by passing the kubeconfig option in the command line like this.

![kube-config-file-5](https://github.com/007chiragshah/Kubernetes/assets/131476637/312c9f36-926b-4c89-98ed-698588d3c6bf)

- We will move our custom config to the home directory so this becomes our default config file.
- So how do you update your current context?
- So you've been using my kube admin user to access my kube playground.
- How do you change the context to use prod user to access the production cluster?
- Run the kubectl config use context command to change the current context to the prod user at production context.
- This can be seen in the current context field in the file.
- So yes, the changes made by kubectl config command actually reflects in the file.

![kube-config-file-6](https://github.com/007chiragshah/Kubernetes/assets/131476637/b8077193-b91f-40ad-a5e4-4929b96cca4a)

- You can make other changes in the file, update or delete items in it using other variations of the kubectl config command.
- Check them out when you get time.

### Name Spaces
![namespace-1](https://github.com/007chiragshah/Kubernetes/assets/131476637/1f06f597-6de1-4296-b372-b78eadf0e29f)

- What about namespaces?
- For example, each cluster may be configured with multiple namespaces within it.
- Can you configure a context to switch to a particular namespace? Yes.
- The context section in the kubeconfig file can take additional field called namespace where you can specify a particular namespace.
- This way, when you switch to that context, you will automatically be in a specific namespace.

![cert-in-kube-1](https://github.com/007chiragshah/Kubernetes/assets/131476637/d561b381-d676-48c6-a129-eb6a25dd9e23)

- Finally, a word on certificates.
- You have seen paths to certificate files mentioned in kubeconfig like this.
- Well, it's better to use the full path like this.

![cert-in-kube-2](https://github.com/007chiragshah/Kubernetes/assets/131476637/e4cff3dc-81a1-4b07-ad56-d36e23d59952)

- But remember, there's also another way to specify the certificate credentials.
- Let's look at the first one, for instance, where we configure the path to the certificate authority.
- We have the contents of the ca.crt file on the right.
- Instead of using certificate authority field and the path to the file, you may optionally use the certificate authority data field and provide the 
  contents of the certificate itself but not the file as is.
- Convert the contents to a Base64 encoded format and then pass that in.
- Similarly, if you see a file with the certificate's data in the encoded format, use the Base64 decode option to decode the certificate.

***
## API Groups
![api_group-1](https://github.com/007chiragshah/Kubernetes/assets/131476637/a165b763-c08e-4b9b-bf4e-aab835bc7f22)

- Before we head into authorization it is necessary to understand about API groups in Kubernetes.
- But first, what is the Kubernetes API? We learned about the Kube API server.
- Whatever operations we have done so far with the cluster, we've been interacting with the API server one way or the other, either through the Kube 
  control utility or directly via REST.
- Say we want to check the version we can access the API server at the master notes address followed by the port, which is 6-4-4-3, by default, and the 
  API version. It returns the version.
- Similarly, to get a list of pods you would access the URL api/v1/pods.
- Our focus in this lecture is about these API pods the version, and the API.
- The Kubernetes API is grouped into multiple such groups based on their purpose, such as one for APIs, one for health, one for metrics and logs, etc.
- The version API is for viewing the version of the cluster, as we just saw.
- The Metrics and Health API are used to monitor the health of the cluster. The logs are used for integrating with third-party logging applications.
- In this video, we will focus on the APIs responsible for the cluster functionality.
- These APIs are categorized into two: the core group and the named group.

![api_group-2](https://github.com/007chiragshah/Kubernetes/assets/131476637/434c5bee-bf71-46be-bc51-ea3d4d6f34c6)

- The core group is where all core functionality exists,
- such as name, spaces, pods, replication controllers, events and points, nodes, bindings, persistent volumes, persistent volume claims, conflict maps, 
  secrets, services, et cetera.

![api_group-3](https://github.com/007chiragshah/Kubernetes/assets/131476637/11c8f387-367d-4d85-95ed-1c80dabdf15b)

- The named group APIs are more organized and going forward, all the newer features are going to be made available through these named groups.
- It has groups under it for apps, extensions, networking, storage, authentication, authorization, et cetera. Shown here are just a few. 
- Within apps, you have deployments, replica sets, stateful sets.
- Within networking, you have network policies.
- Certificates have these certificate signing requests that we talked about earlier in the section.
- So the ones at the top are API groups, and the ones at the bottom are resources in those groups.
- Each resource in this has a set of actions associated with them; Things that you can do with these resources, such as list the deployments, get 
  information about one of these deployments, create a deployment, delete a deployment, update a deployment, watch a deployment, et cetera.
- These are known as verbs.

![api_group-4](https://github.com/007chiragshah/Kubernetes/assets/131476637/17bcaf41-ca5f-480d-b341-0b7c24630dbd)

- The Kubernetes API reference page can tell you what the API group is for each object; select an object, and the first section in the documentation page 
  shows it's group details,
- v1 core is just v1.

![api_group-5](https://github.com/007chiragshah/Kubernetes/assets/131476637/363c0922-c7b5-41ba-8d77-f40b85d8ad31)

- You can also view these on your Kubernetes cluster.
- Access your Kube API server at port 6-4-4-3 without any path and it will list you the available API groups. 
- And then, within the named API groups it returns all the supported resource groups.

![api_group-6](https://github.com/007chiragshah/Kubernetes/assets/131476637/e4201daf-c79e-46c8-9580-6e8c43ebae4b)

- A quick note on accessing the cluster API like that.
- If you were to access the API directly through cURL as shown here, then you will not be allowed access except for certain APIs like version, as you 
  have not specified any authentication mechanisms.
- So you have to authenticate to the API using your certificate files by passing them in the command line like this.

![kubectl-proxy-1](https://github.com/007chiragshah/Kubernetes/assets/131476637/acaf2990-e309-4fb8-a12d-97fbad13f0ac)

- An alternate option is to start a Kube control proxy client.
- The Kube control proxy command launches a proxy service locally on port 8-0-0-1 and uses credentials and certificates from your Kube config file to 
  access the cluster.
- That way, you don't have to specify those in the cURL command.
- Now you can access the Kube control proxy service at port 8-0-0-1 and the proxy will use the credentials from Kube config file to forward your request 
  to the Kube API server.
- This will list all available APIs at root.
- So here are two terms that kind of sound the same;
- The Kube proxy and Kube control proxy. Well, they're not the same.
- We discussed about Kube proxy earlier this course.
- It is used to enable connectivity between pods and services across different nodes in the cluster.
- We discuss about Kube proxy in much more detail later in this course.
- Whereas Kube control proxy is an ACTP proxy service created by Kube control utility to access the Kube API server.

![api_group-key-takeway](https://github.com/007chiragshah/Kubernetes/assets/131476637/45052dc2-298d-45c5-8ce7-a4d1ee4f54f6)

- So what to take away from this?
- All resources in Kubernetes are grouped into different API groups.
- At the top level, you have core API group and named API group.
- Under the named API group, you have one for each section.
- Under these API groups, you have the different resources and each resource has a set of associated actions known as verbs.
- In the next section on authorization,
- we can see how we use these to allow or deny access to users.

***
## Authorization
- We saw how someone can gain access to a cluster.
- We saw different ways that someone, a human or a machine, can get access to the cluster.
- Once they gain access, what can they do? That's what authorization defines.

![Auth-1](https://github.com/007chiragshah/Kubernetes/assets/131476637/762c5591-17db-42da-846f-21648d721d9f)

- First of all, why do you need authorization in your cluster?
- As an administrator of the cluster we were able to perform all sorts of operations in it,
- such as viewing various objects like pods and nodes and deployments creating or deleting objects such as adding or deleting pods or even nodes in the 
  cluster.
- As an admin, we are able to perform any operation but soon we will have others accessing the cluster as well
- such as the other administrators, developers, testers or other applications like monitoring applications or continuous delivery applications like 
  Jenkins, et cetera.
- So, we will be creating accounts for them to access the cluster by creating usernames and passwords or tokens, or signed TL certificates or service 
  accounts as we saw in the previous lectures.
- But we don't want all of them to have the same level of access as us.
- For example, we don't want the developers to have access to modify our cluster configuration, like adding or deleting nodes or the storage or 
  networking configurations.
- We can allow them to view but not modify, but they could have access to deploying applications.
- The same goes with service accounts, we only want to provide the external application the minimum level of access to perform its required operations.
- When we share our cluster between different organizations or teams, by logically partitioning it using name spaces, we want to restrict access to the 
  users to their name spaces alone.
- That is what authorization can help you within the cluster.
- There are different authorization mechanisms supported by Kubernetes:
   1. Node Authorisation,
   2. Attribute based Authorisation,
   3. Role based authorisation, and
   4. Webhook

### 1. Node Authorisation
![Auth-2-Node_auth](https://github.com/007chiragshah/Kubernetes/assets/131476637/afaee415-7fe8-445f-abeb-dfc956a5cfda)

- We know that the Kube API Server is accessed by users like us for management purposes, as well as the kubelets on node within the cluster for 
  management process within the cluster.
- The kubelet accesses the API server to read information about services and points, nodes, and pods.
- The kubelet also reports to the Kube API Server with information about the node, such as its status.
- These requests are handled by a special authorizer known as the Node Authorizer.
- In the earlier lectures, when we discussed about certificates, we discussed that the kubelets should be part of the system nodes group and have a name 
  prefixed with system node. 
- So any request coming from a user with the name system node and part of the system nodes group is authorized by the node authorizer, and are granted 
  these privileges, the privilege is required for a kubelet.
- So that's access within the cluster.

### 2. Attribute based authorisation
![Auth-3-ABAC](https://github.com/007chiragshah/Kubernetes/assets/131476637/373e04e4-8f90-4ff5-b1be-8f5fd1358024)

- Let's talk about external access to the API. For instance, a user.
- Attribute-based authorization is where you associate a user or a group of users with a set of permissions.
- In this case, we say the dev user can view, create and delete pods.
- You do this by creating a policy file with a set of policies defined in adjacent format this way you pass this file into the API server.

![Auth-4-ABAC-2](https://github.com/007chiragshah/Kubernetes/assets/131476637/9c0cbbfb-d7a4-45cd-a60d-9967af014b28)

- Similarly, we create a policy definition file for each user or group in this file.
- Now, every time you need to add or make a change in the security, you must edit this policy file manually and restart the Kube API Server.
- As such, the attribute-based access control configurations are difficult to manage.

### 3. Role based authorisation
![Auth-5-RBAC](https://github.com/007chiragshah/Kubernetes/assets/131476637/3c690627-1180-4200-8a23-2a2cbaaef87e)

- Role-based access controls make these much easier. 
- With role-based access controls, instead of directly associating a user or a group with a set of permissions, we define a role, in this case for 
  developers.
- We create a role with the set of permissions required for developers then we associate all the developers to that role.
- Similarly, create a role for security users with the right set of permissions required for them then associate the user to that role.
- Going forward, whenever a change needs to be made to the user's access we simply modify the role and it reflects on all developers immediately.
- Role-based access controls provide a more standard approach to managing access within the Kubernetes cluster.
- We will look at role-based access controls in much more detail in the next lecture.

### 4. Webhook
![Auth-6-Webhook](https://github.com/007chiragshah/Kubernetes/assets/131476637/d2f79992-4d44-4c0c-af53-10b181a81d08)

- Now, what if you want to outsource all the authorization mechanisms?
- Say you want to manage authorization externally and not through the built-in mechanisms that we just discussed.
- For instance, Open Policy Agent is a third-party tool that helps with admission control and authorization.
- You can have Kubernetes make an API call to the Open Policy Agent with the information about the user and his access requirements, and have the Open 
  Policy Agent decide if the user should be permitted or not.
- Based on that response, the user is granted access.

### Authorization Mode
![Auth-7-Auth-Mode](https://github.com/007chiragshah/Kubernetes/assets/131476637/63c0b474-6a94-4cab-8cd3-65a39734a07f)

- Now, there are two more modes in addition to what we just saw: 1. Always Allow, and 2. Always Deny
- As the name states, Always Allow, allows all requests without performing any authorization checks.
- Always Deny, denies all requests.
- So, where do you configure these modes? Which of them are active by default? Can you have more than one at a time?
- How does authorization work if you do have multiple ones configured?
- The modes are set using the Authorization Mode Option on the Kube API Server.
- If you don't specify this option, it is set to Always Allow by default.
- You may provide a comma separated list of multiple modes that you wish to use.
- In this case, I wanna set it to node-rbac and webhook.
- When you have multiple modes configured your request is authorized using each one in the order it is specified.

![Auth-8-Auth-Mode-2](https://github.com/007chiragshah/Kubernetes/assets/131476637/babf69c7-44b7-4a2b-b0fc-c745646321fb)

- For example, when a user sends a request it's first handled by the Node Authorizer.
- The Node Authorizer handles only node requests, so it denies the request.
- Whenever a module denies a request it is forwarded to the next one in the chain.
- The role-based access control module performs its checks and grants the user permission.
- Authorization is complete and user is given access to the requested object.
- So, every time a module denies the request it goes to the next one in the chain and as soon as a module approves the request no more checks are done 
  and the user is granted permission.

***
## Roll Based Access Control in Detail - RBAC
![rbac-1](https://github.com/007chiragshah/Kubernetes/assets/131476637/cf78c868-93c6-4b39-9551-5e2bb22741ac)

- So how do we create a role? We do that by creating a role object.
- So, we create a role definition file with the API version set to our back.authorization.K.IU/V1 and kind said to role, we name the role developer as we 
  are creating this role for developers, and then we specify rules.
- Each rule has three sections: API groups, resources, and works.
- The same things that we talked about in one of the previous lectures.
- For Core group you can leave the API group section as blank.
- For any other group, you specify the group name.
- The resources that we want to give developers access to are pods.
- The actions that they can take are list, get, create, and delete.
- Similarly, to allow the developers to create conflict maps, we add another rule to create config map.
- You can add multiple rules for a single role like this.
- Create the role using the cube control create roll command.

![rbac-2](https://github.com/007chiragshah/Kubernetes/assets/131476637/53f58dd9-a167-4ec3-94d5-dbbac7dda404)

- The next step is to link the user to that role.
- For this, we create another object called roll binding.
- The roll binding object links a user object to a role.
- We will name it dev user to Developer Binding. The kind is role binding.
- It has two sections.
- The subjects is where we specify the user details.
- The roll ref section is where we provide the details of the roll we created.
- Create the role binding using the cube control create command.
- Also note that the roles and role bindings fall under the scope of name spaces.
- So here the dev user gets access to pot and convict maps within the default name space.
- If you want to limit the dev user's access within a different name space then specify the name space within the metadata of the definition file while 
  creating them.

### View Roles
![rbac-3-view](https://github.com/007chiragshah/Kubernetes/assets/131476637/b303fb62-8f2b-40f5-ba4d-928df03730cf)

- To view the created roles, run the kubectl get rolls command.
- To list role bindings, run the cube control, get roll bindings command.
- To view more details about the role, run the cube control describe role developer command.
- Here you see the details about the resources and permissions for each resource.

![rbac-4-view-2](https://github.com/007chiragshah/Kubernetes/assets/131476637/f22ec162-ad2e-46d0-a1a4-7d851a094d24)

- Similarly, to view details about rule bindings run the kubectl describe rolled bindings command.
- Here you can see details about an existing role binding.

![rbac-5-checkacces](https://github.com/007chiragshah/Kubernetes/assets/131476637/7ddb0472-bd64-40c6-bb57-fc29b89fe61f)

- What if you being a user would like to see if you have access to a particular resource in the cluster?
- You can use the Q control oath can I command, and check if you can say, create deployments, or say delete notes.
- If you're an administrator, then you can even impersonate another user to check their permission.
- For instance, say you were tasked to create necessary set of permissions for a user to perform a set of operations, and you did that, but you would 
  like to test if what you did is working.
- You don't have to authenticate as the user to test it.
- Instead, you can use the same command with the AS user option like this.
- Since we did not grant the developer permissions to create deployments, it returns no.
- The dev user has access to creating pods though.
- You can also specify the name space in the command like this, the dev user does not have permission to create a pod in the test name space.

![rbac-6-resourcename](https://github.com/007chiragshah/Kubernetes/assets/131476637/e01530c0-87bd-4f42-9cef-723c0e62273d)

- Well, a quick note on resource names.
- We just saw how you can provide access to users for resources like pods within the name space.
- You can go one level down and allow access to specific resources alone.
- For example, say you have five parts in namespace you wanna give access to a user to pods, but not all pods.
- You can restrict access to the blue and orange pod alone by adding a resource names field to the rule.

***
## Cluster Roles
![cr-1](https://github.com/007chiragshah/Kubernetes/assets/131476637/15afce06-c3f3-43cd-aa75-8c8d35528441)

- When we talked about roles and role bindings, we said that roles and role bindings are namespaced, meaning they are created within namespaces.
- If you don't specify a namespace, they are created in the default namespace and control access within that namespace alone.

![cr-2-namespace](https://github.com/007chiragshah/Kubernetes/assets/131476637/b1570f14-9deb-4834-a7e1-a2819e5b8ef9)

- In one of the previous lectures,
- we discussed about namespaces and how it helps in grouping, or isolating, resources like pods, deployments, and services.
- But what about other resources like nodes?
- Can you group or isolate nodes within a namespace?
- Like can you say node 01 is part of the dev namespace? No, those are cluster-wide or cluster-scoped resources.
- They cannot be associated to any particular namespace.
- So the resources are categorized as either namespaced or cluster-scoped.

![cr-3-namespace-2](https://github.com/007chiragshah/Kubernetes/assets/131476637/6ff7636c-0611-4475-9520-4702deddc031)

- Now we have seen a lot of namespaced resources throughout this course, like pods, and replica sets, and jobs, deployments, services, secrets, and in 
  the last lecture, we saw two new roles and role bindings.
- These resources are created in the namespace you specify when you created them.
- If you don't specify a namespace, they are created in the default namespace.
- To view them, or delete them, or update them, you always specify the right namespace
- The cluster-scoped resources are those where you don't specify a namespace when you create them, like nodes, persistent volumes, versus the cluster 
  roles and cluster roled bindings that we're gonna look at in this lecture.
- Certificate signing request we saw earlier, and namespace objects themselves, are, of course, not namespaced.
- Note that this is not a comprehensive list of resources.
- To see a full list of namespaced and non-namespaced resources, run the kubectl API resources command with the namespaced option set.

![cr-4-namespace-3](https://github.com/007chiragshah/Kubernetes/assets/131476637/6a2c1f5d-ea6f-4b2f-a7f6-328b0cdd4823)

- In the previous lecture, we saw how to authorize a user to namespace resources.
- We used roles and role bindings for that.
- But how do we authorize users to cluster-wide resources like nodes or persistent volumes.
- That is where you use cluster roles and cluster role bindings.

![cr-5](https://github.com/007chiragshah/Kubernetes/assets/131476637/75c67aba-a088-4bfa-8d99-abac0959e5bb)

- Cluster roles are just like roles, except they are for cluster-scoped resources.
- For example, a cluster admin role can be created to provide a cluster administrator permissions to view, create, or delete nodes in a cluster.
- Similarly, a storage administrator role can be created to authorize a storage admin to create persistent volumes and claims.
- Create a cluster role definition file with the kind cluster role and specify the rules as we did before.
- In this case, the resources are nodes, then create the cluster role.

![cr-6](https://github.com/007chiragshah/Kubernetes/assets/131476637/d5dedae8-0d75-42f8-b8a0-79bbbb65371e)

- For this, we create another object called cluster role binding.
- The role binding object links the user to the role.
- We will name it Cluster Admin Role Binding.
- The kind is cluster role binding.
- Under subjects, we specify the user details, cluster admin user in this case.
- The role ref section is where we provide the details of the cluster role we created.
- Create the role binding using the kubectl create command.

![cr-7](https://github.com/007chiragshah/Kubernetes/assets/131476637/29432ecb-f8ad-47de-8e65-b45f9287bedb)

- One thing to note before I let you go.
- We said that cluster roles and binding are used for cluster-scoped resources, but that is not a hard rule.
- You can create a cluster role for namespaced resources as well.
- When you do that, the user will have access to these resources across all namespaces.
- Earlier, when we created a role to authorize a user to access pod, the user had access to pods in a particular namespace alone. With cluster roles, 
  when you authorize a user to access the pods, the user gets access to all pods across the cluster.
- Kubernetes creates a number of cluster roles by default when the cluster is first set up.

***
## Service Accounts
![sa-](https://github.com/007chiragshah/Kubernetes/assets/131476637/c89fbe14-b808-4388-bdf4-71a28b8e8c9e)

- In this lecture, we will talk about service accounts in Kubernetes.
- The concept of service accounts is linked to other security related concepts in Kubernetes, such as authentication, authorization, role-based access 
  controls, et cetera.
- However, as part of the Kubernetes for the application developers exam curriculum, you only need to know how to work with service accounts.
- We have detailed sections covering the other concepts and security in the Kubernetes administrators course.
- So there are two types of accounts in Kubernetes: a user account and a service account.
- As you might already know, the user account is used by humans, and service accounts are used by machines.
- A user account could be for an administrator accessing the cluster to perform administrative tasks, or a developer accessing the cluster to deploy 
  applications, et cetera.
- A service account could be an account used by an application to interact with a Kubernetes cluster.
- For example, a monitoring application like Prometheus uses a service account to pull the Kubernetes API for performance metrics.
- An automated build tool like Jenkins uses service accounts to deploy applications on the Kubernetes cluster.

![sa-2](https://github.com/007chiragshah/Kubernetes/assets/131476637/9273a011-5f59-496f-bf59-e220ace7be06)

- Let's take an example.
- I've built a simple Kubernetes dashboard application named My Kubernetes Dashboard.
- It's a simple application built in Python, and all that it does when deployed is retrieve the list of pods on a Kubernetes cluster by sending a request 
  to the Kubernetes API and displayed on a webpage.
- In order for my application to query the Kubernetes API,it has to be authenticated.

### create service account
![sa- 3](https://github.com/007chiragshah/Kubernetes/assets/131476637/102a093f-af3a-4791-9edd-51f37af11442)

- To create a service account, run the command kubectl create serviceaccount followed by the account name, which is dashboard -sa in this case.
- To view the service accounts, run the kubectl get serviceaccount command.
- This will list all the service accounts.
- When the service account is created, it also creates a token automatically.
- The service account token is what must be used by the external application while authenticating to the Kubernetes API.
- The token, however, is stored as a secret object.
- In this case, it's named dashboard -sa -token -kbbdm.

![sa-4](https://github.com/007chiragshah/Kubernetes/assets/131476637/78a11cc0-cfa6-4a6d-b16d-077d73c4b88e)

- So when a service account is created, it first creates the service account object, and then generates a token for the service account.
- It then creates a secret object and stores that token inside the secret object.
- The secret object is then linked to the service account.
- To view the token, view the secret object by running the command kubectl describe secret.

![sa-5](https://github.com/007chiragshah/Kubernetes/assets/131476637/80ec6824-5c3a-47a6-98db-e4839a9df136)

- This token can then be used as an authentication bearer token while making a REST call to the Kubernetes API.
- For example, in this simple example using curl, you could provide the bearer token as an authorization header while making a REST call to the 
  Kubernetes API.
- In case of my custom dashboard application, copy and paste the token into the tokens field to authenticate the dashboard application.
- So that's how you create a new service account and use it.

![sa-6](https://github.com/007chiragshah/Kubernetes/assets/131476637/beb32794-8a4c-4673-866c-98b5478f2f76)

- You can create a service account, assign the right permissions using role-based access control mechanisms,
- which is out of scope for this course, and export your service account tokens and use it to configure your third-party application to authenticate to 
  the Kubernetes API.
- But what if your third-party application is hosted on the Kubernetes cluster itself?
- For example, we can have our custom Kubernetes dashboard application or the Prometheus application deployed on the Kubernetes cluster itself.
- In that case, this whole process of exporting the service account token and configuring the third-party application to use it can be made simple by 
  automatically mounting the service token secret as a volume inside the pod hosting the third-party application.
- That way, the token to access the Kubernetes API is already placed inside the pod and can be easily read by the application.
- You don't have to provide it manually.

### Default Service Account
![sa-7](https://github.com/007chiragshah/Kubernetes/assets/131476637/504e5a0c-9a28-48b7-8610-8d89f9ca6e85)

- If you go back and look at the list of service accounts, you will see that there is a default service account that exists already.
- For every name space in Kubernetes, a service account named default is automatically created.
- Each namespace has its own default service account.
- Whenever a pod is created, the default service account and its token are automatically mounted to that pod as a volume mount.
- For example, we have a simple pod definition file that creates a pod using my custom Kubernetes dashboard image.
- We haven't specified any secrets or volume mounts in the definition file.
- However, when the pod is created if you look at the details of the pod by running the kubectl describe pod command,
- you see that a volume is automatically created from the secret named default token, which is in fact the secret containing the token for this default 
  service account.
- The secret token is mounted at location /var/run/secret/kubernetes.io/serviceaccount inside the pod.

![sa-8](https://github.com/007chiragshah/Kubernetes/assets/131476637/22cb6c03-c09e-4330-bd70-7d8a79afb1c5)

- So from inside the pod, if you run the ls command to list the contents of the directory, you will see the secret mounted as three separate files.
- The one with the actual token is the file named token.
- If you view contents of that file, you will see the token to be used for accessing the Kubernetes API.
- Now, remember that the default service account is very much restricted.
- It only has permission to run basic Kubernetes API queries.

### To change the service account
![sa-9](https://github.com/007chiragshah/Kubernetes/assets/131476637/ca9031fc-734e-4297-ac17-89886afc5ea4)

- Now, remember that the default service account is very much restricted.
- It only has permission to run basic Kubernetes API queries.
- If you'd like to use a different service account such as the one we just created, modify the pod definition file to include a service account field, 
  and specify the name of the new service account.
- Remember, you cannot edit the service account of an existing pod.
- You must delete and recreate the pod.
- However, in case of a deployment, you will be able to edit the service account as any changes to the pod definition file will automatically trigger a 
  new rollout for the deployment.
- So the deployment will take care of deleting and recreating new pods with the right service account.
- When you look at the pod details now, you see that the new service account is being used.
- So remember, Kubernetes automatically mounts the default service account if you haven't explicitly specified any.
- You may choose not to mount a service account automatically by setting the automountServiceAccountToken field to false in the pod's back section.

***
## Image Security
![is-1](https://github.com/007chiragshah/Kubernetes/assets/131476637/08017daf-16cb-4520-ad85-89807146bd80)

- We will start with the basics of image names and then work our way towards secure image repositories and how to configure your pods to use images from 
  secure repositories.
- We deployed a number of different kinds of pods hosting different kinds of applications throughout this course, like web apps and databases and Redis 
  cache, et cetera.
- Let's start with a simple pod definition file.
- For instance, here we have used the Nginx image to deploy an Nginx container.

![is-2](https://github.com/007chiragshah/Kubernetes/assets/131476637/dcf0db0a-0896-41c2-b7e3-6967fdcfb032)

- Let's take a closer look at this image name.
- The name is Nginx but what is this image and where is this image pulled from?
- This name follows Docker's image naming convention.
- Nginx here is the image or the repository name.
- When you say Nginx, it's actually library slash Nginx.
- The first part stands for the user or the account name.
- So, if you don't provide a user or account name, it assumes it to be library.
- Library is the name of the default account where Docker's official images are stored.
- These images promote best practices and are maintained by a dedicated team who are responsible for reviewing and publishing these official images.
- Now, if you were to create your own account and create your own repositories or images under it, then you would use a similar pattern.
- So instead of library, it would be your name or your company's name.
- Now, where are these images stored and pulled from?
- Since we have not specified the location where these images are to be pulled from, it is assumed to be Docker's default registry, Docker hub.
- The DNS name for which is docker.io.
- The registry is where all the images are stored.
- Whenever you create a new image or update an image, you push it to the registry and every time anyone deploys this application, it is pulled from the 
  registry.
- There are many other popular registries as well.
- Google's registry is at gcr.io, where a lot of Kubernetes related images are stored, like the ones used for performing end-to-end tests on the cluster.
- These are all publicly accessible images that anyone can download and access.

![is-3](https://github.com/007chiragshah/Kubernetes/assets/131476637/868184f8-9882-46d2-8808-720ef772a753)

- When you have applications built in-house that shouldn't be made available to the public, hosting an internal private registry may be a good solution.
- Many cloud service providers, such as AWS, Azure or GCP, provide a private registry by default.
- On any of these solutions, be it on Docker hub or Google's registry or your internal private registry, you may choose to make a repository private so 
  that it can be accessed using a set of credentials.
- From Docker's perspective, to run a container using a private image, you first log into your private registry using the Docker login command. Input 
  your credentials.
- Once successful, run the application using the image from the private registry.

![is-4](https://github.com/007chiragshah/Kubernetes/assets/131476637/2ac6cd56-b36f-4536-90e1-e3d563b4bbd3)

- Going back to our pod definition file, to use an image from our private registry, we replace the image name with the full path to the one in the 
  private registry.
- But how do we implement the authentication, the login part? How does Kubernetes get the credentials to access the private registry? 
- Within Kubernetes, we know that the images are pulled and run by the Docker run time on the worker nodes.
- How do you pass the credentials to the docker run times on the worker nodes?
- For that, we first create a secret object with the credentials in it.
- The secret is of type docker registry and we name it regcred.
- Docker registry is a built in secret type that was built for storing Docker credentials.
- We then specify the registry server name, the username to access the registry, the password, and the email address of the user.
- We then specify the secret inside our pod definition file under the image pull secret section.
- When the pod is created, Kubernetes or the kubelets on the worker node uses the credentials from the secret to pull images.

***
## Docker Security
![docker-1](https://github.com/007chiragshah/Kubernetes/assets/131476637/4209cbc8-4f37-4ee9-95c0-4e1b85e2cb30)

- we will talk about security contexts in Kubernetes.
- But before we get into that, it is important to have some knowledge about security in Docker.
- In this lecture, we will look at the various concepts related to security in Docker.
- Let us start with a host with Docker installed on it.
- This host has a set of its own processes running, such as a number of operating system processes, the Docker daemon itself, the SSH server, et cetera.
- We will now run an Ubuntu Docker container that runs a process that sleeps for an hour.
- We have learned that unlike virtual machines, containers are not completely isolated from their host.
- Containers and the host share the same kernel.
- Containers are isolated using namespaces in Linux.
- The host has a namespace and the containers have their own namespace.
- All the processes run by the containers are in fact run on the host itself but in their own namespace.

![docker-2](https://github.com/007chiragshah/Kubernetes/assets/131476637/7c663934-c413-4d4f-9915-b9d0744f1de5)

- As far as the Docker container is concerned, it is in its own namespace and it can see its own processes only.
- It cannot see anything outside of it or in any other namespace.
- So when you list the processes from within the Docker container, you see the sleep process with a process ID of one.

![docker-3](https://github.com/007chiragshah/Kubernetes/assets/131476637/98e0c8a5-8ade-4dac-924c-fe9790ec6de5)

- For the Docker host, all processes of its own, as well as those in the child namespaces are visible as just another process in the system.
- So when you list the processes on the host, you see a list of processes, including the sleep command but with a different process ID.
- This is because the processes can have different process IDs in different namespaces, and that's how Docker isolates containers within a system. So 
  that's process isolation.
- Let us now look at users in context of security.
- The Docker host has a set of users, a root user, as well as a number of non-root users.
- By default, Docker runs processes within containers as the root user.
- This can be seen in the output of the commands we ran earlier.
- Both within the container and outside the container on the host, the process is run as the root user.
- Now, if you do not want the process within the container to run as the root user you may set the user using the user option within the Docker run 
  command and specify the new user ID.
- You will see that the process now runs with the new user ID.

![docker-4](https://github.com/007chiragshah/Kubernetes/assets/131476637/fba93c4b-d7ad-4ec5-8934-9e2114f6d5cf)

- Another way to enforce user security is to have this defined in the Docker image itself at the time of creation.
- For example, we will use the default Ubuntu image and set the user ID to 1,000 using the user instruction.
- Then build the custom image.
- We can now run this image without specifying the user ID and the process will be run with the user ID 1,000.
- Let us take a step back.
- What happens when you run containers as the root user? Is the root user within the container the same as the root user on the host?
- Can the process inside the container do anything that the root user can do on the system? If so, isn't that dangerous?
- Well, Docker implements a set of security features that limits the abilities of the root user within the container.
- So the root user within the container isn't really like the root user on the host.
- Docker uses Linux capabilities to implement this.
- As we all know, the root user is the most powerful user on a system.
- The root user can literally do anything, and so does a process run by the root user.
- It has unrestricted access to the system, from modifying files and permissions on files, access control, creating or killing processes, setting group 
  ID or user ID, performing network-related operations,
- such as binding two network ports, broadcasting on a network, controlling network ports, system-related operations, like rebooting the host, 
  manipulating system clock, and many more.

***
## Security Context
![cs-1](https://github.com/007chiragshah/Kubernetes/assets/131476637/13dbbf26-91b5-4f8a-9f1d-8a078555917a)

- As we saw in the previous lecture, when you run a Docker container, you have the option to define a set of security standards,
- such as the ID of the user used to run the container, the Linux capabilities that can be added or removed from the container, et cetera.

![cs-2](https://github.com/007chiragshah/Kubernetes/assets/131476637/d57ee319-4978-48c4-919a-a8384e2e9c1a)

- These can be configured in Kubernetes as well.
- As you know already, in Kubernetes, containers are encapsulated in Pods.
- You may choose to configure the security settings at a container level or at a Pod level.
- If you configure it at a Pod level, the settings will carry over to all the containers within the Pod.
- If you configure it at both the Pod and the container, the settings on the container will override the settings on the Pod.
- Let us start with a Pod definition file.
- This pod runs an ubuntu image with the sleep command.
- To configure security context on the container, add a field called security context under the spec section of the Pod.
- Use the run as user option to set the user ID for the Pod.

![cs-3](https://github.com/007chiragshah/Kubernetes/assets/131476637/0395f97d-7321-4b2a-b20d-ee8a8b0048f3)

- To set the same configuration on the container level, move the whole section under the container specification like this.
- To add capabilities, use the capabilities option, and specify a list of capabilities to add to the Pod.
- Well, that's all on Security Contexts in Kubernetes.

***
## Network Policies
![np-1](https://github.com/007chiragshah/Kubernetes/assets/131476637/3835b38d-64f2-4220-b274-d9c3e1b08252)

- So let us first get our networking and security basics right.
- We will start with a simple example of a traffic flowing through a web app and database server.
- So you have a web server serving front end to users an app server serving backend APIs, and a database server.
- The user sends in a request to the web server at port 80.
- The web server then sends a request to the API server at port 5000 in the backend.
- The API server then fetches data from the database server at port 3306, and then sends the data back to the user. A very simple setup.

![np-2](https://github.com/007chiragshah/Kubernetes/assets/131476637/dbe84fcd-5d70-4aee-b33f-7b42542b68ac)

- So there are two types of traffic here, ingress and egress.
- For example, for a web server, the incoming traffic from the users is an ingress traffic and the outgoing request to the app server is egress traffic 
  and that is denoted by the straight arrow.
- When you define ingress and egress, remember you're only looking at the direction in which the traffic originated.
- The response back to the user denoted by the dotted lines do not really matter.
- Similarly, in case of the backend API server, it receives ingress traffic from the web server on port 5000 and has egress traffic to port 3306 to the 
  database server.
- And from the database server's perspective, it receives ingress traffic on port 3306 from the API server.

![np-3](https://github.com/007chiragshah/Kubernetes/assets/131476637/3a543aad-66cd-46d3-92fa-610ba34143ab)

- If we were to list the rules required to get this working,
- we would have an ingress rule that is required to accept HTTP traffic on port 80 on the web server, an egress rule to allow traffic from the web server 
  to port 5000 on the API server,
- An ingress rule to accept traffic on port 000 on the API server and an egress rule to allow traffic to port 3306 on the database server.
- And finally, an ingress rule on the database server to accept traffic on port 3306.
- So that's the basic of traffic flow and rules.

### Network Security

![np-4](https://github.com/007chiragshah/Kubernetes/assets/131476637/8c112e88-82e4-406a-bdb1-6c4814592062)

- Let us now look at network security in Kubernetes.
- So we have a cluster with a set of nodes hosting a set of pods and services.
- Each node has an IP address and so does each pod as well as service.

![np-5](https://github.com/007chiragshah/Kubernetes/assets/131476637/4300028c-9305-4efb-9d36-449ac95b5e2c)

- One of the prerequisite for networking in Kubernetes is whatever solution you implement, the pods should be able to communicate with each other 
  without having to configure any additional settings like routes.
- For example, in this network solution, all pods are on a virtual private network that spans across the node in the Kubernetes cluster and they can all 
  by default reach each other using the IPs or pod names or services configured for that purpose.
- Kubernetes is configured by default with an all allow rule that allows traffic from any pod to any other pod or services within the cluster.

### Network Policy Again..
![np-6](https://github.com/007chiragshah/Kubernetes/assets/131476637/cfd99a8e-01d6-4991-886c-378f20707478)

- Let us now bring back our earlier discussion and see how it fits into Kubernetes.
- For each component in the application, we deploy a pod.
- One for the front end web server, for the API server and one for the database.
- We create services to enable communication between the as well as to the end user.
- Based on what we discussed in the previous slide, by default, all the three pods can communicate with each other within the Kubernetes cluster.
- What if we do not want the front end web server to be able to communicate with the database server directly?
- Say, for example, your security teams and audits require you to prevent that from happening.
- That is where you would implement a network policy to allow traffic to the DB server only from the API server.
- And network policy is another object in the Kubernetes namespace just like pods, replica sets or services, you link a network policy to one or more 
  pods.
- You can define rules within the network policy.

![np-7](https://github.com/007chiragshah/Kubernetes/assets/131476637/8ca22bf0-a4c8-48cc-b832-74e1326b9dd8)

- In this case, I would say only allow ingress traffic from the API pod on port 3306.
- Once this policy is created, it blocks all other traffic to the pod and only allows traffic that matches the specified rule.
- Again, this is only applicable to the pod on which the network policy is applied.

### Network Policy - Selector
![np-8](https://github.com/007chiragshah/Kubernetes/assets/131476637/4c3ef173-7eed-4e10-bdce-1a868bd93894)

- So how do you apply or link a network policy to a pod?
- We use the same technique that was used before to link replica sets or services to pod, labels and selectors.
- We label the pod and use the same labels on the port selector field in the network policy and then we build our rule.
- Under policy types, specify whether the rule is to allow ingress or egress traffic or both.

![np-9](https://github.com/007chiragshah/Kubernetes/assets/131476637/f6531872-30c7-437c-b957-5aebc5057c70)

- In our case, we only want to allow ingress traffic to the DB pod, so we add ingress.
- Next, we specify the ingress rule.
- That allows traffic from the API pod and you specify the API pod again using labels and selectors.
- And finally, the port to allow traffic on, which is 3306.

![np-10](https://github.com/007chiragshah/Kubernetes/assets/131476637/8e55fa77-8581-4008-9087-fedc0f8717b8)

- Let us put all that together.
- We start with a blank object definition file, and as usual, we have API version, kind, metadata and spec.
- The API version is networking.kh.io/v1.
- The kind is network policy, we will name the policy DB-policy and then under the spec section,
- we will first move the pod selector to apply this policy to the DB pod.
- Then we will move the rule we created in the previous slide under it, and that's it.

![np-11](https://github.com/007chiragshah/Kubernetes/assets/131476637/31fc7cde-6567-47d0-9ac0-5098fbe7a597)

- We have our first network policy ready.
- Now note that ingress or egress isolation only comes into effect if you have ingress or egress in the policy types.
- In this example, there's only ingress in the policy type
- which means only ingress traffic is isolated and all egress traffic is unaffected.
- Meaning the pod is able to make any egress calls and they're not blocked.
- So for an egress or ingress isolation to take place, note that you have to add them under the policy types as seen here.
- Otherwise, there is no isolation.
- Run the cube control create command to create the policy.

![np-12](https://github.com/007chiragshah/Kubernetes/assets/131476637/b7a3769d-f155-4cdc-9522-1d3116c4e124)


***
# Storage

- https://github.com/007chiragshah/Docker/wiki/Docker-Beginners#docker-storage


***
## Volumes
- Before we head into persistent volumes let us start with volumes in Kubernetes.
- Let us look at volumes in Docker first.
- Docker containers are meant to be transient in nature, which means they are meant to last only for a short period of time.
- They're called upon when required to process data and destroyed once finished.
- The same is true for the data within the container.
- The data is destroyed, along with the container.
- To persist data processed by the containers, we attach a volume to the containers when they are created.
- The data processed by the container is now placed in this volume, thereby retaining it permanently.
- Even if the container is deleted, the data generated or processed by it remains.

### Volume in Kubernetes
- Just as in Docker, the pods created in Kubernetes are transient in nature. 
- When a pod is created to process data, and then deleted, the data processed by it, gets deleted as well.
- For this, we attach a volume to the pod.
- The data generated by the pod is now stored in the volume, and even after the pod is deleted, the data remains.

### How it works ?
![vol1](https://github.com/007chiragshah/Kubernetes/assets/131476637/4367be1a-793e-4a6d-8222-49831c391607)

- We have a single node Kubernetes cluster.
- We create a simple pod that generates a random number between one and hundred, and writes that with file at slash O P T slash number dot out.
- It then gets deleted along with the random number.
- To retain the number generated by the pod,
- we create a volume. And a volume needs a storage.
- When you create a volume, you can choose to configure its storage in different ways.
- We will look at the various options in a bit, but for now we will simply configure it to use a directory on the host.
- In this case, I specify a path, forward slash data, on the host.
- This way, any files created in the volume would be stored in the directory data on my node.
- Once the volume is created, to access it from a container we mount the volume to a directory inside the container.
- We use the volume mounts field in each container to mount the data volume to the directory, slash O P T within the container.
- The random number will now be written to slash O P T mount inside the container, which happens to be on the data volume, which is in fact the data 
  directory on the host.
- When the pod gets deleted, the file with the random number still lives on the host.

***
## Persistent Volume
![pv1](https://github.com/007chiragshah/Kubernetes/assets/131476637/cec7d204-872b-41c0-a058-2e3c72999d11)

- In the last lecture, we learned about volumes.
- Now we will discuss persistent volumes in Kubernetes.
- When we created volumes in the previous section, we configured volumes within the pod definition file, so every configuration information required to 
  configure storage for the volume goes within the pod definition file.
- Now, when you have a large environment with a lot of users deploying a lot of pods, the users would have to configure storage every time for each pod.
- Whatever storage solution is used, the users who deploys the pods would have to configure that on all pod definition files in his environment.
- Every time there are changes to be made the user would have to make them on all of his pods.
- Instead, you would like to manage storage more centrally.
- You would like it to be configured in a way that an administrator can create a large pool of storage and then have users carve out pieces from it as 
  required.
- That is where persistent volumes can help us.
- A persistent volume is a cluster-wide pool of storage volumes configured by an administrator to be used by users deploying applications on the cluster.
- The users can now select storage from this pool using persistent volume claims.

![pv3](https://github.com/007chiragshah/Kubernetes/assets/131476637/08376615-619b-465b-800d-942387dacfd5)

- Let us now create a persistent volume.
- We start with the base template and update the API version.
- Set the kind to persistent volume and name it PV-Vol 1.
- Under the spec section, specify the access modes.
- Access mode defines how a volume should be mounted on the hosts, whether in a read-only mode or read/write mode, et cetera.
- The supported values are ReadOnlyMany, ReadWriteOnce, or ReadWriteMany mode. Next is the capacity.
- Specify the amount of storage to be reserved for this persistent volume, which is set to 1 GB here.
- Next comes the volume type.
- We will start with the hostPath option that uses storage from the node's local directory.
- Remember, this option is not to be used in a production environment.
- To create the volume, run Kube Control, create command, and to list the created volume, run the Kube Control, get persistent volume command.
- Replace the host path option with one of the supported storage solutions as we saw in the previous lecture, like AWS Elastic Block Store, et cetera.

***
## Persistent Volume Claims
![pvc1](https://github.com/007chiragshah/Kubernetes/assets/131476637/7348a7bf-c343-4fed-828b-e5f2146068ad)

- on Persistent Volume Claims in Kubernetes.
- In the previous lecture, we created a Persistent Volume.
- Now, we will try to create a Persistent Volume Claim to make the storage available to a note.
- Persistent Volumes and Persistent Volume Claims are two separate objects in the Kubernetes name space.
- An administrator creates a set of persistent volumes, and a user creates persistent volume claims to use the storage.

## Binding

![pvc3](https://github.com/007chiragshah/Kubernetes/assets/131476637/56998781-29b2-4e86-93b4-3adec4f4726a)

- Once the persistent volume claims are created,
- Kubernetes binds the persistent volumes to claims based on the request and properties set on the volume.
- Every Persistent Volume Claim is bound to a single Persistent Volume.
- During the binding process, Kubernetes tries to find a Persistent Volume that has sufficient capacity, as requested by the claim.
- And any other request properties such as, access modes, volume modes, storage class, et cetera.

![pvc4](https://github.com/007chiragshah/Kubernetes/assets/131476637/e92eb1ef-0a1f-4f3f-b112-1cb1d40abbd6)

- However, if there are multiple possible matches for a single claim, and you would like to specifically use a particular volume, you could still use 
  labels and selectors to bind to the right volumes.
- Finally, note that a smaller claim may get bound to a larger volume if all the other criteria matches, and there are no better options.
- There is a one to one relationship between claims and volumes, so no other claims can utilize the remaining capacity in the volume.

![pvc5](https://github.com/007chiragshah/Kubernetes/assets/131476637/c0286986-902c-496e-9e6b-323eba73ba3c)

- If there are no volumes available, the persistent volume claim will remain in a pending state until newer volumes are made available to the cluster.
- Once newer volumes are available, the claim would automatically be bound to the newly available volume.

### Create PVC
![pvc6](https://github.com/007chiragshah/Kubernetes/assets/131476637/566b4d2c-91ec-4958-be9a-ce8cc533b515)

- Let us now create a persistent volume claim.
- We start with a blank template.
- Set the API version to V1 and kind to persistent volume claim.
- We will name it, "My Claim", under specification.
- Set the access modes to read, write once. And set resources to request a storage of 500 megabytes.
- Create the claim using cube control, create command.
- To view the created claim, run the cube control, get persistent volume claim command.
- We see the claim in a pending state.

![pvc7](https://github.com/007chiragshah/Kubernetes/assets/131476637/cc41b95d-6011-47d4-bd00-17b475942c1c)

- When the claim is created, Kubernetes looks at the volume created previously.
- The access modes match.
- The capacity requested is 500 megabytes, but the volume is configured with one GB of storage.
- Since there are no other volumes available, the Persistent Volume Claim is bound to the Persistent Volume.

### View PVC
![pvc8](https://github.com/007chiragshah/Kubernetes/assets/131476637/d049c58e-eed7-4efc-8014-4fefe71906c1)

- When we run the get volumes command, again, we see the claim is bound to the Persistent Volume we created. Perfect.

## Delete PVC
![pvc9](https://github.com/007chiragshah/Kubernetes/assets/131476637/be8f478d-a777-40d4-9bf5-c8dc9eefffd0)

- To delete a PVC, run the cube control, delete persistent volume claim command.
- But what happens to the underlying persistent volume when the claim is deleted?
- You can choose what is to happen to the volume.
- By default, it is set to retain.
- Meaning the persistent volume will remain until it is manually deleted by the administrator.
- It is not available for reuse by any other claims. Or, it can be deleted automatically.
- This way, as soon as the claim is deleted, the volume will be deleted as well.
- Thus, freeing up storage on the end storage device.
- Or, a third option is to recycle.
- In this case, the data in the data volume will be scrubbed before making it available to other claims.

***
## Storage classes
![sc1](https://github.com/007chiragshah/Kubernetes/assets/131476637/8a88c50c-1a8b-4350-8bb0-9ab3f0a75991)

- In the previous lectures,
- we discussed about how to create PVs, and then create PVCs to claim that storage, and then use the PVCs in the pod definition files as volumes.
- In this case, we create a PVC from a Google Cloud persistent disk.
- The problem here is that before this PV is created, you must have created the disk on Google Cloud.
- Every time an application requires storage, you have to first manually provision the disk on Google Cloud, and then manually create a persistent volume 
  definition file using the same name as that of the disk that you created.
- That's called static provisioning volumes.

![sc2](https://github.com/007chiragshah/Kubernetes/assets/131476637/0be6de0a-3208-4f62-b8be-a0584f7223e5)

- It would've been nice if the volume gets provisioned automatically when the application requires it, and that's where storage classes come in.
- With storage classes, you can define a provisioner, such as Google Storage, that can automatically provision storage on Google Cloud and attach that to 
  pods when a claim is made.
- That's called dynamic provisioning of volumes.
- You do that by creating a storage class object with the API version set to storage.k8.io/v1, specify a name, and use provisioner as Kubernetes.io/gce- 
  pd.


![sc3](https://github.com/007chiragshah/Kubernetes/assets/131476637/b08c335d-7752-4a2d-b1b2-60c0f542393c)

- So going back to our original state where we have a pod using a PVC for its storage, and the PVC is bound to a PV, we now have a storage class, so we 
  no longer need the PV definition, because the PV and any associated storage is going to be created automatically when the storage class is created.
- For the PVC to use the storage class we defined, we specify the storage class name in the PVC definition.
- That's how the PVC knows which storage class to use.
- Next time a PVC is created, the storage class associated with it uses the defined provisioner to provision a new disk with the required size on GCP, 
  and then creates a persistent volume, and then binds the PVC to that volume.
- So remember that it still creates a PV, it's just that you don't have to manually create PV anymore.
- It's created automatically by the storage class.

### Storage Classes
![sc5](https://github.com/007chiragshah/Kubernetes/assets/131476637/309b876d-25a6-4739-8bf9-45c03dece402)

- We used the GCE provisioner to create a volume on GCP.
- There are many other provisioners as well,such as, for AWS EBS, Azure File, Azure Disk, CephFS, Portworx, ScaleIO, and so on.
- With each of these provisioners, you can pass in additional parameters, such as the type of disk to provision, the replication type, et cetera. 
- These parameters are very specific to the provisioner that you are using.
- For Google Persistent Disk, you can specify the type, which could be standard, or SSD.
- You can specify the replication mode, which could be none, or regional PD.

![sc4](https://github.com/007chiragshah/Kubernetes/assets/131476637/54d5f7de-86a2-450d-939a-f994c2a2eef9)

- So you see, you can create different storage classes, each using different types of disks.
- For example, a silver storage class with the standard disks, a gold class with SSD drives, and a platinum class with SSD drives and replication.
- And that's why it's called storage class.
- You can create different classes of service.
- Next time you create a PVC, you can simply specify the class of storage you need for your volumes.

***
# Networking
## Basic Linux Networking
![ln-1](https://github.com/007chiragshah/Kubernetes/assets/131476637/ebe058b0-9697-4af8-8615-dc4b03b76a3a)


- So what is a network?
- We have two computers, A and B, laptops, desktops, VMs on the cloud, wherever, how does system A reach B?
- We connect them to a switch and the switch creates a network containing the two systems.
- To connect them to a switch, we need an interface on each host: physical or virtual, depending on the host.
- To see the interfaces for the host, we use the IP link command.
- In this case, we look at the interface named Eth0 that we will be using to connect to the switch.
- Let's assume it's a network with the address 192.168.1.0.
- We then assign the systems with IP addresses on the same network.
- For this, we use the command ip addr.
- Once the links are up and the IP addresses are assigned, the computers can now communicate with each other through the switch.
- The switch can only enable communication within a network, which means it can receive packets from a host on the network and deliver it to other 
  systems within the same network.

### Routing
![ln-2](https://github.com/007chiragshah/Kubernetes/assets/131476637/f19902ad-d022-4810-843d-ee9d9e08f55a)

- Say we have another network containing systems C and D at address 192.168.2.0.
- The systems have IP address 192.168.2.10 and 2.11 respectively.
- How does a system in one network reach a system in the other?
- How does system B with the IP 192.168.1.11 reach system C with the IP 2.10 on the other network? That's where a router comes in.
- A router helps connect two networks together. It is an intelligent device.
- So think of it as another server with many network ports.
- Since it connects to the two separate networks, it gets two IPs assigned, one on each network.
- In the first network, we assign it an IP address 192.168.1.1.
- And in the second, we assign it an IP 2.1.
- Now, we have a router connected to the two networks that can enable communication between them.
- When system B tries to send a packet to system C, how does it know where the router is on the network to send the packet through?
- The router is just another device on the network.
- There could be many other such devices.
- That's where we configure the systems with a gateway or a route.
- If the network was a room, the gateway is a door to the outside world to the other networks or to the internet.

![ln-3](https://github.com/007chiragshah/Kubernetes/assets/131476637/cc5fc9f4-0c52-4bb3-a558-4e48c8e09757)

- The systems need to know where that door is to go through that.
- To see the existing routing configuration on a system, run the route command.
- It displays the kernel's routing table.
- And within that, as you can see, there are no routing configurations as of now. 
- So in this condition, your system B will not be able to reach system C.
- It can only reach other systems within the same network in the range 192.168.1.0.
- To configure a gateway on system B to reach the systems on network 2.0, run the IP route add command and specify that you can reach the 192.168.2.0 
  network through the door or gateway at 192.168.1.1.
- Running the route command again shows that we have a route added to reach the 192.168.2.0 series network through the router.

![ln-4](https://github.com/007chiragshah/Kubernetes/assets/131476637/54041402-5371-44d8-b9de-b19bb74c6f16)

- Now, remember, this has to be configured on all the systems.
- For example, if the system C is to send a packet to system B, then you need to add a route on system C's routing table to access the network at 1.0 
  through the router configured with the IP address 2.1.

### Default Gateway
![ln-5](https://github.com/007chiragshah/Kubernetes/assets/131476637/bab88425-eae8-4672-bebf-096a52fbdaa3)

- Now, suppose these systems need access to the internet.
- Say they need access to Google at 172.217.194.0 network on the internet.
- So you connect the router to the internet, and then add a new route in your routing table to route all traffic to the network 172.217.194 through your 
  router.
- There are so many different sites on different networks on the internet.
- Instead of adding a routing table entry for the same router's IP address for each of those networks, you can simply say for any network that you don't 
  know a route to, use this router as the default gateway.
- This way any request to any network outside of your existing network goes to this particular router.
- So in a simple setup like this, all you need is a single routing table entry with the default gateway set to the router's IP address.
- Remember, instead of the word default, you could also say 0.0.0.0. It means any IP destination.
- Both of these lines mean the same thing.
- A 0.0.0.0 entry in the gateway field indicates that you don't need a gateway.
- For example, in this case, for system C to access any devices in the 192.168.2.0 network, it doesn't need a gateway because it is in its own network.
- But say you have multiple routers in your network.
- One for the internet, another for the internal private network.
- Then you will need to have two separate entries for each network.
- One entry for the internal private network, and another entry with the default gateway for all other networks, including public networks.
- So if you're having issues reaching internet from your systems, this routing table and the default gateway configuration is a good place to start.

![ln-6](https://github.com/007chiragshah/Kubernetes/assets/131476637/ee836a28-435a-44b0-9eea-2ba2e8744ed5)

- Let's start with a simple setup.
- I have three hosts, A, B and C. A and B are connected to a network 192.168.1 and B and C to another on 192.168.2.
- So host B is connected to both the networks using two interfaces, 8.0 and 8.1.
- A has IP 192.168.1.5 C has 192.168.2.5. And B has an IP on both the networks 1.6 and 2.6.
- How do we get A to talk to C? So basically, if I try to ping 2.5 from A, it would say network is unreachable. And by now we know why that is.
- Host A has no idea how to reach a network at 192.168.2.
- We need to tell host A that the door or gateway to network two is through host B. And we do that by adding a routing table entry.
- We add a route to access network 192.168.2 via the gateway 192.168.1.6.
- If the packets were to get through to host C, host C will have to send back responses to host A.
- When host C tries to reach host A at 192.168.1 network, it would face the same issue.
- So we need to let host C know that it can reach host A through host B, which is acting as a router. 
- So we add a similar entry into host C's routing table.
- This time we say to reach network 192.168.1.0, talk to host B at 192.168.2.6.
- When we try to ping now, we no longer get the network unreachable error message.
- That means our routing entries are right.
- But we still don't get any response back.
- By default, in Linux, packets are not forwarded from one interface to the next.
- For example, packets received on Eth0 on host B are not forwarded to elsewhere through Eth1.
- This is this way for security reasons.
- For example, if you had Eth0 connected to your private network, and Eth1 to a public network, we don't want anyone from the public network to easily 
  send messages to the private networ unless you explicitly allow that.

![ln-8](https://github.com/007chiragshah/Kubernetes/assets/131476637/eaca4682-34b6-49cd-8fe5-6c657f4ad791)

- But in this case, since we know that both are private networks and it is safe to enable communication between them, we can allow host B to forward 
  packets from one network to the other.
- Whether a host can forward packets between interfaces is governed by a setting in this system at file proc sys net IPv4 IP_forward.
- By default, the value in this file is set to zero, meaning no forward.
- Set this to one and you should see the pings go through.
- Now, remember, simply setting this value does not persist the changes across reboots.
- For that, you must modify the same value in the etc/sys/control.conf file.

![ln-7](https://github.com/007chiragshah/Kubernetes/assets/131476637/aede038d-9295-4225-974b-9f97bd9cadfd)

- So let's take away some key commands from this lecture.
- This will be handy in the upcoming lectures.
- IP link is to list an modify interfaces on the host.
- IP addr command is to see the IP addresses assigned to those interfaces.
- IP addr add command is used to set IP addresses on the interfaces.
- Now, remember, changes made using these commands are only valid till a restart.
- If you want to persist these changes, you must set them in the etc/network/interfaces file.
- IP route or simply the route command is used to view the routing table.
- And IP route add command is used to add entries into the routing table.
- And finally, remember, the command to check if IP forwarding is enabled on a host, if you're working with a host configured as a router.

***
## DNS
![dns-1](https://github.com/007chiragshah/Kubernetes/assets/131476637/0876999f-bb2d-417e-a420-355e85adfbfc)

- We have two computers, A and B, both part of the same network, and they've been assigned with IP addresses 192.168.1.10, and 1.11.
- You're able to ping one computer from the other using the other computer's IP address. You know that system B has database services on them.
- So instead of having to remember the IP address of system B, you decide to give it a name db.
- Going forward, you would like to ping system B using the name db instead of its IP address.
- If you try to ping db now, you would see that host A is unaware of a host named db.

![dns-2](https://github.com/007chiragshah/Kubernetes/assets/131476637/b144b6c6-54f6-4f03-beaf-4e279eb4532f)

- So how do you fix that?
- Basically, you wanna tell system A that system B at IP address 192.168.1.11 has a name db.
- You wanna tell system A that when I say db, I mean the IP 192.168.1.11.
- You can do that by adding an entry into the /etc/hosts file on system A.
- Mention the IP address and the name you want your host to see system B has.
- We told system A that the IP at 192.168.1.11 is a host named db.
- Pings to db now gets sent to the correct IP and are successful.
- Now there is an important point to note here.
- We told system A that the IP at 192.168.1.11 is a host named db.
- Host A takes that for granted.
- Whatever we put in the /etc/hosts file is the source of truth for host A, but that may not be the truth.
- Host A does not check to make sure if system B's actual name is db.
- For instance, running a host name command on system B reveals that it is named host-2, but host A doesn't care.
- It goes by what's in the host file.

![dns-3](https://github.com/007chiragshah/Kubernetes/assets/131476637/e982725f-be40-4397-9f11-938f7d3d4206)

- You can even fool system A to believing that system B is Google.
- Just add an entry into the host file with an IP mapping to www.google.com.
- Then ping Google and you will get a response from system B.
- So we have two names pointing to the same system, one as db and another as Google And we can use either names to reach system B.

![dns-4](https://github.com/007chiragshah/Kubernetes/assets/131476637/cd192f18-0269-4f1f-a432-1892908245d5)

- You can have as many names as you want for as many servers as you want in the /etc/hosts file.
- Every time we reference another host by its name
- from host A through a ping command or SSH command, or through any of the applications or tools within this system, it looks into its /etc/hosts file to 
  find out the IP address of that host.
- Translating hostname to IP address this way is known as name resolution.

![dns-5](https://github.com/007chiragshah/Kubernetes/assets/131476637/c1733d2c-b8ec-4b9b-9f22-d6e347b0b12c)

- Within a small network of few systems, you can easily get away with the entries in the /etc/hosts file.
- On each system, I specify which are the other systems in the environment, and that's how it was done in the past.

![dns-6](https://github.com/007chiragshah/Kubernetes/assets/131476637/d01d1226-b755-46a3-a878-d05851963ba7)

- Until the environment grew and these files got filled with too many entries, and managing these became too hard.
- If one of the servers IP changed, you would need to modify the entries in all of these hosts, and that's where we decided to move all these entries 
  into a single server who will manage it centrally.

![dns-7](https://github.com/007chiragshah/Kubernetes/assets/131476637/b024e29d-831c-4a9e-b021-52bf681f1a77)

- We call that our DNS server.
- And then we point all hosts to look up that server if they need to resolve a host name to an IP addres instead of its own /etc/hosts files.
- So how do we do that? How do we point our host to a DNS server?
- Our DNS server has the IP 192.168.1.100.
- Every host has a DNS resolution configuration file at /etc/resolv.conf.
- You add an entry into it specifying the address of the DNS server.
- We say nameserver and point it to 192.168.1.100, and that should be it.
- Once this is configured on all of your hosts, every time a host comes up across a host name that it does not know about, it looks it up from the DNS 
  server.

![dns-8](https://github.com/007chiragshah/Kubernetes/assets/131476637/9d2afdfb-0386-4242-b8c2-8f359b36296c)

- If the IP of any of the host was to change, simply update the DNS server and all hosts should resolve the new IP address going forward.
- You no longer need any entries in the /etc/hosts file in any of the hosts, but that does not mean you can't have entries in host file.
- You still can, for example, say you were to provision a test server for your own needs.
- You don't think others would need to resolve the server by its name, so it may not be added to the DNS server.
- In that case, you can add an entry into your host /etc/hosts file to resolve this server.
- You can now resolve the server.
- However, no other system will be able to do that.
- So a system is able to use host name to IP mapping from the /etc/hosts file locally as well as from a remote DNS server.

![dns-9](https://github.com/007chiragshah/Kubernetes/assets/131476637/ab51883e-fe7d-423f-93b9-da64bacd27c4)

- What if you have an entry in both places, one in your /etc/hosts file and another in DNS?
- I have an entry in my local file set to 192.168.1.115, and someone added an entry for the same host to 192.168.1.116 on the server.
- In that case, the host first looks in the local /etc/hosts file and then looks at the name server.
- So if it finds the entry in the local /etc/hosts file, it uses that.
- If not, it looks for that host in the DNS server.
- But that order can be changed.
- The order is defined by an entry in the file /etc/nsswitch.conf.
- The line with the hosts entry, as you can see, the order is first files, and then followed by dns.
- Files refers to /etc/hosts file and dns refers to the DNS server.
- So for every host name, the host first looks into the /etc/hosts file, and if it cannot find it there, it then looks at the DNS server.
- This order can be modified by editing this entry in the file.
- As per this order, our host would resolve the test server to 192.168.1.115.

![dns-10](https://github.com/007chiragshah/Kubernetes/assets/131476637/cf67333e-c41b-4d72-be5a-c877da0e25f9)

- What if you try to ping a server that is not in either list?
- For example, I try and ping www.facebook.com.
- I don't have facebook.com in my etc host file and I don't have it in my DNS server, either.
- So in that case, it will fail.
- You can add another entry into your (indistinct) resolv.conf file to point to a name server that knows Facebook.
- For example, 8.8.8.8 is a common well-known public name server available on the internet hosted by Google that knows about all websites on the 
  internet.
- You can have multiple name servers like this configured on your host, but then you'll have to configure that on all your hosts in the network.
- You already have a name server within your network configured on all the hosts.
- So in that case, you can configure the DNS server itself to forward any unknown host names to the public name server on the internet.
- You should not be able to ping external sites such as facebook.com.
- Until now, we have been just trying to read systems with their names like web, db, nfs, et cetera.
- But we just tried to ping Facebook at www.facebook.com.

### Domain Names
![dns-11](https://github.com/007chiragshah/Kubernetes/assets/131476637/27784bfd-2b95-407f-8dfd-66a7d27e446e)

- What is this name? With a www and .com at the end, it's called a domain name.
- And it is how IPs translate to names that we can remember on the public internet,
- just like how we did for our hosts.
- Now, the reason they're in this format separated by dots is to group like things together.
- The last portion of the domain name, the .coms, the .nets, .edu, .org, et cetera, are the top level domains.
- They represent the intent of the website, .com for commercial or general purpose, .net for network, .edu for educational organizations, and .org for 
  non-profit organizations.

![dns-12](https://github.com/007chiragshah/Kubernetes/assets/131476637/81aedf2a-928f-4390-919b-20f87896917f)

- Let's look at one in particular.
- In Google's case, the . is the root. That's where everything starts. .com is a top level domain.
- google is the domain name assigned to Google, and www is a subdomain.
- The subdomains help in further grouping things together under Google.
- For example, Google's map service is available at maps.google.com.
- So maps is a subdomain.
- Google's storage service is available at drive.google.com.
- Mobile apps are available at apps.google.com.
- Google's email service are available at mail.google.com.
- You can further divide each of these into as many subdomains based on your needs.
- So you begin to see a tree structure forming.

![dns-13](https://github.com/007chiragshah/Kubernetes/assets/131476637/6e7b8f4a-b068-4373-ad67-26be4df47d67)

- When you try to reach any of these domain names, say apps.google.com, from within your organization, your request first hits your organization's 
  internal DNS server.
- It doesn't know who apps or google is, so it forwards your request to the internet.
- On the internet, the IP address of the server serving apps.google.com may be resolved with the help of multiple DNS servers.
- A root DNS server looks at your request and points you to a DNS server serving .coms.
- A .com DNS server looks at your request and forwards you to Google.
- And Google's DNS server provides you the IP of the server serving the apps applications.
- In order to speed up all future results, your organization's DNS server may choose to cache this IP for a period of time, typically few seconds up to 
  few minutes.
- That way, it doesn't have to go through the whole process again each time.
- So that was out in the public.

![dns-14](https://github.com/007chiragshah/Kubernetes/assets/131476637/c335a181-a34a-49a3-9be3-8485f5398851)

- What about your organization? Your organization can have a similar structure, too.
- For example, your organization could be called as mycompany.com and have multiple subdomains for each purpose.
- The www for external facing website, mail.mycompany.com for accessing your organization's mail, drive for accessing storage, pay.company.com for 
  accessing the payroll application, hr for accessing HR application, et cetera.
- All of these are configured in your organization's internal DNS server.

### Search Domains
![dns-15](https://github.com/007chiragshah/Kubernetes/assets/131476637/9ead5f10-5fd4-47c1-a4f4-a569176ea601)

- The reason we discussed all of this is to understand another entry in the /etc/resolv.conf file.
- Remember, this is the file where we configure the DNS server to be used for our host. 
- With that, we were able to resolve servers in your organization with just their names like web.
- We have now introduced more standard domain names like web.mycompany.com, or db.mycompany.com, et cetera.
- Now, when you ping web, you can no longer get a response.
- Of course, this is because we are trying to ping web, but there is no record by the name web on my DNS server.
- Instead, it is web.mycompany.com.
- So you have to use web.mycompany.com.
- Now I can understand if someone outside our company wants to access our web server, he would have to use web.mycompany.com, but within our company, 
  your own company,
- you want to simply address the web server by its first name web, just like how you address other members in your family
- simply by their first names, which is not the case when someone outside your family addresses them using their full names.
- So what do you do to configure web to resolve my web.mycompany.com?
- You want to say, when I say web, I mean web.mycompany.com.
- For that, you make an entry into your host's /etc/resolv.conf file called search and specify the domain name you want to append.
- Next time you try to ping web, you will see it actually tries web.mycompany.com.
- Now, your host is intelligent enough to exclude the search domain if you specified a domain in your query like this.
- You may also provide additional search domains like this.
- So it would mean when I say web,I mean web.mycompany.com, or web.prod.mycompany.com.
- So your host will try searching all of these domain name when you look for a host name.

![dns-16](https://github.com/007chiragshah/Kubernetes/assets/131476637/e158e125-e0f3-4420-9469-dff5ce1a6888)

- Finally, a word about record types.
- So how are the records stored in the DNS server?
- We know that it stores IP to host names.
- That's known as A records. Storing IPv6 to host names is known as AAAA records.
- Mapping one name to another name is called CNAME records.
- For example, you may have multiple aliases for the same application, like a food delivery service may also be reached at eat or hungry.
- That's where a CNAME record is used. Name to name mapping.
- There are many more, but that's all we're going to look at for now.
- Now, ping may not always be the right tool to test DNS resolution.
- There are a few other tools as well, such as nslookup.
- You can use nslookup to query a host name from a DNS server.
- But remember, nslookup does not consider the entries in the local etc host file.
- So if you add an entry into the local etc host file for your web application, and if you try to do an nslookup for that web application, it is not 
  going to find it.
- The entry for your web application has to be present in your DNS server. nslookup only queries the DNS server.
- The same goes with dig., dig is another useful tool to test DNS name resolution.
- It returns more details in a similar form as is stored on the server.
- In the upcoming practice exercises section, you will practice viewing, configuring, and troubleshooting DNS in a lab environment on actual systems 
  through some fun and challenging exercises.

***
## Network NameSpaces
![np1](https://github.com/007chiragshah/Kubernetes/assets/131476637/f2669d5b-195a-403f-b4f0-e7eb324c0aac)

- In this video, we get introduced to network namespaces in Linux.
- Network namespaces are used by containers like Docker to implement network isolation.
- We'll start with a simple host.
- As we know already, containers are separated from the underlying host using namespaces.
- So what are namespaces?
- If your host was your house, then namespaces are the rooms within the house that you assign to each of your children.
- The room helps in providing privacy to each child.
- Each child can only see what's within his or her room, they cannot see what happens outside their room.
- As far as they're concerned, they're the only person living in the house.
- However, as a parent, you have visibility into all the rooms in the house, as well as other areas of the house.
- If you wish, you can establish connectivity between two rooms in the house.


![np2](https://github.com/007chiragshah/Kubernetes/assets/131476637/97c670ea-33cf-4d10-82a3-8ab11a9b4d83)

- When you create a container, you wanna make sure that it is isolated, that it does not see any other processes on the host, or any other containers.
- So we create a special room for it on our host using a namespace.
- As far as the container is concerned, it only sees the processes run by it, and thinks that it is on its own host.
- The underlying host, however, has visibility into all of the processes, including those running inside the containers. 
- This can be seen when you list the processes from within the container.
- You see a single process with a process ID of 1.
- When you list the same processes as a root user from the underlying host, you see all the other processes, along with the process running inside the 
  container, this time with a different process ID.
- It's the same process running with different process IDs inside and outside the container.
- That's how namespaces work.

### Network Namespace
![np3](https://github.com/007chiragshah/Kubernetes/assets/131476637/89f8b1ec-657a-47d1-9eba-5e6916322f72)

- When it comes to networking, our host has its own interfaces that connect to the local area network.
- Our host has its own routing and ARP tables with information about rest of the network.
- We want to seal all of those details from the container.
- When the container is created, we create a network namespace for it, that way it has no visibility to any network-related information on the host. 
  Within its namespace, the container can have its own virtual interfaces, routing, and ARP tables.
- The container has its own interface.

### Create Network Namespace
![np4](https://github.com/007chiragshah/Kubernetes/assets/131476637/24d34ecb-fb97-4b70-8696-17811ab17193)

- To create a new network namespace on a Linux host run the 'ip netns add' command.
- In this case, we create two network namespaces.
- To list the network namespaces, run the ip netns command.
- To list the interfaces on my host, I run the ip link command.
- I see that my host has the loopback interface and the 80 interface.

![np5](https://github.com/007chiragshah/Kubernetes/assets/131476637/b8be4400-615c-4d03-8abb-7721c89f45ef)

- Now, how do we view the same within the network namespace that we created?
- How do we run the same command within the red or blue namespace? Prefix the command with the command ip netns exec, followed by the namespace name, 
  which is red.
- Now, the ip link command will be executed inside the red namespace.
- Another way to do it is to add the -n option to the original ip link command.
- Both of these are the same.
- The second one is simpler, but remember this only works if you intend to run the ip command inside the namespace.
- As you can see, it only lists the loopback interface, you cannot see the eth0 interface on the host.
- So with namespaces, we have successfully prevented the container from seeing the host interface.
- The same is true with the ARP table.
- If you run the ARP command on the host, you see a list of entries, but if you run it inside the container 'ip netns exec red arp', you see no entries.
- And the same for routing table 'ip netns exec red route'.

### Establish Connectivity
![np6](https://github.com/007chiragshah/Kubernetes/assets/131476637/14154c04-3642-4e66-8f3e-ec556e24d9c0)

- Let's first look at establishing connectivity between the namespaces themselves.
- Just like how we would connecttwo physical machines together using a cable to an internet interface on each machine, you can connect two namespaces 
  together using a virtual ethernet pair, or a virtual cable.
- It's often referred to as a pipe, but I like to call it a virtual cable with two interfaces on either ends.
- To create the cable, run the ip link at command with a type set to v8  and specify the two ends v8 red and v8 blue.
- The next step is to attach each interface to the appropriate namespace.
- Use the command ip link set v8 red netns red to do that.
- Similarly, attach the blue interface to the blue namespace.
- We can then assign ip addresses to each of these namespaces.
- We will use the usual ip addr command to assign the ip address, but within each namespace.
- We will assign the red namespace an ip , 192.168.15.1.
- We then assigned the blue namespace an ip , 192.168.15.2.
- We then bring up the interface using the ip link setup command for each device within the respective namespaces.
- The links are up and the namespaces can now reach each other.
- Try a ping from the red namespace to reach the IP of the blue.

![np7](https://github.com/007chiragshah/Kubernetes/assets/131476637/d1471fc6-8fc7-48a0-80b6-421568ae97d9)

- If you look at the ARP table on the red namespace,
- you see it's identified its blue neighbor at 192.168.15.2 with a mac address.
- Similarly, if you list the ARP table on the blue namespace, you see it's identified its red neighbor.
- If you compare this with the ARP table of the host, you see that the host ARP table has no idea about these new namespaces we have created, and no idea 
  about the interfaces we created in them.

### Linux Bridge
![np8](https://github.com/007chiragshah/Kubernetes/assets/131476637/33ef6fbf-9f3b-4554-a87d-6c7d1a942ac8)

- But how do you create a virtual switch within a host?
- There are multiple solutions available, such as the native solution, called as Linux bridge, and the open V switch, etc.
- In this example, we will use the Linux bridge option.
- To create an internal bridge network, we add a new interface to the host using the ip link add command with the type set to bridge. We will name is 
  Vnet0.
- As far as our host is concerned, it is just another interface, just like the 80 interface.
- It appears in the output of the ip link command along with the other interfaces.
- It's currently down, so you need to turn it up.
- Use ip link setup command to bring it up.
- Now, for the namespaces, this interface is like a switch that it can connect to.
- So think of it as an interface for the host and a switch for the namespaces.
- So the next step is to connect the namespaces to this new virtual network switch.

![np9](https://github.com/007chiragshah/Kubernetes/assets/131476637/ae01b664-04b7-4805-b351-5ccdca6ae1c7)

- Now, we will be connecting all namespaces to the bridge network.
- So we need new cables for that purpose.
- This cable doesn't make sense anymore so we will get rid of it.
- Use the ip link delete command to delete the cable.
- When you delete the link with one end the other end gets deleted automatically since they are a pair.
- Let us now create new cables to connect the namespaces to the bridge.
- Run the ip link add command and create a pair with v8 red on one end, like before, but this time the other end will be named.
- Vth red VR as it connects to the bridge network.
- This naming convention will help us easily identify the interfaces that associate to the red namespace.
- Similarly, create a cable to connect the blue namespace to the bridge network.
- Now that we have the cables ready, it's time to get them connected to the namespaces.

![np10](https://github.com/007chiragshah/Kubernetes/assets/131476637/e019c40e-c398-43b1-99c8-b1470557fac9)

- To attach one end of this, of the interface, to the red namespace, run the ip link set v8 red netns red command.
- To attach the other end to the bridge network, run the ip link set command on the v8 red VR end and specify the master for it. As the VNET zero 
  network.
- Follow the same procedure to attach the blue cable to the blue namespace and the bridge network.
- Let us now set ip addresses for these links and turn them up.
- We will use the same ip addresses that we used before 192.168.15.1, and 192.168.15.2. And finally turn the devices up.
- The containers can now reach each other over the network.
- So we follow the same procedure to connect the remaining two namespaces to the same network.

![np11](https://github.com/007chiragshah/Kubernetes/assets/131476637/81e3fee1-0d1e-4ccb-8339-986f094daec5)

- We now have all four namespaces connected to our internal bridge network and they can all communicate with each other.
- They have all ip addresses. 192.168.15.1, 2, 3, and 4.
- And remember, we assigned our host the IP 192.168.1.2 from my host.
- What if I tried to reach one of these interfaces in these namespaces? Will it work? No.
- My host is on one network and the namespaces are on another.
- But what if I really want to establish connectivity between my host and these namespaces?
- Remember we said that the virt switch is actually a network interface for the host.
- So we do have an interface on the 192.168.15 network on our host.
- Since this just another interface all we need to do is assign an ip address to it so we can reach the namespaces through it.
- Run the ip addr command to set the IP 192.168.15.5 to this interface.
- We can now ping the red namespace from our local host.

![np12](https://github.com/007chiragshah/Kubernetes/assets/131476637/635d29b2-bad7-492a-ae0c-1ba694b48c75)

- Now remember, this entire network is still private and restricted within the host.
- From within the namespaces, you can't reach the outside world nor can anyone from the outside world reach the services or applications hosted inside.
- The only door to the outside world is the ethernet port on the host.
- So how do we configure this bridge to reach the line network through the ethernet port?
- Say there is another host attached to our line network with the address 192.168.1.3.
- How can I reach this host from within my namespaces? What happens if I try to ping this host from my namespace?
- The blue namespace sees that I'm trying to reach a network at 192.168.1, which is different from my current network of 192.168.15.
- So it looks at its routing table to see how to find that network.
- The routing table has no information about other network.
- So it comes back saying that the network is unreachable.
- So we need to add an entry into the routing table to provide a gateway or door to the outside world.
- So how do we find that gateway?
- A door or a gateway, as we discussed before, is a system on the local network that connects to the other network.
- So what is a system that has one interface on the network local to the blue namespace which is the 192.168.15 network and is also connected to the 
  outside LAN network?

![np13](https://github.com/007chiragshah/Kubernetes/assets/131476637/5e59817d-e297-4741-8007-91a921d57048)

- Here's a logical view.
- It's the local host that have all these namespaces on so you can ping the namespaces.
- Remember, our local host has an interface to attach the private network so you can ping the namespaces.
- So our local host is the gateway that connects the two networks together.
- We can now add a row entry in the blue namespace to say route all traffic to the 192.168.1 network through the gateway at 192.168.15.5.
- Now remember, our host has two ip addresses; one on the bridge network at 1925.168.15.5 and another on the external network at 192.168.1.2.
- Can you use any in the route?
- No, because the blue namespace can only reach the gateway in its local network at 192.168.15.5.
- The default gateway should be reachable from your namespace when you add it to your route.
- When you try to ping now, you no longer get the network unreachable message, but you still don't get any response back from the ping.
- What might be the problem?
- We talked about a similar situation in one of our earlier lectures where, from our home network, we tried to reach the external internet through our 
  router.
- Our home network has our internal private ip addresses that the destination network don't know about so they cannot reach back.

![np15](https://github.com/007chiragshah/Kubernetes/assets/131476637/79a1bfba-811b-4733-a1af-b68b35690a58)

- For this, we need NAT enable on our host acting as a gateway here so that it can send the message to the LAN in its own name with its own address.
- So how do we add NAT functionality to our host?
- You should do that using IP tables.
- Add a new rule in the NAT IP table in the post routing chain to masquerade or replace the from address on all packets coming from the source network. 
  192.168.15.0 with its own ip address.
- That way, anyone receiving these packets outside the network will think that they're coming from the host and not from within the namespaces.
- When we try to ping now, we see that we are able to reach the outside world.
- Finally, say the LAN is connected to the internet.

![np16](https://github.com/007chiragshah/Kubernetes/assets/131476637/be9849af-5d1d-4fae-91bd-42f78e5de771)

- We want the namespaces to reach the internet.
- So we try to ping a server on the internet at 8.8.8.8 from the blue namespace.
- We receive a similar message that the network is unreachable. By now we know why that is.
- We look at the routing table and see that we have routes to the network, 192.168.1, but not to anything else.
- Since these namespaces can reach any network our host can reach, we can simply say that, to reach any external network, talk to our host.
- So we add a default gateway specifying our host.
- We should now be able to reach the outside world from within these namespaces.

![np17](https://github.com/007chiragshah/Kubernetes/assets/131476637/fb49a0af-017f-4cc1-b1b9-7e9c47082589)

- Now, what about connectivity from the outside world to inside the namespaces?
- Say for example, the blue namespace hosts a web application on Port 80.
- As of now, the namespaces are on an internal private network and no one from the outside world knows about them.
- You can only access these from the host itself.
- If you try to ping the private IP of the namespace from another host on another network, you will see that it's not reachable, obviously, because that 
  host doesn't know about this private network.
- In order to make that communication possible you have two options.
- The two options that we saw in the previous lecture on that.
- The first is to give away the identity of the private network to the second host.
- So we basically add an IP route entry to the second host telling the host that the network 192.168.15 can be reached through the host at 192.168.1.2.
- But we don't want to do that.
- The other option is to add a port forwarding role using IP tables to say any traffic coming to Port 80 on the local host is to be forwarded to port 80 
  on the IP assigned to the blue namespace.

***
## CNI - Container Network Interface
![cni2](https://github.com/007chiragshah/Kubernetes/assets/131476637/a3edddc7-d929-4c3e-b9be-f45f76514d67)

- So far, we saw how network name spaces work, as in, how to create an isolated network namespace environment within our system, we saw how to 
  connect multiple such name spaces through a bridge network, how to create virtual cables or pipes with virtual interfaces on either end, and
  then how to attach each end to end name space and the bridge with also how to assign IP and bring them up and finally, enable NAT or IP 
  masquerade for external communication, et cetera.
- We then saw how Docker did it
- for its bridge networking option.
- It was pretty much the same way except that it uses different naming patterns.
- Well, other container solutions solve their networking challenges in kind of the same way, like Rocket or Mesos Containerizer or any other 
  solutions that work with containers and requires to configure networking between them like Kubernetes.
- If we are all trying to solve the same networking challenges by researching and finally identifying a similar approach with our own little 
  minor differences, why code and develop the same solution multiple times? Why not just create a single standard approach that everyone can 
  follow?

![cni1](https://github.com/007chiragshah/Kubernetes/assets/131476637/e56256e4-54d5-42e2-8a64-769ff894ce2c)

- So we take all of these ideas from the different solutions and move all the networking portions of it into a single program or code.
- And since this is for the bridge network, we call it Bridge.
- So we created a program or script that performs all the required tasks to get the container attached to a bridge network.
- For example, you could run this program using its name, Bridge and specify that you want to add this container to a particular network name  
  space.
- The Bridge program takes care of the rest so that the container runtime environments are relieved of those tasks.
- For example, when Rocket or Kubernetes creates a new container, they call the Bridge Program and pass the container ID and namespace to get   
  networking configured for that container.
- So what if you wanted to create such a program for yourself, maybe for a new networking type?
- If you were doing so, what arguments and commands should it support?
- How do you make sure the program you create will work currently with these run times?
- How do you know that container run times like Kubernetes or Rocket will invoke your program correctly?
- That's where we need some standards defined.
- A standard that defines how a program should look, how container run times will invoke them so that everyone can adhere to a single set of  
  standards and develop solutions that work across run times.
 
![cni3](https://github.com/007chiragshah/Kubernetes/assets/131476637/5c767553-e852-44a4-934f-5d7aec3e6b26)

- That's where container network interface comes in.
- The CNI is a set of standards that define how programs should be developed to solve networking challenges in a container runtime 
  environments.
- The programs are referred to as plugins.
- In this case, Bridge program that we have been referring to is a plugin for CNI.
- CNI defines how the plugin should be developed and how container run times should invoke them. 
- CNI defines a set of responsibilities for container run times and plugins.
- For container run times, CNI specifies that it is responsible for creating a network name space for each container.
- It should then identify the networks the container must attach to, container run time must then invoke the plugin when a container is 
  created using the add command and also invoke the plugin when the container is deleted using the del command.
- It also specifies how to configure a network plugin on the container runtime environment using a JSON file.
- On the plugin side, it defines that the plugin should support add, del and check command line arguments and that these should accept  
  parameters like container and network namespace.
- The plug-in should take care of assigning IP addresses to the pods and any associated routes required for the containers to reach other 
  containers in the network.
- At the end, the results should be specified in a particular format.
- As long as the container run times and plugins adhere to these standards, they can all live together in harmony.
- Any run time should be able to work with any plugin.

![cni4](https://github.com/007chiragshah/Kubernetes/assets/131476637/40fec730-df34-41e1-b232-f626e1ae7b41)

- CNI comes with a set of supported plugins already
- such as Bridge, VLAN, IP VLAN, MAC VLAN, one for Windows as well as IPAM plugins like Host Local and DHCP.
- There are other plugins available from third party organizations as well.
- Some examples are Weave, Flannel, Cilium, VMware NSX, Calico, Infoblox, et cetera.
- All of these container run times implement CNI standards
- so any of them can work with any of these plugins.
- But there is one that is not in this list. Docker.
- Docker does not implement CNI.
- Docker has its own set of standards known as CNM which stands for container network model which is another standard that aims at solving 
  container networking challenges similar to CNI but with some differences.
- Due to the differences, these plugins don't natively integrate with Docker, meaning you can't run a Docker container and specify the network  
  plugin to use a CNI and specify one of these plugins.
- But that doesn't mean you can't use Docker with CNI at all.
- You just have to work around it yourself.
- For example, create a Docker container without any network configuration and then manually invoke the bridge plugin yourself.
- That is pretty much how Kubernetes does it.
- When Kubernetes creates Docker containers, it creates them on the non-network. 
- It then invokes the configured CNI plugins who take care of the rest of the configuration.

***
## Cluster Networking
![cn1](https://github.com/007chiragshah/Kubernetes/assets/131476637/e4f3fe5a-f338-4516-80d7-d5514746cd8f)

- In this lecture, we look at the networking configurations required on the master and worker nodes in a Kubernetes cluster.
- The Kubernetes cluster consists of master and worker nodes.
- Each node must have at least one interface connected to a network.
- Each interface must have an address configured.
- The hosts must have a unique host name set, as well as a unique MAC address.
- You should notice, especially if you created the VMs by cloning from existing ones.

![cn2](https://github.com/007chiragshah/Kubernetes/assets/131476637/18cb3816-ec0a-4986-bd34-1f9afb414542)

- There are some ports that needs to be opened as well.
- These are used by the various components in the control plane.
- The master should accept connections on 6443 for the API server.
- The worker nodes, kubectl tool, external users, and all other control plane components access the Kube API server via this port.
- The Kubelets on the master and worker nodes listen on port 10250.
- Yes, in case we didn't discuss this, the kubelets can be present on the master node as well.
- The kube-scheduler requires port 10251 to be open. 
- The kube-controller-manager requires port 10252 to be open.
- The worker nodes expose services for external access on ports 30000 to 32767, so these should be open as well.
- Finally, the etcd server listens on port 2379.
- These are used by the various components in the control plane.
- The master should accept connections on 6443 for the API server.

![cn3](https://github.com/007chiragshah/Kubernetes/assets/131476637/21740dc3-0471-4113-b5c0-230c84efa7d8)

- If you have multiple master nodes, all of these ports need to be open on those as well.
- And you also need an additional port 2380 open so the etcd clients can communicate with each other.

![cn4](https://github.com/007chiragshah/Kubernetes/assets/131476637/5fc7c2ae-8d4c-458f-bae3-858589420bc6)

- The list of ports to be opened are also available in the Kubernetes documentation page.
- So consider these when you set up networking for your nodes in your firewalls or IP table rules or network security group in a cloud environment, such 
  as GCP or Azure or AWS.
- And if things are not working, this is one place to look for while you're investigating.

***
## Pod Networking
![pn1](https://github.com/007chiragshah/Kubernetes/assets/131476637/51f38973-7861-4762-a72c-9e065208bc31)

- In this lecture we discuss about Pod networking in Kubernetes.
- So far, we have set up several Kubernetes master and worker nodes, and configured networking between them
- so they're all on a network that can reach each other.
- We also made sure the firewall and network security groups are configured correctly, to allow for the Kubernetes control plane components to reach each 
  other.
- Assume that we have also set up all the Kubernetes control plane components,
- such as the kube-apiserver, the etcd servers, kubelets, et cetera, and we are finally ready to deploy our applications.
- But before we can do that, there's something that we must address.
- We talked about the network that connects the nodes together, but there's also another layer of networking that is crucial to the clusters functioning, 
  and that is the networking at the Pod layer.
- Our Kubernetes cluster is soon going to have a large number of Pods and services running on it.
- How are the Pods addressed? How do they communicate with each other?
- How do you access the services running on these Pods internally from within the cluster, as well as externally from outside the cluster?
- These are challenges that Kubernetes expects you to solve.
- As of today, Kubernetes does not come with a built-in solution for this.
- It expects you to implement a networking solution that solves these challenges.
- However, Kubernetes have laid out clearly the requirements for Pod networking.

### Networking Model
![pn2](https://github.com/007chiragshah/Kubernetes/assets/131476637/8c08de5d-8f83-418d-9b8e-a26c559217e2)

- Let's take a look at what they are.
- Kubernetes expects every Pod to get its own unique IP address, and that every Pod should be able to reach every other Pod within the same node using 
  that IP address.
- And every Pod should be able to reach every other Pod on other nodes as well, using the same IP address.
- It doesn't care what IP address that is and what range or subnet it belongs to.
- As long as you can implement a solution that takes care of automatically assigning IP addresses and establish connectivity between the Pods in a node 
  as well as parts on different nodes, you're good, without having to configure any net rules.
- So how do you implement a model that solves these requirements?
- Now, there are many networking solutions available out there that does these, but we've already learned about networking concepts, routing, IP address 
  management, namespaces, and CNI.

![pn3](https://github.com/007chiragshah/Kubernetes/assets/131476637/fff8e502-e34e-4699-9ad5-0fa8b77b9f5c)

- So let's try to use that knowledge to solve this problem by ourselves first.
- This will help in understanding how other solutions work.
- I know there is a bit of repetition, but I'm trying to relate the same concept and approach all the way from plain network namespaces on Linux, all the 
  way to Kubernetes.

### Network Creations
![pn4](https://github.com/007chiragshah/Kubernetes/assets/131476637/cb2e2841-0db1-40d5-985a-9530c1530040)

- So we have a three node cluster.
- It doesn't matter which one is master or worker.
- They all run Pods, either for management or workload purposes.
- As far as networking is concerned, we're going to consider all of them as the same.
- So first, let's plan what we are going to do.
- The nodes are part of an external network, and has IP addresses in the 192.168.1. series.
- Node one is assigned 11, node two is 12, and node three is 13.
- Next step, when containers are created,
- Kubernetes creates network namespaces for them.
- To enable communication between them, we attach these namespaces to a network. But what network?
- We've learned about bridge networks that can be created within nodes to attach namespaces.
- So we create a bridge network on each node and bring them up with command 'ip link set dev v-net- up'.

![pn5](https://github.com/007chiragshah/Kubernetes/assets/131476637/b69962c8-61de-4c83-aa7c-6fc791d81f42)

- It's time to assign an IP address to the bridge interfaces, or networks.
- But what IP address? We decide that each bridge network will be on its own subnet.
- Choose any private address range, say, 10.244.1, 10.244.1, and 10.244.3.
- Next, we set the IP address for the bridge interface.
- So we have built our base.
- The remaining steps are to be performed for each container, and every time a new container is created.

![pn6](https://github.com/007chiragshah/Kubernetes/assets/131476637/ec40c4f7-db2d-4ac7-a4b9-5efc7c983bcc)

- So we write a script for it.
- Now, you don't have to know any kind of complicated scripting.
- It's just a file that has all commands we will be using, and we can run this multiple times for each container going forward.
- To attach a container to the network we need a pipe, or virtual network cable.
- We create that using the ip link add command.
- Don't focus on the options, as they are similar to what we saw in our previous lectures.
- Assume that they vary depending on the inputs.
- We then attach one end to the container, and another end to the bridge using the ip link set command.
- We then assign IP address using the ip addr command and add a route to the default gateway. But what IP do we add?
- We either manage that ourselves or store that information in some kind of database.
- For now, we will assume it is 10.244.1.2, which is a free IP in the subnet.
- We discuss about IP address management in detail in one of the upcoming lectures.
- Finally, we bring up the interface.
- We then run the same script, this time for the second container with its information, and gets the container connected to the network.
- The two containers can now communicate with each other.
- We copy the script to the other nodes and run the script on them to assign IP address and connect those containers to their own internal networks.
- So we have solved the first part of the challenge.
- The Pods all get their own unique IP address, and are able to communicate with each other on their own nodes.

![pn7](https://github.com/007chiragshah/Kubernetes/assets/131476637/523aa2bd-c3d4-4668-a7c3-a561bdbe4ca1)

- The next part is to enable them to reach other Pods on other nodes.
- Say for example, the Pod at 10.244.1.2, or node one, wants to ping Pod 10.244.2.2, or node two.
- As of now, the first has no idea where the address 10.244.2.2 is, because it is on a different network than it's own.
- So it routes to node one's IP, as it is set to be the default gateway.
- Node one doesn't know either, since 10.244.2.2 is a private network on node two.
- Add a route to node one's routing table to route traffic to 10.244.2.2, where the second node's IP at 192.168.1.12.
- Once the route is added, the blue Pod is able to ping across.
- Similarly, we configure route on all hosts to all the other hosts with information regarding the respective networks within them.

![pn8](https://github.com/007chiragshah/Kubernetes/assets/131476637/4b0af3f3-8f3f-4b99-9446-45a9975d7a0f)

- Now, this works fine in this simple setup, but this will require a lot more configuration as and when your underlying network architecture gets 
  complicated.
- Instead of having to configure routes on each server a better solution is to do that on a router, if you have one in your network, and point all hosts 
  to use that as the default gateway.
- if you have one in your network, and point all hosts to use that as the default gateway.
- That way you can easily manage routes to all networks in the routing table on the router.
- With that, the individual virtual networks we created with the address 10.244.1.0/24 on each node now form a single large network with the address 
  10.244.0.0/16.

![pn9](https://github.com/007chiragshah/Kubernetes/assets/131476637/32e88425-e1b7-4b10-8d0c-0dd168d36930)

- It's time to tie everything together.
- We performed a number of manual steps to get the environment ready with the bridge networks and routing tables.
- We then wrote a script that can be run for each container that performs the necessary steps required to connect each container to the network, and we 
  executed the script manually.
- Of course, we don't want to do that, as in large environments where thousands of Pods are created every minute.
- So how do we run the script automatically when a Pod is created on Kubernetes?
- That's where CNI comes in, acting as the middleman.
- CNI tells Kubernetes that this is how you should call a script as soon as you create a container.
- And CNI tells us this is how your script should look like.
- So we need to modify the script a little bit to meet CNI standards.
- It should have an add section that will take care of adding a container to the network, and a delete section that will take care of deleting container 
  interfaces from the network, and freeing the IP address, et cetera.
- So our script is ready.
- The kubelet on each node is responsible for creating containers.

![pn10](https://github.com/007chiragshah/Kubernetes/assets/131476637/4f71f854-3b58-4fd5-9615-52eaa1f278dc)

- Whenever a container is created, the kubelet looks at the CNI configuration, passed as a command line argument when it was run, and identifies our 
  script's name.
- It then looks in the CNI's bin directory to find our script and then executes the script with the add command and the name and namespace ID of the 
  container.
- And then our script takes care of the rest.

***
## CNI in kubernetes
![kcni1](https://github.com/007chiragshah/Kubernetes/assets/131476637/5b6f4477-8626-4a4f-b220-b36d0062a3c4)

- In this lecture we'll discuss about CNI in Kubernetes.
- In the prerequisite lectures, we started all the way from the absolute basics of network name spaces.
- Then we saw how it is done in Docker.
- We then discussed why you need standards for networking containers and how the container network interface came to be.
- And then we saw a list of supported plugins available with CNI.
- In this lecture, we will see how Kubernetes is configured to use these network plugins.
- As we discussed in the prerequisite lecture
- CNI defines the responsibilities of container run time as per CNI container run times.
- In our case, Kubernetes is responsible for creating container network name spaces; identifying and attaching those name spaces to the right network by 
  calling the right network plugin.

### Configuring CNI
![kcni](https://github.com/007chiragshah/Kubernetes/assets/131476637/9be14523-f228-4012-8142-d7cff57afd9b)

- So where do we specify the CNI plugins for Kubernetes to use?
- The CNI plugin must be invoked by the component within Kubernetes that is responsible for creating containers because that component must then invoke 
  the appropriate network plugin after the container is created.
- The CNI plugin is configured in the kublet Service on each node in the cluster.
- If you look at the kublet Service file you will see an option called network plugin set to CNI.

### View Kublet Options
![kcni2](https://github.com/007chiragshah/Kubernetes/assets/131476637/7738dc35-b2b3-4764-98f9-ea2c82dc093b)

- such as the CNI bin directory and the CNI conflict directory.
- The CNI bin directory has all the supported CNA plugins as executables, such as the bridge, dscp, flannel, et cetera.
- The CNI conflict directory has a set of configuration files.
- This is where Cube Lead looks to find out which plugin needs to be used.
- In this case, it finds the bridge configuration file.
- If there are multiple files here it will choose the one in alphabetical order.

![kcni3](https://github.com/007chiragshah/Kubernetes/assets/131476637/58fa2bb3-b1ee-4ea9-bf67-994d6de7ee21)

- If you look at the bridge con file, it looks like this.
- This is a format defined by the CNI standard for a plug-in configuration file.
- It's name is MyNet. Type is bridge.
- It also has a set of other configurations which can be related to the concepts we discussed in the prerequisite lectures on bridging routing, and 
  masquerading.
- In that the IS gateway defines
- whether the bridge network should get an IP address assigned to it so that it can act as a gateway.
- The IP masquerade defines if a NAT rule should be added for IP masquerading.
- The IPAM section defines IPAM configuration.
- This is where you specify the subnet or the range of IP addresses that will be assigned to pods and any necessary roads.
- The type host local indicates that the IP addresses are managed locally on this host unlike DSCP server, maintaining it remotely.
- The type can also be set to DSCP to configure an external DHCP server.

***
### Weave CNI
- In this lecture we will discuss about one solution based on CNI, in particular Weaveworks.
- The Weaveworks with CNI plugin.
- In the previous practice test, we saw how it is configured.
- Now, we will see more details about how it works.
- We will start where we left off in the pod networking concept section.
- We had our own custom CNI script that we've build and integrated into kubelet through CNI.
- In the previous lecture, we saw how instead of our own custom script, we integrated the Weave plugin.
- Let us now see how the Weave solution works as it is important to understand at least one solution well.
- You should then be able to relate this to other solutions as well.
- So the networking solution we set up manually had a routing table which mapped what networks are on what hosts.
- So when a packet is sent from one pod to the other, it goes out to the network, to the router and finds it's way to the node that hosts that pod.
- Now that works for a small environment and in a simple network, but in larger environments with hundreds of nodes in a cluster and hundreds of pods on 
  each node, this is not practical.
- The routing table may not support so many entries and that is where you need to get creative and look for other solutions.
- Think of the Kubernetes cluster as our company and the nodes as different office sites.
- With each site, we have different departments and within each department we have different offices.
- Someone in office one, wants to send a packet to office three and hands it over to the office boy.
- All he knows is it needs to go to office three and he doesn't care who or how it is transported.
- The office boy takes the package, gets in his car, looks at the address for the target office in GPS, uses directions on the streets and finds his way 
  to the destination site, delivers the package to the payroll department who in turn forwards the package to office three, this works just fine for now.
- We soon expand to different regions and countries and this process no longer works.
- It's hard for the office boy to keep track of so many routes to these large number of offices across different countries and of course, he can't drive 
  to these offices by himself.
- That's where we decide to outsource all mailing and shipping activities to a company who does it best.
- Once the shipping company is engaged, the first thing that they do is place their agents in each of our company's sites.
- These agents are responsible for managing all shipping activities between sites.
- They also keep talking to each other and are well connected.
- So they all know about each other's sites, the departments in them and the offices in them.
- And so when a package is sent from, say, office 10 to office three, the shipping agent in that site intercepts the package and looks at the target 
  office name.
- He knows exactly in which site and department that office is in, through his little internal network with his peers on the other sites, he then places 
  this package into his own new package with the destination address set to the target sites' location and then sends the package through.
- Once the package arrives at the destination it is again intercepted by the agent on that site, he opens the packet, retrieves the original packet and d 
  delivers it to the right department.

![kcni5](https://github.com/007chiragshah/Kubernetes/assets/131476637/687322ed-94ff-4860-a564-c274c50f20f0)

- back to our world where the Weave CNI plugin is deployed on a cluster, it deploys an agent or service on each node.
- They communicate with each other to exchange information regarding the nodes and networks and pods within them.
- Each agent or peer stores (indistinct) of the entire setup that way they know the pods and their IPs on the other nodes.
- Weave creates its own bridge on the nodes and names.
- It, Weave then assigns IP address to each network.
- The IPs shown here are just examples.
- In the upcoming practice desk, you will figure out the exact range of IP addresses, Weave assigns on each node.
- We will talk about IP address management and how IP addresses are handed out to pods and containers in the next lecture.
- Remember that a single pod may be attached to multiple bridge networks.
- For example, you could have a pod attached to the Weave Bridge as well as the Docker bridge created by Docker.
- What path a packet takes to reach destination depends on the route configured on the container.
- We've made sure that pods gets the correct route configured to reach the agent and the agent then takes care of other pods.
- Now, when a packet is sent from one pod to another on another node, Weave intercepts the packet and identifies that it's on a separate network.
- It then encapsulates this packet into a new one with new source and destination and sends it across the network.
- Once on the other side the other Weave agent retrieves the packet, decapsulates it and routes the packet to the right pod.

### How to deploy Weave agent
![kcni6](https://github.com/007chiragshah/Kubernetes/assets/131476637/864033db-9e0c-4273-91b5-daa1f3f85788)

- So how do we deploy Weave on a Kubernetes cluster?
- Weave and weave peers can be deployed as services or Daemons on each node in the cluster manually or if Kubernetes is set up already then an easier way 
  to do that is to deploy it as pods in the cluster.
- Once the base Kubernetes system is ready with nodes and networking configured correctly between the node and the basic control plane components are 
  deployed, Weave can be deployed in the cluster with a single kube control apply command.
- This deploys all the necessary components required for Weave in the cluster.
- Most importantly, the Weave peers are deployed as a DaemonSet.
- A DaemonSet ensures that one part of the given kind is deployed on all nodes in the cluster.
- This works perfectly for the Weave peers.

![kcni7](https://github.com/007chiragshah/Kubernetes/assets/131476637/97d2e12b-9bdf-4904-85c2-fd01f3c6d140)

- If you deployed your cluster with a Cube ADM tool and Weave plugin, you can see the Weave peers as parts deployed on each node.
- For troubleshooting purpose, view the logs using the kube control logs command.

***
## IP Address Management Weave - IPAM
- In this lecture we discuss about IP address management.
- So how does IP address management work and Kubernetes?
- This section does not concern the IP address assigned to the nodes in the network.
- You can manage that on your own or with your own external IPAM solutions.
- What this section covers is how are the virtual bridge networks in the nodes assigned an IP subnet and how are the pods assigned an IP? 
  Where is this information stored? And who is responsible for ensuring there are no duplicate IP's assigned?
- Let's start with the who.

![ipam1](https://github.com/007chiragshah/Kubernetes/assets/131476637/ac3cb751-aced-4005-bc92-ada54bb7fbfc)

-  Let's ask CNI as they're the ones who define the standards.
- CNI says, it is the responsibility of the CNI plugin the network solution provider to take care of assigning IP's to the containers.
- Remember the basic plugin we built earlier?
- We actually took care of assigning IP addresses within this plugin.
- There was a section for assigning IP to the container network namespace. 
- But how do we manage these IP's?
- Now, Kubernetes doesn't care how we do it.
- We just need to do it by making sure we don't assign any duplicate IP's and manage it properly.
- And easy way to do it is to store the list of IP's in a file and make sure we have necessary code in our script to manage this file properly.
- This file will be placed on each host and manages the IP's of parts on those nodes.

![ipam2](https://github.com/007chiragshah/Kubernetes/assets/131476637/e43d3e11-8ae9-4ea9-b86b-cc7b1b6b69a7)

- Instead of coding that ourselves in our script,
- CNI comes with two built-in plug-ins to which you can outsource this task too.
- In this case, the plug-in that implements the approach that we followed for managing the IP addresses locally on each host is the host local plugin.
- But it is still our responsibility to invoke that plugin in our script, or we can make our script dynamic to support different kinds of plugins.

![ipam3](https://github.com/007chiragshah/Kubernetes/assets/131476637/5d6dcf05-f8a1-4c3a-9cc7-a51030642052)

- The CNI configuration file has a section called IPAM in which we can specify the type of plugin to be used, the subnet and route to be used.
- These details can be read from our script to invoke the appropriate plugin instead of hard coding it to use host local every time.

![ipam4](https://github.com/007chiragshah/Kubernetes/assets/131476637/6d19683e-633e-4112-8b6a-6cd69c09b3d1)

- Different network solution providers does it differently.
- Let's see how Weaveworks manages IP addresses.
- In fact, you have seen some of the IP's assigned by Weave in the previous practice test.
- Weave, by default, allocates the IP range 10.32.0.0/12 for the entire network.
- That gives the network IP's from range 10.32.0.1 to 10.47.255.254.
- That's about a million IP's that you can use
- for pods on the network.
- From this range, the peers decide to split the IP addresses equally between them and assigns one portion to each node.
- Pods created on these nodes will have IP's in this range.
- Of course, these ranges are configurable with additional options past while deploying the Weave plugin to a cluster.

***
## Service Networking
- In this lecture, we will discuss about service networking.
- In the previous lectures, we talked about pod networking, how bridge networks are created within each node, and how pods get a namespace created for 
  them, and how interfaces are attached to those namespaces, and how pods get an IP address assigned to them within the subnet assigned for that node.
- And we also saw through routes or other overlay techniques, we can get the pods in different nodes to talk to each other, forming a large virtual 
  network where all pods can reach each other.
- Now, you would rarely configure your pods to communicate directly with each other.
- If you want a pod to access services hosted on another pod, you would always use a service.
- Let's quickly recap the different kinds of services.
- To make the orange pod accessible to the blue pod, we create an orange service.

![sn1](https://github.com/007chiragshah/Kubernetes/assets/131476637/b300e700-31ef-40b5-ad6e-53a9b14c7c61)

- The orange service gets an IP address, and a name assigned to it.
- The blue pod can now access the orange pod through the orange services IP or it's name.
- We'll talk about name resolution in the upcoming lectures.
- For now, let's just focus on IP addresses.
- The blue and orange pod are on the same node.
- What about access from the other pods on other nodes?
- When a service is created, it is accessible from all pods on the cluster, irrespective of what nodes the pods are on.
- While a pod is hosted on a node, a service is hosted across the cluster.
- It is not bound to a specific node, but remember, the service is only accessible from within the cluster.
- This type of service is known as ClusterIP.
- If the orange pod was hosting a database application that is to be only accessed from within the cluster, then this type of service works just fine.
- Say for instance, the purple pod was hosting a web application, to make the application on the pod accessible outside the cluster, we create another 
  service of type NodePort.

![sn2](https://github.com/007chiragshah/Kubernetes/assets/131476637/1c307cf1-6dca-4561-b080-4740672b5c5c)

- This service also gets an IP address assigned to it and works just like ClusterIP, as in all the other pods can access this service using it's IP.
- But in addition, it also exposes the application on a port on all nodes in the cluster.
- That way external users or applications have access to the service.
- So that's the topic of our discussion for this lecture.

### How Services gets IP address?
- Our focus is more on services and less on pods.
- How are the services getting these IP addresses? And how are they made available across all the nodes in the cluster?
- How is the service made available to external users through a port on each node?
- Who is doing that and how and where do we see it?
- So let's get started.
- Let's start on a clean slate.
- We have a three node cluster, no pods or services yet.
- We know that every Kubernetes node runs a kubelet process, which is responsible for creating pods.
- Each kubelet service on each node watches the changes in the cluster through the Kube API server, and every time a new pod is to be created, it creates 
  the pod on the nodes.
- It then invokes the CNI plugin to configure networkin for that pod.
- Similarly, each node runs another component known as kube-proxy.
- kube-proxy watches the changes in the cluster through Kube API server, and every time a new service is to be created, kube-proxy gets into action.
- Unlike pods, services are not created on each node or assigned to each node.
- Services are a cluster-wide concept.
- They exist across all the nodes in the cluster.
- As a matter of fact, they don't exist at all.
- There is no server or service really listening on the IP of the service.
- We have seen that pods have containers, and containers have namespaces with interfaces, and IPs assigned to those interfaces.
- With services, nothing like that exists.
- There are no processes or namespaces or interfaces for a service.
- It's just a virtual object.
- Then how do they get an IP address, and how are we able to access the application on the pod through a service?

![sn3](https://github.com/007chiragshah/Kubernetes/assets/131476637/451d47ae-7e92-4ff7-a84c-bd8b5e7a400d)

- When we create a service object in Kubernetes, it is assigned an IP address from a predefined range.
- The kube-proxy components running on each node gets that IP address and creates forwarding rules on each node in the cluster.
- Saying, "Any traffic coming to this IP, the IP of the service, should go to the IP of the pod."
- Once that is in place, whenever a pod tries to reach the IP of the service, it is forwarded to the pod's IP address, which is accessible from any node 
  in the cluster.
- Now, remember, it's not just the IP, it's an IP and port combination.
- Whenever services are created or deleted, the kube-proxy component creates or deletes these rules.

### How these rules are created ?
![sn4](https://github.com/007chiragshah/Kubernetes/assets/131476637/6873e576-7eca-432a-9f3f-5028d42b41fe)

- kube-proxy supports different ways,
- such as userspace where kube-proxy listens on a port for each service and proxy's connections to the pods by creating IPVS rules.
- Or the third and the default option, and the one familiar to us is using iptables.
- The proxy mode can be set using the proxy mode option, while configuring the kube-proxy service.
- If this is not set, it defaults to iptables.
- So we'll see how iptables are configured by kube-proxy, and how you can view them on the nodes.

![sn5](https://github.com/007chiragshah/Kubernetes/assets/131476637/41c769d0-6ece-4c96-b5f1-9dda195e5480)

- We have a pod named db deployed on node one. It has IP address 10.244.1.2.
- We create a service of that cluster IP to make this pod available within the cluster.
- When the service is created, Kubernetes assigns an IP address to it.
- It is set to 10.103.132.104.
- This range is specified in the Kube API server's option called service cluster IP range, which is by default set to 10.0.0.0/24.
- In my case, if I look at my Kube API server option, I see it is set to 10.96.0.0/12.
- That gives my services IP anywhere from 10.96.0.0 to 10.111.255.255.
- A relative point to mention here, when I set up my pod networking,
- I provided a pod network CIDR range of 10.244.00/16, which gives my pods IP addresses from 10.244.0.0 to 10.244.255.255.
- The reason I brought this up here is because whatever range you specify for each of these networks, it shouldn't overlap, which it doesn't in this 
  case.
- Both of these should have it's own dedicated range of IPs to work with.
- There shouldn't be a case where a pod, and a service are assigned the same IP address.
- So getting back to services, that's how my service got an IP address of 10.103.132.104.

![sn6](https://github.com/007chiragshah/Kubernetes/assets/131476637/7412ab09-c400-4e8e-b626-922cbac0f69f)

- You can see the rules created by kube-proxy in the IP table's NAT table output. 
- Search for the name of the service as all rules created by kube-proxy have a comment with the name of the service on it.
- This rules mean any traffic going to the IP address 10.103.132.104 on port 3306, which is the IP of the service, should have it's destination address 
  changed to 10.244.1.2 and port 3306, which is the IP of the pod.
- This is done by adding a DNAT rule to iptables.
- Similarly, when you create a services of type NodePort, kube-proxy creates IP table rules to forward all traffic coming on a port on all nodes to the 
  respective backend parts.

![sn7](https://github.com/007chiragshah/Kubernetes/assets/131476637/0a388c70-2f80-4d57-8677-b5e767959573)

- You can also see kube-proxy create these entries in the kube-proxy logs itself.
- In the logs, you will find what proxier it uses.
- In this case, it's iptables, and then adds an entry when it added a new service for the database.
- Note that the location of this file might vary depending on your installation.
- If you don't see these entries, you must also check the verbosity level of the process as well.

***
## Cluster DNS
- And in the next lecture we will see how Kubernetes implements DNS in the cluster.
- So we have a three node Kubernetes cluster, with some pods and services deployed on them.
- Each node has a node name and IP address assigned to it.
- The node names and IP addresse of the cluster are probably registered in a DNS server in your organization.
- Now, how that is managed? who accesses them? are not of concern in this lecture.
- In this lecture, we discuss about DNS resolution, within the cluster, between the different components, in the cluster such as pods and services.
- Kubernetes deploys a built-in DNS server by default when you set up a cluster.
- if you set up Kubernetes manually, then you do it by yourself.
- We will see how that is done, and how it is configured in the next lecture.
- As far as this lecture is concerned, we will see how it helps pods resolve other pods, and services within the cluster.
- So we don't really care about nodes.
- We focus purely on pods and services within the cluster.
- As long as our cluster networking is set up correctly, following the best practices we learn so far in this section and all pods and services, can get 
  their own IP address and can reach each other, we should be good.

![dns1](https://github.com/007chiragshah/Kubernetes/assets/131476637/f2e88961-04d7-496b-9d95-1c0e02091a55)

- Let's start with just two pods and a service.
- I have a test pod on the left with the IP set to 10 2 44.105 and I have a web pod on the right with the IP set to 10 2 44.2.5.
- Looking at their I.P's, you can guess that they're probably hosted on two different nodes, but that doesn't really matter.
- As far as DNS is concerned, we assume that all pods and services can reach each other using their IP addresses.
- To make the web server accessible to the test pod, we create a service. We name it web service.
- The service gets an IP 10 10737.188.
- Whenever a service is created, the Kubernetes DNS service, creates a record for the service.
- It maps the service name to the IP address, so, within the cluster, any pod can now reach this service using its service name.
- Remember we talked about name spaces earlier, that everyone within the name space address each other just with their first names, and to address anyone 
  in another name space, you use their full names.
- In this case, since the test pod and the web pod, and its associated service are all in the same name space, the default name space, you were able to 
  simply reach the web service from the test pod using just the service name Web-Service.

![dns2](https://github.com/007chiragshah/Kubernetes/assets/131476637/379b7bdf-0b92-4dd8-b681-edec5db6738f)

- Let's assume the web service was in a separate namespace named Apps.
- Then to refer to it from the default namespace you would have to say Web Service. apps.
- The last name of the service, is now the name of the namespace.
- So here, Web Service is the name of the service, and Apps, is the name of the name space.
- For each name space the DNS server creates a Sub domain.
- All the services are grouped together into another Sub Domain called SVC.

![dns3](https://github.com/007chiragshah/Kubernetes/assets/131476637/612ae964-d529-409e-b907-6f42795fae93)

- So what was that about?
- Let's take a closer look.
- Web service is the name of the service and Apps is the name of the name space.
- For each name space, the DNS server creates a Sub domain with its name.
- All pods and services for a name space are thus grouped together within a Sub domain in the name of the name space.
- All the services are further grouped together into another Sub domain called SVC.
- So you can reach your application, with the name webservice.apps.svc.
- Finally, all the services and pods are grouped together, into a route domain for the cluster, which is set to cluster.local by default.
- So you can access the service using the URL webservice.apps.svc.cluster.local and that's the fully qualified domain name for the service.
- So that's how services are resolved within the cluster.

![dns4](https://github.com/007chiragshah/Kubernetes/assets/131476637/863b3e78-aa7b-4fb0-b4a3-a331f729edb2)

- What about pods?
- Records for pods are not created by default, but we can enable that explicitly.
- We will see that in the next lecture.
- Once enabled records are created for pods as well.
- It does not use the pod name though.
- For each pod, Kubernetes generates a name by replacing the dots in the IP address with dashes.
- The name space remains the same and type is set to pod.
- The route domain is always cluster.local
- Similarly, the test pod in the default name space gets a record in the DNS server with its IP converted to a dash host name, 10- 244-1-5 and namespace 
  set to default.
- Type is pod and the route is cluster.local
- This results to the IP address of the pod.

***
## Core DNS in the kubernetes
![dns5](https://github.com/007chiragshah/Kubernetes/assets/131476637/467c6f97-72de-46d0-8b65-1e98387eea9c)

- In this lecture, we will discuss how Kubernetes implements DNS in the cluster.
- In the previous lecture, we saw how you can address a service or pod from another pod.
- In this lecture we will see how Kubernetes makes that possible.
- Say you were given two pods with two IP addresses, how would you do it?
- Based on what we learned in the prerequisite lectures on DNS, an easy way to get them to resolve each other is to add an entry into each of their 
  etc/hosts file. 
- On the first part, I would say the second pod web is at 10.244.2.5, and on the second pod
- I would say the first pod test is at 10.244.1.5.
- But of course, when you have thousands of pods in the cluster and hundreds of them being created and deleted every minute, this is not a suitable 
  solution.
- So we move these entries into a central DNS server.
- We then point these pods to the DNS server by adding an entry into their etc/resolv.conf file specifying that the nameserver is at the IP address of 
  the DNS server, which happens to be 10.96.0.10 in this case.
- Every time a new pod is created, we add a record in the DNS server for that pod so that other pods can access the new pod and configure the 
  etc/resolv.conf file in the pod to point to the DNS server so that the new pod can resolve other pods in the cluster.
- This is kind of how Kubernetes does it, except that it does not create similar entries for pods to map pod name to its IP address as we have seen in 
  the previous lecture. It does that for services.
- For pods it forms host names by replacing dots with dashes in the IP address of the pod.
- Kubernetes implements DNS in the same way.
- It deploys a DNS server within the cluster.
- Prior to version 1.12, the DNS server implemented by Kubernetes was known as kube-dns.
- With Kubernetes version 1.12, the recommended DNS server is CoreDNS.

![dns6](https://github.com/007chiragshah/Kubernetes/assets/131476637/0cf8e28c-9aed-4f28-8853-6f2e9a32283d)

- We took a brief look at CoreDNS in one of the prerequisite lectures.
- So how is the CoreDNS set up in the cluster?
- The CoreDNS server is deployed as a pod in the Kube system namespace in the Kubernetes cluster.
- Well, they're deployed as two pods for redundancy as part of a replica set.
- They're actually a replica set within a deployment, but it doesn't really matter, but we'll just see CoreDNS as a pod in this lecture.
- This pod runs CoreDNS executable, the same executable that we ran when we deployed CoreDNS ourselves.
- CoreDNS requires a configuration file.
- In our case, we used a file named Corefile. So does Kubernetes.
- It uses a file named Corefile located at etc/coredns. Within this file, you have a number of plugins configured, the ones highlighted in orange.
- Plugins are configured for handling errors, reporting health, monitoring metrics, cash, et cetera.
- The plugin that makes CoreDNS work with Kubernetes is the Kubernetes plug-in, and that is where the top level domain name of the cluster is set.
- In this case, cluster.local.
- So every record in the CoreDNS server falls under this domain.
- With the Kubernetes plug in, there are multiple options.
- The pods option you can see here is what is responsible for creating a record for pods in the cluster.
- Remember we talked about a record being created for each pod by converting the IPs into the dashed format.
- That's disabled by default, but it can be enabled with this entry here.
- Any record that the DNS server can solve, for example, say a pod tries to reach www.google.com, it is forwarded to the nameserver specified in the 
  CoreDNS pods etc/resolv.conf.
- The etc/resolv.conf file is set to use the nameserver from the Kubernetes node.
- Also, note that this core file is passed in to the pod as a config map object.
- That way, if you need to modify this configuration, you can edit the config map object.
- We now have the CoreDNS pod up and running using the appropriate Kubernetes plugin.
- It watches the Kubernetes cluster for new pods or services, and every time a pod or a service is created, it adds a record for it in its database.
- Next step is for the pods to point to the CoreDNS server.

![dns7](https://github.com/007chiragshah/Kubernetes/assets/131476637/8dcea046-dc19-441e-949b-7cd335bcdc0c)

- Next step is for the pods to point to the CoreDNS server.
- What address do the pods use to reach the DNS server?
- When we deploy the CoreDNS solution, it also creates a service to make it available to other components within the cluster.
- The service is named as KubeDNS by default.
- The IP address of this service is configured as the name server on pods.
- Now you don't have to configure this yourself.
- The DNS configurations on pods are done by Kubernetes automatically when the pods are created. Want to guess which Kubernetes component is responsible 
  for that? The kubelet.
- If you look at the config file of the kubelet, you will see the IP of the DNS server and domain in it.

![dns8](https://github.com/007chiragshah/Kubernetes/assets/131476637/f9afe6ee-ace3-4452-976d-99a82699a351)

- Once the pods are configured with the right nameserver, you can now resolve other pod and services.
- You can access the web service using just web service or web-service.default or web-service.default.SVC or web-service.default.svc.cluster.local.
- If you try to manually look up the web service using DNS lookup or the host web service command, it will return the fully qualified domain name of the 
  web service which happens to be web-service.default.SVC.cluster.local.
- But you didn't ask for that. You just said web service.
- So how did it look up for the full name?
- It so happens the resolv.conf file also has a search entry which is set to default.service.cluster.local as well as svc.cluster.local and 
  cluster.local.
- This allows you to find the service using any name, web service or web-service.default or web-service.default.svc.
- However, note that it only has search entries for service, so you won't be able to reach a pod the same way.
- For that, you need to specify the full FQDN of the pod.

***
## ingress
![in1](https://github.com/007chiragshah/Kubernetes/assets/131476637/1b022c19-7102-4ec4-96fa-226753caf26e)

- We will start with a simple scenario.
- You are deploying an application on Kubernetes for a company that has an online store selling products.
- Your application would be available at say, my-online-store.com.
- You build the application into a docker image and deploy it on the Kubernetes cluster as a pod in a deployment.
- Your application needs a database so you deploy a MySQL database as a pod and create a service of type cluster IP called My SQL Service to make it 
  accessible to our application. Your application is now working.
- To make the application accessible to the outside world, you create another service, this time of type NodePort and make your application available on 
  a high port on the nodes in the cluster.
- In this example, a port 38080 is allocated for the service.
- The users can now access your application using the URL http:// ip of any of your nodes followed by port 38080.
- That setup works and users are able to access the application.
- Whenever traffic increases, we increase the number of replicas of the pod to handle the additional traffic, and the service takes care of splitting 
  traffic between the pods.
- However, if you have deployed a production-grade application before, you know that there are many more things involved in addition to simply splitting 
  the traffic between the pods.

![in2](https://github.com/007chiragshah/Kubernetes/assets/131476637/a5df8e71-2073-456a-846c-f021acb9af9d)

- For example, we do not want the users to have to type in the IP address every time.
- So you configure your DNS server to point to the IP of the nodes.
- Your users can now access your application using the URL, my-online-store.com and port 38080.

![in3](https://github.com/007chiragshah/Kubernetes/assets/131476637/d5b0c1a5-3c19-44bd-a1ef-2ec7b16afd3d)

- Now, you don't want your users to have to remember port number either.
- However, service node ports can only allocate high numbered ports which are greater than 30,000.
- So you then bring in an additional layer between the DNS server and your cluster like a proxy server that proxies request on port 80 to port 38080 on 
  your nodes.
- You then point your DNS to this server and users can now access your application by simply visiting my-online-store.com.
- Now this is if your application is hosted on-prem in your data center.

![in4](https://github.com/007chiragshah/Kubernetes/assets/131476637/db24b905-98d4-4fd8-80ee-4580ec2a1779)

- Let's take a step back and see what you could do if you were on a public cloud environment like Google Cloud platform.
- In that case, instead of creating a service of type node port for your wear application, you could set it to type load balancer.
- When you do that, Kubernetes would still do everything that it has to do for a node port which is to provision a high port for the service.
- But in addition to that, Kubernetes also sends a request to Google Cloud platform to provision a network load balancer for the service. 
- On receiving the request, GCP will then automatically deploy a load balancer configured to route traffic to the service ports on all nodes and return 
  its information to Kubernetes.
- The load balancer has an external IP that can be provided to users to access the application.
- In this case, we set the DNS to point to this IP and users access the application using the URL, my-online-store.com.

![in5](https://github.com/007chiragshah/Kubernetes/assets/131476637/827ce10f-f94c-4e90-8d5a-863679405c1b)

- Your company's business grows and you now have new services for your customers.
- For example, a video streaming service.
- Now you want your users to be able to access your new video streaming service by going to my-online-store.com/watch.
- You'd like to make your old application accessible my-online-store.com/wear.
- Your developers developed the new video streaming application as a completely different application as it has nothing to do with the existing one.
- However, to share the cluster's resources, you deploy the new application as a separate deployment within the same cluster.
- You create a service called video service of type load balancer.
- Kubernetes provision support 38282 for this service and also provisions a network load balancer on the cloud.
- The new load balancer has a new ip.
- Remember, you must pay for each of these load balancers and having many such load balancers can inversely affect your cloud bill.
- So how do you direct traffic between each of these load balancers based on the URL that the user types in?
- You need yet another proxy or load balancer that can redirect traffic based on URLs to the different services.
- Every time you introduce a new service, you have to reconfigure the load balancer.
- And finally, you also need to enable SSL for your applications so your users can access your application using https.
- It can be done at different levels, either at the application level itself, or at the load balancer level, or at the proxy server level, but which one?
- Now, you don't want your developers to implement it in their applications as they would do it in different ways, and it's an additional burden for them 
  to develop additional code to handle that.
- You want it to be configured in one place with minimal maintenance.
- Now, that's a lot of different configuration and all of these becomes difficult to manage when your application scales.
- It requires involving different individuals and different teams.
- You need to configure your firewall rules for each new service, and it's expensive as well as for each service, a new cloud-native load balancer needs 
  to be provisioned.
- Wouldn't it be nice if you could manage all of that within the Kubernetes cluster and have all that configuration as just another Kubernetes definition 
  file that lives along with the rest of your application deployment files? That's where Ingress comes in.

### Ingress
![in6](https://github.com/007chiragshah/Kubernetes/assets/131476637/9f5f0508-f991-4ed8-ac58-dcec197f4314)

- Ingres helps your users access your application using a single externally accessible URL that you can configure to route traffic to different services 
  within your cluster based on the URL path.
- At the same time, implement SSL security as well.
- Think of Ingress as a layer 7 load balancer built into the Kubernetes cluster that can be configured using native Kubernetes primitives just like any 
  other object that we have been working with in Kubernetes.
- Now, remember, even with Ingress you still need to expose it to make it accessible outside the cluster, so you still have to either publish it as a 
  node port or with a cloud-native load balancer, but that is just a one-time configuration.
- Going forward, you're going to perform all your load balancing of SSL and URL-based routing configurations on the Ingress controller.

### How does it work ? 
- So how does it work? How can you see it, and how can you configure it, and how does it load balance? How does it implement SSL?

![in7](https://github.com/007chiragshah/Kubernetes/assets/131476637/d50fbcf5-f065-4411-b342-024867bedd0b)

- Without Ingress, how would you do all of this?
- Well, I would use a reverse proxy or a load balancing solution like NGINX or HAproxy or Traefik.
- I would deploy them on my Kubernetes cluster and configure them to route traffic to other services.
- The configuration involves defining URL routes, configuring SSL certificates, et cetera.
- Ingress is implemented by Kubernetes in kind of the same way.
- You first deploy a supported solution which happens to be any of these listed here, and then specify a set of rules to configure Ingress.
- The solution you deploy is called as an Ingress controller, and the set of rules you configure are called as Ingress resources.
- Ingress resources are created using definition files like the ones we have been using to create pods, deployments and services earlier in this course.
- Now, remember, a Kubernetes cluster does not come with an Ingress controller by default.
- If you set up a cluster following the demos in this course, you won't have an Ingress controller built into it.
- So if you simply create Ingress resources and expect them to work, they won't.

### Ingress Controller
- Let's look at each of these in a bit more detail.
- As I mentioned, you do not have an Ingress controller on Kubernetes by default, so you must deploy one.
- What do you deploy?
- There are a number of solutions available for Ingress, a few of them being GCE which is Google's layer 7 HTTP load balancer, NGINX, Contour, HAPROXY, 
  Treafik, and Istio.
- Out of this, GCE and NGINX are currently being supported and maintained by the Kubernetes project.
- And in this lecture we will use NGINX as an example.
- These Ingress controllers are not just another load balance or NGINX server.
- The load balancer components are just a part of it.
- Ingress controllers have additional intelligence built into them to monitor the Kubernetes cluster for new definitions or Ingress resources and 
  configure the NGINX server accordingly.

![in8](https://github.com/007chiragshah/Kubernetes/assets/131476637/e90f826a-e41f-4216-99f2-3813e72aae9b)

- An NGINX controller is deployed as just another deployment in Kubernetes.
- So we start with a deployment definition file named NGINX Ingress controller with one replica and a simple pod definition template.
- We will label it NGINX Ingress, and the image used is NGINX Ingress controller with the right version.
- This is a special built of NGINX, built specifically to be used as an Ingress controller in Kubernetes, so it has its own set of requirements.
- Within the image, the NGINX program is stored at location /nginx-ingress-controller so you must pass that as the command to start the NGINX controller 
  service.
- If you have worked with NGINX before, you know that it has a set of configuration options such as the path to store the logs, the keep alive threshold, 
  SSL settings, session timeout, et cetera.
- In order to decouple this configuration data from the NGINX controller image, you must create a ConfigMap object and pass that in.
- Now remember, the ConfigMap object need not have any entries at this point.
- A blank object will do, but creating one makes it easy for you to modify a configuration setting in the future.
- You will just have to add it into this ConfigMap and not have to worry about modifying the NGINX configuration files.
- You must also pass in two environment variables that carry the pod's name and name space it is deployed to.
- The NGINX service requires these to read the configuration data from within the pod.
- And finally, specify the ports used by the Ingress controller, which happens to be 80 and 443.

![in9](https://github.com/007chiragshah/Kubernetes/assets/131476637/721c3268-6d8e-4499-a93a-db5a4cbecda4)

- We then need a service to expose the Ingress controller to the external world, so we create a service of type node port with the NGINX Ingress label 
  selector to link the service to the deployment.
- As mentioned before, the Ingress controllers have additional intelligence built into them to monitor the Kubernetes cluster for Ingress resources and 
  configure the underlying ENGINX server when something is changed.
- But for the Ingress controller to do this, it requires a service account with the right set of permissions.
- For that, we create a service account with the correct Roles and RoleBindings.

![in10](https://github.com/007chiragshah/Kubernetes/assets/131476637/2be89ff4-a680-4dfa-b94c-092d639257dd)

- So to summarize, with a deployment of the NGINX's Ingress image, a service to expose it, a ConfigMap to feed NGINX'S configuration data, and a service 
  account with the right permissions to access  all of these objects, we should be ready with an Ingress controller in its simplest form.

### Ingress resources
![in11](https://github.com/007chiragshah/Kubernetes/assets/131476637/4c8615d6-0a78-4ab1-a4fa-76e3ede93525)

- An Ingress resource is a set of rules and configurations applied on the Ingress controller.
- You can configure rules to say, simply forward all incoming traffic to a single application or route traffic to different applications based on the 
  URL.
- So if the user goes to my-online-store.com/wear, then route to one app, or if the user visits the watch URL, then route the user to the video app, or 
  you could route user based on the domain name itself.
- For example, if the user visits wear.my-online-store.com, then route the user to the wear app, or else route the user to the video app.

![in12](https://github.com/007chiragshah/Kubernetes/assets/131476637/cdb617ff-8757-471d-9f77-c06a59b00cb9)

- Let us look at how to configure these in a bit more detail.
- The Ingress resource is createdwith a Kubernetes definition file.
- In this case, Ingress-wear.yaml.
- As with any other object, we have API version, kind, metadata and spec.
- The API version is extensions/v1beta1.
- kind is Ingress, and we will name it Ingress-wear, and under spec we have, backend.
- Now remember that the API version for Ingress is extensions/v1beta1 as of this recording, but this is expected to change with newer releases of 
  Kubernetes.
- So when you are deploying Ingress, always remember to refer to the Kubernetes Documentation to know exactly the right API version for that release of 
  Kubernetes.
- So the traffic is, of course, routed to the application services and not pods directly.
- The backend section defines where the traffic will be routed to.
- So if it's a single backend, then you don't really have any rules.
- You can simply specify the service name and port of the backend wear-service.
- Create the Ingress resource by running the Kubectle create command.
- View the created Ingress by running the Kubectle get ingress command.
- The new Ingress is now create and routes all incoming traffic directly to the wear service.

![in13](https://github.com/007chiragshah/Kubernetes/assets/131476637/3d7a431f-a04a-4c24-9122-cd5d73f3fdae)

- You can have path definition within this rule to route traffic based on different paths.
- For example, say you have different applications and services within the apparel section for shopping or returns or support.
- When a user goes to wear.my-online-store.com, by default, they reach the shopping page.
- But if they go to exchange or support URL, they reach a different backend service.
- The same goes for rule three where you route traffic to watch.my-online-store.com to the video streaming application, -but you can have additional 
  paths in it such as movies or TV.
- And finally, anything other than the ones listed here will go to the fourth rule.
- That would simply show a 4 0 4 Not Found Error page.
- So remember, we have rules at the top for each host or domain name, and within each rule you have different paths to route traffic based on the URL.

![in15](https://github.com/007chiragshah/Kubernetes/assets/131476637/3905510a-d903-48a6-81b1-3c48f69df0e1)

- Now, let's look at how we configure Ingress resources in Kubernetes. We will start where we left off.
- We start with a similar definition file.
- This time under spec, we start with a set of rules.
- Now our requirement here is to handle all traffic coming into my-online-store.com and route them based on the URL path.
- So we just need a single URL for this since we are only handling traffic to a single domain name, which is my-online-store.com, in this case.
- Under rules, we have one item which is an HTTP rule in which we specify different paths.
- So paths is an array of multiple items, one path for each URL.
- Then we move the backend we used in the first example under the first path.
- The backend specification remains the same, it has a service name and service port.
- Similarly, we create a similar backend entry to the second URL path for the watch service to route all traffic coming in through the watch URL to the 
  watch service.
- Create the Ingress resource using the Kubectl create command.

![in14](https://github.com/007chiragshah/Kubernetes/assets/131476637/e0da692d-4980-4af3-9353-7ba2afc488c5)

- Once created, view additional details about the Ingress resource by running the Kubectl describe Ingress command.
- You now see two backend URLs under the rules, and the backend service they are appointing to just as we created it.
- Now, if you look closely in the output of this command, you see that there is something about a default backend. Hmm, what might that be?
- If a user tries to access a URL that does not match any of these rules, then the user is directed to the service specified as the default backend.
- In this case, it happens to be a service named, default-http-backend.
- So you must remember to deploy as such a service.

![in16](https://github.com/007chiragshah/Kubernetes/assets/131476637/371451dc-d6e7-4698-a51f-1aa84ff18e61)

- Back in your application,
- say a user visits the URL, my-online-store.com/listen or eat, and you don't have an audio streaming or a food delivery service, you might wanna show 
  them a nice message.
- You can do this by configuring a default backend service to display this 4 0 4 Not Found Error page.

![in17](https://github.com/007chiragshah/Kubernetes/assets/131476637/53a8eee4-44cb-4218-900b-8fa03ffef933)

- The third type of configuration is using domain names or host names.
- We start by creating a similar definition file for Ingress.
- Now that we have two domain names, we create two rules, one for each domain.
- To split traffic by domain name, we use the host field.
- The host field in each rule matches the specified value with the domain name used in the request URL and routes traffic to the appropriate backend.
- In this case, note that we only have a single backend path for each rule, which is fine.
- All traffic from these domain names will be routed to the appropriate backend irrespective of the URL path used.
- You can still have multiple path specifications in each of these to handle different URL paths.
- Now, let's compare the two.
- Splitting traffic by URL had just one rule and we split the traffic with two paths.
- To split traffic by host name, we used two rules and one path specification in each rule.

### Article
Article: Ingress
- As we already discussed Ingress in our previous lecture. Here is an update.
- In this article, we will see what changes have been made in previous and current versions in Ingress.

![in18](https://github.com/007chiragshah/Kubernetes/assets/131476637/c33647c5-7dc9-4757-b973-442cb66c7b40)

- Like in apiVersion, serviceName and servicePort etc.
- Now, in k8s version 1.20+ we can create an Ingress resource from the imperative way like this:-
- Format - kubectl create ingress <ingress-name> --rule="host/path=service:port"
- Example - kubectl create ingress ingress-test --rule="wear.my-online-store.com/wear*=wear-service:80"
- Find more information and examples in the below reference link:-
- https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#-em-ingress-em-

- References:-
- https://kubernetes.io/docs/concepts/services-networking/ingress
- https://kubernetes.io/docs/concepts/services-networking/ingress/#path-types

***
# Design and Install a Kubernetes Cluster

## Design a Kubernetes Cluster

- We will about designing a Kubernetes cluster, Before you head into designing a cluster, you must ask the following questions.
   1. What is the purpose of this cluster?
      - Is it for learning or development or testing purpose or for hosting production grade applications?
   2. What is the cloud adoption at your organization? or Do you prefer your platform to be managed by a cloud provider or a self hosted?
   3. What kind of workloads are you going to run on this cluster?
   4. How many applications are to be hosted on the cluster? Few or many?
   5. What kind of applications are going to be hosted on the cluster, web applications or big data or analytics?
   6. Depending on the kind of application, the resource requirements may vary.
   7. What type of network traffic are these applications expecting, continuous heavy traffic or burst?

- Well, let's try and break down some of these.
- If you want to deploy a cluster for learning purposes then a solution based on minikube or a single node cluster deployed using kubeadm on local VMs or 
  cloud providers like GCP or AWS should do.
- We have deployed such a cluster in the beginner's course.
- To deploy a cluster for development and testing purposes, a multi-node cluster with single master and multiple worker nodes would help.
- Again, kubeadm is an appropriate tool, or if on managed cloud environments, then quickly provision a cluster using the Google container engine on GCP 
  or AWS or AKS solution on Azure.
- Let's talk about production level clusters.
- For hosting production grade applications, a highly available multi-node cluster with multiple master nodes is recommended.
- We look at more details about high availability setup with multiple master nodes later in this session.
- Again, this can be set up with kubeadm or GCP or using kOps on AWS or other supportive platforms.

![IMG_1741](https://github.com/user-attachments/assets/8a0f4c71-1113-4319-b4f6-12a5a4f47c6a)

- You can have up to 5,000 nodes in the cluster, a total of 150,000 pods in the cluster, 300,000 containers in total and up to 100 pods per node.
- Now, depending on the size of your cluster, the resource requirement of your node varies.
- Cloud service providers like GCP and AWS automatically selects the right size nodes for you based on the number of nodes in the cluster.
- This table shows the size of the instances and their resource specifications for specific number of nodes.
- If you're deploying on-prem nodes, then you could probably start with these numbers as space.
- Cloud or on-prem, we've already discussed that all of these deployment options are available in any environment.
- For on-prem, kube admin is a very useful tool. Google container Engine makes provisioning Kubernetes clusters on GCP very easy.
- It comes with a one click cluster upgrade feature that makes it very easy to maintain the cluster.
- koPs is a nice tool to deploy Kubernetes cluster on AWS. And the Azure Kubernetes service or AKS helps in managing the hosted Kubernetes environment on 
  Azure.
- Depending on the workloads configured, your node and disconfigurations will differ.
- For high performance workloads, rely on SSD-backed storage.
- For multiple concurrent access, consider network-based storage.
- For shared access to volumes across multiple pods, consider persistence storage volumes that we discussed in the storage section.
- Consider defining different classes of storage and allocating the right class to the right applications.
- The nodes forming at Kubernetes cluster can be physical or virtual.
- In our case, we will be deploying virtual machines on virtual box environments as nodes of our cluster.
- You may choose to deploy on physical machines or virtual machines or cloud environments like GCP, AWS, Azure, or any other platform of your choice.
- We will be building a cluster with three nodes, one master and two worker nodes.
- Now, we know that master nodes are for hosting controlling components like the QAPs server at CD server and others. While worker nodes are for hosting 
  workloads.
- However, this is not a strict requirement, the master nodes are also considered as nodes and can host workloads.
- As a best practice, it is recommended to dedicate master nodes for controlling components only, especially in a production environment.
- Deployment tools like kubeadm prevent workloads from being hosted on master nodes by adding a taint to the master node.
- You must use 64 bit Linux operating system for nodes.

![IMG_1742](https://github.com/user-attachments/assets/5002c781-8a7b-4532-bd50-ddce70f3e336)

- Another thing to note is that typically you have all the control plane components on the master nodes.

![IMG_1743](https://github.com/user-attachments/assets/56b30d13-ca52-4de0-87f7-6d9cca59db86)

- However, in large clusters, you may choose to separate the etcd clusters from the master node to its own cluster nodes.
- We will discuss more about the different apologies for that in the upcoming lecture when we talk about high availability setup.
- Well, those are some of the considerations for designing a Kubernetes cluster.
- Refer to the links in the references section for more details and some interesting reads.
- Well, that's it for this lecture.
- Well, before you go, from a certification exam standpoint, there's really nothing much you need to remember from this section.
- You don't have to memorize the numbers that we discussed, as these are available in the documentation page.
- Well, we'll get into more interesting topics in the upcoming lectures in this section, where we will provision an actual cluster from scratch by 
  ourselves.

## Choosing Kubernetes Infrastructure

- In this lecture, we talk about the different choices available for the infrastructure hosting a Kubernetes cluster.
- In the previous lecture, we discussed about the various options we have in deploying a Kubernetes cluster.

![IMG_1744](https://github.com/user-attachments/assets/373886bb-04a9-4a8f-ad89-3ab87eb55dce)

- Let's look at it in a bit more detail here. Kubernetes can be deployed on various systems in different ways, starting with your laptops to physical or 
  virtual servers within your organization as well as those in the cloud.
- Depending on your requirements, your cloud ecosystem, and the kind of applications you wish to deploy, you may choose one of these solutions.
- On a laptop or a local machine, there are a number of ways to get started.
- First of all, on a supported Linux machine, you can get started with installing the binaries manually and setting up a local cluster.
- However, that is too tedious, especially if you are just getting started.
- So relying on a solution that automates all that will help in setting up a cluster in a matter of minutes.
- We will look at some of those solutions in a bit.
- On Windows, on the other hand, you cannot set up Kubernetes natively as there are no Windows binaries.
- You must rely on a virtualization software like Hyper-V or VMware Workstation or VirtualBox to create Linux VMs on which you can run Kubernetes.
- There are also solutions available to run Kubernetes components as Docker containers on Windows VMs. But remember, even then, the Docker images are 
  Linux based, and under the hoods, they're run on a small Linux OS created by HyperV for running Linux Docker containers.
- So what are some of the solutions available to easily get started with Kubernetes on a local machine?

![IMG_1745](https://github.com/user-attachments/assets/18fc3d22-9317-4140-9135-c268fe6e9b45)

- Minikube deploys a single node cluster easily. It relies on one of the virtualization software like Oracle VirtualBox to create virtual machines that 
  run the Kubernetes cluster components.
- We have seen this in the beginner's course.
- The Kubeadm tool can be used to deploy a single node or a multi-node cluster real quick.
- But for this, you must provision the required host with supported configuration yourself.
- So the difference between the first two and Kubeadm is that the first two provisions a VM with supported configuration by itself.
- Whereas Kubeadm expects the VMs provisioned already.
- At the same time, it allows for deploying multi-node clusters, whereas the former doesn't.
- Again, deploying a Kubernetes cluster locally on a laptop is usually for learning, testing, and development purposes.
- For production purposes, there are many ways to get started with a Kubernetes cluster, both in a private or a public cloud environment.
- I would categorize them as turnkey solutions, or hosted or managed solutions.

![IMG_1746](https://github.com/user-attachments/assets/9784bb97-1a38-4191-a521-add4c28c7dc9)

- Turnkey solutions are where you provision the required VMs, and use some kind of tools or scripts to configure Kubernetes cluster on them.
- At the end of the day, you are responsible for maintaining those VMs and patching them and upgrading them, et cetera.
- But cluster management and maintenance are mostly made easy using these tools and scripts.
- For example, deploying a Kubernetes cluster on AWS using the KOPS tool.
- Hosted solutions are more like Kubernetes as a service solution, where the cluster along with the required VMs are deployed by the provider, and 
  Kubernetes is configured by them by the provider.
- The VMs are maintained by the provider, for example, Google Container Engine lets you deploy a Kubernetes cluster in a matter of minutes without you 
  having to perform any configuration by yourself.
- Let us look at some of the turnkey solutions.

![IMG_1747](https://github.com/user-attachments/assets/a088a0ff-df4b-48e1-94e6-24f6fb025efe)

- OpenShift is a popular on-prem Kubernetes platform by Red Hat.
- For those of you who may not be familiar, OpenShift is an open source container application platform and is built on top of Kubernetes.
- It provides a set of additional tools and a nice GUI to create and manage Kubernetes constructs and easily integrate with CI/CD pipelines, et cetera.
- We have an OpenShift for beginner's course in our catalog.
- Check it out if you're interested.
- Cloud Foundry Container Runtime is an open source project from Cloud Foundry that helps in deploying and managing highly available Kubernetes clusters 
  using their open source tool called BOSH.
- If you wish to leverage your existing VMware environment for Kubernetes, then the VMware Cloud PKS solution is one that should be evaluated.
- Vagrant provides a set of useful scripts to deploy a Kubernetes cluster on different cloud service providers.
- All of these solutions makes it easy to deploy and manage a Kubernetes cluster privately within your organization.
- You must have a few virtual machines with supported configurations in place.
- These are few of the many Kubernetes certified solutions.
- While there are many more, so check them out in the Kubernetes documentation page.
- Let us look at some of the hosted solutions.

![IMG_1748](https://github.com/user-attachments/assets/495b457d-d0e5-4e9e-9080-fb84772825f7)

- Google Container Engine is a very popular Kubernetes as a service offering on Google Cloud platform.
- OpenShift Online is an offering from Red Hat where you gain access to a fully functional Kubernetes cluster online.
- Azure has the Azure Kubernetes Service.
- And finally, Amazon Elastic Container Service for Kubernetes is Amazon's hosted Kubernetes offering.
- Again, these are just some of the solutions, There are many more.
- So what is our choice?
- In our case, since this is for learning purposes and considering the fact that some of you may not have access to a public cloud account and since most 
  of you mentioned in the poll we sent out that you prefer a local setup with VirtualBox, we chose to deploy a local Kubernetes cluster from scratch on 
  our local system by creating several virtual machines on VirtualBox.
- So our design now has three nodes, one master, two worker to be deployed on a laptop with virtual machines provisioned on VirtualBox.
- Well, that's it for this lecture. Check out the reference page to read more about many more such solutions.

## Configure High Availability
- We now look at high availability in Kubernetes.
- So what happens when you lose the master node in your cluster?
- As long as the workers are up and containers are alive your applications are still running.
- Users can access the application until things start to fail.
- For example, a container or a pod on the worker note crashes.
- Now if that pod was part of a replica set then the replication controller on the master needs to instruct the worker to load a new pod, but the master 
  is not available and so are the controllers and schedulers on the master.
- There is no one to recreate the pod and no one to schedule it on nodes.
- Similarly since the kube-apiserver is not available you cannot access the cluster externally through kube control tool or through API for management 
  purposes which is why you must consider multiple master nodes in a high availability configuration in your production environment.
- A high availability configuration is where you have redundancy across every component in the cluster so as to avoid a single point of failure.
- The master nodes, the worker nodes, the control plane components, the application of course, which we already have multiple copies in the form of 
  replica assets and services.
- So our focus in this lecture is going to be on the master and control plane components.
- Let's take a better look at how it works.
- We've been looking at a three node cluster with one master and two worker nodes throughout this course.
- In this lecture, we will focus on just the master node.
- As we learned already the master node hosts the control plane components including the API, controller manager, scheduler, and etcd server.
- In a HA setup with an additional master node you have the same components running on the new master as well.
- So how does that work, running multiple instances of the same components, are they going to do the same thing twice?
- How do they share the work among themselves?
- Well that differs based on what they do.

![IMG_1749](https://github.com/user-attachments/assets/ece45f9e-c127-4860-9f12-562e1b3f25a7)

- Now we know that the API server is responsible for receiving requests and processing them or providing information about the cluster.
- They work on one request at a time so the API servers on all cluster nodes can be alive and running at the same time in an active active-mode.
- So far in this course we know that the kube control utility talks to the API server to get things done and we point the kube control utility to reach 
  the master node at port 6443.
- That's where the API server listens and this is configured in the kube conflict file.
- Well now with two masters where do we point the kubecontrol two?
- We can send the request to either one of them but we shouldn't be sending the same request to both of them.
- So it is better to have a load balancer of some kind configured in the front of the master nodes that split traffic between the API servers.
- So we then point the kube control utility to that load balancer.
- You may use engine X or HA proxy or any other load balancer for this purpose.
- What about the scheduler and the controller manager?
- These are controllers that watch the state of the cluster and take actions.
- For example the controller manager consists of controllers like the replication controller that is constantly watching the state of pods and taking 
  necessary actions like creating a new pod when one fails, etc.
- If multiple instances of these run in parallel then they might duplicate actions resulting in more pods than actually needed.
- The same is true with scheduler.

![IMG_1750](https://github.com/user-attachments/assets/a23eb959-3671-4120-9c56-d3fbf6441bd6)

- As such, they must not run in parallel.
- They run in an active standby mode. So then who decides which among the two is active and which is passive?
- This is achieved through a leader election process.
- So how does that work?

![IMG_1751](https://github.com/user-attachments/assets/3b187d8a-1541-46ca-851b-a965555a6df4)

- Let's look at controller manager for instance.
- When a controller manager process is configured you may specify the leader elect option which is by default set to true with this option.
- When the controller manager process starts it tries to gain a lease or a lock on an endpoint object in Kubernetes named as kube controller manager 
  endpoint. Whichever process first updates the endpoint with its information gains the lease and becomes the active of the two.
- The other becomes passive.
- It holds the lock for the lease duration specified using the leader elect lease duration option which is by default set to 15 seconds.
- The active process then renews the lease every 10 seconds which is the default value for the option leader elect renew deadline.
- Both the processes try to become the leader every two seconds set by the leader elect retry period option.
- That way if one process fails maybe because the first master crashes then the second process can acquire the log and become the leader.
- The scheduler follows a similar approach and has the same command line options. Next step at etcd.
- We discussed about etcd earlier in this course.
- It's a good idea to go through that again.
- Now just to quickly refresh your memory as we're going to discuss some more related topics to how etcd works in this lecture.
- With etcd there are two topologies that you can configure in Kubernetes.

![IMG_1752](https://github.com/user-attachments/assets/0f17579d-3efd-49b0-a362-5838cfcb0b5d)

- One is as it looks here and the same architecture that we have been following throughout this course where etcd is part of the Kubernetes master nodes.
- It's called as a stacked control plane nodes topology.
- This is easier to set up and easier to manage and requires fewer nodes.
- But if one node goes down both an etcd member and the control plane instances are lost and redundancy is compromised, the other is where etcd is 
  separated from the control plane nodes and run on its own set of servers.

![IMG_1753](https://github.com/user-attachments/assets/8070a2dc-b237-459f-a5ab-4fd15918bc39)

- This is a topology with external etcd servers.
- Compared to the previous topology, this is less risky as a failed control plane node does not impact the etcd cluster and the data it stores.
- However it is harder to set up and requires twice the number of servers for the external etcd nodes.
- So remember the API server is the only component that talks to the etcd server and if you look into the API service configuration options we have a set 
  of options specifying where the etcd server is.

![IMG_1754](https://github.com/user-attachments/assets/d738136a-d2ca-4af3-941a-3e1504fd6878)

- So regardless of the topology we use and wherever we configure ETCD servers whether on the same server or on a separate server, ultimately we need to 
  make sure that the API server is pointing to the right address of the etcd servers.
- Now remember etcd is a distributed system so the API server or any other component that wishes to talk to it can reach the etcd server at any of its 
  instances.
- You can read and write data through any of the available etcd server instances.
- This is why we specify a list of etcd servers in the kupe-apiserver configuration.
- In the next lecture we discuss more about how etcd servers work in a cluster setup and the best practices around the number of recommended nodes in a 
  cluster.
- So back to our design we had originally planned for a single master node in our cluster.
- Now with HA, we decided to configure multiple masters.
- We also mentioned about a load balancer for the API server so we will have that as well.
- So we now have a total of five nodes in our cluster.

## ETCD in HA
- In this lecture, we will talk about etcd in a high availability setup.
- So this is really a prerequisite lecture for the next lecture where we talk about configuring Kubernetes in a highly available mode.
- Well, one portion of that deals with configuring etcd in a HA mode.
- So in this lecture, we will discuss about etcd in HA mode. 
- So in the beginning of this course, we took a quick look at etcd. We will now recap real quick and more importantly, focus on the cluster of 
  configuration on etcd.
- So let's recap real quick and look at the number of nodes in the cluster, what raft protocol is, et cetera.

![IMG_1755](https://github.com/user-attachments/assets/30cf6fa5-5ba2-4053-9a65-ca307310d39b)

- So what is etcd? It's a distributed, reliable key value store that is simple, secure, and fast.
- So let's break it up.
- Traditionally, data was organized and stored in tables like this.
- For example, to store details about a number of individuals. A key value store stores information in the form of documents or pages.
- So each individual gets a document, and all information about that individual is stored within that file.
- These files can be in any format or structure, and changes to one file does not affect the others.
- In this case, the working individuals can have their files with salary fields.
- While you could store and retrieve simple key and values, when your data gets complex, you typically end up transacting in data formats like JSON or 
  YAML.
- So that's what etcd is and how you quickly get started with it.
- We also said that etcd is distributed. So what does that mean? and that is what we are going to focus in this lecture.

![IMG_1756](https://github.com/user-attachments/assets/872ccdcf-7045-46dc-ace9-e5a6ad1fe8b7)

- We had etcd on a single server, but it's a database and maybe storing critical data.
- So it is possible to have your data store across multiple servers.
- Now, you have three servers all running etcd and all maintaining an identical copy of the database.
- So if you lose one, you still have two copies of your data. Perfect.
- But how does it ensure the data on all the nodes are consistent?
- You can write to any instance and read your data from any instance. etcd ensures that the same consistent copy of the data is available on all 
  instances at the same time.
- So how does it do that? With reads, it's easy.

![IMG_1757](https://github.com/user-attachments/assets/3353cb6c-6f48-4b33-8371-6515dcad8641)

- Since the same data is available across all nodes, you can easily read it from any nodes.
- But that is not the case with writes.

![IMG_1758](https://github.com/user-attachments/assets/49efd934-2d15-4c99-9a47-cddfe886c763)

- What if two writes requests coming on two different instances? Which one goes through?
- For example, I have writes coming in for the name set to John on one end, with the name Joe on the other. Of course, we cannot have two different data
  on two different nodes.
- When I said etcd can write through any instance, I wasn't 100% right. etcd does not process the writes on each node.
- Instead, only one of the instances is responsible for processing the writes.

![IMG_1759](https://github.com/user-attachments/assets/1df54530-0189-4306-a824-97675dd3ab9c)

- Internally, the two nodes elects a leader among them. Of the total instances, one node becomes the leader and the other node becomes the followers.
- If the writes came in through the leader node, then the leader processes the write.
- The leader makes sure that the other nodes are sent a copy of the data.
- If the writes came in through any of the other follower nodes, then they forward the writes to the leader internally and then the leader processes the 
  writes.

![IMG_1761](https://github.com/user-attachments/assets/c492ffe4-3e54-4d04-a2b8-e58c55b53838)

- Again, when the writes are processed, the leader ensures that copies of the write are distributed to other instances in the cluster.
- Thus, a write is only considered complete if the leader gets consent from the other members in the cluster.
- So how do they elect the leader among themselves? And how do they ensure a write is propagated across all instances? etcd implements distributed 
  consensus using raft protocol.
- Let's see how that works in a three node cluster.
- When the cluster is set up, we have three nodes that do not have a leader elected.
- Raft algorithm uses random timers for initiating requests.
- For example, a random timer is kicked off on the three managers.
- The first one to finish the timer sends out a request to the other nodes requesting permission to be the leader.
- The other managers on receiving the request response with their vote, and the node assumes the leader role.
- Now that it is elected the leader, it sends out notification at regular intervals to other masters informing them that it is continuing to assume the 
  role of the leader.
- In case the other nodes do not receive a notification from the leader at some point in time, which could either be due to the leader going down or 
  losing network connectivity, the nodes initiate a reelection process among themselves, and a new leader is identified.
- Going back to our previous example where a write comes in, it is processed by the leader and is replicated to other nodes in the cluster.
- The write is considered to be complete only once it is replicated to the other instances in the cluster.
- We said that the etcd cluster is highly available.

![IMG_1762](https://github.com/user-attachments/assets/730ed9f9-dac3-4eb4-9604-f9e7b4db4e7b)

- So even if we lose a node, it should still function, Say for example, a new write comes in, but one of the node is not responding, and hence, the 
  leader is only able to write to two nodes in the cluster.
- Is the write considered to be complete? Does it wait for the third node to be up? Or does it fail?
- And write is considered to be complete if it can be written on the majority of the nodes in the cluster.
- For example, in this case of three nodes, the majority is two.
- So if the data can be written on two of the nodes, then the write is considered to be complete.
- If the third node was to come online, then the data is copied to that as well.
- So what is the majority?

![IMG_1764](https://github.com/user-attachments/assets/b0d6d74b-55a9-4a7b-bd53-dcfd5e8e3fda)

- Well, a more appropriate term to use would be quorum.
- Quorum is the minimum number of nodes that must be available for the cluster to function properly or make a successful write.
- In case of three, we know it's two.
- For any given number of nodes, quorum is the total number of nodes divided by 2 plus 1.
- So quorum of three nodes is 3 by 2, which is 1.5, plus 1 equals 2.5.
- If there is a .5, consider the whole number only. So that's 2.
- Similarly, quorum of five nodes is 3. So here is a table that shows the quorum of clusters of size one to seven.
- Quorum of three and five are what we calculated.
- Quorum of one is one itself.
- Meaning if you have a single node cluster, none of these really apply.
- If you lose that node, everything's gone.
- If you look at two and apply the same formula, the quorum is two itself.
- 2 by 2 is 1, and 1 plus 1 is 2.
- So even if you have two instances in the cluster, the majority is still two.
- If one fails, there's no quorum, so writes won't be processed.
- So having two instances is like having one instance.
- It doesn't offer you any real value as quorum cannot be met, which is why it is recommended to have a minimum of three instances in an etcd cluster.
- That way it offers a fault tolerance of at least one node.
- If you lose one, you can still have quorum and the cluster will continue to function.

![IMG_1765](https://github.com/user-attachments/assets/63655779-6bad-45f2-942b-ce8ae5245cbb)

- So the first column minus the second column gives you the fault tolerance, the number of nodes that you can afford to lose while keeping the cluster 
  alive.
- So we have one to seven nodes here.
- One and two are out of consideration.
- So from three to seven, what do we consider?
- As you can see, three and four have the same fault tolerance of one.
- Five and six have the same fault tolerance of two.

![IMG_1766](https://github.com/user-attachments/assets/f591aab5-a402-4a84-87b4-4077ae4974f0)

- When deciding on the number of master nodes, it is recommended to select an odd number, as highlighted in the table, three or five or seven.
- Say we have a six node cluster.
- Say, for example, due to a disruption in the network, it fails and causes the network to partition.

![IMG_1767](https://github.com/user-attachments/assets/bc3af713-0aa7-4f8b-9fc4-ae0201932745)

- We now have four nodes on one and two on the other.
- In this case, the group with four nodes have quorum and continues to operate normally.

![IMG_1768](https://github.com/user-attachments/assets/511dc7d8-c53b-41e7-8b39-1c3a977e99b9)

- However, if the network got partition in a different way resulting in nodes being distributed equally between the two, each group now has three nodes 
  only.
- But since we originally had six manager nodes, the quorum for the cluster to stay alive is four.
- But if you look at the groups here, neither of these groups have four managers to meet the quorum, so it results in a failed cluster.
- So with even number of nodes, there is possibility of the cluster failing during a network segmentation.

![IMG_1769](https://github.com/user-attachments/assets/ae012c5a-b112-4d55-9371-886e5f876c4f)

- In case we had odd number of managers originally, say seven, then after the network segmentation, we have four on one segmented network and three on 
  the other.
- And so our cluster still lives on the group with four managers, as it meets the quorum of four.
- No matter how the network segments, there are better chances for your cluster to stay alive in case of network segmentation with odd number of nodes.
- So an odd number of nodes is preferred over even number.
- Having five is preferred over six, and having more than five node is really not necessary, as five gives you enough fault tolerance.

![IMG_1770](https://github.com/user-attachments/assets/4530d72c-6558-4768-a578-32b1ae043e3f)

- To install etcd on a server, download the latest supported binary, extract it, create the required directory structure, copy over the certificate files 
  generated for etcd.
- We discussed how to generate these certificates in detail in the TLS certificate section.
- Then, configure the etcd service.

![IMG_1771](https://github.com/user-attachments/assets/bea2b60e-e0ab-446a-aa71-9a52fa41b086)

- What's important here is to note that the initial cluster option where we passing the peers information, that's how each etcd service knows that it is 
  part of a cluster and where its peers are.
- Once installed and configured, use the etcd cuddle utility to store and retrieve data.
- The etcd cuddle utility has two API versions, V2 and V3.

![IMG_1772](https://github.com/user-attachments/assets/8afe31c3-0e04-4776-9cae-7fc14f2406a8)

- So the commands work different in each version. Version 2 is default. However, we will use version 3.
- So set an environment variable, etcdcuddle_api, to three Otherwise, the below commands won't work.
- Run the etcd cuddle put command and specify the key as name and value as John.
- To retrieve data, run the etcd cuddle get command with the key name, and it returns the value John.
- To get all keys, run the etcd cuddle get keys only command.
- Going back to our design, how many nodes should our cluster have?

![IMG_1773](https://github.com/user-attachments/assets/bece093b-0d91-44f6-b5a4-9ef1311b5620)

- In an HA environment, as you can see, having one or two instances doesn't really make any sense, as losing one node in either case will leave you 
  without quorum and thus, render the cluster non-functional.
- Hence, the minimum required nodes in an HA setup is three.
- We also discussed why we prefer odd number of instances over even number.
- Having even number of instances can leave the cluster without quorum in certain network partition scenarios.
- So all the even number of nodes is out of scope.
- So we are left with three, five, and seven, or any odd number above that.
- Three is a good start, but if you prefer a higher level of fault tolerance, then five is better, But anything beyond that is just unnecessary.
- So considering your environment, the fault tolerance requirements, and the cost that you can bear, you should be able to choose one number from this 
  list.
- In our case, we go with three. So how does our design look now?
- With HA, the minimum required number of nodes for fault tolerance is three.
- Now, while it would be great to have three master nodes, we are limited by our capacity of our laptop, so we will just go with two.
- But if you're deploying the setup in another environment and have sufficient capacity, feel free to go with three.
- We also chose to go with the stacked topology where we will have the etcd servers on the master nodes itself.

## Setup Kubeadm
- In this lecture, we will look at the kubeadm tool which can be used to bootstrap a Kubernetes cluster.
- The kubeadm tool helps us set up a multi-node cluster using Kubernetes best practices.
- As we discussed, the Kubernetes cluster consists of various components including the kube-apiserver, etcd, the controllers, et cetera.
- We've seen some of the requirements around security and certifications to enable communication between all of the components.
- Installing all of these various components individually across different nodes and modifying all of the necessary configuration files to make sure all 
  the components point to each other and setting up certificates to make it work is a tedious task.
- The kubeadm tool helps us by taking care of all of these tasks.
- Let's go through the steps to set up a Kubernetes cluster using the kubeadm tool at a high level.

![IMG_1788](https://github.com/user-attachments/assets/78791bf2-5e49-4cdc-9884-72a0ebc4376d)

- First, you need to have multiple systems or VMs provisioned. So we're gonna need a couple of nodes for our Kubernetes cluster.
- These can be once again physical or virtual machines and in the next video, in the demo,
- we'll actually go over how to set this up on your laptop and you'll see that it's gonna be actually very easy.
- Once all of the nodes are provisioned, you're going to have to designate one as the master and the rest as worker nodes.
- The next step after that is to install a container runtime on the hosts.
- So we will specifically be using containerd and so we're going to install containerd on all of the nodes.
- After that, we'll have to install the kubeadm tool on all the nodes.
- So the kubeadm tool helps us bootstrap the Kubernetes solution by installing all of the necessary components on the right nodes in the right order.
- Following that, we have to then initialize the master server.
- So during this process, all of the required components are installed and configured on the master server.
- Then once the master server has been initialized,but prior to joining the worker nodes to the cluster, you must ensure that the network prerequisites 
  are met.
- So normal network connectivity is not enough for this.
- Kubernetes requires a special networking solution between the master and worker nodes called the POD Network.
- And so once the POD Network is set up, we are all set to go on having the worker nodes join the master node.
- And once they've joined the master node, we can then move on to deploying our application onto the Kubernetes environment.
- We will now see a demo of setting up a Kubernetes cluster using the kubeadm tool on our local environment.

***
# Troubleshooting
## Application failure
- Throughout this course, we have actually worked on a number of troubleshooting exercises with respect to the topic we were going through at that point 
  in time.
- So a lot of troubleshooting is already covered. We will go through an overview of troubleshooting techniques and procedures and work on some more 
  practice tests in this section.
- We start with application failures.
- Let's take a look at a two-tier application that has a web and a database server.
- The database pod hosts a database application and serves the web servers through a database service.
- The web server is hosted on a web pod and serves users through the web service.
- It's good to write down or draw a map or chart of how your application is configured before you start.
- Depending on how much you know about the failure, you may choose to start from either end of this map.
- But remember to check every object and link in this map until you find the root cause of the issue.
- Say, in our case, users report some issue with accessing the application.

![IMG_1808](https://github.com/user-attachments/assets/121da0d2-4205-4f13-81ce-411e95125d99)

- First, we start with the application front end.
- Use standard ways of testing if your application is accessible.

![IMG_1809](https://github.com/user-attachments/assets/43b8f668-7c8d-4b94-971f-c4534b6ef76d)

- If it's a web application, check if the web server is accessible on the IP of the node port using cURL.
- Next, check the service. Has it discovered endpoints for the web pod?
- In this case, it did, but if it did not, then you might want to check the service to pod discovery. 
- Compare the selectors configured on the service to the ones on the pod.
- Make sure that they match. 

![IMG_1810](https://github.com/user-attachments/assets/df4fe625-36ed-44a2-aae1-e27130f096b7)

- Next, check the pod itself and make sure it is in a running state.
- The status of the pod as well as the number of restarts can give you an idea of whether the application on the pod is running or is getting restarted.
- Check the events related to the pod using the described command.
- Check the logs of the application using the logs command.
- If the pod is restarting due to a failure, then the logs in the current version of the pod that's running the current version of the container
  may not reflect why it failed the last time.

![IMG_1811](https://github.com/user-attachments/assets/c581d1d2-1103-4332-a65f-a7125c426927)

- So you either have to watch these logs using the dash F option and wait for the application to fail again, or use the previous option to view the logs
  of a previous pod.
- Next, check the status of the DB service as before and finally, check the DB pod itself.
- Check the logs of the DB pod and look for any errors in the database.
- There are some more tips documented in the Kubernetes documentation page for troubleshooting applications.
- This will help in upcoming practice test as well as in the exam.

## Controlplane Failure
- In this lecture, we will see different ways of troubleshooting control plane failures.

![IMG_1813](https://github.com/user-attachments/assets/5d7458aa-1abb-4976-b799-0228addcbf69)

- We start by checking the status of the nodes in the cluster, see if they're all healthy.
- Then check the status of the pods running on the cluster.

![IMG_1814](https://github.com/user-attachments/assets/6f86e805-bacb-4d6a-9bb5-58b1aeb61f1b)

- If we had control plane components deployed as pods in case of a cluster deployed with the Kubeadm tool then we can check to make sure that the pods in 
  the cube system name space are running.
- Or else if the control plane components are deployed as services as in our case.

![IMG_1815](https://github.com/user-attachments/assets/9265a8eb-ee0e-44c2-b17e-6f2a840e918a)

- Then check the status of the services such as the kube APA server, the controller manager and scheduler on the master nodes and the kubelet and the 
  kube proxy service on the worker notes.

![IMG_1818](https://github.com/user-attachments/assets/511b897e-c294-4068-92c3-e353a6067fd4)

- Next, check the logs of the control plane components.
- Again, in case of Kubeadm, use the cube control logs command to view the logs of pods hosting the control plane components.
- In case of services configured natively on the master nodes, view the service logs using the hosts logging solution.

![IMG_1819](https://github.com/user-attachments/assets/28a1a2c6-49cf-4e8b-b17e-ca571d8796db)

- In our case, we could use the journal control utility to view the kube API server's logs.
- This should be a good start.
- For more tips, refer to the Kubernetes documentation page for troubleshooting clusters.
- This will help in the upcoming practice test as well as in the exam.

## Worker node failure
- we'll see different ways of troubleshooting worker node failures.
- Again, we start by checking the status of the nodes in the cluster.
- Are they reported as ready or not ready? If they're reported as not ready, check details about the nodes using the kube control describe node command.

- Each node has a set of conditions that can point us in a direction as to why a node might have failed.
- Depending on the status, they are either set to true or false or unknown.
- When the node is out of disc space, the out of disc flag is set to true.
- When a node is out of memory, the memory pressure flag is set to true.
- When the disc capacity is low, the disc pressure flag is set to true.
- Similarly, when there are too many processes, the PID pressure flag is set to true.
- And finally, if the node as a whole is healthy, the ready flag is set to true.
- When a worker node stops communicating with the master, maybe due to a crash, these statuses are set to unknown.
- This can indicate a possible loss of a node. Check the last heartbeat time field to find out the time when the node might have crashed.
- In such cases, proceed to checking the status of the node itself.
- If the node is online at all or is crashed.
- If it's crashed, bring it back up. Check for possible CPU memory and disc space on the nodes.
- Check the status of the kubelet.
- Check the kubelet logs for possible issues.
- Check the kubelet certificates.
- Ensure they're not expired, and they're part of the right group, and that the certificates are issued by the right CA.
- Well, that's it for this lecture.
- Head over to the practice test and practice fixing broken clusters.