# MICROSERVICES CORE + ARCHITECTURE — COMPLETE INTERVIEW HANDBOOK

---

# ═══════════════════════════════════════════════════════════
# PART 1 — MICROSERVICES FUNDAMENTALS
# ═══════════════════════════════════════════════════════════

---

## 1. WHAT ARE MICROSERVICES?

### Simple Language First

Imagine Amazon's website. If it were one giant application, a bug in the product review section could bring down the entire checkout system. Microservices solves this by breaking that one giant application into small, independent services — each doing one thing well.

A microservice is a **small, independently deployable service that does one business function**, communicates over a network (usually HTTP or messaging), has its own database, and can be deployed, scaled, and failed without affecting other services.

### Deep Definition

Microservices is an **architectural style** where an application is structured as a collection of loosely coupled services that:

- Are independently deployable
- Are organized around business capabilities
- Are owned by small teams
- Communicate via well-defined APIs
- Have their own data stores (Database per Service)
- Are failure-isolated

### The Six Core Characteristics (Martin Fowler + Sam Newman)

| Characteristic | What it Means | Example |
|---|---|---|
| **Componentization via Services** | Services are the unit of deployment | Order Service JAR deployed independently |
| **Organized around Business Capabilities** | Team owns the whole stack for a domain | "Payments Team" owns payments end-to-end |
| **Products not Projects** | You build it, you run it | Netflix's "You built it, you own it" |
| **Smart endpoints, dumb pipes** | Logic in services, not middleware | Kafka topics carry bytes, business logic stays in services |
| **Decentralized Governance** | No single tech stack mandate | Payments in Java, Recommendations in Python |
| **Decentralized Data Management** | Each service owns its data | OrderDB, InventoryDB, PaymentDB are separate |

### Real-World Analogy

Think of a **restaurant kitchen** with stations:
- Hot food station (Grill Chef)
- Cold food station (Salad Chef)
- Dessert station (Pastry Chef)
- Drinks station (Bartender)

Each station is independent. If the pastry chef is slow, it doesn't stop the grill chef. Each station has its own tools and ingredients (data). The Head Waiter (API Gateway) coordinates between stations. This is exactly how microservices work.

Compare this to a single "Super Chef" doing everything alone — that's a Monolith.

### Java/Spring Boot: Your First Microservice

```java
// Order Service - A minimal microservice
@SpringBootApplication
@EnableDiscoveryClient  // Registers with Eureka
public class OrderServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderServiceApplication.class, args);
    }
}

// The service has ONE primary concern: orders
@RestController
@RequestMapping("/api/v1/orders")
public class OrderController {

    private final OrderService orderService;

    @PostMapping
    public ResponseEntity<OrderResponse> createOrder(
            @Valid @RequestBody CreateOrderRequest request) {
        OrderResponse order = orderService.createOrder(request);
        return ResponseEntity.status(HttpStatus.CREATED).body(order);
    }

    @GetMapping("/{orderId}")
    public ResponseEntity<OrderResponse> getOrder(@PathVariable UUID orderId) {
        return orderService.findById(orderId)
                .map(ResponseEntity::ok)
                .orElse(ResponseEntity.notFound().build());
    }
}

// application.yml — each service has its own config
spring:
  application:
    name: order-service       # Service identity
  datasource:
    url: jdbc:postgresql://order-db:5432/orders  # Its OWN database
server:
  port: 8081
eureka:
  client:
    service-url:
      defaultZone: http://eureka:8761/eureka
```

### Production Use Case: Netflix

Netflix decomposed a single DVD-rental monolith into 700+ microservices. Services like:
- **Recommendation Service** — runs ML models, Python
- **Streaming Service** — handles video delivery, C++
- **Billing Service** — handles payments, Java
- **User Profile Service** — stores preferences, Java

Each service can be scaled independently. During evening peak hours, the streaming service scales to hundreds of instances while billing stays at 2.

### Pros

- Independent deployment — deploy Order Service without touching Payment Service
- Technology flexibility — use the right tool for each job
- Fault isolation — failure in Reviews service doesn't crash Checkout
- Independent scaling — scale only what needs scaling
- Team autonomy — 5-person team owns, deploys, runs their service
- Faster release cycles — smaller code = faster CI/CD

### Cons

- Network latency — function calls become HTTP calls
- Distributed system complexity — partial failures, network partitions
- Data consistency is harder — no ACID transactions across services
- Operational overhead — dozens of services to monitor, log, trace
- Testing complexity — integration tests need many services running
- Service coordination — choreography or orchestration needed

### Interview Questions

**Q: What is a microservice?**

"A microservice is an independently deployable service organized around a single business capability. It owns its data, communicates via APIs, and can be developed, deployed, and scaled independently. The key characteristics are: single responsibility, independent deployment, decentralized data management, and failure isolation."

**Q: How small should a microservice be?**

"There's no rule on lines of code. Sam Newman says 'small enough to fit in your head.' A better guide is: a microservice should be small enough that one small team (2-8 people) can own, understand, and operate it completely. If you need 3 teams to understand one service, it's probably too large."

### Tricky Follow-up Questions

**Q: "Isn't microservices just SOA with a different name?"**

"Microservices evolved from SOA but differ in key ways: SOA typically uses heavyweight middleware (ESB) with smart pipes, while microservices use dumb pipes and smart endpoints. SOA often uses shared databases; microservices enforce database per service. SOA was enterprise-integration focused; microservices are product-team focused. SOA used SOAP/XML; microservices prefer REST/JSON or gRPC."

**Q: "What is the biggest hidden cost of microservices that teams forget?"**

"Operational complexity. You don't just write code — you now need: service discovery, distributed tracing, centralized logging (ELK stack), distributed configuration, health monitoring, circuit breakers, and a much more complex CI/CD pipeline. A team that moves from monolith to microservices without DevOps maturity usually regrets it."

### Revision Cheat Sheet
```
Microservice = Small + Independent + Single Business Capability + Own Data
Key traits: independently deployable, decentralized data, failure-isolated
Hidden cost: operational complexity, distributed systems problems
Not the same as SOA (no ESB, no shared DB, no smart pipes)
```

---

## 2. EVOLUTION: MONOLITH → MODULAR MONOLITH → SOA → MICROSERVICES

### The Full Journey

Understanding WHY microservices exist requires understanding what came before.

---

### 2a. THE MONOLITH

#### What Is It?

A monolith is a **single deployable unit** containing all the application logic — UI, business logic, and data access — packaged together in one artifact (WAR, JAR, EXE).

```
┌─────────────────────────────────────┐
│         MONOLITH APPLICATION        │
│                                     │
│  ┌──────────┐  ┌──────────────────┐ │
│  │    UI    │  │  Business Logic  │ │
│  │  Layer   │  │  (All Features)  │ │
│  └──────────┘  └──────────────────┘ │
│  ┌───────────────────────────────┐  │
│  │     Data Access Layer         │  │
│  └───────────────────────────────┘  │
│  ┌───────────────────────────────┐  │
│  │     Single Database           │  │
│  └───────────────────────────────┘  │
│                                     │
│  One WAR/JAR → Deploy Everything    │
└─────────────────────────────────────┘
```

#### Types of Monoliths

| Type | Description | Problem |
|---|---|---|
| **Single-process Monolith** | One process, everything in it | Scales badly, one crash kills all |
| **Distributed Monolith** | Multiple processes but tightly coupled | Worst of both worlds |
| **Modular Monolith** | One process but clear modules | (Discussed next section) |

#### Spring Boot Monolith Example

```java
// Everything in one project, one deployment
@SpringBootApplication
public class EcommerceApplication { }

// All features in one codebase
├── com.ecommerce
│   ├── orders
│   │   ├── OrderController.java
│   │   ├── OrderService.java
│   │   └── OrderRepository.java
│   ├── inventory
│   │   ├── InventoryController.java
│   │   ├── InventoryService.java
│   │   └── InventoryRepository.java
│   ├── payments
│   │   ├── PaymentController.java
│   │   ├── PaymentService.java
│   │   └── PaymentRepository.java
│   └── users
│       ├── UserController.java
│       └── UserService.java
```

The entire application ships as `ecommerce-1.0.jar`. One database. One deployment. 

#### When Monoliths Are Actually Fine

This is critical for interviews. Senior engineers know when NOT to go microservices.

Monolith is fine when:
- Team is small (< 10 engineers)
- Application is early-stage/startup
- Domain is not yet well understood
- Deployment simplicity matters (single binary)
- You don't have the DevOps maturity for microservices

**Real example**: Shopify ran as a Rails monolith for years and scaled to billions in transactions. Stack Overflow is still mostly monolith.

#### Monolith Problems (Why We Evolved Away)

```
Problem 1: Scaling
┌──────────────────┐         ┌──────────────────┐
│   Monolith       │         │   Scale up        │
│                  │ Need to │                  │
│ Orders (high     │ scale   │ Must scale the   │
│ load)            │ ──────► │ ENTIRE monolith  │
│ Payments (low    │         │ even the quiet   │
│ load)            │         │ payment module   │
└──────────────────┘         └──────────────────┘

Problem 2: Deployment
Change one line in Payments → Must redeploy the ENTIRE application
Redeploy risk: Any other module could break

Problem 3: Technology Lock-in
All modules MUST use same language, framework, DB

Problem 4: Long CI/CD
1 million line codebase → 45-minute build times
```

---

### 2b. MODULAR MONOLITH

#### What Is It?

A **Modular Monolith** is still a single deployable unit but is organized into **clearly separated, loosely coupled modules** with explicit interfaces between them. Think of it as a monolith with discipline.

```
┌─────────────────────────────────────────────────┐
│              MODULAR MONOLITH                   │
│                                                 │
│  ┌──────────────┐   ┌──────────────────────┐   │
│  │ Order Module │   │  Inventory Module    │   │
│  │              │──►│                      │   │
│  │ (Own pkg)    │   │  (Own pkg, own API)  │   │
│  └──────────────┘   └──────────────────────┘   │
│  ┌──────────────┐   ┌──────────────────────┐   │
│  │ Payment Mod  │   │  User Module         │   │
│  │              │   │                      │   │
│  └──────────────┘   └──────────────────────┘   │
│                                                 │
│  All in one JVM, but modules talk via           │
│  interfaces, not direct class dependencies      │
└─────────────────────────────────────────────────┘
```

#### Java Implementation of Modular Monolith

```java
// Each module exposes an API interface — this is the contract
// orders module's PUBLIC API (other modules only call this)
public interface OrderModuleApi {
    OrderSummary createOrder(CreateOrderCommand command);
    Optional<OrderSummary> findOrderById(UUID orderId);
    void cancelOrder(UUID orderId);
}

// inventory module's PUBLIC API
public interface InventoryModuleApi {
    boolean reserveStock(UUID productId, int quantity);
    void releaseReservation(UUID reservationId);
    int getAvailableStock(UUID productId);
}

// Cross-module calls go through interfaces, NOT direct class instantiation
@Service
public class OrderService {
    private final InventoryModuleApi inventoryModule;  // interface, not impl
    private final PaymentModuleApi paymentModule;      // interface, not impl

    public OrderSummary createOrder(CreateOrderCommand cmd) {
        // Call inventory via interface — NOT InventoryServiceImpl directly
        boolean reserved = inventoryModule.reserveStock(
            cmd.getProductId(), cmd.getQuantity());
        if (!reserved) throw new InsufficientStockException();

        // Call payment via interface
        PaymentResult payment = paymentModule.processPayment(
            cmd.getPaymentDetails(), cmd.getTotalAmount());

        return orderRepository.save(new Order(cmd, reserved, payment));
    }
}

// Module structure — strict package boundaries
├── com.ecommerce.orders         ← Order module
│   ├── api
│   │   ├── OrderModuleApi.java  ← Public API (other modules use this)
│   │   └── dto/
│   ├── internal                 ← Private implementation (hidden from others)
│   │   ├── OrderService.java
│   │   ├── OrderRepository.java
│   │   └── domain/
│   └── OrderModuleConfig.java   ← Module configuration
├── com.ecommerce.inventory      ← Inventory module
│   ├── api/
│   └── internal/
```

