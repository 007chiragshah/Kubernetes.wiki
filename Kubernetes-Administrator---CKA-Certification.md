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
- So you can run almost all docker commands that interact with containers like this So some examples are, instead of running the docker run command to 
  create a container, to run a container you could just use the nerdctl run command.
- And similarly, let's say you want to use some options for port mappings or exposing ports with the -p option for the docker run command, you could do 
  the same with nerdctl,

simply replace docker with nerdctl.

So that's pretty easy and straightforward.

So now that we have talked about CTR and the nerdctl tool,

it's important to talk about another command line utility

known as C-R-I-C-T-L or crictl.

So earlier we talked about the container runtime interface,

or CRI, which is a single interface used to

connect CRI-compatible container runtimes,

like containerd, rkt, and others.

So the crictl is a command line utility

that is used to interact with the CRI-compatible

container runtimes.