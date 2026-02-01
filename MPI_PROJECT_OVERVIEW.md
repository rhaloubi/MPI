# MPI - Morocco Payment Interface
## Project Overview & Architecture Document

**Version**: 1.0  
**Date**: February 1, 2026  
**Status**: Educational/Learning Project  
**Target**: Production-Ready Patterns at Educational Scale

---

## 🇲🇦 Executive Summary

**MPI (Morocco Payment Interface)** is an educational instant payment system inspired by India's UPI, designed to understand large-scale payment infrastructure while keeping the scope manageable for solo development.

### What is MPI?

MPI is Morocco's educational digital payment rail that enables:
- **Instant P2P transfers** using simple VPAs (like `youssef@attijari`)
- **QR code payments** for merchants
- **Payment requests** (pull money from others)
- **Real-time settlement** between simulated Moroccan banks
- **Production-grade architecture** (Kubernetes, observability, security)

### Key Differentiators from Generic Payment Systems

1. **UPI-like Architecture**: Mirrors India's proven NPCI UPI design
2. **Morocco Context**: Uses MAD currency, actual Moroccan bank names
3. **Learning-Optimized**: Small scale but enterprise patterns
4. **Cloud-Native**: K8s-ready from day one
5. **PCI-DSS Inspired**: Security best practices built-in

---

## 🎯 Project Goals

### Primary Goals
1. **Learn Large-Scale System Design**: Understand how real payment rails work
2. **Master Microservices**: Event-driven architecture with Go
3. **Kubernetes Proficiency**: Deploy production-grade infrastructure
4. **Portfolio Piece**: Demonstrate full-stack, DevOps, and system design skills

### Non-Goals (Out of Scope)
- ❌ Real money handling (test transactions only)
- ❌ Bank integrations (simulated banks)
- ❌ Production compliance (PCI-DSS learning only)
- ❌ Mobile app development (web-based UI for demo)

---

## 🏗️ Architecture Overview

### High-Level Architecture (UPI-Inspired)

