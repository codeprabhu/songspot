# Songspot --- Engineering Roadmap

## How to use this roadmap

This is a sequence of engineering building blocks, not a calendar. Work
through them in order, but do not move to the next block just because
the current code compiles.

For each block:

1.  Understand the concepts and the reason for the design.
2.  Implement the smallest complete version.
3.  Test normal and failure behaviour.
4.  Review the code and configuration.
5.  Record meaningful decisions in `docs/decisions.md`.
6.  Meet the exit criteria before proceeding.

The user writes and owns the implementation. The assistant is used for
explanations, review, debugging, and design discussion---not autonomous
implementation.

## Block 0 --- Repository and development foundations

### Work

-   Create the GitHub repository `dropzone-cloud-native`.
-   Add `README.md`, `.gitignore`, and this roadmap and architecture
    document.
-   Establish a simple branch and commit convention.
-   Install and verify Java 21, Maven, Docker, Git, AWS CLI, Terraform,
    kubectl, and Kind.
-   Verify Docker is running and that the machine has sufficient disk
    and memory.
-   Establish local configuration conventions and ensure `.env` files
    and credentials are ignored by Git.

### Deliverables

-   Clean repository with a useful README.
-   Verified development environment.
-   Initial architecture and roadmap committed.

### Exit criteria

A fresh clone has clear setup instructions, and all required local tools
are verified.

## Block 1 --- Backend skeleton and REST API

### Work

-   Generate a minimal Spring Boot project.
-   Add only required dependencies.
-   Create clear packages for configuration, security, authentication,
    songs, favourites, and common API concerns.
-   Configure local profiles.
-   Establish a consistent JSON error format.
-   Add DTOs and request validation.
-   Implement the song list/search and song details endpoints.
-   Implement favourites endpoints with user ownership to be enforced
    once authentication is added.
-   Add pagination and sensible filtering.
-   Publish an OpenAPI description.
-   Add unit and controller tests.

### Deliverables

-   Running REST API.
-   Documented endpoint contract.
-   Automated tests.

### Exit criteria

The API returns correct status codes and validated responses, supports
pagination, and has automated tests for successful and invalid requests.

## Block 2 --- PostgreSQL and persistence

### Work

-   Add PostgreSQL locally.
-   Design the users, songs, favourites, and refresh-token schema.
-   Add Flyway migrations.
-   Implement repositories and persistence logic.
-   Add database constraints and query-driven indexes.
-   Seed repeatable song data.
-   Configure connection pooling.
-   Add integration tests against a real PostgreSQL instance.
-   Inspect query plans for important search and favourites queries.

### Deliverables

-   Reproducible database schema.
-   Working persistence layer.
-   Integration tests and seed data.

### Exit criteria

A clean database can be migrated and seeded automatically; core
read/write operations and constraints are verified.

## Block 3 --- Authentication and security

### Work

-   Configure Spring Security.
-   Implement registration and login.
-   Hash passwords using Argon2id.
-   Implement signed, short-lived JWT access tokens.
-   Implement high-entropy refresh tokens with rotation, hashing,
    expiry, revocation, and reuse handling.
-   Configure secure browser cookie handling and CSRF protection for
    cookie-based refresh/logout flows.
-   Validate JWT signature, issuer, audience, and expiry.
-   Enforce roles and resource ownership.
-   Configure CORS, request validation, safe errors, and login
    throttling.
-   Ensure sensitive values never appear in logs.
-   Write positive and negative authentication/authorization tests.

### Deliverables

-   Complete authentication lifecycle.
-   Authorization rules.
-   Security tests and threat-model draft.

### Exit criteria

Invalid, expired, revoked, and reused tokens are handled correctly;
users cannot access another user's private resources; secrets and
credentials are not exposed.

## Block 4 --- Docker and local runtime

### Work

-   Write a multi-stage backend Dockerfile.
-   Use a minimal supported runtime image and non-root user.
-   Pin the base image and dependencies.
-   Configure container-aware JVM memory.
-   Add `.dockerignore`.
-   Run PostgreSQL and Redis locally in containers.
-   Add a simple local startup workflow.
-   Scan the image with Trivy and generate an SBOM.
-   Verify configuration is injected at runtime and no secret is baked
    into the image.

### Deliverables

-   Reproducible backend image.
-   Local container-based development environment.
-   Image scan output.

### Exit criteria

The application can be built and run from a clean checkout using
documented commands, and the image runs without root privileges.

## Block 5 --- Local Kubernetes with Kind

### Work

-   Create a Kind cluster.
-   Learn the cluster, node, pod, deployment, and service lifecycle.
-   Create a namespace and backend Deployment.
-   Add a ClusterIP Service.
-   Configure ConfigMaps and local secret injection.
-   Add startup, readiness, and liveness probes.
-   Set resource requests and limits.
-   Run multiple replicas.
-   Add HPA and the required metrics support.
-   Add topology spread constraints, a PodDisruptionBudget, a restricted
    ServiceAccount, and NetworkPolicies.
