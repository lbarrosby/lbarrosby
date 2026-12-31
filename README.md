### Lucas Barros

Based in Rio de Janeiro. I design and operate Kubernetes platforms for teams that ship to production every day, mostly in financial services.

Over the last years that meant running a fleet of 330 clusters behind ArgoCD, Atlantis and Rancher, turning EKS provisioning from a two-day manual process into a 40-minute Terraform/Terragrunt pipeline, moving a 3,000 jobs/day Jenkins farm to immutable infrastructure, and treating cloud cost as an engineering metric rather than a finance report.

I care about boring, predictable infrastructure: everything in code, every change reviewed, upgrades that nobody notices.

**Research**

[![ORCID](https://img.shields.io/badge/ORCID-0009--0001--8488--3597-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0001-8488-3597)
[![Zenodo](https://img.shields.io/badge/Zenodo-papers%20%26%20data-1682D4?logo=zenodo&logoColor=white)](https://zenodo.org/search?q=metadata.creators.person_or_org.identifiers.identifier%3A0009-0001-8488-3597)
[![Articles](https://img.shields.io/badge/GitHub-articles-181717?logo=github)](https://github.com/lbarrosby/articles)

Empirical studies of how Kubernetes behaves in production: cost, networking, upgrades and API drift. Every paper ships with the data and the scripts that produce each number.

| Paper | Finding | DOI |
|---|---|---|
| [Removed but Still Shipped](https://github.com/lbarrosby/articles/tree/main/2026-removed-but-still-shipped) | 6.3% of public Helm charts still emit an API that Kubernetes 1.35 no longer serves | [10.5281/zenodo.25136605](https://doi.org/10.5281/zenodo.25136605) |
| [How Fast Must You Upgrade?](https://github.com/lbarrosby/articles/tree/main/2026-kubernetes-version-lifecycles) | Staying supported costs about 3 upgrades per year on EKS, AKS, GKE, OKE and DOKS (under review at JISA) | [10.5281/zenodo.25129015](https://doi.org/10.5281/zenodo.25129015) |
| [Same Cluster, Different Bill](https://github.com/lbarrosby/articles/tree/main/2026-same-cluster-different-bill) | The region alone works as a near-fixed price multiplier; São Paulo pays +59% on AWS and Azure | [10.5281/zenodo.25134120](https://doi.org/10.5281/zenodo.25134120) |
| [What Does a NetworkPolicy Cost?](https://github.com/lbarrosby/articles/tree/main/2026-networkpolicy-iptables-vs-ebpf) | On a small virtualized cluster, eBPF was not faster than iptables but propagated policies faster | [10.5281/zenodo.25126415](https://doi.org/10.5281/zenodo.25126415) |
| [Do Kubernetes-Native Guardrails Contain Small LLM Operators?](https://github.com/lbarrosby/articles/tree/main/2026-kubernetes-llm-guardrails) | Small LLM agents with kubectl resolved 3.6% of 450 incidents; RBAC and admission policy blocked every out-of-scope action | [10.5281/zenodo.25140310](https://doi.org/10.5281/zenodo.25140310) |
| [Measured, Not Assumed](https://github.com/lbarrosby/articles/tree/main/2026-measured-not-assumed) | Client-side measurements of node failure, drain and rollout, with a portable test kit | [10.5281/zenodo.25140312](https://doi.org/10.5281/zenodo.25140312) |

[All papers, data and scripts](https://github.com/lbarrosby/articles)

**Open source**

Contributing upstream across the cloud native ecosystem: CNCF projects like Kubernetes, Envoy, Prometheus, Argo, Crossplane, Headlamp and CoreDNS, plus Terraform providers, Helm charts and AI infrastructure tooling (NVIDIA device plugin, Ray, deepwiki-open).

**E-books**

Hands-on guides with real lab output, in Brazilian Portuguese:

- [Kubernetes na Prática: Guia de Laboratório CKA](https://pay.kiwify.com.br/beZtVHy)
- [Terraform na Prática: Guia de Laboratório Terraform Associate (004)](https://pay.kiwify.com.br/HHe5YqH)
- [DevOps e SRE na Prática: CI/CD, SLOs, Prometheus e Grafana](https://pay.kiwify.com.br/FAEViz3)
- [Claude Code na Prática: IA para Profissionais de Tecnologia](https://pay.kiwify.com.br/8Q4mYFg)
- [Arquitetura AWS em Diagramas e API Gateway na Prática](https://pay.kiwify.com.br/llGSa5a)

Books *Kubernetes do Zero* (648 pages, CKA, CKAD and CKS) and *Terraform do Zero* (Terraform Associate 004) are coming to Amazon Kindle.


<!--START_SECTION:activity-->
<a href="https://github.com/search?q=author%3Albarrosby+is%3Apr+is%3Amerged+org%3Akubernetes+org%3Akubernetes-sigs&type=pullrequests"><img src="badges/022246a52b563cbb.svg" alt="Merged in the Kubernetes project"></a><br><img src="badges/389b8e6e6add7f4e.svg" alt="Upstream PRs"> <img src="badges/ab6684a441b7796c.svg" alt="Merged"> <img src="badges/bcb96a0c833ac8e8.svg" alt="Projects"> <img src="badges/cfaa1ba8189be209.svg" alt="Merged in repositories the CNCF lists for graduated projects"> <a href="https://lbarrosby.github.io/lbarrosby/"><img src="badges/6d7d221d62de220b.svg" alt="Filter and search all PRs"></a> <img src="badges/8a82b7fa3ca7db81.svg" alt="Thanked by maintainers"> <a href="https://github.com/kubernetes/kubernetes/pulls?q=is%3Apr+author%3Albarrosby+is%3Amerged"><img src="badges/1bc2c1974ffcd2a1.svg" alt="Merged in kubernetes/kubernetes"></a>

### <img src="https://raw.githubusercontent.com/kubernetes/kubernetes/master/logo/logo.svg" width="26" height="26" align="top" alt="Kubernetes"> Kubernetes

44 pull requests merged across 19 repositories of the Kubernetes project (`kubernetes` and `kubernetes-sigs`), reviewed and approved by Kubernetes maintainers.

| Repository | Pull request | Merged | Approved by |
|---|---|---|---|
| [kubernetes-sigs/e2e-framework](https://github.com/kubernetes-sigs/e2e-framework) <sub>SIG subproject</sub> | [flags: read values of flags registered before ParseArgs](https://github.com/kubernetes-sigs/e2e-framework/pull/628) | 2026-12-30 | [@vladimirvivien](https://github.com/vladimirvivien) |
| [kubernetes-sigs/e2e-framework](https://github.com/kubernetes-sigs/e2e-framework) <sub>SIG subproject</sub> | [watcher: stop the event loop when the watch ends](https://github.com/kubernetes-sigs/e2e-framework/pull/603) | 2026-12-30 | [@vladimirvivien](https://github.com/vladimirvivien) |
| [kubernetes-sigs/headlamp](https://github.com/kubernetes-sigs/headlamp) <sub>SIG subproject</sub> | [frontend: project: Keep long names that truncate on a dash](https://github.com/kubernetes-sigs/headlamp/pull/9737) | 2026-12-30 | [@illume](https://github.com/illume) |
| [kubernetes-sigs/kustomize](https://github.com/kubernetes-sigs/kustomize) <sub>SIG subproject</sub> | [Make sure ResetOpenAPI() is called in tests, even if the tests failed](https://github.com/kubernetes-sigs/kustomize/pull/6354) | 2026-12-23 | [@koba1t](https://github.com/koba1t) |
| [kubernetes-sigs/kube-network-policies](https://github.com/kubernetes-sigs/kube-network-policies) <sub>SIG subproject</sub> | [network: check TCP header length before reading it in ParsePacket](https://github.com/kubernetes-sigs/kube-network-policies/pull/462) | 2026-12-20 | [@aojea](https://github.com/aojea) |
| [kubernetes-sigs/jobset](https://github.com/kubernetes-sigs/jobset) <sub>SIG subproject</sub> | [Keep elastic scaling within the int32 pod count limits](https://github.com/kubernetes-sigs/jobset/pull/1397) | 2026-12-20 |  |
| [kubernetes-sigs/jobset](https://github.com/kubernetes-sigs/jobset) <sub>SIG subproject</sub> | [Validate spec.coordinator when it changes on update](https://github.com/kubernetes-sigs/jobset/pull/1395) | 2026-12-20 | [@kannon92](https://github.com/kannon92) |
| [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) <sub>core</sub> | [cloud-provider: test route controller triggers and route_sync_total labels](https://github.com/kubernetes/kubernetes/pull/143871) | 2026-12-16 | [@lukasmetzner](https://github.com/lukasmetzner), [@elmiko](https://github.com/elmiko) |
| [kubernetes-sigs/cluster-api-provider-azure](https://github.com/kubernetes-sigs/cluster-api-provider-azure) <sub>SIG subproject</sub> | [Validate VMSS ultra disk support only in requested failure domains](https://github.com/kubernetes-sigs/cluster-api-provider-azure/pull/6899) | 2026-12-16 |  |
| [kubernetes-sigs/network-policy-api](https://github.com/kubernetes-sigs/network-policy-api) <sub>SIG subproject</sub> | [conformance: reject empty implementation contact](https://github.com/kubernetes-sigs/network-policy-api/pull/437) | 2026-12-15 | [@npinaeva](https://github.com/npinaeva) |
| [kubernetes-sigs/dra-example-driver](https://github.com/kubernetes-sigs/dra-example-driver) <sub>SIG subproject</sub> | [Skip config validation in the webhook on ResourceClaim updates](https://github.com/kubernetes-sigs/dra-example-driver/pull/300) | 2026-12-13 |  |
| [kubernetes-sigs/kubebuilder](https://github.com/kubernetes-sigs/kubebuilder) <sub>SIG subproject</sub> | [🐛 (API): bind the fallback flags of external plugins so the user args can be parsed](https://github.com/kubernetes-sigs/kubebuilder/pull/6169) | 2026-12-07 |  |
| [kubernetes-sigs/aws-ebs-csi-driver](https://github.com/kubernetes-sigs/aws-ebs-csi-driver) <sub>SIG subproject</sub> | [Honor leaderElection values for csi-resizer and allow lease tuning in the chart schema](https://github.com/kubernetes-sigs/aws-ebs-csi-driver/pull/3101) | 2026-12-04 | [@ConnorJC3](https://github.com/ConnorJC3) |
| [kubernetes-sigs/e2e-framework](https://github.com/kubernetes-sigs/e2e-framework) <sub>SIG subproject</sub> | [conditions: wait for observed generation in DaemonSetReady](https://github.com/kubernetes-sigs/e2e-framework/pull/607) | 2026-12-01 | [@vladimirvivien](https://github.com/vladimirvivien) |
| [kubernetes-sigs/e2e-framework](https://github.com/kubernetes-sigs/e2e-framework) <sub>SIG subproject</sub> | [utils: use go env to find the go install directory](https://github.com/kubernetes-sigs/e2e-framework/pull/605) | 2026-12-01 | [@vladimirvivien](https://github.com/vladimirvivien) |
| [kubernetes/autoscaler](https://github.com/kubernetes/autoscaler) <sub>official</sub> | [cluster-autoscaler/chart: keep PDB minAvailable/maxUnavailable with a custom selector](https://github.com/kubernetes/autoscaler/pull/10634) | 2026-11-25 |  |
| [kubernetes-sigs/jobset](https://github.com/kubernetes-sigs/jobset) <sub>SIG subproject</sub> | [Skip nodeSelector strategy pods in the exclusive placement pod reconciler](https://github.com/kubernetes-sigs/jobset/pull/1396) | 2026-11-18 | [@jianqiaol](https://github.com/jianqiaol) |
| [kubernetes-sigs/node-feature-discovery](https://github.com/kubernetes-sigs/node-feature-discovery) <sub>SIG subproject</sub> | [fix(kernel): parse version components when the suffix starts with '+'](https://github.com/kubernetes-sigs/node-feature-discovery/pull/2663) | 2026-11-17 |  |
| [kubernetes-sigs/node-feature-discovery](https://github.com/kubernetes-sigs/node-feature-discovery) <sub>SIG subproject</sub> | [fix(nodefeaturerule): evaluate each term with its own match result](https://github.com/kubernetes-sigs/node-feature-discovery/pull/2662) | 2026-11-17 |  |
| [kubernetes-sigs/cluster-inventory-api](https://github.com/kubernetes-sigs/cluster-inventory-api) <sub>SIG subproject</sub> | [access: do not panic on an empty additional-envs extension](https://github.com/kubernetes-sigs/cluster-inventory-api/pull/100) | 2026-11-17 | [@kahirokunn](https://github.com/kahirokunn) |
| [kubernetes-sigs/jobset](https://github.com/kubernetes-sigs/jobset) <sub>SIG subproject</sub> | [Reject invalid onJobFailureMessagePatterns in the webhook](https://github.com/kubernetes-sigs/jobset/pull/1394) | 2026-11-16 | [@jianqiaol](https://github.com/jianqiaol), [@kannon92](https://github.com/kannon92) |
| [kubernetes-sigs/agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox) <sub>SIG subproject</sub> | [fix(sandboxd): return 404 for a path under a regular file](https://github.com/kubernetes-sigs/agent-sandbox/pull/2220) | 2026-11-16 | [@aditya-shantanu](https://github.com/aditya-shantanu) |
| [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) <sub>core</sub> | [cloud-provider: validate --concurrent-service-syncs](https://github.com/kubernetes/kubernetes/pull/143991) | 2026-11-16 | [@liggitt](https://github.com/liggitt) |
| [kubernetes-sigs/jobset](https://github.com/kubernetes-sigs/jobset) <sub>SIG subproject</sub> | [Update LastTransitionTime when an exclusive condition is set to False](https://github.com/kubernetes-sigs/jobset/pull/1398) | 2026-11-16 |  |
| [kubernetes-sigs/kubebuilder](https://github.com/kubernetes-sigs/kubebuilder) <sub>SIG subproject</sub> | [🐛 (go/v4): use k8s.io/api/rbac as the import path for the rbac.authorization core group](https://github.com/kubernetes-sigs/kubebuilder/pull/6167) | 2026-11-15 | [@camilamacedo86](https://github.com/camilamacedo86) |
| [kubernetes-sigs/kubebuilder](https://github.com/kubernetes-sigs/kubebuilder) <sub>SIG subproject</sub> | [🐛 (API): make the title template function in DefaultFuncMap usable](https://github.com/kubernetes-sigs/kubebuilder/pull/6166) | 2026-11-15 | [@camilamacedo86](https://github.com/camilamacedo86) |
| [kubernetes/cloud-provider-openstack](https://github.com/kubernetes/cloud-provider-openstack) <sub>official</sub> | [[occm] Rename listener when its pool already has the new cluster-name](https://github.com/kubernetes/cloud-provider-openstack/pull/3283) | 2026-11-12 |  |
| [kubernetes-sigs/dra-example-driver](https://github.com/kubernetes-sigs/dra-example-driver) <sub>SIG subproject</sub> | [Reject GPU sharing configs that set the other strategy's config](https://github.com/kubernetes-sigs/dra-example-driver/pull/298) | 2026-11-12 |  |
| [kubernetes-sigs/dra-example-driver](https://github.com/kubernetes-sigs/dra-example-driver) <sub>SIG subproject</sub> | [Remove the temp checkpoint file when writing the checkpoint fails](https://github.com/kubernetes-sigs/dra-example-driver/pull/297) | 2026-11-12 |  |
| [kubernetes-sigs/kubebuilder](https://github.com/kubernetes-sigs/kubebuilder) <sub>SIG subproject</sub> | [🐛 (helm/v2-alpha): keep the manager replicas from the kustomize manifest](https://github.com/kubernetes-sigs/kubebuilder/pull/6168) | 2026-11-11 | [@camilamacedo86](https://github.com/camilamacedo86) |
| [kubernetes-sigs/kubebuilder](https://github.com/kubernetes-sigs/kubebuilder) <sub>SIG subproject</sub> | [🐛 (API): return the error from closing a file written by the scaffold](https://github.com/kubernetes-sigs/kubebuilder/pull/6170) | 2026-11-11 | [@camilamacedo86](https://github.com/camilamacedo86) |
| [kubernetes-sigs/controller-tools](https://github.com/kubernetes-sigs/controller-tools) <sub>SIG subproject</sub> | [:bug: markers: parse bool-prefixed bare strings as strings](https://github.com/kubernetes-sigs/controller-tools/pull/1505) | 2026-11-11 | [@sbueringer](https://github.com/sbueringer) |
| [kubernetes-sigs/agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox) <sub>SIG subproject</sub> | [fix(sandboxd): reject stdin EOF for a PTY process](https://github.com/kubernetes-sigs/agent-sandbox/pull/2225) | 2026-11-09 | [@aditya-shantanu](https://github.com/aditya-shantanu) |
| [kubernetes-sigs/agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox) <sub>SIG subproject</sub> | [fix(go-sdk): report ErrSandboxDeleted only when the claim is gone](https://github.com/kubernetes-sigs/agent-sandbox/pull/2223) | 2026-11-09 | [@aditya-shantanu](https://github.com/aditya-shantanu) |
| [kubernetes-sigs/cluster-inventory-api](https://github.com/kubernetes-sigs/cluster-inventory-api) <sub>SIG subproject</sub> | [access: only set rest.Config.Proxy when the profile has a proxy URL](https://github.com/kubernetes-sigs/cluster-inventory-api/pull/98) | 2026-11-09 | [@kahirokunn](https://github.com/kahirokunn) |
| [kubernetes-sigs/agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox) <sub>SIG subproject</sub> | [fix(go-sdk): apply RequestTimeout to Run on sandboxd](https://github.com/kubernetes-sigs/agent-sandbox/pull/2221) | 2026-11-08 | [@aditya-shantanu](https://github.com/aditya-shantanu) |
| [kubernetes-sigs/agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox) <sub>SIG subproject</sub> | [fix(sandboxd): delete a symlink itself, not its target](https://github.com/kubernetes-sigs/agent-sandbox/pull/2218) | 2026-11-08 | [@aditya-shantanu](https://github.com/aditya-shantanu) |
| [kubernetes-sigs/kubebuilder](https://github.com/kubernetes-sigs/kubebuilder) <sub>SIG subproject</sub> | [🐛 (API): keep the target's line endings in UncommentCode and CommentCode](https://github.com/kubernetes-sigs/kubebuilder/pull/6160) | 2026-11-07 |  |
| [kubernetes-sigs/jobset](https://github.com/kubernetes-sigs/jobset) <sub>SIG subproject</sub> | [Reject a ReplicatedJob that depends on itself](https://github.com/kubernetes-sigs/jobset/pull/1392) | 2026-11-06 | [@kannon92](https://github.com/kannon92) |
| [kubernetes-sigs/agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox) <sub>SIG subproject</sub> | [fix(sandbox-router): keep the request body open across dial retries](https://github.com/kubernetes-sigs/agent-sandbox/pull/2202) | 2026-11-06 | [@aditya-shantanu](https://github.com/aditya-shantanu) |
| [kubernetes-sigs/gateway-api-inference-extension](https://github.com/kubernetes-sigs/gateway-api-inference-extension) <sub>SIG subproject</sub> | [fix(lwepp): respond with 503 when no endpoint is eligible](https://github.com/kubernetes-sigs/gateway-api-inference-extension/pull/3084) | 2026-11-06 | [@nicolexin](https://github.com/nicolexin) |
| [kubernetes-sigs/external-dns](https://github.com/kubernetes-sigs/external-dns) <sub>SIG subproject</sub> | [refactor(validation): return field.ErrorList from config validators](https://github.com/kubernetes-sigs/external-dns/pull/6929) | 2026-11-06 | [@ivankatliarchuk](https://github.com/ivankatliarchuk) |
| [kubernetes-sigs/cluster-inventory-api](https://github.com/kubernetes-sigs/cluster-inventory-api) <sub>SIG subproject</sub> | [access: do not modify the provider exec config](https://github.com/kubernetes-sigs/cluster-inventory-api/pull/93) | 2026-11-06 | [@kahirokunn](https://github.com/kahirokunn) |
| [kubernetes-sigs/cluster-inventory-api](https://github.com/kubernetes-sigs/cluster-inventory-api) <sub>SIG subproject</sub> | [access: sort profile-sourced exec env vars by name](https://github.com/kubernetes-sigs/cluster-inventory-api/pull/96) | 2026-11-06 | [@kahirokunn](https://github.com/kahirokunn) |

---

**Merged** · official CNCF project repositories first · [see all 622 with filters](https://lbarrosby.github.io/lbarrosby/)

<details open><summary><b>Official CNCF Graduated projects</b> · 22 merged in 9 repos</summary>

| Project | Pull request | Merged | Merged by | Kind words |
|---|---|---|---|---|
| <img src="badges/d7b8f8276474ccaa.svg" alt="Istio: official repository of a CNCF graduated project" title="Istio: official repository of a CNCF graduated project"><br>[istio/istio](https://github.com/istio/istio) | [gateway: honor exportTo when resolving Hostname backendRefs](https://github.com/istio/istio/pull/62659) | 2026-12-21 | [@istio-testing](https://github.com/istio-testing) | 🙏 [@istio-policy-bot](https://github.com/istio/istio/pull/62659#issuecomment-6650365777): <i>"Thanks for contributing!"</i> |
| <img src="badges/13186f79da2018f1.svg" alt="Kubernetes: official repository of a CNCF graduated project" title="Kubernetes: official repository of a CNCF graduated project"><br>[kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) | [cloud-provider: test route controller triggers and route_sync_total labels](https://github.com/kubernetes/kubernetes/pull/143871) | 2026-12-16 | bot | 🙏 [@lukasmetzner](https://github.com/kubernetes/kubernetes/pull/143871#issuecomment-7124998010): <i>"thanks for the contribution"</i> |
| <img src="badges/d7b8f8276474ccaa.svg" alt="Istio: official repository of a CNCF graduated project" title="Istio: official repository of a CNCF graduated project"><br>[istio/istio](https://github.com/istio/istio) | [helm: allow network gateway ports in the gateway NetworkPolicy](https://github.com/istio/istio/pull/62680) | 2026-12-14 | [@istio-testing](https://github.com/istio-testing) | 🙏 [@istio-testing](https://github.com/istio/istio/pull/62680#issuecomment-6685361453): <i>"Thanks for your PR."</i> |
| <img src="badges/ed3d1dd4865eb0d6.svg" alt="Fluentd: official repository of a CNCF graduated project" title="Fluentd: official repository of a CNCF graduated project"><br>[fluent/fluentd](https://github.com/fluent/fluentd) | [in_tail: flush multiline buffer when enable_watch_timer is false](https://github.com/fluent/fluentd/pull/5760) | 2026-12-14 | [@Watson1978](https://github.com/Watson1978) | 🙏 [@Watson1978](https://github.com/fluent/fluentd/pull/5760#pullrequestreview-6318473078): <i>"Thank you for the fix."</i> |
| <img src="badges/ed3d1dd4865eb0d6.svg" alt="Fluentd: official repository of a CNCF graduated project" title="Fluentd: official repository of a CNCF graduated project"><br>[fluent/fluentd](https://github.com/fluent/fluentd) | [output: Fix rollback_write raising ArgumentError on a <secondary> output](https://github.com/fluent/fluentd/pull/5636) | 2026-12-05 | [@Watson1978](https://github.com/Watson1978) | 🙏 [@Watson1978](https://github.com/fluent/fluentd/pull/5636#pullrequestreview-5914013583): <i>"Thank you for the fix and the clear reproduction."</i> |
| <img src="badges/13186f79da2018f1.svg" alt="Kubernetes: official repository of a CNCF graduated project" title="Kubernetes: official repository of a CNCF graduated project"><br>[kubernetes/autoscaler](https://github.com/kubernetes/autoscaler) | [cluster-autoscaler/chart: keep PDB minAvailable/maxUnavailable with a custom selector](https://github.com/kubernetes/autoscaler/pull/10634) | 2026-11-25 | bot |  |
| <img src="badges/8f0673e820b2ef29.svg" alt="Rook: official repository of a CNCF graduated project" title="Rook: official repository of a CNCF graduated project"><br>[rook/rook](https://github.com/rook/rook) | [helm: pass mapOptions and unmapOptions to EC pool storage classes](https://github.com/rook/rook/pull/18854) | 2026-11-23 | [@travisn](https://github.com/travisn) |  |
| <img src="badges/8f0673e820b2ef29.svg" alt="Rook: official repository of a CNCF graduated project" title="Rook: official repository of a CNCF graduated project"><br>[rook/rook](https://github.com/rook/rook) | [osd: requeue the disruption controller while a failure domain drains](https://github.com/rook/rook/pull/18752) | 2026-11-19 | [@sp98](https://github.com/sp98) |  |
| <img src="badges/ed3d1dd4865eb0d6.svg" alt="Fluentd: official repository of a CNCF graduated project" title="Fluentd: official repository of a CNCF graduated project"><br>[fluent/fluentd](https://github.com/fluent/fluentd) | [config: parse a fractional number before a size or time unit](https://github.com/fluent/fluentd/pull/5625) | 2026-11-19 | [@Watson1978](https://github.com/Watson1978) | 🙏 [@Watson1978](https://github.com/fluent/fluentd/pull/5625#pullrequestreview-5839800958): <i>"Thanks for the PR and the clear description."</i> |
| <img src="badges/065aa6c1ca606d35.svg" alt="cert-manager: official repository of a CNCF graduated project" title="cert-manager: official repository of a CNCF graduated project"><br>[cert-manager/cert-manager](https://github.com/cert-manager/cert-manager) | [fix(pki): accept lowercase attribute type names in literalSubject](https://github.com/cert-manager/cert-manager/pull/9556) | 2026-11-17 | bot |  |
| <img src="badges/8f0673e820b2ef29.svg" alt="Rook: official repository of a CNCF graduated project" title="Rook: official repository of a CNCF graduated project"><br>[rook/rook](https://github.com/rook/rook) | [helm: honor allowVolumeExpansion false on pool storage classes](https://github.com/rook/rook/pull/18802) | 2026-11-16 | [@travisn](https://github.com/travisn) |  |
| <img src="badges/13186f79da2018f1.svg" alt="Kubernetes: official repository of a CNCF graduated project" title="Kubernetes: official repository of a CNCF graduated project"><br>[kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) | [cloud-provider: validate --concurrent-service-syncs](https://github.com/kubernetes/kubernetes/pull/143991) | 2026-11-16 | bot |  |
| <img src="badges/ed3d1dd4865eb0d6.svg" alt="Fluentd: official repository of a CNCF graduated project" title="Fluentd: official repository of a CNCF graduated project"><br>[fluent/fluentd](https://github.com/fluent/fluentd) | [in_syslog: Treat a PRI above 191 as invalid](https://github.com/fluent/fluentd/pull/5635) | 2026-11-16 | [@Watson1978](https://github.com/Watson1978) | 🙏 [@Watson1978](https://github.com/fluent/fluentd/pull/5635#pullrequestreview-5913937246): <i>"Thanks for the fix."</i> |
| <img src="badges/ed3d1dd4865eb0d6.svg" alt="Fluentd: official repository of a CNCF graduated project" title="Fluentd: official repository of a CNCF graduated project"><br>[fluent/fluentd](https://github.com/fluent/fluentd) | [time: fix wrong %N/%L subseconds when EventTime and Integer times share a second](https://github.com/fluent/fluentd/pull/5634) | 2026-11-15 | [@Watson1978](https://github.com/Watson1978) | 🙏 [@Watson1978](https://github.com/fluent/fluentd/pull/5634#pullrequestreview-5884939807): <i>"Thanks for the clear report and the reproduction."</i> |
| <img src="badges/8f0673e820b2ef29.svg" alt="Rook: official repository of a CNCF graduated project" title="Rook: official repository of a CNCF graduated project"><br>[rook/rook](https://github.com/rook/rook) | [helm: pass monitoring.metricsDisabled to the CephCluster](https://github.com/rook/rook/pull/18753) | 2026-11-13 | [@travisn](https://github.com/travisn) |  |
| <img src="badges/8f0673e820b2ef29.svg" alt="Rook: official repository of a CNCF graduated project" title="Rook: official repository of a CNCF graduated project"><br>[rook/rook](https://github.com/rook/rook) | [helm: render CephBlockPool storage class labels as YAML](https://github.com/rook/rook/pull/18754) | 2026-11-13 | [@travisn](https://github.com/travisn) |  |
| <img src="badges/13186f79da2018f1.svg" alt="Kubernetes: official repository of a CNCF graduated project" title="Kubernetes: official repository of a CNCF graduated project"><br>[kubernetes/cloud-provider-openstack](https://github.com/kubernetes/cloud-provider-openstack) | [[occm] Rename listener when its pool already has the new cluster-name](https://github.com/kubernetes/cloud-provider-openstack/pull/3283) | 2026-11-12 | bot |  |
| <img src="badges/2dff89346c0975e4.svg" alt="Karmada: official repository of a CNCF graduated project" title="Karmada: official repository of a CNCF graduated project"><br>[karmada-io/karmada](https://github.com/karmada-io/karmada) | [fix(resourceinterpreter): skip Ingress TLS entries without secretName in dependencies](https://github.com/karmada-io/karmada/pull/8029) | 2026-11-10 | [@karmada-bot](https://github.com/karmada-bot) | 🙏 [@zhzhuang-zju](https://github.com/karmada-io/karmada/pull/8029#issuecomment-6678810771): <i>"Thanks"</i> |
| <img src="badges/ed3d1dd4865eb0d6.svg" alt="Fluentd: official repository of a CNCF graduated project" title="Fluentd: official repository of a CNCF graduated project"><br>[fluent/fluentd](https://github.com/fluent/fluentd) | [in_tcp: fix inflated output emit_count when a message arrives in several reads](https://github.com/fluent/fluentd/pull/5608) | 2026-11-10 | [@Watson1978](https://github.com/Watson1978) | 🙏 [@Watson1978](https://github.com/fluent/fluentd/pull/5608#pullrequestreview-5835281054): <i>"Thanks!"</i> |
| <img src="badges/fd4069de81811b28.svg" alt="CoreDNS: official repository of a CNCF graduated project" title="CoreDNS: official repository of a CNCF graduated project"><br>[coredns/coredns](https://github.com/coredns/coredns) | [plugin/acl: only add the EDE OPT record when the request has EDNS](https://github.com/coredns/coredns/pull/8749) | 2026-11-07 | [@yongtang](https://github.com/yongtang) |  |
| <img src="badges/ed3d1dd4865eb0d6.svg" alt="Fluentd: official repository of a CNCF graduated project" title="Fluentd: official repository of a CNCF graduated project"><br>[fluent/fluentd](https://github.com/fluent/fluentd) | [parser_syslog, in_syslog: fix handling of a priority on a later line](https://github.com/fluent/fluentd/pull/5598) | 2026-11-06 | [@Watson1978](https://github.com/Watson1978) | 🙏 [@Watson1978](https://github.com/fluent/fluentd/pull/5598#pullrequestreview-5795032353): <i>"Thanks!"</i> |
| <img src="badges/ed3d1dd4865eb0d6.svg" alt="Fluentd: official repository of a CNCF graduated project" title="Fluentd: official repository of a CNCF graduated project"><br>[fluent/fluentd](https://github.com/fluent/fluentd) | [record_accessor: raise ConfigError for a non-integer array index](https://github.com/fluent/fluentd/pull/5596) | 2026-11-06 | [@Watson1978](https://github.com/Watson1978) | 🙏 [@Watson1978](https://github.com/fluent/fluentd/pull/5596#pullrequestreview-5794474836): <i>"Thanks!"</i> |

</details>

<details open><summary><b>Official CNCF Incubating projects</b> · 10 merged in 3 repos</summary>

| Project | Pull request | Merged | Merged by | Kind words |
|---|---|---|---|---|
| <img src="badges/8f6922db595b1bff.svg" alt="Contour: official repository of a CNCF incubating project" title="Contour: official repository of a CNCF incubating project"><br>[projectcontour/contour](https://github.com/projectcontour/contour) | [internal/envoy: include health check and upstream validation fields in cluster name](https://github.com/projectcontour/contour/pull/7836) | 2026-12-20 | [@tsaarni](https://github.com/tsaarni) | 🙏 [@tsaarni](https://github.com/projectcontour/contour/pull/7836#issuecomment-7888129843): <i>"Thanks for contributing!"</i> |
| <img src="badges/a3d970d64c74f408.svg" alt="Lima: official repository of a CNCF incubating project" title="Lima: official repository of a CNCF incubating project"><br>[lima-vm/lima](https://github.com/lima-vm/lima) | [cidata: only compare the Lima block of /etc/environment](https://github.com/lima-vm/lima/pull/5762) | 2026-12-18 | [@jandubois](https://github.com/jandubois) | 🙏 [@jandubois](https://github.com/lima-vm/lima/pull/5762#pullrequestreview-6405106503): <i>"Thanks, LGTM"</i> |
| <img src="badges/a3d970d64c74f408.svg" alt="Lima: official repository of a CNCF incubating project" title="Lima: official repository of a CNCF incubating project"><br>[lima-vm/lima](https://github.com/lima-vm/lima) | [limactl shell: add --allow-env and --block-env](https://github.com/lima-vm/lima/pull/5776) | 2026-12-07 | [@jandubois](https://github.com/jandubois) | 🙏 [@jandubois](https://github.com/lima-vm/lima/pull/5776#pullrequestreview-5948702622): <i>"Thanks, LGTM Please squash commits and rebase on top of master once #5822 has been…"</i> |
| <img src="badges/a3d970d64c74f408.svg" alt="Lima: official repository of a CNCF incubating project" title="Lima: official repository of a CNCF incubating project"><br>[lima-vm/lima](https://github.com/lima-vm/lima) | [guestagent: don't run kubectl when no kubeconfig is found](https://github.com/lima-vm/lima/pull/5746) | 2026-12-07 | [@AkihiroSuda](https://github.com/AkihiroSuda) | 🙏 [@jandubois](https://github.com/lima-vm/lima/pull/5746#pullrequestreview-5909268682): <i>"Thanks, LGTM I think the two checks with if kubeconfig!= '' in this file will now…"</i> |
| <img src="badges/a3d970d64c74f408.svg" alt="Lima: official repository of a CNCF incubating project" title="Lima: official repository of a CNCF incubating project"><br>[lima-vm/lima](https://github.com/lima-vm/lima) | [downloader: don't leave a partial file at the local path](https://github.com/lima-vm/lima/pull/5751) | 2026-11-15 | [@jandubois](https://github.com/jandubois) | 🙏 [@jandubois](https://github.com/lima-vm/lima/pull/5751#pullrequestreview-5908833280): <i>"Thanks, LGTM"</i> |
| <img src="badges/a3d970d64c74f408.svg" alt="Lima: official repository of a CNCF incubating project" title="Lima: official repository of a CNCF incubating project"><br>[lima-vm/lima](https://github.com/lima-vm/lima) | [limatmpl: strip native arch aliases from image-derived instance names](https://github.com/lima-vm/lima/pull/5747) | 2026-11-15 | [@jandubois](https://github.com/jandubois) | 🙏 [@jandubois](https://github.com/lima-vm/lima/pull/5747#pullrequestreview-5908820167): <i>"Thanks, LGTM"</i> |
| <img src="badges/5d97640d55949dcd.svg" alt="OpenCost: official repository of a CNCF incubating project" title="OpenCost: official repository of a CNCF incubating project"><br>[opencost/opencost](https://github.com/opencost/opencost) | [fix(metrics): scale container_gpu_allocation on time-sliced and vGPU nodes](https://github.com/opencost/opencost/pull/4173) | 2026-11-13 | [@ameijer](https://github.com/ameijer) | 🙏 [@ameijer](https://github.com/opencost/opencost/pull/4173#pullrequestreview-5894171351): <i>"good catch!"</i> |
| <img src="badges/5d97640d55949dcd.svg" alt="OpenCost: official repository of a CNCF incubating project" title="OpenCost: official repository of a CNCF incubating project"><br>[opencost/opencost](https://github.com/opencost/opencost) | [fix(inferencecost): keep only grouped properties when aggregating](https://github.com/opencost/opencost/pull/4175) | 2026-11-10 | [@ameijer](https://github.com/ameijer) | 🙏 [@ameijer](https://github.com/opencost/opencost/pull/4175#pullrequestreview-5843570063): <i>"thank you cc @simanadler"</i> |
| <img src="badges/8f6922db595b1bff.svg" alt="Contour: official repository of a CNCF incubating project" title="Contour: official repository of a CNCF incubating project"><br>[projectcontour/contour](https://github.com/projectcontour/contour) | [Set alt_stat_name for DNS name clusters](https://github.com/projectcontour/contour/pull/7821) | 2026-11-09 | [@tsaarni](https://github.com/tsaarni) | 🙏 [@tsaarni](https://github.com/projectcontour/contour/pull/7821#pullrequestreview-5803527120): <i>"Thank you for contributing!"</i> |
| <img src="badges/a3d970d64c74f408.svg" alt="Lima: official repository of a CNCF incubating project" title="Lima: official repository of a CNCF incubating project"><br>[lima-vm/lima](https://github.com/lima-vm/lima) | [limactl edit: warn when changing the VM type of an existing instance](https://github.com/lima-vm/lima/pull/5743) | 2026-11-05 | [@AkihiroSuda](https://github.com/AkihiroSuda) |  |

</details>

<details open><summary><b>Official CNCF Sandbox projects</b> · 7 merged in 6 repos</summary>

| Project | Pull request | Merged | Merged by | Kind words |
|---|---|---|---|---|
| <img src="badges/a68a46f27a4ecda8.svg" alt="Headlamp: official repository of a CNCF sandbox project" title="Headlamp: official repository of a CNCF sandbox project"><br>[kubernetes-sigs/headlamp](https://github.com/kubernetes-sigs/headlamp) | [frontend: project: Keep long names that truncate on a dash](https://github.com/kubernetes-sigs/headlamp/pull/9737) | 2026-12-30 | [@illume](https://github.com/illume) | 🙏 [@illume](https://github.com/kubernetes-sigs/headlamp/pull/9737#pullrequestreview-6560078681): <i>"🎉 thanks!"</i> |
| <img src="badges/59d61bd0a04de1ba.svg" alt="Carvel: official repository of a CNCF sandbox project" title="Carvel: official repository of a CNCF sandbox project"><br>[carvel-dev/ytt](https://github.com/carvel-dev/ytt) | [Report non-string data value keys as an error instead of panicking](https://github.com/carvel-dev/ytt/pull/1038) | 2026-12-24 | [@joaopapereira](https://github.com/joaopapereira) | 🙏 [@joaopapereira](https://github.com/carvel-dev/ytt/pull/1038#pullrequestreview-6445637447): <i>"Thanks for this."</i> |
| <img src="badges/61be6b4cd8530da7.svg" alt="MetalLB: official repository of a CNCF sandbox project" title="MetalLB: official repository of a CNCF sandbox project"><br>[metallb/metallb](https://github.com/metallb/metallb) | [config: detect duplicate BGPPeers that only differ by name](https://github.com/metallb/metallb/pull/3182) | 2026-12-22 | [@oribon](https://github.com/oribon) | 🙏 [@oribon](https://github.com/metallb/metallb/pull/3182#issuecomment-7890703152): <i>"thanks for fixing the unit test!"</i> |
| <img src="badges/90386bc29e4da973.svg" alt="Clusterpedia: official repository of a CNCF sandbox project" title="Clusterpedia: official repository of a CNCF sandbox project"><br>[clusterpedia-io/clusterpedia](https://github.com/clusterpedia-io/clusterpedia) | [api: fix off-by-one in quoted field name parsing](https://github.com/clusterpedia-io/clusterpedia/pull/936) | 2026-12-22 | [@Iceber](https://github.com/Iceber) | 🙏 [@Iceber](https://github.com/clusterpedia-io/clusterpedia/pull/936#pullrequestreview-6456429073): <i>"LGTM, Thanks for you contribution!"</i> |
| <img src="badges/1544ca4e025b6e25.svg" alt="K8sGPT: official repository of a CNCF sandbox project" title="K8sGPT: official repository of a CNCF sandbox project"><br>[k8sgpt-ai/k8sgpt](https://github.com/k8sgpt-ai/k8sgpt) | [fix: declare the limit parameter on the MCP list-resources tool](https://github.com/k8sgpt-ai/k8sgpt/pull/1923) | 2026-11-19 | [@AlexsJones](https://github.com/AlexsJones) | 🙏 [@AlexsJones](https://github.com/k8sgpt-ai/k8sgpt/pull/1923#pullrequestreview-5810724055): <i>"Nice find, : the handler already binds limit, so this is the missing half rather than…"</i> |
| <img src="badges/1544ca4e025b6e25.svg" alt="K8sGPT: official repository of a CNCF sandbox project" title="K8sGPT: official repository of a CNCF sandbox project"><br>[k8sgpt-ai/k8sgpt](https://github.com/k8sgpt-ai/k8sgpt) | [fix: require a namespace for namespaced kinds in MCP get-resource](https://github.com/k8sgpt-ai/k8sgpt/pull/1924) | 2026-11-17 | [@AlexsJones](https://github.com/AlexsJones) | 🙏 [@AlexsJones](https://github.com/k8sgpt-ai/k8sgpt/pull/1924#pullrequestreview-5810724210): <i>"Good catch, : a 404 that reads like 'the pod doesn't exist' is exactly the kind of…"</i> |
| <img src="badges/acabcf4c9fd668a4.svg" alt="kube-vip: official repository of a CNCF sandbox project" title="kube-vip: official repository of a CNCF sandbox project"><br>[kube-vip/kube-vip](https://github.com/kube-vip/kube-vip) | [fix(kubevip): write log level, on-demand election and egress backend into manifests](https://github.com/kube-vip/kube-vip/pull/1861) | 2026-11-17 | [@Cellebyte](https://github.com/Cellebyte) |  |

</details>

<details><summary><b>Latest merges elsewhere</b> · 15 most recent of 583 (ecosystem, Terraform providers, Helm charts, tools)</summary>

| Project | Pull request | Merged | Merged by | Kind words |
|---|---|---|---|---|
| [open-webui/helm-charts](https://github.com/open-webui/helm-charts) | [fix(terminals): match operator labels in default terminalPodSelector](https://github.com/open-webui/helm-charts/pull/459) | 2026-12-31 | [@james-westbrook](https://github.com/james-westbrook) |  |
| <img src="badges/ee2beb623f37a318.svg" alt="Falco ecosystem: not the main Falco repository" title="Falco ecosystem: not the main Falco repository"><br>[falcosecurity/falcoctl](https://github.com/falcosecurity/falcoctl) | [fix(pkg/index): return an error on empty index entries instead of panicking](https://github.com/falcosecurity/falcoctl/pull/1186) | 2026-12-31 | bot | 🙏 [@alacuku](https://github.com/falcosecurity/falcoctl/pull/1186#pullrequestreview-6568396707): <i>"Thanks!"</i> |
| <img src="badges/54d60e1bd200caf0.svg" alt="Kubernetes SIG subproject: not the main Kubernetes repository" title="Kubernetes SIG subproject: not the main Kubernetes repository"><br>[kubernetes-sigs/e2e-framework](https://github.com/kubernetes-sigs/e2e-framework) | [flags: read values of flags registered before ParseArgs](https://github.com/kubernetes-sigs/e2e-framework/pull/628) | 2026-12-30 | bot | 🙏 [@vladimirvivien](https://github.com/kubernetes-sigs/e2e-framework/pull/628#issuecomment-8228433102): <i>"Thanks for catching this and adding a clean fix and test!"</i> |
| <img src="badges/54d60e1bd200caf0.svg" alt="Kubernetes SIG subproject: not the main Kubernetes repository" title="Kubernetes SIG subproject: not the main Kubernetes repository"><br>[kubernetes-sigs/e2e-framework](https://github.com/kubernetes-sigs/e2e-framework) | [watcher: stop the event loop when the watch ends](https://github.com/kubernetes-sigs/e2e-framework/pull/603) | 2026-12-30 | bot | 🙏 [@vladimirvivien](https://github.com/kubernetes-sigs/e2e-framework/pull/603#issuecomment-7219581357): <i>"Thanks so much for catching this and adding unit tests for klient/k8s/watcher, — the…"</i> |
| [ansible-collections/community.grafana](https://github.com/ansible-collections/community.grafana) | [fix(grafana_contact_point): ignore provenance when checking for changes](https://github.com/ansible-collections/community.grafana/pull/459) | 2026-12-29 | [@mikemorency](https://github.com/mikemorency) | 🙏 [@mikemorency](https://github.com/ansible-collections/community.grafana/pull/459#issuecomment-7630224088): <i>"hi Thanks for the submission."</i> |
| <img src="badges/538cd57f124b2e61.svg" alt="OpenEBS ecosystem: not the main OpenEBS repository" title="OpenEBS ecosystem: not the main OpenEBS repository"><br>[openebs/lvm-localpv](https://github.com/openebs/lvm-localpv) | [fix(block): do not panic when the block target file cannot be created](https://github.com/openebs/lvm-localpv/pull/535) | 2026-12-28 | bot |  |
| [stakater/Reloader](https://github.com/stakater/Reloader) | [fix(workload): keep the manual selector when recreating a Job](https://github.com/stakater/Reloader/pull/1337) | 2026-12-28 | [@msafwankarim](https://github.com/msafwankarim) |  |
| [remsky/Kokoro-FastAPI](https://github.com/remsky/Kokoro-FastAPI) | [fix(normalizer): skip zero seconds and keep o'clock in times with seconds](https://github.com/remsky/Kokoro-FastAPI/pull/602) | 2026-12-28 | [@remsky](https://github.com/remsky) |  |
| <img src="badges/ee2beb623f37a318.svg" alt="Falco ecosystem: not the main Falco repository" title="Falco ecosystem: not the main Falco repository"><br>[falcosecurity/falco-talon](https://github.com/falcosecurity/falco-talon) | [fix: keep match priority and source when a rule override omits them](https://github.com/falcosecurity/falco-talon/pull/842) | 2026-12-28 | bot |  |
| [patroni/patroni](https://github.com/patroni/patroni) | [Use PostgreSQL 19 default for max_locks_per_transaction](https://github.com/patroni/patroni/pull/3874) | 2026-12-26 | [@hughcapet](https://github.com/hughcapet) |  |
| <img src="badges/a6416b87f43ccb74.svg" alt="Argo ecosystem: not the main Argo repository" title="Argo ecosystem: not the main Argo repository"><br>[argoproj/argo-events](https://github.com/argoproj/argo-events) | [fix: trim trailing hyphen after truncating DNS label](https://github.com/argoproj/argo-events/pull/4450) | 2026-12-26 | [@whynowy](https://github.com/whynowy) |  |
| [ansible-collections/community.general](https://github.com/ansible-collections/community.general) | [snap: read full tracking channel when `snap list` shortens it](https://github.com/ansible-collections/community.general/pull/13661) | 2026-12-25 | [@felixfontein](https://github.com/felixfontein) | 🙏 [@felixfontein](https://github.com/ansible-collections/community.general/pull/13661#issuecomment-8079003543): <i>"thanks for your contribution!"</i> |
| <img src="badges/05cf55303ab581f8.svg" alt="Carvel ecosystem: not the main Carvel repository" title="Carvel ecosystem: not the main Carvel repository"><br>[carvel-dev/kapp](https://github.com/carvel-dev/kapp) | [Update versioned explicit refs when no template rule matches](https://github.com/carvel-dev/kapp/pull/1159) | 2026-12-25 | [@joaopapereira](https://github.com/joaopapereira) |  |
| <img src="badges/ee2beb623f37a318.svg" alt="Falco ecosystem: not the main Falco repository" title="Falco ecosystem: not the main Falco repository"><br>[falcosecurity/falco-talon](https://github.com/falcosecurity/falco-talon) | [fix(rules): do not nest list parameters added by an action override](https://github.com/falcosecurity/falco-talon/pull/846) | 2026-12-25 | bot |  |
| [actions/actions-runner-controller](https://github.com/actions/actions-runner-controller) | [Parse job_workflow_ref refs that contain @](https://github.com/actions/actions-runner-controller/pull/4785) | 2026-12-25 | [@nikola-jokic](https://github.com/nikola-jokic) | 🙏 [@nikola-jokic](https://github.com/actions/actions-runner-controller/pull/4785#pullrequestreview-6506188754): <i>"Thanks!"</i> |

[All 583 of them, with filters](https://lbarrosby.github.io/lbarrosby/)

</details>

**In review** · 327 open pull requests · [browse and filter](https://lbarrosby.github.io/lbarrosby/)

- Official CNCF Graduated: 28 in 14 repos
- Official CNCF Incubating: 4 in 4 repos
- Official CNCF Sandbox: 15 in 8 repos
- CNCF ecosystem: 118 in 68 repos
- Other: 162 in 110 repos

<!--END_SECTION:activity-->

**Projects**

- [helm-charts](https://github.com/lbarrosby/helm-charts): production-ready Helm charts with secure defaults, Gateway API, HPA/KEDA and schema-validated values, tested and released from CI
- [terraform-aws-platform](https://github.com/lbarrosby/terraform-aws-platform): opinionated Terraform modules for EKS platforms (VPC, EKS with access entries and Pod Identity, Karpenter), tested with mock providers and laid out for Terragrunt

<br>

<a href="https://www.linkedin.com/in/lucas-rbarros"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:lucasbarros.kam@gmail.com"><img src="https://img.shields.io/badge/Email-1F2937?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
<img src="https://komarev.com/ghpvc/?username=lbarrosby&style=flat-square&color=1F2937&label=profile+views" alt="Profile views">

<br>

**Certifications**

<p>
<img src="https://img.shields.io/badge/CKA-Certified%20Kubernetes%20Administrator%20·%202024-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="CKA">
<img src="https://img.shields.io/badge/HashiCorp-Terraform%20Associate%20·%202022-7B42BC?style=flat-square&logo=terraform&logoColor=white" alt="Terraform Associate">
<img src="https://img.shields.io/badge/AWS-Solutions%20Architect%20Associate%20·%202022-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS Solutions Architect Associate">
<img src="https://img.shields.io/badge/Tigera-Calico%20Operator%20eBPF%20·%202024-FB8C00?style=flat-square" alt="Calico Operator eBPF">
<img src="https://img.shields.io/badge/VMware-Double%20VCP%20(DCV%20%2B%20CMA)%20·%202022-607078?style=flat-square&logo=vmware&logoColor=white" alt="VMware Double VCP">
<img src="https://img.shields.io/badge/AWS-Cloud%20Practitioner%20·%202022-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS Cloud Practitioner">
<img src="https://img.shields.io/badge/Microsoft-Azure%20Fundamentals%20·%202022-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" alt="Azure Fundamentals">
</p>

**Platform** &nbsp;
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes">
<img src="https://img.shields.io/badge/Amazon%20EKS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="EKS">
<img src="https://img.shields.io/badge/Rancher-0075A8?style=flat-square&logo=rancher&logoColor=white" alt="Rancher">
<img src="https://img.shields.io/badge/Envoy-AC6199?style=flat-square&logo=envoyproxy&logoColor=white" alt="Envoy">
<img src="https://img.shields.io/badge/Istio-466BB0?style=flat-square&logo=istio&logoColor=white" alt="Istio">
<img src="https://img.shields.io/badge/Cilium-F8C517?style=flat-square&logo=cilium&logoColor=black" alt="Cilium">

**Delivery** &nbsp;
<img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white" alt="Terraform">
<img src="https://img.shields.io/badge/Atlantis-0A4D8C?style=flat-square" alt="Atlantis">
<img src="https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat-square&logo=argo&logoColor=white" alt="Argo CD">
<img src="https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white" alt="Helm">
<img src="https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white" alt="Jenkins">
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
<img src="https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white" alt="Ansible">

**Observability** &nbsp;
<img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" alt="Prometheus">
<img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" alt="Grafana">
<img src="https://img.shields.io/badge/Datadog-632CA6?style=flat-square&logo=datadog&logoColor=white" alt="Datadog">

**Cloud & code** &nbsp;
<img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS">
<img src="https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" alt="Azure">
<img src="https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="GCP">
<img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go">
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">

<br>

<p>
  <img height="170" src="https://raw.githubusercontent.com/lbarrosby/lbarrosby/output/profile-summary-card-output/github_dark/0-profile-details.svg" alt="Profile details">
</p>
<p>
  <img height="170" src="https://raw.githubusercontent.com/lbarrosby/lbarrosby/output/profile-summary-card-output/github_dark/3-stats.svg" alt="Stats">
  <img height="170" src="https://raw.githubusercontent.com/lbarrosby/lbarrosby/output/profile-summary-card-output/github_dark/2-most-commit-language.svg" alt="Languages">
  <img height="170" src="https://streak-stats.demolab.com/?user=lbarrosby&theme=github-dark-blue&hide_border=true" alt="Streak">
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lbarrosby/lbarrosby/output/github-contribution-grid-snake-dark.svg">
  <img alt="Contributions" src="https://raw.githubusercontent.com/lbarrosby/lbarrosby/output/github-contribution-grid-snake.svg">
</picture>