```
┌─────────────────────────────────────────────────────────────┐
│                     MPI ECOSYSTEM                            │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────────┐         ┌──────────────┐                  │
│  │   User App   │         │  Merchant    │                  │
│  │  (Next.js)   │         │   Portal     │                  │
│  └──────┬───────┘         └──────┬───────┘                  │
│         │                        │                           │
│         └────────────┬───────────┘                           │
│                      │                                       │
│         ┌────────────▼─────────────────┐                    │
│         │    API Gateway (Kong)         │                    │
│         │  • Auth (JWT)                 │                    │
│         │  • Rate Limiting              │                    │
│         │  • Request Validation         │                    │
│         └────────────┬─────────────────┘                    │
│                      │                                       │
│    ┌─────────────────┼─────────────────┐                    │
│    │                 │                 │                    │
│    │    ┌────────────▼──────────┐      │                    │
│    │    │   MPI CORE PLATFORM   │      │                    │
│    │    │   (NPCI-like Switch)  │      │                    │
│    │    └────────────┬──────────┘      │                    │
│    │                 │                 │                    │
│    │    ┌────────────┼──────────┐      │                    │
│    │    │            │          │      │                    │
│    │  ┌─▼───────┐ ┌─▼────────┐ ┌▼────────┐                 │
│    │  │ Alias   │ │ Payment  │ │ Ledger  │                 │
│    │  │ Service │ │ Switch   │ │ Service │                 │
│    │  │         │ │          │ │         │                 │
│    │  │ VPA →   │ │ Transfer │ │ Append  │                 │
│    │  │ Account │ │ Orchestr.│ │ Only    │                 │
│    │  └─────────┘ └──────────┘ └─────────┘                 │
│    │                                                         │
│    │  ┌─────────────────────────────────────┐               │
│    │  │         Kafka Event Bus             │               │
│    │  │  • payment.initiated                │               │
│    │  │  • payment.completed                │               │
│    │  │  • settlement.processed             │               │
│    │  └─────────────────────────────────────┘               │
│    │                                                         │
│    └─────────────────────────────────────────────────────── │
│                                                               │
│  ┌───────────────────────────────────────────────────────┐  │
│  │              SIMULATED PSP BANKS                       │  │
│  │  (Payment Service Provider - Bank Participants)        │  │
│  ├───────────────────────────────────────────────────────┤  │
│  │                                                         │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌─────────────┐  │  │
│  │  │ Attijariwafa │  │     BMCE     │  │   Banque    │  │  │
│  │  │     Bank     │  │     Bank     │  │  Populaire  │  │  │
│  │  │              │  │              │  │             │  │  │
│  │  │ • Accounts   │  │ • Accounts   │  │ • Accounts  │  │  │
│  │  │ • Balances   │  │ • Balances   │  │ • Balances  │  │  │
│  │  │ • PIN Verify │  │ • PIN Verify │  │ • PIN Ver.  │  │  │
│  │  │ • Debit/Cr.  │  │ • Debit/Cr.  │  │ • Debit/Cr. │  │  │
│  │  └──────────────┘  └──────────────┘  └─────────────┘  │  │
│  │                                                         │  │
│  └─────────────────────────────────────────────────────── │  │
│                                                               │
│  ┌───────────────────────────────────────────────────────┐  │
│  │            SUPPORTING SERVICES                         │  │
│  ├───────────────────────────────────────────────────────┤  │
│  │                                                         │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌──────────────┐   │  │
│  │  │ Settlement  │  │ Notification│  │    Admin     │   │  │
│  │  │  Service    │  │   Service   │  │   Console    │   │  │
│  │  │             │  │             │  │              │   │  │
│  │  │ Net Pos.    │  │ SMS/Push    │  │ Monitoring   │   │  │
│  │  │ Calculation │  │ Webhooks    │  │ Disputes     │   │  │
│  │  └─────────────┘  └─────────────┘  └──────────────┘   │  │
│  │                                                         │  │
│  └─────────────────────────────────────────────────────── │  │
│                                                               │
│  ┌───────────────────────────────────────────────────────┐  │
│  │              DATA LAYER                                │  │
│  ├───────────────────────────────────────────────────────┤  │
│  │                                                         │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌────────────┐   │  │
│  │  │  PostgreSQL  │  │    Redis     │  │   Kafka    │   │  │
│  │  │              │  │              │  │            │   │  │
│  │  │ • Accounts   │  │ • Cache      │  │ • Events   │   │  │
│  │  │ • Ledger     │  │ • Locks      │  │ • Audit    │   │  │
│  │  │ • Transfers  │  │ • Sessions   │  │ • Metrics  │   │  │
│  │  └──────────────┘  └──────────────┘  └────────────┘   │  │
│  │                                                         │  │
│  └─────────────────────────────────────────────────────── │  │
│                                                               │
└───────────────────────────────────────────────────────────────┘
```

### UPI Mapping to MPI

| UPI Component | MPI Equivalent | Purpose |
|---------------|----------------|---------|
| NPCI (National Payments Corp) | MPI Core Platform | Central payment switch |
| PSP (Payment Service Provider) | Simulated Banks (Attijari, BMCE, BP) | Account holders |
| UPI ID (e.g., name@paytm) | VPA (e.g., youssef@attijari) | Virtual address |
| UPI Apps (PhonePe, GPay) | MPI Web App | User interface |
| IMPS Settlement | Real-time Ledger | Settlement mechanism |

---

## 🧩 Core Components (Microservices)

### 1. **API Gateway** (Kong or custom Go)
- **Purpose**: Single entry point for all client requests
- **Responsibilities**:
  - JWT authentication
  - Rate limiting (100 req/min per user)
  - Request/response transformation
  - API versioning
- **Tech**: Kong Gateway or Go with Chi router
- **Estimated Effort**: 8-10 hours

