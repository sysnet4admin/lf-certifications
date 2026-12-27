# CGOA Practice Exam 01

[한국어](exam-01.ko.md)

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

### 1. An operations team notices that request timeouts have increased after several configuration changes. What should the team compare to locate the first increase?

- A. Build cache
- B. Commit history
- C. Change approval
- D. Deployment queue

<details><summary>Answer and explanation</summary>

**B**

Revision diffs reveal when the value changed. An approval alone does not identify the first diff that changed the setting.

</details>

### 2. What kind of information is “Only two of three regions currently respond”?

- A. Change history
- B. Observation
- C. Declarative description
- D. Imperative procedure

<details><summary>Answer and explanation</summary>

**B**

A measurement alone does not establish the intended region count. To establish drift, the team must know whether the third region should also respond.

</details>

### 3. Declarations are readable but live resources cannot be inspected. Where is read access needed?

- A. Target API
- B. Metrics backend
- C. State store
- D. Container registry

<details><summary>Answer and explanation</summary>

**A**

Live state is observed through the managed system’s interface. Repository access covers the declarations alone.

</details>

### 4. A GitOps controller starts scheduled checks at 10:00, 10:05 and 10:10. What do the five minutes between starts represent?

- A. Recovery time
- B. Cache lifetime
- C. Reconciliation interval
- D. Reconciliation duration

<details><summary>Answer and explanation</summary>

**C**

The observed reconciliation interval is five minutes. Measuring a single run’s duration requires its end time. Actual scheduling can vary when a controller adds jitter to spread the load.

</details>

### 5. Which component retains approved environment declarations and serves specific revisions?

- A. Reconciler
- B. Notification service
- C. Build server
- D. State store

<details><summary>Answer and explanation</summary>

**D**

The state store retains current and earlier environment declarations. The reconciler retrieves the required revision for comparison with live state.

</details>

### 6. With a target of ten, ready instances rise from four to seven to ten and stabilize. Which term describes the change in the gap between the ready count and its target?

- A. Convergence
- B. Oscillation
- C. Divergence
- D. Version pinning

<details><summary>Answer and explanation</summary>

**A**

The gap to the target closes. The shortfall falls from six to three and then to zero.

</details>

### 7. The API reports two replicas but the approved declaration specifies five. What does five represent?

- A. Desired state
- B. Rollback
- C. Reconciliation interval
- D. State drift

<details><summary>Answer and explanation</summary>

**A**

The declaration defines the target even before convergence. The two replicas reported by the API represent observed state.

</details>

### 8. Resource specifications match the declarations, but all pods fail readiness checks. Which status should alert the team to this problem?

- A. Build status
- B. Application health
- C. Sync status
- D. Source availability

<details><summary>Answer and explanation</summary>

**B**

Matching specs do not guarantee readiness to serve. A pod can match its spec and still be unready to serve requests.

</details>

### 9. An agent periodically detects and corrects differences even when there are no new commits. Which GitOps practice describes this behavior?

- A. Static analysis
- B. One-time application
- C. Manual synchronization
- D. Continuous reconciliation

<details><summary>Answer and explanation</summary>

**D**

Continuous operation involves repeated observation and response. A commit-only trigger can leave a manual change in place until the next commit.

</details>

### 10. A manually edited label is automatically restored without a new commit. Which capability is this?

- A. Self-healing
- B. Pruning
- C. Packaging
- D. Retry

<details><summary>Answer and explanation</summary>

**A**

The agent automatically corrected a live deviation. Pruning removes managed objects that are no longer declared.

</details>

### 11. After v4 succeeded, applying v5 failed. What does v4 represent in the status report?

- A. Desired revision
- B. Last successfully applied revision
- C. Last attempted revision
- D. Build number

<details><summary>Answer and explanation</summary>

**B**

A failed attempt does not advance the success record. The last attempt was v5, while the last successful application remains v4.

</details>

### 12. A tested staging artifact is approved for use in production. What is this action called?

- A. Rendering
- B. Promotion
- C. Rollback
- D. Bootstrapping

<details><summary>Answer and explanation</summary>

