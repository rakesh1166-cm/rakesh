# SOFTWARE ARCHITECTURE AND SYSTEM DESIGN - SYLLABUS

## Module 1: Foundations of software architecture

- What software architecture is; architecture versus detailed design
- Architectural qualities (the "ilities"): scalability, availability, reliability, maintainability, security
- Architecture Decision Records (ADRs)
- Stakeholders and architectural views (4+1 view model)

## Module 2: Design principles and patterns

- SOLID principles
- DRY, KISS, and YAGNI
- Design patterns: creational, structural, and behavioral (GoF patterns)
- Domain-Driven Design (DDD) basics: bounded contexts, aggregates, entities, value objects

## Module 3: Architectural styles

- Monolithic architecture
- Layered (n-tier) architecture
- Microservices architecture
- Service-Oriented Architecture (SOA)
- Event-driven architecture
- Serverless architecture
- Hexagonal / Clean architecture

## Module 4: System design fundamentals

- Vertical versus horizontal scaling
- Load balancing algorithms and strategies
- Caching strategies: write-through, write-back, cache-aside, CDN caching
- Database scaling: replication, sharding, partitioning
- CAP theorem and consistency models

## Module 5: Distributed systems concepts for architects

- Consensus algorithms (Paxos, Raft)
- Distributed transactions (Two-Phase Commit, the Saga pattern)
- Message queues and publish-subscribe systems
- Idempotency and retry strategies
- Rate-limiting algorithms (token bucket, leaky bucket, sliding window)

## Module 6: API design and communication

- REST API design principles
- GraphQL versus REST versus gRPC
- API versioning strategies
- Synchronous versus asynchronous communication
- Webhooks and event-driven integration

## Module 7: Data storage and management in system design

- Choosing SQL versus NoSQL for a given workload
- Data partitioning strategies
- Indexing strategies
- Polyglot persistence
- Consistency patterns: eventual consistency versus strong consistency

## Module 8: Scalability case studies (classic system design problems)

- Designing a URL shortener
- Designing a rate limiter
- Designing a news feed / social media timeline
- Designing a chat application
- Designing a distributed file-storage system (Dropbox/Google Drive style)
- Designing a ride-sharing or booking system

## Module 9: Reliability, availability, and fault tolerance

- Redundancy and failover strategies
- Circuit breakers, bulkheads, and timeouts
- Health checks and self-healing systems
- Disaster recovery planning (RTO/RPO)
- Chaos engineering

## Module 10: Security architecture

- Authentication versus authorization (OAuth2, JWT, SSO)
- Secure communication (TLS, encryption at rest and in transit)
- Threat modeling basics
- API security (rate limiting, input validation, OWASP Top 10 awareness)

## Module 11: Observability and DevOps for architecture

- Logging, metrics, and tracing (the three pillars of observability)
- CI/CD pipeline design
- Infrastructure as Code
- Containerization and orchestration (Docker, Kubernetes) as architectural decisions

## Module 12: Architecting for the cloud

- Cloud-native design principles (12-factor apps)
- Multi-region and multi-cloud architecture
- Cost-aware architecture decisions
- Vendor lock-in considerations

## Module 13: Capacity estimation and trade-off analysis

- Back-of-the-envelope capacity estimation (QPS, storage, bandwidth calculations)
- Trade-off frameworks (CAP, PACELC)
- Gathering and prioritizing non-functional requirements for a system design interview or real project

## Module 14: Concurrency control and data-integrity patterns (practical)

- Optimistic locking: a version/timestamp column detects conflicting updates, rejecting a stale write (e.g. with an HTTP 409)
- Pessimistic locking: row-level locks via SELECT ... FOR UPDATE / lockForUpdate, and how this behaves differently across database engines (e.g. InnoDB versus SQLite)
- Distributed locks (e.g. Redis-based) for coordinating one-at-a-time work across multiple app instances/servers
- Database transactions: atomicity, rollback, and atomic multi-table writes (e.g. an order plus its line items)
- Unique constraints as a simple duplicate-prevention mechanism
- Idempotency keys for safely retried requests (e.g. payment or booking APIs that must never double-charge or double-book)
- Transactional outbox pattern: reliably publishing an event from inside the same transaction as the data change
- Idempotent consumers and inbox-style deduplication for messages that get redelivered after a crash or retry

## Module 15: Reliable delivery and resilience patterns (practical)

- Retry strategies: exponential backoff with jitter, and bounded retry limits
- Dead-letter queues and replaying/retrying failed background jobs
- Circuit breaker states in practice - closed, open, half-open - with probe requests after a cooldown and graceful fallback responses
- Rate limiting in practice: per-account and per-IP limits (e.g. login throttling), HTTP 429 responses, and Retry-After headers
- Async job queues and background processing, including dispatching work only AFTER a database transaction commits

## Module 16: Performance and data-access patterns (practical)

- Cursor-based (keyset) pagination versus offset pagination, and why offset pagination degrades on large tables
- Composite indexes, and reading a query execution plan (EXPLAIN / EXPLAIN QUERY PLAN) to spot a scan instead of an index seek
- The cache-aside pattern with a TTL, plus explicit cache invalidation on writes
- CDN caching in practice: Cache-Control headers, edge cache hits versus origin requests, and immutable versioned asset URLs
- Presigned direct uploads to object storage (bypassing the app server for large files), with upload-size limits and file-signature checks
- Real-time features: WebSockets, pub/sub broadcasting, private channels, client-side message deduplication, and reconnect catch-up
- Distributed tracing in practice: trace-context propagation and parent-child spans across services

Reference: Modules 14-16 are informed by the practical, coding-level
system-design patterns covered in: "System Design Coding Examples for Laravel Developers" - https://www.debug.school/rakeshdevcotocus_468/system-design-coding-examples-for-laravel-developers-2nkp