#### The Critical Difference: Modular Monolith vs Microservices

| Aspect | Modular Monolith | Microservices |
|---|---|---|
| **Deployment** | Single artifact | Each module = own artifact |
| **Communication** | In-process method calls | HTTP/gRPC/messaging (network) |
| **Database** | Can share a DB (with schema isolation) | Must have own DB |
| **Failure isolation** | Module crash = whole JVM may crash | Service crash = only that service |
| **Scalability** | Scale the whole monolith | Scale individual services |
| **Operational complexity** | Simple (one thing to monitor) | Complex (many things) |
| **Latency between modules** | Nanoseconds | Milliseconds |
| **Migration path** | Good stepping stone to microservices | Final state |

#### Why Modular Monolith is Underrated

Sam Newman, the author of Building Microservices, now often recommends starting with a Modular Monolith. If your modules have clean APIs, migrating one module to a microservice later is straightforward — the interface contract is already defined.

```
Monolith → Modular Monolith → Extract a module as a service when needed
```

---

### 2c. SERVICE-ORIENTED ARCHITECTURE (SOA)

#### What Is It?

SOA was the enterprise answer to monolith problems in the early 2000s. It broke applications into "services" but used **heavy middleware** — especially the **Enterprise Service Bus (ESB)** — as the central nervous system.

```
        ┌──────────────────────────────────┐
        │   Enterprise Service Bus (ESB)   │
        │                                  │
        │  ┌────────────┐  ┌────────────┐  │
        │  │Routing     │  │Transform   │  │
        │  │Mediation   │  │Orchestrate │  │
        │  │Security    │  │Monitor     │  │
        │  └────────────┘  └────────────┘  │
        └──────────┬───────────────────────┘
             ┌─────┤─────────────────────┐
             ▼     ▼                     ▼
         ┌──────┐ ┌──────┐          ┌──────┐
         │Order │ │Invty │ ........  │User  │
         │Svc   │ │Svc   │          │Svc   │
         └──────┘ └──────┘          └──────┘
```

#### SOA Characteristics

- **ESB as backbone**: All service communication flows through ESB
- **SOAP/WSDL**: XML-based protocols, verbose, complex
- **Shared schemas**: Canonical Data Model (CDM) — all services agree on one data format
- **Centralized orchestration**: ESB orchestrates multi-step business processes
- **Often shared databases**: Multiple SOA services sharing the same Oracle DB

#### SOA vs Microservices — The Key Differences

| Dimension | SOA | Microservices |
|---|---|---|
| **Communication** | SOAP, XML, ESB | REST/JSON, gRPC, events |
| **Data** | Often shared DB, canonical models | Database per service |
| **Governance** | Centralized (ESB vendor) | Decentralized |
| **Deployment** | Often still large services | Small, independent |
| **Team** | Enterprise/project teams | Product teams |
| **Technology** | Homogeneous (Java EE) | Polyglot |
| **"Smartness"** | Smart pipes (ESB does logic) | Dumb pipes (services do logic) |
| **Scale** | Enterprise applications | Internet-scale |
| **Coupling** | Loose but ESB creates bottleneck | Very loose |

#### Why SOA Failed (or Evolved)

The ESB became the new monolith. Teams had to coordinate ESB changes for every integration. SOAP/WSDL was complex. Shared databases caused the same coupling problems. The ESB vendor owned your architecture.

Microservices took the good ideas from SOA (service decomposition) and discarded the problems (ESB, shared DB, heavyweight protocols).

---

### 2d. MICROSERVICES EVOLUTION SUMMARY

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    ARCHITECTURAL EVOLUTION TIMELINE                     │
├────────────┬────────────────┬──────────────┬────────────────────────────┤
│ Era        │ Architecture   │ Key Tech     │ Core Problem Solved        │
├────────────┼────────────────┼──────────────┼────────────────────────────┤
│ 1990s      │ Monolith       │ Java EE, WAR │ Build apps quickly         │
│ 2000s      │ SOA            │ ESB, SOAP    │ Enterprise integration      │
│ 2010s      │ Microservices  │ REST, Docker │ Scale, agility, teams      │
│ 2015+      │ Cloud-native   │ K8s, Service │ Operational management     │
│            │ Microservices  │ Mesh, Istio  │ of many microservices      │
└────────────┴────────────────┴──────────────┴────────────────────────────┘
```

### Interview Answer: "Walk me through the evolution of architecture"

"We started with monoliths — single deployable units that were simple to develop but hard to scale and change independently. SOA attempted to solve this with service decomposition but introduced ESB as a central bottleneck and heavy SOAP protocols. Microservices took the service decomposition idea further by: removing the ESB (smart endpoints, dumb pipes), enforcing database-per-service to eliminate data coupling, using lightweight REST or messaging, and aligning services with small autonomous teams. The Modular Monolith emerged as a good intermediate step — apply modularity discipline before you pay the microservices operational tax."

---

## 3. MONOLITH vs MICROSERVICES

### Complete Comparison Table

| Aspect | Monolith | Microservices |
|---|---|---|
| **Deployment unit** | Single JAR/WAR | Many JARs, each deployed independently |
| **Scaling** | Scale entire application | Scale individual services |
| **Technology** | Single stack | Polyglot freedom |
| **Data** | Single shared database | Database per service |
| **Team structure** | Layer-based teams (Frontend/Backend/DBA) | Cross-functional product teams |
| **Communication** | In-process method calls (0ms latency) | Network calls (1-10ms latency) |
| **Transactions** | Simple ACID transactions | Distributed transactions (SAGA) |
| **Testing** | Simpler integration testing | Complex — many services needed |
| **Debugging** | Stack trace in one log | Distributed tracing needed |
| **Development** | Simple local dev | Complex local setup |
| **Deployment risk** | One risky big deployment | Many small low-risk deployments |
| **Operational complexity** | Low | High |
| **Code reuse** | Easy (direct import) | Hard (must expose APIs or share libraries) |
| **Consistency** | Strong consistency easy | Eventual consistency common |
| **Discovery** | None needed | Service discovery required |
| **Failure handling** | Simpler | Circuit breakers, retries, fallbacks |

### Real-World Decision Making

```
WHEN TO CHOOSE MONOLITH:
- Startup/greenfield (< 6 months old)
- Team < 10 developers
- Domain not fully understood
- Rapid prototyping needed
- Simple operational requirements