**B**

Promotion advances a tested version to another environment. The production deployment can use the tested artifact without rebuilding it.

</details>

## GitOps Principles

### 13. After several deployments only the most recent run can be inspected. Which retention policy explains this?

- A. Count successes only
- B. Record only the branch name
- C. Retain only the latest log
- D. Record the approved commit ID

<details><summary>Answer and explanation</summary>

**C**

Replacing prior logs makes past application outcomes hard to trace. A commit ID alone cannot tell an operator which errors occurred during each run.

</details>

### 14. Which check can catch invalid YAML indentation before merge?

- A. Periodic live checks
- B. Wait only for commit notifications
- C. Create a release tag
- D. Build-time syntax validation

<details><summary>Answer and explanation</summary>

**D**

Parsing can catch structural errors. Parsing YAML in CI catches malformed indentation before the change reaches the target.

</details>

### 15. A team specifies the set of permitted connections instead of ordered steps. Which principle does this implement?

- A. Declarative
- B. Pulled automatically
- C. Continuously reconciled
- D. Versioned and immutable

<details><summary>Answer and explanation</summary>

**A**

The allowed connections express the target condition. The reconciler compares current rules with allowed connections to decide what to add or remove.

</details>

### 16. With ownership conflicts unresolved, which change can increase overwrites per hour?

- A. Disable autoscaling
- B. Disable status alerts
- C. Increase reconciliation frequency
- D. Separate field ownership

<details><summary>Answer and explanation</summary>

**C**

The competing targets are enforced more often. Shorter intervals leave ownership of the disputed field unresolved.

</details>

### 17. An upstream merge appears in the next render without separate approval. Which reference allows this?

- A. Pin external dependencies
- B. Inject current time on every render
- C. Use the default branch tip
- D. Generate fresh randomness per build

<details><summary>Answer and explanation</summary>

**C**

The branch tip moves as changes merge. Pinning the base template’s commit makes that input reproducible.

</details>

### 18. A critical volume declaration disappears. How should a team allow only authorized removals?

- A. Delete everything on fetch failure
- B. Clean up without ownership boundaries
- C. Verify explicit removal intent
- D. Block all deletion permanently

<details><summary>Answer and explanation</summary>

**C**

Check the reviewed removal and ownership before deletion. An empty listing caused by a failed fetch cannot authorize removal.

</details>

### 19. A managed object disappears while the source revision stays fixed. Which operation detects the loss?

- A. Count notifications
- B. Compare live and desired state
- C. Rebuild the image every time
- D. Compare branch names

<details><summary>Answer and explanation</summary>

**B**

Comparison reveals an expected object absent from inventory. A comparison of Git revisions alone misses live deletions.

</details>

### 20. How should a team undo one setting change while retaining unrelated later edits?

- A. Delete deployment history
- B. Restore declarations in a new commit
- C. Roll back only the target
- D. Clear the status cache

<details><summary>Answer and explanation</summary>

**B**

A corrective commit can reverse only the relevant diff. Moving the whole branch back can discard unrelated later changes.

</details>

### 21. What minimum repository capability does a fetch-only agent need?

- A. Administer the organization
- B. Read declarations
- C. Rewrite source history
- D. Publish images

<details><summary>Answer and explanation</summary>

**B**

Retrieval requires no source mutation. Permission to apply resources belongs to the target API and is granted separately.

</details>

### 22. How can a team identify the same image content even if tags are reused?

- A. Track the latest tag
- B. Pin the image digest
- C. Always pull the image
- D. Prefer the local cache

<details><summary>Answer and explanation</summary>

**B**

A digest identifies the same image content even if the publisher moves a tag. Always pulling a mutable tag can still retrieve another version.

</details>

### 23. A required write fails because the target API is temporarily overloaded. How should the controller retry the write while limiting additional load?

- A. Recreate resources on every pass
- B. Back off and retry on failure
- C. Read live state again
- D. Skip writes when equal

<details><summary>Answer and explanation</summary>

**B**

Increasing delays reduces request pressure. Immediate retries from many agents can overwhelm the API again before it recovers.

