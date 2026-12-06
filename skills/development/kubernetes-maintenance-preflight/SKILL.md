---
name: kubernetes-maintenance-preflight
license: MIT
description: Use before draining, cordoning, or upgrading a Kubernetes node — capture a read-only snapshot of the node's pods, classify what a drain will skip, refuse, or destroy, check each PodDisruptionBudget for a current and non-zero disruption allowance, confirm the affected Services keep ready endpoints elsewhere, and record a go or no-go with the evidence.
metadata:
  category: development
  agent_type: general-purpose
---

# Kubernetes Maintenance Preflight

`kubectl drain` decides pod by pod, and its failures arrive in the middle of a maintenance window:
an eviction that a PodDisruptionBudget refuses, a pod with no controller that nothing will recreate,
local `emptyDir` data that disappears with the pod. This skill answers before the window whether a
node can be drained safely, using read-only queries and a saved snapshot, and leaves the actual
drain to the people who own the change.

## When to Use

- Before draining or cordoning a node for patching, kernel or kubelet upgrades, or hardware work
- Before a node-pool upgrade or scale-down that will evict pods node by node
- When a drain is stuck or slow and you need to know which pod and which budget is blocking it

## When NOT to Use

| Instead of kubernetes-maintenance-preflight | Use |
|---------------------------------------------|-----|
| Changing the cluster or node pool through infrastructure code | `terraform-safe-workflow` |
| Hardening the images that the pods run | `container-hardening` |
| Rolling out a new application version gradually | `deployment-canary` |
| Responding to an outage that is already happening | `incident-response` |

## Prerequisites

- `kubectl` with cluster-wide read access (`get`, `list`) to pods, DaemonSets,
  PodDisruptionBudgets, Services, and EndpointSlices — the `-A` queries list every namespace; no
  write permission is needed for
  Steps 1–4 (the optional server-side dry run in Step 5 needs the drain permissions)
- The node name and the planned maintenance window
- An owner who will run the drain and can change a budget or workload if the preflight says no-go

## Workflow

### 1. Snapshot the Node

Capture the objects the decision depends on and keep the files with it. The queries run one after
another, so record when each one finished, and stop if any of them fails: a permission error or an
empty reply must not turn into "zero pods" or "no budgets". A snapshot also goes stale — anything
scheduled after it is not covered — so repeat it just before the window.

```powershell
$node  = 'worker-3'
$stamp = Get-Date -Format 'yyyyMMdd-HHmmss'
$queries = [ordered]@{
  pods           = @('get', 'pods', '-A', '--field-selector', "spec.nodeName=$node", '-o', 'json')
  daemonsets     = @('get', 'daemonsets', '-A', '-o', 'json')
  pdb            = @('get', 'pdb', '-A', '-o', 'json')
  services       = @('get', 'services', '-A', '-o', 'json')
  endpointslices = @('get', 'endpointslices', '-A', '-o', 'json')
}
foreach ($name in $queries.Keys) {
  $kargs = $queries[$name]
  kubectl @kargs > "preflight-$node-$stamp-$name.json"
  if ($LASTEXITCODE -ne 0) { throw "kubectl get $name failed: the snapshot is incomplete" }
  $doc = Get-Content "preflight-$node-$stamp-$name.json" -Raw | ConvertFrom-Json
  if ($null -eq $doc -or $doc.PSObject.Properties.Name -notcontains 'items') { throw "kubectl get $name returned no list" }
  Add-Content "preflight-$node-$stamp.log" "$name captured $(Get-Date -Format o)"
}
```

Use only `get` and `list` here. Do not cordon the node as part of the preflight — cordoning is
already a change.

### 2. Classify the Pods Against the Drain Flags

Decide which flags the drain will use, then check every pod on the node against them:

| Class | How to recognize it | What drain does |
|-------|---------------------|-----------------|
| Mirror (static) pod | annotation key `kubernetes.io/config.mirror` is present | Skips it; the kubelet owns it |
| DaemonSet pod | controller owner kind `DaemonSet` | Refuses unless `--ignore-daemonsets`, which skips it; if that DaemonSet no longer exists, the flag does not help |
| Ownerless pod | no controller owner reference | Refuses unless `--force`; nothing recreates it |
| Pod whose controller is gone | a controller owner (not a DaemonSet) that no longer exists | Evicts it without `--force` — drain does not look the controller up — and nothing recreates it |
| Pod with `emptyDir` | a volume with `emptyDir` | Refuses unless `--delete-emptydir-data`; the data is deleted with the pod |
| Finished pod | phase `Succeeded` or `Failed` | Deleted without these checks; no availability impact, but its logs and status go with it |

```powershell
$pods = (Get-Content "preflight-$node-$stamp-pods.json" -Raw | ConvertFrom-Json).items
$daemonsets = (Get-Content "preflight-$node-$stamp-daemonsets.json" -Raw | ConvertFrom-Json).items |
  ForEach-Object { "$($_.metadata.namespace)/$($_.metadata.name)" }
$pods | ForEach-Object {
  $owner = $_.metadata.ownerReferences | Where-Object { $_.controller } | Select-Object -First 1
  [pscustomobject]@{
    Pod      = "$($_.metadata.namespace)/$($_.metadata.name)"
    Phase    = $_.status.phase
    Mirror   = $null -ne $_.metadata.annotations.'kubernetes.io/config.mirror'
    Owner    = if ($owner) { $owner.kind } else { '<none>' }
    DaemonSetGone = $owner.kind -eq 'DaemonSet' -and "$($_.metadata.namespace)/$($owner.name)" -notin $daemonsets
    EmptyDir = [bool]($_.spec.volumes | Where-Object { $_.emptyDir })
  }
} | Format-Table -AutoSize
```

- An ownerless pod that has not finished (including `Pending`) is a blocker, not a reason to add
  `--force`: the flag deletes it for good. `DaemonSetGone` covers DaemonSet owners only; for any
  other owner, confirm the owning object still exists (`kubectl get <kind> <name> -n <namespace>`).
  Drain evicts a pod whose ReplicaSet or StatefulSet is gone without any flag, and nothing brings it
  back — treat it as a blocker like an ownerless pod.
- `--delete-emptydir-data` applies to every unfinished pod (other than mirror pods) with an
  `emptyDir`, whether or not anyone
  needs the data. Name each such pod and get explicit acceptance of the loss, or move the data first.
- If finished pods hold logs or results someone must keep, collect them before the drain.

### 3. Check Each Disruption Budget That Covers a Pod on the Node

Drain evicts through the Eviction API, which refuses an eviction that would take a budget below its
allowance. Match each budget's namespace and selector to the pods on the node, then read its status:

```powershell
$pdbs = (Get-Content "preflight-$node-$stamp-pdb.json" -Raw | ConvertFrom-Json).items
$hits = foreach ($pdb in $pdbs) {
  $sel = $pdb.spec.selector
  if ($null -eq $sel) { continue }
  if ($sel.matchExpressions) { Write-Host "MANUAL $($pdb.metadata.namespace)/$($pdb.metadata.name): matchExpressions"; continue }
  $labels = $sel.matchLabels
  foreach ($p in $pods | Where-Object {
      $_.metadata.namespace -eq $pdb.metadata.namespace -and $_.status.phase -eq 'Running' }) {
    $have = @($p.metadata.labels.PSObject.Properties | ForEach-Object { "$($_.Name)=$($_.Value)" })
    $miss = @($labels.PSObject.Properties | Where-Object { $have -cnotcontains "$($_.Name)=$($_.Value)" })
    if ($miss.Count -eq 0) {
      [pscustomobject]@{ Pdb = "$($pdb.metadata.namespace)/$($pdb.metadata.name)"
        Pod = "$($p.metadata.namespace)/$($p.metadata.name)" }
    }
  }
}
$hits | Group-Object Pod | Where-Object Count -gt 1 |
  ForEach-Object { "OVERLAP $($_.Name): $(($_.Group.Pdb) -join ', ')" }
$pdbs | Where-Object { "$($_.metadata.namespace)/$($_.metadata.name)" -in $hits.Pdb } | ForEach-Object {
  $id = "$($_.metadata.namespace)/$($_.metadata.name)"
  [pscustomobject]@{
    Pdb        = $id
    PodsOnNode = @($hits | Where-Object Pdb -eq $id).Count
    Current    = $_.status.observedGeneration -eq $_.metadata.generation
    Expected   = $_.status.expectedPods
    Healthy    = $_.status.currentHealthy
    Desired    = $_.status.desiredHealthy
    Allowed    = $_.status.disruptionsAllowed
  }
} | Format-Table -AutoSize
```