### 2. **Alias Service** (VPA Resolution)
- **Purpose**: Map VPA to account details
- **Responsibilities**:
  - VPA registration (`youssef@attijari` → account details)
  - VPA lookup
  - VPA validation
  - Multi-alias support (one user, multiple VPAs)
- **Tech**: Go microservice
- **Database**: PostgreSQL + Redis cache
- **Estimated Effort**: 12-15 hours

### 3. **Payment Switch** (Core Orchestrator)
- **Purpose**: Orchestrate payment flow between PSPs
- **Responsibilities**:
  - Payment initiation
  - PSP routing
  - 2-phase commit coordination
  - Idempotency handling
  - Error handling & rollback
- **Tech**: Go microservice
- **Estimated Effort**: 25-30 hours (most complex)

### 4. **Ledger Service** (Central Book of Truth)
- **Purpose**: Immutable record of all transactions
- **Responsibilities**:
  - Append-only ledger entries
  - Balance calculation
  - Transaction history
  - Proof generation (hash chain)
- **Tech**: Go microservice
- **Database**: PostgreSQL with SERIALIZABLE isolation
- **Estimated Effort**: 15-18 hours

### 5. **PSP Simulator** (Bank Backends - 3 instances)
- **Purpose**: Simulate Moroccan bank behavior
- **Responsibilities**:
  - Account management
  - Balance tracking
  - PIN verification
  - Debit/credit operations
  - Daily limits enforcement
- **Tech**: Go microservice (deployed 3 times with different configs)
- **Estimated Effort**: 20-25 hours (reusable for 3 banks)

### 6. **Settlement Service**
- **Purpose**: Calculate net positions between PSPs
- **Responsibilities**:
  - Hourly settlement windows
  - Net position calculation
  - Reconciliation
  - Dispute handling
- **Tech**: Go microservice with cron jobs
- **Estimated Effort**: 10-12 hours

### 7. **Notification Service**
- **Purpose**: User/merchant notifications
- **Responsibilities**:
  - SMS notifications (simulated)
  - Push notifications
  - Webhook callbacks
  - Email alerts
- **Tech**: Go microservice + Kafka consumer
- **Estimated Effort**: 6-8 hours

### 8. **Admin Console**
- **Purpose**: Operations dashboard
- **Responsibilities**:
  - Transaction monitoring
  - Dispute resolution
  - Bank management
  - Analytics dashboard
- **Tech**: Next.js (Bun) + TailwindCSS
- **Estimated Effort**: 15-20 hours

---

## 📊 Data Models

### Core Entities

#### 1. VPA (Virtual Payment Address)
```sql
CREATE TABLE vpas (
    vpa_id UUID PRIMARY KEY,
    vpa VARCHAR(100) UNIQUE NOT NULL, -- youssef@attijari
    psp_code VARCHAR(20) NOT NULL,     -- attijari, bmce, bp
    account_id UUID NOT NULL,
    status VARCHAR(20) DEFAULT 'ACTIVE',
    created_at TIMESTAMP DEFAULT NOW()
);
```

#### 2. PSP (Payment Service Provider - Banks)
```sql
CREATE TABLE psps (
    psp_code VARCHAR(20) PRIMARY KEY,  -- attijari, bmce, bp
    psp_name VARCHAR(100) NOT NULL,    -- Attijariwafa Bank
    psp_type VARCHAR(20),               -- BANK, WALLET
    api_endpoint VARCHAR(255),
    status VARCHAR(20) DEFAULT 'ACTIVE',
    created_at TIMESTAMP DEFAULT NOW()
);
```

#### 3. Accounts (PSP-owned)
```sql
CREATE TABLE accounts (
    account_id UUID PRIMARY KEY,
    psp_code VARCHAR(20) REFERENCES psps(psp_code),
    user_id UUID NOT NULL,
    account_number VARCHAR(50) UNIQUE,
    balance BIGINT DEFAULT 0,           -- in centimes (1 MAD = 100 centimes)
    available_balance BIGINT DEFAULT 0,
    reserved_balance BIGINT DEFAULT 0,
    daily_limit BIGINT DEFAULT 1000000, -- 10,000 MAD
    status VARCHAR(20) DEFAULT 'ACTIVE',
    created_at TIMESTAMP DEFAULT NOW()
);
```

