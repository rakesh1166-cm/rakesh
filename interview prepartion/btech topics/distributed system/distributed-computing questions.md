# TOPIC: DISTRIBUTED COMPUTING - FREQUENTLY ASKED INTERVIEW QUESTIONS

How each answer is written: Definition -> 1 to 3 simple lines (the line you can say directly in interview) Example    -> a real-life example that connects to the definition Then a table / diagram / code wherever the question needs it.

### Q1. What is a distributed system? Explain its main goals - transparency, scalability, and fault tolerance - with real-life examples.

#### Distributed system

**Definition:** A collection of independent computers that appears to its users as a SINGLE coherent system, communicating and coordinating over a network.
**Example:** Google Search runs on thousands of machines worldwide, but you type one query into one search box - you never see the machines behind it.

Main goals:
1. **Transparency:** Hide the fact that the system is distributed.
- Access transparency   : same operations whether local or remote.
- Location transparency : you don't know/care which machine holds the data (e.g. a URL doesn't reveal which data centre serves it).
- Failure transparency  : a node crash is hidden/recovered from automatically.
2. **Scalability:** Adding more machines increases capacity smoothly. Example: adding more Cassandra nodes to handle more writes.
3. **Fault tolerance:** The system keeps working correctly despite some nodes failing. Example: a Netflix video keeps streaming even if one server dies, because another replica serves the next chunk.

Interview one-liner: "A distributed system makes many independent
machines behave like one reliable machine to the user - the hard part is
making that illusion hold even when machines fail or the network is
slow, which is why transparency, scalability, and fault tolerance are
the core goals."

### Q2. Differentiate distributed computing and parallel computing.

#### Parallel computing

**Definition:** Many processors/cores work on the SAME problem at the same time, usually sharing memory, inside one machine (or a tightly coupled cluster).
**Example:** A GPU running 1000 cores to train one neural network.

#### Distributed computing

**Definition:** Independent computers, each with their OWN memory, connected by a network, coordinating via message passing to achieve a common goal.
**Example:** A payments system with services running on servers across 3 continents, talking over the network.

```text
   Comparison table:
   Aspect           | Parallel computing              | Distributed computing
   ------------------+-----------------------------------+-------------------------------
   Memory            | Usually shared                    | Each node has its own memory
   Communication     | Shared memory / fast interconnect | Message passing over a network
   Failure unit      | Usually treated as one machine    | Any individual node can fail
                     | failing together                  | independently
   Latency           | Nanoseconds                       | Milliseconds (network)
   Goal              | Speed up ONE computation           | Scalability, availability,
                     |                                     | geographic reach
   Example            | Multi-core CPU, GPU matrix math   | Microservices, Kafka, DNS
```

Interview one-liner: "Parallel computing splits one task across tightly
coupled processors sharing memory to go faster; distributed computing
spreads independent machines across a network, accepting message-passing
latency, mainly for scale, availability, and geographic reach - not
just raw speed."

### Q3. Compare client-server and peer-to-peer (P2P) architectures.

#### Client-server

**Definition:** Clients send requests to a central (or centrally-managed) server that provides the service; the server and clients play fixed, different roles.
**Example:** A browser (client) requesting a page from a web server.

#### Peer-to-peer (P2P)

**Definition:** Every node (peer) can act as both client and server, sharing resources directly with other peers, with no single central authority.
**Example:** BitTorrent - each downloader also uploads pieces to other downloaders; no central file server.

```text
   Comparison table:
   Aspect           | Client-server                  | Peer-to-peer
   ------------------+----------------------------------+------------------------------
   Roles             | Fixed (client vs server)        | Symmetric (every node both)
   Single point of   | Yes, the server (unless          | No single point - more
   failure           | replicated)                       | resilient by design
   Scalability        | Limited by server capacity       | Scales as more peers join
                      | (until you add more servers)     | (more peers = more capacity)
   Control/consistency| Easier - one place to enforce    | Harder - no central authority
                      | rules                             | to enforce rules
   Example use         | Web apps, databases, APIs        | File sharing (BitTorrent),
                      |                                   | blockchain, some messaging
```

Interview one-liner: "Client-server centralizes control and is simpler
to reason about but the server can become a bottleneck or single point
of failure; P2P removes that central point and scales with the number of
peers, at the cost of harder coordination and consistency."

### Q4. Explain Remote Procedure Call (RPC) and middleware. How is RPC different from a normal function call?

#### RPC (Remote Procedure Call)

**Definition:** Lets a program call a function that runs on ANOTHER machine, while looking (to the caller) almost like an ordinary local function call - the network details are hidden.
**Example:** gRPC, Java RMI - calling getUserProfile(id) which actually sends a request to a different microservice over the network and returns the result.

What actually happens under the hood:

```text
     Client code: result = getUserProfile(42)
        |
     Client stub (marshals args into bytes) --> Network --> Server stub
     (unmarshals bytes) --> actual function runs on server --> result is
     marshalled back --> sent over network --> client stub unmarshals it
     --> returned to caller as `result`
```

#### Middleware

**Definition:** Software that sits BETWEEN applications/services to handle common cross-cutting concerns - communication, message queuing, authentication, serialization - so each service doesn't reimplement them.
**Example:** A message broker (RabbitMQ/Kafka) is middleware that handles delivery between a producer and consumer service.

