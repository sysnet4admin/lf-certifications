# CNPA Practice Exam 01

[한국어](exam-01.ko.md)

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

### 1. What should an internal platform team optimize for when application teams spend much of each sprint setting up the same infrastructure?

- A. The number of infrastructure products exposed to each team
- B. The proportion of application releases handled by the platform team
- C. The number of infrastructure details required in every request
- D. The time and effort needed to use shared capabilities

<details><summary>Answer and explanation</summary>

**D**

A common interface reduces repetitive setup and cognitive load. Moving application releases onto the platform team's queue creates another handoff and can reduce the product team's autonomy.

</details>

### 2. Developers need a way to create a standard database during off-hours without waiting for an operator. Which design meets that need while retaining organizational controls?

- A. A shared admin account with recommended defaults
- B. A policy-enforced self-service provisioning API
- C. A portal that files a correctly formatted ticket for the next operator on shift
- D. An automated database inventory that updates when an operator creates an instance

<details><summary>Answer and explanation</summary>

**B**

A self-service API lets developers request and receive an approved database on their own. The API checks the policy at the point of request, so routine requests need no manual handoff.

</details>

### 3. A team can obtain a cluster in minutes but still spends days assembling its delivery workflow. What should a golden path for new web services include?

- A. A portal page describing the cloud products that host the clusters
- B. An approval workflow for asking the platform team to choose a delivery stack
- C. A separate catalog entry for each CI runner and each monitoring account
- D. A service template with an integrated delivery and observability workflow

<details><summary>Answer and explanation</summary>

**D**

A golden path combines a template, documentation, and supported workflows for a common use case. A list of tools still leaves each team to integrate them.

</details>

### 4. A cloud provider already operates a reliable messaging service. Several teams need a consistent way to request queues with common defaults. What is the smallest platform capability that fits?

- A. A platform-maintained export of each team's current queue settings
- B. Separate provisioning workflows maintained by each application team
- C. An in-house broker that mimics the provider
- D. A shared provisioning API for the managed queues

<details><summary>Answer and explanation</summary>

**D**

The platform team can own the request interface and its defaults while the provider operates the messaging service. The teams get a consistent interface without taking on a new broker.

</details>

### 5. A data team needs a specialized store that the platform does not offer. It still wants the platform's identity and delivery services. Which design supports this?

- A. Fork the entire platform to add each team's preferred storage backend
- B. Compose capabilities independently within shared guardrails
- C. Require each team to accept one complete bundle before it can use any shared capability
- D. Move control of identity and deployment into the specialized store's interface

<details><summary>Answer and explanation</summary>

**B**

A composable platform lets teams choose capabilities independently. Teams can integrate a specialized store while still following shared requirements such as access controls.

</details>

### 6. The platform team has money for one feature. It has heard requests for previews, database backups, and a new dashboard. Which step reflects a platform-as-a-product approach?

- A. Use developer interviews and task data to prioritize by user impact
- B. Prioritize the request from the team that has filed the most support tickets
- C. Rank the requests by which tool the platform team can install fastest
- D. Schedule one implementation per request before defining a success measure

<details><summary>Answer and explanation</summary>

**A**

A platform product roadmap starts with the needs of its internal users. Interviews and evidence from real tasks help the team compare the value of different requests.

</details>

### 7. A platform launched a new service template, but teams keep using their old scripts. The team wants to understand the cause before changing the template. What evidence is most useful?

- A. Observe developers attempting to use the template in context
- B. Track template repository activity
- C. Measure the platform control plane's CPU utilization during deployments
- D. Ask management to set an adoption target for each application team

<details><summary>Answer and explanation</summary>

**A**

Watching teams start a service can reveal whether they miss the template, lack access, get stuck in the documentation, or hit an incompatibility. Usage totals alone do not show where that friction occurs.

</details>

### 8. Which database capability most directly reduces the product team's day-two operational load?

- A. A fast deployment script accompanied by a manual upgrade guide
- B. A managed service with defined backup, restore, and upgrade workflows
- C. A catalog that lists all supported database engine versions
- D. A creation form that generates infrastructure code for teams to maintain

<details><summary>Answer and explanation</summary>

**B**

Day-two work starts after provisioning. Providing backup, restore, and upgrade workflows takes recurring operational work off each product team's backlog.

</details>

### 9. In the CNCF maturity model, a company has self-service provisioning, but its platform staffing depends on short-term projects. How should it use the model?

- A. Assign the organization the maturity level of its most advanced capability
- B. Assess each aspect separately and prioritize by business goals
- C. Bring all aspects to the highest level before using them to plan investments
- D. Use the least mature aspect as the sole basis for the roadmap

<details><summary>Answer and explanation</summary>

**B**

The CNCF model evaluates each aspect separately. Self-service interfaces can mature faster than investment, and the next improvement depends on the organization's goals and cost.

</details>

### 10. A temporary group fixed several platform issues, but nobody maintains the shared capability once the group disbands. Which change most directly moves investment toward the CNCF model's Operationalized level?

- A. Fund a dedicated team for ongoing support
- B. Mandate adoption across product teams
- C. Expose the current scripts through a self-service button
- D. Publish a catalog entry for the capability and close the project

<details><summary>Answer and explanation</summary>

**A**

At the Operationalized investment level, the organization assigns dedicated people and funding to provide common capabilities over time. A new interface or adoption mandate does not provide ongoing staffing.

</details>

### 11. In the CNCF maturity model, which behavior illustrates the adoption shift from extrinsic push to intrinsic pull?

- A. A central team enables the capability for every namespace
- B. Managers add usage to compliance audits
- C. A migration deadline prompts teams to switch to the designated capability
- D. Teams opt in because the capability saves them time

<details><summary>Answer and explanation</summary>

**D**

Intrinsic pull describes teams choosing a capability for the value it gives them. A mandate or automatic activation can increase recorded usage without showing that users would choose it.

</details>

### 12. A cluster resource needs three replicas. Which request expresses the desired state declaratively?

