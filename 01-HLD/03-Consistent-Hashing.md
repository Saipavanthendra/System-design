# Consistent Hashing

## Definition

Consistent hashing is a distributed system technique 
that maps data keys and servers onto a logical hash ring,
minimizing data redistribution when servers are added
or removed from the system.

## Problem Statement

Traditional hashing uses the modulo operation (hash(key) % N)
to distribute data across N servers.

When the number of servers changes, a large portion of
existing keys may need to be remapped, causing unnecessary
data movement and increased system overhead.

Consistent hashing addresses this problem by remapping
only a fraction of the existing keys.

## How Consistent Hashing Works

1. Create a circular hash space called a hash ring.
2. Map servers onto the ring using a hash function.
3. Map data keys onto the same ring.
4. Assign each key to the nearest server in the
   clockwise direction.

## Hash Ring Architecture

```text
                   Server 1
                      ●
               ╭──────┴──────╮
       Key C  ○               ○  Key A
              │               │
              │   Hash Ring   │
              │  Clockwise ↻  │
    Server 3  ●               ●  Server 2
               ╰──────┬──────╯
                      ○
                    Key B
```

### Key Mapping

- Key A → Server 2
- Key B → Server 3
- Key C → Server 1

Each key is assigned to the first server encountered
in the clockwise direction.

## Adding and Removing Servers

- Adding a server transfers only the keys in the
  affected portion of the hash ring.
- Removing a server transfers its keys to the next
  available server in the clockwise direction.
- Unaffected keys remain on their existing servers.

With uniform distribution:

- Adding a server remaps approximately 1/(N+1) of keys.
- Removing a server remaps approximately 1/N of keys.

Here, N represents the original number of servers.

## Virtual Nodes

Virtual nodes represent a physical server at multiple
positions on the hash ring to improve load distribution
and reduce uneven data allocation.

## Time Complexity

For a hash ring with M positions stored in a balanced
search tree:

- Server lookup: O(log M)
- Node insertion: O(log M)
- Node removal: O(log M)

## Advantages

- Minimizes data redistribution.
- Supports dynamic horizontal scaling.
- Reduces cache disruption.
- Improves load distribution with virtual nodes.

## Limitations

- Uneven distribution without sufficient virtual nodes.
- Additional metadata and implementation complexity.
- Does not independently provide data replication.

## Applications

- Distributed caching
- Distributed databases
- Distributed storage systems
- Hash-based request routing
