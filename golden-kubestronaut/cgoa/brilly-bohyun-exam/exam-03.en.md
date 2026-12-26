# CGOA Practice Exam 03

[한국어](exam-03.ko.md)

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

### 1. The production branch points to v12, but the latest revision the agent has read is v11. What does v12 represent?

- A. Observation timestamp
- B. Build number
- C. Last attempted revision
- D. Desired revision

<details><summary>Answer and explanation</summary>

**D**

The tracked source defines the new target. The agent’s v11 record shows that it has yet to retrieve the new target.

</details>

### 2. An operator changes a service port outside Git. What is the resulting discrepancy called?

- A. Actual state
- B. Reconciliation interval
- C. Desired state
- D. State drift

<details><summary>Answer and explanation</summary>

**D**

Drift is the mismatch between declared and live ports. Reconciliation detects this difference and works to restore the declared port.

</details>

### 3. Differences appear automatically but application requires an operator click. How are changes applied?

- A. Continuous integration
- B. Manual synchronization
- C. Static analysis
- D. Continuous reconciliation

<details><summary>Answer and explanation</summary>

**B**

Comparison is automatic while a person initiates synchronization. The difference can persist until the operator starts the operation.

</details>

### 4. Repository DNS lookup fails from the agent. What should be checked first to retrieve the latest target?

- A. Sync status
- B. Source availability
- C. Application health
- D. Build status

<details><summary>Answer and explanation</summary>

**B**

Without source connectivity the agent cannot read new revisions. A DNS failure prevents the agent from reaching authentication or comparison.

</details>

### 5. Which feature removes managed resources from the environment when their declarations disappear?

- A. Packaging
- B. Suspension
- C. Pruning
- D. Retry

<details><summary>Answer and explanation</summary>

**C**

With pruning enabled, a controller can delete previously managed resources missing from the latest manifests. Self-healing can recreate a resource that remains declared but has disappeared from the cluster.

</details>

### 6. A service was restored 12 minutes after it failed. Which metric does this interval represent?

- A. Reconciliation duration
- B. Recovery time
- C. Cache lifetime
- D. Reconciliation interval

<details><summary>Answer and explanation</summary>

**B**

The measurement spans the service disruption. The interval can span several attempts and the waits between them.

</details>

### 7. Specs are in Git and nodes cannot fetch image layers. Which system serves those layers?

- A. CI runner
- B. Metrics backend
- C. Target API
- D. Container registry

<details><summary>Answer and explanation</summary>

**D**

Image references and image content can be stored separately. A readable Git manifest does not guarantee node access to the registry.

</details>

### 8. A controller increases the replica count from seven to nine and then eleven while the target remains five. Which term describes the growing gap?

- A. Divergence
- B. Convergence
- C. Version pinning
- D. Pruning

<details><summary>Answer and explanation</summary>

**A**

The error grows with each iteration. The gap from the target grows from two to four to six.

</details>

### 9. How would you classify “Drain the node, install the package, then reboot”?

- A. Observation
- B. Change history
- C. Imperative procedure
- D. Declarative description

<details><summary>Answer and explanation</summary>

**C**

It prescribes an ordered sequence of actions. A declarative specification would describe a condition such as the required installed package version.

</details>

### 10. What structure uses observed deployment results to decide the next action?

- A. Commit history
- B. Change approval
- C. Feedback loop
- D. Build cache

<details><summary>Answer and explanation</summary>

**C**

The outcome of an action feeds into the next decision. For example, rising errors can trigger a rollout pause followed by another measurement.

</details>

### 11. What role do firewalls and routers play when a controller manages their configuration?

- A. State store
- B. Managed system
- C. Notification service
- D. Build server

<details><summary>Answer and explanation</summary>

**B**

The resources receiving configuration changes form the managed system. The store holds the required configuration and the controller updates the devices.

</details>

### 12. A defect prompts a team to target the previous working configuration again. What is this response called?

- A. Rendering
- B. Rollback
- C. Promotion
- D. Reconciliation

<details><summary>Answer and explanation</summary>

**B**