</details>

### 24. All resources became pruning candidates after a failed fetch. Which interpretation likely caused this?

- A. Treat as an empty declaration
- B. Delete all managed resources
- C. Record the new revision as applied
- D. Report last success and error

<details><summary>Answer and explanation</summary>

**A**

A failed read is distinct from an intentionally empty declaration. Defer pruning until a successful fetch confirms the intended removals.

</details>

### 25. Which change is most likely to be undone by the next self-healing cycle?

- A. Edit only the live environment
- B. Force-rewrite shared history
- C. Add a corrective commit
- D. Edit only a local working copy

<details><summary>Answer and explanation</summary>

**A**

The unchanged source instructs the agent to restore the old value. To persist the edit, update the declaration that the agent tracks.

</details>

### 26. Which declaration targets the same count regardless of the starting count?

- A. Add one replica
- B. Maintain four replicas
- C. Log the current count
- D. Replay the last scale command

<details><summary>Answer and explanation</summary>

**B**

An absolute target lets the agent compute the delta. Two replicas require two additions, while four require no action.

</details>

### 27. What makes a reconciliation action idempotent?

- A. Retry errors immediately forever
- B. Repeated input preserves the result
- C. Generate a new name each time
- D. Append an entry on every run

<details><summary>Answer and explanation</summary>

**B**

Repeating the same request has no additional effect. Applying an existing rule again should leave a single copy.

</details>

### 28. Several notifications were missed during a partition. How should the agent establish the current target on reconnect?

- A. Apply the event payload verbatim
- B. Stop reconciliation permanently
- C. Replay previous events in reverse
- D. Fetch current declarations again

<details><summary>Answer and explanation</summary>

**D**

A complete current declaration removes the need for every intermediate event. The last notification received may refer to an older revision.

</details>

### 29. Which deployment action requires CI to have production write access?

- A. Operator copies declaration files
- B. CI applies to the target API
- C. Agent fetches from the source
- D. Build server publishes an image

<details><summary>Answer and explanation</summary>

**B**

CI needs write access to the target environment to modify resources through its API. Publishing an image requires write access to the registry.

</details>

### 30. CI pushes versioned declarations to a cluster. An agent continuously corrects drift against the supplied declarations but never fetches them from the source. Which GitOps principle is missing?

- A. Pulled automatically
- B. Continuously reconciled
- C. Declarative
- D. Versioned and immutable

<details><summary>Answer and explanation</summary>

**A**

An agent should fetch the desired declarations itself. CI can signal a change while leaving retrieval to the agent.

</details>

## Related Practices

### 31. Which GitOps runtime behavior does versioning configuration files alone fail to provide?

- A. Code formatting
- B. Parallel testing
- C. Standardized branch names
- D. Continuous observation and correction

<details><summary>Answer and explanation</summary>

**D**

File history cannot inspect or repair the environment. Repairing manual edits requires the reconciler to keep observing live state.

</details>

### 32. Build and deployment roles are separated. What runs compilation and tests?

- A. Code reviewer
- B. GitOps reconciler
- C. CI runner
- D. Image registry

<details><summary>Answer and explanation</summary>

**C**

Source verification belongs to the build pipeline. The reconciler updates the target once the declaration references the tested output.

</details>

### 33. Dependencies differed by build time despite identical source. Which workflow introduced this difference?

- A. Rebuild per environment
- B. Reuse the same artifact
- C. Edit source in production
- D. Delete test results

<details><summary>Answer and explanation</summary>

**A**

Separate builds of the same source can resolve different library versions. Promoting the tested staging image avoids differences introduced by rebuilding for production.

</details>

### 34. Secret values must be versioned in Git. How can repository readers be prevented from seeing their contents?

- A. Plaintext storage
- B. Base64 encoding alone
- C. Hide the filename
- D. Encrypted values with separate keys

<details><summary>Answer and explanation</summary>

**D**

Decryption access must be separate from repository access. Any repository reader can decode a Base64 value.

</details>

### 35. A team wants to enforce the same policy for changes from Git and requests sent directly to the Kubernetes API. What can reject a violation before the resource is stored?