- A. Store a workload specification with a target of three replicas
- B. Record each scaling command in an operations log
- C. Define the order in which an operator should start three processes
- D. Run a command to add one replica to the current count

<details><summary>Answer and explanation</summary>

**A**

The specification declares the target of three replicas. A controller can inspect the current count and decide what action is needed to reach that target.

</details>

### 13. A platform team spends its on-call time fulfilling the same approved environment requests. Which change frees that time while preserving the team’s role in operating the capability?

- A. Automatically close resolved tickets while keeping request fulfillment manual
- B. Automate the standard request path and route exceptions to the owning team
- C. Transfer the provisioning scripts and their maintenance to each requesting team
- D. Train additional responders to process each request manually in parallel

<details><summary>Answer and explanation</summary>

**B**

Automation handles approved, repeatable requests while leaving exceptions with the owning team. Handing the scripts to each product team shifts the recurring work to those teams.

</details>

### 14. In a declaratively managed environment, what is configuration drift?

- A. A reviewed change committed to configuration before its deployment window begins
- B. A mismatch between declared and live configuration
- C. A new rule for approving config changes
- D. A decision to use different desired values for staging and production

<details><summary>Answer and explanation</summary>

**B**

Drift is a difference between the desired and live states of the same environment. A manual change to a value in production can cause drift from its declared value.

</details>

### 15. Two teams deliver code to the same product. Changes are handed to a separate operations team once a month, and feedback arrives weeks later. Which practice best reflects DevOps?

- A. Keep development and operations dashboards separate to preserve distinct targets
- B. Share delivery ownership, automate checks, and shorten feedback loops
- C. Increase release batch size so fewer handoffs are necessary
- D. Transfer ownership after the build

<details><summary>Answer and explanation</summary>

**B**

Development and operations share responsibility for the delivery workflow and learn quickly from its results. Small changes and automated checks shorten the time it takes to discover and respond to problems.

</details>

### 16. A platform team provides a shared deployment API. Who should typically be accountable for application behavior and business logic when a product team uses that API?

- A. The team that maintains the deployment API
- B. The cloud provider hosting the API
- C. The product team that owns the application
- D. The team that operates the artifact registry

<details><summary>Answer and explanation</summary>

**C**

The platform team owns the common delivery interface. The product team still owns the behavior and business logic of the application it delivers through that interface.

</details>

### 17. A team wants each pull request tested against an isolated copy of an application that is deleted when the pull request closes. Which environment best fits?

- A. One shared staging environment with a rotating schedule
- B. An ephemeral preview environment per pull request
- C. A persistent production canary per application
- D. A long-lived integration environment per team

<details><summary>Answer and explanation</summary>

**B**

A preview environment gives each pull request an isolated place to run. Tying cleanup to the pull request lifecycle also limits unused infrastructure.

</details>

### 18. A service was tested with mock integrations in a developer environment. The team now needs to check that deployment and dependencies behave as they would in production before sending real traffic. What should it use?

- A. A development sandbox with the same mock dependencies and extra debug logging
- B. A production replica that receives live traffic during verification
- C. A CI runner that only runs unit tests against the source tree
- D. Production-like staging with controlled test data

<details><summary>Answer and explanation</summary>

**D**

Staging can reproduce the production deployment topology and dependency behavior that matter for this check. Controlled test data and separate access reduce the risk of testing with production data or traffic.

</details>

### 19. An application needs to publish large files to be fetched later, even after the container that uploaded them is replaced. Which platform capability best fits this keyed file access pattern?

- A. Object storage accessed by key
- B. A queue that removes messages after consumer acknowledgement
- C. An upload directory in the container
- D. A service-discovery registry that maps application names to endpoints

<details><summary>Answer and explanation</summary>

**A**

Object storage keeps the files independent of the container and addresses them by object key. Queues deliver work and service registries resolve endpoints.

</details>

### 20. An order service must submit work even when its worker processes are temporarily unavailable. Which platform capability enables this decoupling?

- A. A registry for worker images
- B. An internal DNS record for the workers
- C. A durable queue for asynchronous work
- D. A synchronous request forwarded directly to a worker

<details><summary>Answer and explanation</summary>

**C**

A durable queue accepts work while the workers are unavailable and retains it until they can resume processing. The producer does not need a live worker for each submission.

</details>

### 21. Teams need different database sizes, but the organization supports only a few backup policies and regions. What should the self-service API expose?

- A. One fixed configuration for all teams
- B. A separate provider console account with unrestricted configuration per team
- C. A constrained catalog of sizes, regions, and backup tiers
- D. The provider's complete list of parameters with every field required

<details><summary>Answer and explanation</summary>

**C**

The API can express the choices users actually need without exposing every provider-specific knob. Supported values can be validated when a request is submitted.

</details>

### 22. A service needs its API credentials rotated without rebuilding its container image. What should the platform provide?

- A. Runtime access to a managed secret
- B. A build argument with the credential
- C. A plaintext credential file in the application source repository
- D. One permanent credential shared by all services

<details><summary>Answer and explanation</summary>

**A**

Runtime secret delivery separates the lifetime of the credential from the lifetime of the image. The workload still needs a reload or restart path to use a rotated value.

</details>

### 23. Teams integrate code once a week and spend Mondays resolving merge conflicts. Which change targets the problem most directly?

- A. Merge smaller changes more often with automated checks
- B. Give each team its own delivery pipeline and merge only during a release freeze
- C. Build each branch nightly and integrate weekly
- D. Wait until each feature is complete before merging and run broader tests monthly

<details><summary>Answer and explanation</summary>

**A**

Frequent merges make each integration smaller, and automated checks provide fast feedback. Nightly builds of isolated branches leave the weekly integration bottleneck in place.

</details>

### 24. A CI pipeline sometimes produces different packages from the same source revision because dependency versions change between runs. What improves reproducibility?

- A. Use a shared runner with manually updated tools and caches
- B. Assign a unique build number
- C. Pin dependencies and the build environment
- D. Rebuild the package independently at each deployment stage

