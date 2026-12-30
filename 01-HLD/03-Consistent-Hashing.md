# Consistent Hashing

## 1. Definition

Consistent hashing is a technique used in distributed systems
to distribute data across multiple servers while minimizing
data redistribution when servers are added or removed.

## 2. Traditional Hashing

Traditional hashing determines the destination server using:

server = hash(key) % N

Where N represents the number of servers.

### Architecture

```mermaid
graph TD
    A[Incoming Data Keys] --> B[Hash Function]
    B --> C[Modulo N]
    C --> D[Server 0]
    C --> E[Server 1]
    C --> F[Server 2]
```

### Problem with Traditional Hashing

When the number of servers changes, the modulo value
also changes, causing many existing keys to be remapped.

| Key Hash | 3 Servers | 4 Servers |
|----------|-----------|-----------|
| 10 | Server 1 | Server 2 |
| 11 | Server 2 | Server 3 |
| 12 | Server 0 | Server 0 |
| 13 | Server 1 | Server 1 |
| 14 | Server 2 | Server 2 |
| 15 | Server 0 | Server 3 |

This increases data migration, network overhead,
and potential cache misses.

## 3. Hash Ring

Consistent hashing represents the hash space as a
logical circular structure called a hash ring.

Both servers and data keys are mapped onto this ring
using a hash function.

### Hash Ring Architecture

```text
                    S1 (0)
                       ●
               ╭───────┴───────╮
      K4 (85) ○                 ○ K1 (10)
              │                 │
              │    Hash Ring    ○ K2 (30)
              │    Clockwise ↻  │
      S3 (70) ●                 ● S2 (40)
               ╰───────┬───────╯
                       ○
                    K3 (55)
```

Legend:
- ● Server
- ○ Data Key

### How It Works

1. Hash each server and place it on the ring.
2. Hash each data key using the same hash function.
3. Move clockwise from the key's position.
4. Assign the key to the first server encountered.
5. Wrap around to the beginning if necessary.

### Key Mapping

| Key | Hash Position | Assigned Server |
|-----|---------------|-----------------|
| K1 | 10 | S2 |
| K2 | 30 | S2 |
| K3 | 55 | S3 |
| K4 | 85 | S1 |

## 4. Adding a New Server

When a new server is added, only the keys between
its previous server and its own position move
to the new server.

Consider adding Server S4 at hash position 20.

### Architecture After Adding S4

```text
                    S1 (0)
                       ●
               ╭───────┴───────╮
      K4 (85) ○                 ○ K1 (10)
              │                 ● S4 (20) NEW
              │    Hash Ring    ○ K2 (30)
              │    Clockwise ↻  │
      S3 (70) ●                 ● S2 (40)
               ╰───────┬───────╯
                       ○
                    K3 (55)
```

### Key Redistribution

| Key | Before Addition | After Addition |
|-----|-----------------|----------------|
| K1 | S2 | S4 |
| K2 | S2 | S2 |
| K3 | S3 | S3 |
| K4 | S1 | S1 |

Only K1 moves to the newly added server.
All other keys remain on their existing servers.

With uniform distribution, approximately 1/(N+1)
of existing keys need to be remapped.

Example:

Adding a sixth server to five servers requires
approximately 16.67% of keys to be redistributed.

## 5. Removing a Server

When a server is removed, its keys are transferred
to the next available server in the clockwise direction.

Consider removing S2 from the original hash ring.

### Architecture After Removing S2

```text
                    S1 (0)
                       ●
               ╭───────┴───────╮
      K4 (85) ○                 ○ K1 (10)
              │                 │
              │    Hash Ring    ○ K2 (30)
              │    Clockwise ↻  │
      S3 (70) ●                 × S2 REMOVED
               ╰───────┬───────╯
                       ○
                    K3 (55)
```

### Key Redistribution

| Key | Before Removal | After Removal |
|-----|----------------|---------------|
| K1 | S2 | S3 |
| K2 | S2 | S3 |
| K3 | S3 | S3 |
| K4 | S1 | S1 |

Only the keys previously assigned to S2 are remapped.

With uniform distribution, removing one server
redistributes approximately 1/N of existing keys.

Example:

Removing one server from five servers requires
approximately 20% of keys to be redistributed.

## 6. Virtual Nodes

### Problem

Physical servers may not be evenly distributed across
the hash ring, resulting in an uneven distribution of keys.

```text
                    S1
                     ●
              ╭──────┴──────╮
              │             ● S2
              │             ● S3
              │             │
              │    Large    │
              │  Unbalanced │
              │   Section   │
              ╰─────────────╯
```

### Solution

A virtual node is a logical representation of a
physical server at a particular position on the hash ring.

Each physical server is represented by multiple
virtual nodes distributed across the ring.

### Virtual Node Architecture

```text
                  S1-V1 (0)
                      ●
              ╭───────┴───────╮
  S3-V2 (80) ●                 ● S2-V1 (15)
             │                 │
             │    Hash Ring    │
             │    Clockwise ↻  │
  S2-V2 (65) ●                 ● S3-V1 (30)
              ╰───────┬───────╯
                      ●
                 S1-V2 (50)
```

### Physical and Virtual Node Mapping

```mermaid
graph TD
    A[Physical Server 1] --> A1[S1-V1]
    A --> A2[S1-V2]
    B[Physical Server 2] --> B1[S2-V1]
    B --> B2[S2-V2]
    C[Physical Server 3] --> C1[S3-V1]
    C --> C2[S3-V2]
```

| Physical Server | Virtual Nodes |
|-----------------|---------------|
| Server 1 | S1-V1, S1-V2 |
| Server 2 | S2-V1, S2-V2 |
| Server 3 | S3-V1, S3-V2 |

For example, a key at hash position 20 is assigned
to S3-V1, which belongs to Physical Server 3.

Virtual nodes do not represent additional physical
machines or automatically replicate data.

### Benefits of Virtual Nodes

- Improved load distribution.
- Reduced impact of uneven hash positions.
- Better support for heterogeneous server capacities.
- More balanced redistribution during scaling.

## 7. Time and Space Complexity

Assuming M node positions stored in a balanced search tree:

| Operation | Complexity |
|-----------|------------|
| Find responsible server | O(log M) |
| Insert one ring position | O(log M) |
| Remove one ring position | O(log M) |
| Ring metadata storage | O(M) |

Adding or removing a physical server with V virtual
nodes requires O(V log M) ring update time.

Actual data migration costs depend on the number
and size of affected keys.

## 8. Traditional Hashing vs Consistent Hashing

| Feature | Traditional Hashing | Consistent Hashing |
|---------|---------------------|--------------------|
| Data distribution | Modulo operation | Hash ring |
| Server addition | Many keys remapped | Limited remapping |
| Server removal | Many keys remapped | Affected keys remapped |
| Dynamic scaling | Less suitable | More suitable |
| Implementation | Simpler | More complex |

## 9. Advantages

- Minimizes data redistribution.
- Supports dynamic horizontal scaling.
- Reduces cache invalidation during scaling.
- Improves distribution through virtual nodes.

## 10. Limitations

- Additional implementation complexity.
- Potentially uneven key distribution.
- Requires ring metadata management.
- Replication and failure recovery require
  additional mechanisms.

## 11. Real-World Applications

- Distributed caching systems
- Distributed databases
- Distributed storage systems
- Content distribution networks
- Distributed request routing

## 12. Key Takeaway

Consistent hashing addresses the problem of excessive
key remapping when servers join or leave a distributed
system, making dynamic scaling more efficient.