- A. Pre-merge policy check
- B. Runtime monitoring
- C. Admission control
- D. Source compilation

<details><summary>Answer and explanation</summary>

**C**

The target API enforces policy at admission. Pre-merge checks never see a request that bypasses Git.

</details>

### 36. What shows who approved a production configuration change?

- A. Change review record
- B. Service latency
- C. Application result record
- D. Build provenance

<details><summary>Answer and explanation</summary>

**A**

Review records associate approvers with changes. The commit author and production approver may be different people.

</details>

### 37. Which DevSecOps practice consistently blocks forbidden privileges before merge?

- A. Automated security checks
- B. Manual handoff
- C. Batching changes
- D. Shared operational responsibility

<details><summary>Answer and explanation</summary>

**A**

A required CI policy check can enforce the rule. The merge must be blocked when the check fails for the policy to be enforced.

</details>

### 38. Developers frequently integrate changes and verify them through automated builds and tests. Which practice are they following?

- A. Infrastructure as Code
- B. Configuration as Code
- C. Continuous integration
- D. Progressive delivery

<details><summary>Answer and explanation</summary>

**C**

CI aims to identify integration problems early. Automated builds and tests alone say nothing about production rollout.

</details>

### 39. How can CI propose a reviewable release without cluster access?

- A. Skip testing
- B. Call the production API directly
- C. Overwrite only a mutable tag
- D. Open a PR with the tested image reference

<details><summary>Answer and explanation</summary>

**D**

The PR identifies the proposed revision for approval. The reconciler pulls the merged change, so CI needs no cluster write access.

</details>

### 40. Changes remain releasable but production requires final manual approval. Which term fits best?

- A. Continuous deployment
- B. Continuous integration
- C. Continuous delivery
- D. Disaster recovery

<details><summary>Answer and explanation</summary>

**C**

Continuous delivery can retain a manual production decision. Continuous deployment takes a passing change to production without a separate manual gate.

</details>

## GitOps Patterns

### 41. CI delivers complete manifests to the target API. Which mechanism is this?

- A. Manual refresh
- B. Periodic polling
- C. Webhook-triggered fetch
- D. Direct manifest push from CI

<details><summary>Answer and explanation</summary>

**D**

The deployment actor pushes changes to the target. With a webhook-triggered pull, the agent retrieves the declaration itself.

</details>

### 42. Old instances are replaced in batches within one deployment group. Which strategy is this?

- A. Rolling update
- B. Blue-green
- C. Canary
- D. Recreate

<details><summary>Answer and explanation</summary>

**A**

Gradual replacement allows both versions to coexist. Blue-green deployment prepares a complete second environment before switching traffic.

</details>

### 43. Stable and candidate volumes differ widely. What should replace raw failure counts for comparison?

- A. Error rate by version
- B. Agent restart count
- C. Commit count
- D. Total requests only

<details><summary>Answer and explanation</summary>

**A**

Normalize failures by requests for each version. A low-volume candidate can have fewer failures but a higher error rate.

</details>

### 44. CI runs outside the cluster and the cluster API rejects external connections. Only workloads inside the cluster can reach both the API and the repository. Which architecture supports automatic reconciliation?

- A. External central reconciler
- B. Manual file transfer
- C. In-cluster reconciler
- D. Direct CI deployment

<details><summary>Answer and explanation</summary>

**C**

A local agent can reach both source and local API. An external reconciler would need a network path to the cluster API.

</details>

### 45. A canary policy requires at least 1,000 requests before promotion. All four requests so far have succeeded. How should the team proceed?

- A. Hold for more samples
- B. Advance exposure
- C. Remove checks
- D. Halt expansion and return to stable

<details><summary>Answer and explanation</summary>

**A**

A high success rate cannot replace the minimum sample. Even with four successes, at least 996 more requests are needed before promotion.

</details>

### 46. A team enables a feature flag so customers can use a feature already installed on the servers. Which stage does this action represent?

- A. Code review
- B. Deployment
- C. Release
- D. Build

