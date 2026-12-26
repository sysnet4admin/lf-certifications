# CGOA Practice Exam 02

[한국어](exam-02.ko.md)

> These are original, AI-assisted practice questions based on the public exam scope. This is an unofficial practice exam.
> This material follows the repository [LICENSE](../../../LICENSE).

This practice exam for the Certified GitOps Associate (CGOA) has 60 questions.
Choose the best answer to each question. Set aside 90 minutes and keep the answer key closed until you finish.
[Linux Foundation multiple-choice exam instructions](https://docs.linuxfoundation.org/tc-docs/certification/important-instructions-mc)

## Domains and weights

Question counts approximate the published domain weights.
[Linux Foundation CGOA exam page](https://training.linuxfoundation.org/certification/certified-gitops-associate-cgoa/)

| Domain | Official weight | Questions | Question numbers |
|---|---:|---:|---|
| GitOps Terminology | 20% | 12 | 1–12 |
| GitOps Principles | 30% | 18 | 13–30 |
| Related Practices | 16% | 10 | 31–40 |
| GitOps Patterns | 20% | 12 | 41–52 |
| Tooling | 14% | 8 | 53–60 |
| **Total** | **100%** | **60** | **1–60** |

## GitOps Terminology

### 1. A controller takes 18 seconds to compare state and apply changes. Which metric does that time represent?

- A. Reconciliation duration
- B. Recovery time
- C. Reconciliation interval
- D. Cache lifetime

<details><summary>Answer and explanation</summary>

**A**

This measures the elapsed time of one reconciliation. Time spent waiting for the next cycle is excluded.

</details>

### 2. A system measures errors, reduces exposure and measures again. What has it established?

- A. Change approval
- B. Deployment queue
- C. Commit history
- D. Feedback loop

<details><summary>Answer and explanation</summary>

**D**

Measurements influence subsequent control actions. Recording errors alone would leave exposure unchanged.

</details>

### 3. What compares stored declarations with the running environment and requests changes?

- A. Build server
- B. State store
- C. Reconciler
- D. Notification service

<details><summary>Answer and explanation</summary>

**C**

The reconciler acts on observations to reduce differences. The state store supplies the declaration and the target API receives the change.

</details>

### 4. Two controllers repeatedly overwrite a value with two and six in turn. What behavior results?

- A. Pruning
- B. Divergence
- C. Oscillation
- D. Version pinning

<details><summary>Answer and explanation</summary>

**C**

Conflicting targets keep the value alternating. Each controller treats the other’s change as drift and restores its own target.

</details>

### 5. Service is healthy but the running image differs from the declaration. Which indicator directly reflects this discrepancy?

- A. Sync status
- B. Approval status
- C. Application health
- D. Build status

<details><summary>Answer and explanation</summary>

**A**

Sync status tracks agreement between desired and live configuration. A working service can still run a different image from the one declared.

</details>

### 6. An installer applies the declarations once and then exits. How should the team classify this behavior?

- A. Manual synchronization
- B. Continuous integration
- C. Static analysis
- D. One-time application

<details><summary>Answer and explanation</summary>

**D**

No process remains to check later changes. If a resource is later deleted, this process will not recreate it.

</details>

### 7. After applying v7 the agent tried v8 unsuccessfully. The source now targets v9. What is v8?

- A. Last attempted revision
- B. Last successfully applied revision
- C. Observation timestamp
- D. Build number

<details><summary>Answer and explanation</summary>

**A**

An attempt is recorded independently of success. The last successful revision is v7 and the current target is v9.

</details>

### 8. A team needs to pause reconciliation for one application during maintenance while keeping its management configuration. Which capability should it use?

- A. Self-healing
- B. Pruning
- C. Suspension
- D. Retry

<details><summary>Answer and explanation</summary>

**C**

Processing stops while the management relationship remains. Reconciliation can resume with the existing configuration after maintenance.

</details>

### 9. An agent recreates a deleted managed queue from its declaration. Which process is this?

- A. Reconciliation
- B. Rendering
- C. Bootstrapping
- D. Promotion

<details><summary>Answer and explanation</summary>

**A**

Restoring the missing resource brings actual state toward the target. The declaration still calls for the queue, so its absence requires creation.

</details>

### 10. Where should you query collected failure counters to calculate the reconciliation failure rate over the last hour?

- A. Metrics backend
- B. CI runner
- C. Container registry
- D. Target API

<details><summary>Answer and explanation</summary>

**A**

Time series support rate calculations over a window. For example, divide failures by all attempts within the same hour to obtain the failure fraction.

</details>

### 11. What does a routing table read directly from a device after a change represent?

- A. Reconciliation interval
- B. Rollback
- C. Actual state
- D. State drift

<details><summary>Answer and explanation</summary>

**C**

The device reports what is currently in effect. Checking those routes against intent also requires the stored declaration.

</details>

### 12. How would you classify “Each region should have two read replicas”?

- A. Imperative procedure
- B. Change history
- C. Declarative description
- D. Observation

<details><summary>Answer and explanation</summary>

**C**

It specifies the required end condition. The implementation can use current counts to decide which replicas to create.

</details>

## GitOps Principles

### 13. Which action can remove earlier commits from branch history and complicate audits?

- A. Edit only the live environment
- B. Add a corrective commit
- C. Force-rewrite shared history
- D. Edit only a local working copy

<details><summary>Answer and explanation</summary>

**C**

A forced update can make earlier commits unreachable from the branch. A corrective commit leaves both the original change and its correction in branch history.

</details>

### 14. A firewall stores rules as an ordered list of unnamed entries. Each retry adds another identical rule. Which implementation explains this?

- A. Generate a new name each time
- B. Repeated input preserves the result
- C. Append an entry on every run
- D. Retry errors immediately forever

<details><summary>Answer and explanation</summary>

**C**

Unconditional appends duplicate existing entries. Skipping an existing rule keeps the result stable across retries.

</details>

### 15. Which reference lets a publisher change the target by moving an alias without a new commit?

- A. Always pull the image
- B. Pin the image digest
- C. Prefer the local cache
- D. Track the latest tag

<details><summary>Answer and explanation</summary>

**D**

A movable tag can point to another image. The next pull may retrieve different content even though Git still contains the same string.

</details>

### 16. A webhook provider preserves the event ID on redelivery. What should the receiver measure per ID to identify duplicate deliveries?

- A. Compare live and desired state
- B. Count notifications
- C. Compare branch names
- D. Rebuild the image every time

<details><summary>Answer and explanation</summary>

**B**

Multiple deliveries of one ID indicate duplication. A total count cannot distinguish separate changes from repeated delivery of one message.

</details>

### 17. Which action makes a new container artifact available without changing the cluster?

- A. CI applies to the target API
- B. Build server publishes an image
- C. Operator copies declaration files
- D. Agent fetches from the source

<details><summary>Answer and explanation</summary>

**B**

Publication alone leaves the desired image reference unchanged. As long as production pins the old digest, publishing another image leaves the target unchanged.

</details>

### 18. A GitOps controller successfully fetched the current configuration. Its cleanup pass also deleted resources independently managed by another team. What most directly explains this?

- A. Clean up without ownership boundaries
- B. Verify explicit removal intent
- C. Block all deletion permanently
- D. Delete everything on fetch failure

<details><summary>Answer and explanation</summary>

**A**

Cleanup must be scoped to owned resources. Absence from one team’s declaration does not authorize deleting another team’s resources.

</details>

### 19. An agent automatically reads and applies declarations at boot but never observes again. Which principle is missing?

- A. Pulled automatically
- B. Continuously reconciled
- C. Declarative
- D. Versioned and immutable

<details><summary>Answer and explanation</summary>

**B**

Fetching declarations at startup satisfies automatic retrieval. Continuous reconciliation also requires observing live state after startup to detect and correct drift.

</details>

### 20. Which change leaves the conflict active while hiding warnings from operators?

- A. Disable autoscaling
- B. Separate field ownership
- C. Disable status alerts
- D. Increase reconciliation frequency

<details><summary>Answer and explanation</summary>

**C**

Silencing alerts changes only what operators see. Resolving the conflict requires deciding which controller owns the field.

</details>

### 21. Starting at three, which instruction produces four on the first execution and five on the second without relying on history?

- A. Maintain four replicas
- B. Replay the last scale command
- C. Log the current count
- D. Add one replica

<details><summary>Answer and explanation</summary>

**D**

A relative increment adds to each new value. With an absolute target of four, the second run would find the target satisfied.

</details>

### 22. Webhook notifications arrive out of order. How should the agent avoid applying a stale target?

- A. Apply the event payload verbatim
- B. Fetch current declarations again
- C. Replay previous events in reverse
- D. Stop reconciliation permanently

<details><summary>Answer and explanation</summary>

**B**

Events trigger retrieval while the source defines the current target. Applying a late, older event could roll the environment back.

</details>

### 23. Remote base template changes alter output for the same commit. What addresses this?

- A. Pin external dependencies
- B. Inject current time on every render
- C. Generate fresh randomness per build
- D. Use the default branch tip

<details><summary>Answer and explanation</summary>

**A**

The input template also needs an immutable revision. Tracking a remote branch allows the remote input to change even when the local commit is pinned.

</details>

### 24. How can a team detect unauthorized live edits without new commits?

- A. Periodic live checks
- B. Create a release tag
- C. Wait only for commit notifications
- D. Build-time syntax validation

<details><summary>Answer and explanation</summary>

**A**

Reading the environment again exposes drift. Editing a live value directly generates no Git commit notification.

</details>

### 25. What identifies the approved source snapshot after the branch advances?

- A. Record the approved commit ID
- B. Retain only the latest log
- C. Count successes only
- D. Record only the branch name

<details><summary>Answer and explanation</summary>

**A**

A retained commit can be located by its unique ID. A branch name alone may resolve to a different commit after the next merge.

</details>

### 26. Which permission does CI need to upload its build to a registry?

- A. Administer the organization
- B. Rewrite source history
- C. Read declarations
- D. Publish images

<details><summary>Answer and explanation</summary>

**D**

Publishing needs write access to the image repository. This step needs no permission to deploy the image into a cluster.

</details>

### 27. The dashboard shows the new revision as deployed despite a denied write. Which bookkeeping error explains this?

- A. Record the new revision as applied
- B. Treat as an empty declaration
- C. Report last success and error
- D. Delete all managed resources

<details><summary>Answer and explanation</summary>

**A**

Successful retrieval and successful application need separate records. A denied write should leave the last successful revision intact and mark the attempt as failed.

</details>

### 28. A write response was lost and the outcome is unknown. What should precede a potentially duplicate action?

- A. Skip writes when equal
- B. Back off and retry on failure
- C. Read live state again
- D. Recreate resources on every pass

<details><summary>Answer and explanation</summary>

**C**

Observation can reveal whether the write already succeeded. The server may have processed the request before the response was lost.

</details>

### 29. Declarations under one release number can be replaced without history. Which principle fails?

- A. Declarative
- B. Versioned and immutable
- C. Pulled automatically
- D. Continuously reconciled

<details><summary>Answer and explanation</summary>

**B**

The same version could return different content. Reproducing a release requires retaining the old content and assigning changed content a new version.

</details>

### 30. How should a bad image change be reversed with automatic sync still enabled?

- A. Clear the status cache
- B. Delete deployment history
- C. Roll back only the target
- D. Restore declarations in a new commit

<details><summary>Answer and explanation</summary>

**D**

Restoring the source keeps the earlier image desired on subsequent passes. A live-only edit can be undone by the next automatic sync.

</details>

## Related Practices

### 31. What connects an image to its source and build process?

- A. Service latency
- B. Application result record
- C. Build provenance
- D. Change review record

<details><summary>Answer and explanation</summary>

**C**

Provenance links inputs to build outputs. Approval records alone do not establish which inputs the build used.

</details>

### 32. A build is referenced in approved declarations. What applies the change to the target API in a pull model?

- A. Code reviewer
- B. CI runner
- C. Image registry
- D. GitOps reconciler

<details><summary>Answer and explanation</summary>

**D**

The agent retrieves approved state and reconciles the target. CI can hand off the build without accessing the target itself.

</details>

### 33. A developer stores a string in a Kubernetes Secret without encrypting it first. How does the Kubernetes API represent that value in the JSON response’s `data` field?

- A. Base64 encoding alone
- B. Encrypted values with separate keys
- C. Plaintext storage
- D. Hide the filename

<details><summary>Answer and explanation</summary>

**A**

The JSON `data` value is Base64-encoded. Anyone who can read a committed copy can decode it without a key. Encryption at rest in the cluster is a separate configuration choice.

</details>

### 34. How can build tools be removed from the production promotion stage?

- A. Delete test results
- B. Rebuild per environment
- C. Edit source in production
- D. Reuse the same artifact

<details><summary>Answer and explanation</summary>

**D**

Referencing a published output avoids recompilation. Rebuilding could introduce different dependencies from those used in testing.

</details>

### 35. How can a memory spike occurring only after deployment be detected?

- A. Pre-merge policy check
- B. Runtime monitoring
- C. Admission control
- D. Source compilation

<details><summary>Answer and explanation</summary>

**B**

Measurements from running processes are required. Pre-merge checks cannot directly measure memory use under live production traffic.

</details>

### 36. Developers put deployment steps in a ticket and operators retype them. What process remains?

- A. Shared operational responsibility
- B. Manual handoff
- C. Automated security checks
- D. Batching changes

<details><summary>Answer and explanation</summary>

**B**

Passing work between teams still requires human execution. Automating ticket creation still leaves an operator responsible for executing the steps.

</details>

### 37. Which CI action violates a design reserving target deployment access for the agent?

- A. Have CI patch a Deployment through the production API
- B. Open a PR with the tested image reference
- C. Overwrite only a mutable tag
- D. Skip testing

<details><summary>Answer and explanation</summary>

**A**

Patching a production Deployment requires write access to that resource. Read-only API calls and opening a pull request in Git do not require this permission.

</details>

### 38. Every passing change goes to production automatically without further approval. What is the most specific term?

- A. Continuous integration
- B. Disaster recovery
- C. Continuous delivery
- D. Continuous deployment

<details><summary>Answer and explanation</summary>

**D**

Automation extends through production deployment. A final manual production gate would instead be consistent with continuous delivery.

</details>

### 39. App logging levels and timeouts are reviewed as files. Which practice most directly describes this?

- A. Progressive delivery
- B. Infrastructure as Code
- C. Continuous integration
- D. Configuration as Code

<details><summary>Answer and explanation</summary>

**D**

Application settings follow a code review workflow. The files specify values read by the application, while infrastructure definitions describe resources such as networks.

</details>

### 40. Declarative IaC runs once per merge. What should be added to repair later manual changes?

- A. Continuous observation and correction
- B. Code formatting
- C. Parallel testing
- D. Standardized branch names

<details><summary>Answer and explanation</summary>

**A**

Infrastructure must be checked against intent after application. Drift between merges must be repairable even if no further merge occurs.

</details>

## GitOps Patterns

### 41. Two versions cannot share a volume. All old processes stop before the new ones start. Which strategy fits?

- A. Recreate deployment
- B. Traffic mirroring
- C. Image promotion
- D. Feature flag

<details><summary>Answer and explanation</summary>

**A**

Avoiding overlap can introduce downtime. A rolling update can overlap versions and violate the volume constraint.

</details>

### 42. How can custom resources wait until their CRD is usable?

- A. Wait a fixed duration only
- B. Check prerequisite readiness
- C. Delete all resources together
- D. Sort filenames only

<details><summary>Answer and explanation</summary>

**B**

The API server may need time to serve a new resource type after the CRD is submitted. Wait for the CRD’s `Established` condition to become `True` before creating resources of that type.

</details>

### 43. Executables and images were produced from source. Which step is this?

- A. Release
- B. Deployment
- C. Build
- D. Code review

<details><summary>Answer and explanation</summary>

**C**

Source is transformed into deployable artifacts. Installing the resulting artifact in a target environment is a deployment step.

</details>

### 44. A migration deleted rows from a database. What should the team do if the only remaining copy of those rows is in a backup?

- A. Restore a data backup
- B. Drop existing columns immediately
- C. Backward-compatible schema expansion
- D. Switch only traffic to the old version

<details><summary>Answer and explanation</summary>

**A**

Reverting code does not recover lost rows. Switching traffic back leaves both versions reading the same incomplete database.

</details>

### 45. How can dev and prod paths be reviewed in one PR on the same branch?

- A. Per-environment branches
- B. One shared file only
- C. Per-environment repositories
- D. Per-environment directories

<details><summary>Answer and explanation</summary>

**D**

Distinct paths separate environment targets. Editing both paths on one branch allows a single review to cover both environments.

</details>

### 46. A canary is configured to advance automatically from 5% to 10% traffic. The observation window at 5% has ended and all promotion criteria, including request count and error rate, have passed. What should happen next?

- A. Hold for more samples
- B. Advance exposure
- C. Halt expansion and return to stable
- D. Remove checks

<details><summary>Answer and explanation</summary>

**B**

The configured next step routes 10% of requests to the new version because all checks passed. Traffic increments and observation windows depend on the team’s rollout policy.

</details>

### 47. One management cluster directly reconciles several remote APIs. Which architecture is this?

- A. In-cluster reconciler
- B. Manual file transfer
- C. External central reconciler
- D. Direct CI deployment

<details><summary>Answer and explanation</summary>

**C**

A shared control point operates outside the targets. This design requires network access from the management cluster to each remote API.

</details>

### 48. With one percent candidate traffic, what best reveals a regression masked by aggregate averages?

- A. Agent restart count
- B. Commit count
- C. Error rate by version
- D. Total requests only

<details><summary>Answer and explanation</summary>

**C**

Compare failure proportions separately for stable and candidate. Healthy traffic in the other 99 percent can mask a high candidate error rate.

</details>

### 49. Rotating one admin token stopped writes across every cluster. Which design explains this?

- A. Unauthenticated access
- B. One global administrator account
- C. Least privilege per target
- D. Shared read-only account

<details><summary>Answer and explanation</summary>

**B**

Every target depends on the same identity. Separate target credentials limit the impact of rotating one token.

</details>

### 50. Two complete environments exist and routing switches to the new one at once. Which strategy is this?

- A. Recreate
- B. Blue-green
- C. Rolling update
- D. Canary

<details><summary>Answer and explanation</summary>

**B**

Keeping the old environment enables a quick traffic switch back. A canary starts with a fraction of requests and adjusts exposure based on results.

</details>

### 51. A cluster blocks inbound connections. An agent inside the cluster checks the repository at regular intervals. Which mechanism does it use?

- A. Manual refresh
- B. Webhook-triggered fetch
- C. Direct manifest push from CI
- D. Periodic polling

<details><summary>Answer and explanation</summary>

**D**

The agent initiates outbound checks on a schedule. It can discover new revisions even when inbound webhooks are blocked.

</details>

### 52. A shared security change requires editing 40 identical files separately. What layout explains this?

- A. Edit the shared base directly
- B. Full copies per environment
- C. Common base with environment overlays
- D. Manual production-only patch

<details><summary>Answer and explanation</summary>

**B**

Independent copies do not inherit updates. Extracting shared settings into a base leaves only local differences in each environment.

</details>

## Tooling

### 53. Where are default Helm chart inputs normally stored?

- A. `templates/`
- B. kustomization.yaml
- C. values.yaml
- D. Chart.yaml

<details><summary>Answer and explanation</summary>

**C**

Environment values can override the chart defaults at install time. Chart.yaml holds metadata such as chart name and version.

</details>

### 54. How can a PR show changes to generated Kubernetes objects after chart values change?

- A. Check source read credentials
- B. Compare rendered manifests
- C. Check notification routing
- D. Check target write permissions

<details><summary>Answer and explanation</summary>

**B**

Rendering exposes the final spec differences. A one-line value change can affect several objects when multiple templates consume it.

</details>

### 55. A team wants to estimate the 95th percentile of reconciliation duration. Where should it store the histogram data?

- A. OCI artifact registry
- B. Metrics store
- C. Ephemeral working directory
- D. Chat channel

<details><summary>Answer and explanation</summary>

**B**

Stored time series enable distribution analysis over time windows. For example, observations over the last hour can estimate the 95th percentile of reconciliation time.

</details>

### 56. Which metric shows whether reconciliation work is accumulating in the queue?

- A. Successful build count
- B. Pending work count
- C. Failed revision and error reason
- D. Last successful reconciliation time

<details><summary>Answer and explanation</summary>

**B**

A rising pending count reveals backlog. The queue grows when work arrives faster than the controller processes it.

</details>

### 57. Which Argo CD automated sync option removes a managed object deleted from Git while others remain?

- A. targetRevision
- B. selfHeal
- C. allowEmpty
- D. prune

<details><summary>Answer and explanation</summary>

**D**

Pruning cleans up previously managed objects missing from the target. Self-healing handles changes made directly in the live environment.

</details>

### 58. Which Flux resource declaratively manages Helm release installation and upgrades?

- A. Kustomization
- B. GitRepository
- C. HelmRelease
- D. Receiver

<details><summary>Answer and explanation</summary>

**C**

The helm-controller reconciles HelmRelease specifications. When the chart or values change, the controller evaluates the installed release and performs the required upgrade.

</details>

### 59. Which tool generates manifests from charts and values files?

- A. Prometheus
- B. Kustomize
- C. Git
- D. Helm

<details><summary>Answer and explanation</summary>

**D**

Helm renders chart templates with supplied values. Kustomize builds on existing manifests through patches and transformations.

</details>

### 60. Which Argo CD Application source field changes the Git repository address?

- A. targetRevision
- B. destination.namespace
- C. path
- D. repoURL

<details><summary>Answer and explanation</summary>

**D**

repoURL identifies the source location. A directory change within the same repository would require editing path.

</details>

## References

- [OpenGitOps](https://opengitops.dev/)
- [Argo CD Automated Sync Policy](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)
- [Flux GitOps Toolkit](https://fluxcd.io/flux/components/)

- **1–12**, [OpenGitOps Glossary](https://github.com/open-gitops/documents/blob/main/GLOSSARY.md), [Kubernetes Controllers](https://kubernetes.io/docs/concepts/architecture/controller/), [Flux Metrics](https://fluxcd.io/flux/monitoring/metrics/)
- **13–30**, [GitHub Protected Branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches), [GitHub Webhook Delivery](https://docs.github.com/en/webhooks/using-webhooks/best-practices-for-using-webhooks), [git revert](https://git-scm.com/docs/git-revert)
- **31–40**, [SLSA Build Provenance](https://slsa.dev/spec/v1.2/build-provenance), [Kubernetes Secret Management](https://kubernetes.io/docs/concepts/security/secrets-good-practices/), [Continuous Integration](https://aws.amazon.com/devops/continuous-integration/), [Continuous Delivery](https://aws.amazon.com/devops/continuous-delivery/)
- **41–52**, [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/), [Kubernetes CRDs](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/), [Argo Rollouts Analysis](https://argo-rollouts.readthedocs.io/en/stable/features/analysis/), [Argo Rollouts Blue-Green](https://argo-rollouts.readthedocs.io/en/stable/features/bluegreen/)
- **53–60**, [Helm Charts](https://helm.sh/docs/topics/charts/), [Prometheus Histograms](https://prometheus.io/docs/practices/histograms/), [Flux HelmRelease](https://fluxcd.io/flux/components/helm/helmreleases/), [Argo CD Application Specification](https://argo-cd.readthedocs.io/en/stable/user-guide/application-specification/)

## Answer key

<details><summary>Show the answer key</summary>

| No. | Answer | No. | Answer | No. | Answer | No. | Answer | No. | Answer |
|---|---|---|---|---|---|---|---|---|---|
| 1 | A | 13 | C | 25 | A | 37 | A | 49 | B |
| 2 | D | 14 | C | 26 | D | 38 | D | 50 | B |
| 3 | C | 15 | D | 27 | A | 39 | D | 51 | D |
| 4 | C | 16 | B | 28 | C | 40 | A | 52 | B |
| 5 | A | 17 | B | 29 | B | 41 | A | 53 | C |
| 6 | D | 18 | A | 30 | D | 42 | B | 54 | B |
| 7 | A | 19 | B | 31 | C | 43 | C | 55 | B |
| 8 | C | 20 | C | 32 | D | 44 | A | 56 | B |
| 9 | A | 21 | D | 33 | A | 45 | D | 57 | D |
| 10 | A | 22 | B | 34 | D | 46 | B | 58 | C |
| 11 | C | 23 | A | 35 | B | 47 | C | 59 | D |
| 12 | C | 24 | A | 36 | B | 48 | C | 60 | D |

</details>
