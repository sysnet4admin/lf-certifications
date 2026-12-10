# CNPA Practice Exam 02

[한국어](exam-02.ko.md)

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

### 1. An internal platform must support two cloud providers. Which approach best preserves a consistent developer workflow as a backend changes?

- A. Expose both provider APIs through separate menus
- B. Use one capability contract with provider adapters
- C. Publish one reference project per provider
- D. Let teams share provider-specific scripts in a common repository

<details><summary>Answer and explanation</summary>

**B**

The capability contract stays stable while adapters map it to different implementations. Callers can retain the same workflow through a provider change.

</details>

### 2. A platform has a walk-through for its normal service template. Teams building unusual workloads need a supported way to request an exception. What should the platform provide?

- A. A single template that exposes every backend option
- B. A reviewed exception path with a named owner
- C. More mandatory inputs in the standard template
- D. A separate copy of the template for every product team

<details><summary>Answer and explanation</summary>

**B**

A defined exception path keeps the common workflow simple while giving unusual workloads a route to review and support.

</details>

### 3. An early platform team can invest in several capabilities, but has found one task that nearly every application team repeats. What is a reasonable first release?

- A. Complete the extensibility framework before choosing the first use case
- B. Launch a catalog listing every proposed capability
- C. Deliver one complete workflow for that task to a pilot group
- D. Sign agreements to migrate every application team together

<details><summary>Answer and explanation</summary>

**C**

A small end-to-end workflow tests whether the platform solves a real problem. Feedback from the pilot can guide later investment.

</details>

### 4. Application teams and infrastructure specialists disagree about who should answer questions for a centrally offered cache. Which ownership model best helps users?

- A. Give users a clear support entry point and agree on internal escalation
- B. Route all requests to the team that most recently deployed a change
- C. List application and infrastructure contacts without assigning responsibility
- D. Let users infer the owner from the cloud account

<details><summary>Answer and explanation</summary>

**A**

A platform team can own the user-facing support experience while specialists own the backend. Clear escalation prevents users from coordinating those teams themselves.

</details>

### 5. A shared platform API is changing a field used by dozens of teams. What protects those teams during the transition?

- A. Keep the same API version and reinterpret the old field immediately
- B. Ask each team to detect the change through runtime errors
- C. Version the change and document migration and deprecation
- D. Update the portal and assume API clients will follow

<details><summary>Answer and explanation</summary>

**C**

An explicit migration path lets clients update on a known schedule. A sudden semantic change can break automation even if the field name still exists.

</details>

### 6. A team checks generated code into a repository, then edits it to meet its needs. The shared template improves next month. Which design lets teams receive shared pipeline fixes without overwriting application code?

- A. Make template history accessible to all consumers
- B. Regenerate every repository from its original template on each release
- C. Copy the shared workflow into each service once and forbid version updates
- D. Reference a maintained, versioned workflow from the generated repository

<details><summary>Answer and explanation</summary>

**D**

A shared workflow has its own upgrade path. Each service can update the reference without regenerating the files it owns.

</details>

### 7. A company provides a portal that only central operators can use. Product teams wait three days for an operator to submit each standard request. Which change provides the greatest improvement in self-service?

- A. Standardize the subject line of requests sent to operators
- B. Give operators a faster portal search
- C. Let teams submit and track compliant requests directly
- D. Add another operator to the existing shift

<details><summary>Answer and explanation</summary>

**C**

Self-service changes who can complete the task. A faster operator workflow still leaves the caller waiting for a handoff.

</details>

### 8. A company wants security specialists to add capabilities through platform extension points, with the core team maintaining compatibility. Which investment pattern in the CNCF model fits?

- A. Enabled ecosystem
- B. Central cost tracking
- C. Voluntary or temporary staffing
- D. Dedicated team

<details><summary>Answer and explanation</summary>

**A**

An enabled ecosystem invests in extension paths so specialists can contribute capabilities beyond the core team's own backlog.

</details>

### 9. Users can request a database in one click, but still call an operator for every routine upgrade. Which maturity aspect does that gap most directly expose?

- A. Measurement of portal search
- B. Capability operations
- C. Adoption of the request form
- D. Investment in the original team

<details><summary>Answer and explanation</summary>

**B**

Creation is only one phase of a capability's lifecycle. Routine upgrades and ongoing support are part of the operations aspect.

</details>

### 10. Teams receive default telemetry automatically when they create a service. Developers can later replace one collector without giving up other capabilities. Which CNCF interface pattern does this illustrate?

- A. Central lifecycle tracking
- B. Integrated services
- C. Standard tooling
- D. Custom processes

<details><summary>Answer and explanation</summary>

**B**

Integrated services combine capabilities in existing workflows and allow users to compose or customize the underlying building blocks.

</details>

### 11. A team has a precise script that creates 12 identical cloud resources. Each run creates 12 more. Why is this a poor match for a desired count of 12?

- A. Its output describes the resulting resources
- B. It provisions several resources in one run
- C. Its commands run against a cloud API
- D. It adds resources without checking the desired total

<details><summary>Answer and explanation</summary>

**D**

A desired count is a target for the whole system. A create-only script adds resources even when that target is already satisfied.

</details>

### 12. An infrastructure plan shows that changing a property will replace a production resource. What is the right next step before merging?

- A. Delete the plan output and rerun it after deployment
- B. Approve the source diff if it contains only one line
- C. Assess replacement and plan migration if needed
- D. Apply the change because a plan has already been produced

<details><summary>Answer and explanation</summary>

**C**