```text
   Why RPC is NOT the same as a local call (frequently asked):
   Local call                        | Remote call (RPC)
   ------------------------------------+----------------------------------------
   Always succeeds or throws instantly| Can fail due to network issues, or
                                      | time out with NO idea if it ran
   No serialization needed            | Arguments/results must be
                                      | serialized/deserialized
   Microseconds                       | Milliseconds or more (network latency)
   Memory shared                      | Memory NOT shared - pointers/references
                                      | can't just be passed
   Failure = exception                | Failure could mean: request never
                                      | arrived, OR it arrived and ran but the
                                      | RESPONSE was lost (you can't tell which!)
```

Interview one-liner: "RPC hides the network behind a familiar
function-call syntax, but it can never fully hide the fact that network
calls can fail or time out ambiguously - which is why RPC calls need
timeouts, retries, and often idempotency, unlike a local function call."

- **Q5.** Explain consistency models - strong consistency vs eventual consistency

- and how the CAP theorem frames this trade-off for distributed systems.

#### Strong consistency

**Definition:** Every read sees the most recent write, no matter which replica/node answers it - as if there were only one copy of the data.
**Example:** A bank balance check must show the result of your last transfer immediately, everywhere.

#### Eventual consistency

**Definition:** After a write, replicas may temporarily disagree, but if no new writes happen, all replicas WILL eventually converge to the same value.
**Example:** A "likes" count on a social media post may show 100 on one server and 101 on another for a second, but settles to the true value shortly after.

#### CAP theorem (distributed-systems framing)

**Definition:** During a network partition between nodes, a distributed system can guarantee at most two of: Consistency, Availability, Partition tolerance - not all three.
Since real networks DO experience partitions, partition tolerance is
effectively mandatory, so the real design choice is CP vs AP: CP (e.g. Zookeeper, etcd, HBase) : refuse/delay requests during a partition to stay correct. AP (e.g. Cassandra, DynamoDB, Riak) : keep answering during a partition, accepting temporarily stale data.

```text
   Table:
   Model                | Guarantee                      | Cost
   -----------------------+----------------------------------+--------------------------
   Strong consistency    | Always correct, latest data      | Higher latency, lower
                         |                                   | availability during
                         |                                   | partitions/failures
   Eventual consistency  | Always available, fast           | Readers may briefly see
                         |                                   | stale data
```

Interview one-liner: "Strong consistency guarantees correctness at the
cost of availability/latency during failures; eventual consistency
guarantees availability and speed at the cost of brief staleness - CAP
theorem is why you must choose, since a network partition forces a
trade-off between the two during that partition."

### Q6. Explain distributed consensus. Describe Paxos and Raft at a concept level, including how leader election works.

#### Distributed consensus

**Definition:** Getting multiple nodes to AGREE on a single value (e.g. who is the leader, or what the next log entry is) even when some nodes are slow, crash, or messages are lost.
**Example:** A group of friends deciding on ONE restaurant over a patchy phone network where some calls drop - everyone must end up agreeing on the same restaurant.

#### Paxos

**Definition:** A consensus algorithm using two phases - PREPARE (a proposer asks nodes "will you accept a proposal numbered N?") and ACCEPT (if a majority agreed, the proposer asks them to actually accept the value) - correct but notoriously hard to understand and implement.
**Example:** Google's Chubby lock service is built on Paxos.

#### Raft

**Definition:** A consensus algorithm designed to be EASIER to understand than Paxos, built around a single elected LEADER that handles all writes and replicates a log to followers.
**Example:** etcd (used by Kubernetes) and Consul use Raft.

Raft leader election (step by step):
1. All nodes start as FOLLOWERS, each with a random election timeout.
2. If a follower hears no "heartbeat" from a leader before its timeout expires, it becomes a CANDIDATE, increments the term number, and requests votes from other nodes.
3. Each node votes for at most one candidate per term (first valid request wins its vote).
4. If the candidate gets votes from a MAJORITY of nodes, it becomes the LEADER for that term and starts sending heartbeats.
5. If no candidate gets a majority (e.g. a tie), the term times out and a new election starts with a new term number.
6. All further writes go through the leader, which replicates log entries to followers and commits once a majority have stored them.

Why random timeouts matter: if every follower waited the SAME time, they
would all become candidates simultaneously every time, causing endless
split votes - randomness makes one candidate usually get ahead first.

Interview one-liner: "Distributed consensus lets nodes agree on a value
despite failures and message loss; Paxos proves it's possible with a
two-phase propose/accept protocol, and Raft makes it practical by
electing a single leader (via randomized-timeout voting) that owns all
writes and replicates them to a majority before committing."

### Q7. Explain distributed transactions. Describe Two-Phase Commit (2PC) and Three-Phase Commit (3PC), and why distributed transactions are hard.

#### Distributed transaction

**Definition:** A transaction that spans MULTIPLE independent nodes/ databases, which must all commit or all abort together (atomicity across machines).
**Example:** Transferring money from an account on Database A to an account on Database B - both must succeed, or neither.

#### Two-Phase Commit (2PC)

**Definition:** A coordinator asks all participants to PREPARE (can you commit?) in phase 1; only if ALL say yes does it tell everyone to COMMIT in phase 2 (otherwise, ABORT).

Phase 1 (vote):   Coordinator -> all participants: "can you commit?" participants lock resources, reply yes/no
Phase 2 (decide): if ALL said yes -> Coordinator -> all: "COMMIT" if ANY said no  -> Coordinator -> all: "ABORT"