WHEN TO CHOOSE MICROSERVICES:
- Multiple independent teams (Conway's Law)
- Different scaling needs per feature
- Different reliability requirements per feature  
- Independent release cadence needed
- Organization already mature in DevOps/Kubernetes
- Clear bounded contexts exist
```

### Interview Trap: "Isn't microservices always better?"

WRONG. This is a trap. The correct answer:

"Microservices come with significant operational and complexity costs. For small teams or early-stage products, a monolith or modular monolith is faster to build, easier to test, and simpler to operate. Microservices make sense when the organizational structure, DevOps maturity, and domain complexity justify the overhead. Netflix, Amazon, and Uber needed microservices — a 3-person startup probably doesn't."

---

## 4. MODULAR MONOLITH vs MICROSERVICES

This is a subtle but important distinction that senior developers understand.

### Key Philosophical Difference

A Modular Monolith gives you **most of the code maintainability benefits** of microservices (clear module boundaries, single responsibility, loose coupling) without the **operational costs** (network latency, distributed transactions, complex deployments).

### When Modular Monolith Is Better Than Microservices

```
1. LATENCY SENSITIVE operations — module calls are 100,000x faster than HTTP
   Example: Within a single checkout transaction, calling inventory from order
   module via method call: nanoseconds
   Via HTTP (microservice): 5-10ms per call
   If checkout calls inventory 5 times: 50ms added latency

2. COMPLEX TRANSACTIONS — ACID transactions across modules in same DB is trivial
   BEGIN TRANSACTION;
   -- Order module: create order
   -- Inventory module: reserve stock  
   -- Payment module: charge card
   COMMIT;  -- All or nothing, trivial in monolith

   In microservices: you need SAGA pattern (much more complex)

3. DEVELOPER EXPERIENCE — one project to clone, one service to run locally
   vs. spinning up 10 Docker containers to test one feature

4. EARLY-STAGE DOMAINS — when you don't yet know the right service boundaries,
   a modular monolith lets you refactor without re-architecting
```

### Migration Path: Modular Monolith → Microservices

The beauty of a well-built Modular Monolith is that extracting a module as a microservice is clean:

```java
// Before: Direct interface call (in-process)
public interface NotificationModuleApi {
    void sendEmail(EmailRequest request);
}

// After extracting as microservice:
// Replace implementation with HTTP client — interface stays the same!
@FeignClient(name = "notification-service")
public interface NotificationModuleApi {
    @PostMapping("/api/v1/emails")
    void sendEmail(EmailRequest request);
}

// Calling code DOESN'T CHANGE — it still uses NotificationModuleApi
```

This is the Strangler Fig pattern applied to Modular Monolith migration.

---

## 5. WHEN NOT TO USE MICROSERVICES

This topic separates junior from senior developers. Knowing when NOT to use a technology shows architectural maturity.

### The Microservices Tax

Before adopting microservices, you need to afford and staff these capabilities:

```
MICROSERVICES OPERATIONAL REQUIREMENTS:
┌──────────────────────────────────────────────┐
│ Infrastructure Required                      │
├──────────────────────────────────────────────┤
│ ✓ Container orchestration (Kubernetes)       │
│ ✓ Service discovery (Eureka/Consul)          │
│ ✓ API Gateway (Spring Cloud Gateway/Kong)    │
│ ✓ Centralized config (Spring Cloud Config)  │
│ ✓ Distributed tracing (Zipkin/Jaeger)        │
│ ✓ Centralized logging (ELK/Loki stack)       │
│ ✓ Circuit breakers (Resilience4j)            │
│ ✓ Health monitoring (Prometheus/Grafana)     │
│ ✓ CI/CD pipeline per service                │
│ ✓ Service mesh (optional but helpful)       │
└──────────────────────────────────────────────┘
```

### Explicit Anti-Patterns — When NOT To Use Microservices

**1. Small Team, Early Stage**
```
Team size: 3 developers
Product: 6 months old
Problem: We have 12 microservices
Reality: 1 developer spends all time on infrastructure, not features
Fix: Start as modular monolith, extract services as team grows
```

**2. Distributed Monolith**
```
Symptom: Services that cannot be deployed independently
         Service A calls Service B calls Service C — always together
         Changes in Service A always require changes in B and C
         Services share a database
Result: You have ALL the complexity of microservices with
        NONE of the benefits
```

**3. Chatty Services (Over-decomposition)**
```
Bad Example:
Order Service calls:
  - Customer Service (get customer)
  - Address Service (get delivery address)
  - Product Service (get product details x 10)
  - Pricing Service (get price)
  - Tax Service (calculate tax)
  - Inventory Service (check stock)
  
= 14 network calls to place one order
= 70ms added latency
= 14 potential failure points

Better: Consolidate into fewer, cohesive services
```

**4. Team Doesn't Understand the Domain**
```
Mistake: Decompose before understanding boundaries
Result: Wrong service cuts → service A needs to call B for every operation
        → You'll need to merge services later → painful

Rule: Wait until you understand the domain well enough to draw
      stable bounded contexts
```

**5. No DevOps Maturity**
```
If you can't answer YES to all of these, don't do microservices:
□ Can you deploy any service in under 15 minutes?
□ Do you have automated testing per service?
□ Do you have centralized logging?
□ Do you have distributed tracing?
□ Do you have Kubernetes or equivalent?
□ Do you have on-call rotation?
```

### Sam Newman's "Microservices Are Not the Goal"

Microservices are a means to an end. The goals are:
- Independent deployability
- Scalability
- Team autonomy

If you can achieve those goals with a Modular Monolith, you don't need microservices.

### Interview Answer: "Would you use microservices for every project?"

"No. Microservices are justified when you need independent deployability, different scaling characteristics per service, multiple autonomous teams, or different technology stacks. For small teams, early-stage products, or simple domains, a well-structured Modular Monolith delivers most of the benefits without the operational overhead. I'd ask: what problem am I trying to solve? If the answer is 'team scaling' and you have 3 developers, microservices are premature optimization."

---

## 6. SERVICE DECOMPOSITION STRATEGIES

### The Fundamental Challenge

How do you decide where to cut? This is the hardest question in microservices architecture and the most common senior interview topic.

### Strategy 1: Decompose by Business Capability

Identify what your business **does** (capabilities), not how it does it. Each capability = potential service.

```
E-COMMERCE BUSINESS CAPABILITIES:

Product Management
├── Product catalog management
├── Product search
└── Product recommendations

Order Management  
├── Shopping cart
├── Order placement
└── Order fulfillment

Payment Processing
├── Payment authorization
├── Payment capture
└── Refund processing

Customer Management
├── Customer registration
├── Customer profile
└── Customer authentication

Delivery
├── Shipping calculation
├── Carrier integration
└── Delivery tracking
```

Each leaf node is a potential microservice. Business capabilities are **stable** — they don't change even as implementation does. "Payment Processing" as a capability exists regardless of whether you use Stripe, Braintree, or PayPal.

### Strategy 2: Decompose by Subdomain (DDD Approach)

Using Domain-Driven Design, identify subdomains:

```
SUBDOMAINS:
Core Domain (your competitive advantage):
  - Recommendation Engine (ML-powered, unique to you)
  - Pricing Algorithm (dynamic pricing engine)

Supporting Domain (necessary but not differentiating):
  - Order Management
  - Inventory Management

Generic Domain (commodity, could use off-the-shelf):
  - Authentication (use Auth0/Okta)
  - Email Sending (use SendGrid)
  - Payment (use Stripe)
```

**Rule**: Build microservices for Core Domain. Buy SaaS for Generic Domain. Carefully decide for Supporting Domain.

### Strategy 3: Decompose by Verb (Action/Use Case)

```
Actions in an e-commerce system:
- Search Products → Search Service
- Browse Catalog → Catalog Service
- Manage Cart → Cart Service
- Place Order → Order Service
- Process Payment → Payment Service
- Track Delivery → Tracking Service
- Write Review → Review Service
- Get Recommendations → Recommendation Service
```

### Strategy 4: Strangler Fig (Incremental Decomposition)

For migrating a monolith, don't rewrite everything at once. Extract one service at a time:

```
Phase 1: Identify extraction candidates
  - High scalability needs? → Extract first
  - High rate of change? → Extract early
  - Different team ownership? → Extract by team

Phase 2: Extract incrementally
  Monolith → Extract Notification Service (low risk)
           → Extract Product Service (stable domain)
           → Extract Payment Service (high isolation need)
           → Eventually shrink monolith to nothing

Phase 3: Route traffic via API Gateway
  New traffic → New Service
  Old traffic → Monolith (still running)
  Gradually shift traffic
```

### Java Example: Strangler Fig with Spring Cloud Gateway

```java
// Spring Cloud Gateway routes: gradually shift traffic from monolith to new service
spring:
  cloud:
    gateway:
      routes:
        # New: Payment calls go to new payment microservice
        - id: payment-service
          uri: lb://payment-service
          predicates:
            - Path=/api/payments/**
          
        # Old: Everything else still goes to monolith
        - id: monolith
          uri: http://legacy-monolith:8080
          predicates:
            - Path=/**  # Catch-all (lower priority)
```

### Strategy 5: Decompose by Team (Conway's Law)

Conway's Law: "Organizations design systems that mirror their communication structure."

```
If your org looks like this:
┌────────────────┐ ┌────────────────┐ ┌────────────────┐
│  Payments Team │ │  Orders Team   │ │  Catalog Team  │
│  5 engineers   │ │  4 engineers   │ │  6 engineers   │
└────────────────┘ └────────────────┘ └────────────────┘

Your services should look like this:
┌────────────────┐ ┌────────────────┐ ┌────────────────┐
│Payment Service │ │ Order Service  │ │Catalog Service │
└────────────────┘ └────────────────┘ └────────────────┘
```

The Inverse Conway Maneuver: if you want microservices to succeed, **first reorganize teams** to match the desired service boundaries.

### Decomposition Anti-Patterns

**Too Fine-Grained (Nanoservices)**
```
Bad: 
- GetAddressService
- SetAddressService  
- ValidateAddressService
These have too much coupling, should be one AddressService
```

**Too Coarse-Grained (Almost a Monolith)**
```
Bad:
- FrontendService (handles all UI concerns)
- BackendService (handles all backend concerns)
These don't give you independent deployability
```

**Decomposing by Technology Layer**
```
Bad (horizontal slicing):
- DatabaseService
- CacheService  
- BusinessLogicService

Good (vertical slicing by capability):
- OrderService (has its own DB, cache, and logic)
```

### Interview Question: "How would you decompose an Uber-like system?"

```
Approach: Business Capabilities + DDD

Core Services:
1. Rider Service — rider registration, profile, payment methods
2. Driver Service — driver registration, vehicle, availability
3. Trip Service — booking, matching, trip lifecycle (CORE DOMAIN)
4. Pricing Service — surge pricing, fare calculation (CORE DOMAIN)
5. Matching Service — driver-rider matching algorithm (CORE DOMAIN)
6. Notification Service — push notifications, SMS, email (GENERIC)
7. Payment Service — charge rider, pay driver (SUPPORTING)
8. Location Service — real-time location tracking (SUPPORTING)
9. Map Service — routing, ETA calculation (use Google Maps = GENERIC)
10. Review Service — ratings, reviews (SUPPORTING)

Key insight: Trip, Pricing, and Matching are CORE — they're Uber's competitive advantage.
             Others are supporting/generic.
```

---

## 7. BOUNDED CONTEXT

### Simple Explanation

The word "Customer" means different things in different parts of a business:
- To the **Sales team**: a Customer has a name, contact info, and purchase history
- To the **Shipping team**: a Customer has a delivery address and shipping preferences
- To the **Support team**: a Customer has open tickets and support tier

A **Bounded Context** is a linguistic boundary within which a specific domain model applies. Inside this boundary, all terms have precise, consistent meanings.

### Why This Matters

Without bounded contexts:
```
// One "Customer" class tries to be everything to everyone
@Entity
public class Customer {
    // Sales fields
    private String name;
    private String email;
    private List<PurchaseHistory> purchases;
    
    // Shipping fields
    private Address defaultShippingAddress;
    private ShippingPreferences shippingPreferences;
    
    // Support fields
    private SupportTier tier;
    private List<Ticket> openTickets;
    private String internalNotes;
    
    // Billing fields
    private PaymentMethod paymentMethod;
    private BillingAddress billingAddress;
    // ... 50 more fields
}
// This class becomes a God Object — hard to change, always breaking
```

With bounded contexts:
```
// Sales Context
public class Customer {  // Only what Sales needs
    private CustomerId id;
    private String name;
    private Email email;
    private List<Order> orderHistory;
}

// Shipping Context
public class Customer {  // Only what Shipping needs
    private CustomerId id;  // Same ID, different object
    private FullName name;
    private List<ShippingAddress> addresses;
    private ShippingPreferences preferences;
}

// Support Context
public class Customer {  // Only what Support needs
    private CustomerId id;
    private SupportTier tier;
    private String internalNotes;
}
```

Each context has a **lean, precise model** that contains exactly what that part of the business needs.

### Bounded Context = Microservice Boundary

```
┌─────────────────────────────────────────────────────────────────────┐
│                         E-COMMERCE SYSTEM                           │
├─────────────────┬─────────────────┬──────────────────┬─────────────┤
│  Order Context  │ Catalog Context │ Payment Context  │ User Context │
│                 │                 │                  │              │
│ Order           │ Product         │ Payment          │ User         │
│ OrderItem       │ Category        │ PaymentMethod    │ Profile      │
│ Cart            │ Review          │ Transaction      │ Address      │
│ Fulfillment     │ Inventory       │ Refund           │ Preference   │
│                 │                 │                  │              │
│ "Customer" =    │ "Product" =     │ "Customer" =     │ "User" =     │
│ Buyer info      │ Catalog entry   │ Billing profile  │ Auth entity  │
└─────────────────┴─────────────────┴──────────────────┴─────────────┘
           ▲                ▲                  ▲               ▲
           │                │                  │               │
     Order Service    Catalog Service    Payment Service  User Service
           (Microservice = Bounded Context)
```

### Context Mapping — How Bounded Contexts Relate

When two contexts need to communicate, you define their relationship:

**Partnership**: Two contexts evolve together (rare in microservices)

**Shared Kernel**: Small shared model both contexts agree on
```java
// Both Order and Payment share this DTO across context boundary
public record MoneyAmount(BigDecimal amount, Currency currency) {}
```

**Customer-Supplier**: Upstream context provides API, downstream consumes it
```
Order Context (downstream) depends on Catalog Context (upstream)
Catalog doesn't change its API without coordinating with Order
```

**Anti-Corruption Layer (ACL)**: A translation layer that protects your model from external influence
```java
// Order service needs product info from Catalog Service
// But Catalog's model doesn't match Order's model
// ACL translates between them

@Component
public class CatalogServiceAntiCorruptionLayer {
    
    private final CatalogClient catalogClient;
    
    // Translates Catalog's ProductDto → Order's Product concept
    public OrderProduct getProductForOrder(UUID productId) {
        CatalogProductDto catalogProduct = catalogClient.findById(productId);
        
        // ACL: translate external model to our domain model
        return new OrderProduct(
            ProductId.of(catalogProduct.getId()),
            catalogProduct.getDisplayName(),      // their field name
            Money.of(catalogProduct.getListPrice(), // their money representation
                     Currency.USD)
        );
    }
}
```

### Interview: "How do you identify bounded contexts?"

"I look for linguistic boundaries — places where the same word means different things to different people. I run Event Storming workshops with domain experts to identify domain events, and the natural clusters of events become bounded context candidates. I also look at Conway's Law — which teams own which parts of the business? Those team boundaries often reflect natural context boundaries."

### Revision Cheat Sheet
```
Bounded Context = Clear linguistic + responsibility boundary in domain
One Bounded Context ≈ One Microservice (usually)
Same term (Customer) means different things in different contexts
Anti-Corruption Layer: protect your model from external context pollution
Context Map: shows relationships between bounded contexts
```

---

## 8. DDD BASICS FOR BACKEND DEVELOPERS

### What Is Domain-Driven Design?

Domain-Driven Design (DDD) is an approach to software development where the design is driven by the **business domain** — not the technical requirements. Coined by Eric Evans in his 2003 book.

DDD says: before you write code, deeply understand the business domain. Use the same language as domain experts (Ubiquitous Language). Build your code to reflect that understanding.

### Why Backend Developers Need DDD

Without DDD, backends often look like:

```java
// ANEMIC DOMAIN MODEL (anti-pattern) — no business logic in domain
@Entity
public class Order {
    private Long id;
    private String status;      // Just strings — no behavior
    private BigDecimal total;
    // Getters and setters only — NO business logic
}

// ALL business logic dumped into Service classes
@Service  
public class OrderService {
    public void placeOrder(Order order) {
        if (order.getStatus().equals("DRAFT")) {
            // 500 lines of business logic here
            // This service becomes a "God Service"
        }
    }
}
```

With DDD, business logic belongs in the domain:

```java
// RICH DOMAIN MODEL — business logic lives in the domain object
@Entity
public class Order {
    private OrderId id;
    private OrderStatus status;
    private Money total;
    private List<OrderItem> items;

    // Business logic in the model
    public void place() {
        if (!status.isDraft()) {
            throw new InvalidOrderStateException("Can only place draft orders");
        }
        this.status = OrderStatus.PLACED;
        this.placedAt = Instant.now();
        // Raises domain event
        registerEvent(new OrderPlacedEvent(this.id));
    }

    public void cancel(CancellationReason reason) {
        if (status.isFinal()) {
            throw new InvalidOrderStateException("Cannot cancel " + status);
        }
        this.status = OrderStatus.CANCELLED;
        registerEvent(new OrderCancelledEvent(this.id, reason));
    }

    public Money calculateTax(TaxPolicy policy) {
        return policy.calculateTax(this.items, this.shippingAddress);
    }
}
```

### The Building Blocks of DDD (Tactical Patterns)

| Building Block | Purpose | Mutable | Identity |
|---|---|---|---|
| **Entity** | Object with identity that persists over time | Yes | Identity (ID) |
| **Value Object** | Describes characteristics, no identity | No (immutable) | Equality by value |
| **Aggregate** | Cluster of entities/VOs with consistency boundary | Yes | Root entity ID |
| **Domain Event** | Something that happened in the domain | No | Event ID + timestamp |
| **Repository** | Data access abstraction for aggregates | N/A | N/A |
| **Domain Service** | Operations that don't belong to one entity | N/A | N/A |
| **Factory** | Creates complex aggregates | N/A | N/A |

---

## 9. ENTITIES

### Definition

An **Entity** is a domain object that has:
1. **A unique identity** — it has an ID that distinguishes it from all other objects
2. **Lifecycle over time** — it changes state over time, but remains "the same thing"
3. **Equality by identity** — two Orders with the same ID are the same order, even if their contents differ

### The Key Question for Entity

"Is this thing the same thing even if its attributes change?"

- Order #1001 starts as DRAFT, becomes PLACED, then SHIPPED → same Order, different states. **Entity.**
- Two $10 bills → same value, different physical bills. **Value Object** (money doesn't have identity).
- User #42 changes their email → still the same User. **Entity.**
- Address "123 Main St" → no identity, just a description. **Value Object.**

### Java/Spring Boot Entity Implementation

```java
// Entity — has identity, has lifecycle, business logic
@Entity
@Table(name = "orders")
public class Order {

    @Id
    @Column(name = "order_id")
    private UUID id;         // Identity — THIS is what makes it an entity

    @Embedded
    private CustomerId customerId;

    @OneToMany(cascade = CascadeType.ALL, orphanRemoval = true)
    @JoinColumn(name = "order_id")
    private List<OrderItem> items = new ArrayList<>();

    @Enumerated(EnumType.STRING)
    private OrderStatus status;

    @Embedded
    private Money totalAmount;

    @Version  // Optimistic locking — critical for entities
    private Long version;

    private Instant createdAt;
    private Instant updatedAt;

    // Factory method — entities are often created via factory methods
    public static Order create(CustomerId customerId, List<OrderItem> items) {
        Order order = new Order();
        order.id = UUID.randomUUID();  // Generate identity
        order.customerId = customerId;
        order.items = new ArrayList<>(items);
        order.status = OrderStatus.DRAFT;
        order.totalAmount = calculateTotal(items);
        order.createdAt = Instant.now();
        return order;
    }

    // Business behavior belongs in the entity
    public void addItem(Product product, Quantity quantity) {
        validateStatus(OrderStatus.DRAFT);  // Business rule
        items.add(new OrderItem(product.getId(), quantity, product.getPrice()));
        this.totalAmount = recalculateTotal();
    }

    public void submit() {
        validateStatus(OrderStatus.DRAFT);
        if (items.isEmpty()) {
            throw new EmptyOrderException("Cannot submit empty order");
        }
        this.status = OrderStatus.SUBMITTED;
        this.updatedAt = Instant.now();
    }

    // CRITICAL: Entity equality is by IDENTITY
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Order)) return false;
        Order order = (Order) o;
        return Objects.equals(id, order.id);  // Only ID matters!
    }

    @Override
    public int hashCode() {
        return Objects.hash(id);  // Only ID!
    }

    private void validateStatus(OrderStatus expected) {
        if (this.status != expected) {
            throw new InvalidOrderStateException(
                "Expected status " + expected + " but was " + status);
        }
    }
}
```

### Entity ID Design

```java
// Option 1: UUID (most common in microservices)
// Pros: Generated client-side, no DB roundtrip, globally unique
// Cons: Larger (16 bytes vs 8), not sequential (index fragmentation)
@Id
private UUID id;

// Option 2: Auto-increment DB ID
// Pros: Small, sequential (good for B-tree indexes)
// Cons: DB-generated (need DB call), reveals business volume, not portable
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Long id;

// Option 3: Typed Value Object ID (Best practice in DDD)
@Embeddable
public record OrderId(UUID value) {
    public static OrderId generate() {
        return new OrderId(UUID.randomUUID());
    }
    public static OrderId of(UUID value) {
        return new OrderId(value);
    }
}

@Entity
public class Order {
    @EmbeddedId
    private OrderId id;  // Type-safe — can't accidentally pass CustomerId here
}

// Why typed IDs matter:
void processOrder(OrderId orderId, CustomerId customerId) { ... }
// vs.
void processOrder(UUID orderId, UUID customerId) {
    // Easy to accidentally swap these — no compile-time safety
}
```

### Interview Questions on Entities

**Q: What is the difference between an Entity and a Value Object?**

"An Entity has identity and lifecycle — it can change over time but remains the same 'thing' tracked by its ID. Equality is by ID. A Value Object has no identity — it's defined entirely by its attributes, is immutable, and equality is by value comparison. For example, Order is an entity (Order #101 is always Order #101), while Money or Address are Value Objects (two instances of '100 USD' are equivalent and interchangeable)."

---

## 10. VALUE OBJECTS

### Definition

A **Value Object** (VO) is a domain object that:
1. **Has no identity** — it's not tracked by an ID
2. **Is immutable** — once created, it cannot change
3. **Equality by value** — two VOs with same attributes are equal and interchangeable
4. **Describes characteristics** — it describes or measures something in the domain

### Classic Value Objects

```
Money (amount + currency)
Address (street, city, country, zip)
Email (the string "user@example.com")
PhoneNumber
DateRange (startDate + endDate)
Coordinates (latitude + longitude)
Color (RGB values)
```

### Why Immutability Matters for VOs

```java
// BAD: Mutable "value object"
Order order = new Order();
Money price = new Money(100, Currency.USD);
order.setPrice(price);
price.setAmount(200);  // OH NO — order price silently changed!

// GOOD: Immutable value object
public record Money(BigDecimal amount, Currency currency) {
    // Java record: immutable by default!
    
    // Validation in constructor
    public Money {
        Objects.requireNonNull(amount, "amount cannot be null");
        Objects.requireNonNull(currency, "currency cannot be null");
        if (amount.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("Amount cannot be negative");
        }
    }
    
    // Operations return NEW instances — never mutate
    public Money add(Money other) {
        assertSameCurrency(other);
        return new Money(this.amount.add(other.amount), this.currency);
    }
    
    public Money multiply(int factor) {
        return new Money(this.amount.multiply(BigDecimal.valueOf(factor)), this.currency);
    }
    
    public boolean isGreaterThan(Money other) {
        assertSameCurrency(other);
        return this.amount.compareTo(other.amount) > 0;
    }
    
    private void assertSameCurrency(Money other) {
        if (!this.currency.equals(other.currency)) {
            throw new CurrencyMismatchException(this.currency, other.currency);
        }
    }
}
```

### Persistence of Value Objects with Spring/JPA

```java
// Option 1: @Embeddable — store in same table as entity
@Embeddable
public class Address {
    @Column(name = "street_line1")
    private String streetLine1;
    
    @Column(name = "city")
    private String city;
    
    @Column(name = "country_code")
    private String countryCode;
    
    @Column(name = "postal_code")
    private String postalCode;
    
    // Private constructor enforces use of factory
    private Address() {}
    
    public static Address of(String street, String city, 
                             String country, String zip) {
        Address addr = new Address();
        addr.streetLine1 = requireNonNull(street);
        addr.city = requireNonNull(city);
        addr.countryCode = requireNonNull(country);
        addr.postalCode = requireNonNull(zip);
        return addr;
    }
    
    // Equality by VALUE
    @Override
    public boolean equals(Object o) {
        if (!(o instanceof Address)) return false;
        Address a = (Address) o;
        return Objects.equals(streetLine1, a.streetLine1) &&
               Objects.equals(city, a.city) &&
               Objects.equals(countryCode, a.countryCode) &&
               Objects.equals(postalCode, a.postalCode);
        // Note: NO ID comparison — all fields!
    }
}

// Usage in Entity:
@Entity
public class Order {
    @Embedded
    @AttributeOverrides({
        @AttributeOverride(name = "streetLine1", 
                           column = @Column(name = "shipping_street"))
    })
    private Address shippingAddress;
    
    @Embedded
    @AttributeOverrides({
        @AttributeOverride(name = "streetLine1", 
                           column = @Column(name = "billing_street"))
    })
    private Address billingAddress;
}
```

### Value Objects as Self-Validating Types

This is a production pattern that eliminates entire categories of bugs:

```java
// Without Value Object: primitives everywhere
public void createUser(String email, String phone, String countryCode) {
    // Easy to swap arguments accidentally:
    createUser(phone, email, countryCode);  // Compiles! But wrong!
}

// With Value Objects: type safety
public record Email(String value) {
    public Email {
        if (!value.matches("^[A-Za-z0-9+_.-]+@(.+)$")) {
            throw new InvalidEmailException(value);
        }
        value = value.toLowerCase();  // Normalize
    }
}

public record PhoneNumber(String value) {
    public PhoneNumber {
        if (!value.matches("^\\+[1-9]\\d{1,14}$")) {
            throw new InvalidPhoneException(value);
        }
    }
}

public void createUser(Email email, PhoneNumber phone, CountryCode country) {
    // Now swapping email and phone is a COMPILE ERROR
    // And the values are already validated
}
```

---

## 11. AGGREGATES

### Definition

An **Aggregate** is the most important DDD concept for microservices. It is:

- A **cluster** of domain objects (entities + value objects) treated as a **single unit** for data changes
- Every aggregate has one **Aggregate Root** (an entity) that is the entry point for all operations
- The aggregate root **enforces invariants** — business rules that must always be true
- All access to objects inside an aggregate must go through the **root**
- The aggregate is the **transaction boundary** — you load and save an entire aggregate atomically

### The Aggregate Root Rule

```
┌─────────────────────────────────────────────────┐
│              ORDER AGGREGATE                    │
│                                                 │
│  ┌────────────────────────────────────────┐     │
│  │  Order (Aggregate Root)                │     │
│  │  - OrderId (identity)                  │     │
│  │  - OrderStatus                         │     │
│  │  - place() / cancel() / ship()         │     │
│  │                                        │     │
│  │  ┌─────────────────────────────────┐   │     │
│  │  │ OrderItem (Entity inside agg.)  │   │     │
│  │  │ - OrderItemId                   │   │     │
│  │  │ - ProductId (ref to ext. agg.)  │   │     │
│  │  │ - Quantity (Value Object)       │   │     │
│  │  │ - Price (Value Object)          │   │     │
│  │  └─────────────────────────────────┘   │     │
│  │  ┌─────────────────────────────────┐   │     │
│  │  │ ShippingAddress (Value Object)  │   │     │
│  │  └─────────────────────────────────┘   │     │
│  └────────────────────────────────────────┘     │
│                                                 │
│  ❌ OUTSIDE CODE CANNOT access OrderItem directly│
│  ✅ Must call order.addItem(), order.removeItem()│
└─────────────────────────────────────────────────┘
```

### Aggregate Design Rules

**Rule 1: Reference other aggregates by ID only**
```java
@Entity
public class Order {
    @EmbeddedId
    private OrderId id;
    
    // ✅ Reference Product aggregate by ID (not by @ManyToOne)
    private ProductId productId;
    
    // ❌ WRONG: Don't hold reference to another aggregate
    // @ManyToOne
    // private Product product;  // Creates coupling between aggregates
}
```

**Rule 2: One transaction = one aggregate**
```java
// ✅ Correct: One aggregate per transaction
@Transactional
public void placeOrder(PlaceOrderCommand cmd) {
    Order order = orderRepository.findById(cmd.getOrderId())
        .orElseThrow(OrderNotFoundException::new);
    order.place();  // All changes within one aggregate
    orderRepository.save(order);
    // Publish domain event for cross-aggregate coordination
    eventPublisher.publish(order.domainEvents());
}

// ❌ Wrong: Two aggregates in one transaction
@Transactional
public void placeOrder(PlaceOrderCommand cmd) {
    Order order = orderRepository.findById(cmd.getOrderId()).orElseThrow();
    Inventory inventory = inventoryRepository.findById(cmd.getProductId()).orElseThrow();
    order.place();
    inventory.reserve(cmd.getQuantity());  // Two aggregates = coupling!
    // This creates a distributed transaction problem
}
```

**Rule 3: Keep aggregates small**
```java
// BAD: Giant aggregate
public class Customer {
    // Identity
    private CustomerId id;
    // Pulls in ALL related entities
    private List<Order> orders;        // Could be thousands!
    private List<Address> addresses;
    private List<PaymentMethod> paymentMethods;
    private List<Review> reviews;
    // Loading this Customer loads ALL their orders - performance disaster
}

// GOOD: Small focused aggregate
public class Customer {
    private CustomerId id;
    private String email;
    private CustomerName name;
    private CustomerStatus status;
    // Orders, Reviews, etc. are SEPARATE aggregates
    // They reference Customer by CustomerId
}

public class Order {
    private OrderId id;
    private CustomerId customerId;   // Reference by ID, not by object
    // ...
}
```

### Complete Aggregate Example

```java
// Order Aggregate — complete production-ready implementation
@Entity
@Table(name = "orders")
public class Order extends AbstractAggregateRoot<Order> {

    @EmbeddedId
    private OrderId id;

    @Embedded
    private CustomerId customerId;

    @OneToMany(cascade = CascadeType.ALL, orphanRemoval = true, fetch = FetchType.EAGER)
    @JoinColumn(name = "order_id")
    private List<OrderLine> lines = new ArrayList<>();

    @Enumerated(EnumType.STRING)
    private OrderStatus status;

    @Embedded
    @AttributeOverrides({...})
    private Money totalAmount;

    @Version
    private Long version;  // Optimistic locking

    // INVARIANT: An order must have at least one line to be placed
    // INVARIANT: Total must equal sum of line amounts
    // INVARIANT: Can only cancel orders not yet shipped

    protected Order() {} // JPA requires no-arg constructor

    public static Order create(CustomerId customerId) {
        Order o = new Order();
        o.id = OrderId.generate();
        o.customerId = customerId;
        o.status = OrderStatus.DRAFT;
        o.totalAmount = Money.ZERO_USD;
        o.registerEvent(new OrderCreatedEvent(o.id, customerId));
        return o;
    }

    public void addLine(ProductId productId, Quantity qty, Money unitPrice) {
        requireStatus(OrderStatus.DRAFT, "add line to");
        
        // Business rule: max 50 lines per order
        if (lines.size() >= 50) {
            throw new OrderLineLimitExceededException(id);
        }
        
        // Check if product already in order — merge lines
        lines.stream()
            .filter(l -> l.getProductId().equals(productId))
            .findFirst()
            .ifPresentOrElse(
                existing -> existing.increaseQuantity(qty),
                () -> lines.add(OrderLine.create(id, productId, qty, unitPrice))
            );
        
        recalculateTotal();
    }

    public void removeLine(OrderLineId lineId) {
        requireStatus(OrderStatus.DRAFT, "remove line from");
        lines.removeIf(l -> l.getId().equals(lineId));
        recalculateTotal();
    }

    public void place() {
        requireStatus(OrderStatus.DRAFT, "place");
        if (lines.isEmpty()) {
            throw new EmptyOrderException(id);
        }
        this.status = OrderStatus.PLACED;
        registerEvent(new OrderPlacedEvent(id, customerId, totalAmount, lines));
    }

    public void confirm(PaymentTransactionId paymentId) {
        requireStatus(OrderStatus.PLACED, "confirm");
        this.status = OrderStatus.CONFIRMED;
        registerEvent(new OrderConfirmedEvent(id, paymentId));
    }

    public void cancel(CancellationReason reason) {
        if (status == OrderStatus.SHIPPED || status == OrderStatus.DELIVERED) {
            throw new CannotCancelShippedOrderException(id);
        }
        this.status = OrderStatus.CANCELLED;
        registerEvent(new OrderCancelledEvent(id, reason));
    }

    private void requireStatus(OrderStatus required, String operation) {
        if (this.status != required) {
            throw new InvalidOrderStateException(
                "Cannot " + operation + " order in status " + status +
                ". Required: " + required);
        }
    }

    private void recalculateTotal() {
        this.totalAmount = lines.stream()
            .map(OrderLine::getLineTotal)
            .reduce(Money.ZERO_USD, Money::add);
    }

    // Equality by identity
    @Override
    public boolean equals(Object o) {
        if (!(o instanceof Order)) return false;
        return Objects.equals(id, ((Order) o).id);
    }

    @Override
    public int hashCode() { return Objects.hash(id); }
}

// AbstractAggregateRoot from Spring Data — handles domain events
// registerEvent() accumulates events
// @DomainEvents and @AfterDomainEventPublication hooks
```

### Repository for Aggregate

```java
// Repository works at the aggregate level — never at entity/VO level
public interface OrderRepository extends JpaRepository<Order, OrderId> {
    
    Optional<Order> findByIdAndCustomerId(OrderId id, CustomerId customerId);
    
    @Query("SELECT o FROM Order o WHERE o.status = :status " +
           "AND o.createdAt < :before")
    List<Order> findStaleOrders(
        @Param("status") OrderStatus status,
        @Param("before") Instant before);
    
    // No repository for OrderLine — accessed only through Order
}
```

---

## 12. DOMAIN EVENTS

### Definition

A **Domain Event** is a record of something significant that happened in the domain. It:
- Is named in **past tense** (OrderPlaced, PaymentProcessed, CustomerRegistered)
- Is **immutable** — it happened, you can't change history
- Contains all data needed to understand what happened
- Is the primary way aggregates communicate across bounded contexts

### Why Domain Events Are Critical for Microservices

Without domain events, services must synchronously call each other:

```
// WITHOUT Domain Events: Tight coupling
Order Service places order → synchronously calls:
  → Inventory Service (reserve stock)
  → Notification Service (send email)
  → Analytics Service (record event)
  → Loyalty Service (award points)

Problem: If Notification Service is down, order placement fails!
Problem: Order Service must know about all downstream consumers
Problem: Can't add new consumers without changing Order Service
```

With domain events:

```
// WITH Domain Events: Loose coupling
Order Service places order → publishes OrderPlaced event → returns success

Independently (async):
  → Inventory Service consumes OrderPlaced → reserves stock
  → Notification Service consumes OrderPlaced → sends email
  → Analytics Service consumes OrderPlaced → records event
  → Loyalty Service consumes OrderPlaced → awards points

Benefit: Order Service doesn't know/care about consumers
Benefit: Notification Service being down doesn't affect order placement
Benefit: Add new consumer (Fraud Detection) without touching Order Service
```

### Implementation: Domain Events in Spring Boot

```java
// Domain Event — immutable record of what happened
public record OrderPlacedEvent(
    UUID eventId,
    Instant occurredOn,
    OrderId orderId,
    CustomerId customerId,
    Money totalAmount,
    List<OrderLineSnapshot> lines
) {
    // Factory method
    public static OrderPlacedEvent from(Order order) {
        return new OrderPlacedEvent(
            UUID.randomUUID(),
            Instant.now(),
            order.getId(),
            order.getCustomerId(),
            order.getTotalAmount(),
            order.getLines().stream()
                .map(OrderLineSnapshot::from)
                .collect(toList())
        );
    }
}

// Aggregate registers events
public class Order extends AbstractAggregateRoot<Order> {
    
    public void place() {
        requireStatus(OrderStatus.DRAFT, "place");
        if (lines.isEmpty()) throw new EmptyOrderException(id);
        this.status = OrderStatus.PLACED;
        
        // Register event — will be published after successful save
        registerEvent(OrderPlacedEvent.from(this));
    }
}

// Spring Data publishes events after repository.save() completes
// (Transactional consistency: event only fires if DB save succeeds)
@Service
@Transactional
public class PlaceOrderUseCase {
    
    private final OrderRepository orderRepository;
    
    public void execute(PlaceOrderCommand cmd) {
        Order order = orderRepository.findById(cmd.getOrderId()).orElseThrow();
        order.place();
        orderRepository.save(order);
        // Spring Data calls @DomainEvents on Order, publishes events
        // ApplicationEventPublisher fires them
    }
}

// Event Listener — in same service (local/in-process events)
@Component
@Transactional(propagation = Propagation.REQUIRES_NEW)
public class OrderPlacedEventHandler {
    
    @EventListener
    public void handle(OrderPlacedEvent event) {
        // Could relay to Kafka for external consumption
        kafkaTemplate.send("order.placed", event.orderId().toString(),
            objectMapper.writeValueAsString(event));
    }
}
```

### Outbox Pattern — Reliable Domain Event Publishing

This is a critical production pattern. The problem:

```
// THE PROBLEM:
@Transactional
public void placeOrder(PlaceOrderCommand cmd) {
    Order order = ...;
    order.place();
    orderRepository.save(order);           // Step 1: DB write
    kafkaTemplate.send("order.placed", ...) // Step 2: Kafka publish
    
    // What if Kafka is down between Step 1 and Step 2?
    // Order is saved but event never published → INCONSISTENCY
}
```

The Outbox Pattern solves this:

```java
// OUTBOX PATTERN — Atomic write to DB + event table
@Entity
@Table(name = "outbox_events")
public class OutboxEvent {
    @Id
    private UUID id;
    private String aggregateType;  // "Order"
    private String aggregateId;    // order UUID
    private String eventType;      // "OrderPlacedEvent"
    private String payload;        // JSON
    private Instant createdAt;
    private boolean published;     // false initially
}

@Service
@Transactional
public class PlaceOrderUseCase {
    
    public void execute(PlaceOrderCommand cmd) {
        Order order = orderRepository.findById(cmd.getOrderId()).orElseThrow();
        order.place();
        orderRepository.save(order);
        
        // Write event to SAME DATABASE in SAME TRANSACTION
        OutboxEvent outboxEvent = OutboxEvent.builder()
            .id(UUID.randomUUID())
            .aggregateType("Order")
            .aggregateId(order.getId().toString())
            .eventType("OrderPlacedEvent")
            .payload(objectMapper.writeValueAsString(OrderPlacedEvent.from(order)))
            .createdAt(Instant.now())
            .published(false)
            .build();
        outboxEventRepository.save(outboxEvent);
        
        // Both saved atomically — either both commit or both rollback
    }
}

// Separate poller reads outbox table and publishes to Kafka
@Component
@Scheduled(fixedDelay = 100) // every 100ms
public class OutboxPoller {
    
    @Transactional
    public void pollAndPublish() {
        List<OutboxEvent> unpublished = 
            outboxEventRepository.findUnpublished();
        
        for (OutboxEvent event : unpublished) {
            try {
                kafkaTemplate.send(
                    topicFor(event.getEventType()),
                    event.getAggregateId(),
                    event.getPayload()
                ).get(5, TimeUnit.SECONDS);
                
                event.markAsPublished();
                outboxEventRepository.save(event);
            } catch (Exception e) {
                log.error("Failed to publish event {}", event.getId(), e);
                // Will retry on next poll
            }
        }
    }
}
```

### Interview: "How do you ensure domain events are reliably published?"

"Use the Outbox Pattern. Instead of publishing directly to Kafka in the same transaction as the DB write, write the event to an outbox table in the same database transaction. A separate poller (or CDC tool like Debezium) reads unpublished events and publishes to Kafka. This guarantees: if the DB commit succeeds, the event will eventually be published. If the DB rolls back, no event is published. Debezium (Change Data Capture) is a production-grade alternative to polling the outbox table."

---

## 13. DATABASE PER SERVICE PATTERN

### Definition

Every microservice owns its own database — and **no other service can directly access it**. External services must go through the service's API.

```
┌──────────────────────────────────────────────────────────────┐
│                    DATABASE PER SERVICE                      │
│                                                              │
│  ┌────────────────┐     ┌────────────────┐                  │
│  │ Order Service  │     │Payment Service │                  │
│  │                │     │                │                  │
│  │    ┌───────┐   │     │   ┌───────┐    │                  │
│  │    │Orders │   │     │   │Payments│   │                  │
│  │    │DB     │   │     │   │DB     │    │                  │
│  │    └───────┘   │     │   └───────┘    │                  │
│  └────────────────┘     └────────────────┘                  │
│                                                              │
│  ❌ Payment Service CANNOT query Orders DB directly          │
│  ✅ Must call Order Service REST API                         │
└──────────────────────────────────────────────────────────────┘
```

### Why This Matters

Without Database per Service:
```sql
-- Payment Service trying to "query orders directly" 
-- This is the shared database anti-pattern
SELECT o.total_amount, o.customer_id
FROM orders_schema.orders o  -- ← Accessing another service's data!
WHERE o.id = ?

-- Now Payment is coupled to Orders DB schema
-- Orders team can't rename a column without breaking Payment
-- Orders team can't change DB technology without coordinating with Payment
```

### What "Database" Means Here

"Database" doesn't mean "one schema per service on the same server." It means:

| Level | Example | Notes |
|---|---|---|
| **Separate DB server** | Order: PostgreSQL instance, Payment: MySQL instance | Full isolation, best for production |
| **Separate schema** | All on one PostgreSQL server, but `orders_schema`, `payments_schema` | Acceptable, reduces infra cost |
| **Separate DB type** | Order: PostgreSQL, Catalog: MongoDB, Cart: Redis | Polyglot persistence — right tool for the job |

### Polyglot Persistence — Right Tool for Each Service

```
Order Service      → PostgreSQL (relational, ACID transactions)
Product Catalog    → MongoDB (flexible schema, nested documents)
Session/Cart       → Redis (key-value, fast, TTL support)
Search             → Elasticsearch (full-text search, faceted filtering)
Recommendations    → Cassandra (time-series, high write throughput)
Graph (social)     → Neo4j (graph relationships)
Analytics          → ClickHouse/BigQuery (columnar, analytical queries)
```

### Spring Boot: Separate DataSource per Service

```yaml
# order-service/application.yml
spring:
  datasource:
    url: jdbc:postgresql://order-db:5432/orderdb
    username: ${DB_USER}
    password: ${DB_PASSWORD}
  jpa:
    hibernate:
      ddl-auto: validate  # Use Flyway/Liquibase for migrations

# payment-service/application.yml
spring:
  datasource:
    url: jdbc:postgresql://payment-db:5432/paymentdb
    username: ${DB_USER}
    password: ${DB_PASSWORD}
```

### The Data Duplication Challenge

Database per Service means you often need data from another service. Solutions:

**Option 1: Synchronous API Call**
```java
// Order Service needs customer name from User Service
@Service
public class OrderQueryService {
    
    private final UserServiceClient userServiceClient;
    
    public OrderDetailsDto getOrderDetails(OrderId orderId) {
        Order order = orderRepository.findById(orderId).orElseThrow();
        CustomerDto customer = userServiceClient.getCustomer(order.getCustomerId());
        
        return OrderDetailsDto.builder()
            .order(order)
            .customerName(customer.getFullName())
            .build();
    }
}
// Con: Coupling, latency, availability dependency
```

**Option 2: Event-Driven Data Replication (CQRS Read Model)**
```java
// Order Service subscribes to User events and caches customer names locally
@KafkaListener(topics = "user.profile.updated")
public void handleUserProfileUpdate(UserProfileUpdatedEvent event) {
    // Store a local copy of customer data in order service's DB
    CustomerSnapshot snapshot = CustomerSnapshot.builder()
        .customerId(event.getUserId())
        .fullName(event.getFullName())
        .email(event.getEmail())
        .updatedAt(event.getOccurredOn())
        .build();
    customerSnapshotRepository.save(snapshot);
}

// Now Order Service can join locally without network call
public OrderDetailsDto getOrderDetails(OrderId orderId) {
    Order order = orderRepository.findById(orderId).orElseThrow();
    CustomerSnapshot customer = customerSnapshotRepository
        .findByCustomerId(order.getCustomerId()).orElseThrow();
    return OrderDetailsDto.of(order, customer);
}
// Pro: No runtime dependency on User Service
// Con: Eventual consistency (snapshot may be slightly stale)
```

### Interview: "How do you handle queries that span multiple services?"

"There are three main approaches. First, the API Composition pattern: the client or a BFF makes multiple service calls and assembles the result. Second, the CQRS read model with event-driven replication: services subscribe to events from other services and maintain local denormalized read models. Third, for analytics/reporting, a separate data warehouse that consumes from all services via CDC or event streaming. I choose based on freshness requirements and query complexity. For user-facing queries needing near-real-time data, API composition. For analytical reports, a data warehouse."

---

## 14. SHARED DATABASE ANTI-PATTERN

### What It Is

Multiple microservices accessing the same database directly. This is the most common mistake teams make when adopting microservices.

```
┌────────────────────────────────────────────────────────────────┐
│               SHARED DATABASE ANTI-PATTERN                     │
│                                                                │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐           │
│  │Order Service │ │Payment Svc   │ │Catalog Svc   │           │
│  │              │ │              │ │              │           │
│  └──────┬───────┘ └──────┬───────┘ └──────┬───────┘           │
│         │                │                │                   │
│         └────────────────┴────────────────┘                   │
│                          │                                    │
│                   ┌──────▼──────┐                             │
│                   │  SHARED DB  │                             │
│                   │(one schema) │                             │
│                   └─────────────┘                             │
│                                                               │
│  ALL services read/write same tables                          │
└────────────────────────────────────────────────────────────────┘
```

### Why It's Terrible (5 Reasons)

**1. Schema Change Coupling**
```sql
-- Orders team wants to rename column
ALTER TABLE orders RENAME COLUMN total TO total_amount;
-- Now Payment Service is broken because it queries "total"
-- Need to coordinate with Payment team before deploying
-- This kills independent deployability
```

**2. Data Model Coupling**
```java
// Payment Service accessing Order's internal schema
SELECT * FROM order_items WHERE order_id = ?
-- Payment now depends on Order's internal data structure
-- Orders can't refactor their schema without breaking Payment
```

**3. Operational Coupling**
```
One service with bad query can bring down the shared DB
→ All services slow down
One service migrates to new schema version
→ Must coordinate with all other services simultaneously
```

**4. Scalability Coupling**
```
Can't scale Order DB independently of Payment DB
Can't choose different DB technology for different services
(Orders might benefit from PostgreSQL, Catalog from MongoDB)
```

**5. Undermines Service Autonomy**
```
"Database per Service" is how services enforce ownership
Shared DB means: no real service boundaries exist
You have a distributed monolith (worst of both worlds)
```

### How to Detect Shared Database Anti-Pattern

```
Warning signs:
□ Service A's codebase has @Entity classes from Service B's domain
□ Services share a single application.yml datasource URL
□ Database has tables owned by multiple services (no schema separation)
□ A schema migration requires coordinating across 3+ teams
□ Developers say "we just query the orders table directly"
```

### How to Fix It (Migration Strategy)

```
Step 1: Add an ACL (Anti-Corruption Layer)
  - Create an API in Service A for data Service B was querying directly
  - Change Service B to call the API instead of the DB

Step 2: Separate the schemas
  - Move tables to service-specific schemas
  - Update services to only connect to their own schema

Step 3: Separate the databases
  - Create separate DB instances
  - Change connection strings

Step 4: Handle cross-service queries via events or API composition
```

---

## 15. STATELESS SERVICES

### Definition

A **stateless service** does not store any client session state between requests. Every request contains all the information needed to process it. The server treats each request independently.

```
STATEFUL SERVICE (BAD):
Client → POST /login → Server stores session in memory → SessionID=ABC
Client → POST /checkout → Server needs SessionID=ABC in memory
         If load balancer routes to different server → SESSION NOT FOUND → Error

STATELESS SERVICE (GOOD):
Client → POST /login → Server returns JWT token
Client → POST /checkout + JWT → ANY server validates JWT and processes request
         Load balancer can route to any server → Always works
```

### Why Stateless Services Matter for Microservices

```
Stateless services → Easy horizontal scaling
  Add 10 instances → all identical, no state to synchronize

Stateful services → Scaling nightmare
  Add instance → need to replicate session state
  → Sticky sessions (defeats load balancing purpose)
  → Shared session store (single point of failure)
```

### Making Services Stateless

```java
// STATEFUL (bad): storing user data in memory
@RestController
public class CartController {
    
    // ❌ STATE IN MEMORY: crashes lose all carts, doesn't scale
    private final Map<String, Cart> carts = new ConcurrentHashMap<>();
    
    @PostMapping("/cart/add")
    public void addToCart(@RequestHeader("User-Id") String userId, 
                          @RequestBody CartItem item) {
        carts.computeIfAbsent(userId, k -> new Cart()).addItem(item);
    }
}

// STATELESS (good): all state in external store (Redis)
@RestController
public class CartController {
    
    private final CartRepository cartRepository;  // Backed by Redis
    
    // ✅ State in Redis — any instance can serve any request
    @PostMapping("/cart/add")
    public void addToCart(@RequestHeader("User-Id") String userId,
                          @RequestBody CartItem item) {
        Cart cart = cartRepository.findByUserId(userId)
            .orElse(Cart.empty(userId));
        cart.addItem(item);
        cartRepository.save(cart);  // Saved to Redis, not in-memory
    }
}

// Cart in Redis
@RedisHash(value = "cart", timeToLive = 86400)  // 24-hour TTL
public class Cart {
    @Id
    private String userId;
    private List<CartItem> items = new ArrayList<>();
    // ...
}
```

### JWT: The Stateless Authentication Solution

```java
// JWT carries all needed auth state in the token itself
// No server-side session storage needed

// JWT structure: header.payload.signature
// Payload contains: userId, roles, expiry, issuer

@Component
public class JwtTokenProvider {
    
    @Value("${jwt.secret}")
    private String jwtSecret;
    
    @Value("${jwt.expiration-ms}")
    private long jwtExpirationMs;
    
    public String generateToken(UserDetails userDetails) {
        return Jwts.builder()
            .setSubject(userDetails.getUsername())
            .claim("roles", userDetails.getAuthorities())
            .setIssuedAt(new Date())
            .setExpiration(new Date(System.currentTimeMillis() + jwtExpirationMs))
            .signWith(getSigningKey(), SignatureAlgorithm.HS256)
            .compact();
    }
    
    public boolean validateToken(String token) {
        try {
            Jwts.parserBuilder()
                .setSigningKey(getSigningKey())
                .build()
                .parseClaimsJws(token);
            return true;
        } catch (JwtException e) {
            return false;
        }
    }
    
    public String getUsernameFromToken(String token) {
        return Jwts.parserBuilder()
            .setSigningKey(getSigningKey())
            .build()
            .parseClaimsJws(token)
            .getBody()
            .getSubject();
    }
}
```

---

## 16. SERVICE AUTONOMY

### Definition

Service autonomy means a microservice can:
1. **Deploy independently** without coordinating with other services
2. **Fail independently** without causing cascading failures
3. **Scale independently** without affecting other services
4. **Evolve independently** — change its technology or schema without breaking consumers

### Four Pillars of Service Autonomy

**1. Independent Deployment**
```
Measure: Can you deploy Service A without touching Service B?
Violation: Service A's new version requires Service B to be updated simultaneously
Fix: API versioning, backwards-compatible changes, consumer-driven contract testing
```

**2. Loose Coupling**
```java
// TIGHT COUPLING: Order Service has compile dependency on Inventory DTO
// If InventoryService team changes their DTO, Order breaks
import com.company.inventoryservice.dto.StockCheckResponse; // ← coupling!

// LOOSE COUPLING: Define your own types, translate at the boundary
// Order Service defines its own view of what it needs from inventory
public record StockAvailability(ProductId productId, int availableQty) {}

@Component
public class InventoryServiceAdapter {
    public StockAvailability checkStock(ProductId productId) {
        // HTTP call to inventory service
        // Translate their response to OUR type
        InventoryResponse response = inventoryClient.checkStock(productId.toString());
        return new StockAvailability(productId, response.getQuantityOnHand());
    }
}
```

**3. Data Ownership**
```
Each service fully owns its data
No direct DB access from other services
Data changes go through the owning service's API
This makes refactoring internal data models safe
```

**4. Technology Independence**
```
Order Service: Java 21, Spring Boot 3, PostgreSQL
Recommendation Service: Python 3.11, FastAPI, Cassandra
Notification Service: Node.js, Express, MongoDB
These teams make technology choices independently
```

### API Versioning for Independent Evolution

```java
// Support multiple API versions simultaneously
// Old clients on v1, new clients on v2 — both work at same time

@RestController
@RequestMapping("/api/v1/orders")
public class OrderControllerV1 {
    
    @PostMapping
    public ResponseEntity<OrderResponseV1> createOrder(
            @RequestBody CreateOrderRequestV1 request) {
        // V1 implementation
    }
}

@RestController
@RequestMapping("/api/v2/orders")
public class OrderControllerV2 {
    
    @PostMapping
    public ResponseEntity<OrderResponseV2> createOrder(
            @RequestBody CreateOrderRequestV2 request) {
        // V2 with new fields, new behaviors
        // V1 still works! Old consumers not broken
    }
}

// Or via Accept header versioning:
@GetMapping(value = "/orders/{id}", 
            produces = "application/vnd.company.order-v1+json")
public OrderResponseV1 getOrderV1(@PathVariable UUID id) { ... }

@GetMapping(value = "/orders/{id}",
            produces = "application/vnd.company.order-v2+json")  
public OrderResponseV2 getOrderV2(@PathVariable UUID id) { ... }
```

---

## 17. DISTRIBUTED SYSTEMS BASICS

### What Changes When You Go Distributed

In a monolith, function calls are:
- Reliable (no network)
- Fast (nanoseconds)
- Atomic (same JVM, same transaction)
- Simple error handling (try/catch)

In a distributed system:
- **Network is unreliable** — packets drop, connections time out
- **Latency is variable** — 1ms to 10 seconds, unpredictably
- **Partial failure is possible** — service A processes request, service B crashes before responding
- **Clocks are not synchronized** — two servers disagree on current time
- **Order is not guaranteed** — messages may arrive out of order

### Fallacies of Distributed Computing (Peter Deutsch, 1994)

Eight assumptions developers wrongly make about distributed systems:

| # | Fallacy | Reality |
|---|---|---|
| 1 | The network is reliable | Networks drop packets, connections timeout |
| 2 | Latency is zero | Network adds 1-100ms typically |
| 3 | Bandwidth is infinite | Limited bandwidth, especially in cloud |
| 4 | The network is secure | Needs TLS, authentication, authorization |
| 5 | Topology doesn't change | Services come and go, IPs change |
| 6 | There is one administrator | Multiple teams, multiple network segments |
| 7 | Transport cost is zero | Serialization, network transfer costs |
| 8 | The network is homogeneous | Multiple network segments, protocols |

### The Two Generals Problem

The classic illustration of distributed systems impossibility:

```
Two armies (services) need to coordinate an attack:
Army A sends message to Army B: "Attack at dawn"
Army B acknowledges: "Confirmed"

But Army A's messenger might not arrive
And Army B's acknowledgment might not arrive

Neither can be 100% sure the other received the message

→ This is WHY distributed systems have "at-least-once" delivery
→ This is WHY we need idempotency (same message processed twice = OK)
→ This is WHY we have acknowledgment protocols in Kafka
```

### Handling Partial Failures in Spring Boot

```java
// Problem: Order Service calls Payment Service
// Payment Service processes the charge but response is lost in the network
// Order Service gets a timeout exception
// Did payment go through? We don't know!

@Service
public class OrderService {
    
    private final PaymentServiceClient paymentClient;
    private final OrderRepository orderRepository;
    
    @Transactional
    public OrderConfirmation placeOrder(PlaceOrderCommand cmd) {
        Order order = buildOrder(cmd);
        orderRepository.save(order);
        
        try {
            // This might timeout AFTER payment is processed
            PaymentResult payment = paymentClient.charge(
                order.getId(),
                order.getTotalAmount()
            );
            order.confirmPayment(payment.getTransactionId());
            
        } catch (FeignException.GatewayTimeout e) {
            // Did payment go through or not?
            // Option 1: Query payment service for status by order ID
            // Option 2: Use idempotency key — safe to retry
            order.markPaymentPending();
            // Schedule background job to check payment status
            paymentStatusChecker.scheduleCheck(order.getId());
        }
        
        return OrderConfirmation.from(order);
    }
}
```

---

## 18. CAP THEOREM

### Simple Explanation First

Imagine a distributed database across two data centers (Node A and Node B). A network failure disconnects them. What happens when a user writes data?

You must choose:
- **Stop accepting writes** (sacrifice Availability) to maintain Consistency
- **Accept writes on both nodes** (sacrifice Consistency) to maintain Availability

You can **never guarantee both** during a network partition.

This is CAP.

### Formal Definition

**C — Consistency**: Every read receives the most recent write, or an error. (Not the same as ACID Consistency!)

**A — Availability**: Every request receives a response (not necessarily the most recent data). The system is always responsive.

**P — Partition Tolerance**: The system continues operating despite network partitions (dropped messages between nodes).

### The Hard Truth About CAP

**P (Partition Tolerance) is NOT optional in microservices.** Networks WILL partition. You must tolerate it. The real choice is between **C and A during a partition**.

```
CAP Choice in Practice:
┌───────────┬────────────────────────────────────────────────────────┐
│ CP system │ During partition: refuse requests (error)              │
│           │ Guarantee: if you get data, it's current               │
│ Examples: │ HBase, Zookeeper, etcd, Consul                         │
├───────────┼────────────────────────────────────────────────────────┤
│ AP system │ During partition: serve stale data                     │
│           │ Guarantee: always returns something                    │
│ Examples: │ Cassandra, DynamoDB, CouchDB, Riak                     │
├───────────┼────────────────────────────────────────────────────────┤
│ CA system │ Not possible in distributed systems (if P happens)     │
│ (theory)  │ Only in single-node or LAN systems                     │
│ Examples: │ Traditional single-node PostgreSQL (no distribution)   │
└───────────┴────────────────────────────────────────────────────────┘
```

### CAP in Microservices: Real Service Examples

```
Banking Account Balance → CP
  Must be consistent. During network partition, refuse reads rather than
  show stale balance.

Shopping Cart → AP  
  Better to show items (possibly stale) than empty cart.
  User can always refresh. Availability > Consistency.

Product Inventory Count → AP (with business compensation)
  Show "10 in stock" even if slightly stale. Accept order.
  If oversold: apologize, offer discount, or cancel later.
  Better than refusing all orders during a partition.

Payment Processing → CP
  Must not double-charge. During partition, fail safely.
  Availability can be sacrificed for consistency.
```

### PACELC — Extension of CAP (More Realistic)

CAP only talks about partitions. PACELC extends to normal operation:

```
PAC: If Partition: choose Availability or Consistency
ELC: Else (no partition): choose Latency or Consistency

Real trade-off: Most of the time (no partition), you choose:
- Low Latency (write to one node, replicate async = eventual consistency)
- High Consistency (write to all nodes, higher latency)

DynamoDB: PA/EL — Partition-Available, else Low-Latency
Cassandra: PA/EL — Partition-Available, else Low-Latency (configurable)
HBase: PC/EC — Partition-Consistent, else Consistent (always wait for replication)
```

### Interview Answer: "Explain CAP and how it applies to your microservices"

"CAP theorem states that a distributed system can only guarantee two of: Consistency, Availability, and Partition Tolerance. Since network partitions are unavoidable in microservices, we must tolerate them — so we're really choosing between Consistency and Availability during a partition.

For our Order Service we chose CP — during a network partition, we'd rather fail safely than risk double-charging customers. For our Product Catalog, we chose AP — showing slightly stale product data is better than showing nothing. We use CouchDB for catalog, which is AP, and PostgreSQL for orders, which we run synchronously to maintain consistency.

An important note: CAP only addresses behavior during partitions. In normal operation, we use PACELC thinking — for most catalog reads, we tolerate eventual consistency for lower latency, but for payment operations we wait for full replication."

---

## 19. EVENTUAL CONSISTENCY

### What It Means

In a distributed system, when you write data, it may take time before all nodes/services see that update. During that window, different parts of the system may see different views of the data. **Eventually**, all nodes will converge to the same state.

```
User updates their profile at t=0:

t=0:  User Service DB updated. Email = "new@email.com"
t=0:  User publishes UserEmailUpdated event to Kafka

t=1ms:   Order Service still shows old email (hasn't consumed event yet)
t=5ms:   Notification Service hasn't updated yet  
t=50ms:  Order Service consumes event, updates local snapshot
t=100ms: Notification Service consumes event, updates local snapshot

t=100ms+: ALL services now agree. System is EVENTUALLY consistent.
```

### The Gap Between Consistency and Eventual Consistency

```java
// Strong Consistency (single DB):
UPDATE users SET email = 'new@email.com' WHERE id = 42;
SELECT email FROM users WHERE id = 42; -- Always returns 'new@email.com'

// Eventual Consistency (distributed):
// User Service: Update profile → Publish event
// Order Service: Subscribe to event → Update local snapshot
// Between event publication and consumption, Order Service shows OLD email
// This gap is typically milliseconds to seconds
// It's fine for most use cases (the user doesn't see the order immediately)
// But NOT fine for: payment processing, inventory decrement, etc.
```

### Saga Pattern — Managing Consistency Across Services

When a business transaction spans multiple services, and you need all-or-nothing semantics (but can't use a distributed transaction), use the Saga pattern.

**Choreography-based Saga** (event-driven):

```
ORDER PLACEMENT SAGA (Choreography):

1. Order Service: Creates order (status: PENDING)
                  Publishes → OrderCreated event

2. Inventory Service: Consumes OrderCreated
                      Reserves stock
                      Publishes → StockReserved event
                      (or) StockReservationFailed event

3. Payment Service: Consumes StockReserved
                    Charges customer
                    Publishes → PaymentProcessed event
                    (or) PaymentFailed event

4. Order Service: Consumes PaymentProcessed
                  Updates order to CONFIRMED

COMPENSATING TRANSACTIONS (rollback):
If PaymentFailed:
  → Payment Service publishes PaymentFailed
  → Inventory Service consumes PaymentFailed → releases stock reservation
  → Order Service consumes StockReleased → marks order FAILED
```

```java
// Saga with Spring Boot + Kafka

// Step 1: Order Service initiates saga
@Service
public class OrderService {
    
    @Transactional
    public Order createOrder(CreateOrderCommand cmd) {
        Order order = Order.create(cmd.getCustomerId(), cmd.getItems());
        order.setStatus(OrderStatus.PENDING_STOCK_RESERVATION);
        orderRepository.save(order);
        
        // Outbox pattern: save event in same transaction
        outboxService.save(new OrderCreatedEvent(order));
        return order;
    }
}

// Step 2: Inventory Service listens and responds
@Service
public class InventoryEventHandler {
    
    @KafkaListener(topics = "order.created")
    @Transactional
    public void handleOrderCreated(OrderCreatedEvent event) {
        try {
            StockReservation reservation = inventoryService
                .reserveStock(event.getOrderId(), event.getItems());
            
            outboxService.save(new StockReservedEvent(
                event.getOrderId(), reservation.getId()));
                
        } catch (InsufficientStockException e) {
            outboxService.save(new StockReservationFailedEvent(
                event.getOrderId(), e.getMessage()));
        }
    }
}

// Compensating transaction handler in Inventory
@KafkaListener(topics = "payment.failed")
@Transactional
public void handlePaymentFailed(PaymentFailedEvent event) {
    // Compensate: release the stock reservation
    inventoryService.releaseReservation(event.getOrderId());
    outboxService.save(new StockReleasedEvent(event.getOrderId()));
}
```

**Orchestration-based Saga** (centralized):

```java
// Saga Orchestrator manages the flow
@Component
public class OrderSagaOrchestrator {
    
    private final InventoryServiceClient inventoryClient;
    private final PaymentServiceClient paymentClient;
    private final SagaRepository sagaRepository;
    
    public void execute(OrderSagaContext context) {
        SagaExecution saga = SagaExecution.start(context.getOrderId());
        
        try {
            // Step 1: Reserve inventory
            saga.step("RESERVE_INVENTORY");
            inventoryClient.reserveStock(context.getItems());
            saga.stepCompleted("RESERVE_INVENTORY");
            
            // Step 2: Process payment
            saga.step("PROCESS_PAYMENT");
            PaymentResult payment = paymentClient.charge(context.getPaymentDetails());
            saga.stepCompleted("PROCESS_PAYMENT");
            
            saga.complete();
            
        } catch (Exception e) {
            // Execute compensating transactions in reverse order
            executeCompensations(saga);
            throw new SagaFailedException(saga.getId(), e);
        }
    }
    
    private void executeCompensations(SagaExecution saga) {
        for (String completedStep : saga.getCompletedStepsReverse()) {
            try {
                compensate(completedStep, saga.getContext());
            } catch (Exception e) {
                // Log failed compensation — needs human intervention
                alerting.criticalAlert("SAGA_COMPENSATION_FAILED", saga.getId(), e);
            }
        }
    }
}
```

### When to Accept vs Avoid Eventual Consistency

| Operation | Strong Consistency? | Eventual OK? | Reason |
|---|---|---|---|
| Payment debit | ✅ Required | ❌ | Cannot double-charge |
| Inventory decrement | ✅ Required | ❌ | Cannot oversell (usually) |
| User profile update | ❌ | ✅ OK | Slightly stale name display is fine |
| Product catalog | ❌ | ✅ OK | Stale description is fine |
| Social media feed | ❌ | ✅ OK | Users expect eventual updates |
| Banking balance | ✅ Required | ❌ | Must always be accurate |
| Shopping cart | ❌ | ✅ OK | Cart is user-specific, can tolerate stale |

---

## 20. IDEMPOTENCY

### Simple Explanation

An operation is **idempotent** if performing it multiple times has the same effect as performing it once.

```
Idempotent:    f(f(x)) = f(x)

Real examples:
✅ GET /users/42 — Call 10 times, always returns same user (no side effects)
✅ DELETE /users/42 — Call twice: first deletes, second returns 404. Same final state.
✅ PUT /users/42 {"name": "John"} — Setting name to John twice = name is John
❌ POST /orders — Call twice: two orders created! NOT idempotent
❌ POST /payments/charge — Call twice: charged twice! NOT idempotent
```

### Why Idempotency Is Critical in Microservices

Networks fail. Timeouts happen. Clients retry. Without idempotency:

```
Client → POST /payments/charge → [Network timeout]
Client retries → POST /payments/charge → SUCCESS

Result: Customer charged TWICE. Account debited twice.

This is a PRODUCTION DISASTER that happens regularly.
```

### Implementing Idempotency: The Idempotency Key Pattern

```java
// Client generates a unique key for each logical operation
// Even if the operation is retried, the key identifies it as the same request

// Controller: accept idempotency key
@RestController
@RequestMapping("/api/v1/payments")
public class PaymentController {
    
    private final PaymentService paymentService;
    
    @PostMapping("/charge")
    public ResponseEntity<PaymentResponse> charge(
            @RequestHeader("Idempotency-Key") UUID idempotencyKey,
            @Valid @RequestBody ChargeRequest request) {
        
        PaymentResponse response = paymentService.chargeIdempotently(
            idempotencyKey, request);
            
        return ResponseEntity.ok(response);
    }
}

// Service: check if request was already processed
@Service
public class PaymentService {
    
    private final IdempotencyKeyRepository idempotencyRepo;
    private final PaymentRepository paymentRepo;
    
    @Transactional
    public PaymentResponse chargeIdempotently(UUID idempotencyKey, 
                                               ChargeRequest request) {
        // Step 1: Check if we've seen this key before
        Optional<IdempotencyRecord> existing = 
            idempotencyRepo.findByKey(idempotencyKey);
        
        if (existing.isPresent()) {
            // Already processed! Return cached response
            log.info("Duplicate request for idempotency key {}. Returning cached result.", 
                     idempotencyKey);
            return existing.get().getResponse(PaymentResponse.class);
        }
        
        // Step 2: Process the payment (first time)
        PaymentResult result = paymentGateway.charge(
            request.getAmount(),
            request.getPaymentMethodId()
        );
        
        PaymentResponse response = PaymentResponse.builder()
            .transactionId(result.getTransactionId())
            .status(result.getStatus())
            .amount(request.getAmount())
            .build();
        
        // Step 3: Store the idempotency record with response
        // This write is in the SAME TRANSACTION as the payment record
        IdempotencyRecord record = IdempotencyRecord.builder()
            .key(idempotencyKey)
            .requestHash(hashRequest(request))  // Detect mismatched keys
            .response(objectMapper.writeValueAsString(response))
            .createdAt(Instant.now())
            .expiresAt(Instant.now().plus(24, ChronoUnit.HOURS))
            .build();
        idempotencyRepo.save(record);
        
        return response;
    }
}
```

### Database-Level Idempotency (Unique Constraints)

```java
// For order creation: idempotency via unique constraint
@Entity
@Table(name = "orders", 
       uniqueConstraints = @UniqueConstraint(
           name = "uk_order_idempotency_key",
           columnNames = "idempotency_key"))
public class Order {
    @Id
    private UUID id;
    
    @Column(name = "idempotency_key", unique = true)
    private UUID idempotencyKey;  // Client-provided unique key
    
    // ...
}

// Service: handle duplicate key exception
@Transactional
public Order createOrder(UUID idempotencyKey, CreateOrderRequest request) {
    try {
        Order order = Order.create(idempotencyKey, request);
        return orderRepository.save(order);
        
    } catch (DataIntegrityViolationException e) {
        // Duplicate idempotency key: return existing order
        return orderRepository.findByIdempotencyKey(idempotencyKey)
            .orElseThrow(() -> new InternalServerErrorException("Race condition"));
    }
}
```

### Kafka Idempotency — Exactly-Once Semantics

```yaml
# Producer idempotency — prevents duplicate messages
spring:
  kafka:
    producer:
      enable-idempotence: true          # Producer won't send duplicates
      acks: all                          # Wait for all replicas
      retries: Integer.MAX_VALUE         # Retry forever (idempotence makes this safe)
      max-in-flight-requests-per-connection: 5

# Transactional producer — atomic produce + consume
spring:
  kafka:
    producer:
      transaction-id-prefix: payment-service-tx-
```

```java
// Kafka Streams: exactly-once processing
@KafkaListener(topics = "payment.charge.requested")
@Transactional("kafkaTransactionManager")
public void processPaymentRequest(PaymentChargeRequest request) {
    // This is idempotent because:
    // 1. We check if orderId was already processed
    // 2. If yes, publish same result (idempotent result)
    // 3. Kafka + DB update is atomic (transactional)
    
    if (paymentRepository.existsByOrderId(request.getOrderId())) {
        // Already processed — publish success event again (idempotent)
        Payment existingPayment = paymentRepository
            .findByOrderId(request.getOrderId()).get();
        kafkaTemplate.send("payment.processed", 
            PaymentProcessedEvent.from(existingPayment));
        return;
    }
    
    Payment payment = processPayment(request);
    paymentRepository.save(payment);
    kafkaTemplate.send("payment.processed", PaymentProcessedEvent.from(payment));
}
```

### HTTP Methods and Idempotency

| HTTP Method | Idempotent? | Safe? | Notes |
|---|---|---|---|
| GET | ✅ Yes | ✅ Yes | No side effects, same result |
| HEAD | ✅ Yes | ✅ Yes | Same as GET but no body |
| PUT | ✅ Yes | ❌ No | Sets resource to specific state — idempotent |
| DELETE | ✅ Yes | ❌ No | First call deletes, subsequent calls → 404 (same final state) |
| POST | ❌ No | ❌ No | Creates new resource each call — not idempotent by default |
| PATCH | ❌ Usually not | ❌ No | Depends on operation ("add 10" is not idempotent, "set to 10" is) |

### Interview: "How do you handle duplicate requests in your payment service?"

"We use the Idempotency Key pattern. Clients generate a UUID before making a payment request and send it in the `Idempotency-Key` header. On the server, before processing, we check if this key exists in our idempotency_records table. If found, we return the cached response immediately without reprocessing — even if the underlying payment succeeded on the first attempt. We store the idempotency record in the same database transaction as the payment record, ensuring atomicity. Keys expire after 24 hours. This makes our payment endpoint safe to retry after any network failure."

### PART 1 REVISION CHEAT SHEET

```
════════════════════════════════════════════════════════
PART 1 — QUICK REFERENCE
════════════════════════════════════════════════════════

MICROSERVICES:
- Small + Independent + Own DB + Single Business Capability
- Not always the right choice (Modular Monolith often enough)

EVOLUTION: Monolith → Modular Monolith → SOA → Microservices
- SOA: ESB, SOAP, shared DB (bad)
- Microservices: REST/events, DB per service, polyglot

DECOMPOSITION:
- By Business Capability (stable, business-driven)
- By Subdomain (DDD — Core, Supporting, Generic)
- Strangler Fig for migration

BOUNDED CONTEXT:
- Linguistic boundary where terms have precise meaning
- Each BC = potential microservice
- ACL protects from external model pollution

DDD BUILDING BLOCKS:
- Entity: identity-based, mutable, lifecycle
- Value Object: value-based equality, IMMUTABLE
- Aggregate: consistency boundary, root controls access
- Domain Event: something happened, past tense, immutable

DATABASE PER SERVICE:
- Each service owns its DB — NO direct cross-service queries
- Polyglot persistence (right DB for each service)
- Shared DB = distributed monolith (AVOID)

STATELESS SERVICES:
- No session in memory → JWT carries state
- State in Redis/DB, not in JVM heap

CAP THEOREM:
- P is mandatory in distributed systems
- Real choice: C vs A during partition
- CP: refuse requests (banking)
- AP: serve stale data (catalog)

EVENTUAL CONSISTENCY:
- SAGA pattern for multi-service transactions
- Choreography (events) vs Orchestration (central coordinator)
- Accept stale data for non-critical reads

IDEMPOTENCY:
- Safe retries via Idempotency-Key header
- DB unique constraint as backup
- Kafka: enable-idempotence: true
════════════════════════════════════════════════════════
```
