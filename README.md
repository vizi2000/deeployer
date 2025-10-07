# GitOps structure

```
gitops/
├── argocd
│   ├── argocd-ingress.yaml
│   └── kustomization.yaml
├── base
│   ├── kustomization.yaml
│   └── wordpress-stack.yaml
└── environments
    └── minikube
        ├── kustomization.yaml
        └── patches.yaml
```

## Usage

Use the `base` package for common components (MariaDB, WordPress, ingress, certificates).
The `argocd` overlay keeps the Argo CD ingress configuration under Git control.

Each environment overlays the base with environment specific tweaks (`patches.yaml`).

Deploy with:

```bash
kustomize build gitops/environments/minikube | kubectl apply -f -
```

Argo CD references the environment folder as the application source.
