# Songspot --- Architecture

## 1. Purpose

Dropzone is a small, cloud-native music catalogue and discovery
application. Its business functionality is intentionally limited so the
project can focus on production-oriented backend engineering, security,
containerization, Kubernetes, AWS infrastructure, observability,
scalability, and resilience.

Users can register, authenticate, search and view songs, and manage a
personal favourites list. Song data is seeded locally; the application
does not depend on an external music provider.

The objective is not to claim that the system can never fail. The
objective is to design for specific failure modes, measure the
behaviour, and document what the system does and does not tolerate.

## 2. Design principles

-   **Keep the application small:** one Spring Boot modular monolith; no
    microservices.
-   **Prefer managed stateful services:** PostgreSQL and Redis run
    outside Kubernetes in AWS.
-   **Keep backend instances stateless:** no user session or durable
    application state on pod-local storage.
-   **Secure by default:** least privilege, private networking, managed
    secrets, authentication, authorization, and encrypted connections.
-   **Make infrastructure reproducible:** Terraform owns cloud
    infrastructure; Kubernetes manifests own application deployment
    configuration.
-   **Measure before optimizing:** establish baselines and use
    repeatable load and failure experiments.
-   **Avoid unnecessary components:** introduce a technology only when
    it solves a demonstrated requirement.

## 3. Scope and user-facing functionality

### Included

-   User registration, login, token refresh, and logout.
-   Song search with pagination and basic filtering.
-   Song details.
-   Add and remove favourites.
-   Retrieve the authenticated user's favourites.
-   Health and metrics endpoints for operations.

### Excluded

-   Audio streaming or file hosting.
-   Recommendations or social features.
-   Payments and subscriptions.
-   External music-provider integration.
-   Microservices, message brokers, service mesh, and event-driven
    infrastructure.

## 4. High-level architecture

``` mermaid
flowchart TB
    B[Browser] --> CF[CloudFront]
    CF --> S3[S3: React static assets]

    B --> ALB[HTTPS Application Load Balancer]
    ALB --> LBC[AWS Load Balancer Controller]
    LBC --> SVC[Kubernetes Service]

    subgraph EKS[AWS EKS across multiple Availability Zones]
        SVC --> P1[Spring Boot Pod]
        SVC --> P2[Spring Boot Pod]
        SVC --> PN[Spring Boot Pod N]
        HPA[Horizontal Pod Autoscaler] --> P1
        HPA --> P2
        HPA --> PN
    end

    P1 --> R[(ElastiCache Redis)]
    P2 --> R
    PN --> R

    P1 --> DB[(RDS PostgreSQL primary)]
    P2 --> DB
    PN --> DB
    DB --> RR[(Optional PostgreSQL read replica)]

    P1 --> MET[Prometheus scraping]
    P2 --> MET
    PN --> MET
    MET --> G[Grafana]
    EKS --> CW[CloudWatch logs and AWS metrics]
```

The diagram represents the target architecture. The read replica is a
later, measured optimization and is not required for the first cloud
deployment. The frontend and API are independently hosted. The ALB is
provisioned through the AWS Load Balancer Controller. Prometheus scrapes
application metrics; applications do not push metrics directly to
Prometheus.

## 5. Technology choices

  -----------------------------------------------------------------------
  Area                    Technology              Responsibility
  ----------------------- ----------------------- -----------------------
  Backend                 Java 21, Spring Boot    REST API and
                                                  application logic

  Security                Spring Security         Authentication and
                                                  authorization

  API description         OpenAPI                 Documented API contract

  Persistence             PostgreSQL, Spring Data Durable relational data
                          JPA                     

  Schema migrations       Flyway                  Versioned database
                                                  changes

  Cache                   Redis                   Cache-aside read
                                                  optimization

  Containerization        Docker                  Reproducible
                                                  application image

  Local orchestration     Kind                    Local Kubernetes
                                                  development

  Cloud orchestration     Amazon EKS              Managed Kubernetes
                                                  control plane

  Cloud compute           EKS managed node groups Kubernetes worker
                                                  capacity

  Ingress                 AWS Load Balancer       External HTTPS traffic
                          Controller + ALB        

  Infrastructure as code  Terraform               AWS resource
                                                  provisioning

  Image registry          Amazon ECR              Versioned container
                                                  images

  Frontend                React + Vite            Small browser interface

  Static hosting          S3 + CloudFront         Frontend hosting and
                                                  delivery

  Monitoring              Prometheus + Grafana    Application and cluster
                                                  metrics

  Logs                    CloudWatch              Centralized
                                                  AWS/application logs

  Load testing            k6                      Repeatable traffic
                                                  generation

  Security scanning       Trivy, Gitleaks,        Image, dependency, and
                          dependency scanning     secret checks

  CI/CD                   GitHub Actions          Automated validation
                                                  and deployment
  -----------------------------------------------------------------------

