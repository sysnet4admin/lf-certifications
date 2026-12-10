# CNPA Practice Exam 03

[한국어](exam-03.ko.md)

> These are original, AI-assisted practice questions based on the public exam scope. This is an unofficial practice exam.
> This material follows the repository [LICENSE](../../../LICENSE).

This practice exam for the Certified Cloud Native Platform Engineering Associate (CNPA) has 85 questions.
Choose the best answer to each question. Set aside 120 minutes and keep the answer key closed until you finish.
[Linux Foundation multiple-choice exam instructions](https://docs.linuxfoundation.org/tc-docs/certification/important-instructions-mc)

## Domains and weights

Question counts approximate the published domain weights.
[Linux Foundation CNPA exam page](https://training.linuxfoundation.org/certification/certified-cloud-native-platform-engineering-associate-cnpa/)

| Domain | Official weight | Questions | Question numbers |
|---|---:|---:|---|
| Core platform engineering | 36% | 31 | 1–31 |
| Platform observability, security, and conformance | 20% | 17 | 32–48 |
| Continuous delivery in platform engineering | 16% | 13 | 49–61 |
| Platform APIs and infrastructure provisioning | 12% | 10 | 62–71 |
| Internal developer platforms and developer experience | 8% | 7 | 72–78 |
| Measuring platform outcomes | 8% | 7 | 79–85 |
| **Total** | **100%** | **85** | **1–85** |

## Core platform engineering

### 1. A platform team publishes an API, and support is flooded by questions about typical settings and first use. What change best lowers this onboarding cost?

- A. Publish the backend deployment diagram as the only guide
- B. Increase the API rate limit for new users
- C. Provide a short, tested example for the common first task
- D. Add advanced settings to the default request form

<details><summary>Answer and explanation</summary>

**C**

A working example makes the supported workflow concrete and helps users select valid settings without opening a ticket.

</details>

### 2. Engineers no longer use a platform capability that costs significant maintenance time. What should a platform product owner examine before deciding to remove it?

- A. Only the number of recent commits in the capability repository
- B. How long the capability's homepage has been published
- C. Whether a replacement can use the same name
- D. Remaining consumers and their migration options

<details><summary>Answer and explanation</summary>

**D**

Low aggregate usage can conceal a critical dependency. Reviewing actual consumers and alternatives makes retirement a deliberate product decision.

</details>

### 3. A provider team changes database backup schedules. Product teams should see a stable policy and clear notice of changes. What should the platform team own?

- A. The provider's commercial backup product roadmap
- B. Every internal setting of the provider's backup scheduler
- C. The user-facing policy and communication about changes
- D. Each product team's database schema

<details><summary>Answer and explanation</summary>

**C**

The platform team owns the user experience and service contract. It coordinates with providers so backend changes are reflected in the policy users rely on.

</details>

### 4. The organization has an approved artifact repository and is considering building a new one because a few teams ask for better discovery. What should the platform team test first?

- A. Whether search over existing artifacts meets the need
- B. Whether each team wants its own registry administration account
- C. Whether teams can manually copy every artifact to another system
- D. Whether a new repository can be written in the preferred language

<details><summary>Answer and explanation</summary>

**A**

Validate the smallest user-facing change first. Better discovery may require integration or metadata rather than a new storage backend.

</details>

### 5. Two teams pilot a template successfully. Ten more want to adopt it, including services with different release workflows. How should the platform scale it?

- A. Make the pilot template mandatory immediately across the organization
- B. Expand in stages and incorporate feedback
- C. Wait for every team to adopt exactly the same release cadence
- D. Fork the entire platform separately for each group

<details><summary>Answer and explanation</summary>

**B**

A staged expansion tests whether the template generalizes beyond early adopters while the platform team can still respond to feedback.

</details>

### 6. A template upgrade adds recommended security headers. It would overwrite product teams' locally customized routing configurations if applied verbatim. What should the platform provide?

- A. A reviewed update that teams can merge selectively
- B. A new repository for every upgraded service
- C. A policy requiring teams to remove all local routing features
- D. An automatic reset to the latest template without a diff

<details><summary>Answer and explanation</summary>

**A**

A guided update lets teams adopt the supported improvement while preserving their configuration and reviewing differences.

</details>

### 7. A provider bills a shared data processing service by usage. Teams want cost visibility without losing shared infrastructure benefits. What should the platform add?

- A. Give product teams access to all provider billing administration
- B. Attribute usage to teams and display the associated costs
- C. Use a different billing currency for each team's consumption
- D. Show only the total invoice to every team

<details><summary>Answer and explanation</summary>

**B**

Usage attribution can show each team's cost without splitting the underlying service. It also supports discussions about efficient consumption.

</details>

### 8. A platform team collects feedback consistently, then starts analyzing it by team and workflow to prioritize changes. Which maturity aspect is changing most directly?

- A. Measurement
- B. Investment
- C. Adoption
- D. Interfaces

<details><summary>Answer and explanation</summary>

**A**

The measurement aspect covers collecting feedback and drawing insights from it. Segmentation helps turn consistent collection into decisions.

</details>

### 9. Product teams use the platform voluntarily and regularly contribute reusable capabilities to its ecosystem. Which CNCF adoption pattern does this illustrate?

- A. Erratic
- B. Extrinsic push
- C. Participatory
- D. Centrally tracked

<details><summary>Answer and explanation</summary>

**C**

Participatory adoption goes beyond voluntary use. Consumers also contribute to the platform and its capability ecosystem.

</details>

### 10. Users never schedule routine upgrades for a shared platform capability. Its provider handles version rollout and maintenance within a documented service contract. Which operations pattern is closest?

- A. Managed services
- B. By request
- C. Custom processes
- D. Centrally tracked inventory only

<details><summary>Answer and explanation</summary>

**A**

The managed-services operations pattern provides maintained capabilities throughout their lifecycle. The provider owns routine upgrades within the service contract.

</details>

### 11. A director wants the highest maturity rating for every platform aspect this quarter, even where users see little benefit. How should the team apply the CNCF model?

- A. Choose improvements whose expected outcomes justify the investment
- B. Choose the most mature competitor as a mandatory benchmark
- C. Average all aspect ratings to select a single technical upgrade
- D. Adopt every highest-level practice as a prerequisite for launch

<details><summary>Answer and explanation</summary>

**A**

Higher maturity requires time and funding. The model helps identify relevant next steps based on organizational outcomes and tradeoffs.

</details>

### 12. Preview environments left behind by abandoned branches raise platform costs. What capability most directly addresses this?

- A. A larger compute node pool
- B. Automatic cleanup when a preview expires
- C. An extra dashboard showing preview creation only
- D. A permanent namespace per experimental branch

<details><summary>Answer and explanation</summary>

**B**

Lifecycle-based cleanup removes abandoned capacity. Retention or renewal can be explicit for previews that still serve a purpose.

</details>

### 13. Ten teams use the same staging environment, and their incompatible changes frequently invalidate each other's release tests. What design best addresses that immediate problem?

- A. Run both candidates at the same time with shared data
- B. Isolate the conflicting release candidates
- C. Require teams to run integration tests after production deployment
- D. Use a larger staging cluster with the same shared namespace and dependencies

<details><summary>Answer and explanation</summary>

**B**

Isolate the candidates and the dependencies they modify so one team's changes cannot alter another team's test conditions.

</details>

### 14. All replicas of a critical service run in one availability zone. Which placement improvement reduces exposure to a zone outage?

- A. Spread replicas across availability zones
- B. Place the same replica in two namespaces
- C. Increase replica count while keeping placement in the original zone
- D. Resize the CPU limit in each replica

<details><summary>Answer and explanation</summary>

**A**

Replicas in distinct failure domains can keep serving when one domain is lost, subject to the availability of required dependencies.

</details>

### 15. A managed database replicates changes to a standby. A mistaken deletion was immediately replicated. What is needed to recover the deleted records?

- A. More synchronous replicas in the same configuration
- B. A failover to a standby that already applied the deletion
- C. A tested restore from an earlier backup or point-in-time history
- D. An API endpoint reporting replica lag

<details><summary>Answer and explanation</summary>

**C**

Replication improves availability but can propagate bad writes. Recovering prior data requires history that can be restored to a known point.

</details>

### 16. An asynchronous order worker may process a message even if its acknowledgement is lost. What property should the application implement?

- A. Longer names for queue topics
- B. Idempotent processing keyed by order or message identity
- C. A different order ID whenever a message is retried
- D. A larger image for workers with more dependencies

<details><summary>Answer and explanation</summary>

**B**

A durable queue may redeliver unacknowledged work. Idempotent handlers prevent duplicate business effects when the same message is processed again.

</details>

### 17. Several HTTP services must share one externally reachable entry point, with traffic routed by host name. Which platform capability addresses this?

- A. A stream of deployment audit records
- B. A persistent block storage volume
- C. An application build cache
- D. An HTTP gateway with host-based routing

<details><summary>Answer and explanation</summary>

**D**

A gateway can route incoming HTTP requests to the correct service based on the requested host. Storage and build tools do not route requests.

</details>

### 18. A Kubernetes container requests 250m of CPU and has a higher CPU limit. What does its CPU request primarily inform during placement?

- A. The CPU billing amount set by the cloud provider
- B. The exact CPU usage the application must maintain
- C. The maximum runtime CPU usage allowed by the limit
- D. Capacity accounted for by the scheduler during placement

<details><summary>Answer and explanation</summary>

**D**

Scheduling accounts for resource requests when choosing a node. Actual use varies, and the limit separately controls maximum usage.

</details>

### 19. A team provisions separate namespaces for tenants of a shared cluster and assumes that alone blocks calls between tenants. What should the platform verify?

- A. Whether the namespace names are sufficiently different
- B. Whether each tenant deploys a different image
- C. Enforced network policy and scoped RBAC
- D. Whether the portal displays each namespace on a separate page

<details><summary>Answer and explanation</summary>

**C**

Namespaces scope resources and permissions, but they do not automatically isolate network traffic. Effective isolation depends on explicit controls and their enforcement.

</details>

### 20. A provider sends an asynchronous request ID when a cluster is ordered. The developer wants to know when it is available. What should the platform expose?

- A. The complete set of unrelated provider API events
- B. A successful response only for accepting the initial order
- C. Only a count of open support tickets
- D. Request progress and readiness status

<details><summary>Answer and explanation</summary>

**D**

An accepted request can still be pending. Exposing status separates successful submission from readiness to use the resource.

</details>

### 21. A cloud resource was created manually and must now join a declarative infrastructure workflow without replacing it. What should the migration do first?

- A. Apply the desired file repeatedly until the tool discovers the resource by name
- B. Remove the existing resource from the provider before writing its definition
- C. Import the existing resource and inspect the plan
- D. Create a duplicate resource using the new workflow

<details><summary>Answer and explanation</summary>

**C**

An explicit import or adoption step ties declared management to the existing object. A plan then shows whether applying the definition would change or replace it.

</details>

### 22. Two automation runs try to apply different infrastructure plans to the same shared state. What helps prevent conflicting writes?

- A. Make both plans read-only only after they finish
- B. Give each run a different terminal session
- C. Use state locking to serialize writes
- D. Run both plans at the same time with the same identity

<details><summary>Answer and explanation</summary>

**C**

A lock or equivalent control ensures one writer changes shared state at a time. Other applies must use the resulting state when they proceed.

</details>

### 23. A deployment field belongs to an autoscaler. A separate declarative tool overwrites the field on every sync, causing a tug-of-war. What should the platform change?

- A. Increase both reconciliation frequencies
- B. Duplicate the field under a second name in live state
- C. Move the workloads to a larger node pool
- D. Give the field one authoritative manager

<details><summary>Answer and explanation</summary>

**D**

Controllers cannot converge when they enforce incompatible values for the same field. Clear ownership defines which system sets that value.

</details>

### 24. A team repeatedly finds malformed deployment definitions only during rollout. What fast CI check can move that feedback earlier?

- A. Validate the rendered manifests in CI
- B. Check the image size in place of manifest validation
- C. Add more replicas to catch invalid fields
- D. Wait for tenant traffic to expose the error

<details><summary>Answer and explanation</summary>

**A**

Parsing and schema validation can discover malformed definitions before a deploy attempt. Runtime checks still cover issues that syntax and schema cannot.

</details>

### 25. A shared library supports several runtime versions. One recent change passed CI on the newest version but broke users on an older supported version. What should change?

- A. Remove the runtime version from build log output
- B. Retest the newest runtime more frequently
- C. Test a matrix covering the supported runtime versions
- D. Use only the version installed on the build engineer's laptop

<details><summary>Answer and explanation</summary>

**C**

A version matrix exercises the platform's stated support contract. Testing the newest version alone leaves older supported environments unchecked.

</details>

### 26. A source repository contains both application code and reusable CI definitions. A change edits only the reusable build script. Which test selection is appropriate?

- A. Validate the script and representative dependent builds
- B. Deploy every application immediately
- C. Skip every build because application code did not change
- D. Check only whether file formatting changed

<details><summary>Answer and explanation</summary>

**A**

A shared build script is an input to every dependent build. Representative callers help catch changed behavior beyond syntax.

</details>

### 27. A CI job publishes artifacts with a different name for each rerun. A product team wants to compare the outputs of two runs of the same revision. What metadata should be retained?

- A. Source, build inputs, and output digest
- B. Only the name of the user who initiated each run
- C. Only the current release label
- D. The final job duration rounded to the nearest hour

<details><summary>Answer and explanation</summary>

**A**

The digest identifies the output and the inputs explain meaningful differences between runs. A generated filename alone shows neither.

</details>

### 28. An image registry is briefly unavailable after a successful build and test. Which retry design avoids repeating unrelated work while preserving what was validated?

- A. Skip publishing and deploy an older image with the new label
- B. Wait for a different commit to trigger a clean pipeline
- C. Retry publishing the retained, validated artifact
- D. Rebuild from the latest branch tip without retesting

<details><summary>Answer and explanation</summary>

**C**

Separating failed publication from valid build results lets the pipeline recover without changing the artifact that passed checks.

</details>

### 29. GitOps deploys an application using a committed image digest. What should happen after CI verifies a new image?

- A. Propose a change to the desired-state repository for review
- B. Have developers pick a live Pod and edit it manually
- C. Rewrite the old image bytes under the same digest
- D. Overwrite the deployed image directly through the Kubernetes API

<details><summary>Answer and explanation</summary>

**A**

The desired-state revision is what the agent reconciles. Proposing a change preserves the review and audit path for the new deployment.

</details>

### 30. A webhook notifies an agent when Git changes. The agent is offline and misses this event. What behavior preserves GitOps convergence after restart?

- A. Treat the last applied revision as the latest desired state indefinitely
- B. Read the current desired state and reconcile it after restart
- C. Require an engineer to replay every missed webhook in order
- D. Apply only changes with a webhook received while online

<details><summary>Answer and explanation</summary>

**B**

Event delivery can trigger reconciliation, but current desired state determines the target. A restarted agent can discover changes without the original notification.

</details>

### 31. Developers can request a service, but operating it requires learning five independent dashboards with different labels for the same concepts. What platform improvement targets cognitive load after provisioning?

- A. Add a sixth dashboard with every provider setting
- B. Ask teams to maintain different glossaries for every tool
- C. Remove information about the deployed service after creation
- D. A common service view with drill-down links

<details><summary>Answer and explanation</summary>

**D**

A typical operating view can use consistent terminology and expose detail when needed. This extends the platform experience beyond initial provisioning.

</details>

## Platform observability, security, and conformance

### 32. The trace backend retains all error traces but only 1% of successful traces. A dashboard treats the fraction of retained traces with errors as the service error rate. What should change?

- A. Subtract the number of successful traces from the error count
- B. Use the retained trace fraction without adjustment
- C. Measure the duration of the longest retained error span
- D. Compute it from complete request counters

<details><summary>Answer and explanation</summary>

**D**

Different retention probabilities bias the raw trace fraction. Request counters can represent both outcomes consistently.

</details>

### 33. An organization wants one OpenTelemetry component to receive telemetry, filter attributes, and export signals to several backends. What component fits?

- A. An OpenTelemetry Collector
- B. An image registry with write access from the services
- C. A GitOps agent configured to reconcile manifest changes
- D. A client-side SDK configured only to log spans locally

<details><summary>Answer and explanation</summary>

**A**

The Collector receives, processes, and exports telemetry. It can apply common processing without putting backend-specific configuration in every service.

</details>

### 34. A team can trace requests through two services but cannot connect an error log to its trace. What should it add to structured logging?

- A. Trace and span identifiers
- B. A global count of all requests this month
- C. The caller's access token
- D. The current number of healthy service replicas

<details><summary>Answer and explanation</summary>

**A**

Trace and span identifiers let the backend correlate a log entry with the right request and operation. Credentials should not be used as correlation fields.

</details>

### 35. A service objective is that at least 99.9% of eligible requests succeed. Which indicator directly measures the objective?

- A. The success fraction of eligible requests
- B. Total requests divided by elapsed time
- C. Healthy Pods divided by configured replicas
- D. Successful build jobs divided by all build jobs

<details><summary>Answer and explanation</summary>

**A**

A request-based availability indicator uses the outcomes that users experience. Pod health and traffic rate can help explain an issue but measure different things.

</details>

### 36. A queue rarely holds more than ten jobs, but some jobs wait for hours. What alert detects this problem better than queue depth?

- A. Alert on registry download speed
- B. Alert on the age of the oldest pending job
- C. Alert only after the queue reaches a large message count
- D. Alert on the number of queue names

<details><summary>Answer and explanation</summary>

**B**

Age detects stalled work even when the queue is small. Depth describes backlog size, not how long a particular job has been waiting.

</details>

### 37. A team investigates whether failures started with a particular release. Which telemetry attribute lets it compare errors between concurrently running versions?

- A. The deployed application version
- B. The count of recent source commits
- C. The byte size of each log file
- D. The name of the cluster owner's team

<details><summary>Answer and explanation</summary>

**A**

Version-attributed signals let operators compare the old and new releases rather than mixing their errors into a single total.

</details>

### 38. The security team needs to audit who read a Kubernetes Secret without collecting its contents in audit logs. What audit level suits the request?

- A. Application debug logging of credential values
- B. RequestResponse for every Secret read and write
- C. None for all Secret operations
- D. Metadata for the relevant Secret API requests

<details><summary>Answer and explanation</summary>

**D**

Metadata records information about the caller, verb, and object without logging request or response bodies.

</details>

### 39. A reviewer sees base64-encoded data in a Kubernetes Secret manifest. What protects the data at rest in the API server's storage?

- A. A label marking the namespace as production
- B. Configured encryption at rest for Secret data
- C. Base64 encoding of every value
- D. A readiness probe on containers consuming Secrets

<details><summary>Answer and explanation</summary>

**B**

Base64 is an encoding. Encryption-at-rest configuration protects the stored form, while authorization still controls access through the API.

</details>

### 40. A build runner used to share a powerful identity with other automation. The platform now wants to revoke one runner's access without affecting other jobs. Which design enables that?

- A. Copy the shared credential under different file names
- B. Use one owner name in the audit logs
- C. Give each workload a distinct scoped identity
- D. Rotate one shared token on every runner restart

<details><summary>Answer and explanation</summary>

**C**

Separate identities allow permissions to be revoked and audited independently. Renaming copies of the same credential preserves the shared access.

</details>

### 41. A default-deny egress policy is enabled in a namespace. Services suddenly fail to resolve internal DNS names. What should the team check first?

- A. Whether application images have enough disk space
- B. Whether each service owns its own certificate authority
- C. Whether the default scheduler is receiving Pod creation events
- D. Whether the required DNS egress is allowed for the selected Pods

<details><summary>Answer and explanation</summary>

**D**

A deny-by-default policy also blocks required dependencies unless they are permitted. DNS access is one such dependency.

</details>

### 42. A workload trusts a service issuer but sends confidential requests only to the inventory service. What must it check in addition to the issuer chain?

- A. Whether the peer uses the same Pod name as last week
- B. Whether the peer certificate represents the intended inventory service identity
- C. Whether the certificate lifetime is longer than the application release cadence
- D. Whether any other service uses that certificate authority

<details><summary>Answer and explanation</summary>

**B**

Certificate-chain validation establishes trust in the presented certificate. The client also checks that the certificate identifies the intended inventory service.

</details>

### 43. A platform is moving application namespaces to a stricter Pod security standard. It wants teams to see upcoming violations during migration without blocking new workloads immediately. Which step fits?

- A. Use warn mode at the target standard
- B. Immediately enforce the target level on every namespace
- C. Disable admission logging and warnings during rollout
- D. Set a higher Pod resource quota

<details><summary>Answer and explanation</summary>

**A**

Warn mode provides feedback to requesters without rejecting the request. Teams can fix affected manifests before enforcement.

</details>

### 44. A policy blocks images with open high-severity findings. A release has an approved exception for one finding, but only for one artifact until Friday. What should enforcement evaluate?

- A. Keep the exception active as long as the service is still running
- B. Match the finding, artifact identity, and exception expiry
- C. Approve every artifact that shares the requested tag
- D. Allow all releases from the same repository until Friday

<details><summary>Answer and explanation</summary>

**B**

A scoped exception must match what was reviewed and still be valid. Other findings or artifacts should continue through the normal checks.

</details>

### 45. A previously approved image is now reported to contain a vulnerable dependency. What evidence supports promoting its replacement under a policy that blocks the advisory?

- A. A passing scan from before the advisory for the previous image
- B. A passing scan of the replacement image's exact digest
- C. An approved registry name for the replacement image
- D. A commit message saying the dependency was updated

<details><summary>Answer and explanation</summary>

**B**

Scanning the replacement tests what actually ships against the updated policy. Earlier scans and source messages cannot establish what's in that image.

</details>

### 46. An unprivileged container without CAP_SYS_ADMIN must prevent a process from gaining more privileges than its parent. Which configuration directly addresses this?

- A. Configure only a liveness probe
- B. Block ingress traffic using NetworkPolicy
- C. Set its CPU limit below one core
- D. Set allowPrivilegeEscalation to false

<details><summary>Answer and explanation</summary>

**D**

With this setting, the container runtime sets no_new_privs for the process. Privileged containers or those with CAP_SYS_ADMIN do not satisfy this restriction.

</details>

### 47. A namespace policy admits a workload only if it declares an owner. What should the platform additionally do to keep the owner trustworthy?

- A. Accept any nonempty text without a lookup
- B. Use the timestamp of the most recent edit as the owner
- C. Validate against the team inventory
- D. Show ownership labels only after an outage

<details><summary>Answer and explanation</summary>

**C**

Checking for a field only establishes that a value exists. Validation against known owners increases the chance it can be acted on during support or an incident.

</details>

### 48. An admission rule validates new database requests. A reviewer expects it to prevent users from reading existing requests. Which Kubernetes control should handle read access?

- A. A validating admission check for field contents
- B. A mutating admission policy for creation
- C. A status condition written by the controller
- D. Authorization rules for get, list, and watch

<details><summary>Answer and explanation</summary>

**D**

Read requests bypass admission control. Authorization such as RBAC decides which identities may get, list, or watch objects.

</details>

## Continuous delivery in platform engineering

### 49. Most failed pipeline runs stop in an integration test that unexpectedly has no configured endpoint. What should the team check first?

- A. Whether security scans can be moved after production deployment
- B. Whether the repository description should be updated
- C. Whether production needs a larger replica count
- D. Check the test dependency on provisioning outputs

<details><summary>Answer and explanation</summary>

**D**

The test relies on a provisioning output. Making that dependency explicit and checking readiness avoids failures caused by stage ordering.

</details>

### 50. A unit test stage passes, but a recurring integration failure has too little information to reproduce. What should CI retain for each failed run?

- A. A replacement artifact from a later run
- B. Test reports and relevant diagnostics tied to the run and revision
- C. The successful unit test summary only
- D. Only the current result from the default branch

<details><summary>Answer and explanation</summary>

**B**

Run-specific reports retain which tests ran and why they failed. Restrict access to sensitive diagnostic information and keep credentials out of logs.

</details>

### 51. A release process uploads artifacts to different registries for staging and production. How should it verify promotion preserved the artifact?

- A. Compare mutable tag names alone
- B. Verify that both digests match
- C. Check that both registries inherited the same promotion label
- D. Assume same-revision rebuilds always produce the same bytes

<details><summary>Answer and explanation</summary>

**B**

A digest comparison checks the artifact identity across registries. Labels and rebuilds alone cannot prove equivalent content.

</details>

### 52. A team needs to validate an entire release in a parallel production environment before switching all traffic at once. Which strategy fits?

- A. Rolling replacement of individual instances in place
- B. Blue-green deployment
- C. Canary traffic expansion in small steps
- D. A feature branch build with no deployment

<details><summary>Answer and explanation</summary>

**B**

Blue-green deployment prepares a parallel environment and switches traffic when it is ready. Rolling updates and canaries change exposure gradually.

</details>

### 53. A release will rename a database column while old and new application versions briefly run together. What migration approach supports that overlap?

- A. Pause automated checks until the migration completes
- B. Expand, migrate, then contract the schema
- C. Change the schema on just one application Pod
- D. Drop the old column before deploying any new application instance

<details><summary>Answer and explanation</summary>

**B**

An expand-and-contract migration keeps both versions compatible during rollout. Removing the old representation waits until it is no longer used.

</details>

### 54. During a canary, error rates rise across both the old and new versions at the same time. What should the team examine before attributing the spike to the release?

- A. The total number of services in the cluster
- B. Only test execution times from the previous week
- C. Compare version-level errors and shared dependencies
- D. Only whether the new image is larger

<details><summary>Answer and explanation</summary>

**C**

Comparing canary and baseline health under similar traffic helps distinguish a release regression from a shared dependency problem.

</details>

### 55. A GitOps application needs a CRD and a dependent custom resource created in the same rollout. On first sync the object is rejected because the new type is unavailable. What should change?

- A. Put the object in a different namespace without changing ordering
- B. Apply the custom resource first so it registers its own type
- C. Disable status reporting for failed synchronizations
- D. Make CRD availability a prerequisite for applying the custom resource

<details><summary>Answer and explanation</summary>

**D**

The API server must recognize the custom type before accepting instances. Ordering or a readiness dependency can enforce that prerequisite.

</details>

### 56. A production GitOps dashboard says “synced” but Pods never become ready. What should the release team check?

- A. Whether the agent's repository credential has write access
- B. The number of other applications using GitOps
- C. Check workload health and readiness
- D. Only whether the repository received a new commit

<details><summary>Answer and explanation</summary>

**C**

A Synced status means the GitOps tool considers the live configuration aligned with the desired configuration. Workload health and Pod readiness indicate whether the application can serve traffic.

</details>

### 57. A release is waiting because deployment reconciliation detects manual changes. How should reviewers decide whether to keep them?

- A. Promote all live changes automatically because they already exist
- B. Delete the desired-state repository and keep only live objects
- C. Review the diff and declare intended changes in Git
- D. Ignore the diff if the current application is healthy

<details><summary>Answer and explanation</summary>

**C**

The diff identifies drift. Reviewing and declaring the parts that should persist gives the reconciler a clear, recorded target.

</details>

### 58. A deployment pipeline restarts when a job times out. A new production revision has already completed by the time an older job retries. What should the retry verify?

- A. Rerun the older job indefinitely until it wins
- B. Promote the older revision because its first attempt started sooner
- C. Delete the previous approval history before retrying
- D. Confirm the target revision is still authorized before applying it

<details><summary>Answer and explanation</summary>

**D**

A retry must respect the current deployment intent. Otherwise an older run can overwrite a newer approved release.

</details>

### 59. Traffic is being shifted to a new version in steps. A health check exceeds a configured failure threshold. What should the rollout controller do first?

- A. Mark the rollout successful because it started successfully
- B. Accelerate to full traffic for a larger sample
- C. Delete the health check if the build passed
- D. Stop further promotion and carry out the defined mitigation policy

<details><summary>Answer and explanation</summary>

**D**

A progressive rollout uses health gates to limit impact. Crossing a threshold should halt expansion and trigger the pre-agreed response.

</details>

### 60. During an outage, two teams plan separate configuration changes that could affect the same component. What should the incident lead do before executing them?

- A. Run the changes concurrently to save elapsed time
- B. Wait for the postmortem before noting who made changes
- C. Ask each team to report only after recovery
- D. Assign owners and sequence the mitigations

<details><summary>Answer and explanation</summary>

**D**

Coordinating changes avoids conflicting actions and makes observed effects attributable to a known step.

</details>

### 61. A team closes an incident after reverting the last change, but several delayed background jobs continue to fail. What should define recovery completion?

- A. Check that all affected workflows are healthy
- B. No new deployment tasks remain in the pipeline
- C. The incident channel has no recent messages
- D. The rollback finishes and the main deployment reports healthy Pods

<details><summary>Answer and explanation</summary>

**A**

Completion is tied to restored behavior, including affected asynchronous work. A successful rollback command is only one step toward that outcome.

</details>

## Platform APIs and infrastructure provisioning

### 62. A database request became Ready, but a provider later reports its backup policy was changed outside the platform. What should a reconciliation controller check?

- A. Compare the live backup policy to spec
- B. Write the out-of-band value to spec without review
- C. Require the user to replace the custom resource before checking
- D. Treat Ready as permanent and skip future observations

<details><summary>Answer and explanation</summary>

**A**

Readiness is a status at a moment in time. Continued observation can detect drift in external resources and let the controller apply its policy.

</details>

### 63. A removal workflow deletes an API request for a database, but the team must retain the database for an approved handover. How should a platform API represent that choice?

- A. A hidden convention based on the first letter of the request name
- B. A request to delete without any distinction between retain and destroy
- C. An explicit retention policy that the controller honors during deletion
- D. A change to the database's status after the resource is deleted

<details><summary>Answer and explanation</summary>

**C**

An explicit retention policy makes the lifecycle consequence reviewable before the controller acts. It is controller behavior, not automatic behavior of every CRD.

</details>

### 64. A team needs a namespaced custom resource for application requests, but each tenant should have access only within its own namespace. What combination supports this?

- A. A cluster-wide writer role shared by all tenants
- B. A namespaced CRD scope and namespace-scoped RBAC grants
- C. A portal filter hiding requests outside the current team
- D. A cluster-scoped resource and only a tenant label

<details><summary>Answer and explanation</summary>

**B**

The resource scope places requests in namespaces. Namespace-scoped RBAC then enforces access through the API rather than just hiding results in a client.

</details>

### 65. A new spec field is optional for older clients. For requests that omit it, the server should use a documented value. Where can a fixed default be declared for a custom resource?

- A. In the controller Pod's name
- B. In an external screenshot of the request form
- C. In the CRD's schema for the field
- D. In the observed generation field of status

<details><summary>Answer and explanation</summary>

**C**

CRD schema defaults let the API provide a value for omitted fields. Clients can submit equivalent requests without each implementing its own default.

</details>

### 66. A managed capability requires valid settings across two fields. One field may be supplied only when the other chooses a particular mode. Where should the platform enforce this invariant?

- A. Server-side validation of the resource
- B. Only in the portal's conditional visibility
- C. In the runtime dashboard after creation
- D. In the registry before publishing the controller image

<details><summary>Answer and explanation</summary>

**A**

Server-side validation protects the contract across clients. A form can guide users but can be bypassed by direct API requests.

</details>

### 67. An environment request produces four resources. Three are healthy but the database is provisioned without its required access policy. What should the aggregate status report?

- A. Ready because the majority of the resources are healthy
- B. Not Ready with the missing dependency identified
- C. Only the name of the first resource created
- D. Ready as soon as the database has an address

<details><summary>Answer and explanation</summary>

**B**

Readiness should reflect whether the requested capability can be used safely, including required dependencies and policies.

</details>

### 68. An operator performs multi-step backups that may span restarts. Where should it record enough information to resume safely?

- A. Durable state keyed by backup identity
- B. A developer's shell history
- C. A transient UI toast in the developer portal
- D. Only a local counter inside the operator process

<details><summary>Answer and explanation</summary>

**A**

Persisting the identity and progress lets reconciliation resume or verify completed stages rather than creating a second backup blindly.

</details>

### 69. A controller needs to report provisioning errors without exposing provider credentials to developers who can read custom resources. What should it put in the status?

- A. The raw provider credential to reproduce the operation
- B. A sanitized reason and a diagnostic reference
- C. The provider API request including authorization headers
- D. No information that distinguishes failure from pending

<details><summary>Answer and explanation</summary>

**B**

Status should help consumers understand and track the failure. Sensitive provider details belong in restricted diagnostics, and credentials should not be written there.

</details>

### 70. The API server accepts a database custom resource, but the controller lacks permission to update its status. What design fix addresses visibility without broadening user access?

- A. Grant developers administrator access to the cluster
- B. Grant status updates to the controller identity
- C. Store Ready in the user's spec as a required setting
- D. Move reconciliation output into the CRD schema

<details><summary>Answer and explanation</summary>

**B**

The controller needs a narrowly scoped permission for the status it owns. Users' roles can stay limited to creating and reading their requests.

</details>

### 71. A custom database API offers a change from a small instance to a much larger one. The provider cannot resize this instance in place. How should the controller handle a request it cannot safely apply?

- A. Report Ready at the larger size before contacting the provider
- B. Set the requested size back to the old size silently
- C. Delete and recreate the instance without a retention decision
- D. Report the blocked condition and require an explicit migration path

<details><summary>Answer and explanation</summary>

**D**

A reconciler should surface a condition when a destructive change is required outside its contract. Data migration and replacement need deliberate lifecycle decisions.

</details>

## Internal developer platforms and developer experience

### 72. A portal shows a “create service” action for a user who does not have permission to execute it. How should the platform ensure the boundary holds for all clients?

- A. Hide the button and remove the API authorization check
- B. Use a shared administrative portal identity for every user
- C. Enforce authorization in the backing API for each request
- D. Trust requests with the correct portal page URL

<details><summary>Answer and explanation</summary>

**C**

A UI can hide unavailable actions for clarity. The backing API must authorize requests regardless of how they are submitted.

</details>

### 73. A catalog models service ownership, but a team needs to know which user-facing systems depend on a shared API before it deprecates it. What metadata matters?

- A. The names of all image registries
- B. The code editor used by service maintainers
- C. The department's approval hierarchy
- D. Service dependency relationships

<details><summary>Answer and explanation</summary>

**D**

Dependency relationships reveal downstream consumers and support an impact review before deprecation. Ownership identifies whom to contact for those consumers.

</details>

### 74. A developer requests a sandbox in the portal. Provisioning takes several minutes and failures currently leave the request spinner running forever. What should the portal provide?

- A. A generic success banner at submission
- B. A fresh sandbox request when the page is refreshed
- C. A longer animation for every request
- D. Request status with actionable failure details

<details><summary>Answer and explanation</summary>

**D**

Acknowledging the submission and reporting its final result are separate steps. Durable status lets the user see progress, failure, and a next action.

</details>

### 75. Product teams often open old runbook links from search results. Which portal change helps them choose the supported procedure?

- A. Mark outdated docs and link their replacement
- B. Sort all pages by title without showing version information
- C. Duplicate the old runbook under a newer date
- D. Give every document the same search priority permanently

<details><summary>Answer and explanation</summary>

**A**

Discovery should expose which reference is current. Linking a deprecated result to its replacement helps developers avoid stale instructions.

</details>

### 76. The portal offers a template, but most experienced users want to create services from scripts. What platform design lets both audiences use the same capability?

- A. Expose only the provider console for experienced users
- B. Implement independent provisioning engines for each interface
- C. Permit creation from the portal only
- D. Share one capability API across both clients

<details><summary>Answer and explanation</summary>

**D**

Multiple interfaces can use the same capability contract. This preserves common policy and behavior while supporting different workflows.

</details>

### 77. A model routes platform support requests to teams. Several teams changed owners during a reorganization. What input should the router use for current ownership?

- A. Current ownership from the maintained catalog
- B. Names mentioned most often in historical ticket text
- C. The previous quarter's model predictions only
- D. The user's last search query in the portal

<details><summary>Answer and explanation</summary>

**A**

Maintained ownership metadata is the reference for current routing. Historical text can lag organizational changes.

</details>

### 78. An AI assistant proposes cost-saving configuration changes. Several are technically valid but users frequently undo them because they slow deployments. What should the pilot team track?

- A. The number of suggestions the model generates
- B. Average length of each generated explanation
- C. Actual savings, deployment impact, and reversions
- D. Only the estimated savings shown in the interface

<details><summary>Answer and explanation</summary>

**C**

A technically valid suggestion can still hurt the workflow. Measuring actual outcomes and reversions shows whether the automation is useful.

</details>

## Measuring platform outcomes

### 79. A platform capability has frequent one-time trials but almost no repeat usage among teams that need it monthly. Which measure helps assess sustained adoption?

- A. The number of available plan sizes
- B. Total portal sign-ins since launch
- C. Repeat use by eligible teams over successive periods
- D. Build minutes consumed by the platform team

<details><summary>Answer and explanation</summary>

**C**

Returning use among eligible teams reflects sustained value better than one-time visits. Measuring the relevant cohort avoids counting teams with no need for the capability.

</details>

### 80. A platform's median provisioning time improves, but one in ten teams still waits much longer than before. Which companion metric exposes the uneven improvement?

- A. The minimum observed provisioning time
- B. The maximum CPU allocated to the control plane
- C. The number of new platform releases
- D. The 95th percentile of completion time

<details><summary>Answer and explanation</summary>

**D**

The 95th percentile captures delays near the slow end of the completion-time distribution. The median can improve even when longer waits have become worse.

</details>

### 81. A team doubles its production deployments, and four deployments in each period require immediate remediation. What happens to its change fail rate?

- A. It cannot be compared without lead time
- B. It is halved
- C. It stays unchanged
- D. It doubles

<details><summary>Answer and explanation</summary>

**B**

The numerator stays fixed while the number of deployments doubles. The percentage of deployments that fail is therefore halved.

</details>

### 82. A service has 50 production deployments, including five unplanned deployments to resolve production incidents. Two of the 50 deployments themselves caused a failure that required immediate intervention. Which pair is correct?

- A. 4% for both measures
- B. 4% deployment rework rate and 10% change fail rate
- C. 10% deployment rework rate and 4% change fail rate
- D. 10% for both measures

<details><summary>Answer and explanation</summary>

**C**

Rework counts unplanned deployments following production incidents, so 5 of 50 is 10%. Change fail rate counts deployments requiring immediate intervention, so 2 of 50 is 4%.

</details>

### 83. Build time fell by ten minutes, but changes spend much longer waiting for production approval. Which metric captures both parts and can show the net result?

- A. Deployment rework rate
- B. Change lead time
- C. Failed deployment recovery time
- D. Change fail rate

<details><summary>Answer and explanation</summary>

**B**

Change lead time covers the interval from commit to successful production deployment, including build and approval waiting time when they occur in that interval.

</details>

### 84. A platform team wants to show whether developers are spending less time on infrastructure setup after adopting a template. Which study is best aligned with that claim?

- A. Compare time and effort for similar setup tasks
- B. Compare the number of templates published by competing companies
- C. Count total repositories created from all templates
- D. Count production outages without examining setup

<details><summary>Answer and explanation</summary>

**A**

Comparable task timing and effort can show whether the template reduces setup work. Repository count measures output volume rather than the effort involved.

</details>

### 85. Deployment frequency rises after automated promotion is introduced, but change fail rate rises too. What conclusion follows from these two measurements?

- A. Deployment frequency should be discarded as invalid
- B. The automation caused every production failure in the period
- C. Deployments increased and a larger share needed intervention
- D. Both throughput and stability necessarily improved

<details><summary>Answer and explanation</summary>

**C**

The measures describe different outcomes. A higher frequency can coincide with more frequent failed changes, and the paired data do not establish causality.

</details>

## References

- **Exam scope and format** · [Linux Foundation CNPA exam page](https://training.linuxfoundation.org/certification/certified-cloud-native-platform-engineering-associate-cnpa/), [CNCF CNPA curriculum](https://github.com/cncf/curriculum/blob/main/CNPA_Curriculum.pdf), [Multiple-choice exam instructions](https://docs.linuxfoundation.org/tc-docs/certification/important-instructions-mc)
- **Platform goals, capabilities, and maturity** · [CNCF Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/), [CNCF Platform Engineering Maturity Model](https://tag-app-delivery.cncf.io/whitepapers/platform-eng-maturity-model/)
- **Observability** · [OpenTelemetry signals](https://opentelemetry.io/docs/concepts/signals/), [Context propagation](https://opentelemetry.io/docs/concepts/context-propagation/), [Kubernetes Events](https://kubernetes.io/docs/reference/kubernetes-api/core/event-v1/)
- **Service communication and Kubernetes security** · [SPIFFE overview](https://spiffe.io/docs/latest/spiffe-about/overview/), [Kubernetes RBAC](https://kubernetes.io/docs/concepts/security/rbac-good-practices/), [NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/), [Admission control](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/), [Pod Security Admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/), [API auditing](https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/)
- **CI/CD, GitOps, and incident response** · [DORA continuous integration](https://dora.dev/capabilities/continuous-integration/), [DORA continuous delivery](https://dora.dev/capabilities/continuous-delivery/), [Image tags and digests](https://kubernetes.io/docs/concepts/containers/images/), [SLSA Provenance](https://slsa.dev/spec/v1.2/provenance), [OpenGitOps principles](https://opengitops.dev/#principles), [Google SRE incident response](https://sre.google/workbook/incident-response/)
- **Platform APIs and provisioning** · [Kubernetes controllers](https://kubernetes.io/docs/concepts/architecture/controller/), [Custom resources](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/), [Operator pattern](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/), [Finalizers](https://kubernetes.io/docs/concepts/overview/working-with-objects/finalizers/), [Crossplane composite resources](https://docs.crossplane.io/latest/composition/composite-resources/)
- **Developer experience and measurement** · [Backstage Software Catalog](https://backstage.io/docs/features/software-catalog/), [NIST AI Risk Management Framework Measure playbook](https://airc.nist.gov/airmf-resources/playbook/measure/), [DORA platform engineering](https://dora.dev/capabilities/platform-engineering/), [DORA software delivery performance metrics](https://dora.dev/guides/dora-metrics/)
- **Infrastructure state and placement** · [Terraform import](https://developer.hashicorp.com/terraform/language/import), [State locking](https://developer.hashicorp.com/terraform/language/state/locking), [Server-Side Apply](https://kubernetes.io/docs/reference/using-api/server-side-apply/), [Topology spread constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/), [Container resource management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- **Telemetry and release health** · [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/), [Sampling](https://opentelemetry.io/docs/concepts/sampling/), [Service-level objectives](https://sre.google/workbook/implementing-slos/), [Canarying releases](https://sre.google/workbook/canarying-releases/)
- **Kubernetes security and API behavior** · [Encryption at rest](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/), [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/), [CRD schemas and defaults](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/)

- **Review references** · [TLS service identity (RFC 9525)](https://www.rfc-editor.org/rfc/rfc9525.html#section-6), [Argo CD sync and health status](https://argo-cd.readthedocs.io/en/stable/core_concepts/)

## Answer key

<details><summary>Show the answer key</summary>

| No. | Answer | No. | Answer | No. | Answer | No. | Answer | No. | Answer |
|---|---|---|---|---|---|---|---|---|---|
| 1 | C | 18 | D | 35 | A | 52 | B | 69 | B |
| 2 | D | 19 | C | 36 | B | 53 | B | 70 | B |
| 3 | C | 20 | D | 37 | A | 54 | C | 71 | D |
| 4 | A | 21 | C | 38 | D | 55 | D | 72 | C |
| 5 | B | 22 | C | 39 | B | 56 | C | 73 | D |
| 6 | A | 23 | D | 40 | C | 57 | C | 74 | D |
| 7 | B | 24 | A | 41 | D | 58 | D | 75 | A |
| 8 | A | 25 | C | 42 | B | 59 | D | 76 | D |
| 9 | C | 26 | A | 43 | A | 60 | D | 77 | A |
| 10 | A | 27 | A | 44 | B | 61 | A | 78 | C |
| 11 | A | 28 | C | 45 | B | 62 | A | 79 | C |
| 12 | B | 29 | A | 46 | D | 63 | C | 80 | D |
| 13 | B | 30 | B | 47 | C | 64 | B | 81 | B |
| 14 | A | 31 | D | 48 | D | 65 | C | 82 | C |
| 15 | C | 32 | D | 49 | D | 66 | A | 83 | B |
| 16 | B | 33 | A | 50 | B | 67 | B | 84 | A |
| 17 | D | 34 | A | 51 | B | 68 | A | 85 | C |

</details>