Problem with 2PC : if the COORDINATOR crashes after phase 1 but before
sending the phase-2 decision, participants are stuck HOLDING LOCKS,
not knowing whether to commit or abort - this is the "blocking problem".

#### Three-Phase Commit (3PC)

**Definition:** Adds an extra "pre-commit" phase so participants know the overall decision BEFORE actually committing, reducing (but not eliminating) the blocking problem if the coordinator fails - at the cost of one more round trip.

Why distributed transactions are hard (frequently asked):
- They need extra network round-trips (slow) compared to a local transaction.
- Participants hold locks while WAITING for other participants and the coordinator - a slow or crashed node blocks everyone else.
- A coordinator crash can leave the system in an undecided state.
- This is why many modern systems AVOID 2PC/3PC and instead use the SAGA pattern (a sequence of local transactions with compensating actions to "undo" earlier steps if a later step fails) or just accept eventual consistency.

Interview one-liner: "2PC gets atomicity across nodes by having everyone
vote before anyone commits, but it blocks everyone if the coordinator
crashes mid-way; 3PC softens that with an extra phase. Because both are
slow and can still block, most modern distributed systems prefer sagas
or eventual consistency over true distributed transactions."

### Q8. Explain logical clocks - Lamport timestamps and vector clocks. Why aren't physical clocks enough to order events in a distributed system?

#### Why physical clocks are not enough

**Definition:** Different machines' clocks are never perfectly synchronized (clock drift, network delay), so comparing raw timestamps from two different machines cannot reliably tell you which event happened "first" in cause-and-effect terms.
**Example:** Server A's clock is 2 seconds ahead of Server B's. Even if B's event CAUSED A's event, A's timestamp might show as earlier - comparing wall-clock times gives the wrong order.

#### Lamport timestamp (logical clock)

**Definition:** Each process keeps a counter; it increments the counter on every local event, and when sending a message, attaches the counter; the RECEIVER sets its counter to max(own, received) + 1. This guarantees: if event A CAUSED event B, then timestamp(A) < timestamp(B).
**Example:** Process P1 sends a message at its counter=3; P2 receives it with its own counter at 1, so P2 jumps to max(1,3)+1=4 - preserving the fact that the send happened before the receive.
**Limitation:** If timestamp(A) < timestamp(B), you CANNOT conclude A
caused B - they might be unrelated (concurrent) events that just got
different numbers.

#### Vector clocks

**Definition:** Each process keeps a VECTOR of counters, one per process in the system (not just its own). This lets you detect not just an ordering, but whether two events are CONCURRENT (neither caused the other) - which Lamport timestamps cannot do.
**Example:** With vector clocks [P1, P2, P3], if event A's vector is [2,1,0] and event B's is [1,2,0], neither vector is "greater than or equal to" the other in every position - they are CONCURRENT, meaning they happened independently (useful for detecting write conflicts in systems like Dynamo/Riak/CouchDB).

```text
   Table:
   Clock type        | Tells you                              | Used in
   --------------------+-------------------------------------------+---------------------
   Physical clock      | Wall-clock time (unreliable ordering      | NTP-synced logging
                       | across machines)                          | (approximate only)
   Lamport timestamp   | A total order consistent with causality,  | Simple event ordering
                       | but can't detect concurrency               |
   Vector clock        | Causality AND whether two events are      | Conflict detection in
                       | concurrent (so can detect real conflicts)  | Dynamo-style databases
```

Interview one-liner: "Physical clocks can't be trusted to order events
across machines because they drift; Lamport timestamps give a logical
order that respects cause-and-effect but can't tell concurrent events
apart, while vector clocks can - which is exactly what systems like
Dynamo need to detect real write conflicts between replicas."

### Q9. Explain gossip protocols. How do nodes in a large cluster share state without a central coordinator?

#### Gossip protocol

**Definition:** Each node periodically picks a few random OTHER nodes and shares what it knows (state, membership, failure detection); information spreads exponentially through the cluster like a rumour, with no central coordinator.
**Example:** Cassandra and DynamoDB use gossip for nodes to learn which other nodes are up/down and what data they hold - like office gossip, where news reaches everyone within a few "hallway conversations" without one person telling everybody directly.

Why it scales well: each round, the number of nodes that "know" a piece
of information roughly doubles (like an epidemic spreading), so
information reaches thousands of nodes in only log(N) rounds, and no
single node is a bottleneck or single point of failure.

Trade-off: gossip is eventually consistent, not instant - it takes a
few rounds for everyone to learn the news, and in rare cases
conflicting/stale information can briefly circulate.

Interview one-liner: "Gossip protocols spread state changes and failure
information across a cluster the way rumours spread - randomly, node to
node - so there's no single coordinator bottleneck, and the whole
cluster converges in roughly log(N) rounds; the cost is that updates are
only eventually, not instantly, consistent cluster-wide."

### Q10. Explain consistent hashing and distributed hash tables (DHTs). Why is consistent hashing preferred over plain modulo hashing for scaling a distributed cache or database?

#### Plain modulo hashing - the problem

**Definition:** Assigning key K to server (hash(K) mod N) where N is the number of servers works, but if N CHANGES (a server is added/removed), almost EVERY key's assigned server changes
- causing a massive, unnecessary data reshuffle.
**Example:** With 4 servers, hash(K) mod 4; adding a 5th server changes hash(K) mod 5 for nearly all keys - almost all cached data must move.