The team is restoring service with an earlier revision. A new commit restoring the earlier configuration also preserves the history of the faulty change.

</details>

## GitOps Principles

### 13. The deployment record says only main and cannot identify the files used. What went wrong?

- A. Retain only the latest log
- B. Record the approved commit ID
- C. Count successes only
- D. Record only the branch name

<details><summary>Answer and explanation</summary>

**D**

A branch name may point to different commits over time. Recording the deployed commit ID permits later retrieval of that snapshot.

</details>

### 14. An audit requires retrieving last month’s exact declaration by its original identifier. Which principle supports this?

- A. Pulled automatically
- B. Continuously reconciled
- C. Versioned and immutable
- D. Declarative

<details><summary>Answer and explanation</summary>

**C**

Historical content must remain unchanged and available. If content can be overwritten under the same identifier, a later audit may retrieve different data.

</details>

### 15. Approved removals are repeatedly ignored while creates and updates work. Which policy explains this?

- A. Clean up without ownership boundaries
- B. Verify explicit removal intent
- C. Block all deletion permanently
- D. Delete everything on fetch failure

<details><summary>Answer and explanation</summary>

**C**

A blanket deletion ban prevents intentional removals too. Objects removed from the declaration consequently remain in the environment.

</details>

### 16. A missed webhook delayed deployment until the next commit. Which design explains the delay?

- A. Periodic live checks
- B. Wait only for commit notifications
- C. Build-time syntax validation
- D. Create a release tag

<details><summary>Answer and explanation</summary>

**B**

No independent check compensated for the lost signal. Periodic checks provide a chance to discover the change after a missed event.

</details>

### 17. An agent deployed an unapproved specification after receiving a notification without checking the source. How did the agent most likely handle the notification?

- A. Fetch current declarations again
- B. Stop reconciliation permanently
- C. Apply the event payload verbatim
- D. Replay previous events in reverse

<details><summary>Answer and explanation</summary>

**C**

Direct application can introduce content inconsistent with the source. Fetching the current source on notification avoids relying on a delayed event.

</details>

### 18. How should one permanently correct a bad setting while preserving approval history?

- A. Add a corrective commit
- B. Edit only a local working copy
- C. Force-rewrite shared history
- D. Edit only the live environment

<details><summary>Answer and explanation</summary>

**A**

A new commit records the correction alongside the original change. A live-only correction could be undone on the next reconciliation.

</details>

### 19. A queue API uses the name as its identifier and updates an existing queue for the same name. Each reconciliation creates a differently named queue despite unchanged settings. Which implementation is most likely responsible?

- A. Retry errors immediately forever
- B. Repeated input preserves the result
- C. Append an entry on every run
- D. Generate a new name each time

<details><summary>Answer and explanation</summary>

**D**

Changing identity prevents matching the existing queue. A stable queue identity lets retries find the object already created.

</details>

### 20. The source contains only ordered shell commands. Which principle is most directly violated?

- A. Continuously reconciled
- B. Declarative
- C. Versioned and immutable
- D. Pulled automatically

<details><summary>Answer and explanation</summary>

**B**

Commands alone leave no explicit end state to compare. An ordered script still needs a separate condition for deciding when the target has been reached.

</details>

### 21. Only an annotation timestamp changes on each minute’s render. What explains this?

- A. Use the default branch tip
- B. Pin external dependencies
- C. Inject current time on every render
- D. Generate fresh randomness per build

<details><summary>Answer and explanation</summary>

**C**

The clock acts as an unversioned input. A fresh timestamp creates a diff on every render of the same commit.

</details>

### 22. How can a reconciler reduce unnecessary API mutations once the target is met?

- A. Skip writes when equal
- B. Back off and retry on failure
- C. Read live state again
- D. Recreate resources on every pass

<details><summary>Answer and explanation</summary>

**A**

Equal states require no mutation. Observation must continue so later drift is detected even when writes are skipped.

</details>

### 23. Two nodes use the same image tag. After the tag moves, replacement pods run different cached images without either node consulting the registry. Which policy explains this behavior?