The plan reveals effects that are easy to miss in source review. Replacement can affect data or availability and needs an explicit decision before apply.

</details>

### 13. A controller is being designed for a resource whose target value may change while a slow operation is running. What should determine its next action?

- A. The first desired value the controller received
- B. The current desired state and the latest observed state
- C. The most recent deployment timestamp of the controller
- D. The number of events in the work queue

<details><summary>Answer and explanation</summary>

**B**

Reconciliation compares current intent to what exists. Replaying an original action may leave a resource at a goal that the user has already changed.

</details>

### 14. A team is using production customer records in a shared test environment because realistic tests need similar data shapes. What should the platform offer?

- A. A read-only replica accessible from all developer laptops
- B. A recurring copy of production data with production credentials
- C. Representative synthetic or sanitized test data
- D. Empty schemas without a way to create test records

<details><summary>Answer and explanation</summary>

**C**

Representative fixtures let tests exercise realistic fields and constraints while keeping test data and permissions separate from production.

</details>

### 15. Teams share a development cluster. One team's batch jobs regularly consume resources needed by others. Which feature sets a per-namespace aggregate CPU and memory budget?

- A. A Deployment replica count
- B. A PodDisruptionBudget
- C. LimitRange defaults
- D. ResourceQuota

<details><summary>Answer and explanation</summary>

**D**

ResourceQuota constrains aggregate resource use in a namespace. LimitRange can constrain or default resources for individual objects.

</details>

### 16. A product team wishes to change backing storage providers without rewriting its provisioning pipeline. Which platform contract should it depend on?

- A. A guide that lists screen-by-screen console steps
- B. A dashboard with provider-specific utilization panels
- C. The platform API for storage requests and status
- D. The current provider's complete set of storage API parameters

<details><summary>Answer and explanation</summary>

**C**

A user-facing storage contract captures the request and its outcome. The provider adapter can change behind that interface.

</details>

### 17. A web service's Pods receive new addresses when they are replaced. Clients need a stable in-cluster endpoint for that service. What should the platform expose?

- A. The image reference used by the Pods
- B. The Deployment's resource UID
- C. A Kubernetes Service selecting the Pods
- D. The IP of the oldest ready Pod

<details><summary>Answer and explanation</summary>

**C**

A Service provides a stable name and routes traffic to selected endpoints as matching Pods change.

</details>

### 18. A stateless service needs configuration that differs by environment and contains no sensitive data. What Kubernetes resource can hold that configuration independently of the image?

- A. ConfigMap
- B. PodDisruptionBudget
- C. PersistentVolume
- D. NetworkPolicy

<details><summary>Answer and explanation</summary>

**A**

A ConfigMap holds non-sensitive configuration data that a workload can consume, for example through a volume or environment variables.

</details>

### 19. A team runs a single-replica database on Kubernetes. Its files must survive replacement of the database Pod. Which capability should it request?

- A. A PersistentVolumeClaim
- B. Writable container image layers
- C. An emptyDir mounted by the Pod
- D. A readiness probe for the database

<details><summary>Answer and explanation</summary>

**A**

A PersistentVolumeClaim can connect a replacement Pod to persistent storage. An emptyDir belongs to the lifetime of one Pod.

</details>

### 20. A platform offers a cache in each environment. It must avoid letting a development deployment use the production cache by accident. Which design reduces that risk at the application boundary?

- A. Require developers to change the endpoint after starting the application
- B. Bind each environment to its own endpoint and credentials
- C. Use one credential but publish two cache names
- D. Use a common connection string and set a portal label

<details><summary>Answer and explanation</summary>

**B**

Environment-specific endpoints and credentials let the backing service enforce the separation even when configuration is mistaken.

</details>

### 21. A build succeeds locally but fails in CI because no one documented the compiler version. Which first improvement addresses the mismatch?

- A. Use the same pinned toolchain in both environments
- B. Run CI only on release branches
- C. Collect more logs without changing build inputs
- D. Move CI to a larger runner

<details><summary>Answer and explanation</summary>

**A**

Declaring and reusing a versioned toolchain aligns a key build input across developer and CI environments.

</details>

### 22. A CI system reports successful tests for a pull request, but those tests ran before a breaking change merged into the default branch. What check addresses this race?

- A. Retest only the unchanged target branch
- B. Test the proposed merge result against the current target branch
- C. Require the old successful check to stay green
- D. Increase artifact retention for prior CI runs

<details><summary>Answer and explanation</summary>

**B**

Test the proposed change together with the latest target branch, for example using a merge queue. If the target changes before the merge, an earlier test result may no longer cover the final combination.

</details>

### 23. A pipeline reuses dependency caches across builds. What should determine whether a cached set of packages is valid for a build?

- A. The time of day when the build started
- B. The number of commits in the branch
- C. The lockfile and build toolchain versions
- D. The name of the runner's owner

<details><summary>Answer and explanation</summary>

**C**

A dependency cache is valid for the inputs it represents. Including the lockfile and toolchain lets a meaningful change trigger a cache miss.

</details>

### 24. Teams run tests by hand before merging and record the results in interview-style review notes. Which CI improvement gives reviewers evidence tied to the proposed change?

- A. Reuse the most recent passing run from any service
- B. Publish a monthly average pass rate
- C. Store reviewer notes in an artifact registry
- D. Publish required check results per revision

<details><summary>Answer and explanation</summary>

**D**

Revision-specific status tells reviewers which code passed which checks. An aggregate pass rate cannot establish that the proposed revision was tested.

</details>

### 25. A test fails intermittently without code changes. Which action preserves useful CI feedback while addressing the underlying problem?