<details><summary>Answer and explanation</summary>

**C**

Pinning the dependencies and tools makes two builds of the same source more likely to use the same inputs. Build numbers identify runs without controlling those inputs.

</details>

### 25. A pull request fails a required unit-test check. A maintainer asks how to keep the main branch in a releasable state. What should happen next?

- A. Resolve the failure and pass the check before merging
- B. Promote the previous artifact while accepting the unchecked source change
- C. Run the test weekly
- D. Merge the change so the team can investigate in the staging environment

<details><summary>Answer and explanation</summary>

**A**

Investigate whether the change or the test caused the failure, fix it, and rerun the required check. Merging first would accept a change before it meets the branch's release criteria.

</details>

### 26. A package has passed validation in staging. Production should run the same package with production-specific settings. What should the platform do?

- A. Promote the same artifact and supply production settings at deployment
- B. Build a fresh artifact from the default branch for production
- C. Edit the staging artifact in place to replace its settings before production
- D. Copy the staging runtime configuration into production with the artifact

<details><summary>Answer and explanation</summary>

**A**

Promoting the tested artifact preserves the exact build that passed staging. Environment-specific configuration can be applied independently when that artifact is deployed.

</details>

### 27. A team automatically builds and validates every change. Production deployment starts only when a release owner approves it. Which distinction follows?

- A. The team practices continuous deployment because its build and validation are automated
- B. The team practices continuous deployment if its automated staging deployment precedes manual production approval
- C. The team practices only continuous integration because continuous delivery requires automatic production deployment
- D. The team practices continuous delivery and keeps a separate production release decision

<details><summary>Answer and explanation</summary>

**D**

Continuous delivery keeps changes ready to deploy, with the production release decision left explicit in this workflow. Continuous deployment would release validated changes to production automatically.

</details>

### 28. A deployment file is stored in Git, but an engineer must run a command to apply every update. Which change adds the pull and reconciliation behaviors expected by OpenGitOps?

- A. Save live configuration back to Git whenever someone changes the environment
- B. Sign each commit before manual apply
- C. Have CI push the configuration after each successful build with no ongoing state checks
- D. Have an agent pull and reconcile the declared state

<details><summary>Answer and explanation</summary>

**D**

OpenGitOps calls for an agent to pull declared state automatically and continually reconcile the observed state against it. Version control on its own supplies only one part of that workflow.

</details>

### 29. Staging and production run on the same target platform and must use identical container image contents. Which reference pins those contents?

- A. The image repository and its content digest
- B. The image repository and a mutable release tag
- C. The Pod name and namespace
- D. The source branch and the runner's job name

<details><summary>Answer and explanation</summary>

**A**

A digest identifies a fixed image manifest or index. If the digest identifies a multi-platform index, each platform selects its own image from that fixed index. A mutable tag can move to a different manifest or index.

</details>

### 30. A team wants to validate infrastructure changes before applying them and see who approved the current configuration. Which practice addresses both needs?

- A. Store only the latest rendered inventory without the proposed changes
- B. Apply changes in the provider console and take a screenshot once a month
- C. Have a shared operations account apply every configuration from a local script
- D. Version infrastructure definitions and review validated plans

<details><summary>Answer and explanation</summary>

**D**

Versioned definitions show which changes were proposed and reviewed. Validating the plan before applying it helps catch mistakes while there is still a chance to correct them.

</details>

### 31. Multiple teams need a shared service. The platform team wants to tell users what reliability to expect and how to request support. What should it publish alongside the service interface?

- A. Reliability objectives and a support contact
- B. A list of tools that could replace the service in the future
- C. The platform team's sprint velocity and total backlog size
- D. A list of all internal component IDs and hostnames

<details><summary>Answer and explanation</summary>

**A**

User-facing reliability objectives explain what the service aims to provide. A support path tells users which team to contact and how to request help during an incident.

</details>

## Platform observability, security, and conformance

### 32. One checkout request took six seconds. The team wants to see how its time was split among the gateway, payment, and inventory services. Which signal best answers that question?

- A. A histogram of total checkout latency for the past hour
- B. A distributed trace of the checkout request
- C. A daily count of error log entries from each service
- D. A Kubernetes Event about a recently scheduled Pod

<details><summary>Answer and explanation</summary>

**B**

A distributed trace joins the spans for the work done across services for that request. Their timing can show which operations accounted for the delay.

</details>

### 33. An on-call engineer needs an alert when 5xx responses exceed 5% of all requests over the last five minutes. Which data is most directly suited to this calculation?

- A. Kubernetes Events about the latest application rollout
- B. A gauge of processor usage on each node
- C. Time-series request counters partitioned by response status class
- D. A sample of traces from requests that exceeded a latency threshold

<details><summary>Answer and explanation</summary>

**C**

Divide the increase in 5xx responses by the increase in all requests in the same five-minute window. A sample selected by latency does not directly describe the error proportion of all requests.

</details>

### 34. An alert shows a burst of rejected requests. An engineer needs the application-recorded validation reason for one specific rejection and has the request ID. Where should the engineer look first?

- A. Deployment rollout history
- B. A time series of request counts grouped by status code
- C. A latency distribution aggregated by service
- D. Application logs searchable by request ID

<details><summary>Answer and explanation</summary>

**D**

With the request ID, the engineer can query structured logs for the validation reason that the application recorded. Aggregated metrics can show when the spike happened but do not identify an individual reason.

</details>

### 35. A new Pod remains Pending. The team wants to see why the scheduler could not place it. Which source typically records the scheduling warning?

- A. The image registry's download counters
- B. Distributed request traces from the application ingress
- C. Kubernetes Events associated with the Pod
- D. Access logs from the application container

<details><summary>Answer and explanation</summary>

**C**

Kubernetes can record scheduling failures as Events associated with the Pod. The application container may not have started, so its logs may be unavailable.

</details>

### 36. A trace backend shows the gateway span and downstream service spans under different trace IDs. What should the team verify first?

