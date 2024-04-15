NGINX is a web page deployment engine, though it also does other things such as caching, media streaming and more. This kind of software is integral as it is what's behind many websites we use on a daily basis under the hood. There are other web serving engines like NGINX, such as Apache, but for this reading assignment all focus is on NGINX.

# NGINX

## 1. What are some common use cases for NGINX?

NGINX can be, and is, commonly used for certain uses, such as:

* Web server - NGINX can serve static content, such as HTML, CSS, and JavaScript files, efficiently. It's often used as a replacement for other web servers like Apache due to its lower resource usage and better performance under high load.
* Reverse proxy - This software can act as a reverse proxy server, sitting in front of web servers and forwarding client requests to those servers.
* Load balancer - NGINX can distribute incoming requests across multiple servers to balance the load and prevent any single server from being overwhelmed. This helps improve the scalability and availability of web applications.
* Caching - NGINX can cache static and dynamically generated content to reduce server load and improve response times.
* SSL/TLS termination - NGINX can terminate SSL/TLS connections, offloading the decryption process from backend servers. This improves server performance by reducing the computational overhead of handling SSL/TLS encryption.
* API gateway - This soft can also be used as an API gateway to manage and secure communication between clients and backend APIs. It can handle tasks such as authentication, rate limiting, request/response transformation, and routing to different backend services based on the request.
* Microservices architecture - In a microservices architecture, NGINX can be used as an ingress controller to route traffic to different microservices based on URL paths or headers.
* Content Delivery Network (CDN) - NGINX can be used as part of a CDN infrastructure to cache and serve content from edge locations closer to end users.

## 2. How does NGINX handle tasks that could slow down the web server?

NGINX has different features to reduce load and overhead in a web server, such as caching of the most accessed files and load balancing to distribute the load through all available backend servers. It is also responsible for the handling of encryption protocols for the backend servers, which further reduces processing time required for these other resources to decrypt them.

## 3. Describe, as if to a non-technical friend how to actually pronounce “NGINX”, and why an org might chooose to use it.

NGINX is pronounced "engine x". It is a free and open-source web service, readily available for all users, both personal and commercial. An organization can very easily deploy a website and other online services using NGINX as the backbone for their public-facing network communications, but also for many aspects of internal networking that may need web pages.

## Things I want to know more about

I would like to learn more about NGINX configurations and how to best fine tune it for certain purposes.