---
title: Scale to a million users
topic: System design
subtopic: Scale to a million users
order: 2
---

# Scale to a million users

```mermaid
flowchart LR
    User --> CDN
    User --> LB[Load balancer]
    LB --> W1[Web server 1]
    LB --> W2[Web server 2]
    W1 --> Cache
    W2 --> Cache
    W1 -->|writes| Master[(DB master)]
    W2 -->|writes| Master
    W1 -->|reads| S1[(DB slave 1)]
    W2 -->|reads| S2[(DB slave 2)]
    Master -->|replicates| S1
    Master -->|replicates| S2
```

- Load balancer: spreads requests across web servers
- DB master and slaves: master takes writes and replicates to the slaves, which serve reads
- Cache: keeps frequent reads in memory so the DB is hit less
- CDN: serves static files from servers close to the user