#### 4. Payments
```sql
CREATE TABLE payments (
    payment_id UUID PRIMARY KEY,
    transaction_ref VARCHAR(50) UNIQUE NOT NULL, -- UPI-like TXN ref
    
    -- Payer details
    payer_vpa VARCHAR(100) NOT NULL,
    payer_psp VARCHAR(20) NOT NULL,
    payer_account_id UUID NOT NULL,
    
    -- Payee details
    payee_vpa VARCHAR(100) NOT NULL,
    payee_psp VARCHAR(20) NOT NULL,
    payee_account_id UUID NOT NULL,
    
    -- Amount
    amount BIGINT NOT NULL,              -- in centimes
    currency VARCHAR(3) DEFAULT 'MAD',
    
    -- Payment type
    payment_type VARCHAR(20),            -- P2P, QR, REQUEST
    
    -- Status
    status VARCHAR(20) NOT NULL,         -- PENDING, AUTHORIZED, COMPLETED, FAILED
    
    -- Metadata
    initiated_at TIMESTAMP DEFAULT NOW(),
    completed_at TIMESTAMP,
    
    -- Security
    idempotency_key VARCHAR(200) UNIQUE,
    proof_hash VARCHAR(128)
);
```

#### 5. Ledger Entries (Append-Only)
```sql
CREATE TABLE ledger_entries (
    entry_id UUID PRIMARY KEY,
    sequence BIGSERIAL UNIQUE NOT NULL,
    
    payment_id UUID REFERENCES payments(payment_id),
    entry_type VARCHAR(10) NOT NULL,     -- DEBIT, CREDIT
    
    psp_code VARCHAR(20) NOT NULL,
    account_id UUID NOT NULL,
    
    amount BIGINT NOT NULL,
    balance_after BIGINT NOT NULL,
    
    recorded_at TIMESTAMP DEFAULT NOW(),
    entry_hash VARCHAR(128) NOT NULL,    -- SHA-256 hash
    prev_entry_hash VARCHAR(128)
);
```

---

## 🔄 Payment Flow (UPI-like)

### P2P Transfer Flow

```
1. USER INITIATES PAYMENT
   Youssef (youssef@attijari) sends 100 MAD to Ahmed (ahmed@bmce)
   ↓

2. API GATEWAY
   - Validates JWT token
   - Rate limit check
   - Forwards to Payment Switch
   ↓

3. PAYMENT SWITCH
   a) Resolve VPAs
      - youssef@attijari → Attijari Bank, Account #123
      - ahmed@bmce → BMCE Bank, Account #456
   
   b) Call Payer PSP (Attijari)
      - Verify PIN
      - Check balance
      - RESERVE 100 MAD
   
   c) Record DEBIT in Central Ledger
      - Entry: Attijari/Acc#123 DEBIT 100 MAD
   
   d) Call Payee PSP (BMCE)
      - CREDIT 100 MAD to Account #456
   
   e) Record CREDIT in Central Ledger
      - Entry: BMCE/Acc#456 CREDIT 100 MAD
   
   f) Confirm to Payer PSP
      - COMMIT debit (release reserved funds)
   
   g) Publish Event
      - Kafka: payment.completed
   ↓

4. NOTIFICATION SERVICE
   - SMS to Youssef: "Sent 100 MAD to ahmed@bmce"
   - SMS to Ahmed: "Received 100 MAD from youssef@attijari"
   ↓

5. SETTLEMENT SERVICE (Hourly)
   - Attijari net position: -100 MAD
   - BMCE net position: +100 MAD
```

### QR Code Payment Flow

