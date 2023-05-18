### Installation of Minikube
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
3. 