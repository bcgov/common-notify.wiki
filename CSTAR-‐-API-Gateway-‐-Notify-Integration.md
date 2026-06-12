# API Key to CSTAR Tenant Linking: Current vs Proposed

This document compares the current API key onboarding flow with a proposed flow that reduces user
effort.

## 0) Platform Context: What CSTAR Is

```mermaid
flowchart TB
    subgraph Consumers
        A1[App A]
        A2[App B]
        A3[App C]
        AX[Many Future Apps]
    end

    subgraph SharedPlatformServices
        C[CSTAR - Tenant and membership authority]
        N[Notify API - Shared key lifecycle service]
    end

    G[API Gateway Kong - Shared API ingress]
    S[Protected Service APIs]

    A1 --> N
    A2 --> N
    A3 --> N
    AX --> N

    A1 --> C
    A2 --> C
    A3 --> C
    AX --> C

    N --> C
    N --> G
    G --> S
```

- CSTAR and Notify are shared platform services consumed by many application teams.
- Consumer applications use CSTAR for tenant membership context and Notify for API key lifecycle
  operations.
- The same pattern scales to additional applications without each team re-implementing key and
  tenant logic.

## 1) Current Flow (Implemented): Onboard + Revoke

```mermaid
flowchart LR
    U[User] --> P[BC Gov API Portal]
    P --> K1[Create API key in Kong]

    U --> N1[Notify: bind key to CSTAR tenant]
    U --> J[JWT]
    U --> T[Tenant ID]
    U --> A[X-API-KEY]

    A --> KG[Kong key-auth]
    KG --> H[x-credential-identifier]
    J --> N1
    T --> N1
    H --> N1
    N1 --> M[Store mapping: credential identifier -> tenant]

    U --> RQ1[Notify: revoke API key]
    RQ1 --> D1[Delete key in Kong]
    RQ1 --> D2[Remove mapping in Notify]
```

### What this gives you

- API keys are managed in the API Portal/Kong.
- Notify stores the binding between Kong credential identifier and CSTAR tenant.
- Runtime requests can be tenant-resolved from API key usage.

## 2) Proposed Flow (Simpler for Users): Onboard + Revoke

```mermaid
flowchart LR
    U[User in Notify UI] --> N2[Create API Access]
    N2 --> AUTH[Validate JWT + tenant membership]
    N2 --> TS[Select tenant]

    N2 --> KC[Notify calls Kong Admin API]
    KC --> C1[Create or find Consumer]
    C1 --> K2[Create API key]
    K2 --> B[Bind credential identifier -> tenant]
    B --> OUT[Show key once]

    U --> RQ2[Revoke in Notify UI]
    RQ2 --> D3[Notify deletes key in Kong]
    RQ2 --> D4[Notify removes tenant mapping]
```

## 3) Lifecycle View (At a Glance)

```mermaid
flowchart TD
    START[Start] --> ONB[Onboard API key]
    ONB --> ACTIVE[Key active and tenant-bound]
    ACTIVE --> USE[Calls authenticated by Kong key-auth]
    USE --> DECIDE{Keep or revoke?}
    DECIDE -->|Keep| ACTIVE
    DECIDE -->|Revoke| REV[Revoke key]
    REV --> CLEAN[Delete Kong key + remove Notify mapping]
    CLEAN --> END[Access ends]
```

## 4) Swimlane View (CSTAR, Notify, API Gateway)

```mermaid
sequenceDiagram
    participant CSTAR
    participant Notify
    participant APIGW as API Gateway

    Note over Notify: Onboard API key
    Notify->>CSTAR: Validate user membership for tenant
    CSTAR-->>Notify: Membership OK
    Notify->>APIGW: Create/find Consumer
    APIGW-->>Notify: Consumer ID
    Notify->>APIGW: Create API key credential
    APIGW-->>Notify: Key + credential identifier
    Notify->>Notify: Persist mapping (credential identifier -> tenant)

    Note over Notify: Revoke API key
    Notify->>APIGW: Delete API key credential
    APIGW-->>Notify: Deletion confirmed
    Notify->>Notify: Remove mapping
```

## 5) Swimlane View (Current Process)

```mermaid
sequenceDiagram
    participant U as User
    participant Portal as API Portal
    participant CSTAR
    participant Notify
    participant APIGW as API Gateway

    Note over U,Portal: Onboard API key (current)
    U->>Portal: Create API key request
    Portal->>APIGW: Create/find Consumer
    APIGW-->>Portal: Consumer ID
    Portal->>APIGW: Create API key credential
    APIGW-->>Portal: Key + credential identifier
    Portal-->>U: Show API key

    U->>Notify: Bind key to tenant (JWT, tenantId, x-api-key)
    Notify->>APIGW: key-auth validates API key
    APIGW-->>Notify: x-credential-identifier
    Notify->>CSTAR: Validate tenant membership
    CSTAR-->>Notify: Membership OK
    Notify->>Notify: Persist mapping (credential identifier -> tenant)

    Note over U,Portal: Revoke API key (current)
    U->>Portal: Revoke API key request
    Portal->>APIGW: Delete API key credential
    APIGW-->>Portal: Deletion confirmed
    U->>Notify: Unbind/revoke mapping
    Notify->>Notify: Remove mapping
```

### Current vs Proposed Swimlane (Short)

- Entry point: Current starts in API Portal; proposed starts in Notify.
- User effort: Current requires portal step plus Notify bind/unbind; proposed keeps
  create/bind/revoke in one Notify flow.
- Control plane ownership: Current splits orchestration between Portal and Notify; proposed
  centralizes orchestration in Notify.
- Risk of mismatch: Current has higher chance of key/tenant mismatch due to multi-system manual
  handoff; proposed reduces this by binding immediately after key creation.
- Revocation path: Current typically requires portal revoke plus Notify cleanup; proposed performs
  Kong delete and mapping cleanup in one Notify action.

### Why it is easier

- Users stay in Notify instead of switching to API Portal.
- Consumer creation, key generation, and tenant binding happen in one guided flow.
- Fewer manual steps and less chance of mismatching key and tenant.

## Kong terminology check

Recommended terminology:

- **Kong Consumer**: The client identity in Kong (app, integration, or tenant-scoped identity).
- **API key credential**: A key-auth credential attached to a Consumer.
- **Credential identifier**: The per-key identifier Kong forwards (for example, via
  `x-credential-identifier`).
- **Tenant mapping**: Notify-side mapping between credential identifier and CSTAR tenant.

Avoid saying "Kong tenant" as a platform term unless you define it clearly as your own business
concept. In Kong OSS/Enterprise API Gateway docs, **Consumer** is the canonical object name.

## Does the second approach make sense?

Yes. It is a strong UX and operational improvement, with these implementation guardrails:

- Require authenticated user + CSTAR tenant membership check before issuing/binding keys.
- Enforce authorization (for example, tenant admin role) for key creation and rotation.
- Keep one-way audit logs: who created key, for which tenant, when, and from where.
- Return key value only once; never store raw key value in Notify DB.
- Support rotate/revoke/list flows in Notify, backed by Kong Admin API.
- Handle conflict rules (for example, whether one key can map to one tenant only).