- A. Move the test result into deployment release notes
- B. Ignore all failures from the affected job indefinitely
- C. Investigate shared state and timing dependencies, then fix the test
- D. Add an unconditional retry loop until a green result appears

<details><summary>Answer and explanation</summary>

**C**

Flaky tests can hide genuine failures and delay reviews. Finding dependencies on timing or shared state improves the reliability of the signal.

</details>

### 26. A release team wants operators to deploy a validated version tomorrow even if the source branch changes tonight. What should the build publish?

- A. A tag pointing to whatever version builds last
- B. The branch name and instructions to rebuild it tomorrow
- C. A checklist kept in the CI runner's temporary directory
- D. An independently addressable, immutable release artifact

<details><summary>Answer and explanation</summary>

**D**

An immutable artifact lets release tooling retrieve the same bytes tested earlier. A branch or mutable tag can refer to different content tomorrow.

</details>

### 27. Application changes currently require a platform engineer to run the release tool. The business still requires production approval. What supports continuous delivery and team autonomy?

- A. Let applications open higher-priority deployment tickets
- B. Replace production approval with merge approval for every change
- C. Offer a self-service pipeline with a production approval gate
- D. Schedule one central deployment window each month

<details><summary>Answer and explanation</summary>

**C**

A self-service pipeline removes the operator handoff while retaining the required production decision. Prepared changes can be released when approved.

</details>

### 28. A GitOps repository uses mutable references to release artifacts. How can the team reconstruct an environment from a particular reviewed revision?

- A. Generate desired state from the latest registry contents at startup
- B. Pin immutable artifact versions or digests in that revision
- C. Store only the timestamp of the last successful sync
- D. Allow a release tag to be reassigned after verification

<details><summary>Answer and explanation</summary>

**B**

A historical revision needs stable artifact references. If a reference moves, reconciling the same revision later can deploy different content.

</details>

### 29. A team commits configuration to Git and reports that reconciliation must now be automatic. What observation would actually verify that claim?

- A. The agent applies a Git change without human intervention
- B. A team member can reproduce the change by hand
- C. The repository shows the new commit and author
- D. The build system can download the configuration file

<details><summary>Answer and explanation</summary>

**A**

A Git commit records intent. Observing the agent apply the change demonstrates that the system is automatically enforcing that intent.

</details>

### 30. A standard template currently assigns broad permissions because some projects need them. Which change makes the platform secure by default while keeping special cases possible?

- A. Use least-privilege defaults with reviewed exceptions
- B. Require teams to choose a new admin role at creation time
- C. Keep broad defaults and publish a guide for reducing them
- D. Let each template user inherit the same administrator identity

<details><summary>Answer and explanation</summary>

**A**

Least-privilege defaults reduce accidental exposure for ordinary workloads. A reviewed exception can cover a justified need.

</details>

### 31. A platform team builds every capability itself. Several depend on commodity services for which support already exists internally. Which roadmap decision best preserves engineering time for platform-specific work?

- A. Reimplement the commodity services to keep all source code together
- B. Keep a separate implementation for every consuming team
- C. Freeze all integrations until the internal tools are rewritten
- D. Reuse supported capabilities and invest in the common user experience

<details><summary>Answer and explanation</summary>

**D**

The platform can build the consistent experience around existing implementations. This reserves custom engineering for requirements those implementations cannot already meet.

</details>

## Platform observability, security, and conformance

### 32. Most API requests finish below 100 ms, but some exceed a second. Which signal shows whether at least 99% meet a 500 ms target across all replicas?

- A. A distributed trace of the fastest request
- B. Mean latency reported separately by each replica
- C. A gauge of the number of healthy replicas
- D. A cumulative request latency histogram with a bucket boundary at 500 ms

<details><summary>Answer and explanation</summary>

**D**

For the same time window, sum the increase in each replica’s cumulative bucket for requests at or below 500 ms. Divide by the summed increase in the total request count. An average hides the tail.

</details>

### 33. A team adds a unique order ID as a label on every request counter. Its metrics backend receives far more series than before. What should it do?

- A. Increase scrape frequency while retaining the same labels
- B. Add a unique customer ID label to each series
- C. Aggregate the series only after storing them all
- D. Use bounded metric labels and keep order IDs in logs or traces

<details><summary>Answer and explanation</summary>

**D**

Every distinct label combination can create a new metric series. Logs and traces are better suited to per-request identifiers.

</details>

### 34. A pipeline's queue sometimes grows for 30 minutes and then drains. Which signal lets an operator compare queue depth at specific points in time?

- A. The trace duration for one job
- B. A gauge of current queued jobs
- C. A cumulative counter of jobs submitted
- D. An event reporting the latest queue configuration

<details><summary>Answer and explanation</summary>

**B**

A gauge records the current value and can rise or fall. A cumulative submission count includes work already processed.

</details>

### 35. Customer reports say a new version returns the wrong price only with one input type. What observability data best supports a safe first investigation?

- A. CPU utilization averaged over the whole cluster
- B. A count of namespaces running the application
- C. Logs with input categories, result codes, and request IDs
- D. Complete customer payloads written to a public dashboard

<details><summary>Answer and explanation</summary>

**C**

Structured diagnostic fields identify the affected request class and permit correlation. They can be recorded without exposing customer payloads.

</details>

### 36. A trace shows two sibling downstream spans lasting 100 ms each, starting at the same time. Why can the parent request finish well below 200 ms?

- A. The two operations overlap on the request timeline
- B. Spans exclude all network latency
- C. The trace backend counts each span only once per service
- D. The parent span always reports less time than any child

