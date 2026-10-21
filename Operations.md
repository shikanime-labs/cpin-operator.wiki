<!-- owner: Automata | zone: technical | purpose: Installing, deploying, and testing cpin-operator -->
# Operations

## Install In Dependency Order

1. **kro** — ResourceGraphDefinition controller:
   `kubectl apply -f https://github.com/kubernetes-sigs/kro/releases/latest/download/kro-with-crds.yaml`
2. **pulumi-kubernetes-operator** with PKO v2 `Stack`, `Program`, and `Workspace` —
   CRDs from the PKO release, then `helm install -n pulumi-operator-system --create-namespace pko pulumi/pulumi-kubernetes-operator`.
3. **Pulumi state backend + passphrase** — a file backend on a PVC or
   hostPath for dev, or a real backend per Stack's `backend` for prod. Secret:
   `kubectl create secret generic pulumi-passphrase --from-literal=PULUMI_CONFIG_PASSPHRASE=...`
4. **RBAC for the chain** — included in `manifests/base/rbac.yaml`, with fine-grained
   roles via `kubectl auth reconcile -f manifests/base/project-scoped-rbac.yaml`.
5. **This repo**:
   ```sh
   kubectl apply -k manifests/overlays/default
   kubectl wait --for=condition=Established crd/projects.cloud-pi-native.fr
   ```
   Verify with `kubectl get rgd` — all `cpin-*` RGDs Active.

Deploy path in the fleet: Flux `clusters/<c>/components/cpin/ks.yaml` in
shikanime-labs/manifests points at `./manifests/overlays/<c>`. The `default`
overlay composes base + all service components; `plane` is the minimal variant.

## Conventions

- `<resource-name>.yaml` with multi-doc files per resource. RBAC is the
  exception with a single `rbac.yaml` and sorted `resources:` lists.
- Programs are CRDs, not generated artifacts. Edit
  `manifests/components/<svc>/program.yaml` directly.
- Render gate: `kubectl kustomize manifests/overlays/<cluster>`.
- Beyond POC: replace `backend: file:///share` per Stack with a real backend.

## E2E

```sh
go test -tags e2e -v -timeout 30m        # against the current kubectl context
CPIN_OVERLAY=<cluster> go test ...       # non-default overlay
```

Coverage mirrors console `apps/server-nestjs/test`: project lifecycle, the
KRO→PKO chain, roles, members, services, secrets, environments, and RBAC roles.
Try it with `kubectl apply -f e2e/project.yaml` for an example `Project` CR, and
watch the Stacks come up.
