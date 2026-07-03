# Overview

Auto scaling is a cloud computing feature that automatically allocates computational resources based on system demand.  

Modern applications rarely experience constant traffic throughout the day. User demand changes continuously depending on factors such as business hours, promotions, seasonal events, and unexpected viral traffic. Maintaining a fixed number of application servers means the infrastructure is either underutilised during quiet periods or overwhelmed during traffic spikes.

Auto Scaling solves this problem by automatically adjusting the number of application servers according to current demand. When traffic increases, additional servers are launched to distribute the workload and maintain application performance. When traffic decreases, unnecessary servers are automatically removed to reduce operational costs.

# System with Auto Scaling

                     Users
                       │
                       ▼
                     DNS
                       │
                       ▼
                     CDN
                       │
                       ▼
               Load Balancer
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
   Web Server 1   Web Server 2   Web Server 3
        │
        │
     Auto Scaling Group
        │
        ▼
Web Server 4 (created automatically)

Web Server 5

Web Server 6

# Flow

When users access the application, requests first pass through the DNS and CDN before reaching the load balancer. The load balancer distributes incoming traffic evenly across all healthy web servers currently available in the Auto Scaling Group.

Meanwhile, the Auto Scaling service continuously monitors application metrics such as CPU utilisation, memory usage, request count, network throughput, or average response time. When these metrics exceed predefined thresholds, the Auto Scaling service automatically launches additional web server instances.

Once the new server is fully started and passes health checks, the load balancer adds it to the pool of available servers and begins sending client requests to it. Because traffic is now distributed across a larger number of servers, the workload on each server decreases, maintaining fast response times even during periods of high demand.

When traffic returns to normal, Auto Scaling gradually removes unnecessary servers from the Auto Scaling Group. Before terminating a server, the load balancer stops routing new requests to it, allowing existing requests to complete gracefully. This prevents users from experiencing interrupted sessions while reducing infrastructure costs.

# Types of Auto Scaling

1. Horizontal Scaling 

Horizontal scaling, also known as scaling out, is the process of increasing the capacity or performance of a system by adding more machines or servers to distribute the workload across a larger number of individual units. It has better fault tolerance since workload is spread across multiple machines.

2. Vertical Scaling

Vertical scaling, also known as scaling up, refers to the process of increasing the capacity or capabilities of an individual hardware or software component within a system. It has lower fault tolerance because it depends on one machine. There is the risk Single Point Of Failure. 

# Scaling Policies

1. Target Tracking

Target tracking policy lets you specify a scaling metric and metric value that your auto scaling group should maintain at all times. for example, for the target to maintain CPU at 60%, if CPU utilization increases above 60% then add a server, if it decreases below 60% then remove a server.

2. Step Scaling

Step scaling applies “step adjustments” which means you can set multiple actions to vary the scaling depending on the size of the alarm breach. for example, when CPU > 70% then add 2 servers, when CPU > 90% then add 5 servers, when CPU = 50% its balanced, when drops below 50% then remove server and so on. 

# Best Practices

- Use health checks before routing traffic
- Configure sensible scaling thresholds
- Set minimum and maximum server limits
- Monitor scaling events
- Combine Auto Scaling with Load Balancing
- Avoid extremely aggressive scaling policies
- Choosing appropriate metrics, cooldown periods, and scaling thresholds 

# Limitations

Auto Scaling does not instantly create new servers. Launching a new instance takes time because the operating system must boot, the application must start, and health checks must pass before the server can begin receiving traffic. Poorly configured scaling policies can also cause scaling oscillation (flapping), where servers are repeatedly launched and terminated due to thresholds that are too aggressive. 

Even with Auto Scaling, the application layer can now grow dynamically, but the database layer may still become the next bottleneck. As more application servers are added, they generate more database queries. A single database instance may struggle to handle the increasing number of read requests, leading to higher latency and reduced performance.

Database Replication can directly addresses this challenge by introducing read replicas that distribute read workloads across multiple database instances while maintaining a primary database for write operations.