The snippet matches `matchLabels` keys and values case-sensitively, and only for running pods: the
Eviction API removes pending and finished pods without checking a budget. An empty selector selects every pod in its namespace; a budget that uses
`matchExpressions` is printed as `MANUAL` — match those selectors by hand.

- **`Current` is false**: the controller has not processed the latest spec, and the Eviction API
  refuses evictions for that budget until it catches up. Treat the allowance as unusable and capture
  again; do not plan from it.
- **`OVERLAP`**: the Eviction API refuses to evict a pod that more than one budget selects, even
  when every allowance is positive. Fix the overlapping budgets with their owners before the window.
- **`Allowed` is 0**: evictions of healthy pods covered by that budget are refused, and the drain
  waits. A pod that is running but not ready may still be evicted, depending on the budget's
  `unhealthyPodEvictionPolicy`. Find out why the allowance is 0 (too few replicas, unhealthy pods, a
  budget as large as the replica count) before the window.
- **Percentages round up.** A `minAvailable` or `maxUnavailable` percentage becomes a pod count by
  rounding up against `expectedPods`; `Allowed` is then what is left between `Healthy` and
  `Desired`. When the allowance surprises you, recompute it from those fields and the spec.
- If the node holds more pods from one budget than it allows to be disrupted, the drain finishes
  only as fast as replacements become healthy elsewhere — and not at all if they stay `Pending`
  because of scheduling constraints or missing capacity. Check that the remaining nodes can take
  the replacements.

### 4. Confirm Services Keep a Usable Backend

For each Service that routes to a pod on the node, count the endpoints that stay ready on other
nodes. An EndpointSlice endpoint carries `ready`, `serving`, and `terminating` conditions, and its
`nodeName` says where it runs; the API defines a missing `ready` condition as ready.

```powershell
$svcSpec = @{}
(Get-Content "preflight-$node-$stamp-services.json" -Raw | ConvertFrom-Json).items |
  ForEach-Object { $svcSpec["$($_.metadata.namespace)/$($_.metadata.name)"] = $_.spec }
$slices = (Get-Content "preflight-$node-$stamp-endpointslices.json" -Raw | ConvertFrom-Json).items
$slices | ForEach-Object {
  $svc = "$($_.metadata.namespace)/$($_.metadata.labels.'kubernetes.io/service-name')"
  foreach ($ep in $_.endpoints) {
    [pscustomobject]@{ Service = $svc; Node = $ep.nodeName; Ready = $ep.conditions.ready }
  }
} | Group-Object Service | ForEach-Object {
  $spec = $svcSpec[$_.Name]
  [pscustomobject]@{
    Service         = $_.Name
    OnThisNode      = @($_.Group | Where-Object { $_.Node -eq $node }).Count
    ReadyElsewhere  = @($_.Group | Where-Object { $_.Node -and $_.Node -ne $node -and $_.Ready -ne $false }).Count
    NoNodeName      = @($_.Group | Where-Object { -not $_.Node }).Count
    PublishNotReady = [bool]$spec.publishNotReadyAddresses
    LocalPolicy     = $spec.externalTrafficPolicy -eq 'Local' -or $spec.internalTrafficPolicy -eq 'Local'
  }
} | Where-Object { $_.OnThisNode -gt 0 -or $_.NoNodeName -gt 0 } | Format-Table -AutoSize
```

