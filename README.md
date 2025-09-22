##Work In Progress
**Aynak – Premium Secure Courier Platform** (A B2B service for high-priority, secure urban logistics)

- **Services:**
    1. **Client Service** → Manages business client accounts, contracts, authentication, and API keys.
    2. **Asset Service** → Defines and manages details of deliverable items (e.g., "Legal
    Documents," "Sensitive Prototype"), including handling instructions and
    value.
    3. **Dispatch Service** → Handles secure delivery request placement, prioritization, status, and history.
    4. **Delivery Service** → Assigns vetted delivery agents, tracks real-time location via GPS, and manages the secure chain of custody.
    5. **Payment Service** → Manages invoicing based on service-level agreements (SLAs) and processes payments.

Each service is an **independent Spring Boot application** that communicates via REST and will have **async messaging (Kafka)** for resilience and decoupling.