<details><summary>Answer and explanation</summary>

**C**

This is when users gain access. Deployment had already taken place before the flag changed.

</details>

### 47. How should workload application be gated when namespace creation fails?

- A. Sort filenames only
- B. Check prerequisite readiness
- C. Delete all resources together
- D. Wait a fixed duration only

<details><summary>Answer and explanation</summary>

**B**

Dependency status should gate downstream operations. Processing files in order does not establish that the first request succeeded.

</details>

### 48. All environments inherit one base without overrides. Where should one universal label change be made?

- A. Manual production-only patch
- B. Full copies per environment
- C. Edit the shared base directly
- D. Common base with environment overlays

<details><summary>Answer and explanation</summary>

**C**

A base update flows to all inheriting environments. Repeating the label in each overlay creates separate edits for every future change.

</details>

### 49. How can copies of real requests reach a candidate while only stable responses reach users?

- A. Feature flag
- B. Image promotion
- C. Traffic mirroring
- D. Recreate deployment

<details><summary>Answer and explanation</summary>

**C**

Traffic mirroring sends copies to the candidate while users receive only stable responses. Guard against duplicate side effects such as charging a customer twice. In a canary rollout, some users receive the candidate’s response.

</details>

### 50. A central GitOps controller must write to several clusters. How can it retain that ability while preventing a credential leaked from one cluster from authorizing writes to another?

- A. Shared read-only account
- B. One global administrator account
- C. Unauthenticated access
- D. Use separate credentials with least privilege per cluster

<details><summary>Answer and explanation</summary>

**D**

Independent scopes limit cross-target writes. A shared administrator credential exposes every target within its scope.

</details>

### 51. Old and new versions share a database during a rollout. What should happen first?

- A. Switch only traffic to the old version
- B. Drop existing columns immediately
- C. Restore a data backup
- D. Backward-compatible schema expansion

<details><summary>Answer and explanation</summary>

**D**

Additive changes preserve support for both versions. Columns read by the old version must remain until all old instances have been replaced.

</details>

### 52. Development and production configuration files use the same path in one repository. Pull requests have different target branches depending on the environment. How does the team separate environments?

- A. One shared file only
- B. Per-environment directories
- C. Per-environment repositories
- D. Per-environment branches

<details><summary>Answer and explanation</summary>

**D**

Each branch maintains its own environment history. A directory-based layout distinguishes environments by path within a branch.

</details>

## Tooling

### 53. What should be compared with the current time to find targets without a successful reconciliation for over 30 minutes?

- A. Pending work count
- B. Successful build count
- C. Failed revision and error reason
- D. Last successful reconciliation time

<details><summary>Answer and explanation</summary>

**D**

Subtract the last success time to measure staleness. A recent failed attempt can obscure a long gap since the last success.

</details>

### 54. An Argo CD single-source app has automated sync enabled. Which option automatically corrects live-only drift?

- A. prune
- B. targetRevision
- C. allowEmpty
- D. selfHeal

<details><summary>Answer and explanation</summary>

**D**

Self-healing reacts to live drift without a source change. The prune option handles objects removed from the source.

</details>

### 55. Which Flux resource instructs the kustomize controller to build and apply a path from a source artifact?

- A. Receiver
- B. GitRepository
- C. Kustomization
- D. HelmRelease

<details><summary>Answer and explanation</summary>

**C**

GitRepository supplies the source artifact. A Kustomization tells the controller which path to build and apply to the cluster.

</details>

### 56. Which Argo CD source field selects a different directory in the same Git commit?

- A. destination.namespace
- B. repoURL
- C. targetRevision
- D. path

<details><summary>Answer and explanation</summary>

**D**

path locates the application within the repository. Keep targetRevision fixed and change only path.

</details>

### 57. Which file defines Helm chart name and chart version?

- A. Chart.yaml
- B. kustomization.yaml
- C. values.yaml
- D. `templates/`

<details><summary>Answer and explanation</summary>

**A**

Chart.yaml holds chart metadata. The values.yaml file supplies defaults for templates.

</details>

### 58. Fetching and rendering work but the target API denies the service account permission to patch Deployments. What should be checked first?