- `ReadyElsewhere` of 0 means the Service loses its backends while its pods move.
- `NoNodeName` endpoints are not counted on either side; find where they run before relying on them.
- `PublishNotReady` true: endpoints are reported as ready whether or not their pods are, so
  `ReadyElsewhere` says nothing about readiness there. Check those pods' readiness directly.
- `LocalPolicy` true: with `externalTrafficPolicy: Local`, external traffic that enters on this
  node goes only to endpoints on this node; with `internalTrafficPolicy: Local`, a client on a node
  reaches only endpoints on its own node. Ready endpoints elsewhere do not keep those paths working —
  check each one separately.
- If a required path cannot be verified from the snapshot, record it as unverified, not as fine.

### 5. Decide and Record

Write the decision with the snapshot time and the evidence files:

| Finding | Pod / budget / Service | Evidence | Blocks the drain? |
|---------|------------------------|----------|-------------------|

- **Go** only when every query in the snapshot succeeded; there are no ownerless or orphaned pods
  that have not finished; every `emptyDir` loss is accepted by name; every budget that covers a pod
  on the node is current, does not overlap another, and allows at least one disruption now; and
  every affected Service keeps a verified backend on each path clients use.
- Otherwise **no-go**, with the change that would unblock it: scale up, fix unhealthy replicas,
  separate overlapping budgets, adjust a budget through its owner, or move the data.
- Just before the window, run the whole preflight again, not only the snapshot. An operator who
  holds drain permissions can also run the planned drain command with `--dry-run=server` added —
  for example `kubectl drain NODE --ignore-daemonsets --timeout=5m --dry-run=server` — and read its
  error output: the server checks the cordon and each eviction without saving them, and kubectl can
  report a cordon error and continue. Dry-run evictions do not use up a budget's allowance, so a clean dry
  run does not prove that the real drain will finish.

## Common Rationalizations

| Rationalization | Reality |
|----------------|---------|
| "Add `--force` and it will go through" | `--force` deletes pods that nothing recreates. That is data or service loss, not a fix. |
| "The PDB will protect us, so we don't need to check it" | A budget with an allowance of 0 does not protect the window; it stalls it. |
| "The snapshot is from this morning" | Pods reschedule all day. A stale snapshot misses the pod that blocks you. |
| "`--disable-eviction` is faster" | It deletes pods directly and skips every PodDisruptionBudget. |

## Red Flags

- A running pod on the node with no controller owner, or with one that no longer exists
- `disruptionsAllowed: 0`, `observedGeneration` behind `generation`, or two budgets selecting the
  same pod, for pods on the node
- A Service whose only ready endpoints are on the node being drained, or that uses a `Local`
  traffic policy
- A drain plan that already includes `--force` or `--disable-eviction`
- No saved snapshot, or a snapshot older than the change window

## Verification

- [ ] The snapshot files are saved with a timestamp, every query succeeded, and only read-only
      commands were used
- [ ] Every pod on the node is classified (mirror, DaemonSet, ownerless, `emptyDir`, finished)
- [ ] Every budget that selects a pod on the node is checked for `Current`, overlap, and `Allowed`
- [ ] Every affected Service has a count of ready endpoints on other nodes
- [ ] The decision is go or no-go, names each blocker, and was re-checked before the window

## Tips

- Run the preflight for every node in a node-pool upgrade, not just the first: budgets and endpoint
  counts change as earlier nodes drain.
- Keep the snapshot files with the change record; they are the evidence if the window goes wrong.
- Pair with `incident-response` if the drain is already stuck in production.

## See Also

- `terraform-safe-workflow` — the infrastructure change that often triggers node maintenance
- `deployment-canary` — gradual rollout once the platform is healthy
- `incident-response` — when maintenance has already caused an outage