<details><summary>Answer and explanation</summary>

**A**

Parallel operations contribute overlapping wall-clock time. Adding their durations would count that overlap twice.

</details>

### 37. A new release fails its readiness checks. Which combination best separates platform scheduling or mounting issues from an application startup error?

- A. Pod status and Events plus container startup logs
- B. A service-level average of successful request latency
- C. The application catalog and current pull request count
- D. Only last month's deployment frequency

<details><summary>Answer and explanation</summary>

**A**

Status and Events expose lifecycle problems. If the container starts, its logs can explain an application-specific failure.

</details>

### 38. Certificates for service-to-service TLS expire during a weekly window. Which platform capability addresses this recurring risk directly?

- A. An alert on total network traffic
- B. Automated issuance and renewal with expiry monitoring
- C. An annual inventory of service DNS names
- D. One shared private key kept in application images

<details><summary>Answer and explanation</summary>

**B**

Renewing and reloading certificates before expiry preserves secure communication. Monitoring can catch renewal or rollout failures.

</details>

### 39. A payments API authenticates two callers through mutual TLS. Only the settlement service should approve payouts. Which check is still required?

- A. Give both callers the same service identity
- B. Accept any caller certificate from the same trusted issuer
- C. Allow only the settlement identity to approve payouts
- D. Increase the TLS connection timeout for settlement traffic

<details><summary>Answer and explanation</summary>

**C**

Authentication establishes who is calling. Operation-level authorization decides whether that identity may approve a payout.

</details>

### 40. An application reads one specific ConfigMap through the Kubernetes API. What is the least-privilege grant for that requirement?

- A. Give the Pod privileged container access
- B. Bind the default ServiceAccount to a cluster-wide read role
- C. Grant get on the named ConfigMap to its ServiceAccount
- D. Allow update on every ConfigMap in the namespace

<details><summary>Answer and explanation</summary>

**C**

A dedicated grant can restrict the resource type, namespace, verb, and object name. Wider permissions are unnecessary for a named read.

</details>

### 41. A workload never calls the Kubernetes API and needs no default API credential. Which change reduces the credential exposure?

- A. Move the workload to a different node pool
- B. Rename the default ServiceAccount
- C. Switch the workload from a Deployment to a StatefulSet
- D. Disable token automount for that Pod

<details><summary>Answer and explanation</summary>

**D**

Disabling automount avoids injecting the token where the application has no use for it. Workload type and node placement do not remove that credential by themselves.

</details>

### 42. A namespace has a Pod-selecting ingress policy that allows only monitoring traffic. A second policy allows traffic from application Pods to the same targets. What is the combined ingress behavior?

- A. Only traffic allowed by both policies is accepted
- B. Only the first policy applies
- C. The policies cancel each other and the Pods accept all traffic
- D. The targets accept the permitted traffic from either policy

<details><summary>Answer and explanation</summary>

**D**

Kubernetes NetworkPolicy allow rules combine additively for a selected Pod and direction. Any source egress restrictions still apply independently.

</details>

### 43. A platform wants requests missing a noncritical ownership label to receive a standard default. Which admission action matches the requirement?

- A. Mutation before the object is stored
- B. A read-only RBAC grant on labels
- C. Validation that rejects all requests missing the label
- D. Audit logging of label omissions

<details><summary>Answer and explanation</summary>

**A**

Mutating admission can alter the submitted object, including filling in approved defaults before validation and persistence.

</details>

### 44. The platform tests infrastructure manifests in pull requests. It also needs to find resources that became noncompliant after policy changed. What complements the pull request check?

- A. Increase the number of reviewers for new changes
- B. Only apply the new policy to generated templates
- C. Evaluate existing live resources against the current policy
- D. Rerun the old policy checks for closed pull requests

<details><summary>Answer and explanation</summary>

**C**

A live evaluation finds resources that predate a rule or changed outside current pull requests. Preventive checks cover new requests.

</details>

### 45. An operations team needs to restrict and verify that images entering production are signed by its release team. Which deployment check addresses that requirement?

- A. Verify a trusted release signature at admission
- B. Use encrypted transport to the registry as the only release check
- C. Check whether an unsigned test log is attached to the pull request
- D. Check that the image is smaller than its previous version

<details><summary>Answer and explanation</summary>

**A**

Signature verification ties the selected artifact to a trusted signer. Registry transport security protects the connection but provides no release signer decision by itself.

</details>

### 46. A vulnerability alert names a library and version. Which artifact speeds up identifying the builds that contain it?

- A. A list of branch names used by developers
- B. The release runner's IP address
- C. The timestamp of the latest deployment
- D. An SBOM linked to each artifact digest

<details><summary>Answer and explanation</summary>

**D**

A software bill of materials inventories components and versions. Linking it to a digest identifies the exact build being evaluated.

</details>

### 47. An automated build runs code from untrusted pull requests. Production credentials are needed only by the later release job. Which setup preserves that trust boundary?

- A. Use a separate protected release job with tightly scoped credentials
- B. Let pull requests decide which credential to mount
- C. Store the same credential in an image used by both stages
- D. Give pull request jobs the release credential but mask its displayed value

<details><summary>Answer and explanation</summary>

**A**

Pull request code should run without production credentials. A protected job can obtain release access only after trusted approval and validation steps.

</details>

### 48. A team needs to prove that required policy checks ran on the artifact that was actually released. Which record works best?

- A. A message that the current default branch passed yesterday
- B. A screenshot of the release policy
- C. Check results referencing the released artifact's digest
- D. A green dashboard with no release identifiers

