# Kubernetes
### Explain Kubernetes Architecture ?
[Kubernetes ](https://medium.com/@nidhiashtikar/kubernetes-architecture-2613ac59e893)is based on a master-slave module.> 

The worker module consists of 4 components:

* **API Server**: This is a primary manager responsible for exposing the Kubernetes API, which allows users to interact with the cluster. It also provides Authentication.
* **Scheduler**: Decision-making for deploying pods within the cluster. Which pod will schedule on which node.
* **Controller Manager**: Control and Manage cluster, Ensure the desired state matches the actual state.
* **ETCD**: It's a database that stores configuration date, state, and metadata.

The Worker module consists of 3 components:

* **Kubelet**: It is responsible for ensuring that containers are running in a Pod.
*** Container Runtime**: Software responsible for running containers.
* K**ube-proxy**: Maintains network rules on nodes.
* **Pods**: The smallest deployable units of computing that can be created and managed in Kubernetes.

<img width="875" height="467" alt="image" src="https://github.com/user-attachments/assets/8f92ceb0-13db-4313-89a4-05de09b8cf53" />
***