#### Consistent hashing

**Definition:** Both servers and keys are mapped onto the same circular hash ring (0 to 2^32-1); a key is owned by the first server found going CLOCKWISE from the key's position. Adding or removing a server only affects the keys between it and its neighbour on the ring - not all keys.
**Example:** Amazon Dynamo, Cassandra - adding a 5th server to a 4-server ring only moves roughly 1/5 of the keys, not nearly 100%.

Ring:        [Key A]---[Server1]---[Key B]---[Server2]---[Key C] Key A and Key B map to Server1 (next clockwise); adding Server-new between Server1 and Server2 only steals the keys that now land between them.

**Virtual nodes:** In practice, each physical server is given MANY points
on the ring ("virtual nodes") so load is spread evenly, instead of a
few servers getting unlucky with large hash-ring gaps.

#### DHT (Distributed Hash Table)

**Definition:** A decentralized key-value store where consistent hashing (or a similar scheme) decides which node is responsible for each key, and nodes can look up/route to the right owner without a central directory.
**Example:** BitTorrent's peer discovery, Chord/Kademlia (used in many P2P and blockchain systems).

Interview one-liner: "Consistent hashing maps both servers and keys onto
a hash ring so that adding or removing a server only reshuffles a small
fraction of keys - roughly 1/N - instead of almost all of them like
plain modulo hashing does, which is exactly why distributed caches and
databases use it to scale without a massive rebalance."

### Q11. Explain data replication strategies - leader-follower (single-leader), multi-leader, and leaderless (quorum-based, Dynamo-style).

#### Leader-follower (single-leader / master-slave) replication

**Definition:** One node (leader) accepts all WRITES and replicates them to follower nodes; followers can serve READS.
**Example:** MySQL/PostgreSQL primary-replica setup.
+ Simple, no write conflicts.   - Leader is a write bottleneck and a single point of failure until a new leader is elected.

#### Multi-leader replication

**Definition:** MULTIPLE nodes (often in different data centres) accept writes independently and replicate to each other, needing conflict resolution when the same data is changed in two places at once.
**Example:** A multi-region e-commerce app where each region's data centre accepts local writes for low latency, syncing later.
+ Lower write latency per region.  - Conflicts must be resolved (last-write-wins, vector clocks, or app-level merge logic).

#### Leaderless / quorum-based replication (Dynamo-style)

**Definition:** ANY replica can accept a write; a write is considered successful once it's acknowledged by W replicas out of N, and a read queries R replicas and returns the most recent value - no single leader at all.
**Example:** Amazon DynamoDB, Cassandra, Riak.

```text
   Table:
   Strategy        | Write path                 | Conflict handling    | Example
   -----------------+------------------------------+------------------------+----------------
   Single-leader    | Always through one leader   | None needed (one      | MySQL replica,
                    |                              | source of truth)      | PostgreSQL
   Multi-leader     | Through any of several      | Needed (concurrent    | Multi-region
                    | leaders                      | writes can conflict)  | active-active
   Leaderless/quorum| Through any replica (quorum)| Needed (vector clocks,| DynamoDB,
                    |                              | read-repair)          | Cassandra
```

Interview one-liner: "Single-leader is simplest and avoids conflicts but
bottlenecks on one node; multi-leader and leaderless designs let any
node accept writes for lower latency and higher availability, but then
you must handle write conflicts - which is the price of removing the
single leader."

### Q12. Explain data partitioning (sharding) strategies in a distributed database.

#### Partitioning / sharding

**Definition:** Splitting a large dataset across multiple nodes so no single node has to store or serve all of it.
**Example:** A social media app's billions of users are split across 100 database shards by user ID.

```text
   Common strategies:
   Strategy              | How it works                              | Risk
   ------------------------+----------------------------------------------+----------------------------
   Range-based            | Each shard owns a contiguous key range       | Hot spots if traffic/data
                          | (e.g. A-M, N-Z; or user_id 1-1000, ...)      | is skewed to one range
   Hash-based             | hash(key) decides the shard (often via       | Range queries become
                          | consistent hashing, see Q10)                  | inefficient (scattered)
   Directory-based        | A lookup service/table maps each key (or     | The directory itself can
                          | key range) to its shard explicitly            | become a bottleneck/SPOF
   Geographic/location    | Data is partitioned by the user's region     | Cross-region queries are
                          | (EU users' data in EU data centres)           | slow; needed for data laws
                          |                                               | like GDPR anyway
```

Hot spot problem (frequently asked): if partitioning by a popular key
(e.g. a celebrity's user ID on social media, or sharding by date so
"today" gets ALL writes), one shard gets overloaded while others sit
idle. Fix: add randomness/salting to the key, or choose a partitioning
key with more even distribution.

Interview one-liner: "Sharding spreads data across nodes so each one
handles a manageable slice; hash-based sharding spreads load evenly but
kills range queries, range-based sharding keeps range queries fast but
risks hot spots - the right choice depends on the dominant query
pattern."

### Q13. Explain message queues and pub-sub messaging. Compare at-most-once, at-least-once, and exactly-once delivery.

#### Message queue (point-to-point)

**Definition:** A producer puts a message on a queue; typically ONE consumer picks up and processes each message - decouples producer and consumer in time and speed.
**Example:** RabbitMQ - an order service pushes "new order" messages; a worker pool pulls and processes them one at a time.

#### Publish-subscribe (pub-sub)