- A. Pin the image digest
- B. Prefer the local cache
- C. Always pull the image
- D. Track the latest tag

<details><summary>Answer and explanation</summary>

**B**

With `IfNotPresent`, a node uses its local image if available. Nodes that cached a mutable tag at different times may run different versions. Pinning a digest identifies the same content.

</details>

### 24. After submitting a write, how should an agent verify the intended configuration took effect?

- A. Rebuild the image every time
- B. Count notifications
- C. Compare live and desired state
- D. Compare branch names

<details><summary>Answer and explanation</summary>

**C**

Acceptance of a request still requires observation of the outcome. Reading the affected fields back and comparing them with intent verifies the result.

</details>

### 25. How can autoscaling continue without GitOps fighting the scaler over replica count?

- A. Increase reconciliation frequency
- B. Separate field ownership
- C. Disable autoscaling
- D. Disable status alerts

<details><summary>Answer and explanation</summary>

**B**

Let the scaler own replica count and manage the remaining fields separately. Competing writes can undo an increase requested by the autoscaler under load.

</details>

### 26. A reconciler reinstalls the faulty version just after recovery. What most likely happened?

- A. Roll back only the target
- B. Restore declarations in a new commit
- C. Clear the status cache
- D. Delete deployment history

<details><summary>Answer and explanation</summary>

**A**

A live-only rollback leaves the faulty revision desired. Keeping the previous release requires reverting the tracked image reference as well.

</details>

### 27. Which capability should a protected branch restrict to prevent replacing shared commits with a different history?

- A. Read declarations
- B. Administer the organization
- C. Publish images
- D. Rewrite source history

<details><summary>Answer and explanation</summary>

**D**

Force pushes can replace the existing branch history. A corrective commit can reverse a change while retaining earlier commits.

</details>

### 28. Which action directly implements automatic pulling of desired state?

- A. Build server publishes an image
- B. CI applies to the target API
- C. Operator copies declaration files
- D. Agent fetches from the source

<details><summary>Answer and explanation</summary>

**D**

The agent initiates retrieval of the declarations. Image publication alone provides no evidence that an agent pulls desired declarations.

</details>

### 29. Which action only observes without setting a target or requesting a change?

- A. Replay the last scale command
- B. Maintain four replicas
- C. Add one replica
- D. Log the current count

<details><summary>Answer and explanation</summary>

**D**

Logging the replica count captures the state at the time of observation. Setting a target or adding a replica goes beyond observation.

</details>

### 30. Source authentication failed. How can operators recognize stale status?

- A. Delete all managed resources
- B. Record the new revision as applied
- C. Report last success and error
- D. Treat as an empty declaration

<details><summary>Answer and explanation</summary>

**C**

The previous success time gives context to the current failure. Displaying only the last successful revision can conceal a failure to retrieve recent changes.

</details>

## Related Practices

### 31. Which record should the team check first to determine whether an approved change was applied to the cluster?

- A. Service latency
- B. Change review record
- C. Build provenance
- D. Application result record

<details><summary>Answer and explanation</summary>

**D**

Check reconciliation outcome and revision separately from merge history. Permission or network failures can still prevent an approved change from being applied.

</details>

### 32. Which setup lets only authorized agents decrypt protected repository values?

- A. Plaintext storage
- B. Base64 encoding alone
- C. Encrypted values with separate keys
- D. Hide the filename

<details><summary>Answer and explanation</summary>

**C**

Key access can be scoped to agent identities. Identical access to ciphertext and its key would let repository readers recover the value.

</details>

### 33. Developers and operators share on-call duties and incident reviews. Which DevOps practice is this?

- A. Shared operational responsibility
- B. Manual handoff
- C. Batching changes
- D. Automated security checks

<details><summary>Answer and explanation</summary>

**A**

Both teams own service outcomes. Developers involved in incidents can use production findings to guide later code changes.

</details>

### 34. How can production receive the exact binary tested in staging?

- A. Reuse the same artifact
- B. Edit source in production
- C. Rebuild per environment
- D. Delete test results

<details><summary>Answer and explanation</summary>

**A**

