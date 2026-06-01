# Consistent Hashing in Go

A production-inspired implementation of Consistent Hashing in Go featuring virtual nodes, weighted nodes, replication, thread safety, unit tests, and benchmarks.

## Features

- Consistent Hash Ring
- Virtual Nodes
- Weighted Nodes
- Replication Support
- Dynamic Server Addition & Removal
- Thread-Safe Operations (RWMutex)
- Ownership Analysis
- Unit Tests
- Benchmarks

---

## Why Consistent Hashing?

A common way to distribute requests across servers is:

```go
hash(key) % N
```

where `N` is the number of servers.

The problem appears when the cluster size changes.

Example:

```text
3 Servers → 4 Servers
```

Measured result:

```text
Moved Keys: 74.32%
```

Most keys are reassigned to different servers.

This causes:

- Cache invalidation
- Data migration
- Increased network traffic
- Reduced availability during scaling events

Consistent Hashing minimizes key movement by arranging both servers and keys on a logical hash ring.

Measured result:

```text
4 Servers → 5 Servers
Moved Keys: 19.33%
```

Only a small fraction of keys move when topology changes.

---

## Architecture

```mermaid
flowchart TD

    A[User Key]
    B[Hash Function]
    C[Hash Value]
    D[Binary Search]
    E[Hash Ring]
    F[Primary Server]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
```

---

## Key Lookup Process

```mermaid
sequenceDiagram

    participant Client
    participant Router
    participant Ring
    participant Server

    Client->>Router: GetServer(user123)

    Router->>Router: Hash(user123)

    Router->>Ring: Binary Search

    Ring-->>Router: First Clockwise Node

    Router-->>Server: Server C

    Server-->>Client: Route Request
```

---

## Virtual Nodes

Without virtual nodes, ownership can be highly uneven.

Example:

```text
Server A = 40%
Server B = 10%
Server C = 30%
Server D = 20%
```

To improve distribution, each physical server is represented by multiple virtual nodes.

```go
virtualNodeCount :=
    virtualNodes * server.Weight
```

Virtual nodes spread servers more evenly across the hash space and reduce hotspots.

---

## Weighted Nodes

Servers can have different capacities.

Example configuration:

```text
Server A = Weight 5
Server B = Weight 4
Server C = Weight 3
Server D = Weight 2
Server E = Weight 1
```

Higher-weighted servers receive more virtual nodes and therefore own a larger portion of the ring.

### Expected Ownership

```text
A = 33.33%
B = 26.67%
C = 20.00%
D = 13.33%
E = 6.67%
```

### Measured Ownership

```text
A = 31.70%
B = 26.97%
C = 21.17%
D = 13.90%
E = 6.26%
```

The measured distribution closely matches the expected ownership.

### Weighted Virtual Nodes

```mermaid
flowchart LR

    A[Server A Weight=5]
    B[Server B Weight=4]
    C[Server C Weight=3]
    D[Server D Weight=2]
    E[Server E Weight=1]

    A --> A1[500 Virtual Nodes]
    B --> B1[400 Virtual Nodes]
    C --> C1[300 Virtual Nodes]
    D --> D1[200 Virtual Nodes]
    E --> E1[100 Virtual Nodes]
```

---

## Replication

The implementation supports replica selection.

```go
servers := router.GetServers(
    "user123",
    3,
)
```

Example output:

```text
ServerD
ServerA
ServerB
```

The router walks clockwise on the ring and returns unique physical servers while skipping duplicate virtual nodes.

### Replication Flow

```mermaid
flowchart LR

    A[user123]

    A --> B[Primary Server]
    B --> C[Replica 1]
    C --> D[Replica 2]
```

---

## Thread Safety

The router uses:

```go
sync.RWMutex
```

to support:

- Multiple concurrent readers
- Exclusive writers during topology changes

Protected operations:

```text
GetServer()
GetServers()
AddServer()
RemoveServer()
PrintOwnership()
PrintRing()
```

Race conditions are verified using:

```bash
go test -race ./...
```

---

## Benchmarks

Environment:

```text
goos: darwin
goarch: arm64
cpu: Apple M3 Pro
```

### Performance

| Operation | Performance |
|------------|------------|
| GetServer | 92 ns/op |
| GetServers (Replication Factor 3) | 228 ns/op |
| AddServer | 3.4 ms/op |
| RemoveServer | 7.9 µs/op |

### Memory Usage

| Operation | Memory |
|------------|------------|
| GetServer | 7 B/op, 0 allocs/op |
| GetServers (3) | 87 B/op, 1 alloc/op |
| RemoveServer | 0 B/op, 0 allocs/op |

---

## Testing

Run unit tests:

```bash
go test ./...
```

Run race detection:

```bash
go test -race ./...
```

Run benchmarks:

```bash
go test -bench=. -benchmem ./...
```

Covered scenarios:

- Deterministic Routing
- Empty Ring Behavior
- Replication Correctness
- Replication Ordering
- Replication Edge Cases
- Weighted Ownership Distribution
- Key Movement After Topology Changes
- Ring Ordering Invariants
- Concurrent Reads & Writes

---

## Project Structure

```text
consistent-hashing/
│
├── cmd/
│   └── demo/
│       └── main.go
│
├── internal/
│   └── ring/
│       ├── consistent_router.go
│       ├── hash.go
│       ├── server.go
│       ├── router_test.go
│       └── benchmark_test.go
│
├── go.mod
└── README.md
```

---

## Future Improvements

- Distributed Cache built on top of the ring
- Health Checks
- Ring Visualization
- Persistent Ring State
- Incremental Rebalancing
- Node Recovery Strategies
- Multi-Datacenter Replica Placement

---

## Key Learnings

This project explores several core distributed systems concepts:

- Consistent Hashing
- Partitioning
- Replication
- Virtual Nodes
- Weighted Load Distribution
- Concurrency Control
- Performance Benchmarking

The implementation evolved from a simple modulo-based routing approach into a production-inspired consistent hashing system with replication, weighted nodes, concurrency protection, comprehensive testing, and benchmarking.