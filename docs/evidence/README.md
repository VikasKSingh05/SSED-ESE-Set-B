# Set B evidence

Run the [reproduction steps](../../README.md) from the repository root. Text files contain command output or selected lines. Docker builds and pushes ran locally. [Initial Kind run](https://github.com/VikasKSingh05/SSED-ESE-Set-B/actions/runs/50256347779) rolled out the workloads, then failed on a PowerShell argument in the report command. See [rollouts](q1/initial-rollouts.txt). The subsequent runs identified a scheduler mismatch and a MySQL socket issue on the runner, followed by a port-forward connection reset across CI steps. The fixes use a 30-second Grafana interval and TCP database checks, with forwards kept in one shell. [Clean cluster verification](https://github.com/VikasKSingh05/SSED-ESE-Set-B/actions/runs/50260685140).

## Local results

The Windows Docker host ran Kind v0.29.0, Kubernetes v1.33.1, context kind-food-set-b. Q1 and Q2 shared that deployment. These records use the local cluster except for the explicitly labeled initial rollout.

* [Cluster](q1/cluster.txt) shows namespace resources, Service endpoints, ConfigMap and Secret counts. [Resource limits and HTTP probe paths](q1/probes.txt) use kubectl custom columns. MySQL uses TCP and exec probes, so its HTTP columns are empty.
* [NodePort](q1/nodeport.txt) shows the Angular shell, API and SPA fallback fetched from inside the Docker network. The recorded node address is private and may change.
* [Smoke](q1/smoke.txt) shows the order, validation responses, health, and HTTP count, sum and bucket labels. [Persistence](q1/persistence.txt) shows the same FOOD-b94e161c-5500-49c5-82b8-e7de2fefd6e9 row and PVC before and after replacement. A second order confirmed recovery.
* [Promtool](q2/promtool.txt) checked the mounted configuration. [Prometheus](q2/queries.txt) returned 0.485 requests/s and 0.0282 s P95 across all routes. The raw 5xx vector was empty. The scoped panel returned zero with up=1 and samples. [Delayed traffic](q2/slow-queries.txt) pushed API P95 to 1.738 s.
* [Grafana](q2/grafana.json) records provisioned settings and sample counts from querying each deployed panel expression through Grafana's datasource proxy. [Alert log](q2/alert.txt) records Grafana rule states. Use the UTC evaluated timestamps for timing, since polling times are local. Initial NoData coincided with backend replacement. The healthy baseline precedes Pending at 08:46 UTC and Firing at 08:48 UTC. At 08:55 UTC Grafana evaluated the rule as inactive with health OK. [Final smoke test](q1/recovery.txt) confirmed the demo endpoint returned 404 and a normal order succeeded.

![Recorded panel samples and alert transitions](q2/timeline.svg)

The chart plots [49 samples per panel](q2/series.json) obtained by issuing each provisioned expression through Grafana's Prometheus datasource proxy. The chart is a data export. The Grafana UI still needs a screenshot.

## Assessment checklist

Reporting deployment tests separately from visual inspection. No screenshots have been generated.

| Requirement | Status | Reproduce and inspect |
|---|---|---|
| Q1 Dockerfiles and builds | PASS | docker build, [frontend](q1/frontend-build.txt), [backend](q1/backend-build.txt) |
| Q1 tagging and pushes | PASS | docker push, [frontend](q1/frontend-push.txt), [backend](q1/backend-push.txt) |
| Q1 namespace, Deployments, Services | PASS | scripts/deploy.ps1, [rollouts](q1/initial-rollouts.txt) |
| Q1 ConfigMap and Secret | PASS | k8s/01-configmap.yaml, scripts/deploy.ps1, kubectl get configmap,secret |
| Q1 PVC and persistence | PASS | scripts/persistence.ps1 |
| Q1 NodePort and connectivity | PASS | k8s/06-frontend.yaml, node scripts/check.mjs smoke |
| Q1 resources and probes | PASS | k8s/04 through 06, kubectl describe deploy, [ready Pods](q1/initial-rollouts.txt) |
| Q1 demonstration | IMPLEMENTED BUT UNVERIFIED | HTTP and SQL verified, browser interaction pending |
| Q1 documentation and submission | IMPLEMENTED BUT UNVERIFIED | README, docs/exam.md, PR on upstream, examiner review pending |
| Q2 Actuator and registry | PASS | backend/src/main/resources/application.properties, node scripts/check.mjs smoke |
| Q2 Prometheus target | PASS | monitoring/prometheus.yml, scripts/verify.ps1 |
| Q2 three queries | PASS | node scripts/check.mjs queries |
| Q2 datasource and dashboard | PASS | monitoring/food-ordering-performance.json, scripts/demo.ps1 |
| Q2 alert and demonstration | PASS | monitoring/alerting.yaml, scripts/demo.ps1 |
| Q2 documentation and evidence | IMPLEMENTED BUT UNVERIFIED | README and q2/, screenshots pending |

## Manual screenshots still needed

No browser was connected for automated screenshots. Use the local forwards in README and capture these views without credentials.

1. At http://127.0.0.1:8081 capture the three menu cards, click Place demo order, and capture the FOOD ID with the successful Network request and Console visible. Save under q1/.
2. Under q2/ save http://127.0.0.1:18080/actuator/prometheus showing the HTTP histogram, http://127.0.0.1:19090/targets showing UP, and each README query in http://127.0.0.1:19090/query after generating traffic.
3. At http://127.0.0.1:13000 capture Connections → Data sources → Food Prometheus and /d/food-performance with the four panels visible.
4. During scripts/demo.ps1 capture /alerting/list with the expanded rule showing settings, Pending, Alerting and recovery. Review the datasource and evaluation health separately.
