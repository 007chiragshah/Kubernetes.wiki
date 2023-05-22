## Kubernetes installation

### Installation of Minikube single node kubernetes cluster
1. curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
2. sudo install minikube-linux-amd64 /usr/local/bin/minikube

- If your docker is not running without sudo then perform below steps:

4. sudo groupadd docker   #To create the docker group and add your user:
5. sudo usermod -aG docker $USER   #Add your user to the docker group.
6. newgrp docker   #to activate the changes to groups
7. docker run hello-world   #Verify that you can run docker commands without sudo
8. minikube start  #Start your cluster. run without root If minikube fails to start, see the (https://minikube.sigs.k8s.io/docs/drivers/) for 
                   help setting up a compatible container or virtual-machine manager.

### Now we can run different commands and check 
1. kubectl get pods    -- To check how many pods are created, to perform any actions on kubernetes we need to use kubectlmi
2. minikube ip  -- To check the IP of minikube which we have created as above
3. minkube ssh  -- To take ssh of minikube
4. minikuber dashboard  -- To see the service in a dashboard view


### Installation 3 Node kubernetes cluster
- Pre-requisite:
- All the 3 machines should be in same network.
- System should have at least 2 CPU
- Turn off the swap memory by command: 'swapoff -a' this will off the memory temporary so to do this for permanently go to the file 
  /etc/fstab and comment the swap line. 
- Check in kubernetes release that which docker version kubernetes supporting and then install the docker accordingly.
- When we setup the kubernetes cluster there are many tools like kevops or kubeadmin etc.
- So in our case we will use the kubeadmin.
- use this link to install - https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/
- Now to create the cluster run command: kubeadm init --pod-network-cidr=10.244.0.0/16
- Once it done we will get 3 commands which we need to run
- Run the command: kubectl get nodes

