<a href="https://sunilmehta.si">
  <img src="assets/banner.png" width="100%" alt="Sunil Mehta. I build and scale the infrastructure AI platforms run on. 300+ TDX GPU nodes, 100M+ LLM requests a month, 99.95% uptime, 55% lower cloud cost." />
</a>

<p align="center">
  <a href="https://sunilmehta.si"><strong>sunilmehta.si</strong></a>
  &nbsp;·&nbsp;
  <a href="https://sunilmehta.si/#projects">Projects</a>
  &nbsp;·&nbsp;
  <a href="https://sunilmehta.si/#experience">Experience</a>
  &nbsp;·&nbsp;
  <a href="https://sunilmehta.si/Sunil_Mehta_Resume.pdf">Resume</a>
  &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/sunilmehta-si/">LinkedIn</a>
  &nbsp;·&nbsp;
  <a href="https://x.com/sunilmehta_si">X</a>
  &nbsp;·&nbsp;
  <a href="mailto:sunilmehta695@gmail.com">Email</a>
</p>

I'm **Sunil Mehta**, Founding Lead DevOps & MLOps Engineer at **[BlackBit](https://www.blackbit.sh)** (formerly Orgn), based in Gurugram and open to remote roles. For 9+ years I have built and run the platforms AI products depend on, from multi-cloud Kubernetes and confidential GPU compute to secure delivery and cost governance.

In the open I build benchmarks and tools that answer questions a platform team has to answer, and I send the fixes I find upstream.

## Measured in the open

