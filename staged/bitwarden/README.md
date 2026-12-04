# Staged: Bitwarden / External Secrets

Not deployed. Nothing under `staged/` is in `gitrepo.yaml`'s paths. Until this is activated, `gh-auth` is
managed by hand from `secrets/gh-auth.yaml.example`.

| File | Runs on | Needs a new Bitwarden machine account? |
| --- | --- | --- |
| `00-arc-secrets/` | arc (Fleet bundle) | **Yes**: one for `k8s-k3k-arc` (blocked: no free slots) |
| `rancher-local/sshkey-gh-fleet-arc.yaml` | Rancher local (applied by hand) | No: uses the existing `k8s-rancher-local` account |

## Deploy key → Bitwarden (can be done any time)

1. In the `k8s-rancher-local` project, create `gh-fleet-arc-sshkey` (the PEM private key) and
   `gh-fleet-arc-sshkey-pub`. `gh-known-hosts` already exists.
2. Put their UUIDs into `rancher-local/sshkey-gh-fleet-arc.yaml`, move it to fleet-external-secrets as
   `gitrepos/sshkey-gh-fleet-arc.yaml`, list it in that repo's README, and apply it on Rancher.

## gh-auth → Bitwarden (once a machine account slot is free)

1. **Bitwarden:** create project `k8s-k3k-arc` and store the PAT as `gh-auth-github-token`, or the App
   fields as `gh-auth-github-app-id`, `gh-auth-github-app-installation-id` and
   `gh-auth-github-app-private-key`. Create a machine account with **Read** on that project only, and
   an access token for it.
2. **Fill in UUIDs** in `00-arc-secrets/externalsecret.yaml`. For a GitHub App, swap in Option B.
3. **Token on the cluster:** from fleet-external-secrets, run
   `./scripts/bootstrap-token.sh --context arc` with `KUBECONFIG=~/.kube/arc.yaml`.
4. **Label the arc cluster** in Rancher. The `bitwarden-secrets` GitRepo then installs cert-manager,
   ESO and the store; arc has neither cert-manager nor ESO today.
   - `secrets.adams.industries/bitwarden=enabled`
   - `secrets.adams.industries/bw-project=<k8s-k3k-arc project UUID>`
   - `secrets.adams.industries/cert-manager=install`

   Wait for `kubectl --kubeconfig ~/.kube/arc.yaml get clustersecretstore bitwarden` to show `Valid`.
5. **Activate the bundle:**
   - `git mv staged/bitwarden/00-arc-secrets 00-arc-secrets` and delete the `STAGED` header lines.
   - Add `00-arc-secrets` to `paths` in `gitrepo.yaml`.
   - In `01-homelab-runners/fleet.yaml`, add to `dependsOn`:

     ```yaml
     - selector:
         matchLabels:
           stack: arc
           component: arc-secrets
     ```

   - Update the Secrets table in the top-level README, then commit and push.

   Don't rename `00-arc-controller` or `01-homelab-runners` while you're at it. Bundle names come from
   paths, and a renamed path means Fleet uninstalls the old release.
6. **Verify:** `kubectl --kubeconfig ~/.kube/arc.yaml -n arc-runners get externalsecret gh-auth`
   should show `SecretSynced`. ESO adopts the existing Secret in place (`creationPolicy: Orphan`), so
   the runners don't notice. Then delete `secrets/gh-auth.yaml.example` and its README section, or keep
   it as break-glass.

### Stopgap without a new slot (not recommended)

You could give an existing machine account, such as `k8s-k3k-authentik`'s, Read on `k8s-k3k-arc` and
reuse its token on arc. But the `bitwarden` store is scoped to one `projectID`, and that token could
then read authentik's project from the arc cluster, and arc's project from authentik. One account per
cluster keeps a compromised runner from reaching authentik's secrets. Runners execute arbitrary workflow
code, so this matters here.