Use supported, mutually compatible versions and pin them in the
repository. Avoid adding a tool solely to increase the technology count.

## 6. Backend structure and API

The backend is one deployable Spring Boot application. Keep package
boundaries clear without creating generic frameworks or excessive
interfaces.

Suggested source packages:

``` text
com.dropzone
├── config
├── security
├── auth
├── song
├── favorite
└── common
```

Controllers handle HTTP concerns, services implement use cases,
repositories handle persistence, and DTOs define API input/output.
Entities are not returned directly from controllers.

### API surface

  ------------------------------------------------------------------------------------
  Method            Route                          Access            Purpose
  ----------------- ------------------------------ ----------------- -----------------
  POST              `/api/v1/auth/register`        Public            Register account

  POST              `/api/v1/auth/login`           Public            Authenticate

  POST              `/api/v1/auth/refresh`         Refresh cookie    Rotate refresh
                                                                     token

  POST              `/api/v1/auth/logout`          Authenticated     Revoke refresh
                                                                     token

  GET               `/api/v1/songs`                Authenticated     Search/list songs

  GET               `/api/v1/songs/{id}`           Authenticated     Retrieve song

  GET               `/api/v1/favorites`            Authenticated     List own
                                                                     favourites

  PUT               `/api/v1/favorites/{songId}`   Authenticated     Add favourite
                                                                     idempotently

  DELETE            `/api/v1/favorites/{songId}`   Authenticated     Remove favourite
  ------------------------------------------------------------------------------------

Use consistent HTTP status codes, validation errors, pagination, and a
documented error response format. Do not expose internal exception
details.

### Initial data model

**users** - `id` - `email` (unique, normalized) - `password_hash` -
`role` - `created_at`

**songs** - `id` - `title` - `artist` - `album` - `duration_seconds` -
`created_at`

**favorites** - `user_id` - `song_id` - `created_at` - Composite unique
constraint on `(user_id, song_id)` and foreign keys.

**refresh_tokens** - `id` - `user_id` - `token_hash` - `expires_at` -
`revoked_at` - `created_at` - Optional token-family/reuse-detection
fields if required by the chosen rotation design.

Use Flyway migrations, database constraints, and indexes based on actual
query patterns.

## 7. Authentication and application security

-   Use Spring Security for the security filter chain and authorization.
-   Hash passwords with Argon2id using an appropriate, benchmarked work
    factor.
-   Use short-lived signed access JWTs. Validate signature, issuer,
    audience, expiry, and permitted algorithm.
-   Use opaque, high-entropy refresh tokens with rotation and
    server-side revocation. Store only token hashes.
-   For the browser flow, deliver refresh tokens in `Secure`,
    `HttpOnly`, appropriately `SameSite` cookies. Apply CSRF protection
    to cookie-authenticated refresh/logout operations. Keep access
    tokens in memory rather than persistent browser storage.
-   Keep signing keys and database credentials out of source control and
    container images. Use local environment injection for development
    and AWS Secrets Manager in AWS.
-   Enforce ownership checks so users can only access their own
    favourites.
-   Apply request validation, bounded request sizes, safe error
    responses, login throttling, and API rate limits.
-   Restrict CORS to the deployed frontend origin.
-   Use TLS in transit and encryption at rest for managed AWS data
    services.
-   Do not log passwords, access tokens, refresh tokens, or sensitive
    request data.

Security tests must cover missing, invalid, expired, and revoked
credentials; refresh-token reuse; authorization boundaries; malformed
inputs; and rate limiting.

## 8. Container and Kubernetes design

### Docker

