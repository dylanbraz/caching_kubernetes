# Short Answer Questions

## What are the benefits of caching?

Caching improves performance by reducing database load and response times for frequently accessed data, leading to cost efficiency and better scalability.

## What is the difference between Docker and Kubernetes?

Docker packages applications into containers for portability, while Kubernetes manages and orchestrates these containers, handling deployment, scaling, and network access in a cluster.

## What does a kubernetes `deployment` do, how is this different from a `service`?

 A deployment manages the desired state and scaling of pods, ensuring they run consistently. A service exposes these pods to the network, providing stable access and load balancing.

## In our simplified use case, why should we only have 1 redis replica instead of 3?

Using a single Redis instance simplifies configuration and resource usage, which is sufficient for basic use cases without high availability requirements.