**Definition:** A producer publishes a message to a TOPIC; ALL subscribers of that topic receive a copy - one event, many independent consumers.
**Example:** Kafka - a "user_signed_up" event is published once, and separately consumed by the email service, the analytics service, and the fraud-check service.

```text
   Table:
   Aspect          | Message queue (e.g. RabbitMQ)   | Pub-sub (e.g. Kafka topics)
   -----------------+------------------------------------+------------------------------------
   Consumers        | Usually one consumer per message | Every subscriber gets every message
   Use case         | Task distribution / work queue    | Event broadcasting / event-driven
                    |                                    | architecture
   Message retention| Removed once consumed (usually)   | Often retained/replayable (Kafka log)
```

#### Delivery guarantees

**At-most-once:** Message is sent once, never retried - may be LOST if something fails, but never duplicated.
**At-least-once:** Message is retried until acknowledged - may be DUPLICATED (same message processed twice), but never lost.
**Exactly-once:** The hardest - achieved only by combining at-least-once delivery WITH idempotent processing (or transactional writes), so duplicates have no extra effect.
**Example:** A payment message delivered at-least-once could charge a card twice unless the payment handler is idempotent (checks "have I already processed this payment ID?" before charging again).

Interview one-liner: "At-most-once can silently lose messages,
at-least-once can duplicate them, and true exactly-once semantics in a
distributed system is really at-least-once delivery PLUS idempotent
consumers - there's no free lunch, so I design consumers to be safe
against duplicates rather than trusting the broker to never redeliver."

### Q14. Explain distributed caching and cache invalidation strategies.

#### Distributed cache

**Definition:** A cache (fast, in-memory key-value store) shared across multiple application instances, so they all see the same cached data instead of each having its own, inconsistent copy.
**Example:** Redis/Memcached cluster in front of a database, shared by 50 web server instances.

```text
   Cache invalidation strategies:
   Strategy              | How it works                                 | Risk
   ------------------------+-------------------------------------------------+---------------------------
   TTL (time-to-live)     | Each entry expires automatically after a set   | Data can be briefly stale
                          | time, then is refetched from the source        | until expiry
   Write-through          | Every write updates the cache AND the         | Slightly slower writes
                          | database together, so cache stays fresh        |
   Write-behind           | Write goes to the cache first, and is          | Risk of data loss if the
                          | asynchronously flushed to the database later   | cache crashes before flush
   Cache-aside (lazy load) | App checks cache first; on a MISS, reads from | First request after
                          | the DB and populates the cache                 | invalidation is slow
   Explicit invalidation   | On a write, actively DELETE/update the        | Must not be forgotten in
                          | affected cache key(s)                          | every code path that writes
```

The hardest classic problem (frequently asked): "there are only two
hard things in computer science: cache invalidation and naming things."
Keeping a distributed cache consistent with the source of truth across
many write paths and instances is genuinely hard - which is why TTLs are
used even alongside explicit invalidation, as a safety net.

Interview one-liner: "A distributed cache speeds up reads shared across
many instances, but it introduces a second copy of the truth - I combine
a short TTL as a safety net with explicit invalidation on writes, rather
than relying on just one of them."

### Q15. Explain failure detection (heartbeats, timeouts) and the split-brain problem.

#### Failure detection

**Definition:** Determining whether a node is dead or just slow/ unreachable, usually via periodic HEARTBEATS - if a node misses enough heartbeats within a timeout, it is marked as failed.
**Example:** A Kubernetes node that stops sending heartbeats to the control plane for 40 seconds is marked NotReady, and its pods get rescheduled elsewhere.

The fundamental problem: in an asynchronous network, you can NEVER be
100% sure whether a silent node has crashed or is just experiencing a
slow/partitioned network - this is a famous impossibility result (FLP
impossibility). All real systems only approximate failure detection
using timeouts, accepting some false positives/negatives.

#### Split-brain

**Definition:** A network partition causes two (or more) groups of nodes to each believe they are the sole active leader/primary, both accepting writes independently - leading to conflicting, diverged data.
**Example:** A 2-node database cluster loses its network link; each node thinks the other died and promotes itself to primary
- now two "primaries" both accept writes that will conflict
when the network heals.

How it's prevented in practice:
- Quorum-based decisions: a node can only become leader if it gets votes from a MAJORITY of nodes (so 2 separate minority partitions can never BOTH have a majority) - this is exactly why Raft/Paxos need an odd number of nodes and majority votes.
- Fencing / STONITH ("shoot the other node in the head"): forcibly power off or isolate the old primary before promoting a new one.

Interview one-liner: "Failure detection is inherently uncertain - a
silent node might be dead or just slow, which is why we use timeouts
and accept some error. Split-brain happens when a partition lets two
sides both think they're the leader; the fix is requiring a majority
quorum to become leader, so a minority partition can never promote
itself."

### Q16. Explain Byzantine fault tolerance (BFT) and how it differs from simple fail-stop (crash) fault tolerance.

#### Fail-stop (crash) fault

**Definition:** A faulty node simply STOPS working (crashes) - it does not send incorrect or malicious messages, it just goes silent.
**Example:** A server loses power and stops responding entirely.
Most systems (Raft, Paxos, typical databases) only need to tolerate
this simpler kind of fault, and only need a MAJORITY of nodes (N/2 + 1)
to be correct.

#### Byzantine fault

