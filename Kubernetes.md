# Kubernetes Road map

![image](https://github.com/mahesh1lk/Learnings/assets/93323505/0a76d610-345b-4ad4-871c-ed3e959d90d7)

## What is Kubernetes 
Kubernetes is a open source container orchestration tool which helps you to manage containerize applications in different deployment environments.(Cloud/Virtual/physical)

## Why Kubernetes?
Due to trend from Monolith to Microservices, Increased usage of containers. So increased the demand for a proper way to managing these thousands of containers. 

## What features do container orchestration tools offer?
* High availability or No Downtime.
* Scalability or high performance.  
* Disaster Recovery or Back up and restore

## Kubernetes Architecture
![image](https://github.com/mahesh1lk/Learnings/assets/93323505/d65c6e92-7f95-4878-b30e-fb4e911aabae)

### Master Node
![image](https://github.com/mahesh1lk/Learnings/assets/93323505/3cc5c828-bde4-43cd-97e3-0a077c26786b)

### API Server: 
Which is a container and entry point to the Kubernetes cluster. 
### Controller Manager: 
Which is a container and Keep track of what happening in the cluster. Ex: Container status and whether its need to be restarted.
### Scheduler: 
Which is a container and Scheduling workload for each node by evaluating the availability of the sever resources.
### etcd : 
Current status of the Kubernetes cluster also a Backup Store.

### virtual Network
![image](https://github.com/mahesh1lk/Learnings/assets/93323505/9c9019b1-d0ca-4f0b-ba39-e67f21442770)

Master node and the other nodes communicate between them using the virtual network.
## Pods

![image](https://github.com/mahesh1lk/Learnings/assets/93323505/7dbc00b1-c0da-4c27-9e54-d0cff41fd36c)

Pods are the smallest unit user can interact with in Kubernetes.

Each worker nodes can have multiple pods and inside the pods can have multiple containers. Usually per application have one pod, but may have multiple containers if main application needs helper containers.

Each pod has a own IP address. 

If container stopped or dies in side the pod, It will automatically restarted.

Pod also can die, But its automatically created. 

## Service

![image](https://github.com/mahesh1lk/Learnings/assets/93323505/62e9e5e0-fea3-4cab-b704-49b642ada9c5)

Service is in behind each pod and maintain Permeant IP addresses for each pod and also maintaining the Load balance. So if Pod can die and re-created, Same IP address assigned to the each POD.
