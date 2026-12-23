
<img src="https://raw.githubusercontent.com/kubernetes/kubernetes/master/logo/logo.svg" width="18" height="18" valign="middle" alt="Kubernetes" /> **Love contributing to Open Source** • Kubernetes Org Member ([`kubernetes-sigs`](https://github.com/kubernetes-sigs))

<sub>*Prior work as [kavindus0](https://github.com/kavindus0) is archived.*</sub>
---
<details>
<summary><h3>Open Source Contributions</h3></summary>

<br>

#### Cloud Native & Kubernetes

<details>
<summary><strong><a href="https://github.com/GoogleContainerTools/skaffold">GoogleContainerTools/skaffold</a></strong></summary>

- [fix(filter): guard kyaml pass to prevent dropping trailing newlines](https://github.com/GoogleContainerTools/skaffold/pull/10166)

</details>

<details>
<summary><strong><a href="https://github.com/kgateway-dev/kgateway">kgateway-dev/kgateway</a></strong></summary>

- [feat: Add secretRefs to TrafficPolicy transformations (fixes #14594)](https://github.com/kgateway-dev/kgateway/pull/14629)

</details>

<details>
<summary><strong><a href="https://github.com/kubernetes-sigs/cloud-provider-azure">kubernetes-sigs/cloud-provider-azure</a></strong></summary>

- [Feat: Fault domain behavior enhancement](https://github.com/kubernetes-sigs/cloud-provider-azure/pull/10907)
- [Fix case-insensitive duplicate tags](https://github.com/kubernetes-sigs/cloud-provider-azure/pull/10906)

</details>

<details>
<summary><strong><a href="https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu">kubernetes-sigs/dra-driver-nvidia-gpu</a></strong></summary>

- [docs: document ComputeDomain spec.channels, channelRef, and channel DeviceClass](https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1660)

</details>

<details>
<summary><strong><a href="https://github.com/kubernetes-sigs/inference-perf">kubernetes-sigs/inference-perf</a></strong></summary>

- [Fix issue 732: circuit breaker edge cases and tests](https://github.com/kubernetes-sigs/inference-perf/pull/766)

</details>

<details>
<summary><strong><a href="https://github.com/kubernetes-sigs/kueue">kubernetes-sigs/kueue</a></strong></summary>

- [cleanup: inline admittedCPUWorkload in scheduler_afs_test.go](https://github.com/kubernetes-sigs/kueue/pull/20799)
- [🧹 Always verify TAS admission-check wait-time metrics](https://github.com/kubernetes-sigs/kueue/pull/20773)
- [Tests: use dedicated error in raycluster GetError test](https://github.com/kubernetes-sigs/kueue/pull/20532)
- [[release-0.20] Tests: reuse BeInvalidErrorWithMessage across core webhook tests](https://github.com/kubernetes-sigs/kueue/pull/20517)
- [Tests: reuse BeInvalidErrorWithMessage across core webhook tests](https://github.com/kubernetes-sigs/kueue/pull/20432)
- [DRA: clean up firstAvailable claim charges and integration suite name](https://github.com/kubernetes-sigs/kueue/pull/20428)
- [Tests: share BeInvalidErrorWithMessage webhook matcher](https://github.com/kubernetes-sigs/kueue/pull/20427)
- [ElasticJobs: allow minCount reduction on scale-down for evicted or quota-reserved initial slices](https://github.com/kubernetes-sigs/kueue/pull/20426)
- [ProvisioningRequest: populate RuntimeClass overhead on PodTemplate](https://github.com/kubernetes-sigs/kueue/pull/20425)
- [[release-0.20] Refactor cmd/kueue main.go for unit testing](https://github.com/kubernetes-sigs/kueue/pull/20034)
- [[release-0.20] Refactor cmd/kueue main.go for unit testing](https://github.com/kubernetes-sigs/kueue/pull/20031)
- [Refactor cmd/kueue main.go for unit testing](https://github.com/kubernetes-sigs/kueue/pull/19568)
- [Clarify generated-section release note insertion](https://github.com/kubernetes-sigs/kueue/pull/19008)
- [docs(keps): align configurable preemption eviction statistics with implementation](https://github.com/kubernetes-sigs/kueue/pull/16324)
- [tas: evaluate ExceedsShare without upward rounding](https://github.com/kubernetes-sigs/kueue/pull/15862)
- [tas: default enforcement mode to Required in NewSpreadingSpec](https://github.com/kubernetes-sigs/kueue/pull/15860)
- [docs: document PodSet group constraints for TAS topology spreading](https://github.com/kubernetes-sigs/kueue/pull/15859)
- [Add StatefulSet reconciler unit test for resize after scale-to-zero](https://github.com/kubernetes-sigs/kueue/pull/15319)
- [Extend KEP-78 to document ReclaimablePods effect on TAS assignments](https://github.com/kubernetes-sigs/kueue/pull/15317)
- [test(scheduler): avoid scheduling against empty queues in TestLastSchedulingContext](https://github.com/kubernetes-sigs/kueue/pull/15238)
- [queue: resolve ClusterQueue for unassigned or pre-admitted workloads in QueueAssociatedInadmissibleWorkloadsAfter](https://github.com/kubernetes-sigs/kueue/pull/15200)
- [queue: use cmp.Or for requeueWorkload nil fallback in TestRequeueWorkload [0.18]](https://github.com/kubernetes-sigs/kueue/pull/15198)
- [queue: use cmp.Or for requeueWorkload nil fallback in TestRequeueWorkload [0.19]](https://github.com/kubernetes-sigs/kueue/pull/15196)
- [queue: use cmp.Or for requeueWorkload nil fallback in manager_test.go](https://github.com/kubernetes-sigs/kueue/pull/15168)
- [Remove EquateEmpty from RayService TestPodSets comparison](https://github.com/kubernetes-sigs/kueue/pull/15090)
- [TAS: add feature gate for strict prebuilt workload equivalence (#15009)](https://github.com/kubernetes-sigs/kueue/pull/15049)
- [Retain topology domain affinity during preemption wait](https://github.com/kubernetes-sigs/kueue/pull/15036)
- [[release-0.19] WAS: Discard logs in simulator context to avoid race during teardown](https://github.com/kubernetes-sigs/kueue/pull/14913)
- [queue: use cmp.Or for requeueWorkload nil fallback in manager_test.go](https://github.com/kubernetes-sigs/kueue/pull/14912)
- [WAS: Discard logs in simulator context to avoid race during teardown](https://github.com/kubernetes-sigs/kueue/pull/14908)
- [integration: Bound MultiKueue manager shutdown during teardown](https://github.com/kubernetes-sigs/kueue/pull/14904)
- [test: add scale-down coverage for elastic job ungater](https://github.com/kubernetes-sigs/kueue/pull/14897)
- [Wrap pending workloads bucket operations in helpers to keep scheduling hashes in sync](https://github.com/kubernetes-sigs/kueue/pull/14889)
- [Preserve unmodeled spec fields when MultiKueue SyncJob creates remote jobs](https://github.com/kubernetes-sigs/kueue/pull/14849)
- [metrics: correct comment on RecordPodSchedulingGateRemovalSeconds](https://github.com/kubernetes-sigs/kueue/pull/14740)
- [Propagate wlName to reconcileWorkload in StatefulSet reconciler](https://github.com/kubernetes-sigs/kueue/pull/14721)
- [test(pod): Add unit tests for IndexPodGroupName](https://github.com/kubernetes-sigs/kueue/pull/14718)
- [Assert nil admission warnings in webhook validation tests](https://github.com/kubernetes-sigs/kueue/pull/14715)
- [Consolidate StatefulSet Pod defaulting reconciliation](https://github.com/kubernetes-sigs/kueue/pull/14597)
- [docs: keep importer flag list in alphabetical order](https://github.com/kubernetes-sigs/kueue/pull/14593)
- [Ensure simulator and TAS snapshots share node state](https://github.com/kubernetes-sigs/kueue/pull/14560)
- [feat: make workloads popped per ClusterQueue configurable](https://github.com/kubernetes-sigs/kueue/pull/14553)
- [Remove unused resource.IsZero function](https://github.com/kubernetes-sigs/kueue/pull/14546)

</details>

<details>
<summary><strong><a href="https://github.com/kubernetes/kubernetes">kubernetes/kubernetes</a></strong></summary>

- [client-go: opt in to delete and add when a relist changes UID](https://github.com/kubernetes/kubernetes/pull/145062)
- [gc: preserve solid ownerReference sharing UID with dangling reference](https://github.com/kubernetes/kubernetes/pull/145059)
- [kubectl: skip kuberc Apply for kuberc management commands](https://github.com/kubernetes/kubernetes/pull/145057)
- [test: prevent flaking in TestWebhookConverter due to missing default delegate](https://github.com/kubernetes/kubernetes/pull/142831)
- [kubelet: improve init container startup status visibility](https://github.com/kubernetes/kubernetes/pull/141693)

</details>

<details>
<summary><strong><a href="https://github.com/wso2/kubernetes-common">wso2/kubernetes-common</a></strong></summary>

- [[Doc] Update Kubernetes Membership Scheme installation steps for EI 6.0.0+](https://github.com/wso2/kubernetes-common/pull/31)

</details>

#### Developer Platforms & IDP

<details>
<summary><strong><a href="https://github.com/backstage/backstage">backstage/backstage</a></strong></summary>

- [docs: complete the custom root lifecycle service example](https://github.com/backstage/backstage/pull/37879)
- [docs: show Backend.start() as a Promise API](https://github.com/backstage/backstage/pull/37878)
- [backend-defaults: cover scheduler janitor startup outside test env](https://github.com/backstage/backstage/pull/37874)
- [backend-app-api: cover process error handlers on startup failure](https://github.com/backstage/backstage/pull/37872)
- [backend-app-api: support exit on startup failure](https://github.com/backstage/backstage/pull/37423)
- [test(cli-module-build): add unit tests for createDistWorkspace](https://github.com/backstage/backstage/pull/37357)

</details>

<details>
<summary><strong><a href="https://github.com/backstage/community-plugins">backstage/community-plugins</a></strong></summary>

- [fix(copilot-backend): compute rolling active users for zero-activity days in scoped queries](https://github.com/backstage/community-plugins/pull/12610)
- [fix(tech-insights-maturity): mount entityMaturitySummaryContent at /maturity](https://github.com/backstage/community-plugins/pull/12609)

</details>

<details>
<summary><strong><a href="https://github.com/guidewire-oss/teamhealthcheck">guidewire-oss/teamhealthcheck</a></strong></summary>

- [Fix/branding rename pr 137](https://github.com/guidewire-oss/teamhealthcheck/pull/141)
- [Kavix patch 1](https://github.com/guidewire-oss/teamhealthcheck/pull/138)
- [docs(branding): rename Team360 to Team Health Check](https://github.com/guidewire-oss/teamhealthcheck/pull/137)

</details>

<details>
<summary><strong><a href="https://github.com/openriti-platform/backstage-plugins">openriti-platform/backstage-plugins</a></strong></summary>

- [fix(workflows-ui): surface pre-Argo failure status and conditions in UI](https://github.com/openriti-platform/backstage-plugins/pull/852)
- [fix(permission-policy): preserve scoped capability paths for catalog entity visibility](https://github.com/openriti-platform/backstage-plugins/pull/767)
- [feat: add SonarQube integration to entity pages](https://github.com/openriti-platform/backstage-plugins/pull/662)
- [feat(observability): make project-level log component names clickable](https://github.com/openriti-platform/backstage-plugins/pull/643)

</details>

<details>
<summary><strong><a href="https://github.com/openriti-platform/openriti">openriti-platform/openriti</a></strong></summary>

- [fix(api): surface pre-Argo failure status in API response](https://github.com/openriti-platform/openriti/pull/4923)
- [feat(api): register portal-assistant:invoke and add chart roles validation test (#4683)](https://github.com/openriti-platform/openriti/pull/4722)
- [fix: exclude agent connections from selection after GOAWAY is sent](https://github.com/openriti-platform/openriti/pull/4594)
- [feat(api): support per-trigger cronjob arguments](https://github.com/openriti-platform/openriti/pull/4577)
- [fix(controller): clean up orphaned ProjectRelease snapshots on Project deletion](https://github.com/openriti-platform/openriti/pull/4406)
- [fix(controller): add container ports so workloads can be targeted by name](https://github.com/openriti-platform/openriti/pull/4382)
- [feat(cli): add resource to occ config context scope](https://github.com/openriti-platform/openriti/pull/4145)
- [feat(helm): enable WebSocket upgrades by default on KGateway](https://github.com/openriti-platform/openriti/pull/4080)
- [fix(helm): gate KGateway TrafficPolicies on gatewayClassName](https://github.com/openriti-platform/openriti/pull/4079)
- [feat(helm): enable WebSocket upgrades by default on KGateway](https://github.com/openriti-platform/openriti/pull/4078)
- [feat(helm): enable WebSocket upgrades by default on KGateway](https://github.com/openriti-platform/openriti/pull/4076)
- [feat(helm): enable WebSocket upgrades by default on KGateway](https://github.com/openriti-platform/openriti/pull/4075)
- [Rename ReleaseBinding to ComponentReleaseBinding](https://github.com/openriti-platform/openriti/pull/4072)
- [fix(controller): cascade Resource deletions and surface precise finalize statuses](https://github.com/openriti-platform/openriti/pull/3917)
- [feat(helm): make gatewayClassName configurable in control and observability planes](https://github.com/openriti-platform/openriti/pull/3915)
- [fix(controller): set workflow failed condition on validation failure](https://github.com/openriti-platform/openriti/pull/3877)

</details>

<details>
<summary><strong><a href="https://github.com/openriti-platform/sample-gitops">openriti-platform/sample-gitops</a></strong></summary>

- [refactor(doclet): migrate postgres and nats components to resources](https://github.com/openriti-platform/sample-gitops/pull/46)

</details>

<details>
<summary><strong><a href="https://github.com/openriti-platform/website">openriti-platform/website</a></strong></summary>

- [docs(authz): update available actions and default roles (#4683)](https://github.com/openriti-platform/website/pull/857)
- [docs: add migration note for default-httplistenerpolicy Helm ownership conflict](https://github.com/openriti-platform/website/pull/751)

</details>

<details>
<summary><strong><a href="https://github.com/Yeachan-Heo/oh-my-claudecode">Yeachan-Heo/oh-my-claudecode</a></strong></summary>

- [fix(hooks): eliminate DELEGATION NOTICE false-positives for scratchpad writes and log redirects (#3910)](https://github.com/Yeachan-Heo/oh-my-claudecode/pull/3911)

</details>

#### Identity, Access Management & Security

<details>
<summary><strong><a href="https://github.com/asgardeo/javascript">asgardeo/javascript</a></strong></summary>

- [refactor: remove __legacy__ folders from packages](https://github.com/asgardeo/javascript/pull/539)

</details>

<details>
<summary><strong><a href="https://github.com/Hushield/hushield">Hushield/hushield</a></strong></summary>

- [ci added](https://github.com/Hushield/hushield/pull/12)

</details>

<details>
<summary><strong><a href="https://github.com/smallstep/cli">smallstep/cli</a></strong></summary>

- [Add --confirm flag to require agent confirmation](https://github.com/smallstep/cli/pull/1654)

</details>

<details>
<summary><strong><a href="https://github.com/thunder-id/thunderid">thunder-id/thunderid</a></strong></summary>

- [Add responsive markdown table renderer](https://github.com/thunder-id/thunderid/pull/5030)
- [docs(frontend): evaluate oxlint as potential ESLint replacement](https://github.com/thunder-id/thunderid/pull/4672)
- [Centralize OTP generation attempt validation into core OTP service](https://github.com/thunder-id/thunderid/pull/4334)
- [Improve docs home mobile responsiveness](https://github.com/thunder-id/thunderid/pull/3962)
- [Standardize context variable resolution pattern in HttpRequestExecutor](https://github.com/thunder-id/thunderid/pull/3636)
- [Return specific error for attribute conflicts during user provisioning](https://github.com/thunder-id/thunderid/pull/3317)
- [Use camelCase for declarative resource attributes](https://github.com/thunder-id/thunderid/pull/3304)
- [Implement modularized workflow validation and update build scripts](https://github.com/thunder-id/thunderid/pull/3172)

</details>

<details>
<summary><strong><a href="https://github.com/wso2-extensions/identity-inbound-auth-sts">wso2-extensions/identity-inbound-auth-sts</a></strong></summary>

- [Fix WS-Federation Passive STS disable_applies_to_in_response suppressing SAML AudienceRestriction](https://github.com/wso2-extensions/identity-inbound-auth-sts/pull/206)

</details>

<details>
<summary><strong><a href="https://github.com/wso2/azure-terraform-modules">wso2/azure-terraform-modules</a></strong></summary>

- [Fix typo in variable name `nat_rule_name_shortned`](https://github.com/wso2/azure-terraform-modules/pull/212)

</details>

<details>
<summary><strong><a href="https://github.com/wso2/carbon-identity-framework">wso2/carbon-identity-framework</a></strong></summary>

- [Fix #28038: Reject multiple Authorization headers with 400 Bad Request](https://github.com/wso2/carbon-identity-framework/pull/8164)

</details>

<details>
<summary><strong><a href="https://github.com/wso2/healthcare-accelerator">wso2/healthcare-accelerator</a></strong></summary>

- [docs(consentEnforcePolicy): clarify JWT trust boundary in README (#48)](https://github.com/wso2/healthcare-accelerator/pull/54)
- [Fixes #21: Apply HTML attribute encoding to user inputs in JSP pages](https://github.com/wso2/healthcare-accelerator/pull/47)

</details>

<details>
<summary><strong><a href="https://github.com/wso2/product-is">wso2/product-is</a></strong></summary>

- [Add integration test for multiple Authorization headers rejection](https://github.com/wso2/product-is/pull/28058)
- [Introduce Session Data Optimizer v2 to optimize session data footprint](https://github.com/wso2/product-is/pull/28039)

</details>

#### Compilers, Runtimes & Languages

<details>
<summary><strong><a href="https://github.com/apple/container">apple/container</a></strong></summary>

- [Add --label filtering support to container ls (#2403)](https://github.com/apple/container/pull/2435)
- [perf(machine): fetch machines and default status concurrently in machine list](https://github.com/apple/container/pull/2214)
- [Add `cp` support to `container machine`](https://github.com/apple/container/pull/2211)

</details>

<details>
<summary><strong><a href="https://github.com/ballerina-platform/ballerina-lang">ballerina-platform/ballerina-lang</a></strong></summary>

- [[2201.13.x] Synchronize transaction resource registration with completion and cleanup](https://github.com/ballerina-platform/ballerina-lang/pull/44743)
- [Fix lang.xml:createText for empty string](https://github.com/ballerina-platform/ballerina-lang/pull/44713)
- [Fix error propagation in lax optional field access](https://github.com/ballerina-platform/ballerina-lang/pull/44693)
- [Fix issue #22100: Improve error message for non-accessible object initialization](https://github.com/ballerina-platform/ballerina-lang/pull/44642)
- [Add --silent option to 'bal run' command](https://github.com/ballerina-platform/ballerina-lang/pull/44627)

</details>

<details>
<summary><strong><a href="https://github.com/ballerina-platform/module-ballerina-http">ballerina-platform/module-ballerina-http</a></strong></summary>

- [Support standard HTTP_PROXY, HTTPS_PROXY, and NO_PROXY environment variables](https://github.com/ballerina-platform/module-ballerina-http/pull/2631)

</details>

<details>
<summary><strong><a href="https://github.com/crate-ci/cargo-release">crate-ci/cargo-release</a></strong></summary>

- [feat: generate feature flag documentation](https://github.com/crate-ci/cargo-release/pull/987)

</details>

<details>
<summary><strong><a href="https://github.com/modular/modular">modular/modular</a></strong></summary>

- [[Docs] Add license specification and README for max Mojo package (#6944)](https://github.com/modular/modular/pull/6950)
- [[mojo] Expose --check mode on mojo format](https://github.com/modular/modular/pull/6888)
- [[docs] Fix broken GPU programming tutorial link](https://github.com/modular/modular/pull/6882)

</details>

<details>
<summary><strong><a href="https://github.com/wso2/mi-vscode">wso2/mi-vscode</a></strong></summary>

- [Fix false-positive UndefinedVariable warning for foreach counter-variable](https://github.com/wso2/mi-vscode/pull/1523)

</details>

#### AI, Vision & Research

<details>
<summary><strong><a href="https://github.com/apache/airflow">apache/airflow</a></strong></summary>

- [Document Dag versioning behavior for historical Dag runs](https://github.com/apache/airflow/pull/78145)
- [Add core.team_parallelism setting for per-team scheduler slot limits](https://github.com/apache/airflow/pull/78144)
- [Pass use_legacy_sql=False in non-SQL BigQuery operators](https://github.com/apache/airflow/pull/78143)
- [Add missing unit tests for Task SDK EventsTimetable](https://github.com/apache/airflow/pull/77958)
- [Fix inverted presorted flag in Task SDK EventsTimetable](https://github.com/apache/airflow/pull/77956)

</details>

<details>
<summary><strong><a href="https://github.com/facebookresearch/projectaria_tools">facebookresearch/projectaria_tools</a></strong></summary>

- [Fix sample data paths to use gen1/mps_sample in Gen1 samples](https://github.com/facebookresearch/projectaria_tools/pull/396)
- [Fix apt install command for ADB in Linux USB driver docs](https://github.com/facebookresearch/projectaria_tools/pull/395)

</details>

#### Other Open Source Contributions

<details>
<summary><strong><a href="https://github.com/amazon-braket/amazon-braket-examples">amazon-braket/amazon-braket-examples</a></strong></summary>

- [fix: migrate data-parallel QML training from smdistributed to PyTorch native DDP (#907)](https://github.com/amazon-braket/amazon-braket-examples/pull/992)

</details>

<details>
<summary><strong><a href="https://github.com/amazon-braket/qiskit-braket-provider">amazon-braket/qiskit-braket-provider</a></strong></summary>

- [test: add missing unit tests for target, primitive task, compilation, and qasm_context](https://github.com/amazon-braket/qiskit-braket-provider/pull/431)

</details>

<details>
<summary><strong><a href="https://github.com/kuberay-project/kuberay">kuberay-project/kuberay</a></strong></summary>

- [ray-operator: remove ineffective clearing of WorkersToDelete](https://github.com/kuberay-project/kuberay/pull/5209)

</details>

<details>
<summary><strong><a href="https://github.com/kubestellar/console-kb">kubestellar/console-kb</a></strong></summary>

- [🌱 [quality] extract readMissionsFromDir helper and add unit tests (fixes #3587)](https://github.com/kubestellar/console-kb/pull/3594)
- [🌱 [quality] extract runOutreachGenerator helper and add unit tests (refs #3588)](https://github.com/kubestellar/console-kb/pull/3593)

</details>

<details>
<summary><strong><a href="https://github.com/LDFLK/OpenGIN">LDFLK/OpenGIN</a></strong></summary>

- [fix: make startup tests and database cleanup conditional](https://github.com/LDFLK/OpenGIN/pull/496)

</details>

<details>
<summary><strong><a href="https://github.com/LDFLK/openginxplore">LDFLK/openginxplore</a></strong></summary>

- [fix: add fallback for missing minister names in MinistryCard](https://github.com/LDFLK/openginxplore/pull/208)
- [GH-160: fix: add a way to exit the search results view](https://github.com/LDFLK/openginxplore/pull/207)

</details>

<details>
<summary><strong><a href="https://github.com/LFDT-Lockness/cggmp21">LFDT-Lockness/cggmp21</a></strong></summary>

- [test(signing): use E::Digest for DataToSign and add verifier unit tests](https://github.com/LFDT-Lockness/cggmp21/pull/248)
- [test(external-verifier): verify secp256r1 and secp384r1 with p256 and p384](https://github.com/LFDT-Lockness/cggmp21/pull/246)
- [fix(key-share): reject duplicate VSS preimages outside first t](https://github.com/LFDT-Lockness/cggmp21/pull/245)

</details>

<details>
<summary><strong><a href="https://github.com/lingdojo/kana-dojo">lingdojo/kana-dojo</a></strong></summary>

- [content: add new japan fact](https://github.com/lingdojo/kana-dojo/pull/20437)
- [content: add video game quote](https://github.com/lingdojo/kana-dojo/pull/20436)

</details>

<details>
<summary><strong><a href="https://github.com/Maleesha101/mahasona-vr">Maleesha101/mahasona-vr</a></strong></summary>

- [Update README to remove guidelines and next steps](https://github.com/Maleesha101/mahasona-vr/pull/22)
- [Publish Docker image to GHCR](https://github.com/Maleesha101/mahasona-vr/pull/21)
- [Refactor GitHub Actions workflow for GitHub Pages deployment](https://github.com/Maleesha101/mahasona-vr/pull/20)
- [Update cover.css](https://github.com/Maleesha101/mahasona-vr/pull/19)
- [Delete docs/screenshots directory](https://github.com/Maleesha101/mahasona-vr/pull/17)
- [Optimize mobile gameplay and controls](https://github.com/Maleesha101/mahasona-vr/pull/15)
- [Remove comment from test-cover.mjs](https://github.com/Maleesha101/mahasona-vr/pull/14)
- [Add Docker and GitHub Pages deployment](https://github.com/Maleesha101/mahasona-vr/pull/13)

</details>

<details>
<summary><strong><a href="https://github.com/medusa-ecsc/Medusa-2.0">medusa-ecsc/Medusa-2.0</a></strong></summary>

- [fix: Fix Docker and workflow issues for successful deployment](https://github.com/medusa-ecsc/Medusa-2.0/pull/26)
- [feat: Add backend deployment setup with Google Cloud and GHCR](https://github.com/medusa-ecsc/Medusa-2.0/pull/25)
- [New brach](https://github.com/medusa-ecsc/Medusa-2.0/pull/9)
- [gh act](https://github.com/medusa-ecsc/Medusa-2.0/pull/8)
- [Reg moved](https://github.com/medusa-ecsc/Medusa-2.0/pull/7)
- [Reg moved](https://github.com/medusa-ecsc/Medusa-2.0/pull/6)
- [ci cd](https://github.com/medusa-ecsc/Medusa-2.0/pull/5)
- [gh ACT](https://github.com/medusa-ecsc/Medusa-2.0/pull/4)
- [static texts updated](https://github.com/medusa-ecsc/Medusa-2.0/pull/3)
- [/register moved](https://github.com/medusa-ecsc/Medusa-2.0/pull/2)

</details>

<details>
<summary><strong><a href="https://github.com/niro1-1/notebook-utils">niro1-1/notebook-utils</a></strong></summary>

- [feat: implement rate limiting and unit tests for failure scenarios (#32)](https://github.com/niro1-1/notebook-utils/pull/67)

</details>

<details>
<summary><strong><a href="https://github.com/Open-Source-Projects-KE/LiveEdit">Open-Source-Projects-KE/LiveEdit</a></strong></summary>

- [docs: add contributing guidelines and github templates](https://github.com/Open-Source-Projects-KE/LiveEdit/pull/20)

</details>

<details>
<summary><strong><a href="https://github.com/pyrefly-org/pyrefly">pyrefly-org/pyrefly</a></strong></summary>

- [Fix false positive bad-override when overriding methods using bounded TypeVars](https://github.com/pyrefly-org/pyrefly/pull/4869)
- [Report redundant-condition for class instances without __bool__ or __len__](https://github.com/pyrefly-org/pyrefly/pull/4673)
- [Consider __all__.remove when determining explicit exports](https://github.com/pyrefly-org/pyrefly/pull/4638)
- [Fix stack overflow during subscript inference on recursive type aliases](https://github.com/pyrefly-org/pyrefly/pull/4635)
- [Guard against recursive protocol member checking in __getattr__ self validation](https://github.com/pyrefly-org/pyrefly/pull/4634)
- [Fix stack overflow from recursive Self __call__ resolution](https://github.com/pyrefly-org/pyrefly/pull/4591)
- [Fix deprecation warnings for re-exported symbols](https://github.com/pyrefly-org/pyrefly/pull/4577)
- [Support semantic tokens for format specifiers in logging calls](https://github.com/pyrefly-org/pyrefly/pull/4003)
- [Support multiple glob patterns in sub-config matches](https://github.com/pyrefly-org/pyrefly/pull/3516)

</details>

<details>
<summary><strong><a href="https://github.com/Qiskit/qiskit-serverless">Qiskit/qiskit-serverless</a></strong></summary>

- [Update pinned Docker workload dependencies](https://github.com/Qiskit/qiskit-serverless/pull/2745)
- [gateway: complete QUEUED jobs test in scheduler management commands (#2718)](https://github.com/Qiskit/qiskit-serverless/pull/2719)
- [Docs: fix broken links in README.md (#2716)](https://github.com/Qiskit/qiskit-serverless/pull/2717)
- [client: add unit tests for decorators, enums, loggers, and exception (#2714)](https://github.com/Qiskit/qiskit-serverless/pull/2715)
- [Docs: add missing parameter descriptions in API docstrings (#1462)](https://github.com/Qiskit/qiskit-serverless/pull/2713)
- [client: add unit tests for function, serializers, job_event, serverless_error, and urls](https://github.com/Qiskit/qiskit-serverless/pull/2703)
- [Add copyright notice at top of LICENSE](https://github.com/Qiskit/qiskit-serverless/pull/2701)

</details>

<details>
<summary><strong><a href="https://github.com/SCSSA-UoK/.github">SCSSA-UoK/.github</a></strong></summary>

- [Update README.md](https://github.com/SCSSA-UoK/.github/pull/3)
- [Change greeting from 'Hi there' to 'Welcome'](https://github.com/SCSSA-UoK/.github/pull/2)
- [Create README.md with introductory content](https://github.com/SCSSA-UoK/.github/pull/1)

</details>

<details>
<summary><strong><a href="https://github.com/SCSSA-UoK/project-requests">SCSSA-UoK/project-requests</a></strong></summary>

- [Update Pre-Commit Checklist header format](https://github.com/SCSSA-UoK/project-requests/pull/34)
- [Fix formatting issues in AGENTS.md](https://github.com/SCSSA-UoK/project-requests/pull/33)
- [Update AGENTS.md](https://github.com/SCSSA-UoK/project-requests/pull/31)
- [Update README.md](https://github.com/SCSSA-UoK/project-requests/pull/6)
- [Request: e23-3yp-Smart-Campus](https://github.com/SCSSA-UoK/project-requests/pull/2)
- [sasses](https://github.com/SCSSA-UoK/project-requests/pull/1)

</details>

<details>
<summary><strong><a href="https://github.com/siddhi-io/siddhi-plugin-vscode">siddhi-io/siddhi-plugin-vscode</a></strong></summary>

- [fix: remediate remaining trivy-reported npm vulnerabilities (resolves #41)](https://github.com/siddhi-io/siddhi-plugin-vscode/pull/68)

</details>

<details>
<summary><strong><a href="https://github.com/Termix-SSH/Termix">Termix-SSH/Termix</a></strong></summary>

- [Fix shared snippet folder visibility](https://github.com/Termix-SSH/Termix/pull/981)
- [Fix shared snippet folder visibility](https://github.com/Termix-SSH/Termix/pull/980)
- [Fix SSH port connection bug](https://github.com/Termix-SSH/Termix/pull/975)

</details>

<details>
<summary><strong><a href="https://github.com/wso2/docs-is">wso2/docs-is</a></strong></summary>

- [[Docs] Document invalidation_impl requirement for carbon-cache-sync-manager (#28436)](https://github.com/wso2/docs-is/pull/6333)
- [Document Password Expired User Identification API and fix truncated tutorial Step 3](https://github.com/wso2/docs-is/pull/6332)

</details>

<details>
<summary><strong><a href="https://github.com/wso2/fhir-server">wso2/fhir-server</a></strong></summary>

- [fix(handler): reflect release version in capability statement software section](https://github.com/wso2/fhir-server/pull/56)

</details>

<details>
<summary><strong><a href="https://github.com/wso2/open-healthcare-prebuilt-services">wso2/open-healthcare-prebuilt-services</a></strong></summary>

- [Upgrade Ballerina distribution to 2201.13.4 and restore pinned package dependencies (#189)](https://github.com/wso2/open-healthcare-prebuilt-services/pull/190)

</details>

<details>
<summary><strong><a href="https://github.com/wso2/reference-implementation-cms0057f">wso2/reference-implementation-cms0057f</a></strong></summary>

- [Add server-side search and status filtering to getPdexDataRequests API (#271)](https://github.com/wso2/reference-implementation-cms0057f/pull/313)

</details>

<details>
<summary><strong><a href="https://github.com/wso2/wso2-cli">wso2/wso2-cli</a></strong></summary>

- [fix(install): serialize module activation with an advisory file lock](https://github.com/wso2/wso2-cli/pull/241)
- [ci(release): verify live Pages deployment to catch deduplicated catalog releases (#209)](https://github.com/wso2/wso2-cli/pull/214)
- [fix(catalog): check shell compatibility range during module selection](https://github.com/wso2/wso2-cli/pull/213)

</details>

</details>