```
1. MERCHANT GENERATES QR
   Café (cafe@bp) creates payment intent: 50 MAD
   ↓

2. USER SCANS QR
   Youssef scans QR code
   ↓

3. USER AUTHORIZES
   Enters PIN, confirms payment
   ↓

4. SAME AS P2P FLOW
   (youssef@attijari → cafe@bp for 50 MAD)
```

### Payment Request Flow (Collect/Pull)

```
1. PAYEE INITIATES REQUEST
   Ahmed (ahmed@bmce) requests 200 MAD from Youssef (youssef@attijari)
   ↓

2. NOTIFICATION TO PAYER
   Youssef receives notification: "Ahmed requests 200 MAD"
   ↓

3. PAYER APPROVES
   Youssef enters PIN and approves
   ↓

4. PAYMENT EXECUTES
   Same as P2P flow
```

---

## 🛠️ Technology Stack

### Backend Services
| Component | Technology | Reason |
|-----------|------------|--------|
| **Language** | Go 1.21+ | Performance, concurrency, type safety |
| **HTTP Framework** | Chi Router | Lightweight, idiomatic Go |
| **gRPC** | Protocol Buffers | Inter-service communication |
| **Database** | PostgreSQL 16 | ACID compliance, JSON support |
| **Cache** | Redis 7 | VPA lookups, session management |
| **Message Queue** | Kafka 3.6 | Event streaming, durability |
| **Schema Registry** | Confluent Schema Registry | Avro schema management |

### Frontend
| Component | Technology | Reason |
|-----------|------------|--------|
| **Framework** | Next.js 14 (App Router) | SSR, API routes, TypeScript |
| **Runtime** | Bun | Faster than Node.js |
| **UI Library** | React 18 | Component-based UI |
| **Styling** | TailwindCSS | Utility-first, rapid development |
| **State Management** | Zustand | Simple, lightweight |
| **API Client** | TanStack Query | Caching, refetching |

### Infrastructure
| Component | Technology | Reason |
|-----------|------------|--------|
| **Container Runtime** | Docker | Consistent environments |
| **Orchestration** | Kubernetes (K3s/Minikube local) | Production-like setup |
| **Service Mesh** | (Optional) Istio Lite | Traffic management |
| **API Gateway** | Kong Gateway | Plugin ecosystem |
| **Monitoring** | Prometheus + Grafana | Metrics, dashboards |
| **Tracing** | Jaeger | Distributed tracing |
| **Logging** | ELK Stack (Elastic, Logstash, Kibana) | Centralized logs |

### DevOps
| Component | Technology | Reason |
|-----------|------------|--------|
| **CI/CD** | GitHub Actions | Free, YAML-based |
| **IaC** | Terraform (optional) | Infrastructure as code |
| **Package Manager** | Helm | K8s package management |
| **Local K8s** | Minikube or K3d | Local testing |

---

## 🎯 Feature Breakdown & Effort Estimation

### Phase 1: Foundation (Total: 40-50 hours)
| Feature | Hours | Priority |
|---------|-------|----------|
| Project setup (repos, CI/CD) | 4h | P0 |
| PostgreSQL schema | 6h | P0 |
| Redis setup | 2h | P0 |
| Kafka + Schema Registry | 4h | P0 |
| API Gateway (Kong) | 8h | P0 |
| Alias Service | 12h | P0 |
| PSP Simulator (1 bank) | 20h | P0 |
| **Deliverable** | **VPA resolution + basic account operations** | |

### Phase 2: Core Payments (Total: 50-60 hours)
| Feature | Hours | Priority |
|---------|-------|----------|
| Payment Switch | 30h | P0 |
| Ledger Service | 18h | P0 |
| P2P Transfer (happy path) | 8h | P0 |
| Idempotency handling | 6h | P0 |
| Error handling & rollback | 10h | P0 |
| Deploy 2 more banks (BMCE, BP) | 4h | P1 |
| **Deliverable** | **End-to-end P2P payment working** | |

