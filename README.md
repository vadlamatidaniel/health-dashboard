# EKS node group migration: Amazon Linux 2 to Amazon Linux 2023

Two interactive scripts that move one EKS **managed node group** from AL2 to AL2023
with no downtime for workloads that have 2+ replicas, or a single-replica
Deployment that can roll. They use a blue/green swap of nodes:

```
 old AL2 group (blue)              new AL2023 group (green)
 +------+ +------+                 +------+ +------+
 | pods | | pods |   cordon+drain  |      | |      |
 +------+ +------+  ------------>  +------+ +------+
   kept until soak ends              created first, checked healthy
```

Kubernetes does the moving: once the old nodes are cordoned, evicted pods can
only be scheduled on the new nodes. No app is redeployed.

| File | What it does | Changes anything? |
|---|---|---|
| `eks-al2023-precheck.sh` | Step 1. Collects all details of one node group and checks readiness. Writes a run folder. | No (read-only) |
| `eks-al2023-migrate.sh` | Step 2. Reads the run folder. Creates the new group, cordons, drains, verifies, rolls back, cleans up. | Yes, only after you confirm |
| `lib/common.sh` | Shared helpers (logging, prompts, kubectl/aws wrappers) | - |
| `lib/workloads.jq` | Finds the workloads on given nodes and flags downtime risks | - |

Run the pair **once per node group** (for iPrevent-sim: once for CMS, once for Rules).

---

## 1. Before you start

**Tools:** `aws` (v2), `kubectl` (within one minor version of the cluster), `jq`,
`bash` 4+. AWS CloudShell has these. `column` and `flock` are used if present.

**Upload to CloudShell:** Actions > Upload file > the zip, then:

```bash
unzip eks-al2023-migration.zip && cd eks-al2023-migration
chmod +x *.sh
```

**AWS permissions** (your role):

| Action | Needed for |
|---|---|
| `eks:Describe*`, `eks:List*` | both scripts |
| `ec2:DescribeSubnets`, `DescribeInstanceTypes`, `DescribeLaunchTemplateVersions`, `DescribeImages` | pre-check |
| `ssm:GetParameter`, `servicequotas:GetServiceQuota` | pre-check (optional, warns if missing) |
| `eks:CreateNodegroup`, `eks:DeleteNodegroup`, `eks:UpdateNodegroupConfig` | migrate |
| **`iam:PassRole` on the node IAM role** | migrate `create`. **PowerUserAccess does not include this.** Ask your admin before the change. |

**Kubernetes permissions** (checked by the pre-check with `kubectl auth can-i`):
list/patch nodes, create `pods/eviction`, patch deployments, list pods in all namespaces.

**Make kubectl point at the right cluster:**

```bash
aws eks update-kubeconfig --name iPrevent-sim --region ap-southeast-2
```

The scripts compare kubectl's API server with the cluster's endpoint and stop if
they differ, so you can't drain the wrong cluster by mistake.

---

## 2. Step 1: pre-check (read-only)

```bash
./eks-al2023-precheck.sh --region ap-southeast-2 --cluster iPrevent-sim
```

Pick the node group from the list (or pass `--nodegroup NAME`).

It creates `runs/<cluster>_<nodegroup>_<time>/` containing:

| File | Contents |
|---|---|
| `precheck-report.log` | The formatted report. Read this. |
| `run.env` | Settings that step 2 reads (account, region, cluster, AMI types, sizes...) |
| `source-nodegroup.json` | Full `describe-nodegroup` output that step 2 copies settings from |
| `workloads.json` | Workloads on the group and their risks |
| `baseline-pods.txt`, `baseline-nodes.txt` | Cluster state before the change |
| `snapshots/` | Raw JSON (cluster, pods, Deployments, PDBs, subnets, launch template) |

### What it checks

