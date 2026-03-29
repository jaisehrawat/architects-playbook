```

ArchitectsPlaybook/
│
├── README
├── CONTRIBUTING
├── LICENSE
├── PATH                            # Your learning path/curriculum guide
│
├── 01-fundamentals/                   # The core constraints of distributed systems
│   ├── system-design-basics
│   ├── scalability-and-capacity
│   ├── high-availability-design
│   ├── the-cap-theorem-in-practice
│   └── latency-vs-throughput
│
├── 02-architecture-patterns/          # High-level structural blueprints
│   ├── monolith-to-microservices
│   ├── event-driven-architecture
│   ├── cqrs-and-event-sourcing
│   ├── api-gateway-pattern
│   ├── saga-pattern-distributed-tx # Renamed for clarity on distributed transactions
│   └── sidecar-and-mesh-patterns   # Added for modern cloud-native relevance
│
├── 03-system-components/              # Deep dives into specific infrastructure pieces
│   ├── caching/
│   │   ├── caching-topologies
│   │   └── redis-at-scale
│   ├── databases/
│   │   ├── database-scaling-strategies
│   │   └── sharding-vs-partitioning
│   ├── messaging/
│   │   ├── message-queues-vs-event-streams
│   │   └── kafka-deep-dive         # Removed duplicated EDA file from here
│   └── networking-and-edge/           # Added to house these concepts properly
│       ├── rate-limiting-strategies
│       └── circuit-breaker
│
├── 04-enterprise-playbooks/           # The core value proposition of this repo
│   ├── zero-downtime-migration
│   ├── multi-region-failover
│   ├── event-driven-consistency
│   └── cost-optimization-at-scale
│
├── 05-real-world-case-studies/        # Upgraded from generic interview questions
│   ├── global-payment-gateway      # Better than just "payment-system"
│   ├── enterprise-notification-hub # Better than just "notification-system"
│   └── distributed-rate-limiter    # Replaced URL shortener with a more infrastructure-level design
│
├── 06-trade-offs/                     # Architectural decision records (ADRs) context
│   ├── sql-vs-nosql-vs-newsql
│   ├── orchestration-vs-choreography # Added (highly relevant for enterprise)
│   ├── sync-vs-async-communication
│   └── strong-vs-eventual-consistency
|
├── 07-agentic-ai-systems/
│   ├── 01-core-architecture/
│   │   ├── agentic-vs-traditional-llm    # Why a wrapper isn't an agent
│   │   ├── reasoning-act-loops           # ReAct, Chain-of-Thought, and Reflection
│   │   └── memory-and-context-management # Short-term (session) vs. Long-term (GraphRAG)
│   │
│   ├── 02-multi-agent-patterns/
│   │   ├── vertical-orchestration        # The "Manager-Worker" pattern
│   │   ├── horizontal-collaboration      # Peer-to-peer agent negotiation
│   │   └── specialized-agent-routers     # Routing tasks to domain-expert agents
│   │
│   ├── 03-enterprise-integration/
│   │   ├── tool-use-and-mcp              # Model Context Protocol & safe API calling
│   │   ├── human-in-the-loop-patterns    # Approval gates for high-stakes actions
│   │   └── agentic-security-guardrails   # Preventing prompt injection & rogue actions
│   │
│   └── 04-observability-and-evals/
│       ├── tracing-agent-reasoning       # Debugging the "Thought" process
│       └── llm-as-a-judge-evals          # Automated quality scoring for agents
│
└── assets/                            # Consolidated media folder
    ├── diagrams/                      # Source files (Mermaid, Draw.io, C4 model)
    └── images/                        # Exported PNGs/SVGs for readmes

```