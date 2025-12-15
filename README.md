# DOD Alternative: mirrord Adoption Plan (v5)

**TL;DR:** Replace DOD (single EKS cluster with per-developer namespaces) with mirrord for Teams, connecting local code to shared staging infrastructure.

> ⚠️ Diagrams are illustrative and can be improved. Feedback welcome.

---

## Problem Statement

DOD is a maintenance burden that doesn't validate production readiness. Developers wait on build/deploy cycles, DevOps spends [~744 hours/year](https://docs.google.com/presentation/d/1aOgD8_sjVFgbF4SEgTTQdl0OlQFipXo9d22FJxV_OGE/edit?slide=id.p22#slide=id.p22) on support tickets, and code that "works in DOD" can still fail in production due to environmental differences.

**Core issue:** DOD abstracts away real infrastructure—mocked SQS, simplified IAM, no network topology match—providing false confidence rather than production validation.

> **Details:** [Appendix: Problem Statement Details](#Appendix-Problem-Statement-Details)

---

## At a Glance

| Aspect | Current (DOD) | Proposed (mirrord) |
|--------|---------------|-------------------|
| Maintenance | High DevOps burden (support, fixes) | Minimal (one-time setup) |
| Support cost | ~$46K/year, 744 hours ([report](https://docs.google.com/presentation/d/1aOgD8_sjVFgbF4SEgTTQdl0OlQFipXo9d22FJxV_OGE/edit?slide=id.p22#slide=id.p22)) | $40/seat/month |
| Production fidelity | Low (abstracts dependencies, no validation) | Higher (real staging infra) |
| Developer iteration | Build → Push → Deploy → Test | Run locally → Test instantly |
| Resource usage | Per-engineer provisioning whether needed or not | Shared staging cluster |
| Blocking | Developers blocked on every DOD issue | Self-service access to staging |

### Solution Comparison

| Capability | mirrord Teams | Telepresence | Skaffold | Tilt |
|------------|---------------|--------------|----------|------|
| **No build/deploy cycle** | ✅ | ✅ | ❌ | ❌ |
| **Reuses existing workloads** | ✅ | ✅ | ❌ | ❌ |
| **Inherits IRSA/secrets/config** | ✅ | ✅ | ⚠️ | ⚠️ |
| **Multi-developer (no blocking)** | ✅ | ❌ | ⚠️ | ⚠️ |
| **Multi-pod support** | ✅ | ❌ | N/A | N/A |
| **Queue splitting (Kafka/SQS)** | ✅ | ❌ | ❌ | ❌ |


**Key trade-offs:**
- Staging becomes critical path (but DOD remains as fallback)
- Vendor dependency on Metalbear (but no irreversible commitments)
- Learning curve for developers (but better than DOD complexity)

**Long-term goal:** Once staging, base charts, and infrastructure promotion workflows are in place, staging replicates production—eliminating the need to maintain a bespoke DOD environment.

---

## Transition Approach

This is an **incremental transition**, not a big-bang replacement. The goal is to deliver value early while building toward full multi-developer support over time.

**Phased rollout:**
1. **Phase 1:** Infrastructure setup + tooling for early adopters (single-developer workflows)
2. **Phase 2+:** Multi-developer support (traffic splitting, queue isolation, OTEL instrumentation)

**Why this order matters:**
- Early tooling and documentation enables developer feedback before investing in complex multi-developer features
- Not all services have OTEL instrumentation today—instrumenting them is a separate, longer-term effort
- DOD remains available as fallback throughout the transition

---

## Solution Flow

> **Reference:** [mirrord architecture](https://metalbear.com/mirrord/docs/reference/architecture)

### Minimal Solution (Phase 1)

Basic developer workflow - single developer connecting to staging:

```mermaid
flowchart LR
    subgraph dev[Developer Machine]
        LC[Local Code<br/>+ mirrord Layer]
    end

    subgraph cluster[Staging Cluster]
        subgraph target[Target Pod Context]
            TP[Target Pod<br/>env, secrets, IRSA]
            AG[mirrord Agent]
            DB[(Database)]
        end
        SVC[Other Services]
    end

    LC <-->|tunnel| AG
    AG -.->|impersonates| TP
    AG <--> DB
    AG <--> SVC

    style LC fill:#e1f5fe,color:#000
    style AG fill:#fff3e0,color:#000
    style TP fill:#f5f5f5,stroke-dasharray: 5 5,color:#000
```

**How it works:**
1. Developer runs code locally with mirrord layer loaded
2. mirrord layer intercepts network/filesystem calls, tunnels to staging
3. Agent impersonates target pod (inherits env, secrets, IRSA)
4. Local code accesses staging resources as if running in cluster

**What this enables:**
- Run local code against real staging services
- Inherit IRSA, secrets, config maps, env vars
- No build/deploy cycle

---

### Multi-Developer (Phase 2+)

Multiple developers working simultaneously with traffic and queue isolation:

#### HTTP Traffic Splitting

```mermaid
flowchart LR
    subgraph devs[Developer Machines]
        D1[Dev 1 + mirrord]
        D2[Dev 2 + mirrord]
    end

    subgraph cluster[Staging Cluster]
        TP[Target Pod]
        SVC[Other Services]
    end

    D1 -->|"OTEL: x-developer: dev1"| TP
    D2 -->|"OTEL: x-developer: dev2"| TP
    TP -->|"OTEL header routing"| SVC

    style D1 fill:#e1f5fe,color:#000
    style D2 fill:#e1f5fe,color:#000
    style TP fill:#fff3e0,color:#000
```

> **Reference:** [Traffic Stealing docs](https://mirrord.dev/docs/using-mirrord/steal/)

**How it works:**
1. Each developer has their own agent, impersonating the same target pod
2. Direct access to target pod's resources (DB, secrets, env vars)
3. Calls to other services include OTEL baggage header (e.g., `x-developer: amy`)
4. Other services can filter incoming traffic by header

#### Queue Splitting (SQS/MSK)

```mermaid
flowchart TB
    subgraph devs[Developer Machines]
        D1[Dev 1: Local Code + mirrord Layer]
        D2[Dev 2: Local Code + mirrord Layer]
    end

    subgraph cluster[Staging Cluster]
        OP[mirrord Operator]

        subgraph agents[Agent Pods]
            A1[Agent 1]
            A2[Agent 2]
        end

        subgraph queues[Queue Splitting]
            MQ[Main Queue<br/>SQS/MSK]
            TQ1[Temp Queue 1<br/>for Dev 1]
            TQ2[Temp Queue 2<br/>for Dev 2]
            RQ[Remote Queue<br/>for Target Pod]
        end

        TP[Target Pod]
    end

    D1 <--> A1
    D2 <--> A2
    OP -->|Creates| A1
    OP -->|Creates| A2
    OP -->|Manages| queues

    MQ -->|Filter by attr| TQ1
    MQ -->|Filter by attr| TQ2
    MQ -->|Unmatched| RQ

    TQ1 --> D1
    TQ2 --> D2
    RQ --> TP

    style D1 fill:#e1f5fe,color:#000
    style D2 fill:#e1f5fe,color:#000
    style OP fill:#fff3e0,color:#000
    style A1 fill:#fff3e0,color:#000
    style A2 fill:#fff3e0,color:#000
    style TQ1 fill:#e8f5e9,color:#000
    style TQ2 fill:#e8f5e9,color:#000
```

> **Reference:** See queue splitting diagrams at [metalbear.com/guides/how-to-debug-sqs-consumers](https://metalbear.com/guides/how-to-debug-sqs-consumers/)

**How it works:**
1. Operator creates temporary queues for each developer
2. Messages routed based on **message attributes** (e.g., `x-developer: amy`)
3. Each developer receives only messages matching their filter
4. Target pod receives unmatched messages (no disruption)
5. Temp queues are garbage collected when session ends

**What multi-developer enables:**
- Multiple developers work on same service simultaneously
- HTTP traffic filtered by OTEL headers, queue messages by attributes
- No blocking or message stealing between developers
- Full isolation per developer session

---

## Action Items

**Epic:** [DOPS-4784](https://saltsecurity.atlassian.net/browse/DOPS-4784)

### Phase 1: Infrastructure
- [DOPS-4804](https://saltsecurity.atlassian.net/browse/DOPS-4804) - Define methodology and baseline to measure adoption impact
- [DOPS-4785](https://saltsecurity.atlassian.net/browse/DOPS-4785) - Install mirrord operator
- [DOPS-4789](https://saltsecurity.atlassian.net/browse/DOPS-4789) - Research per-developer tenant configuration (including DB seeding strategy)

### Phase 1: Tooling & Docs

> Priority: Enable early adopters and gather feedback before investing in multi-developer complexity.

- [DOPS-4797](https://saltsecurity.atlassian.net/browse/DOPS-4797) - Build interactive config generator for `.mirrord/config.json`
- [DOPS-4791](https://saltsecurity.atlassian.net/browse/DOPS-4791) - Define OTEL baggage header convention (e.g., `x-developer`)
- [DOPS-4792](https://saltsecurity.atlassian.net/browse/DOPS-4792) - Update shared libraries to propagate baggage headers
- [DOPS-4793](https://saltsecurity.atlassian.net/browse/DOPS-4793) - Define local environment configuration for header injection
- [DOPS-4794](https://saltsecurity.atlassian.net/browse/DOPS-4794) - Define message attribute convention for queue routing
- [DOPS-4795](https://saltsecurity.atlassian.net/browse/DOPS-4795) - Update message producers to include routing attributes
- [DOPS-4796](https://saltsecurity.atlassian.net/browse/DOPS-4796) - Validate SQS/MSK splitting in Phase 1
- [DOPS-4799](https://saltsecurity.atlassian.net/browse/DOPS-4799) - Create getting started guide

### Phase 2+: Multi-Developer Support

> Longer-term work requiring broader instrumentation across services.

- [DOPS-4805](https://saltsecurity.atlassian.net/browse/DOPS-4805) - Instrument non-OTEL instrumented workloads

### Soft Dependencies (Don't Block, But Affect Quality)

| Dependency | Impact if Missing |
|------------|-------------------|
| Base Chart Initiative | Inconsistent deployment patterns |
| Promotion Gates | No validation that staging matches prod |

---

## Next Steps

1. Team discussion and alignment
2. Begin Phase 1: Infrastructure deployment

---

## Appendix: Problem Statement Details

### What is DOD?

DOD is a single EKS cluster with per-developer namespaces. Developers trigger environment deployments via a Slackbot, which creates/updates a custom CR. An in-house operator watches these CRs and provisions ArgoCD Applications to deploy services into the developer's namespace.

### Current Challenges

#### Maintenance Burden

- Ongoing DevOps time spent maintaining, updating, and troubleshooting the DOD cluster
- Frequent developer support requests for environment issues
- Debugging environment-specific issues that don't reproduce elsewhere
- Configuration drift requires continuous reconciliation effort
- Incident response and recovery for DOD-specific failures

#### Production Fidelity Gap

- **Abstracts away dependencies**: Developers lose visibility into actual service dependencies and infrastructure requirements
- **Specially designed solutions**: DOD uses custom implementations that don't resemble production (e.g., SQS mocking)
- **No resource validation**: No assurance that resources actually exist and are properly configured with correct permissions (e.g., RDS access)
- **IAM discrepancies**: DOD uses simplified or different IAM roles/policies than production IRSA configuration
- **Network topology mismatch**: DOD networking doesn't reflect production VPC structure, security groups, or service mesh configuration
- **Result**: Code that "works in DOD" may fail in production due to environmental differences

#### Resource Waste

- Resources provisioned per engineer whether needed or not
- Costs scale linearly with team growth

#### Blocker for DevOps and R&D

- DevOps blocked by constant DOD support and maintenance
- R&D blocked by slow iteration cycles and environment issues
- Developers blocked on every DOD issue until DevOps resolves it
- Both teams lose time that could go toward feature work

#### Slow Development Cycle

- Build → Push → Deploy → Test workflow adds significant time to each iteration
- Waiting for deployments instead of iterating on code
- Slow feedback loop interrupts developer flow

### Support Cost Data

Based on the [DOD Tickets Cost Report](https://docs.google.com/presentation/d/1aOgD8_sjVFgbF4SEgTTQdl0OlQFipXo9d22FJxV_OGE/edit?slide=id.p22#slide=id.p22) (Sep 2024 - Sep 2025):

| Metric | Value |
|--------|-------|
| Total Tickets | 124 |
| Total Hours | 744 hours (~19 weeks) |
| Combined Cost (DevOps + Dev) | $45,880/year |
| Cost per Ticket | $370 |

> **Note:** This reflects support labor costs only; DOD cluster infrastructure costs are additional.

### Why Change Now

The combination of growing costs, increasing developer frustration, infrastructure reliability issues, and the availability of the staging cluster makes this the right time to evaluate alternatives. While staging isn't production-like yet, it's an opportunity to consolidate around a shared environment and begin building toward a validated promotion path.

**The real problem:** DOD is a namespaced imitation of dependencies, not real infrastructure validation. Currently, no solution provides confidence that code tested in DOD is compliant with production infrastructure.