Use a multi-stage build, a minimal supported runtime image, a non-root
user, pinned base-image versions, and no secrets in the image. Configure
JVM memory with container limits in mind. Scan images and publish an
SBOM.

### Kubernetes resources

Start with the smallest useful set:

``` text
kubernetes/
├── base/
│   ├── namespace.yaml
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── configmap.yaml
│   ├── serviceaccount.yaml
│   ├── hpa.yaml
│   └── pdb.yaml
└── overlays/
    ├── local/
    └── production/
```

Add Ingress configuration where appropriate for the AWS Load Balancer
Controller. Do not create manifests for resources that are not yet
needed.

### Workload behaviour

-   Deployment manages backend replicas.
-   ClusterIP Service provides stable in-cluster access and distributes
    traffic to ready pods.
-   Readiness probes control whether a pod receives traffic.
-   Liveness probes detect a process that cannot recover.
-   Startup probes protect slow startup.
-   Resource requests and limits are set from measurements.
-   Graceful shutdown allows in-flight requests to finish within a
    defined period.
-   Topology spread constraints distribute replicas across nodes and, in
    AWS, Availability Zones.
-   PodDisruptionBudget limits voluntary simultaneous disruption; it
    does not protect against every outage.
-   HPA scales pods using measured resource or custom metrics.
-   Node autoscaling adds worker capacity when pods cannot be scheduled.

Start with two replicas and conservative HPA bounds, then tune them from
load-test results. These are initial settings, not performance
guarantees.

## 9. AWS deployment architecture

### Network

Use a dedicated VPC across at least two Availability Zones.

-   Public subnets host the internet-facing ALB.
-   Private subnets host EKS worker nodes.
-   Isolated database subnets host RDS and Redis where supported by the
    selected service configuration.
-   Security groups allow only required traffic between the ALB, worker
    nodes, database, and cache.
-   Database and cache endpoints are not publicly accessible.
-   Outbound connectivity is deliberately designed and cost-reviewed.
    NAT Gateways can be expensive; compare appropriate endpoint and
    egress designs before provisioning.

### Compute and ingress

-   EKS managed node groups provide worker nodes.
-   AWS Load Balancer Controller provisions and manages the ALB from
    Kubernetes ingress configuration.
-   HPA scales pods.
-   Choose one node autoscaling approach: Cluster Autoscaler for a
    simpler initial setup, or Karpenter if its flexibility is justified.
    Do not deploy both for the same capacity pool.
-   Use ECR for immutable, versioned application images.
-   Use EKS Pod Identity or an appropriate IAM role association rather
    than static AWS access keys in pods.

### Data services

-   RDS PostgreSQL is the system of record.
-   Start with a small, appropriately sized RDS deployment.
-   Enable backups, encryption, monitoring, and private access.
-   Multi-AZ is the availability mechanism; it is not a read-scaling
    mechanism.
-   Add a read replica only after the read workload and budget justify
    it. Route only safe read-only operations to it and account for
    replication lag.
-   ElastiCache Redis is a cache, not a source of truth. The API must
    have a bounded, safe fallback when Redis is unavailable.

### Frontend

Build the React application into static assets, store them in S3, and
serve them through CloudFront. Configure HTTPS and restrict the S3
origin appropriately.

## 10. Observability and operational signals

Collect and correlate:

-   HTTP request rate, error rate, and latency percentiles.
-   JVM heap, garbage collection, and process metrics.
-   Pod CPU, memory, restarts, readiness, and replica count.
-   HPA desired/current replicas and scaling events.
-   Database connection pool use, query latency, and database health.
-   Redis hits, misses, latency, and connection health.
-   AWS load balancer target health and request metrics.

Create dashboards and a small set of actionable alerts. Avoid alerting
on every metric. Keep logs structured and do not log secrets.
Prometheus/Grafana deployment and retention must be sized to the local
machine and AWS budget.

## 11. CI/CD and software supply chain

GitHub Actions should:

1.  Compile and run unit tests.
2.  Run integration tests against disposable dependencies.
3.  Check formatting/static analysis where configured.
4.  Scan dependencies and repository secrets.
5.  Build the Docker image.
6.  Scan the image and generate an SBOM.
7.  Publish a versioned image to ECR after approved changes.
8.  Deploy using GitHub OIDC federation rather than long-lived AWS
    credentials.