- A. Check notification routing
- B. Check target write permissions
- C. Compare rendered manifests
- D. Check source read credentials

<details><summary>Answer and explanation</summary>

**B**

Inspect roles and bindings in the target namespace. Fetching and rendering succeeded, so rotating the repository token would leave the denial in place.

</details>

### 59. Which alternative to Git can retain declaration bundles and serve them by digest?

- A. Chat channel
- B. Ephemeral working directory
- C. OCI artifact registry
- D. Metrics store

<details><summary>Answer and explanation</summary>

**C**

OCI artifacts can package declarations with retention for prior versions. The registry must retain the artifact because a recorded digest cannot retrieve deleted content.

</details>

### 60. Which tool can scrape and query time series exposed by a reconciler?

- A. Git
- B. Kustomize
- C. Helm
- D. Prometheus

<details><summary>Answer and explanation</summary>

**D**

Prometheus collects metrics and supports PromQL queries. These samples allow teams to compare reconciliation durations or failure counts over time.

</details>

## References

- [OpenGitOps](https://opengitops.dev/)
- [Argo CD Automated Sync Policy](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)
- [Flux GitOps Toolkit](https://fluxcd.io/flux/components/)

- **1–12**, [OpenGitOps Glossary](https://github.com/open-gitops/documents/blob/main/GLOSSARY.md), [Kubernetes Controllers](https://kubernetes.io/docs/concepts/architecture/controller/), [Kubernetes Probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)
- **13–30**, [Git Commit History](https://git-scm.com/book/en/v2/Git-Basics-Viewing-the-Commit-History), [git revert](https://git-scm.com/docs/git-revert), [Kubernetes Images](https://kubernetes.io/docs/concepts/containers/images/), [AWS Retry Guidance](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_mitigate_interaction_failure_limit_retries.html)
- **31–40**, [Flux SOPS](https://fluxcd.io/flux/guides/mozilla-sops/), [Kubernetes Admission Controllers](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/), [Continuous Integration](https://aws.amazon.com/devops/continuous-integration/), [Continuous Delivery](https://aws.amazon.com/devops/continuous-delivery/)
- **41–52**, [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/), [Istio Traffic Mirroring](https://istio.io/latest/docs/tasks/traffic-management/mirroring/), [Kubernetes RBAC Best Practices](https://kubernetes.io/docs/concepts/security/rbac-good-practices/), [Flux Repository Structure](https://fluxcd.io/flux/guides/repository-structure/)
- **53–60**, [Argo CD Application Specification](https://argo-cd.readthedocs.io/en/stable/user-guide/application-specification/), [Flux Kustomization](https://fluxcd.io/flux/components/kustomize/kustomizations/), [Helm Charts](https://helm.sh/docs/topics/charts/), [Flux OCIRepository](https://fluxcd.io/flux/components/source/ocirepositories/)

## Answer key

<details><summary>Show the answer key</summary>

| No. | Answer | No. | Answer | No. | Answer | No. | Answer | No. | Answer |
|---|---|---|---|---|---|---|---|---|---|
| 1 | B | 13 | C | 25 | A | 37 | A | 49 | C |
| 2 | B | 14 | D | 26 | B | 38 | C | 50 | D |
| 3 | A | 15 | A | 27 | B | 39 | D | 51 | D |
| 4 | C | 16 | C | 28 | D | 40 | C | 52 | D |
| 5 | D | 17 | C | 29 | B | 41 | D | 53 | D |
| 6 | A | 18 | C | 30 | A | 42 | A | 54 | D |
| 7 | A | 19 | B | 31 | D | 43 | A | 55 | C |
| 8 | B | 20 | B | 32 | C | 44 | C | 56 | D |
| 9 | D | 21 | B | 33 | A | 45 | A | 57 | A |
| 10 | A | 22 | B | 34 | D | 46 | C | 58 | B |
| 11 | B | 23 | B | 35 | C | 47 | B | 59 | C |
| 12 | B | 24 | A | 36 | A | 48 | C | 60 | D |

</details>
