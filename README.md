# arc (Fleet → k3k virtual cluster on Harvester)

[GitHub Actions Runner Controller](https://github.com/actions/actions-runner-controller) (scale-set mode)
on the `arc` k3k virtual cluster, deployed by Rancher Continuous Delivery (Fleet).

| Bundle | What | Namespace |
| --- | --- | --- |
| 00-arc-controller | `gha-runner-scale-set-controller` 0.15.1 (CRDs + controller), release `arc` | arc-systems |
| 01-homelab-runners | `gha-runner-scale-set` 0.15.1, release `homelab-runners`: 0–6 dind runners for `badamsz/vulndash` | arc-runners (listener pod in arc-systems) |

`01-homelab-runners` `dependsOn` `00-arc-controller`. Use the runners from a workflow with
`runs-on: homelab-runners`.

The two chart versions **must match**. Renovate groups them into one PR, labelled `read-release-notes`.

Renovate runs on Saturday mornings with a 3-day minimum release age:

- **Charts:** the built-in `fleet` manager reads the `oci://` charts directly.
- **Images in `helm.values`:** a regex manager finds them. The runner image's rule is disabled, because it
  deliberately tracks `latest`.
- **`staged/`:** ignored.

## Secrets

Nothing secret is committed. `secrets/` holds templates only (`*.example`). Filled-in copies are
gitignored, and `secrets/` isn't a GitRepo path, so Fleet never deploys them.

| Secret | Namespace | Keys | Used by | Template |
| --- | --- | --- | --- | --- |
| `gh-auth` | arc-runners | `github_token` (PAT) **or** `github_app_id` + `github_app_installation_id` + `github_app_private_key` | `01-homelab-runners` (`githubConfigSecret`) | `secrets/gh-auth.yaml.example` |

Create or rotate it against the **arc** cluster:

```bash
cp secrets/gh-auth.yaml.example secrets/gh-auth.yaml   # gitignored
$EDITOR secrets/gh-auth.yaml                           # fill in one auth method
kubectl --kubeconfig ~/.kube/arc.yaml apply -f secrets/gh-auth.yaml
rm secrets/gh-auth.yaml
```

Or without writing a file:

```bash
kubectl --kubeconfig ~/.kube/arc.yaml -n arc-runners create secret generic gh-auth \
  --from-literal=github_token="$(read -rs t && echo "$t")" --dry-run=client -o yaml \
  | kubectl --kubeconfig ~/.kube/arc.yaml apply -f -
```

The listener reads the secret when it starts. After rotating, restart it:
`kubectl -n arc-systems delete pod -l actions.github.com/scale-set-name=homelab-runners`.

Auth today is a classic PAT (`ghp_…`, `repo` scope). A GitHub App is the better long-term choice: it's
scoped to one repo, its tokens are short-lived, and it isn't tied to a personal account. The template
shows both formats.

### Moving to Bitwarden / ESO (staged)

The other fleet repos pull secrets from Bitwarden through
[fleet-external-secrets](https://github.com/badamsz/fleet-external-secrets). The ExternalSecrets for
this repo are written but **staged** under `staged/bitwarden/`, not deployed yet. They need a dedicated
`k8s-k3k-arc` machine account; merging the other clusters into `ESO-Lab` makes room for it. Activation steps are in
[`staged/bitwarden/README.md`](staged/bitwarden/README.md).

The deploy-key ExternalSecret (`staged/bitwarden/rancher-local/`) runs on the Rancher cluster,
which uses the existing `ESO-Lab` machine account, so it can go into fleet-external-secrets whenever you like.

## Register with Fleet

### 1. Repo access for Fleet (read-only deploy key)

Fleet requires a PEM-format key without a passphrase (default ed25519/OpenSSH keys are not accepted):

```bash
ssh-keygen -t rsa -b 4096 -m pem -N "" -C "fleet-arc" -f fleet-arc   # fleet-arc is gitignored
ssh-keyscan github.com > gh_known_hosts
```

Commit `fleet-arc.pub` and `gh_known_hosts`. Add `fleet-arc.pub` under the repo's
**Settings → Deploy keys** and leave *Allow write access* unchecked. Then, against the **Rancher** cluster
(`~/.kube/local.yaml`):

```bash
kubectl --kubeconfig ~/.kube/local.yaml -n fleet-default create secret generic gh-fleet-arc-sshkey \
  --type=kubernetes.io/ssh-auth \
  --from-file=ssh-privatekey=fleet-arc \
  --from-file=known_hosts=gh_known_hosts
```

`known_hosts` is required: Fleet enforces strict host-key checking by default (v0.13+). Store the key
in the `k8s-rancher-local` Bitwarden project and add a `gitrepos/sshkey-gh-fleet-arc.yaml` to
fleet-external-secrets, like the other repos. Then delete the local private key.

### 2. Label the cluster and apply the GitRepo

`gitrepo.yaml` targets the Fleet cluster named `arc` directly. It also matches any cluster labelled
`app.adams.industries/arc=true`, so a rebuilt or second runner cluster only needs that label.

```bash
kubectl --kubeconfig ~/.kube/local.yaml apply -f gitrepo.yaml
```

You can also create it under Continuous Delivery → Git Repos (workspace `fleet-default`).

## Adopting the hand-installed releases

Both releases were first installed from the Rancher Apps UI. The bundles reuse the same release names
and namespaces (`arc`/arc-systems, `homelab-runners`/arc-runners), so Fleet runs a `helm upgrade` on the
existing releases instead of installing new ones. The values were checked by rendering the charts and
diffing against `helm get manifest` on the live cluster:

- **Controller:** identical.
- **Runner set:** two expected differences. The `actions.github.com/values-hash` annotation changes
  because Rancher's injected `global.cattle` values are gone, so the controller recreates the listener
  pod once (in-flight jobs are unaffected). `listenerConfig.scaler.burst` goes back to the chart default
  (100); the Rancher UI form had set it to `null`.

That render check didn't catch a **field-ownership conflict**, which blocked the first sync (2026-12-04):

```text
failed deploying bundle: conflict occurred while applying object arc-systems/arc-gha-rs-controller
apps/v1, Kind=Deployment: Apply failed with 1 conflict: conflict with "helm":
.spec.template.spec.containers[name="manager"].env[name="CONTROLLER_MANAGER_POD_NAMESPACE"].valueFrom.fieldRef
```

- **Why:** both Rancher's install and Fleet's upgrade use server-side apply, but as different field
  managers (`helm` vs `fleetagent`). `valueFrom.fieldRef` is an *atomic* field. The chart sets only
  `fieldPath`, and the API server defaults `apiVersion: v1`, so Fleet's applied value differs from the
  stored one, and a field owned by another manager conflicts. It doesn't fix itself: the agent retries
  every minute and leaves a `failed` Helm revision each time. The live workloads stay untouched.
- **Fix:** transfer ownership from `helm` to `fleetagent` on each object Fleet hasn't applied yet
  (`managedFields` only, no spec change, no pod restart). Fleet's next retry then succeeds:

  ```bash
  kubectl -n <ns> get <kind>/<name> -o json --show-managed-fields \
    | jq -c '{metadata:{managedFields:(.metadata.managedFields | map(if .manager=="helm" then .manager="fleetagent" else . end))}}' \
    | kubectl -n <ns> patch <kind>/<name> --type=merge --patch-file=/dev/stdin
  ```

  Here that was the controller Deployment and the runner set's ServiceAccount, Role, RoleBinding and
  AutoscalingRunnerSet. Objects Fleet had already applied to (they carry a `fleetagent` entry) need
  nothing. To find candidates when adopting another hand-installed release:
  `helm get manifest <rel> -n <ns> | kubectl get -f - -o json --show-managed-fields | jq -r '.items[] | select([.metadata.managedFields[]?.manager] | index("helm")) | "\(.kind)/\(.metadata.name)"'`.
- Avoid `helm.force` for this. It replaces resources (meant for immutable-field changes) rather than
  resolving ownership.

This only matters once, at adoption. After that, Fleet owns the fields and upgrades apply cleanly.

After the first sync, the old Rancher "App" entries show the new Fleet-managed revisions. Don't edit or
upgrade them from the Apps UI any more, because Fleet will revert the change.

## Verify

```bash
export KUBECONFIG=~/.kube/arc.yaml
helm list -A                                   # arc + homelab-runners at a new revision
kubectl -n arc-systems get pods                # controller + homelab-runners-*-listener Running
kubectl -n arc-runners get autoscalingrunnerset homelab-runners
kubectl -n arc-systems logs -l actions.github.com/scale-set-name=homelab-runners | tail
```

On the Rancher cluster: `kubectl --kubeconfig ~/.kube/local.yaml -n fleet-default get bundles | grep arc-` should show both bundles `Ready`.

## Notes

- **k3k shared mode:** runner pods are scheduled onto the Harvester host nodes. The dind sidecar is
  `privileged`, so the host namespace that k3k syncs into must allow privileged pods.
- **Runner image** tracks `ghcr.io/actions/actions-runner:latest` on purpose. ARC runners don't update
  themselves, and GitHub stops assigning jobs to such runners about 30 days after a newer runner release.
  With `latest`, every new runner pod starts on the current version without waiting for a Renovate PR.
  - **Trade-offs:** a bad runner release reaches the next job straight away, and git doesn't record which
    version is running (check a runner pod). `:latest` also defaults to `imagePullPolicy: Always`, so each
    runner pod checks ghcr.io when it starts.
  - **Rollback:** pin a known-good tag in `01-homelab-runners/fleet.yaml`. To manage it with Renovate
    instead, pin a tag and set `enabled: true` on the runner rule in `renovate.json`.
- **`docker:dind` is not pinned.** The chart hard-codes it when `containerMode.type: dind`. Pinning it
  means dropping `containerMode` and writing out the dind pod template in full (see the chart's
  `values.yaml`, `template.spec` comments).
- **Upgrading ARC:** bump both `version`s together. ARC CRDs live in the controller chart, and Helm doesn't
  upgrade CRDs. For releases with CRD changes, follow the upstream upgrade notes (uninstall runner sets,
  then the controller, then reinstall).
