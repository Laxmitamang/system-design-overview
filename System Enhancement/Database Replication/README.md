# Overview

As applications continue to grow, scaling only the application servers is no longer sufficient. Auto Scaling allows additional web servers to handle more users, but every server still communicates with the same database. Over time, the database receives an increasing number of read requests, eventually becoming the system’s primary performance bottleneck.

Database Replication addresses this challenge by creating multiple synchronized copies of the primary database, known as Read Replicas. The primary database remains responsible for all write operations, such as inserting, updating, and deleting records, while the replicas handle read-only queries. By distributing read traffic across multiple replicas, the system significantly improves performance, scalability, and availability without compromising data consistency.

# Why Do We Need Database Replication?

Imagine an online shopping platform with millions of users. Every second:

- Customers search for products.
- View product pages.
- Read customer reviews.
- Browse categories.

Almost all of these actions are read operations. Meanwhile, only a small percentage of users place orders and even fewer update their profiles. This means that there is around 95% Reads and 5% Writes . Eventually CPU increases, disk I/O increases, queries become slower and users start to experience high latency .

Database replication also Read replica distributes those read operations instead of directly hitting primary database.

# Flow

When a client sends a request, the application server first determines whether the request is a read or write operation.

If the request is a read operation, such as viewing products, retrieving user profiles, or searching for items, the application server forwards the query to one of the available read replicas. The replicas process the request and return the data without placing additional load on the primary database.

If the request modifies data, such as creating an order, updating a customer profile, or deleting a record, the application server sends the request directly to the primary database. After successfully processing the write operation, the primary database asynchronously replicates the updated data to all read replicas. Future read requests can then retrieve the latest information from the replicas once replication has completed.

# Note

Every time new information is inserted, updated, or deleted, the change is first committed to the primary database.After the transaction completes, the primary database replicates the updated data to all configured read replicas. These replicas continuously receive changes from the primary database, ensuring they remain synchronized. Although replication is usually very fast, it is not always instantaneous, meaning there may be a short delay before the replicas reflect the most recent updates. This small delay is known as Replication Lag. Applications handling financial transactions or critical real-time data often read immediately from the primary database after a write to avoid showing stale information.

# Best Practices

- Use replicas primarily for read-heavy workloads
- Route write operations exclusively to the primary database
- Monitor replication lag
- Balance read traffic across replicas
- Avoid reading critical data from replicas immediately after a write if absolute consistency is required

# Limitations

Database replication primarily improves read scalability and does not eliminate the write bottleneck because all write operations still pass through the primary database. Replication lag can also result in temporarily stale data being returned by read replicas. Additionally, replication increases infrastructure costs and requires careful monitoring to ensure replicas remain synchronized and healthy. As the application continues to grow, the primary database may eventually become overloaded by write traffic, storage capacity, or overall dataset size. At this point, simply adding more read replicas is no longer sufficient.

Database Sharding, addresses this limitation by partitioning data across multiple independent databases, allowing both read and write workloads to scale horizontally.
