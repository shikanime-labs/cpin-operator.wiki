<!-- owner: Automata | zone: technical | purpose: Index of the cpin-operator wiki -->
# cpin-operator

Cloud-pi-native console and socle reimplemented as KRO
ResourceGraphDefinitions backed by Pulumi programs — no controllers, no
database.

```text
Project CR ──► KRO (RGD) ──► pulumi.com/v1 Stack ×N ──► PKO workspace pods ──► pulumi up
     ▲                                                              │
     └──────────── status ◄── CEL ◄── Stack.status.outputs ◄────────┘
```

- Upstream: <https://github.com/shikanime-labs/cpin-operator>
- Language: YAML (KRO RGDs, kustomize) + Go (e2e)
- License: Apache-2.0

## Pages

### Design

- [Architecture](Architecture.md) — the CRD model, reconciliation chain, identity binding, and RBAC split.

### Operations

- [Operations](Operations.md) — dependency install order, repo layout, conventions, and e2e runs.