| Project | What it asks | What held |
| :--- | :--- | :--- |
| **[k8s-gpu-scheduler-benchmark](https://github.com/sunilmehta-si/k8s-gpu-scheduler-benchmark)**<br/>`v0.6.0` | Which Kubernetes GPU scheduler should a platform run? | Out of the box only KAI bin-packs GPU pods by their GPUs. One setting made Volcano **26% faster and 26% cheaper** per useful GPU-hour on the same trace. |
| **[k8s-inference-routing-benchmark](https://github.com/sunilmehta-si/k8s-inference-routing-benchmark)**<br/>`v0.7.0` | How much does the router in front of LLM servers matter? | Prefix-aware routing lifts cache hits from **64% to 80%** and cuts median time to first token by 27%. Under load the router matters more and the routers differ less. |
| **[k8s-inference-autoscaling-benchmark](https://github.com/sunilmehta-si/k8s-inference-autoscaling-benchmark)**<br/>`v0.8.1` | What should an autoscaler follow when it scales LLM inference? | On a real cluster **no ramp from 30 seconds to 10 minutes** was slow enough for the default HPA to keep requests on time. Pod startup is the constraint, a small warm pool is the cheapest fix, and a forecast helps on slow ramps only. |
| **[k8s-gpu-cost-scanner](https://github.com/sunilmehta-si/k8s-gpu-cost-scanner)**<br/>`v0.4.0` | Which GPUs is the cluster paying for and not using? | A read-only Go tool on the metrics a cluster already has, from vLLM, SGLang, TGI, TEI, llama.cpp or Triton. On a synthetic fleet backfilled into a real Prometheus in CI it finds every planted problem: **226.3 wasted GPU-hours** in a day, each counted once, the cost per million tokens of each model, and what changed since last week's report. The report also comes as one HTML page and as Prometheus metrics with example alerts. It counts GPUs handed out through Dynamic Resource Allocation and lays the fleet out by node pool, spot or on-demand (both tested on synthetic metrics only). |
| **[kube-diagnose](https://github.com/sunilmehta-si/kube-diagnose)**<br/>`v0.27.0` | Why is this Kubernetes workload broken? | A read-only kubectl plugin that names the root cause with the evidence and the kubectl command behind each fact. On a real cluster in CI it named the cause of **379 of 381** broken namespaces in its first finding (in the other two, MongoDB refused the runner's kernel before the fault could happen); k8sgpt named 36. `record --redact` makes a snapshot safe to share, and `kube-diagnose mcp` serves the diagnosis to AI clients as read-only MCP tools. |
| **[kubernetes-secure-mlops-pipeline](https://github.com/sunilmehta-si/kubernetes-secure-mlops-pipeline)**<br/>`v0.9.0` | Can every model in production be reproducible, signed and verified? | A real kind cluster runs **24 checks** on every push, and the gate blocked a 0.909 challenger against the 0.938 champion. |
| **[agentic-code-review-tool](https://github.com/sunilmehta-si/agentic-code-review-tool)**<br/>`v0.11.3` | Scanner-grounded AI review for the whole pull request. | 128 rules, each swept over real repositories before release. One rule went from **1,556 findings to 101**. |

Also: **[llm-semantic-cache](https://github.com/sunilmehta-si/llm-semantic-cache)**, a semantic cache in front of LLM servers with its false-hit rate measured · **[ai-devsecops-cicd](https://github.com/sunilmehta-si/ai-devsecops-cicd)**, a secure delivery path for LLM and agent services · **[llm-inference-platform](https://github.com/sunilmehta-si/llm-inference-platform)**, LLM serving on Apple Silicon you can measure · **[jev-inference-router](https://github.com/sunilmehta-si/jev-inference-router)**, an observable routing layer for local inference.

### How the numbers are held

1. **One workload, every contender.** The same trace is replayed through each scheduler, router or policy, so a difference belongs to the component and not to the traffic.
2. **Real components, in CI.** Kueue, Volcano, KAI, the llm-d router, the HPA and KEDA run as released, on kind clusters in GitHub Actions. Anyone can run them again.
3. **Every number has a test.** The datasets are committed, and tests hold each figure a README quotes to the data behind it.
4. **Only what repeats is claimed.** A difference on a cluster counts when it holds over more than one run. One early reading reversed on the second run and was withdrawn in the open.

## Shipped lately

| When | What | |
| :--- | :--- | :--- |
| 13 Dec 2026 | **k8s-gpu-cost-scanner** `v0.4.0` | [Dynamic Resource Allocation and node pools](https://github.com/sunilmehta-si/k8s-gpu-cost-scanner/releases/tag/v0.4.0): GPUs held through ResourceClaims are counted; the fleet by node pool, spot or on-demand, with a rule for pools that could run on fewer nodes and a price per pool; a rule for pods that hold GPUs while not ready; and `gpucost trend`, which lines up saved reports. The DRA and node-pool parts are tested on synthetic metrics only. |
| 11 Dec 2026 | **k8s-gpu-cost-scanner** `v0.3.0` | [Three new rules](https://github.com/sunilmehta-si/k8s-gpu-cost-scanner/releases/tag/v0.3.0): a pod restarting in a loop while it holds GPUs, a pod using only some of its GPUs, and GPUs busy that no pod requested; the report as one HTML page or as Prometheus metrics with example alerts; `gpucost render`, which redraws a saved report; and a file of accepted findings. |
| 10 Dec 2026 | **k8s-gpu-cost-scanner** `v0.2.0` | [Two new rules](https://github.com/sunilmehta-si/k8s-gpu-cost-scanner/releases/tag/v0.2.0), a model idle for hours at a stretch and GPU pods left unschedulable beside free GPUs; TGI, TEI, llama.cpp and Triton read next to vLLM and SGLang; energy in kWh; and `gpucost diff`, which compares one week's report with the next. |
| 9 Dec 2026 | **kube-diagnose** `v0.27.0` | [18 new rules](https://github.com/sunilmehta-si/kube-diagnose/releases/tag/v0.27.0) for the Prometheus Operator, on why an app is not scraped and why an alert never fires: a ServiceMonitor or PodMonitor no Prometheus selects, a namespace none looks in, a monitor that selects no Service or pod, a port the Service or container does not have, a Secret or key the endpoint signs in with that is not there, a Prometheus whose ServiceAccount may not list the namespace, a NetworkPolicy that keeps it out, a PrometheusRule the operator rejects (with the rule and the mistake, where the operator says only "invalid rule"), an Alertmanager that is not there: 379 of 381 faults named first on a real cluster that now runs the operator; k8sgpt named 36, and none of the 25 new faults. Four gaps in `--redact` fixed, found by replaying the recordings. |
| 8 Dec 2026 | **kube-diagnose** `v0.26.1` | [17 new rules](https://github.com/sunilmehta-si/kube-diagnose/releases/tag/v0.26.1) for why KEDA does not scale a workload, read from what KEDA wrote on the ScaledObject or ScaledJob and from what its triggers name: a target that does not exist or cannot be scaled, a TriggerAuthentication, Secret, key or container variable that is not there, settings KEDA cannot build a scaler from, an address KEDA cannot reach from its own namespace (a short Service name, a port the Service does not expose, a NetworkPolicy), a source that refuses its login or answers with nothing to scale on, a workload held at zero or left paused there while something calls it, an operator that never picked the object up: 354 of 356 faults named first on a real cluster that now runs KEDA; k8sgpt named 36, and none of the 20 KEDA faults. |
| 7 Dec 2026 | **kube-diagnose** `v0.25.0` | [15 new rules](https://github.com/sunilmehta-si/kube-diagnose/releases/tag/v0.25.0) for why Kueue has not admitted a Job, read from its Workload, its queues, their flavors and admission checks: a ClusterQueue or ResourceFlavor that does not exist, a stopped or inactive queue, a namespace the queue does not admit, a resource without quota, a request above the quota, quota others hold, a flavor's taint, a pending admission check, preemption, eviction for pods that were not ready in time; the same reasons for pods behind Kueue's scheduling gate and for JobSets and RayJobs: 334 of 336 faults named first on a real cluster that now runs Kueue; k8sgpt named 36, and none of the 15 Kueue faults. |
| 6 Dec 2026 | **kube-diagnose** `v0.24.0` | [26 new rules](https://github.com/sunilmehta-si/kube-diagnose/releases/tag/v0.24.0) for the app's runtime and the model it serves: an image whose Java, glibc, Node, Python, Ruby, PHP or .NET is not the one the app was built for, a Python module removed from the standard library, CommonJS and ES modules mixed, an npm script or package.json that is not there, a secret key Django, Rails or Laravel will not start without, a datasource Spring cannot find, Elasticsearch's bootstrap checks; a CUDA driver older than the image, a GPU too old for bf16 or the build, more tensor-parallel GPUs than the pod has, model files cut short: 320 of 322 faults named first on a real cluster; k8sgpt named 36. |
| 5 Dec 2026 | **kube-diagnose** `v0.23.0` | [22 new rules](https://github.com/sunilmehta-si/kube-diagnose/releases/tag/v0.23.0) for the app's databases and the services it calls: a table or column no migration made, a grant the app's user lacks, data from another PostgreSQL major or at the path PostgreSQL 18 left, a client library too old for the server's password method, Redis full or in the other cluster mode, a Kafka broker advertising localhost, MongoDB transactions on a standalone server, RabbitMQ, Elasticsearch, S3 and LLM API refusals, and MongoDB refusing the node's kernel: 314 of 316 faults named first on a real cluster; k8sgpt named 36. |
| 4 Dec 2026 | **kube-diagnose** `v0.22.0` | [18 new rules](https://github.com/sunilmehta-si/kube-diagnose/releases/tag/v0.22.0) for the app itself, the database it calls and the Secrets operators write: a script or module the image does not have, a config file that does not parse (down to the line and the tool that checks it), a probe on one port while the app listens on another, a variable nothing sets; a database that refuses the password or the pod's address or a write to a replica; a Secret missing because its cert-manager Certificate is not issued or its ExternalSecret does not sync: 303 of 303 faults named first on a real cluster; k8sgpt named 37. |
| 4 Dec 2026 | **llm-semantic-cache** `v0.2.0` | [A guard against numbers and negation](https://github.com/sunilmehta-si/llm-semantic-cache/releases/tag/v0.2.0): an opt-in check refuses a cached answer when the questions differ in a number or a "not"; on Quora Question Pairs it refuses 1 in 7 wrong hits for under 2% of the right ones. A word-order check was measured and left out: it does not fix PAWS. |
| 4 Dec 2026 | **agentic-code-review-tool** `v0.11.3` | [A false positive fixed](https://github.com/sunilmehta-si/agentic-code-review-tool/releases/tag/v0.11.3): ACR-SEC-002 no longer reports a secret's reference field reached by a dot, found by kube-diagnose's review. |
| 3 Dec 2026 | **kube-diagnose** `v0.21.0` | [An MCP server and 5 new rules](https://github.com/sunilmehta-si/kube-diagnose/releases/tag/v0.21.0): `kube-diagnose mcp` serves the diagnosis to Claude Code, Claude Desktop or any MCP client as read-only tools, limited to chosen namespaces or with names replaced; new rules for a cluster autoscaler or Karpenter at its limit, a pod preempted by a higher priority, internalTrafficPolicy Local with no pod on the caller's node, a claim used against its volume mode, and an environment too large to start: 293 of 293 faults named first on a real cluster; k8sgpt named 37. |
| 3 Dec 2026 | **kubernetes-secure-mlops-pipeline** `v0.9.0` | [Security fixes and Kyverno's new policy types](https://github.com/sunilmehta-si/kubernetes-secure-mlops-pipeline/releases/tag/v0.9.0): Argo CD v3.6.3 for seven advisories, four high, with uv, dnspython, OpenTelemetry and libzstd fixes, each taken before its 14 days; the digest and hardening policies move to ValidatingPolicy and MutatingPolicy ahead of Kyverno v1.20. |
| 3 Dec 2026 | **k8s-gpu-scheduler-benchmark** `v0.6.0` | [Thirty cluster runs instead of one](https://github.com/sunilmehta-si/k8s-gpu-scheduler-benchmark/releases/tag/v0.6.0): `gsb repeats` gives each stack's median and outcomes: Kueue as installed costs $5.21 per useful GPU-hour in 21 of 30 runs, not the $3.97 one run showed. |
| 3 Dec 2026 | **k8s-inference-routing-benchmark** `v0.7.0` | [Security fixes and newer pins](https://github.com/sunilmehta-si/k8s-inference-routing-benchmark/releases/tag/v0.7.0): the render server on vLLM v0.34.0 for its security fixes, Envoy v1.40.2 and the simulator at v1.2.0, each checked by a cluster run. |
| 3 Dec 2026 | **k8s-inference-autoscaling-benchmark** `v0.8.1` | [Newer pins](https://github.com/sunilmehta-si/k8s-inference-autoscaling-benchmark/releases/tag/v0.8.1): the simulator at llm-d-inference-sim v1.2.0 and Prometheus v3.16.0; the datasets stay as measured. |
| 3 Dec 2026 | **agentic-code-review-tool** `v0.11.2` | [The image on Python 3.15.1](https://github.com/sunilmehta-si/agentic-code-review-tool/releases/tag/v0.11.2): pinned by digest. |
| 3 Dec 2026 | **llm-semantic-cache** `v0.1.0` | [A new tool](https://github.com/sunilmehta-si/llm-semantic-cache/releases/tag/v0.1.0): a semantic cache in front of an OpenAI-compatible LLM server, scoped per conversation, with measured thresholds: on Quora pairs at 0.95, 1.9% of different questions get someone else's answer. |
| 3 Dec 2026 | **ai-devsecops-cicd** `v0.2.0` | [Image and tools kept current](https://github.com/sunilmehta-si/ai-devsecops-cicd/releases/tag/v0.2.0): Python 3.15.1 without pip, Semgrep 1.186.0 hash-locked with two advisories overridden, and Dependabot's 14-day wait. |
| 3 Dec 2026 | **llm-inference-platform** `v0.2.0` | [Security fixes and a pinned base image](https://github.com/sunilmehta-si/llm-inference-platform/releases/tag/v0.2.0): certifi and OpenTelemetry fixes in the image, and CI checks the tested versions against OSV. |
| 3 Dec 2026 | **jev-inference-router** `v0.2.0` | [Security fixes and a pinned base image](https://github.com/sunilmehta-si/jev-inference-router/releases/tag/v0.2.0): certifi and OpenTelemetry fixes in the image, and CI checks the tested versions against OSV. |
| 1 Dec 2026 | **kube-diagnose** `v0.20.0` | [14 new rules](https://github.com/sunilmehta-si/kube-diagnose/releases/tag/v0.20.0): a pod's identity in its cloud (a ServiceAccount linked to no IAM role, a role that does not trust it, an app that fell back on the node's identity), a JVM heap that fills inside the memory limit, node limits whose messages mislead (inotify, process count, open files), a rollout that waits on its own old pod, and a clone that a provisioner binds empty without an error; `--redact` now replaces annotation values and passwords written in the clear: 290 of 290 faults named first on a real cluster; k8sgpt named 36. |
| 30 Nov 2026 | **kube-diagnose** `v0.19.0` | [21 new rules](https://github.com/sunilmehta-si/kube-diagnose/releases/tag/v0.19.0): a failed TLS handshake between pods is told apart (a certificate that is not trusted, is for another name or has expired, TLS sent to a plain-text port, a client certificate the server requires), model servers get their own (a GPU the container never requests, vLLM's context that does not fit in GPU memory, a gated model with no token), and so does what was deleted and has not gone (a namespace stuck Terminating, an object a finalizer still holds): 285 of 285 faults named first on a real cluster; k8sgpt named 37. |
| 29 Nov 2026 | **kube-diagnose** `v0.18.0` | [The object that was meant](https://github.com/sunilmehta-si/kube-diagnose/releases/tag/v0.18.0): where a pod, claim, route or binding names a ConfigMap, Secret, Service, ServiceAccount, StorageClass or Role that does not exist, it names the one a letter off that does; and args given to an image with no entrypoint, a sidecar declared after the init container that needs it, a mode written without its leading zero: 267 of 267 faults named first on a real cluster; k8sgpt named 37. |
| 28 Nov 2026 | **kube-diagnose** `v0.17.0` | [10 new rules](https://github.com/sunilmehta-si/kube-diagnose/releases/tag/v0.17.0), from a hostAliases line that sends a Service's name to its old address and an envFrom key written db-host where the app reads DB_HOST to a BackendTLSPolicy with no CA and a route that names a Deployment, and eight rules now say more: 247 of 247 faults named first on a real cluster; k8sgpt named 36. |
| 26 Nov 2026 | **kube-diagnose** `v0.16.0` | [7 new rules](https://github.com/sunilmehta-si/kube-diagnose/releases/tag/v0.16.0), from a ValidatingAdmissionPolicy that refuses a workload's pods and a token minted for another audience to an in-place resize the node cannot hold and a CronJob whose failed runs are deleted before anyone reads them, and five rules now say more: 229 of 229 faults named first on a real cluster; k8sgpt named 37. |
| 25 Nov 2026 | **kube-diagnose** `v0.15.0` | [21 new rules](https://github.com/sunilmehta-si/kube-diagnose/releases/tag/v0.15.0), eleven of them for dynamic resource allocation, following a pod's GPU claim from the ResourceClaim to the node's driver, and others from a /dev/shm too small for a data loader to StatefulSet peers that cannot find each other until they are ready: 219 of 219 faults named first on a real cluster; k8sgpt named 36. |
| 24 Nov 2026 | **kube-diagnose** `v0.14.0` | [19 new rules](https://github.com/sunilmehta-si/kube-diagnose/releases/tag/v0.14.0), eleven of them for the Gateway API (a route to a Gateway, listener, Service or port that does not exist, a hostname no listener serves, a route its listener does not admit), and others from a script with Windows line endings to a Role that grants `pods` but not `pods/log`: 201 of 201 faults named first on a real cluster; k8sgpt named 36 and nothing on the Gateway API. |
| 23 Nov 2026 | **kube-diagnose** `v0.13.0` | [14 new rules](https://github.com/sunilmehta-si/kube-diagnose/releases/tag/v0.13.0), six of them for the RBAC mistakes that leave a Role written and the app still refused (wrong API group, missing verb, a grant in another namespace), and others from a spread over a zone label no node has to an app given a Service's old cluster IP: 181 of 181 faults named first on a real cluster; k8sgpt named 36. |
| 22 Nov 2026 | **kube-diagnose** `v0.12.0` | [16 new rules](https://github.com/sunilmehta-si/kube-diagnose/releases/tag/v0.12.0), from a claim no PersistentVolume fits and a RoleBinding to a Role that does not exist to a NetworkPolicy that selects no namespace, and the cluster is read eight calls at a time: 160 of 160 faults named first on a real cluster; k8sgpt named 35. |
| 12 Nov 2026 | **k8s-gpu-cost-scanner** `v0.1.0` | [A new tool](https://github.com/sunilmehta-si/k8s-gpu-cost-scanner/releases/tag/v0.1.0): the GPUs an inference cluster pays for and does not use, and what each model costs per million tokens. |
| 11 Nov 2026 | **k8s-inference-autoscaling-benchmark** `v0.8.0` | [A predictive policy](https://github.com/sunilmehta-si/k8s-inference-autoscaling-benchmark/releases/tag/v0.8.0): scaling one pod startup ahead helps on slow ramps, and warm capacity still wins the fast ones. |
| 09 Nov 2026 | **kubernetes-secure-mlops-pipeline** `v0.8.0` | [Every pin is held back](https://github.com/sunilmehta-si/kubernetes-secure-mlops-pipeline/releases/tag/v0.8.0) until its release is 14 days old, and reported when it drifts. |
| 04 Nov 2026 | **agentic-code-review-tool** `v0.11.1` | [A false positive](https://github.com/sunilmehta-si/agentic-code-review-tool/releases/tag/v0.11.1) found by sweeping Inspect AI: 1,124 findings from one rule, down to 8. |

## The platform I run at BlackBit

| Ship | Guard | Run | Watch & own |
| :--- | :--- | :--- | :--- |
| GitHub Actions, keyless through Workload Identity Federation | Secret, code, dependency, image and infrastructure-code scanning | 10+ GKE clusters for an engineering org of 50+ | 99.95% uptime across 200+ services |
| Artifact Registry, images signed with cosign | Kyverno and OPA at admission | 300+ Intel TDX confidential GPU nodes | Istio, Prometheus, Loki, OpenTelemetry, Grafana HA |
| Argo CD to every cluster | Falco at runtime | Rust LLM gateways, 100M+ requests a month | $70K–$90K of monthly cloud spend owned |
| Protected Terraform workflows | | OAuth 2.1 / OIDC sign-on, migrated with zero downtime | Infrastructure cost cut by 55% |

*This describes my professional work. Most of it lives in private organization repositories. The [full experience](https://sunilmehta.si/#experience), five roles since 2017, is on the site.*

## Upstream

10 merged, 12 in review, 1 reported.

| Project | Contribution | Status |
| :--- | :--- | :--- |
| [Argo CD](https://github.com/argoproj/argo-cd/pull/30374) | Documented OCI repositories over plain HTTP (`insecureOCIForceHttp`, `type: oci` secrets) | **Merged** |
| [MLflow](https://github.com/mlflow/mlflow/pull/27173) | Model downloads no longer modify signed model directories, which broke signature verification. [Reported](https://github.com/mlflow/mlflow/issues/27051), then fixed. | **Merged** |
| [NVIDIA KAI Scheduler](https://github.com/NVIDIA/KAI-Scheduler/pull/2498) | Corrected the GPU fractioning docs to the names the subchart and operator use | **Merged** |
| [llm-d inference simulator](https://github.com/llm-d/llm-d-inference-sim/pull/910) | Render requests no longer fail with `EOF` when vLLM closes an idle connection. [Reported](https://github.com/llm-d/llm-d-inference-sim/issues/909), then fixed. | **Merged** |
| [KServe website](https://github.com/kserve/website/pull/766) | Install docs: create the `kserve` namespace before applying the manifest | **Merged** |
| [k8sgpt](https://github.com/k8sgpt-ai/k8sgpt/pull/1953) | The Pod analyzer names a failing liveness or startup probe as the reason a container was restarted. [Reported](https://github.com/k8sgpt-ai/k8sgpt/issues/1941), then fixed. | **Merged** |
| [KAITO](https://github.com/kaito-project/kaito/pull/2554) | The monitoring guide listed metric names from vLLM 0.8.2; updated for vLLM 0.32.0 | **Merged** |
| [Kthena](https://github.com/volcano-sh/kthena/pull/2058) | The runtime reads `vllm:inter_token_latency_seconds`, vLLM's new name, and reports it as `kthena:time_per_output_token_seconds` | **Merged** |
| [KubeStellar console](https://github.com/kubestellar/console/pull/25108) | The console's Prometheus queries ask for the metric names current vLLM exports | **Merged** |
| [Lemonade](https://github.com/lemonade-sdk/lemonade/pull/4239) | vLLM telemetry reads the KV cache and waiting-request metrics under the names vLLM exports | **Merged** |
| [Kubernetes docs](https://github.com/kubernetes/website/pull/59183) | The documented failed `postStart` hook event was out of date; updated to the one a current cluster reports, checked on kind | In review |
| [Kueue](https://github.com/kubernetes-sigs/kueue/pull/18491) | Dependabot waits 14 days before it proposes a new release | In review |
| [etcd-operator](https://github.com/etcd-io/etcd-operator/pull/544) | The operator no longer carries on without its TLS certificates when provisioning fails | In review |
| [llm-d router](https://github.com/llm-d/llm-d-router/pull/4231) | Render requests are resent when vLLM closes a reused connection, instead of failing the request | In review |
| [Open Data Hub](https://github.com/opendatahub-io/odh-model-controller/pull/1024) | The vLLM-Omni dashboard's KV cache panel queries `vllm:kv_cache_usage_perc` | In review |
| [llm-d benchmark](https://github.com/llm-d/llm-d-benchmark/pull/2185) | Cluster-state diagnostics query `vllm:kv_cache_usage_perc`, the metric current vLLM exports | In review |
| [KubeAI](https://github.com/kubeai-project/kubeai/pull/799) | Model flags for current vLLM: drops the flags vLLM 0.11 rejects | In review |
| [Vector Inference](https://github.com/VectorInstitute/vector-inference/pull/335) | `vec-inf` metrics read the metric names current vLLM exports | In review |
| [AI Runway](https://github.com/ai-runway/airunway/pull/472) | Metric names updated to the ones current vLLM exports | In review |
| [Tesla vehicle-command](https://github.com/teslamotors/vehicle-command/pull/529) | Fixed key storage rejecting valid P-256 keys whose scalar starts with a zero byte, about one key in 256 | In review |
| [xAI Python SDK](https://github.com/xai-org/xai-sdk-python/pull/241) | Shipped the missing `py.typed` marker, so type checkers use the SDK's annotations | In review |
| [X API CLI (xurl)](https://github.com/xdevplatform/xurl/pull/108) | The webhook server fails fast without an ngrok token instead of hanging | In review |
| [Kubeflow Pipelines](https://github.com/kubeflow/pipelines/issues/15056) | A compiler bug: a multi-line default value makes the compiled pipeline YAML invalid. Fix ready. | Reported |

## Tools

**Infrastructure** &nbsp; Kubernetes · Terraform · Argo CD · Helm · GCP · AWS · DigitalOcean · Cloudflare<br/>
**MLOps & serving** &nbsp; Kubeflow Pipelines · MLflow · KServe · vLLM<br/>
**GPU scheduling** &nbsp; Kueue · Volcano · KAI Scheduler · kwok<br/>
**Security** &nbsp; Intel TDX · OAuth 2.1 / OIDC · Kyverno · OPA · cosign · SLSA · OpenSSF model signing<br/>
**Observability** &nbsp; Prometheus · Grafana · Loki · Tempo · OpenTelemetry · ClickHouse<br/>
**Languages & data** &nbsp; Go · Rust · TypeScript · Python · PostgreSQL · Redis

---

**Building AI platforms, developer tools or secure infrastructure?**<br/>
[sunilmehta.si](https://sunilmehta.si/#contact) · [LinkedIn](https://www.linkedin.com/in/sunilmehta-si/) · [X](https://x.com/sunilmehta_si) · [Email](mailto:sunilmehta695@gmail.com)
