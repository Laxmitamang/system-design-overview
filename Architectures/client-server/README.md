## Client-Server Architecture

## Overview

Client-Server Architecture is one of the most fundamental software architecture model used in modern applications. In this model, the client is responsible for sending requests and displaying information to users, while the server processes those requests, executes business logic, retrieves data, and returns a response.

This architecture separates user interaction from data processing, making applications easier to manage, maintain, and scale compared to single-tier systems.

Clients are the device or applications used by the end users. Client examples are web browsers, mobile applications, and desktop applications. Servers accepts the incoming requests from the client and porcess them as per the application's business logic. Server has all the required files and API endpoints for the client to access. Some examples are Nginx, Apache, Flask, Django etc. Database stores and manages all the application data. MySql, MongoDB, PostgresSQL, DynamoDB are some examples.

## Flow

Initially all the devices in the internet has their own IP address (eg: 192.168.10.12). IP addresses are difficult to remember, so clients usually locate the server using server's domain name (eg: google.com). When the client send the HTTP request, it first go to DNS (Domain Name System) where DNS resolver maps the domain name into the appropriate IP address. The server response to the client as per the user's specific data request. It can be HTML page, JSON response or other files stored in database.  

## Limitataions

Single server is usually ideal for small applications where there is less traffic. As the traffic increases, single server cannot handle heavy traffic and the performance decreases. The server can also become the Single Point Of Failure.
