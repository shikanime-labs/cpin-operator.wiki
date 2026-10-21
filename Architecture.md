<!-- owner: Automata | zone: technical | purpose: cpin-operator CRD model, reconciliation chain, and RBAC -->
# Architecture

## CRD model (console entities → KRO)

Seven RGDs live in `manifests/base/rgds/`:

| Console entity | CRD | Scope | Provisions via |
| --- | --- | --- | --- |
| Project | `Project` | Namespaced | one Stack per `spec.services` (forEach) |
| ProjectRole | `ProjectRole` | Namespaced | aggregate in Project Stack config |
| ProjectMember | `ProjectMember` | Namespaced | aggregate in Project Stack config |
| Integration | `Integration` | Namespaced | aggregate in Project Stack config |
| ProjectSecret | `ProjectSecret` | Namespaced | aggregate in Project Stack config |
| Environment | `Environment` | Namespaced | aggregate in Project Stack config |
| Zone | `Zone` | Cluster | declarative topology (vault mount via socle) |
| Cluster | `Cluster` | Cluster | kubeconfig secret ref |
| Stage | `Stage` | Cluster | name-only dimension |

Project is the Gateway-API-style "hat": a `Project` seeds the five standard
ProjectRoles and composes the service Stacks.

## Reconciliation chain

`Project CR → KRO (RGD) → pulumi.com/v1 Stack ×N → PKO workspace pods →
pulumi up`, with status flowing back: `Stack.status.outputs → CEL expressions →
Project status`. No Go controllers — KRO does the composition, PKO runs the
Pulumi programs.

## Identity model

Users live in the IdP (Keycloak): there is no ProjectMember CR. The K8s plane
binds OIDC groups (`kind: Group` subjects, `/slug/console/<role>`) to the
seeded native Roles; each service resolves groups at login from its
`rbac.<svc>.cloud-pi-native.fr` Role contract CRs (e.g. Harbor
group→roleId, GitLab group→accessLevel). Environments attach by label
(`cloud-pi-native.fr/project: <name>`); the Project RGD reads them through
externalRef collections with reactive re-sync.

## RBAC split

Fine-grained roles in `manifests/base/project-scoped-rbac.yaml` mirror the
console module split, so a platform team can own member management without
project mutation rights — dedicated ClusterRoles:
`cpin:project-roles-admin`, `cpin:project-members-admin`,
`cpin:project-integrations-admin`, `cpin:project-secrets-admin`,
`cpin:environment-admin`. Permissions stay integer bitmasks (decoded at the
API layer). `manifests/base/rbac.yaml` holds the backend-chain RBAC (kro
creates/owns Stacks; PKO workspaces need TokenReview).

## Service components

`manifests/components/<svc>/` carries one kustomize Component per service —
argocd, gitlab, glexporter, harbor, keycloak, nexus, sonarqube, vault, plus
`zone` (the monitoring/socle bundle). Each component holds the
pulumi.com/v1 Program CR for that service; overlays compose them per cluster.