- A. Whether all services emit metrics at the same interval
- B. Whether each service uses the same span name for every operation
- C. Whether all containers write their logs to the same file
- D. Trace context propagation across service calls

<details><summary>Answer and explanation</summary>

**D**

The caller must propagate trace context and the receiver must extract it to attach its span to the same trace. Matching span names or collection intervals does not connect separate traces.

</details>

### 37. Two services need encrypted traffic and must each verify the other's certificate identity. Which mechanism meets both requirements?

- A. A source IP allowlist with plain TCP
- B. Server-only TLS with anonymous clients
- C. A private subnet with unencrypted HTTP
- D. Mutual TLS between the two services

<details><summary>Answer and explanation</summary>

**D**

With mutual TLS, both services present and verify certificates and the transport is encrypted. Separate authorization rules can still control which operations an authenticated service may use.

</details>

### 38. An organization wants Kubernetes to reject workload creation requests when required ownership labels are missing, regardless of which client submits them. Where should it enforce this policy?

- A. A default label in the developer portal template
- B. Kubernetes validating admission
- C. A recommendation in the platform onboarding guide
- D. A scheduled catalog audit

<details><summary>Answer and explanation</summary>

**B**

Validating admission checks authorized write requests before the object is persisted. A rule there covers requests from the portal, the command line, and other clients.

</details>

### 39. A release organization wants the same rule checked before merge and enforced again when a Kubernetes object is created. Which design meets both goals?

- A. Check manifests in CI and allow any authenticated client to apply unreviewed manifests
- B. Review the policy once and use a dashboard to report violations after deployment
- C. Version the policy, test changes in CI, and enforce the rule at admission
- D. Enforce the rule at admission only and wait for deployment to surface violations

<details><summary>Answer and explanation</summary>

**C**

The CI check returns feedback before merge. Enforcing the same versioned rule at admission also covers direct requests that never passed through that CI pipeline.

</details>

### 40. A CI job needs to update Deployments in one namespace. Which credential configuration best applies least privilege?

- A. A dedicated identity that can update Deployments in every namespace
- B. A dedicated identity with only the required Deployment permissions in that namespace
- C. An identity with unrestricted permissions in the target namespace
- D. The cluster administrator identity

<details><summary>Answer and explanation</summary>

**B**

Grant the job only the verbs, resources, and namespace scope it needs. A separate identity helps only if the permissions on that identity are also limited.

</details>

### 41. A network plugin enforces Kubernetes NetworkPolicy. No other policies select the database Pods. Which rule limits incoming connections from other Pods to clients with the `role: api` label in the same namespace on the database port?

- A. Select the API Pods and specify database Pods as an ingress peer on the database port
- B. Select the database Pods and specify `role: api` as an ingress peer on the database port
- C. Select the database Pods and specify `role: api` as an egress peer on the database port
- D. Select the API Pods and specify database Pods as an egress peer on the database port

<details><summary>Answer and explanation</summary>

**B**

Select the database Pods as the policy's target and allow the database port from source Pods with the API label. A peer pod selector without a namespace selector refers to the same namespace. Restricting egress on the API Pods would not close ingress from other sources.

</details>

### 42. A platform must reject Pods that request privileged containers in application namespaces. Which Kubernetes mechanism directly enforces that constraint?

- A. Pod Security Admission in warn mode at the Restricted level
- B. Pod Security Admission in enforce mode at the Baseline level
- C. A ResourceQuota that limits the number of Pods in a namespace
- D. A NetworkPolicy that limits outbound traffic from application Pods

<details><summary>Answer and explanation</summary>

**B**

Baseline disallows privileged containers, and enforce mode rejects Pods that violate the standard. Warn mode reports violations to the caller without rejecting the request.

</details>

### 43. A pipeline stores a deployment token in its source repository so a production job can use it. Which redesign most reduces the exposure of that credential?

- A. Move the same long-lived token into a shared build image
- B. Revoke the exposed token and let the authorized job obtain a short-lived credential at runtime
- C. Remove the token from the current file but leave it active and available in Git history
- D. Use a different file name and configure the job to read it silently

<details><summary>Answer and explanation</summary>

**B**

Deleting a token from the latest file leaves its history and any copies behind. Revoke it, then issue a short-lived credential with only the permissions needed by the job.

</details>

### 44. A platform wants to know whether a release image contains a dependency with a known vulnerability before approving it. Which check directly addresses that goal?

- A. Scan the image components for known vulnerabilities
- B. Compare image size across releases
- C. Validate the image tag against the team's version naming convention
- D. Verify that the container image came from an approved registry

<details><summary>Answer and explanation</summary>

**A**

A vulnerability scan checks the components and versions it finds against known advisories. Checking the registry or tag alone does not inspect the dependencies in the image.

</details>

### 45. A team must verify that the exact artifact it is about to deploy was built from a specified source revision by an approved builder. What evidence should it inspect?

- A. Verified build provenance for the artifact digest
- B. An unsigned release note that names the source branch
- C. A deployment log that records when the artifact was downloaded
- D. A dependency list that describes the components packaged in the image

<details><summary>Answer and explanation</summary>

**A**

Build provenance can link an artifact digest to the builder and its source inputs. Verify the provenance and match its subject to the digest of the artifact being deployed.

</details>

### 46. A platform team wants to detect a doubling of database latency before users open support tickets. Which monitoring design addresses this most directly?

- A. Alert whenever a database configuration file is committed
- B. Track weekly database storage growth and alert on free space
- C. Count new support tickets after each deployment
- D. Alert when query latency stays at or above twice its baseline over the evaluation window

<details><summary>Answer and explanation</summary>

**D**

Measuring latency over a window allows the team to alert on a sustained change before users report it. Disk usage can signal a different problem but does not measure query latency.

</details>

### 47. A Kubernetes cluster has a healthy-looking application dashboard, but the team must determine which identity changed a Deployment through the API. Which source is designed for that purpose?

