# Scalability

## Definition

Scalability is the ability of a system to handle increasing 
workloads, user traffic, and data volume by efficiently 
utilizing or adding resources while maintaining acceptable 
performance and reliability.

## Types of Scalability

### 1. Vertical Scaling (Scale Up)

Vertical scaling is the process of increasing the resources
of an existing server, such as CPU, RAM, or storage, to
handle higher workloads.

```mermaid
graph LR
    A["Server: 4 CPU, 8 GB RAM"] --> B["Server: 8 CPU, 16 GB RAM"]
```

**Advantages**
- Simple to implement.
- No distributed system complexity.
- Minimal architectural changes.

**Limitations**
- Limited by hardware capacity.
- Potential single point of failure.
- Hardware upgrades may require downtime.

### 2. Horizontal Scaling (Scale Out)

Horizontal scaling is the process of adding more servers
to a system and distributing workloads across them.

```mermaid
graph TD
    A[Clients] --> B[Load Balancer]
    B --> C[Server 1]
    B --> D[Server 2]
    B --> E[Server 3]
```

**Advantages**
- Supports growing workloads.
- Improves fault tolerance when properly configured.
- Allows incremental capacity expansion.

**Limitations**
- Increased architectural complexity.
- Requires workload distribution.
- Introduces distributed data consistency challenges.

## Vertical vs Horizontal Scaling

| Feature | Vertical Scaling | Horizontal Scaling |
|---|---|---|
| Approach | Upgrade existing server | Add more servers |
| Complexity | Lower | Higher |
| Scalability | Hardware limited | Supports larger growth |
| Fault tolerance | Limited on a single server | Potentially higher |
| Example | Increasing RAM | Adding server instances |