<details><summary>Answer and explanation</summary>

**C**

Keying evidence by artifact identity ties each result to what was shipped. A status without that identity cannot establish the connection.

</details>

## Continuous delivery in platform engineering

### 49. A pipeline runs integration tests before it knows whether the code can compile. Which ordering gives feedback with less wasted work?

- A. Start the integration environment after deployment to production
- B. Run a build and fast checks before dependent integration tests
- C. Schedule all checks in one nightly job
- D. Wait for a manual release approval before compiling

<details><summary>Answer and explanation</summary>

**B**

Earlier checks should fail fast when they provide prerequisites for slower work. Integration checks still run for builds that pass.

</details>

### 50. A CI runner cannot access a database used in tests. Tests also need a clean schema between builds. What should the pipeline do?

- A. Point all jobs at one database and preserve its state
- B. Have developers run integration tests locally and paste the output
- C. Provision an isolated test database per run and clean it up afterward
- D. Use the production database with a test table prefix

<details><summary>Answer and explanation</summary>

**C**

An isolated database makes test data and schema setup repeatable without introducing cross-run interference or touching production.

</details>

### 51. A deployment pipeline accepts approved changes one at a time, but CI sometimes builds the same revision twice. What should identify the release candidate at promotion?

- A. The latest green result from any build
- B. The tested artifact digest
- C. The candidate's repository branch
- D. The date when the revision was first committed

<details><summary>Answer and explanation</summary>

**B**

A revision can have more than one build result. Promotion needs the artifact identity for the result that was actually verified.

</details>

### 52. A new feature must remain unavailable to customers even after its code is deployed. Which practice allows the deployment and feature release to happen separately?

- A. Publish the current image under two tags
- B. Increase Deployment replica counts after publishing
- C. Deploy behind a disabled feature flag
- D. Use separate monitoring dashboards for each version

<details><summary>Answer and explanation</summary>

**C**

A feature flag can control user exposure after code is deployed. Its configuration can be changed separately from the artifact.

</details>

### 53. A GitOps agent reports that the desired revision moved forward but the environment remains at the previous revision because validation failed. Where should the team look first?

- A. The sync failure and validation details
- B. The registry's list of available branches
- C. Image-pull duration for the previous workload
- D. The number of commits made by the author this month

<details><summary>Answer and explanation</summary>

**A**

A desired revision can differ from the last applied revision. Reconciliation status and validation errors explain why the new state was not applied.

</details>

### 54. An engineer must make an approved emergency change outside Git while the deployment agent would otherwise revert it. How should the team return to normal management afterward?

- A. Review the intended final state in Git, then resume reconciliation
- B. Resume reconciliation without checking the declared state
- C. Leave reconciliation indefinitely paused
- D. Keep the live edit as permanent out-of-band configuration

<details><summary>Answer and explanation</summary>

**A**

The declared state must match the intended recovery outcome before normal reconciliation resumes. Otherwise the agent can undo the emergency change.

</details>

### 55. A staging config change should be applied immediately, while production may only receive changes from a reviewed source. Which mechanism preserves both flows?

- A. Let staging CI update both environments with one credential
- B. Have both environments follow the same writable path
- C. Have production copy the live staging state without review
- D. Use separate source and review rules per environment

<details><summary>Answer and explanation</summary>

**D**

Separate environment sources or paths let each agent follow its own desired state and approval rules without applying staging changes directly to production.

</details>

### 56. The platform must remove a retired application managed through GitOps. The agent supports pruning, but the database must be archived first. What order fits?

- A. Delete the local Git checkout while leaving the declaration unchanged
- B. Archive and verify required data before removing the app from declared state
- C. Disable pruning globally and delete only the repository history
- D. Delete all live resources first and then decide which data to keep

<details><summary>Answer and explanation</summary>

**B**

Pruning can remove tracked resources that are absent from desired state. Confirm the data retention workflow before merging a removal that triggers cleanup.

</details>

### 57. Traffic errors appear during rollout of a new version. An engineer suggests rolling back immediately, but the version migrated the database schema incompatibly. What should the team confirm first?

- A. Whether the new build took less time than the old build
- B. Which recovery action is compatible with current data and schema
- C. Whether the release tag follows its naming convention
- D. Which team has the most successful rollbacks this quarter

<details><summary>Answer and explanation</summary>

**B**

Application rollback can fail if the older version cannot use the new data model. A compatible rollback procedure or forward fix must account for the migration.

</details>

### 58. A production incident is ongoing. One responder is mitigating it while teams repeatedly ask for current customer impact. How should the incident lead handle this?

- A. Ask each responder to publish a separate incident timeline
- B. Post the first update only after the cause is confirmed
- C. Pause mitigation whenever another stakeholder asks for context
- D. Delegate updates to a communications lead

<details><summary>Answer and explanation</summary>

**D**

A communications lead can provide consistent updates while the operations lead and responders continue mitigation.

</details>

### 59. An alert fires every time a rollout briefly replaces a Pod, even though requests remain healthy. What change makes the incident signal more actionable?

- A. Increase the number of notification channels
- B. Page on Pod changes regardless of the request error rate
- C. Disable all rollout telemetry
- D. Page on sustained user-facing degradation

<details><summary>Answer and explanation</summary>

**D**

Customer-impact signals better represent when an operator needs to act. Pod events remain useful for diagnosing an actual degradation.

</details>

### 60. A team ran a successful rollback exercise. What result best demonstrates recovery readiness?