- A. Application request logs from the changed workload
- B. Kubernetes API audit records covering the change request
- C. A CPU utilization dashboard for the node hosting the workload
- D. A catalog entry that lists the workload's owning team

<details><summary>Answer and explanation</summary>

**B**

When the audit policy records the request, Kubernetes API audit records identify the caller, verb, and resource. The team listed in a catalog may differ from the identity that actually made the change.

</details>

### 48. A regulatory baseline requires teams to deploy only artifacts from approved registries. The organization must assess which existing workloads already violate the baseline before enabling enforcement. Which action answers that question?

- A. Audit live image references against the allowlist
- B. Add approved registry defaults to templates for new projects
- C. Track workload changes by namespace
- D. Inspect only new image builds for known vulnerabilities

<details><summary>Answer and explanation</summary>

**A**

An audit of existing workload references identifies objects that already violate the rule. Updating templates or blocking future requests only changes what can happen afterward.

</details>

## Continuous delivery in platform engineering

### 49. An organization wants a shared CI pipeline to produce releasable images only after automated tests pass. Which sequence fits?

- A. Test the default branch, then publish builds from untested branches
- B. Check out, build, test, then publish
- C. Check out, build, publish, then test
- D. Build, publish, and use a production rollout as the test

<details><summary>Answer and explanation</summary>

**B**

Build and test the selected revision before publishing the artifact as releasable. Testing a separate rebuild leaves open whether the artifact already published was the one validated.

</details>

### 50. A CI pipeline takes 30 minutes because independent test suites run one after another. How can the team shorten developer feedback while preserving the same required coverage?

- A. Run all suites only after the change reaches production
- B. Replace test results with a check that the build cache was restored
- C. Make the slowest suite optional and keep the original schedule
- D. Run suites in parallel and require every suite to pass

<details><summary>Answer and explanation</summary>

**D**

Parallelizing independent suites can reduce elapsed time when enough runners are available. Requiring all results preserves the same checks at the promotion gate.

</details>

### 51. What is a clear handoff between CI and CD when the platform uses a GitOps deployment agent?

- A. CI deploys each feature branch to production, and CD stores the source files afterward
- B. CD rebuilds the artifact from the latest source, and CI only records the deployed version
- C. CI publishes a tested artifact and the CD agent reconciles an approved reference to it
- D. CI and CD each apply their own version to production independently

<details><summary>Answer and explanation</summary>

**C**

CI verifies and publishes the artifact. The deployment agent reads its reference from the approved desired state and reconciles the target environment to it.

</details>

### 52. A new release is healthy in staging, but production requires review before promotion. Which GitOps workflow preserves that approval boundary?

- A. Point production at a mutable tag that staging updates automatically
- B. Request review of a production manifest that pins the tested artifact
- C. Have the staging agent apply its configuration directly to production
- D. Update production first and then record the selected version in Git

<details><summary>Answer and explanation</summary>

**B**

A separate production manifest change provides a review point for promotion. Pinning the artifact tested in staging preserves the link between the validation result and the production deployment.

</details>

### 53. A failed release was introduced by one Git commit. Reapplying the last healthy application version is sufficient, and a GitOps agent still reconciles the environment. How should the team roll back?

- A. Restart all running workloads without changing the selected version
- B. Change the live version manually while leaving the failed version in the declared state
- C. Revert the desired-state change and let the agent reconcile the last healthy version
- D. Move the failed artifact under a different tag without changing the declared reference

<details><summary>Answer and explanation</summary>

**C**

Reverting the desired state lets the agent restore the last healthy version and leaves a reviewable history. A live-only rollback can be overwritten by the still-declared failed version.

</details>

### 54. A platform uses one application definition across staging and production, but each environment needs different endpoints and scaling values. How should the team represent the differences?

- A. Apply the same settings to both environments and patch production by hand
- B. Deploy from mutable branches whose rendered environment settings are never reviewed
- C. Version a shared base with reviewed environment overrides
- D. Keep the production differences only in the deployment operator's runbook

<details><summary>Answer and explanation</summary>

**C**

A shared base reduces duplicated configuration. Versioned overrides show what each environment changes and let reviewers inspect the result before deployment.

</details>

### 55. A GitOps-managed object is edited manually, and the declared value is restored a few minutes later. Which mechanism explains what happened?

- A. The artifact registry rewrote the live object to match its most recent tag
- B. A pull request review rewrote the repository to match the manual edit
- C. CI rebuilt the image and deployed it
- D. The agent detected and corrected drift

<details><summary>Answer and explanation</summary>

**D**

With self-healing enabled, the agent can compare live and desired state even when the repository has no new commits. It reapplies the declared value after detecting drift.

</details>

### 56. The deployment agent needs to read a private configuration repository but does not create commits. Which permission should it normally have there?

- A. Read access scoped to the configuration it consumes
- B. Organization administrator access to every repository
- C. Pull request approval rights using a maintainer's personal identity
- D. Write access so it can overwrite the desired state whenever drift occurs

<details><summary>Answer and explanation</summary>

**A**

Reading desired state only requires read access to its source. Permissions to reconcile the deployment target can be scoped independently.

</details>

### 57. A payment service's error rate spikes immediately after a rollout. The team has verified the previous version still works with the current data and configuration. What should the incident team prioritize?

- A. Complete root-cause analysis before mitigation
- B. Keep rolling out the new version so there is more data to analyze
- C. Roll back and verify that customer errors subside
- D. Close the incident once application processes restart, without checking error rates

<details><summary>Answer and explanation</summary>

**C**

Once the previous version is known to be compatible, rolling back can reduce customer impact quickly. Check the error rate to confirm mitigation, then investigate the cause.

</details>

### 58. During a shared platform outage, several teams are making conflicting changes and stakeholders receive inconsistent updates. What change most directly improves incident coordination?

- A. Have every responder approve every operational action before it can proceed
- B. Establish one incident lead and a shared response channel
- C. Ask each team to keep responding in its own channel until service recovers
- D. Broadcast monitoring graphs without identifying decisions or owners

