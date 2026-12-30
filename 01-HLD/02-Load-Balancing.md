# Load Balancing

## Definition

Load balancing is the process of distributing incoming 
network traffic and client requests across multiple 
servers to prevent individual servers from becoming 
overloaded, improve resource utilization, reduce response 
time, and enhance system availability and reliability.

## How Load Balancing Works

1. Clients send requests to the load balancer.
2. The load balancer selects a healthy backend server
   based on a configured algorithm.
3. The selected server processes the request.
4. The response is returned to the client.

## Architecture

```mermaid
graph TD
    A[Client 1] --> LB[Load Balancer]
    B[Client 2] --> LB
    C[Client 3] --> LB
    LB --> S1[Server 1]
    LB --> S2[Server 2]
    LB --> S3[Server 3]
    S1 --> DB[(Database)]
    S2 --> DB
    S3 --> DB
```

## Load Balancing Algorithms

| Algorithm | Description |
|---|---|
| Round Robin | Distributes requests sequentially across servers. |
| Weighted Round Robin | Distributes requests according to server weights. |
| Least Connections | Selects the server with the fewest active connections. |
| IP Hash | Selects a server based on the client's IP address. |
| Random | Selects an available server randomly. |

## Advantages

- Improved system availability.
- Better resource utilization.
- Reduced server overload.
- Supports horizontal scaling.
- Redirects new requests away from unhealthy servers.

## Limitations

- Additional infrastructure and maintenance costs.
- Potential single point of failure without redundancy.
- Increased configuration complexity.

## Real-World Example

An e-commerce application receives thousands of requests
during a flash sale. A load balancer distributes incoming
requests across multiple backend servers, reducing the
risk of individual servers becoming overloaded.
