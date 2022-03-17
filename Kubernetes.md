
**Infrastructure**

![image](https://user-images.githubusercontent.com/6780727/119833117-75b94e00-bf1c-11eb-8446-19903ab310aa.png)


* On Master Server

> **1. ECTD**

   It is an open-source key-value data store developed by CoreOS team and can be accessed by all nodes in the cluster. Kubernetes uses "Etcd" to store configuration data of the cluster to represent the overall state of the cluster anytime.
   
> **2. Kube Scheduler**

 It helps to schedule the pods on various nodes based on resource utilization and decides where to deploy which service. The scheduler has the information regarding the resources available to the members as well as the one which is left for configuring the service to run.

> **3. Controler Manager**

It runs a number of distinct controller processes in the background to regulate the shared state of the cluster and perform a routine task. When there is any change in the service, the controller spots the change and starts working towards the new desired state.

   * Node Controller
   
   It is responsible to check the node status in every 5 sec
   
   * Replication Controller
   
   It is responsible to check and monitor replication sets, Replication controller is now replaced with replica set.


> **4. Kube API Server**

The API server is the central management entity that receives REST requests for modifications, serving as a front-end to control cluster. Moreover, this is the only thing that communicates with Etcd cluster, making sure that data is stored in Etcd.

* On Worker Node

> **5. Kubelet**

Kubelet ensures that all containers in the node are running and are in a healthy state. Kubelet monitors the state of a pod if it is not in the desired state. If a node fails,  a replication controller observes this change and launches pods on another healthy pod.

> **6. Kube Proxy**
It acts as a network proxy and a load balancer. Additionally, it forwards the request to the correct pods across isolated networks in a cluster.

***

> **7. YAML File**

Yaml main parts   

![image](https://user-images.githubusercontent.com/6780727/123506113-3186ae00-d680-11eb-8f4f-87eb8fd4e572.png)

apiversion & kind

![image](https://user-images.githubusercontent.com/6780727/123506424-bde5a080-d681-11eb-929f-c071716cddc3.png)

***

> **Basic Commands**

`$ kubectl create -f <filename.yaml>` : To create the resource using the file

`$ kubectl apply -f <filename.yaml>` : To update the resource deployment

`$ kubectl get pods`

`$ kubectl describe pod <podID/Name` : To get the ful details about pod 

`$ kubectl get pod <podID/Name> -o wide` : To get the pod detils as wide output

`$ kubectl delete pod webapp` : To Delete the pod

`$ kubectl run nginx --image nginx` : To simply run a pod into cluster

`$ kubectl run mynginxpod --image=nginx --dry-run=client -o yaml > nginx.yaml` : To create simple yaml file with nginx

`$ kubectl edit pod <podnam>` : To edit the pod lively

> _**Replicaset**_

`$ kubectl get replicaset` : To list the replicaset

`$ kubectl delete replicaset <replicaset name>` : 

`$ kubectl replace -f <filename.ymal>` : To update or replace the replicaset (It wont change the existing ymal file value)

`$ kubectl scale -replicas=6 <file.yaml>` : To scale up the replicaset (It wont change the existing ymal file value)



Read it : [Kubernetes-Deployment](https://wkrzywiec.medium.com/deployment-of-multiple-apps-on-kubernetes-cluster-walkthrough-e05d37ed63d1)












**_______________________________________________________________________________________________________________________________________**


Selectors & Labels 

Labes are identification for the resource, and selectors will help to choose the right labelad resource