<details><summary>Answer and explanation</summary>

**B**

One incident lead coordinates priorities and assigns roles. A shared record of decisions helps responders avoid conflicting actions and gives stakeholders consistent updates.

</details>

### 59. After recovering from a platform outage, what outcome best reflects a blameless postmortem?

- A. An archive of the incident channel
- B. A list of the engineers who were on call and a score for each response
- C. A timeline with contributing factors removed to keep the discussion positive
- D. A timeline, contributing factors, and assigned actions

<details><summary>Answer and explanation</summary>

**D**

A blameless postmortem records what happened, the conditions that contributed, and who will carry out each improvement. It focuses on changes that make a repeat failure less likely or less severe.

</details>

### 60. A high-traffic service wants to limit the impact of a new version while checking real user behavior. Which rollout fits?

- A. A canary rollout gated by production health signals
- B. A dark launch with no production traffic
- C. Send all production traffic to the new version immediately after the image builds
- D. Test the new version only in staging and use no production rollout signals

<details><summary>Answer and explanation</summary>

**A**

A canary serves a small amount of real traffic first. The team can expand it when health signals are acceptable or stop and route back to the previous version when they degrade.

</details>

### 61. The CD workflow runs tests in staging and updates production only after approval. A team wants to audit which source revision actually reached production. Which linkage is most useful?

- A. Record the time when the staging tests started
- B. Keep the numbers of pipeline runs and production deployments
- C. Trace the source and production release through the same artifact digest
- D. Use the same mutable tag for all images and record the tag in production

<details><summary>Answer and explanation</summary>

**C**

The source revision must be linked to the artifact digest, and that digest must appear in production history. A reused tag alone does not identify the bytes that ran.

</details>

## Platform APIs and infrastructure provisioning

### 62. A platform wants developers to submit a `DatabaseRequest` object using the Kubernetes API with a defined schema. What should the platform install to add this resource type?

- A. A RoleBinding that grants permission to use a ConfigMap
- B. A Deployment that uses `DatabaseRequest` as its name
- C. A CustomResourceDefinition for the new kind
- D. A Kubernetes Service that selects the database Pods

<details><summary>Answer and explanation</summary>

**C**

A CustomResourceDefinition registers the new resource type and defines its schema. The platform still needs a controller or equivalent automation to act on the stored request.

</details>

### 63. A `DatabaseRequest` custom resource is accepted, but no database appears. The platform has installed only the CRD. What component is missing?

- A. A RoleBinding that lets developers list all existing databases
- B. A Service that load-balances the Kubernetes API server
- C. A provisioning controller for the custom resource
- D. A second CRD that gives the same resource another plural name

<details><summary>Answer and explanation</summary>

**C**

The CRD lets the API server accept and store that kind of object. A controller observes the new request and carries out the work against the database provider.

</details>

### 64. A platform API accepts database size and backup policy. Users also need to know when provisioning is complete. Where should the controller publish readiness under the conventional Kubernetes API pattern?

- A. In the API client's authentication token
- B. In the CRD schema's default value for all future requests
- C. In the user's requested database size field in `spec`
- D. In the custom resource's `status` conditions

<details><summary>Answer and explanation</summary>

**D**

The spec records what the user wants, and status records what the controller observes. A condition such as Ready can report completion or explain why the resource is still waiting.

</details>

### 65. A Deployment still requests three replicas after one of its Pods finishes deletion. What should its reconciliation process do under normal cluster conditions?

- A. Pause until a developer applies the same Deployment manifest again
- B. Change the Deployment's requested replicas to two to match the current count
- C. Restore the deleted Pod with the same object UID
- D. Drive the workload back toward three replicas by creating a replacement Pod

<details><summary>Answer and explanation</summary>

**D**

The ReplicaSet controller reconciles the Pod count toward the requested three. The replacement is a new object with a new UID.

</details>

### 66. A provisioning controller receives repeated reconciliation requests while an external API call can time out. How should it avoid creating more than one external resource for the same request?

- A. Stop observing the custom resource as soon as the first create request is sent
- B. Assume the external resource was never created whenever an API call times out
- C. Generate a new external resource name on every reconciliation
- D. Reuse a provider-supported idempotency key for each logical request

<details><summary>Answer and explanation</summary>

**D**

A timeout can happen after the provider accepts or completes creation. Reusing a provider-supported idempotency key lets retries refer to the same logical operation.

</details>

### 67. A resource should stay in a terminating state while its controller cleans up an associated cloud queue. Which Kubernetes mechanism enables that behavior?

- A. A readiness probe that fails while the queue exists
- B. A RoleBinding that prevents the controller from reading the resource
- C. A finalizer the controller removes after successful cleanup
- D. A label that identifies which application owns the queue

<details><summary>Answer and explanation</summary>

**C**

A finalizer keeps a resource in deletion processing while its controller handles cleanup. The controller removes its finalizer after cleaning up the external queue so deletion can finish.

</details>

### 68. A platform wants one `ApplicationEnvironment` request to produce a namespace, a database, and a queue with common defaults. Which abstraction fits?

- A. A catalog record linking the resources
- B. A composed resource backed by multiple managed resources
- C. One namespace whose name is conventionally shared with the database and queue
- D. A separate infrastructure repository and manual workflow per developer

<details><summary>Answer and explanation</summary>

**B**

A higher-level resource expresses one application environment while a controller maps that request to its parts. Crossplane composite resources are an example of this pattern.

</details>

### 69. A custom controller provisions managed databases outside the cluster. Which responsibility belongs to the controller for this design to work?

- A. Translate the declared request into provider API calls and report the observed result
- B. Require the requesting developer to provision the database manually before the request is stored
- C. Make the cluster scheduler assign each database to a node as a regular Pod
- D. Ask the Kubernetes API server to infer and call the provider endpoints from the CRD schema

<details><summary>Answer and explanation</summary>

**A**

A controller can drive state outside the cluster. It calls the provider with suitable permissions and reports the result to the Kubernetes API.

</details>