Separate environment settings and promote the same digest. Rebuilding the same commit with different tools or dependencies can change the binary.

</details>

### 35. What retains built image layers and serves them to nodes?

- A. CI runner
- B. Image registry
- C. Code reviewer
- D. GitOps reconciler

<details><summary>Answer and explanation</summary>

**B**

Nodes retrieve images by the references in the spec. The build runner creates the image and the registry keeps it available for later pulls.

</details>

### 36. An image was replaced with no reference diff in Git. Which publication method explains this?

- A. Open a PR with the tested image reference
- B. Call the production API directly
- C. Overwrite only a mutable tag
- D. Skip testing

<details><summary>Answer and explanation</summary>

**C**

The underlying content changed under the same tag string. Pinning the digest produces a Git diff when the team selects new content.

</details>

### 37. How can authors see disallowed image sources directly in a PR?

- A. Pre-merge policy check
- B. Runtime monitoring
- C. Source compilation
- D. Admission control

<details><summary>Answer and explanation</summary>

**A**

Policy feedback reaches authors during review. Checking only at the target API may delay feedback until after the merge.

</details>

### 38. A nightly job compares the infrastructure with the approved configuration and emails a list of required changes. What should the team add to restore the approved state automatically?

- A. Code formatting
- B. Continuous observation and correction
- C. Parallel testing
- D. Standardized branch names

<details><summary>Answer and explanation</summary>

**B**

Detected differences require corrective action and verification. An emailed plan leaves the difference in place until someone acts on it.

</details>

### 39. Versioned definitions automate network and VM provisioning. Which practice is this?

- A. Infrastructure as Code
- B. Progressive delivery
- C. Continuous integration
- D. Configuration as Code

<details><summary>Answer and explanation</summary>

**A**

Code specifies infrastructure provisioning and updates. Configuration as Code more directly describes application settings such as log levels or timeouts.

</details>

### 40. A system only builds and unit-tests each merge. Which practice is evident?

- A. Disaster recovery
- B. Continuous delivery
- C. Continuous deployment
- D. Continuous integration

<details><summary>Answer and explanation</summary>

**D**

Integration checks alone establish no production deployment behavior. Determining whether production deployment is automatic requires evidence from later stages.

</details>

## GitOps Patterns

### 41. Five percent of requests go to a new version before expansion based on results. Which strategy is this?

- A. Canary
- B. Blue-green
- C. Recreate
- D. Rolling update

<details><summary>Answer and explanation</summary>

**A**

In this canary rollout, the new version serves five percent of requests and those users receive its responses. With traffic mirroring, users do not receive the candidate’s responses.

</details>

### 42. Access is repository-wide and production files must be readable only by a separate team. Which layout fits?

- A. Per-environment directories
- B. Per-environment branches
- C. Per-environment repositories
- D. One shared file only

<details><summary>Answer and explanation</summary>

**C**

A separate repository provides the required access boundary. Under repository-wide permissions, separate paths or branches cannot restrict reads of production files.

</details>

### 43. Blue is healthy on standby and data is unchanged. What is the quickest response to green failing?

- A. Restore a data backup
- B. Drop existing columns immediately
- C. Switch only traffic to the old version
- D. Backward-compatible schema expansion

<details><summary>Answer and explanation</summary>

**C**

The ready environment can serve traffic without rebuilding. If the data had changed, compatibility with the previous version would also require verification.

</details>

### 44. An app fails only when database initialization exceeds 30 seconds. What likely replaced a readiness check?

- A. Wait a fixed duration only
- B. Check prerequisite readiness
- C. Sort filenames only
- D. Delete all resources together

<details><summary>Answer and explanation</summary>

**A**

A fixed delay ignores actual completion. Waiting until the database accepts connections accommodates variable startup time.

</details>

### 45. An agent reads the repository immediately after a commit notification. Which mechanism is this?

- A. Periodic polling
- B. Direct manifest push from CI
- C. Webhook-triggered fetch
- D. Manual refresh

<details><summary>Answer and explanation</summary>

**C**

An event sets timing while the agent pulls content. The notification need only signal a change for the agent to retrieve the current declaration.