| # | Check | Why it matters |
|---|---|---|
| 2 | AWS identity, `kubectl auth can-i` | You can actually do the change |
| 3 | Cluster version, add-ons, kube-system DaemonSets, all node groups | Context; DaemonSets must start on the new nodes |
| 4 | Node group status, health, version vs control plane, AMI type | Must be ACTIVE AL2. Maps `AL2_x86_64` to `AL2023_x86_64_STANDARD`, `AL2_ARM_64` to `AL2023_ARM_64_STANDARD` and `AL2_x86_64_GPU` to `AL2023_x86_64_NVIDIA` |
| 5 | Launch template | A custom AMI or AL2 `bootstrap.sh` user data **cannot** be reused on AL2023 (it uses `nodeadm`). Fails if so |
| 6 | AL2023 EKS AMI exists for this Kubernetes version (SSM) | The new group can launch |
| 7 | Current nodes: count, Ready, cordoned | Baseline |
| 8 | Free subnet IPs and vCPU quota | Both groups run together for a while |
| 9 | Workloads on the group: replicas, strategy, PDB, readiness probe, PVC, emptyDir, bare pods, node pinning | Where downtime could happen |
| 10 | Pods pinned to this node group by name, autoscaler, PDBs, pods already unhealthy | Blockers and baseline |
| 11 | Manual AL2023 checklist: cgroup v2, IMDSv2, packages, host agents | Things a script can't test |

**Result:** `READY` (exit 0) or `NOT READY` (exit 2). Fix every `[FAIL]`, read every
`[WARN]`, and run the pre-check again. Step 2's `create` refuses to run while the
pre-check has failures (override: `--allow-precheck-failures`).

---

## 3. Step 2: migrate

```bash
./eks-al2023-migrate.sh --run-dir runs/<folder from step 1>
```

You get a menu. Run the phases in order, **one at a time**, checking between each:

```
1) Create + validate new AL2023 node group
2) Cordon old node group
3) Drain old nodes one by one
4) Post-implementation verification
5) Roll back to old nodes
6) Delete a node group (after soak)
```

Or run one phase directly: `--phase create|cordon|drain|verify|rollback|cleanup`.

Every phase first confirms that you're on the same account and cluster as the
pre-check. Everything goes to `migrate-<time>.log` in the run folder.

### Phase 1: create (no impact on running apps)

1. Re-reads the old node group (warns if its size changed).
2. Builds `create-nodegroup-request.json` by copying the old group: subnets, node role,
   instance types, capacity type, scaling, disk size, labels, taints, tags, update
   config, launch template. **Only the name and AMI type change.**
   Default name: `iPrevent-sim-CMS20251211...` becomes `iPrevent-sim-CMS-al2023` (change it with `--new-name`).
3. Shows an old-vs-new table and the full request. **You type `create` to continue.**
   Try `--dry-run` first to see the request without creating anything.
4. Waits for the group to be `ACTIVE` (usually 5–15 minutes), then checks:
   - all new nodes Ready and running Amazon Linux 2023
   - kubelet version matches the old group
   - DaemonSet pods (VPC CNI, kube-proxy, logging, monitoring) Running on the new nodes
5. Optional DNS test pod on a new node. Answer **no** if the cluster can't pull from
   `public.ecr.aws`, or pass `--smoke-image <your ECR mirror>`.

If anything fails here, **stop**. The old group is untouched, so there is no impact.
You can remove the new group with phase 6.

### Phase 2: cordon (asks first)

- If an autoscaler was found, it offers to pin the old group at min=max=desired. Without
  this, the autoscaler could add new AL2 nodes, which are *not* cordoned.
- Asks: `Cordon all nodes of <old group> now? [y/N]`.
- Cordon only stops new pods landing on the old nodes. Running pods are not touched.

### Phase 3: drain, one node at a time (asks per node)

For each old node it:

1. Shows the workloads on that node and their risks.
2. Warns about pods that will have a short gap (a StatefulSet, `Recreate`, or
   `maxSurge: 0` with every replica on this node) and about bare pods that block the drain.
3. Asks: `[d]rain now / [s]kip / [q]uit`.
4. For **Deployments that have every replica on this node** (single-replica ones
   included), it offers a `kubectl rollout restart` first. A restart starts the new pod
   on the AL2023 nodes and waits for it to be ready **before** stopping the old one,
   so there's no gap. A plain drain would stop the old pod first.