**Definition:** A faulty node can behave ARBITRARILY - sending wrong, contradictory, or malicious messages to different nodes, not just going silent (named after the "Byzantine generals problem": some generals might be traitors actively lying about the attack plan).
**Example:** A compromised/hacked node in a blockchain network deliberately broadcasting two different transaction histories to split the network.

#### Byzantine Fault Tolerance (BFT)

**Definition:** A consensus protocol that reaches agreement correctly even if some nodes behave maliciously/arbitrarily - this needs a STRONGER majority: more than 2/3 of nodes must be honest (tolerates up to floor((N-1)/3) faulty nodes), unlike crash fault tolerance's simple majority.
**Example:** Blockchain consensus (e.g. Practical BFT, used in some permissioned blockchains like Hyperledger Fabric) assumes some participants may be dishonest, not just offline.

Table:
```text
   Fault model       | Faulty node behaviour          | Nodes needed to tolerate f faults
   -------------------+-----------------------------------+--------------------------------------
   Fail-stop (crash)  | Just stops, no false messages   | N >= 2f + 1 (simple majority)
   Byzantine          | Can lie, send conflicting data   | N >= 3f + 1 (need > 2/3 honest)
```

Interview one-liner: "Fail-stop faults are 'well-behaved' - a node just
goes silent, so a simple majority (more than half) is enough for
consensus like Raft. Byzantine faults assume a node can actively lie or
send conflicting messages, which needs a much stronger super-majority
(more than two-thirds honest) - this is why blockchain-style systems
that distrust participants need BFT, while a typical internal cluster
of your own servers usually doesn't."

### Q17. Explain distributed locking (e.g. via Zookeeper/etcd/Redis). Why is naive locking dangerous in a distributed setting?

#### Distributed lock

**Definition:** A mechanism that lets only ONE process (across multiple machines) hold a lock on a shared resource at a time, using an external coordination service rather than in-process memory.
**Example:** Only one instance of a scheduled cron-style job should run across 10 app servers at midnight - a distributed lock in Zookeeper/etcd/Redis ensures only one instance actually executes it.

How it's typically implemented (Redis example, simplified):

import redis, uuid
r = redis.Redis()
lock_id = str(uuid.uuid4())
got_lock = r.set("job:midnight-report", lock_id, nx=True, ex=30)
# nx=True -> only set if the key does NOT already exist (atomic lock)
# ex=30   -> auto-expire after 30s, in case the holder crashes
if got_lock: try: run_midnight_report() finally: # only release if we still own it (avoid releasing someone # else's lock after our own expiry) if r.get("job:midnight-report") == lock_id.encode(): r.delete("job:midnight-report")

Why naive locking is dangerous in a distributed setting (frequently
asked):
1. Lock expiry vs slow process: if the lock has a TTL (needed in case the holder crashes) but the holder gets paused (GC pause, slow disk) longer than the TTL, the lock is released WHILE the holder still thinks it owns it, and a second process can acquire it - now TWO processes think they're the only one running.
2. Network partition: a process can lose its lock (expire) without knowing it, because it can't "see" the lock service during a partition, yet keep acting as if it still holds the lock.
3. Clock issues: TTL-based expiry across machines assumes reasonably synced clocks; drift can expire a lock earlier/later than expected.

**Mitigation:** use a "fencing token" - a monotonically increasing number
issued with each lock grant; the protected resource (e.g. storage)
rejects any write that comes with an OLDER token than the last one it
accepted, even from a process that still (wrongly) believes it holds
the lock.

Interview one-liner: "A distributed lock needs an external coordinator
like Zookeeper/etcd/Redis because in-process locks don't exist across
machines - but TTL-based locks are dangerous because a slow process can
keep acting after its lock silently expired; the real fix is a fencing
token that lets the protected resource itself reject stale writes, not
just trusting that whoever 'has the lock' is still correct."

### Q18. Explain the MapReduce programming model with a word-count example.

#### MapReduce

**Definition:** A programming model for processing huge datasets across many machines in two steps - MAP (transform each input record into key-value pairs, in parallel) and REDUCE (aggregate all values sharing the same key).
**Example:** Counting word frequency across billions of web pages - too much data for one machine, but naturally splits into independent per-page map tasks.

Word-count example: Input (3 documents, split across machines): doc1: "the cat sat" doc2: "the dog ran" doc3: "the cat ran"

MAP phase (each mapper processes its own document, emits (word, 1)): doc1 -> (the,1) (cat,1) (sat,1) doc2 -> (the,1) (dog,1) (ran,1) doc3 -> (the,1) (cat,1) (ran,1)

SHUFFLE (the framework groups all pairs by key, across machines): the -> [1,1,1]     cat -> [1,1]     sat -> [1] dog -> [1]         ran -> [1,1]

REDUCE phase (sum the values for each key): the -> 3     cat -> 2     sat -> 1     dog -> 1     ran -> 2

Why this scales: the MAP step can run on thousands of machines
completely independently (each document is processed with no knowledge
of the others); only the REDUCE step needs values for the SAME key
brought together, and even that is parallelized across many reducers
(different keys can go to different reducer machines).

Modern note: Apache Spark generalizes this idea with in-memory RDDs/
DataFrames, which is usually faster than classic Hadoop MapReduce
because it avoids writing intermediate results to disk between steps.

