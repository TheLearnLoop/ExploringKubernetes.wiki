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