- A. All incident participants read the runbook beforehand
- B. The previous image still had a registry tag
- C. The rollback command succeeded before service checks finished
- D. Service recovered within the target and passed health checks

<details><summary>Answer and explanation</summary>

**D**

Readiness requires performing the recovery and checking the outcome. A button, image, or written procedure only establishes part of that capability.

</details>

### 61. An incident review discovers that a runbook says to restore the old release but omits a required cache reset. Which follow-up best prevents the same delay?

- A. Update the runbook and exercise the complete rollback with an owner
- B. Tell the responders to remember the extra command
- C. Add the omission to the incident timeline and close the action
- D. Require future incident leads to know the procedure without a runbook

<details><summary>Answer and explanation</summary>

**A**

An owned action turns the finding into a tested change. Rehearsing the full procedure also checks whether the document can guide another responder.

</details>

## Platform APIs and infrastructure provisioning

### 62. A CRD-installed platform API has one custom object named demo. What is demo in this API?

- A. The schema defining every object of the type
- B. An instance of the custom resource type
- C. The API server serving the type
- D. The controller that manages all objects of the type

<details><summary>Answer and explanation</summary>

**B**

The CRD defines the type. Each stored object of that type represents one request or managed resource.

</details>

### 63. A controller handled a create event but then restarted. Which design lets it resume managing resources correctly?

- A. Require each developer to resubmit their original request
- B. Treat every existing resource as an unrelated manual object
- C. Reload the persisted desired state and observe current resources
- D. Keep all processing state in memory and wait for new events

<details><summary>Answer and explanation</summary>

**C**

After restart, the controller reloads the desired state and checks what actually exists. It can resume reconciliation even if the original event and in-memory progress are gone.

</details>

### 64. A provider returns a temporary rate-limit error while provisioning. What should the controller do?

- A. Retry in a tight loop without delay
- B. Mark the resource Ready and suppress the error
- C. Report the pending condition and retry with backoff
- D. Delete the user's request immediately

<details><summary>Answer and explanation</summary>

**C**

A pending condition preserves visibility. Backoff avoids amplifying a temporary provider limit while keeping the request eligible for reconciliation.

</details>

### 65. Users resize a managed queue by changing its custom resource. How should the controller tell whether its Ready condition refers to the latest spec?

- A. Set the Ready condition’s observedGeneration to the generation evaluated
- B. Leave the Ready status independent of the processed revision
- C. Replace the desired size with the current size
- D. Change the resource name after every update

<details><summary>Answer and explanation</summary>

**A**

Compare the Ready condition’s observedGeneration with the current metadata.generation. A lower observed generation means Ready was evaluated against an earlier version of the resource.

</details>

### 66. A controller may see a deletion request before it finishes creating an external resource. Which behavior keeps the lifecycle consistent?

- A. Reset the deletion timestamp from the controller
- B. Handle deletion and clean up partially created resources
- C. Remove all finalizers before checking external state
- D. Keep creating until Ready, then ignore the deletion request

<details><summary>Answer and explanation</summary>

**B**

Deletion can arrive during provisioning. Cleanup must also handle partially created resources so the request does not leave unmanaged infrastructure.

</details>

### 67. Teams want to request a standard Redis service but should never provide cloud credentials in the object. Which API design meets that boundary?

- A. Keep provider credentials scoped to the controller
- B. Use the same shared administrator secret in every request
- C. Ask each team to approve credentials stored in Git
- D. Require developers to paste credentials into a spec field

<details><summary>Answer and explanation</summary>

**A**

The custom resource can express what users need. A controller identity can supply the provider access required to carry out that request.

</details>

### 68. A platform wants two backend database providers to implement the same high-level custom API. Where should the mapping be chosen?

- A. In a mandatory sequence of commands for each developer
- B. In the Kubernetes scheduler's Pod placement decisions
- C. In the resource name by requiring provider-generated IDs
- D. In the controller or composition behind the API

<details><summary>Answer and explanation</summary>

**D**

A common API exposes stable intent. A controller or composition selects and configures the implementation behind that contract.

</details>

### 69. An operator manages secondary resources for an application. Some child objects are in the same namespace and should follow the parent object's lifetime. Which metadata expresses that relationship for garbage collection?

- A. Labels only
- B. Resource quotas
- C. Owner references
- D. Readiness gates

<details><summary>Answer and explanation</summary>

**C**

An owner reference records the owning object for garbage collection. A shared label can help select objects but does not establish ownership.

</details>

### 70. A database operator upgrade must preserve supported custom resources already stored in the cluster. Which validation should the team run?

- A. Test upgrades and reconciliation with existing objects
- B. Test only creation of fresh objects after the upgrade
- C. Remove older objects before running the test
- D. Check only that the new controller image starts

<details><summary>Answer and explanation</summary>

**A**

An upgrade exercises the new controller against real stored forms and state. A fresh-object test alone misses backward compatibility failures.

</details>

### 71. A platform team changes a field's type in a custom API that old clients still use. Which strategy supports both versions during migration?

- A. Let clients store unvalidated fields indefinitely
- B. Keep two controllers writing conflicting desired values
- C. Replace the serving version in place and rely on documentation
- D. Serve both versions with appropriate conversion

<details><summary>Answer and explanation</summary>

**D**

Serving versioned representations gives clients time to migrate. Conversion preserves the underlying resource semantics across versions.

</details>

## Internal developer platforms and developer experience

### 72. A developer can find a service in the catalog but cannot tell how to request an instance. What metadata most directly closes that gap?

