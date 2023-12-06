Bare metal:

Bare metal refers to a physical computer, more specifically a server, that has one, and only one, operating system.

VM:

A virtual machine (VM) is a computer and its operating system that is not bound to a particular piece of hardware. 
VMs rely on virtualization to carve a single physical computer into multiple virtual computers. 
That separation allows organizations and infrastructure providers to easily create and destroy VMs without impacting the underlying hardware.

Node:

A Node is a distinct unit of compute (memory, CPU, network) that you can assign to a cluster.
In Cloud computing, a node can be a physical computer, a virtual computer, referred to as a VM, or even a container.

Cluster:

A cluster is a group of computers or applications that work together towards a common goal.
A Kubernetes cluster is a set of services (or workloads) that run in their own containers, usually on different machines. The collection of all these containerized services, connected over a network, represents a cluster.

Containers:

Before containers were available, separate machines were necessary to run applications. 
Each machine would require its own operating system, which takes CPU, memory, and disk space, all for an individual application to function. Additionally, the maintenance, upgrade, and startup of an operating system was an additional overhead.
Containers share the same operating system and its machine resources, spreading the operating system’s resource overhead and creating efficient use of the physical machine. 
This capability is only possible because containers are typically limited from being able to interact with each other. 
This allows many more applications to be run on the same physical machine.
A container is a running process with resource and capability constraints managed by a computer’s operating system. 
The files available to the container process are packaged as a container image. 

Kubernetes:

Kubernetes **schedules Containers across Nodes in a Cluster**, to run containerized applications.

Kubernetes also known as K8s is an open-source container orchestrator that automates the lifecycle of containerized applications on modern infrastructures.


[Cloud Native](https://github.com/TheLearnLoop/ExploringKubernetes/wiki/Cloud-Native)