-   Test rollout, rollback, pod termination, scheduling, and resource
    pressure.

### Deliverables

-   Local Kubernetes manifests.
-   Multi-replica deployment.
-   Notes from basic self-healing and scaling tests.

### Exit criteria

The service is reachable inside the cluster, unready pods do not receive
traffic, terminated pods are replaced, and the behaviour of scaling and
resource constraints is understood.

## Block 6 --- AWS and Terraform foundation

### Work

-   Verify AWS account access, student-credit status, expiry, and
    selected region.
-   Configure billing alerts and an AWS Budget.
-   Configure AWS CLI authentication without committing credentials.
-   Configure Terraform state in an S3 backend with appropriate state
    protection and locking supported by the selected Terraform version.
-   Define the VPC and subnets across at least two Availability Zones.
-   Define route tables and security groups.
-   Define IAM roles and policies.
-   Provision EKS and managed node groups.
-   Provision ECR.
-   Configure EKS access.
-   Document Terraform variables, outputs, and resource ownership.
-   Test a disposable infrastructure create/destroy cycle.

### Deliverables

-   Terraform-managed network, EKS, and ECR.
-   Documented AWS setup and teardown.

### Exit criteria

The cloud foundation can be recreated from Terraform, access follows
least privilege, and cost alerts are active.

## Block 7 --- Deploy the application to EKS

### Work

-   Configure kubectl for EKS.
-   Build and publish the backend image to ECR.
-   Deploy the backend using Kubernetes manifests.
-   Install AWS Load Balancer Controller with its required IAM
    permissions.
-   Configure an ALB-backed Ingress.
-   Configure DNS and ACM HTTPS if a domain is available.
-   Configure pod resource settings, probes, graceful shutdown, and
    topology spread.
-   Configure HPA.
-   Choose and configure one node autoscaler: Cluster Autoscaler or
    Karpenter.
-   Test rollout, rollback, pod placement, and load balancer target
    health.

### Deliverables

-   Public HTTPS API endpoint.
-   Multi-replica EKS deployment.
-   Demonstrated pod and node scaling.

### Exit criteria

The API is reachable through the ALB, healthy pods receive traffic,
failed pods are removed from service, and scaling behaviour is
observable.

## Block 8 --- Managed database and availability

### Work

-   Provision private RDS PostgreSQL.
-   Configure encryption, backups, monitoring, and security groups.
-   Configure Multi-AZ where budget and experiment scope permit.
-   Configure application connection pooling.
-   Test backup and restore procedures.
-   Trigger and observe a database failover in a controlled test.
-   Add a read replica only when the workload and budget justify it.
-   If a replica is added, route only suitable reads to it and measure
    replica lag.
-   Test replica loss and fallback behaviour.

### Deliverables

-   Managed PostgreSQL deployment.
-   Backup/recovery notes.
-   Database failover results and, if provisioned, read-replica results.

### Exit criteria

The application connects privately to RDS, backup and recovery
procedures are documented, and configured failover/read-routing
behaviour is tested.

## Block 9 --- Redis caching

### Work

-   Provision Redis privately.
-   Implement cache-aside for suitable song reads.
-   Define cache keys and TTLs.
-   Implement invalidation where data changes.
-   Set connection and command timeouts.
-   Implement bounded fallback to PostgreSQL.
-   Avoid uncontrolled retry or cache-miss stampedes.
-   Measure hit ratio, latency, and database load with cold and warm
    cache.
-   Simulate Redis unavailability.

### Deliverables

-   Redis-backed cache.
-   Cache metrics and comparison results.
-   Tested fallback behaviour.

### Exit criteria

Caching improves the measured read workload, data remains correct, and
Redis failure does not cause an unbounded retry storm or uncontrolled
database overload.

## Block 10 --- Observability

### Work

-   Expose Spring Boot Actuator and Prometheus metrics.
-   Collect HTTP, JVM, pod, node, database-pool, and cache metrics.
-   Deploy Prometheus and Grafana in a resource-conscious configuration.
-   Collect application and infrastructure logs through CloudWatch.
-   Create dashboards for traffic, latency, errors, resources, scaling,
    database, and cache.
-   Configure a small set of useful alerts.
-   Define measurable SLOs and the workload/window used to evaluate
    them.

### Deliverables

-   Grafana dashboards.
-   Centralized logs.
-   Actionable alert rules.
-   Initial service-level objectives.

### Exit criteria

A failure or performance issue can be investigated using metrics and
logs rather than guesswork.

## Block 11 --- CI/CD and supply-chain controls

### Work

-   Create GitHub Actions workflows.
-   Run compile, unit, and integration tests.
-   Add formatting/static checks where useful.
-   Add Gitleaks and dependency scanning.
-   Build and scan Docker images with Trivy.
-   Generate an SBOM.
-   Publish immutable image tags to ECR.
-   Configure GitHub OIDC federation to AWS.
-   Deploy approved changes to EKS.
-   Wait for rollout completion and run smoke tests.
-   Document rollback to a previous image.
-   Protect the main branch with required checks.