- A. The version of the catalog application
- B. A request link and required inputs
- C. The UI theme used by the owning team
- D. A list of completed maintenance windows

<details><summary>Answer and explanation</summary>

**B**

Discoverability should lead to a usable action. A request link and its inputs connect a catalog entry to the actual capability.

</details>

### 73. Several automation clients discover platform capabilities through the catalog. What design lets them distinguish a deprecated offering from an active one?

- A. Put a colored badge in the portal with no API metadata
- B. Copy the roadmap as a screenshot into the data export
- C. Infer status from the last letter of the service name
- D. Expose lifecycle state in structured catalog metadata

<details><summary>Answer and explanation</summary>

**D**

A machine-readable lifecycle state lets each client filter offerings and warn consumers consistently.

</details>

### 74. A developer portal scaffolds a service. A team later replaces the generated CI provider with a supported alternative. What keeps discovery and operations usable?

- A. Hide the service from catalog search after any customization
- B. Keep the original generated catalog links permanently
- C. Duplicate the service under a separate owner
- D. Sync the catalog links from current service metadata

<details><summary>Answer and explanation</summary>

**D**

Catalog metadata should reflect where the service is actually built and operated. Keeping links synchronized preserves discoverability after changes.

</details>

### 75. A platform capability has both a web form and an API. API users continue to receive different defaults from portal users. Where should common defaults be implemented?

- A. In the service description on the catalog page
- B. In each client's local configuration under separate ownership
- C. Only in the portal's form fields
- D. In the common service interface used by both clients

<details><summary>Answer and explanation</summary>

**D**

Shared behavior belongs behind the interfaces so the web and automation paths apply the same defaults to equivalent requests.

</details>

### 76. Product teams report that portal search returns many unrelated results for the words they use. Which improvement addresses the observed problem?

- A. Move the search box lower on the home page
- B. Tune relevance using real queries and developer vocabulary
- C. Track only the number of indexed pages
- D. Add an additional approval step before searching

<details><summary>Answer and explanation</summary>

**B**

User vocabulary and observed queries reveal where descriptions or metadata fail to match a task. Ranking improvements can be tested against representative searches.

</details>

### 77. A resource recommendation model suggests lowering memory for services with a quiet daytime workload. What should the platform check before using those recommendations?

- A. Train the model only on low-usage examples
- B. Accept any change that reduces estimated cost
- C. Apply one recommendation to each team using last week’s median
- D. Test peak load against service objectives

<details><summary>Answer and explanation</summary>

**D**

Recommendations based on quiet periods can miss peak demand. Representative load and health criteria test whether the change is safe for the service.

</details>

### 78. Developers use a portal assistant to find the supported deployment procedure. How can it make an answer easier to verify when procedures change?

- A. Always return the same static steps from training
- B. Cite the maintained procedure in each answer
- C. Show a confidence number without documentation
- D. Use portal sign-in history to infer the procedure

<details><summary>Answer and explanation</summary>

**B**

A link to the maintained procedure lets users confirm the version, constraints, and next steps. A model confidence number cannot establish those facts.

</details>

## Measuring platform outcomes

### 79. A new platform reduces the number of steps to request a queue. Which metric directly measures whether the complete request is now faster?

- A. Number of menu items on the queue page
- B. Total number of active queues
- C. Time from starting the request to a usable queue
- D. Number of clicks inside the request form alone

<details><summary>Answer and explanation</summary>

**C**

Measure from the first request step through fulfillment. This includes time spent on the form and time spent waiting for approval or provisioning.

</details>

### 80. A platform team wants to know whether deflection of support tickets hides repeated failed attempts. What data should it pair with the declining ticket count?

- A. Storage allocated to the ticket system
- B. Workflow completion, retries, and abandonment
- C. Number of platform engineers
- D. Number of published changelog entries

<details><summary>Answer and explanation</summary>

**B**

Completion and drop-off show whether users ultimately succeed. Retries can reveal friction that never reaches the support queue.

</details>

### 81. A team deploys to production on Monday, Wednesday, and Friday. The same code moves through test environments several more times. What is its production deployment frequency for that week?

- A. Three deployments that week
- B. All deployments across production and test environments combined
- C. One deployment that week because all belong to one service
- D. The median number of commits per deployment

<details><summary>Answer and explanation</summary>

**A**

Deployment frequency can be measured as production deployments per unit time. Test-environment movements are outside the specified scope.

</details>

### 82. Three changes are committed at 09:00, 10:00, and 11:00. They all reach production at 12:00. What is the median change lead time?

- A. Two hours
- B. Three hours
- C. One hour
- D. Six hours

<details><summary>Answer and explanation</summary>

**A**

The three lead times are three, two, and one hour. Two hours is the middle observation.

</details>

### 83. Release tooling greatly reduced recovery time after bad deployments, but the fraction requiring immediate remediation did not change. Which metric improved?

- A. Deployment rework rate
- B. Failed deployment recovery time
- C. Deployment frequency
- D. Change fail rate

<details><summary>Answer and explanation</summary>

**B**

Recovery time measures how long a failed deployment takes to recover. The fraction that requires intervention is a different metric.

</details>

### 84. A platform team uses organization-wide DORA averages to judge two teams with very different applications and release rhythms. What is a better evaluation?

- A. Compare each service's trends in its own delivery context
- B. Rank individual engineers by their number of deployments
- C. Apply a single release frequency target to every service
- D. Discard stability measures if the applications differ

<details><summary>Answer and explanation</summary>

**A**

Metrics are most actionable when used to improve a team or application's delivery system over time. Unqualified rankings can hide differences in context.

</details>

