





















































































EPIC-18: Deployment and DevOps
Document ID: EC-DEVOPS-001
Version: 1.1
Status: Approved User Story Baseline – Microservices Alignment Revision
Project: Single-Vendor E-Commerce Backend API

Architecture Allocation and Boundaries
Owning component: Local DevOps and delivery foundation.

Initial delivery is a reproducible local-development/demo environment for the 13 business services, API Gateway, Django Admin Portal, PostgreSQL logical databases and required workers using Docker Compose. Jenkins provides CI checks and build validation. Production hosting, live payment processing, public TLS/domain setup, production registry and production rollout are future-phase scope, not acceptance requirements for the 31 December 2026 local demo.

All service-to-service access must use authenticated APIs. A service must never read or write another service's database. IDs owned by another service are logical references validated through APIs; foreign keys are permitted only within the owning service database. For the local demo, multiple service-owned logical databases may run on one PostgreSQL server, but each service must retain separate database ownership, credentials and migrations.

1. Epic Overview
Business Objective: Make the application reproducibly deployable and operationally manageable.

Primary Actors: Developer, DevOps Engineer, System.

Epic Description:

This Epic establishes the containerization, source-control workflow, CI/CD pipeline, deployment automation, secure API exposure, database backup and recovery, monitoring, rollback and release documentation capabilities required to operate the E-Commerce Backend API.

The initial deployment process must be repeatable and verifiable for local development, automated testing and the local demo. Staging and production deployment requirements are retained as future-phase requirements and are outside the initial 31 December 2026 demo scope.

2. DevOps Standards
Area	Proposed Technology / Standard
Version control	Git
Repository	GitHub
Containerization	Docker
Multi-container orchestration	Docker Compose
CI/CD	Jenkins LTS
Backend runtime	FastAPI
Admin application	Django
Database	PostgreSQL
Reverse proxy	Not required for the initial local demo; Nginx may be evaluated for a future production phase
TLS	Local development may use HTTP; public HTTPS/TLS is future production-phase scope
Database migrations	Alembic
Automated tests	Pytest
Image registry	Local Docker image builds for the demo; GHCR is optional future-phase scope
Monitoring	Service health checks and structured logs for the local demo; centralized production monitoring is future-phase scope
Backup	Local PostgreSQL backup/restore validation for the demo; production recovery objectives are future-phase scope
Initial Delivery Scope
Run all 13 business services, API Gateway, Django Admin Portal, PostgreSQL logical databases and required workers locally with Docker Compose.
Use Jenkins for CI checks such as dependency installation, lint/static checks, tests and build validation.
Do not deploy to public production infrastructure or process live customer payments in this release.
Production-specific user stories in this Epic remain documented for a future phase and must not block the local demo.
3. Business and Technical Rules
Rule ID	Rule
BR-DEVOPS-001	Application services must be reproducibly buildable.
BR-DEVOPS-002	Container images must use controlled versions and tags.
BR-DEVOPS-003	PostgreSQL data must survive container recreation.
BR-DEVOPS-004	Source code changes must follow the documented Git workflow.
BR-DEVOPS-005	Jenkins must execute required checks before deployment.
BR-DEVOPS-006	Failed mandatory tests must prevent pipeline progression.
BR-DEVOPS-007	Production credentials must be managed securely.
BR-DEVOPS-008	Deployment must use controlled environment-specific configuration.
BR-DEVOPS-009	Production APIs must be exposed securely over HTTPS.
BR-DEVOPS-010	Database backup and restore procedures must be tested.
BR-DEVOPS-011	Production health and application errors must be monitored.
BR-DEVOPS-012	A failed release must have a documented recovery strategy.
BR-DEVOPS-013	Deployment and recovery procedures must be documented.
BR-DEVOPS-014	Production release acceptance must be supported by evidence.
BR-DEVOPS-015	Database migrations must be handled as controlled deployment steps.
BR-DEVOPS-016	Secrets must never be included in Docker images, Git commits or build logs.
BR-DEVOPS-017	Container processes should run with the least privileges practical.
BR-DEVOPS-018	Database storage must not depend on a container's disposable filesystem.
4. Detailed User Stories
US-DEVOPS-001: Dockerfiles
User Story:

As a developer, I want Dockerfiles so that application services can be containerized.

Definition of Ready (DoR):

Application entry points are established.
Required runtime dependencies are identified.
Python and application versions are selected.
Runtime environment variables are documented.
Service startup commands are defined.
Build and runtime requirements are separated.
Definition of Done (DoD):

Required Dockerfiles are created.
Application images build successfully.
Images use controlled base-image versions.
Dependencies are installed reproducibly.
Runtime configuration is externally supplied.
Containers start successfully.
Sensitive information is not embedded in images.
Image build instructions are documented.
Acceptance Criteria:

FastAPI service image builds successfully.
Django service image builds successfully.
Background worker image is available if the worker is a separately deployed process.
Images install the required locked dependencies.
Containers start using documented commands.
Application configuration is supplied through environment variables or approved secret mechanisms.
Docker build context excludes unnecessary files using .dockerignore.
Runtime containers do not contain development-only tools unnecessarily.
Images do not contain actual credentials or production .env files.
Container startup and health behavior can be verified.
Images use a non-root runtime user where practical.
Required Fields / Build Metadata:

Field	Type	Purpose
service_name	String	Service being containerized
dockerfile_path	String	Dockerfile location
base_image	String	Base image and version
image_name	String	Built image name
image_tag	String	Image version tag
build_context	String	Docker build context
build_status	Enum	SUCCESS / FAILED
build_timestamp	DateTime	Build time
git_commit_sha	String	Source revision
Suggested Files:

Dockerfile
docker/
├── fastapi.Dockerfile
├── django.Dockerfile
└── worker.Dockerfile
.dockerignore
The exact arrangement can be finalized based on whether each service shares one build context and dependency set.

Dependencies: EPIC-16, EPIC-17.

US-DEVOPS-002: Docker Compose
User Story:

As a developer, I want Docker Compose so that application services can run together.

Definition of Ready (DoR):

Required application services are identified.
Container dependencies are documented.
Internal service communication is designed.
Environment variables are defined.
Network and volume requirements are documented.
Definition of Done (DoD):

Docker Compose configuration is created.
Required services start successfully.
Containers communicate through the configured network.
Health checks and dependency behavior are configured.
Startup and shutdown procedures are documented.
Local environment execution is verified.
Acceptance Criteria:

Required application services can be started using Docker Compose.
FastAPI can communicate with PostgreSQL.
Django communicates with the API Gateway and protected FastAPI service APIs according to the approved architecture; it never connects directly to business-service databases.
Background worker can access required services.
Services use the configured Docker network.
Service configuration is environment-driven.
Service dependencies and health checks are configured appropriately.
Application startup does not assume that PostgreSQL is ready immediately when its container starts.
Containers can be stopped and restarted using documented commands.
Application services can be rebuilt without manually recreating their configuration.
Required Fields / Compose Configuration:

Field	Type	Purpose
service_name	String	Compose service
image	String	Container image
build	Object	Build configuration
ports	List	Published ports
environment	Object	Runtime environment
depends_on	Object	Dependency relationships
networks	List	Service network
volumes	List	Persistent or mounted storage
healthcheck	Object	Container health check
restart	String	Restart policy
Suggested File:

docker-compose.yml
Suggested Services:

api-gateway
auth-service
user-service
catalog-service (includes Category Management)
inventory-service
cart-service
wishlist-service
pricing-service
promotion-service
order-service
payment-service
return-service
review-service
notification-service
notification-worker and required outbox-forwarding workers
django-admin
postgres (one local server may host 13 separate logical databases and service-specific roles)
jenkins (optional CI infrastructure; may run outside the application Compose stack)
nginx is not required for the initial local demo; consider only for a future production profile.
Jenkins is a CI tool and does not need to be part of the local application Docker Compose stack.