### Deliverables

-   Automated CI pipeline.
-   Controlled deployment pipeline.
-   Verified rollback procedure.

### Exit criteria

A pull request receives automated validation, and an approved change can
be deployed without long-lived AWS credentials in GitHub.

## Block 12 --- Frontend and end-to-end workflow

### Work

-   Build a small React + Vite interface.
-   Implement register, login, song search, song details, favourites,
    and logout.
-   Handle loading, empty, and error states.
-   Implement the agreed access-token and refresh-cookie flow.
-   Configure CORS and CSRF behaviour correctly.
-   Build static assets.
-   Deploy to S3 and CloudFront.
-   Configure HTTPS and restrict the S3 origin.
-   Run end-to-end smoke tests against the deployed API.

### Deliverables

-   Deployed frontend.
-   Complete user workflow.
-   End-to-end test results.

### Exit criteria

A user can register, log in, search songs, manage favourites, and log
out through the deployed frontend.

## Block 13 --- Performance and resilience experiments

### Work

-   Define repeatable k6 smoke, load, stress, spike, and soak scenarios.
-   Record workload, dataset, region, cluster size, and configuration
    for every run.
-   Establish baseline throughput and latency.
-   Increase traffic until the first bottleneck appears.
-   Observe HPA and node autoscaling.
-   Terminate a pod during active traffic.
-   Disrupt a worker node in a controlled environment.
-   Disable Redis and verify fallback.
-   Trigger database failover where supported.
-   Test read-replica loss if a replica exists.
-   Test database pool exhaustion and recovery.
-   Record P50/P95/P99 latency, throughput, errors, resource usage, and
    recovery time.
-   Fix one measured bottleneck at a time and rerun the same experiment.

### Deliverables

-   Version-controlled k6 scenarios.
-   Reliability experiment log.
-   Performance graphs and results.
-   Documented bottlenecks and improvements.

### Exit criteria

The main scaling and failure claims are supported by repeatable
measurements. Any untested or unsupported guarantees are clearly
identified.

## Block 14 --- Production-readiness review and final documentation

### Work

-   Review authentication, authorization, secrets, IAM, network
    exposure, and container permissions.
-   Verify TLS and encryption settings.
-   Verify backup and recovery instructions.
-   Review alerts and dashboards.
-   Test deployment rollback.
-   Write operational runbooks for backend, database, cache, and
    infrastructure incidents.
-   Complete architecture and decision records.
-   Document local setup, AWS deployment, testing, cost controls, and
    teardown.
-   Document known limitations and remaining risks.
-   Destroy temporary AWS resources and verify no unintended billable
    resources remain.

### Deliverables

-   Complete README.
-   Architecture and decision documentation.
-   Deployment and incident runbooks.
-   Security checklist and threat model.
-   Reliability/performance report.
-   Cleaned-up AWS environment.

### Exit criteria

Another engineer can understand the design, run the application locally,
reproduce the deployment, execute the tests, interpret the results, and
clean up the environment.

## 15. Final project acceptance checklist

-   [ ] Repository setup and local tooling documented.
-   [ ] REST API implemented, documented, and tested.
-   [ ] PostgreSQL migrations and constraints in place.
-   [ ] Authentication, refresh rotation, revocation, and authorization
    tested.
-   [ ] Docker image is reproducible and runs as non-root.
-   [ ] Local Kind deployment works.
-   [ ] Kubernetes probes, resource controls, RBAC, and network
    restrictions configured.
-   [ ] Terraform provisions the AWS foundation.
-   [ ] EKS deployment is reachable through HTTPS ALB.
-   [ ] Pod and node scaling demonstrated.
-   [ ] RDS backup and availability behaviour tested.
-   [ ] Read replica tested if provisioned.
-   [ ] Redis caching and fallback tested.
-   [ ] Metrics, dashboards, logs, and alerts available.
-   [ ] CI/CD validates, scans, publishes, deploys, and supports
    rollback.
-   [ ] React frontend deployed and integrated.
-   [ ] k6 performance scenarios reproducible.
-   [ ] Failure-injection results documented.
-   [ ] Security review completed.
-   [ ] Runbooks and teardown instructions completed.

## 16. Scope guardrails

The project must remain small enough to finish and understand.

Do not add: - Microservices. - Kafka or another message broker. - A
service mesh. - A second application database. - A custom identity
provider. - Complex frontend state infrastructure. - Multi-region
deployment. - Kubernetes-hosted PostgreSQL. - Extra AWS services without
a clear requirement.

If a proposed addition does not improve a user requirement, a security
property, an operational capability, or a measurable experiment, leave
it out.

**The standard:** a small application, clean code, explicit
infrastructure, secure defaults, reproducible deployment, and
reliability claims backed by experiments.