</details>

### 46. A team installs an already built binary on production servers while the new feature flag remains off. Which stage does the installation itself represent?

- A. Release
- B. Code review
- C. Build
- D. Deployment

<details><summary>Answer and explanation</summary>

**D**

Code is in place while the feature remains hidden. The feature becomes available to users when the flag is enabled later.

</details>

### 47. An audit service must use one identity to inspect several environments without mutation. Which account fits?

- A. Shared read-only account
- B. Unauthenticated access
- C. One global administrator account
- D. Use a separate read-only account for each environment

<details><summary>Answer and explanation</summary>

**A**

One audit account with only the required read permissions satisfies both constraints. Separate read-only accounts would prevent writes but violate the single-identity requirement.

</details>

### 48. Which measure gives just the combined traffic volume in the observation window?

- A. Total requests only
- B. Commit count
- C. Error rate by version
- D. Agent restart count

<details><summary>Answer and explanation</summary>

**A**

The sum shows volume without per-version quality. Per-version error rates alone cannot reveal the total request volume.

</details>

### 49. How can a new screen be enabled only for employees using the same binary?

- A. Image promotion
- B. Feature flag
- C. Recreate deployment
- D. Traffic mirroring

<details><summary>Answer and explanation</summary>

**B**

User conditions control feature visibility. Evaluating the flag by user group avoids deploying a separate binary.

</details>

### 50. The canary error rate exceeds the predefined automatic rollback threshold. How should the rollout controller respond?

- A. Remove checks
- B. Halt expansion and return to stable
- C. Advance exposure
- D. Hold for more samples

<details><summary>Answer and explanation</summary>

**B**

The failure condition calls for limiting further exposure. Insufficient samples might justify waiting, but the abort threshold has already been crossed.

</details>

### 51. How should teams share defaults while varying only regional domain names?

- A. Common base with environment overlays
- B. Edit the shared base directly
- C. Manual production-only patch
- D. Full copies per environment

<details><summary>Answer and explanation</summary>

**A**

Overlays isolate differences and reduce duplication. Copying full files would require editing every regional copy for each shared change.

</details>

### 52. Clusters in several regions must keep their own API credentials and retrieve configuration independently. Where should the team deploy GitOps controllers?

- A. External central reconciler
- B. Direct CI deployment
- C. Manual file transfer
- D. In-cluster reconciler

<details><summary>Answer and explanation</summary>

**D**

Per-site agents avoid centralizing remote credentials. A central controller calling every site API would need access to those remote targets.

</details>

## Tooling

### 53. Which Argo CD field selects a specific Git commit instead of a branch?

- A. destination.namespace
- B. repoURL
- C. path
- D. targetRevision

<details><summary>Answer and explanation</summary>

**D**

targetRevision selects the Git revision to use. Set this field to the commit ID while keeping repoURL and path unchanged.

</details>

### 54. Which conventional Kustomize file lists resources and patches?

- A. values.yaml
- B. Chart.yaml
- C. kustomization.yaml
- D. `templates/`

<details><summary>Answer and explanation</summary>

**C**

Kustomize reads this file to assemble the output. For example, it can refer to shared resources and apply a production-specific patch.

</details>

### 55. Which Flux resource specifies a Git URL and tracked branch?

- A. GitRepository
- B. HelmRelease
- C. Kustomization
- D. Receiver

<details><summary>Answer and explanation</summary>

**A**

The source controller uses this definition to prepare a Git artifact. A Kustomization can then select a directory from the resulting artifact.

</details>

### 56. With Argo CD automated pruning enabled, which option permits removal down to zero desired resources?

- A. selfHeal
- B. allowEmpty
- C. targetRevision
- D. prune

<details><summary>Answer and explanation</summary>

**B**

allowEmpty explicitly lifts the empty-target safeguard. Automated pruning alone retains protection against unintended removal of every object.

</details>

### 57. Git fetch fails authentication after a private repository token expires. What should be checked first?

- A. Check source read credentials
- B. Compare rendered manifests
- C. Check target write permissions
- D. Check notification routing