Interview one-liner: "MapReduce splits a big data job into an
embarrassingly parallel MAP step that transforms data independently,
and a REDUCE step that aggregates by key - the framework handles
distributing the data, shuffling keys to the right reducer, and
recovering from a failed machine by simply re-running its task
elsewhere."

### Q19. Explain idempotency and retries in distributed request handling. Why are retries dangerous without idempotency?

#### Idempotency

**Definition:** An operation is idempotent if performing it MULTIPLE times has the SAME effect as performing it ONCE.
**Example:** "Set my address to 123 Main St" is idempotent (repeating it changes nothing further); "Add Rs.100 to my balance" is NOT idempotent (repeating it keeps adding more money).

#### Why retries need idempotency

**Definition:** In a distributed system, a client that times out waiting for a response CANNOT tell whether the request never arrived, or arrived and succeeded but the response was lost - so a naive retry can accidentally repeat a non-idempotent action (e.g. double-charging a payment).
**Example:** A payment API call times out; the client retries, but the FIRST request actually succeeded - without protection, the customer is charged twice.

Fix pattern: idempotency keys
1. Client generates a unique key (e.g. a UUID) per LOGICAL operation (not per network attempt) and sends it with every retry of that same operation.
2. Server checks: "have I already processed this key?" - if yes, return the SAME result as before without redoing the side effect; if no, process it and store the result against that key.

def charge_card(request): key = request.headers["Idempotency-Key"] cached = db.get_result(key) if cached: return cached              # retried request - safe, no double charge result = payment_gateway.charge(request.amount, request.card) db.save_result(key, result) return result

```text
   Table - designing APIs for retries:
   HTTP verb        | Naturally idempotent? | Notes
   -------------------+--------------------------+-------------------------------------
   GET               | Yes                      | Reading has no side effect
   PUT               | Yes (by design)          | "Set to this value" - repeating is safe
   DELETE            | Yes (usually)            | Deleting an already-deleted thing is a no-op
   POST              | No (by default)          | "Create a NEW thing" - needs an explicit
                     |                          | idempotency key to be made safe for retries
```

Interview one-liner: "A client can never fully distinguish 'request
lost' from 'response lost' after a timeout, so it must retry - but
retrying a non-idempotent action like a payment without protection can
duplicate it. The fix is an idempotency key tied to the logical
operation, so the server can recognize and safely no-op a retry."

### Q20. Explain service discovery and distributed tracing as coordination problems in a microservices-based distributed system.

#### Service discovery

**Definition:** How a service finds the current network location (IP/port) of another service, when instances are constantly being added, removed, and rescheduled (auto-scaling, deploys, crashes) - so a hardcoded IP address doesn't work.
**Example:** The Order service needs to call the Payment service, but Payment's instances change every deployment - a service registry (Consul, Eureka, or Kubernetes' built-in DNS/ Service objects) always returns the CURRENT healthy instances.

How it generally works:
1. Each service instance REGISTERS itself (or is registered automatically, as in Kubernetes) with a registry on startup, and is removed on shutdown or failed health checks.
2. A caller asks the registry (or a client-side load-balancing library) "where is Payment service right now?" and gets back one or more live addresses.
3. This is combined with health checks so dead instances are removed quickly (connects to Q15's failure detection).

#### Distributed tracing (as a coordination problem, not just an observability

tool)
**Definition:** A single user request may hop across many independent services/nodes; distributed tracing attaches one shared TRACE ID to the request at the entry point and propagates it through every downstream call, so all the independent pieces of work can later be reassembled into one timeline.
**Example:** A checkout request's trace ID is passed from the API gateway to the Order service to the Payment service to the Inventory service - each adds its own timed "span" tagged with that same trace ID, so the full path and where time was spent can be reconstructed afterward (tools: OpenTel- emetry, Jaeger, AWS X-Ray).

Why it's a genuine DISTRIBUTED problem, not just a logging feature: no
single node has the full picture of a request's journey by itself -
each node only knows about its own piece of the work. The trace ID is
the only thing that lets the pieces be stitched back together after the
fact, across machines that never directly talk to each other about the
tracing data itself.

Interview one-liner: "Service discovery solves 'who do I even talk to
right now' in a system where instances constantly change; distributed
tracing solves 'what actually happened to this one request' when the
work for it is scattered across machines that each only see their own
slice - both exist because no single node in a distributed system has
the whole picture by default."

## FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ D.1** -- As a developer, when do we actually need strict 2PC/strong consistency versus when is eventual consistency (sagas) good enough? Give a decision table.

#### The real decision

**Definition:** The right choice depends on how costly a temporary inconsistency would be, versus how costly extra latency/ blocking would be.
**Simple:** If a brief wrong answer could cause real harm (double spending, overbooking a seat) -> lean toward stronger consistency/coordination. If a brief wrong answer is just mildly annoying and self-correcting -> eventual consistency with compensation is usually better (faster, more available).

```text
   Decision table:
   Scenario                                    | Approach                  | Reason
   ----------------------------------------------+----------------------------+--------------------------------
   Transferring money between two accounts        | Strong consistency /     | Money must never be created or
   in the SAME bank's database                    | local ACID transaction   | destroyed - correctness critical,
                                                   |                          | and it's a single database anyway
   Booking the LAST seat on a flight across        | 2PC-like locking, or a   | Overbooking directly loses money/
   two services (seat service + payment)           | single service owning   | trust; worth the extra latency
                                                   | both, or short-lived lock|
   E-commerce order: reserve inventory, charge     | Saga pattern (sequence of| Spans multiple services/databases;
   card, arrange shipping (3 different services)  | local transactions +     | if shipping fails, COMPENSATE by
                                                   | compensating actions)    | refunding and releasing stock,
                                                   |                          | rather than blocking all 3 services
   "Likes" count or view count on a post           | Eventual consistency     | Briefly wrong count is harmless and
                                                   |                          | self-corrects quickly
   Updating a user's profile picture across        | Eventual consistency     | A few seconds of seeing the old
   several read replicas/CDN edge nodes            |                          | picture is a non-issue
```

