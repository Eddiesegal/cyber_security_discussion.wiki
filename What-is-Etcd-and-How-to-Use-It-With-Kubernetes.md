# What is Etcd and How to Use It With Kubernetes
![Image Source: Pixabay](https://cdn.pixabay.com/photo/2016/04/04/14/12/monitor-1307227_1280.jpg)
Image Source: [Pixabay](https://cdn.pixabay.com/photo/2016/04/04/14/12/monitor-1307227_1280.jpg)

Kubernetes is widely used by businesses and organizations to run their workloads on-premises or in the cloud. Kubernetes is an open-source container-orchestration solution. A container is a standalone, executable package of software, and it serves as a basic component of a cloud-native application. In this article, I'll explain how to manage a Kubernetes database.
## What Is Etcd?
Etcd is an open-source distributed [key-value database](https://www.aerospike.com/what-is-a-key-value-store/), also known as a key-value store. It is managed by the cloud native computing foundation ([CNCF](https://www.cncf.io/)). Etcd is designed to securely store data across a computer cluster. Etcd is a reliable key-value database that is widely used.

**What is a key-value database?**
Key-value databases use the basic `get`, `put` and `delete` commands to manage data. These commands are used to save, retrieve and update data. In a key-value database, the data is read from memory through a direct request to a memory or disk object. 

This is a simple data manipulation model. The simplicity of this database model makes it efficient, flexible, easy to use, scalable, and fast.
 
The size of a key-value database can be easily expanded since this database is designed to store data on more than one node. It also can be configured to support backup, replication, and auto-recovery functions.

All those features make key-value databases suitable for any system that requires a constant stream of low latency read and write operations.

**Typical use cases of key-value database include:**
* High scale session management
* Storing profiles of web-site users, browsing history and preferences
* Storing information for a retailer website product recommendations system
* Cache for an application with data that is heavily accessed

**Etcd features**
Etcd is a distributed key-value database that is designed to work in a multi-node cluster. Its features include:
* The entire database is fully replicated at every node of the cluster. Each node is fully synchronized with the rest of the nodes.
* Etcd is designed to make the database highly available. In case of a failure with one of the cluster nodes, database availability will not be impacted.
* Etcd read operations are consistent. The most updated data is always returned.
* Etcd has a simple set of commands.
* Etcd keeps the data secured. Its security features include automatic TLS and client certificate authentication.
* Etcd has a fast write rate. It can reach 10,000 write operations per second.
* Etcd has a reliable database distribution method, that is based on the [Raft consensus algorithm](https://raft.github.io/).
* Etcd works on a variety of operating systems including CoreOS, OS X, Linux, and BSD.
* Etcd is written in Go, which is an open-source programming language.
* To manipulate an Etcd cluster, a command-line interface tool written in Go is available, called Etcdctl. 

**Etcd and computer clusters**
A computer cluster is built from a collection of machines with the ability to run any workload at any given time. In order for a cluster to perform at high efficiency, it needs to distribute workloads appropriately across all machines in the cluster. A distributed system needs a reliable coordination mechanism. With Etcd you can easily manage cluster coordination and state management.  

## How to Use Etcd With Kubernetes
Kubernetes can be viewed as a set of processes running on several machines, or as a computer cluster. Kubernetes processes have a range of functions, including:
* Monitoring all machines in the cluster.
* Scheduling pods (a collection of containers) to run on a machine in the Kubernetes cluster (worker node).
* Running a pod on the worker node.
* Handling API requests from kubectl, the command-line interface for running commands against Kubernetes clusters.

All these Kubernetes processes functions need a mechanism to store and manage their data, configuration data, state, and its metadata. Kubernetes is a distributed system, and its database needs to be distributed too. A distributed database is needed to store the information coming from all Kubernetes processes in a reliable and consistent way. Etcd is a perfect candidate for this task.

Kubernetes is based on Etcd for all its key-value database operations. Etcd enables any of the nodes in the Kubernetes cluster to read and write data. You can use [Etcd with Kubernetes ](https://platform9.com/blog/kubernetes-in-production-operating-etcd-with-etcdadm/) in the same way a database is used by any distributed application. The configuration of the Kubernetes cluster is stored in Etcd.

The Etcd watch feature is very useful to Kubernetes. This Etcd feature makes it easy to monitor the changes in data stored inside it. This is used by Kubernetes control loops. Kubernetes is working by saving in Etcd the desired state and the actual state of each process. The control loop compares between the two constantly. By using Etcd watch feature, the control loop knows when the states have changed, and will make changes to reconcile them.

Race conditions and networking are ranked among the most complex issues you can encounter when running a distributed database. Etcd seamlessly manages all these kinds of issues for Kubernetes. 
## Wrap Up
Etcd is a great database for Kubernetes, and can serve you as the control center of a Kubernetes cluster. Etcd provides a reliable key-value database for cluster coordination and management. It stores the critical operational data of the Kubernetes cluster, including the statuses of all its running workloads.