### Phase 3: QR & Requests (Total: 30-35 hours)
| Feature | Hours | Priority |
|---------|-------|----------|
| QR code generation | 6h | P1 |
| QR code scanning (UI) | 4h | P1 |
| Payment intent API | 8h | P1 |
| Payment request (collect) | 12h | P1 |
| Notification service | 8h | P1 |
| **Deliverable** | **QR payments + payment requests** | |

### Phase 4: Settlement & Admin (Total: 25-30 hours)
| Feature | Hours | Priority |
|---------|-------|----------|
| Settlement service | 12h | P1 |
| Reconciliation logic | 8h | P1 |
| Admin console (Next.js) | 20h | P1 |
| **Deliverable** | **Settlement + ops dashboard** | |

### Phase 5: Kubernetes & Observability (Total: 35-40 hours)
| Feature | Hours | Priority |
|---------|-------|----------|
| Dockerfiles for all services | 6h | P0 |
| K8s manifests (deployments, services) | 12h | P0 |
| Helm charts | 8h | P1 |
| Prometheus + Grafana | 10h | P0 |
| Jaeger tracing | 6h | P1 |
| ELK Stack | 8h | P2 |
| **Deliverable** | **Production-ready deployment** | |

### Phase 6: Testing & Documentation (Total: 20-25 hours)
| Feature | Hours | Priority |
|---------|-------|----------|
| Unit tests (>80% coverage) | 15h | P0 |
| Integration tests | 10h | P0 |
| Load testing (k6) | 6h | P1 |
| API documentation | 4h | P0 |
| Architecture docs | 6h | P0 |
| **Deliverable** | **Production-ready codebase** | |

### **TOTAL EFFORT: 200-240 hours**

---

## 📅 Timeline Scenarios

### Scenario 1: Part-Time (10 hours/week)
- **Duration**: 20-24 weeks (~5-6 months)
- **Pace**: Comfortable, good for learning
- **Milestone**: 1 phase every 3-4 weeks

### Scenario 2: Moderate (20 hours/week)
- **Duration**: 10-12 weeks (~3 months)
- **Pace**: Steady progress
- **Milestone**: 1 phase every 1.5-2 weeks

### Scenario 3: Intensive (40 hours/week)
- **Duration**: 5-6 weeks
- **Pace**: Fast, requires focus
- **Milestone**: 1 phase per week

### Scenario 4: Sprint (Full-time for 1 month)
- **Duration**: 4-5 weeks
- **Pace**: Very intense
- **Milestone**: MVP in 1 month

---

## 🎓 Learning Outcomes

By building MPI, you will master:

### System Design
- ✅ Event-driven architecture
- ✅ Microservices design patterns
- ✅ Distributed transactions (2PC, Saga)
- ✅ Idempotency and exactly-once semantics
- ✅ API design (REST, gRPC)

### Backend Engineering
- ✅ Go microservices
- ✅ PostgreSQL advanced features (SERIALIZABLE, CTEs)
- ✅ Redis caching patterns
- ✅ Kafka event streaming

### DevOps & Infrastructure
- ✅ Docker containerization
- ✅ Kubernetes orchestration
- ✅ CI/CD pipelines
- ✅ Observability (metrics, traces, logs)

### Security & Compliance
- ✅ JWT authentication
- ✅ PIN handling (bcrypt)
- ✅ PCI-DSS principles
- ✅ Audit trails

### Product & UX
- ✅ Payment UX design
- ✅ QR code integration
- ✅ Real-time notifications

---

## 🚀 Next Steps

1. **Review this document** - Any questions or adjustments?
2. **Set your timeline** - Which scenario fits your schedule?
3. **Approve architecture** - Any components to add/remove?
4. **Start Phase 1** - I'll create detailed implementation guide

**Ready to proceed?** Let me know:
- Which timeline scenario you prefer
- Any specific features to prioritize/deprioritize
- If you want to see detailed Phase 1 implementation guide first

---

**Document Prepared By**: Claude  
**For**: MPI - Morocco Payment Interface  
**Next**: Detailed implementation guide for Phase 1