### 70. A database has application-specific procedures for backup, safe upgrades, and recovery. Why use a Kubernetes operator for these tasks?

- A. It gives the generic scheduler built-in knowledge of every database engine
- B. It lets the CRD schema execute every upgrade step on its own
- C. Controllers can automate application-specific operations
- D. It replaces database backups with snapshots of the application manifest

<details><summary>Answer and explanation</summary>

**C**

Operators encode the application-specific knowledge needed for tasks such as upgrades, backups, and recovery. A CRD describes the input, while the controller implements the process.

</details>

### 71. A platform exposes database requests through a Kubernetes API. It should reject a request for an unsupported size before contacting the cloud provider. Where is the earliest consistent place to validate a fixed set of sizes?

- A. In a provider support runbook
- B. In a weekly job that reads completed provisioning results
- C. In the custom resource schema accepted by the API server
- D. In the portal's dropdown list only

<details><summary>Answer and explanation</summary>

**C**

A CRD schema can declare allowed values and reject an unsupported size before the object is stored. A portal dropdown does not constrain what other clients submit.

</details>

## Internal developer platforms and developer experience

### 72. An organization has a searchable developer portal, but provisioning still depends on several external tools and manual handoffs. Which change most directly improves access to platform capabilities?

- A. Move the portal to the same cluster as the provisioning tools
- B. Add separate links to each provider console and keep the manual handoffs
- C. Reorganize the portal navigation
- D. Expose self-service API actions and status in the portal

<details><summary>Answer and explanation</summary>

**D**

The portal helps users find the capability. Wiring it to the platform's self-service API lets them request it and track progress from that same entry point.

</details>

### 73. An on-call developer needs the owning team, runbook, and dependencies for a service they have never worked on. Which platform capability should provide this information?

- A. A registry of application container images
- B. A software catalog with ownership and relationship metadata
- C. A pipeline runner that retains the last successful build logs
- D. A dashboard of cluster CPU and memory utilization

<details><summary>Answer and explanation</summary>

**B**

A catalog can link a service to its owning team, dependencies, and operational documentation. An image registry mainly answers which artifacts are available.

</details>

### 74. Teams want both the developer portal and a CLI to discover the same supported services and request options. Which catalog design supports that need?

- A. A convention that derives supported services from names found in build logs
- B. A portal-only table maintained separately from a static list packaged with the CLI
- C. A shared catalog API that exposes structured capability and request metadata
- D. A dashboard that lists only which backends are currently online

<details><summary>Answer and explanation</summary>

**C**

A structured catalog API gives the portal and CLI one source for descriptions and supported options. Neither client needs to maintain its own list.

</details>

### 75. A developer portal's catalog lists many services with outdated owner information. Which operating practice best improves trust in the catalog?

- A. Infer ownership solely from who last logged in to the developer portal
- B. Hide fields without a known owner
- C. Sync validated metadata maintained by owning teams
- D. Republish the same catalog export more frequently without updating its source

<details><summary>Answer and explanation</summary>

**C**

Sync from metadata that teams own and validate it at ingestion. This keeps the catalog as closely aligned as possible with the source that teams update.

</details>

### 76. A portal pilot has many sign-ins, but few users finish their first deployment. What should the platform team do to improve adoption?

- A. Report the number of sign-ins as the sole measure of successful onboarding
- B. Find and fix the onboarding step where users abandon the flow
- C. Add more catalog entries before investigating the first-deployment flow
- D. Add portal sign-in to every team's mandatory weekly checklist

<details><summary>Answer and explanation</summary>

**B**

A sign-in measures access, while a first deployment measures progress through onboarding. Observe the failing step and use developer feedback to address that friction.

</details>

### 77. A platform team wants to use machine learning to flag unusual provisioning failure patterns. What is the most appropriate first use of its output?

- A. Surface candidates for investigation and measure false alerts
- B. Give the model write privileges to modify all failing environments as soon as it flags them
- C. Use the number of flagged anomalies as the sole measure of platform reliability
- D. Replace existing alerts before evaluating the model

<details><summary>Answer and explanation</summary>

**A**

Start by letting operators assess flagged cases. Comparing those cases with known outcomes measures false alerts before the model has a larger operational role.

</details>

### 78. A portal assistant drafts self-service configuration requests from developer input. How should the platform process those requests?

- A. Give the assistant one administrative identity to avoid per-user authorization
- B. Submit requests above a confidence threshold
- C. Validate only the portal form and allow the assistant to call the provider directly
- D. Let users review drafts and apply the standard API checks

<details><summary>Answer and explanation</summary>

**D**

Treat generated configuration as draft input. User review catches misunderstandings, and the regular API boundary applies authorization and policy checks before execution.

</details>

## Measuring platform outcomes

### 79. A platform team claims it has made onboarding faster. Which measure most directly tests that claim for product teams?

- A. The number of commits to platform documentation
- B. Time from onboarding start to first successful deployment
- C. The number of templates published by the platform team
- D. The number of unique visitors to the portal homepage

<details><summary>Answer and explanation</summary>

**B**

Time to first successful deployment measures the onboarding outcome itself. Compare similar groups using the same start and finish criteria.

</details>

### 80. Which DORA metric measures the elapsed time between committing a change and successfully deploying it to production?

- A. Change lead time
- B. Failed deployment recovery time
- C. Change fail rate
- D. Deployment frequency

<details><summary>Answer and explanation</summary>

**A**

Change lead time runs from committing a change to its successful production deployment. Failed deployment recovery time tracks recovery after a deployment fails.

</details>

### 81. A team made 20 production deployments last week. Four caused failures that required immediate rollback or a hotfix. What is the change fail rate for that week?

- A. 20%
- B. 4%
- C. 25%
- D. 16%

<details><summary>Answer and explanation</summary>

**A**

Four of 20 deployments required immediate intervention. Divide four by 20 to get 20%.

</details>

### 82. A deployment fails at 11:10 and service is restored at 11:35. Which metric records the 25-minute interval for this incident?