<details><summary>Answer and explanation</summary>

**A**

Source access must work before application can proceed. Changing cluster write permissions cannot restore access with an expired repository token.

</details>

### 58. What should an alert include to start diagnosing a particular sync failure?

- A. Successful build count
- B. Failed revision and error reason
- C. Last successful reconciliation time
- D. Pending work count

<details><summary>Answer and explanation</summary>

**B**

Revision and error details narrow the investigation. The last success time alone identifies neither the failing change nor its cause.

</details>

### 59. Which tool combines patches with base Kubernetes manifests without template variables?

- A. Git
- B. Helm
- C. Prometheus
- D. Kustomize

<details><summary>Answer and explanation</summary>

**D**

Kustomize applies transformations and patches to base resources. An overlay can change selected fields without embedding environment variables in the base.

</details>

### 60. Which location disappears when a job ends and cannot retain historical targets?

- A. Metrics store
- B. Chat channel
- C. OCI artifact registry
- D. Ephemeral working directory

<details><summary>Answer and explanation</summary>

**D**

Temporary job storage needs separate persistence. If the directory holds the only copy, the next job cannot retrieve that revision.

</details>

## References

- [OpenGitOps](https://opengitops.dev/)
- [Argo CD Automated Sync Policy](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)
- [Flux GitOps Toolkit](https://fluxcd.io/flux/components/)

- **1–12**, [OpenGitOps Glossary](https://github.com/open-gitops/documents/blob/main/GLOSSARY.md), [Kubernetes Controllers](https://kubernetes.io/docs/concepts/architecture/controller/), [Kubernetes Images](https://kubernetes.io/docs/concepts/containers/images/)
- **13–30**, [Flux Receiver](https://fluxcd.io/flux/components/notification/receivers/), [Horizontal Pod Autoscaling](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/), [GitHub Protected Branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches), [Kubernetes Object Names](https://kubernetes.io/docs/concepts/overview/working-with-objects/names/)
- **31–40**, [Flux SOPS](https://fluxcd.io/flux/guides/mozilla-sops/), [Terraform](https://developer.hashicorp.com/terraform/intro), [Continuous Integration](https://aws.amazon.com/devops/continuous-integration/)
- **41–52**, [Argo Rollouts Canary](https://argo-rollouts.readthedocs.io/en/stable/features/canary/), [GitLab Feature Flags](https://docs.gitlab.com/operations/feature_flags/), [Flux Repository Structure](https://fluxcd.io/flux/guides/repository-structure/), [Kustomize](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/)
- **53–60**, [Argo CD Application Specification](https://argo-cd.readthedocs.io/en/stable/user-guide/application-specification/), [Flux GitRepository](https://fluxcd.io/flux/components/source/gitrepositories/), [Flux Alerts](https://fluxcd.io/flux/components/notification/alerts/), [Flux OCIRepository](https://fluxcd.io/flux/components/source/ocirepositories/)

## Answer key

<details><summary>Show the answer key</summary>

| No. | Answer | No. | Answer | No. | Answer | No. | Answer | No. | Answer |
|---|---|---|---|---|---|---|---|---|---|
| 1 | D | 13 | D | 25 | B | 37 | A | 49 | B |
| 2 | D | 14 | C | 26 | A | 38 | B | 50 | B |
| 3 | B | 15 | C | 27 | D | 39 | A | 51 | A |
| 4 | B | 16 | B | 28 | D | 40 | D | 52 | D |
| 5 | C | 17 | C | 29 | D | 41 | A | 53 | D |
| 6 | B | 18 | A | 30 | C | 42 | C | 54 | C |
| 7 | D | 19 | D | 31 | D | 43 | C | 55 | A |
| 8 | A | 20 | B | 32 | C | 44 | A | 56 | B |
| 9 | C | 21 | C | 33 | A | 45 | C | 57 | A |
| 10 | C | 22 | A | 34 | A | 46 | D | 58 | B |
| 11 | B | 23 | B | 35 | B | 47 | A | 59 | D |
| 12 | B | 24 | C | 36 | C | 48 | A | 60 | D |

</details>
