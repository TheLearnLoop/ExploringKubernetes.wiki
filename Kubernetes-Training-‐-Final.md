- Monolithic Applications have all components tightly coupled and almost impossible to separate. 
- They mostly run as a single process and hence it is almost impossible to scale components individually.
- A downtime is needed while patching, upgrading or migrating such applications.

- Microservices are loosely coupled and each performing a specific business function.
- Microservices-based architecture is aligned with Service-Oriented Architecture (SOA) principles, where complex applications are composed of small independent processes which communicate with each other through Application Programming Interfaces (APIs) over a network. 
- Although the distributed nature of microservices adds complexity to the architecture, one of the greatest benefits of microservices is scalability. With the overall application becoming modular, each microservice can be scaled individually, either manually or automated through demand-based autoscaling.
- Seamless upgrades and patching processes are other benefits of microservices architecture.

- Containers promised consistent software environments for developers, testers, all the way from Development to Production.
- Containers are best suited to deliver microservices by providing portable, isolated virtual environments for applications to run without interference from other running applications.
- Container images allow us to confine the application code, its runtime, and all of its dependencies in a pre-defined format.
- The container runtimes like runC, containerd, or cri-o can use pre-packaged images as a source to create and run one or more containers. 
- These runtimes are capable of running containers on a single host, however, in practice, we would like to have a fault-tolerant and scalable solution, achieved by building a single controller/management unit, a collection of multiple hosts connected together. This controller/management unit is generally referred to as a container orchestrator.

- Microservices are lightweight applications written in various modern programming languages, with specific dependencies, libraries and environmental requirements. To ensure that an application has everything it needs to run successfully it is packaged together with its dependencies.
- Containers encapsulate microservices and their dependencies but do not run them directly. Containers run container images.
- A container image bundles the application along with its runtime, libraries, and dependencies, and it represents the source of a container deployed to offer an isolated executable environment for the application. 
- Container orchestrators are tools which group systems together to form clusters where containers' deployment and management is automated at scale

- few different container orchestration tools and services available today:

[Amazon Elastic Container Service](https://aws.amazon.com/ecs/)
Amazon Elastic Container Service (ECS) is a hosted service provided by [Amazon Web Services](https://aws.amazon.com/) (AWS) to run containers at scale on its infrastructure.
[Azure Container Instances](https://azure.microsoft.com/en-us/products/container-instances/#overview)
Azure Container Instance (ACI) is a basic container orchestration service provided by [Microsoft Azure](https://azure.microsoft.com/en-us/).
[Azure Service Fabric](https://azure.microsoft.com/en-us/products/service-fabric/)
Azure Service Fabric is an open source container orchestrator provided by [Microsoft Azure](https://azure.microsoft.com/en-us/).
[Kubernetes](https://kubernetes.io/)
Kubernetes is an open source orchestration tool, originally started by Google, today part of the [Cloud Native Computing Foundation](https://www.cncf.io/) (CNCF) project.
[Marathon](https://mesosphere.github.io/marathon/)
Marathon is a framework to run containers at scale on [Apache Mesos](https://mesos.apache.org/) and [DC/OS](https://dcos.io/).
[Nomad](https://www.nomadproject.io/)
Nomad is the container and workload orchestrator provided by [HashiCorp](https://www.hashicorp.com/).
[Docker Swarm](https://docs.docker.com/engine/swarm/)
Docker Swarm is a container orchestrator provided by [Docker, Inc](https://www.docker.com/). It is part of [Docker Engine](https://docs.docker.com/engine/).

- Most container orchestrators can be deployed on the infrastructure of our choice - on bare metal, Virtual Machines, on-premises, on public and hybrid clouds. 
- there is the managed container orchestration as-a-Service, more specifically the managed Kubernetes as-a-Service solution, offered and hosted by the major cloud providers, such as [Amazon Elastic Kubernetes Service](https://aws.amazon.com/eks/) (Amazon EKS), [Azure Kubernetes Service](https://azure.microsoft.com/en-us/products/kubernetes-service/#overview) (AKS), [DigitalOcean Kubernetes](https://www.digitalocean.com/products/kubernetes), [Google Kubernetes Engine](https://cloud.google.com/kubernetes-engine/) (GKE), [IBM Cloud Kubernetes Service](https://www.ibm.com/cloud/kubernetes-service), [Oracle Container Engine for Kubernetes](https://www.oracle.com/cloud/cloud-native/container-engine-kubernetes/), or [VMware Tanzu Kubernetes Grid](https://tanzu.vmware.com/kubernetes-grid).


- According to the [Kubernetes website](https://kubernetes.io/),
"Kubernetes is an open-source system for automating deployment, scaling, and management of containerized applications".
- Kubernetes is also referred to as k8s (pronounced Kate's), as there are 8 characters between k and s.
- Kubernetes was started by Google and, with its v1.0 release in July 2015, Google donated it to the [Cloud Native Computing Foundation](https://www.cncf.io/) (CNCF), one of the largest sub-foundations of the [Linux Foundation](https://www.linuxfoundation.org/).
- New Kubernetes versions are released in 4 month cycles. 
- The Kubernetes project maintains release branches for the most recent three minor releases (1.28, 1.27, 1.26).
- Kubernetes versions are expressed as x.y.z, where x is the major version, y is the minor version, and z is the patch version,
- Latest Release:1.28.4 (released: 2023-11-14)


- Kubernetes offers a very rich set of features for container orchestration. Some of its fully supported features are:

Automatic bin packing
Kubernetes automatically schedules containers based on resource needs and constraints, to maximize utilization without sacrificing availability.
Designed for extensibility
A Kubernetes cluster can be extended with new custom features without modifying the upstream source code.
Self-healing
Kubernetes automatically replaces and reschedules containers from failed nodes. It terminates and then restarts containers that become unresponsive to health checks, based on existing rules/policy. It also prevents traffic from being routed to unresponsive containers.
Horizontal scaling
With Kubernetes applications are scaled manually or automatically based on CPU or custom metrics utilization.
Service discovery and load balancing
Containers receive IP addresses from Kubernetes, while it assigns a single Domain Name System (DNS) name to a set of containers to aid in load-balancing requests across the containers of the set.
Additional fully supported Kubernetes features are:
Automated rollouts and rollbacks
Kubernetes seamlessly rolls out and rolls back application updates and configuration changes, constantly monitoring the application's health to prevent any downtime.
Secret and configuration management
Kubernetes manages sensitive data and configuration details for an application separately from the container image, in order to avoid a rebuild of the respective image. Secrets consist of sensitive/confidential information passed to the application without revealing the sensitive content to the stack configuration, like on GitHub.
Storage orchestration
Kubernetes automatically mounts software-defined storage (SDS) solutions to containers from local storage, external cloud providers, distributed storage, or network storage systems.
Batch execution
Kubernetes supports batch execution, long-running jobs, and replaces failed containers.
IPv4/IPv6 dual-stack
Kubernetes supports both IPv4 and IPv6 addresses.


- The [Cloud Native Computing Foundation](https://www.cncf.io/) (CNCF) is one of the largest sub-projects hosted by the [Linux Foundation](https://www.linuxfoundation.org/). CNCF aims to accelerate the adoption of containers, microservices, and cloud-native applications.
- Projects within CNCF are categorized based on their maturity levels: Sandbox, Incubating, and Graduated. 
- The projects under CNCF cover the entire lifecycle of a cloud-native application, from its execution using container runtimes, to its monitoring and logging.

- we will explore the Kubernetes architecture, the components of a control plane node, the role of the worker nodes, the cluster state management with etcd and the network setup requirements. We will also learn about the Container Network Interface (CNI), as Kubernetes' network specification.

![image](https://github.com/TheLearnLoop/ExploringKubernetes/assets/112457645/4da9da06-c63a-4c6e-b886-53ea61e0c5dc)