### 85. Time to first deployment fell after a portal change, but developers say the new flow is harder to understand. What next evaluation gives the fullest picture?

- A. Compare completion metrics with observed user friction
- B. Ignore the timing and count only negative feedback
- C. Measure only the number of portal releases
- D. Use the shorter time as the sole result

<details><summary>Answer and explanation</summary>

**A**

Quantitative outcomes and qualitative feedback answer different questions. Together they can show both improved speed and remaining usability problems.

</details>

## References

- **Exam scope and format** · [Linux Foundation CNPA exam page](https://training.linuxfoundation.org/certification/certified-cloud-native-platform-engineering-associate-cnpa/), [CNCF CNPA curriculum](https://github.com/cncf/curriculum/blob/main/CNPA_Curriculum.pdf), [Multiple-choice exam instructions](https://docs.linuxfoundation.org/tc-docs/certification/important-instructions-mc)
- **Platform goals, capabilities, and maturity** · [CNCF Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/), [CNCF Platform Engineering Maturity Model](https://tag-app-delivery.cncf.io/whitepapers/platform-eng-maturity-model/)
- **Observability** · [OpenTelemetry signals](https://opentelemetry.io/docs/concepts/signals/), [Context propagation](https://opentelemetry.io/docs/concepts/context-propagation/), [Kubernetes Events](https://kubernetes.io/docs/reference/kubernetes-api/core/event-v1/)
- **Service communication and Kubernetes security** · [SPIFFE overview](https://spiffe.io/docs/latest/spiffe-about/overview/), [Kubernetes RBAC](https://kubernetes.io/docs/concepts/security/rbac-good-practices/), [NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/), [Admission control](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/), [Pod Security Admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/), [API auditing](https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/)
- **CI/CD, GitOps, and incident response** · [DORA continuous integration](https://dora.dev/capabilities/continuous-integration/), [DORA continuous delivery](https://dora.dev/capabilities/continuous-delivery/), [Image tags and digests](https://kubernetes.io/docs/concepts/containers/images/), [SLSA Provenance](https://slsa.dev/spec/v1.2/provenance), [OpenGitOps principles](https://opengitops.dev/#principles), [Google SRE incident response](https://sre.google/workbook/incident-response/)
- **Platform APIs and provisioning** · [Kubernetes controllers](https://kubernetes.io/docs/concepts/architecture/controller/), [Custom resources](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/), [Operator pattern](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/), [Finalizers](https://kubernetes.io/docs/concepts/overview/working-with-objects/finalizers/), [Crossplane composite resources](https://docs.crossplane.io/latest/composition/composite-resources/)
- **Developer experience and measurement** · [Backstage Software Catalog](https://backstage.io/docs/features/software-catalog/), [NIST AI Risk Management Framework Measure playbook](https://airc.nist.gov/airmf-resources/playbook/measure/), [DORA platform engineering](https://dora.dev/capabilities/platform-engineering/), [DORA software delivery performance metrics](https://dora.dev/guides/dora-metrics/)
- **Histograms and metric types** · [Histograms](https://prometheus.io/docs/practices/histograms/), [Metric types](https://prometheus.io/docs/concepts/metric_types/)
- **Kubernetes platform capabilities** · [ResourceQuota](https://kubernetes.io/docs/concepts/policy/resource-quotas/), [Services](https://kubernetes.io/docs/concepts/services-networking/service/), [ConfigMap](https://kubernetes.io/docs/concepts/configuration/configmap/), [Persistent volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/), [Service accounts](https://kubernetes.io/docs/concepts/security/service-accounts/)
- **Custom resource lifecycle** · [Garbage collection](https://kubernetes.io/docs/concepts/architecture/garbage-collection/), [CRD versioning](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definition-versioning/)
- **Artifact signatures** · [Sigstore verification](https://docs.sigstore.dev/cosign/verifying/verify/)

- **Review references** · [GitHub merge queues](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue), [Kubernetes standard condition type](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.36/#condition-v1-meta)

## Answer key

<details><summary>Show the answer key</summary>

| No. | Answer | No. | Answer | No. | Answer | No. | Answer | No. | Answer |
|---|---|---|---|---|---|---|---|---|---|
| 1 | B | 18 | A | 35 | C | 52 | C | 69 | C |
| 2 | B | 19 | A | 36 | A | 53 | A | 70 | A |
| 3 | C | 20 | B | 37 | A | 54 | A | 71 | D |
| 4 | A | 21 | A | 38 | B | 55 | D | 72 | B |
| 5 | C | 22 | B | 39 | C | 56 | B | 73 | D |
| 6 | D | 23 | C | 40 | C | 57 | B | 74 | D |
| 7 | C | 24 | D | 41 | D | 58 | D | 75 | D |
| 8 | A | 25 | C | 42 | D | 59 | D | 76 | B |
| 9 | B | 26 | D | 43 | A | 60 | D | 77 | D |
| 10 | B | 27 | C | 44 | C | 61 | A | 78 | B |
| 11 | D | 28 | B | 45 | A | 62 | B | 79 | C |
| 12 | C | 29 | A | 46 | D | 63 | C | 80 | B |
| 13 | B | 30 | A | 47 | A | 64 | C | 81 | A |
| 14 | C | 31 | D | 48 | C | 65 | A | 82 | A |
| 15 | D | 32 | D | 49 | B | 66 | B | 83 | B |
| 16 | C | 33 | D | 50 | C | 67 | A | 84 | A |
| 17 | C | 34 | B | 51 | B | 68 | D | 85 | A |

</details>