5. Runs `kubectl drain <node> --ignore-daemonsets --delete-emptydir-data --timeout=15m`.
   It never uses `--force` and never bypasses PDBs. If the drain stops, it shows the
   pods left and PDBs allowing 0 disruptions, then asks to retry, skip or quit.
6. Waits for each moved Deployment/StatefulSet (`kubectl rollout status`) and reports
   Pending pods.

**Between nodes, check your dashboards, logs and the app before answering for the next node.**
You can quit at any time and run phase 3 again later; empty nodes are skipped.

### Phase 4: post-implementation verification

Writes `post-verify-<time>.log` and checks:

- new nodes Ready, on AL2023, DaemonSets healthy
- old nodes all cordoned with **no workload pods left**
- unhealthy pods now vs the pre-check baseline
- every Deployment/StatefulSet has all replicas ready
- running pods per node group, recent Warning events

`PASSED` means you start the soak: leave the old group (cordoned and empty) for 1–2 days.

### Phase 5: rollback

Uncordons the old AL2 nodes, cordons the new nodes, then drains the new nodes one by
one with the same prompts as phase 3. The new group is not deleted. Works only while
the old group still exists, so **don't delete it until the soak is over**.

### Phase 6: delete a node group (after soak)

Choose the old group (after success) or the new one (after a rollback). It refuses if
the group still runs workload pods, and you must **type the node group's full name**.
This terminates its instances and cannot be undone.

---

## 4. Full runbook for one environment

| Step | Command | Check before moving on |
|---|---|---|
| 1 | `./eks-al2023-precheck.sh -r <region> -c <cluster>` (pick CMS) | `READY`, warnings understood |
| 2 | Same again, pick Rules | `READY` |
| 3 | `./eks-al2023-migrate.sh --run-dir runs/<CMS folder> --phase create --dry-run` | Request looks right |
| 4 | Menu > 1 (create) | New nodes Ready, on AL2023, DaemonSets OK |
| 5 | Menu > 2 (cordon) | Old nodes show `CORDONED=true` |
| 6 | Menu > 3 (drain) | After each node: apps healthy, dashboards normal |
| 7 | Menu > 4 (verify) | `PASSED` |
| 8 | Repeat 3–7 with the Rules run folder | `PASSED` |
| 9 | Soak 1–2 days | No new errors or alerts |
| 10 | Menu > 6 (delete old group), for each run folder | Old groups gone |

Do the environments in order: **DevTest Oregon (not in use) → DevTest Sydney → RT Sydney**.

**For production:** raise a change ticket, work in an off-peak window, make sure every
critical app has 2+ replicas and a PDB, keep the old group longer, and attach
`precheck-report.log` and `post-verify-*.log` to the ticket.

---

## 5. Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| `AccessDenied ... iam:PassRole` on create | PowerUser role | Admin grants `iam:PassRole` on the node role, or runs phase 1 |
| `kubectl is not pointing at <cluster>` | Wrong kubeconfig context | `aws eks update-kubeconfig --name <cluster> --region <region>` |
| New group `CREATE_FAILED` / nodes never join | Subnet IPs, quota, node role not mapped, security groups | Read the health issue printed. Old group is untouched |
| DaemonSet pods not ready on new nodes | Image pull from a private registry, agent not AL2023-ready | `kubectl describe pod`; fix before cordoning |
| Drain keeps waiting | A PDB allows 0 disruptions, or a bare pod | Scale that app up, or handle the bare pod. Don't force |
| Pods Pending after a drain | Not enough room on the new nodes | Scale the new group up (`aws eks update-nodegroup-config`) |
| App errors on AL2023 only | cgroup v2 (old JVM), IMDS hop limit, host packages | Roll back (phase 5) and fix the app/image |
| `Another eks-al2023-migrate.sh is already using ...` | Second terminal on the same run folder | Use one terminal per run folder |

**Downtime that can't be avoided:** single-replica StatefulSets, `Recreate` strategy,
`maxSurge: 0` single replicas, and pods with a single-attach EBS volume. The scripts
list these. Schedule them for a quiet window.