Dependencies: US-DEVOPS-001, US-FOUND-002, US-FOUND-003, US-FOUND-010.

US-DEVOPS-003: Persistent PostgreSQL Storage
User Story:

As a developer, I want persistent PostgreSQL storage so that container restarts do not destroy database data.

Definition of Ready (DoR):

PostgreSQL container configuration is established.
Database data directory is identified.
Volume strategy is selected.
Database permissions are documented.
Backup and restore requirements are understood.
Definition of Done (DoD):

PostgreSQL uses persistent storage.
Container recreation preserves database data.
Volume permissions are verified.
Backup procedures can access the database.
Database restart and recovery scenarios are tested.
Storage documentation is updated.
Acceptance Criteria:

PostgreSQL data is stored in a persistent Docker volume or approved persistent storage.
Restarting the PostgreSQL container does not destroy database records.
Recreating the PostgreSQL container preserves the database when the persistent volume is retained.
Application containers connect using the internal database service address.
Database credentials are not hardcoded in Compose configuration.
Volume permissions support safe database operation.
Backup and restore procedures work with the configured storage strategy.
Destructive volume deletion is not part of normal application deployment.
Required Fields / Volume Metadata:

Field	Type	Purpose
volume_name	String	Persistent volume name
service_name	String	PostgreSQL service
mount_path	String	Database data directory
database_name	String	Database name
backup_location	String	Backup destination
persistence_status	Boolean	Persistence enabled
last_verified_at	DateTime	Last persistence test
Suggested Compose Volume:

volumes:
  postgres_data:

services:
  db:
    image: postgres:18
    volumes:
      - postgres_data:/var/lib/postgresql/data
The actual PostgreSQL image version must match the selected project database version. Production configuration must use a controlled image tag and tested upgrade plan.

Dependencies: US-DEVOPS-002, US-FOUND-003, US-FOUND-005.

US-DEVOPS-004: GitHub Repository Workflow
User Story:

As a developer, I want a GitHub repository workflow so that code changes are version-controlled.

Definition of Ready (DoR):

Repository is available.
Branching strategy is agreed.
Commit message conventions are documented.
Pull-request requirements are identified.
Protected branch policy is defined.
Definition of Done (DoD):

Git workflow is documented.
Branch and commit practices are defined.
Pull-request process is documented.
Merge requirements are established.
Repository access permissions are configured.
Git workflow documentation is available.
Acceptance Criteria:

Main development and release branches follow the agreed strategy.
Feature branches use a consistent naming convention.
Commit messages follow an agreed convention.
Changes are reviewed through pull requests where applicable.
Required CI checks run before protected-branch merges.
Secrets and environment files are excluded from Git.
Repository permissions follow least privilege.
Release tags identify deployable versions.
Git history can identify the source revision of a release.
Branch and commit practices are documented.
Required Fields / Git Metadata:

Field	Type	Purpose
repository_name	String	Repository
branch_name	String	Branch
commit_sha	String	Commit reference
commit_message	String	Commit description
author	String	Commit author
pull_request_id	Integer	Pull request reference
target_branch	String	Merge destination
review_status	Enum	Review state
release_tag	String	Release identifier
Suggested Branches:

main
develop
feature/<feature-name>
bugfix/<bug-name>
hotfix/<issue-name>
release/<version>
This is a proposed Git Flow-style approach; the team may choose a simpler trunk-based approach if preferred.

Dependencies: EPIC-16, EPIC-17.

US-DEVOPS-005: Jenkins Repository Checkout
User Story:

As a DevOps engineer, I want Jenkins to check out code so that the pipeline can process changes.

Definition of Ready (DoR):

Jenkins is installed and accessible.
GitHub repository URL is configured.
Jenkins repository credentials or access mechanism is established.
Pipeline trigger strategy is defined.
Jenkins agent requirements are documented.
Definition of Done (DoD):