- A. Change lead time
- B. Deployment frequency
- C. Failed deployment recovery time
- D. Deployment rework rate

<details><summary>Answer and explanation</summary>

**C**

Service recovery took 25 minutes from the failed deployment. Deployment rework rate is a proportion of deployments, so it does not measure this interval.

</details>

### 83. A team made 40 production deployments. Six were unplanned deployments to resolve incidents already in production. Which measure and value describe those six deployments?

- A. Change fail rate of 6%
- B. Deployment rework rate of 6%
- C. Change fail rate of 15%
- D. Deployment rework rate of 15%

<details><summary>Answer and explanation</summary>

**D**

Deployment rework rate counts unplanned deployments performed in response to production incidents. Six of 40 is 15%. Change fail rate instead needs the number of deployments that themselves required immediate intervention.

</details>

### 84. Deployment frequency increased after a platform launch, but teams also changed their release policy at the same time. How should the platform team evaluate its contribution?

- A. Compare similar services and account for policy and adoption changes
- B. Use a company-wide average and disregard the release policy change
- C. Replace deployment frequency with portal sign-ins and infer the same impact
- D. Attribute the entire increase to the platform because it launched first

<details><summary>Answer and explanation</summary>

**A**

The release policy and the platform can both affect frequency. Comparing similar services and looking at when teams adopted the platform helps assess its contribution alongside the policy change.

</details>

### 85. A database self-service workflow cut requests to the platform help desk. Before claiming teams spend less effort obtaining a database, which additional evidence matters most?

- A. The number of fields in the new request form
- B. The number of help desk agents assigned to database tickets
- C. Completion times, success rates, and requester feedback
- D. The number of portal features launched in the quarter

<details><summary>Answer and explanation</summary>

**C**

Fewer tickets may mean the workflow improved, or that users gave up or moved to another path. Completion measures and feedback test whether teams actually obtain databases with less effort.

</details>

## References

- **Exam scope and format** · [Linux Foundation CNPA exam page](https://training.linuxfoundation.org/certification/certified-cloud-native-platform-engineering-associate-cnpa/), [CNCF CNPA curriculum](https://github.com/cncf/curriculum/blob/main/CNPA_Curriculum.pdf), [Multiple-choice exam instructions](https://docs.linuxfoundation.org/tc-docs/certification/important-instructions-mc)
- **Platform goals, capabilities, and maturity** · [CNCF Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/), [CNCF Platform Engineering Maturity Model](https://tag-app-delivery.cncf.io/whitepapers/platform-eng-maturity-model/)
- **Observability** · [OpenTelemetry signals](https://opentelemetry.io/docs/concepts/signals/), [Context propagation](https://opentelemetry.io/docs/concepts/context-propagation/), [Kubernetes Events](https://kubernetes.io/docs/reference/kubernetes-api/core/event-v1/)
- **Service communication and Kubernetes security** · [SPIFFE overview](https://spiffe.io/docs/latest/spiffe-about/overview/), [Kubernetes RBAC](https://kubernetes.io/docs/concepts/security/rbac-good-practices/), [NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/), [Admission control](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/), [Pod Security Admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/), [API auditing](https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/)
- **CI/CD, GitOps, and incident response** · [DORA continuous integration](https://dora.dev/capabilities/continuous-integration/), [DORA continuous delivery](https://dora.dev/capabilities/continuous-delivery/), [Image tags and digests](https://kubernetes.io/docs/concepts/containers/images/), [SLSA Provenance](https://slsa.dev/spec/v1.2/provenance), [OpenGitOps principles](https://opengitops.dev/#principles), [Google SRE incident response](https://sre.google/workbook/incident-response/)
- **Platform APIs and provisioning** · [Kubernetes controllers](https://kubernetes.io/docs/concepts/architecture/controller/), [Custom resources](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/), [Operator pattern](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/), [Finalizers](https://kubernetes.io/docs/concepts/overview/working-with-objects/finalizers/), [Crossplane composite resources](https://docs.crossplane.io/latest/composition/composite-resources/)
- **Developer experience and measurement** · [Backstage Software Catalog](https://backstage.io/docs/features/software-catalog/), [NIST AI Risk Management Framework Measure playbook](https://airc.nist.gov/airmf-resources/playbook/measure/), [DORA platform engineering](https://dora.dev/capabilities/platform-engineering/), [DORA software delivery performance metrics](https://dora.dev/guides/dora-metrics/)

## Answer key

<details><summary>Show the answer key</summary>

| No. | Answer | No. | Answer | No. | Answer | No. | Answer | No. | Answer |
|---|---|---|---|---|---|---|---|---|---|
| 1 | D | 18 | D | 35 | C | 52 | B | 69 | A |
| 2 | B | 19 | A | 36 | D | 53 | C | 70 | C |
| 3 | D | 20 | C | 37 | D | 54 | C | 71 | C |
| 4 | D | 21 | C | 38 | B | 55 | D | 72 | D |
| 5 | B | 22 | A | 39 | C | 56 | A | 73 | B |
| 6 | A | 23 | A | 40 | B | 57 | C | 74 | C |
| 7 | A | 24 | C | 41 | B | 58 | B | 75 | C |
| 8 | B | 25 | A | 42 | B | 59 | D | 76 | B |
| 9 | B | 26 | A | 43 | B | 60 | A | 77 | A |
| 10 | A | 27 | D | 44 | A | 61 | C | 78 | D |
| 11 | D | 28 | D | 45 | A | 62 | C | 79 | B |
| 12 | A | 29 | A | 46 | D | 63 | C | 80 | A |
| 13 | B | 30 | D | 47 | B | 64 | D | 81 | A |
| 14 | B | 31 | A | 48 | A | 65 | D | 82 | C |
| 15 | B | 32 | B | 49 | B | 66 | D | 83 | D |
| 16 | C | 33 | C | 50 | D | 67 | C | 84 | A |
| 17 | B | 34 | D | 51 | C | 68 | B | 85 | C |

</details>