Interview one-liner: "I reach for strong consistency or explicit
coordination (2PC, locks) only where a brief wrong answer causes real
harm - money, double-booking - and otherwise default to eventual
consistency with the saga pattern's compensating actions, because it's
faster and more available, and most business operations can tolerate a
short-lived, self-correcting inconsistency."

**FAQ D.2** -- Walk through a small worked numeric example of quorum reads/writes in a Dynamo-style N/W/R system. How do N, W, and R interact?

#### N, W, R in a leaderless quorum system

N = total number of replicas that store a piece of data.
W = number of replicas that must ACKNOWLEDGE a write before it's considered successful.
R = number of replicas that must be READ from (and compared) before returning a read result.

Rule of thumb for strong-ish consistency: W + R > N guarantees that any
read quorum and any write quorum overlap in at least one replica, so a
read can always see the latest acknowledged write.

Worked example: N=3, W=2, R=2 (W + R = 4 > N = 3, so overlap guaranteed)

Replicas: Node1, Node2, Node3 all start holding value = "A"

WRITE "B": client sends write to all 3, but only waits for W=2 acks Node1: writes "B", acks          <- counted Node2: writes "B", acks          <- counted (W=2 reached, write succeeds) Node3: slow/unreachable, has NOT written yet (still "A")

READ (immediately after): client reads from R=2 nodes Suppose it reads Node1 ("B") and Node3 ("A")  -> conflicting values! Client/coordinator picks the value with the LATEST timestamp/version (here "B"), and triggers READ REPAIR - updating Node3 to "B" in the background so it catches up.

If instead the read had queried Node2 and Node3: Node2 = "B" (newest), Node3 = "A" (stale) -> same resolution: "B" wins because W+R > N guarantees AT LEAST ONE of the R nodes read is one of the W nodes that got the latest write.

What happens if W + R <= N (e.g. N=3, W=1, R=1): a write could succeed
on Node1 alone, and a read could go to Node2 or Node3 alone - NO
overlap guaranteed, so the read could return old data even though a
newer write already "succeeded" - this is a deliberately weaker,
faster, AP-leaning configuration.

Interview one-liner: "W+R>N is the quorum math that guarantees a read
always overlaps with the latest acknowledged write - if a team instead
picks W+R<=N (common for lower latency), they're explicitly trading
away that guarantee and must rely on read-repair/anti-entropy to
eventually fix stale replicas."

**FAQ D.3** -- What precautions should a developer actually take when writing code that will run across multiple nodes in a distributed system?

#### Why this gets asked

**Definition:** Distributed infrastructure (replication, consensus, retry logic) only protects correctness if the APPLICATION code is written assuming the network is unreliable, other nodes can be stale or down, and messages can arrive out of order or more than once.
**Simple:** Code written as if it always ran on one reliable machine will have subtle bugs the moment it's spread across nodes
- the precautions below are what closes that gap.

```text
   Checklist:
   Area                     | Precaution                                   | Why
   ---------------------------+-------------------------------------------------+---------------------------------
   Side-effecting operations | Make writes idempotent (idempotency keys,     | A caller can never be sure if a
                             | upserts instead of blind inserts)              | timed-out request actually ran
   Ordering assumptions      | Never assume messages/events arrive in the    | Network reordering and retries
                             | order they were sent; use sequence numbers/    | can deliver things out of order
                             | logical clocks if order matters               |
   Clock usage               | Don't use wall-clock time to decide "who       | Clocks drift between machines;
                             | happened first" across machines; use logical   | use Lamport/vector clocks or a
                             | clocks or a consensus-backed source            | consensus log instead
   Partial failure            | Assume ANY remote call can fail/time out       | A dependency being "usually up"
                             | independently of the rest of the request; set  | is not a correctness guarantee
                             | explicit timeouts and handle failure paths     |
   Duplicate messages         | Design consumers to safely ignore/no-op a      | At-least-once delivery (Q13) WILL
                             | message they've already processed              | redeliver eventually
   Locks/leases                | Use fencing tokens with any distributed lock, | A slow/paused process can act
                             | don't trust "I think I still hold the lock"    | after its lock silently expired
   Retries                     | Use exponential backoff + jitter, not         | Synchronized instant retries from
                             | immediate/fixed-interval retries               | many clients cause a retry storm
   Testing                     | Explicitly test with injected latency/        | Bugs from reordering, partial
                             | partitions/dropped messages (chaos testing)    | failure, and races rarely show up
                             |                                                 | in a single-node/happy-path test
```

Interview one-liner: "The common thread is: never assume the network is
reliable, ordered, or fast, and never assume a remote call either fully
succeeded or fully failed with certainty - so I build idempotency,
explicit timeouts, backoff with jitter, and duplicate-safe consumers
into the code itself, rather than hoping the infrastructure alone will
cover for assumptions that only hold on a single machine."