Jenkins pipeline checks out the configured repository.
Required branch or commit can be selected.
Checkout credentials are managed securely.
Pipeline can identify the checked-out revision.
Checkout failures are reported.
Checkout behavior is verified.
Acceptance Criteria:

Jenkins can access the project repository.
Pipeline can check out the configured branch.
Checkout can retrieve the required commit.
Credentials are stored in Jenkins credentials management.
Repository access tokens are not hardcoded in the Jenkinsfile.
Pipeline records the checked-out commit SHA.
Checkout failures stop the pipeline.
Webhook or polling triggers follow the approved strategy.
Required Fields / Pipeline Metadata:

Field	Type	Purpose
repository_url	String	GitHub repository
branch_name	String	Target branch
commit_sha	String	Checked-out commit
credential_id	String	Jenkins credential reference
build_number	Integer	Jenkins build number
build_status	Enum	BUILDING / SUCCESS / FAILURE
triggered_by	String	Pipeline trigger
Suggested Files:

Jenkinsfile
.github/
└── ...
Dependencies: US-DEVOPS-004, EPIC-16.

US-DEVOPS-006: Jenkins Automated Tests
User Story:

As a DevOps engineer, I want Jenkins to execute tests so that faulty changes are detected.

Definition of Ready (DoR):

Pytest suite is available.
Test dependencies are documented.
PostgreSQL test environment is available.
Required environment variables are configured.
Test execution commands are documented.
Quality-gate policy is agreed.
Definition of Done (DoD):

Jenkins executes the required test suites.
Test reports are generated.
Failed mandatory tests stop pipeline progression.
Coverage reports are generated where configured.
Test environment cleanup is verified.
Test results are associated with the build.
Acceptance Criteria:

Jenkins executes the configured automated test suites.
Unit tests execute successfully in the pipeline.
API and database integration tests execute in the configured test environment.
Test failures cause the required pipeline stage to fail.
Failed mandatory tests prevent progression to Docker release and deployment stages.
Test reports are published.
Test coverage results are recorded.
Test credentials and configuration are handled securely.
Production database and payment accounts are never used for test execution.
Required Fields / Test Pipeline Metadata:

Field	Type	Purpose
build_number	Integer	Jenkins build
test_suite	String	Test group
total_tests	Integer	Total tests
passed_tests	Integer	Passed tests
failed_tests	Integer	Failed tests
skipped_tests	Integer	Skipped tests
coverage_percent	Decimal	Code coverage
test_report_path	String	Report artifact
stage_status	Enum	Stage result
Dependencies: US-DEVOPS-005, EPIC-17.

US-DEVOPS-007: Jenkins Docker Image Build
User Story:

As a DevOps engineer, I want Jenkins to build Docker images so that application artifacts are created consistently.

Definition of Ready (DoR):

Dockerfiles are available.
Build context is established.
Image naming conventions are agreed.
Image tagging policy is defined.
Registry destination is selected.
CI tests have passed.
Definition of Done (DoD):

Jenkins builds required Docker images.
Images use approved tags.
Build metadata is recorded.
Images are scanned according to the agreed policy.
Build failures are reported.
Images can be retrieved for deployment.
Acceptance Criteria:

Jenkins builds the required application images.
Image names follow the approved convention.
Images are tagged with a unique build or commit identifier.
Release images receive an approved release tag.
Failed image builds stop the pipeline.
Build metadata identifies the source commit.
Images are pushed to the configured registry after required checks.
Registry credentials are managed securely.
Images do not contain production secrets.
Image tags can be traced to the corresponding source revision.
Required Fields / Image Metadata:

Field	Type	Purpose
image_name	String	Image repository
image_tag	String	Image tag
registry_url	String	Registry location
build_number	Integer	Jenkins build
commit_sha	String	Source commit
image_digest	String	Immutable image digest
scan_status	Enum	Security scan result
push_status	Enum	Registry push result
created_at	DateTime	Image build time
Suggested Image Tagging:

ecommerce-api:<git-commit-sha>
ecommerce-api:<release-version>
Use immutable commit-based tags for deployment references rather than relying only on mutable latest tags.

Dependencies: US-DEVOPS-001, US-DEVOPS-005, US-DEVOPS-006.

US-DEVOPS-008: Deployment Automation
User Story:

As a DevOps engineer, I want deployment automation so that approved releases can be deployed.

Definition of Ready (DoR):

Deployment environment is provisioned.
Image registry is configured.
Deployment credentials are established.
Environment-specific settings are documented.
Database migration process is agreed.
Release approval requirements are defined.
Rollback strategy is documented.
Definition of Done (DoD):

Jenkins deploys approved releases.
Environment configuration is injected securely.
Deployment process is repeatable.
Migrations execute through the controlled release process.
Health checks run after deployment.
Deployment result is recorded.
Failed deployment triggers the agreed recovery process.
Acceptance Criteria:

Only approved pipeline builds can be deployed to production.
Deployment uses versioned application images.
Deployment uses controlled credentials and environment configuration.
Secrets are supplied through approved secret mechanisms.
Database migrations are executed in a controlled stage.
Deployment waits for required service health checks.
Deployment failures are reported.
Deployment result identifies the release version and commit SHA.
Deployment process does not expose credentials in build logs.
Post-deployment smoke tests are executed.
Failed releases follow the approved rollback or recovery procedure.
Required Fields / Deployment Metadata:

Field	Type	Purpose
deployment_id	UUID/String	Deployment identifier
environment	String	Target environment
release_version	String	Release version
image_digest	String	Image deployed
commit_sha	String	Source revision
deployed_by	String	Initiating identity
deployment_status	Enum	PENDING / SUCCESS / FAILED
started_at	DateTime	Deployment start
completed_at	DateTime	Deployment completion
approval_reference	String	Release approval
Dependencies: US-DEVOPS-007, US-DEVOPS-010, US-DEVOPS-012, EPIC-17.

US-DEVOPS-009: HTTPS and Reverse Proxy
User Story:

As an operator, I want HTTPS and reverse proxy configuration so that production APIs are securely exposed.

Definition of Ready (DoR):

Production hostname or domain is selected.
Reverse proxy technology is selected.
TLS certificate approach is defined.
Public and internal service ports are documented.
Routing requirements for FastAPI and Django are established.
Definition of Done (DoD):

Reverse proxy is configured.
TLS certificates are installed and verified.
HTTPS routing works.
Unsecured public HTTP requests are redirected or handled according to policy.
Internal application services are not unnecessarily exposed publicly.
Certificate renewal and expiry monitoring are documented.
Acceptance Criteria:

Production API is accessible over HTTPS.
TLS certificate is valid for the configured hostname.
Reverse proxy routes requests to the correct service.
Public traffic reaches the approved entry point.
Application and database internal ports are not publicly exposed unnecessarily.
HTTP-to-HTTPS behavior follows the approved security policy.
TLS configuration uses approved protocol and cipher settings.
Reverse proxy headers are handled safely.
Certificate renewal and expiration are monitored.
Health-check routing is available as required.
Required Fields / Proxy Configuration:

Field	Type	Purpose
domain_name	String	Public hostname
upstream_service	String	Backend service
upstream_port	Integer	Internal port
tls_certificate_path	String	Certificate location
tls_private_key_path	Secret Path	Private key location
proxy_timeout	Integer	Upstream timeout
max_body_size	String	Maximum request size
redirect_https	Boolean	HTTP-to-HTTPS behavior
Suggested Files:

docker/
└── nginx/
    ├── nginx.conf
    └── conf.d/
        └── ecommerce.conf
Dependencies: US-DEVOPS-002, US-DEVOPS-008, US-FOUND-010.

US-DEVOPS-010: Database Backups and Recovery
User Story:

As an operator, I want database backups so that data can be recovered.

Definition of Ready (DoR):

