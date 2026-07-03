## Overview

A Load Balanced Architecture is designed to distribute incoming user traffic across multiple web servers instead of relying on a single server. This improves application performance, scalability, and reliability by preventing any one server from becoming overloaded.

In this architecture, a load balancer acts as the entry point for all client requests. It receives incoming traffic and distributes requests among available web servers using a load balancing algorithm such as Round Robin, Least Connections, IP hashing, or Weighted Routing. The web servers process the requests and interact with the database when application data is required.

This architecture is commonly used as the first step toward building scalable and highly available web applications.

## Load Balancer

A load balancer is a networking device or software application that distributes and balances the incoming traffic among the servers to provide high availability, efficient utilization of servers and high performance. When users attempt to access a website or application, their requests go directly to the load balancer rather than the backend servers. The load balancer receives these requests and routes them to an available, healthy server based on a predefined routing rule. It then sends the server's response back to the user seamlessly. High availability, Failover, and scalibility are the main benefits of using load balancer.

Some of the common algorithms are Round Robin, Least Weighted, IP hashing, Geographical Algorithm. Application Load Balancer, Network Load balancer and Global Server Load Balancer are types of load balancer. 

## Servers

Server layer contains several servers that process the incoming user requests. Servers are responsible for executing business logic, processing API requests, communicating with the database, and sending back the response to the user.

## Database Layer

The Database Layer stores and manages application data. It allows you to store, retrieve, update, delete as well as maintain integrity and consistency of your data. eg: MySQL, PostgresSQL, DynamoDB, MongoDB

## Flow

When a user accesses the application, the client sends an HTTP request to the load balancer, which acts as the single entry point to the system. Instead of allowing every request to reach a single web server, the load balancer distributes incoming traffic across multiple available web servers using a load balancing algorithm such as Round Robin or Least Connections. This ensures that no individual server becomes overloaded while improving the overall responsiveness of the application.

Before forwarding any client requests, the load balancer continuously performs health checks on each web server at regular intervals. These health checks typically involve sending lightweight HTTP requests (for example, to a /health endpoint) to verify that the server is operational and capable of processing requests. If a server responds successfully with a healthy status code, it remains in the pool of available servers. However, if a server fails to respond, returns repeated error codes, or exceeds a configured timeout, the load balancer automatically marks it as unhealthy and temporarily removes it from the rotation.

Once a healthy server has been selected, the client’s request is forwarded to that server. The web server processes the request by executing the necessary business logic. If application data is required, the server communicates directly with the database to retrieve or update the requested information. After processing is complete, the server generates an HTTP response and sends it back to the client through the load balancer.

Meanwhile, the load balancer continues monitoring all registered web servers in the background. If an unhealthy server recovers and begins responding successfully to subsequent health checks, the load balancer automatically adds it back into the pool of available servers. This automatic detection and recovery mechanism helps maintain service availability without requiring manual intervention.

By combining intelligent traffic distribution with continuous health monitoring, a load-balanced architecture improves application scalability, fault tolerance, and reliability. Users are generally unaware of individual server failures because requests are automatically redirected to healthy servers, allowing the application to remain available even when one or more servers experience problems.

## Limitations

As applications continue to grow in popularity, a basic load-balanced architecture may no longer provide sufficient availability or fault tolerance. Although distributing traffic across multiple web servers improves scalability, the architecture still contains critical single points of failure, such as a single load balancer and a single database instance. If either component becomes unavailable, the entire application can experience downtime.

To address these limitations, the architecture evolves into an Advanced High Availability Load Balanced Architecture. This design introduces redundancy at every critical layer of the system, ensuring that application services remain available even when individual components fail. Multiple load balancers, auto-scaling web servers, replicated cache servers, and replicated databases work together to provide high availability, improved performance, and better resilience against hardware failures or unexpected traffic spikes.

This architecture forms the foundation of many modern cloud-native applications and enterprise systems.

## Architecture Workflow

When a user accesses the application by entering its domain name (for example, www.example.com) into a web browser or mobile application, the request is first sent to the Domain Name System (DNS). The DNS acts as the Internet’s directory service by translating the human-readable domain name into the IP address of the application’s entry point. In a highly available architecture, the DNS can also perform basic traffic management by directing users to a healthy load balancer or the closest available region, depending on the configured routing policy. This ensures that users are always connected to an available entry point, even if one load balancer or region becomes unavailable.

After the DNS resolves the domain name, the request is forwarded to one of the available Load Balancers. Unlike the basic load-balanced architecture, which relies on a single load balancer, the advanced architecture deploys multiple load balancers to eliminate a critical single point of failure. These load balancers continuously monitor one another and perform health checks on the backend application servers. If one load balancer becomes unavailable, incoming traffic is automatically redirected to another healthy load balancer without requiring user intervention. This significantly improves system availability and resilience.

Once a healthy load balancer receives the request, it selects one of the available Web Servers based on a load-balancing algorithm such as Round Robin, Least Connections, or Weighted Routing. Each web server runs an identical copy of the application and is capable of independently processing client requests. Because requests are distributed across multiple servers, the workload is shared evenly, preventing individual servers from becoming overloaded. If application demand increases, additional web servers can be automatically launched through an Auto Scaling Group, allowing the system to scale horizontally without interrupting service.

Before retrieving information from the database, the selected web server first checks the Cache Layer. The cache stores frequently requested data in memory, allowing the application to return commonly accessed information almost instantly. If the requested data is already available in the cache, known as a cache hit, the web server retrieves the information directly from the cache and returns the response to the client. This avoids unnecessary database queries, significantly reducing response time and improving overall application performance.

If the required data is not found in the cache, referred to as a cache miss, the web server queries the Database Layer. In the advanced architecture, the database is no longer a single standalone server. Instead, it consists of a Primary Database and one or more Read Replicas. All write operations, such as creating new records or updating existing data, are handled by the Primary Database to maintain data consistency. Read operations, which typically make up the majority of application requests, can be distributed across multiple read replicas. This separation of read and write workloads improves database performance while reducing the processing burden on the primary database. After the requested data is retrieved, the application may store it in the cache so that future requests can be served more quickly.

Throughout the entire process, every critical component continuously performs health monitoring. Load balancers regularly check the health of application servers, while database replication ensures that data remains synchronised across database instances. If a web server becomes unhealthy, it is automatically removed from the pool of available servers, and incoming requests are routed only to healthy instances. Similarly, if additional application capacity is required due to increased traffic, Auto Scaling automatically provisions new web servers. These automated recovery and scaling mechanisms allow the application to remain responsive and available even during hardware failures, software faults, or periods of heavy user demand.

Compared with the Basic Load Balanced Architecture, this advanced design provides significantly higher availability, fault tolerance, and scalability. The basic architecture successfully distributes traffic across multiple web servers but still relies on a single load balancer and a single database, both of which represent potential points of failure. The advanced architecture removes these limitations by introducing redundant load balancers, database replication, intelligent caching, and automatic scaling. As a result, the system is capable of serving a much larger number of users while maintaining high performance and remaining operational even when individual infrastructure components fail. This architecture forms the foundation of many modern cloud-native applications deployed on platforms such as Amazon Web Services (AWS), Microsoft Azure, and Google Cloud Platform (GCP).