9.  Wait for rollout completion and run smoke tests.
10. Fail visibly and support a documented rollback to a previous
    immutable image.

Protect the main branch with pull-request checks. Deployment permissions
should be limited to the required AWS resources.

## 12. Reliability and performance approach

Define a workload before interpreting test results. Record the test
script, dataset size, deployment configuration, region, pod/node counts,
and test duration.

Use k6 for: - Smoke tests. - Baseline/load tests. - Stress tests to
identify the saturation point. - Spike tests. - Soak tests.

Measure throughput, P50/P95/P99 latency, error rate, CPU/memory, pod
scaling, database connections, cache hit ratio, and recovery time.

Failure experiments: - Terminate a backend pod during traffic. - Drain
or disrupt a worker node. - Make Redis unavailable and verify bounded
fallback. - Trigger a database failover where the selected RDS
configuration supports it. - Make the read replica unavailable and
verify the defined read fallback. - Increase traffic until a bottleneck
appears. - Test behaviour when the database connection pool is
exhausted.

Do not claim zero downtime or a particular availability percentage
without evidence. Record expected behaviour, observed behaviour, failed
requests, recovery time, and follow-up changes.

## 13. Cost and scope controls

The AWS student credit is a budget, not a reason to leave resources
running. Verify credit eligibility, balance, expiry, and region before
provisioning.

-   Set AWS Budgets and billing alerts before creating infrastructure.
-   Use small instance sizes and short test windows.
-   Avoid leaving EKS, NAT Gateways, ALBs, RDS, Redis, and worker nodes
    running when idle.
-   Use Terraform to destroy disposable environments when appropriate.
-   Keep a record of resources that persist after `terraform destroy`,
    such as retained storage, logs, or manually created resources.
-   Treat Multi-AZ RDS, read replicas, managed Redis, and multi-AZ EKS
    worker capacity as costed features. Add them only when the relevant
    experiment is ready.
-   Keep a local development path so application work does not require a
    running AWS environment.

## 14. Architecture decisions and known limitations

  -----------------------------------------------------------------------
  Decision                            Reason
  ----------------------------------- -----------------------------------
  Modular monolith                    Simple to build, deploy, test, and
                                      scale for this workload

  PostgreSQL as source of truth       Transactional, relational
                                      persistence

  Redis cache-aside                   Demonstrates caching without making
                                      cache correctness authoritative

  JWT access token + rotating refresh Demonstrates stateless API
  token                               authentication with revocation

  EKS                                 Demonstrates managed Kubernetes
                                      operations

  RDS outside Kubernetes              Avoids self-managing a stateful
                                      database cluster

  Terraform                           Reproducible infrastructure and
                                      reviewable changes

  S3 + CloudFront                     Simple, independently deployed
                                      static frontend
  -----------------------------------------------------------------------

Known limitations to document: - A single backend deployment is not a
multi-region architecture. - RDS Multi-AZ failover does not remove every
database interruption. - Read replicas can lag and are not suitable for
every read. - Redis fallback can increase database load during an
outage; bounded concurrency and timeouts are necessary. - HPA reacts
after metrics are observed and cannot instantly absorb every traffic
spike. - The ALB, NAT/egress path, database, and cloud control plane
remain dependencies with their own failure modes. - A one-project test
cannot establish a universal production availability guarantee.

## 15. Definition of done

The project is complete when:

-   The application runs locally and on EKS.
-   The REST API and authentication flows are documented and tested.
-   Passwords and refresh tokens are stored safely.
-   Backend pods are stateless and run with restricted privileges.
-   Terraform can provision the documented AWS environment.
-   The API is exposed through HTTPS and the database is private.
-   Multiple replicas serve traffic and pod/node scaling is
    demonstrated.
-   Database availability and any configured read replica are tested.
-   Redis caching and outage fallback are tested.
-   Dashboards and useful alerts exist.
-   CI validates, scans, publishes, and deploys the application.
-   k6 results and failure experiments are reproducible and documented.
-   A runbook explains deployment, rollback, diagnosis, and recovery.
-   The README explains how to run locally, deploy, test, and clean up
    the system.

The project should be described as production-oriented and
experimentally validated, with limitations stated honestly.