PostgreSQL version and storage strategy are known.
Backup type is selected.
Backup frequency is defined.
Backup retention policy is agreed.
Backup destination and access controls are defined.
Recovery objectives are documented.
Definition of Done (DoD):

Automated or documented backup process is available.
Backups are stored in an approved location.
Backup integrity can be checked.
Restore procedures are documented.
Restore testing is completed.
Backup and recovery results are recorded.
Acceptance Criteria:

Database backups can be generated successfully.
Backup files are stored outside the disposable database container filesystem.
Backup access is restricted.
Backup files are protected against unauthorized access.
Backup retention follows the approved policy.
Failed backup operations generate alerts.
Database can be restored into a controlled recovery environment.
Restored data is verified.
Restore procedures are tested periodically.
Recovery time and data-loss exposure are measured against approved RTO and RPO objectives.
Backup and restore execution is documented.
Required Fields / Backup Metadata:

Field	Type	Purpose
backup_id	UUID/String	Backup identifier
database_name	String	Database
backup_type	Enum	LOGICAL / PHYSICAL
backup_location	String	Storage location
backup_size_bytes	Integer	Backup size
backup_status	Enum	SUCCESS / FAILED
started_at	DateTime	Backup start
completed_at	DateTime	Backup completion
checksum	String	Integrity verification
retention_until	DateTime	Retention deadline
restore_test_status	Enum	NOT_TESTED / PASSED / FAILED
Suggested Initial Strategy:

Regular logical backups using pg_dump.
A controlled backup retention policy.
Restore validation using pg_restore in a separate environment.
Evaluate physical backups and point-in-time recovery if production recovery objectives require them.
Dependencies: US-DEVOPS-003, US-DEVOPS-008.

US-DEVOPS-011: Monitoring and Alerts
User Story:

As an operator, I want monitoring and alerts so that production problems can be identified.

Definition of Ready (DoR):

Critical services are identified.
Health-check endpoints are available.
Log and metric requirements are defined.
Alert thresholds are agreed.
Alert recipients and escalation rules are documented.
Definition of Done (DoD):

Operational health monitoring is available.
Application errors can be inspected.
Critical infrastructure metrics are collected.
Alerts are configured for agreed conditions.
Monitoring is tested.
Operational documentation is updated.
Acceptance Criteria:

FastAPI health status is monitored.
Django service health is monitored.
PostgreSQL availability is monitored.
Background worker health is monitored.
Application error rates are observable.
Resource usage can be monitored.
Critical failures trigger configured alerts.
Backup failures trigger alerts.
Monitoring data does not expose sensitive information.
Operators can identify the affected service and relevant time window.
Alert delivery is tested.
Required Fields / Monitoring Metrics:

Field	Type	Purpose
service_name	String	Monitored service
metric_name	String	Metric
metric_value	Decimal	Observed value
metric_unit	String	Unit
status	Enum	HEALTHY / WARNING / CRITICAL
alert_rule	String	Trigger rule
alert_timestamp	DateTime	Alert time
incident_reference	String	Incident identifier
environment	String	Environment
Suggested Monitoring Areas:

API availability and latency.
HTTP 4xx and 5xx error rates.
PostgreSQL connections and storage.
Background queue depth and failed jobs.
Container CPU and memory.
Disk utilization.
Backup success and freshness.
TLS certificate expiration.
Dependencies: US-DEVOPS-008, US-DEVOPS-009, US-DEVOPS-010, US-FOUND-009, US-FOUND-010.

US-DEVOPS-012: Deployment Rollback
User Story:

As a DevOps engineer, I want rollback capability so that failed deployments can be recovered.

Definition of Ready (DoR):

Release versioning is established.
Previous stable image is retained.
Deployment history is recorded.
Rollback triggers are documented.
Database migration compatibility requirements are established.
Definition of Done (DoD):

Previous application image can be redeployed.
Rollback procedure is documented.
Rollback is tested in a controlled environment.
Health checks validate the recovered release.
Deployment history records the rollback.
Database recovery limitations are documented.
Acceptance Criteria:

Previous stable application image can be identified.
Authorized operators can initiate rollback.
Rollback restores the previous application version.
Rollback result is verified through health checks.
Rollback records identify the failed and restored versions.
Application configuration is compatible with the restored release.
Database migration rollback or forward-fix strategy is documented.
Destructive schema changes do not rely on an untested automatic downgrade.
Rollback failures are reported.
Recovery procedures are tested before production reliance.
Required Fields / Rollback Metadata:

Field	Type	Purpose
rollback_id	UUID/String	Rollback identifier
failed_release	String	Failed version
target_release	String	Previous stable version
failed_image_digest	String	Failed image
target_image_digest	String	Restored image
initiated_by	String	Operator
rollback_reason	Text	Reason
rollback_status	Enum	PENDING / SUCCESS / FAILED
started_at	DateTime	Start time
completed_at	DateTime	Completion time
Dependencies: US-DEVOPS-007, US-DEVOPS-008, US-DEVOPS-010.

US-DEVOPS-013: Deployment and Release Documentation
User Story:

As a project owner, I want deployment and release documentation so that the environment can be maintained.

Definition of Ready (DoR):

Deployment architecture is documented.
Environment configuration is established.
Deployment workflow is known.
Recovery and backup procedures are identified.
Documentation structure is agreed.
Definition of Done (DoD):

Setup instructions are documented.
Deployment steps are documented.
Environment variables are documented without secrets.
Backup and restore procedures are documented.
Rollback steps are documented.
Release notes and operational instructions are available.
Acceptance Criteria:

Local development setup is documented.
Docker Compose startup instructions are documented.
Environment configuration requirements are documented.
Database migration commands are documented.
Jenkins pipeline stages are documented.
Production deployment instructions are documented.
HTTPS and reverse proxy configuration is documented.
Backup and restore instructions are documented.
Rollback and recovery procedures are documented.
Monitoring and troubleshooting guidance is available.
Release history can be traced.
Documentation does not contain real secrets.
Required Documentation Metadata:

Field	Type	Purpose
document_id	String	Document identifier
document_name	String	Document title
document_version	String	Version
environment	String	Applicable environment
owner	String	Document owner
last_updated_at	DateTime	Update time
release_version	String	Related release
approval_status	Enum	DRAFT / REVIEWED / APPROVED
Suggested Documentation Structure:

docs/
├── architecture/
├── deployment/
│   ├── local-setup.md
│   ├── docker-setup.md
│   ├── jenkins-pipeline.md
│   ├── production-deployment.md
│   ├── environment-configuration.md
│   ├── database-backup-restore.md
│   ├── rollback-procedure.md
│   └── troubleshooting.md
└── releases/
    └── release-notes.md
Dependencies: All relevant implementation stories in EPIC-16 through EPIC-18.

US-DEVOPS-014: Production Acceptance Checks
User Story:

As a project owner, I want production acceptance checks so that release sign-off is evidence-based.

Definition of Ready (DoR):

Production acceptance criteria are documented.
Required quality gates are agreed.
Deployment environment is ready.
Release approval roles are identified.
Required evidence and test reports are defined.
Rollback and recovery procedures are available.
Definition of Done (DoD):

Production acceptance checklist is created.
Required checks are executed.
Evidence is retained.
Outstanding risks are documented.
Required approvals are recorded.
Release sign-off is completed or explicitly rejected.
Acceptance Criteria:

Required checks and approvals are recorded.
Production application health checks pass.
Critical API smoke tests pass.
Critical authentication and authorization scenarios pass.
Checkout, order and payment scenarios are validated using approved test methods.
Database migrations are verified.
HTTPS and reverse proxy behavior are verified.
Backup and recovery readiness is checked.
Monitoring and alerts are verified.
No unapproved critical or high-severity defects remain.
Known limitations and residual risks are documented.
Release approval is recorded by an authorized person.
Deployment version and commit SHA are recorded.
Release sign-off can be audited.
Required Fields / Acceptance Metadata:

Field	Type	Purpose
acceptance_id	UUID/String	Acceptance record
release_version	String	Release version
commit_sha	String	Source revision
environment	String	Target environment
checklist_item	String	Acceptance requirement
check_result	Enum	PASS / FAIL / BLOCKED
evidence_reference	String	Test or deployment evidence
defect_reference	String	Related defect
approved_by	String	Approver
approval_status	Enum	PENDING / APPROVED / REJECTED
signed_off_at	DateTime	Sign-off time
Suggested Acceptance Checklist:

Application services healthy.
Database reachable and migrations current.
API smoke tests passing.
Authentication and RBAC verified.
Checkout and payment scenarios validated.
HTTPS certificate valid.
Backup status verified.
Monitoring and alerting functional.
Rollback process available.
Deployment and release documentation updated.
Dependencies: US-DEVOPS-006, US-DEVOPS-008, US-DEVOPS-009, US-DEVOPS-010, US-DEVOPS-011, US-DEVOPS-012, US-DEVOPS-013.

5. Jenkins CI/CD Pipeline – Proposed Stages
Stage	Activity	Failure Behavior
1. Checkout	Fetch GitHub source	Stop pipeline
2. Install	Install locked dependencies	Stop pipeline
3. Static Checks	Ruff, type checks and configured security checks	Apply quality gate
4. Unit Tests	Execute service-level Pytest unit tests	Stop pipeline
5. Integration / Contract Tests	PostgreSQL and service API contract tests	Stop pipeline
6. Build Images	Build Docker images for all changed services	Stop pipeline
7. Local Stack Validation	Start the required Docker Compose services	Stop pipeline
8. Migrations	Run the owning service's Alembic migrations	Stop pipeline
9. Smoke Tests	Verify gateway, service health and key local API flows	Stop pipeline
10. Test Evidence	Publish test and coverage reports	Stop pipeline if required evidence is missing
11. Build Record	Record commit, image tags and pipeline result	Report build outcome
Publishing to a public image registry, production approval, public deployment, production migrations and production rollback are future-phase pipeline stages and are not required for the initial local demo.

6. Environment Strategy
Environment	Initial project status	Purpose / Data
Local Development	In scope	Run services locally with synthetic development data
Local Testing	In scope	Automated/manual validation with isolated synthetic test data
Staging	Future phase	Production-like release validation with sanitized or synthetic data
Production	Future phase; out of initial demo scope	Live application and authorized customer data, only after separate approval
Environment secrets, database credentials and payment-provider credentials must remain separate.

7. Cross-Epic Dependencies
Related Epic	Dependency
EPIC-01	Authentication and secure access
EPIC-05	Inventory consistency
EPIC-08	Order lifecycle
EPIC-09	Payment integration
EPIC-12	Admin application
EPIC-15	Background notification worker
EPIC-16	Application and database foundation
EPIC-17	Tests, static checks and performance validation
EPIC-18	Deployment and operations
8. Common Definition of Ready
Before development:

Deployment objective is understood.
Target environment is identified.
Required credentials and access are available.
Security and configuration requirements are defined.
Acceptance criteria are agreed.
Dependencies are documented.
Recovery implications are considered.
9. Common Definition of Done
A story is complete only when:

Implementation is complete.
Required configuration is version-controlled without secrets.
Automated checks pass.
Deployment behavior is verified.
Documentation is updated.
Logs and operational evidence are available.
Security requirements are satisfied.
Recovery behavior is understood.
Code review is completed.
Git changes are committed and pushed.
Acceptance criteria are demonstrated.
10. Review Status
EPIC-18: Approved User Story Baseline – Microservices Aligned

The 14 user stories are part of the approved baseline. The initial delivery scope is local development, automated testing and a reproducible local demo. Production hosting, live payment processing and public release operations are future-phase work.

No story points, sprint assignments or implementation tasks are finalized in this document.




