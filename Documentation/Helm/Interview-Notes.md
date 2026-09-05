# Helm Interview Notes

Senior SRE / Platform Engineer interview preparation.

The goal of this document is to understand the reasoning behind Helm, not just memorize commands.

---

## 1. What is Helm?

### Answer

Helm is a package manager and templating tool for Kubernetes.

It allows teams to define reusable Kubernetes application configurations as charts and provide environment-specific values without duplicating complete Kubernetes manifests.

Helm also manages releases, upgrades, revisions and rollbacks.

### Short interview answer

> Helm helps package, template and manage Kubernetes applications while allowing the same chart to be reused across different environments.

---

## 2. Why use Helm instead of raw Kubernetes YAML?

### Answer

Raw YAML works well for simple applications, but as systems grow, maintaining separate YAML files for every environment can lead to duplication and configuration drift.

Helm provides:

- Reusable templates
- Environment-specific configuration
- Release management
- Version tracking
- Upgrade and rollback capabilities
- Dependency management
- Consistent application packaging

For example, instead of maintaining separate Deployment manifests for dev and prod, we can maintain one template and provide different values.

### Short answer

> Helm reduces YAML duplication and provides a consistent way to package, configure and manage Kubernetes applications across environments.

---

## 3. Explain the Helm workflow.

### Answer

The basic workflow is:

Developer changes chart or values
        ↓
Helm renders templates
        ↓
Kubernetes manifests generated
        ↓
Helm applies them to Kubernetes
        ↓
Kubernetes controllers reconcile desired state
        ↓
Application runs

The important distinction is that Helm generates/applies configuration, while Kubernetes is responsible for continuously reconciling the actual cluster state.

---

## 4. What is a Helm chart?

### Answer

A Helm chart is a package containing:

- Kubernetes resource templates
- Default configuration values
- Chart metadata
- Optional dependencies

Typical structure:

hello-sre/
├── Chart.yaml
├── values.yaml
├── charts/
└── templates/

`Chart.yaml` contains metadata.

`values.yaml` contains default configuration.

`templates/` contains reusable Kubernetes manifests.

---

## 5. What is `values.yaml`?

### Answer

`values.yaml` contains default configuration values used by Helm templates.

For example:

replicaCount: 2

A template can reference the value using:

{{ .Values.replicaCount }}

The important point is:

```text
values.yaml
     ↓
Helm
     ↓
Templates
     ↓
Rendered Kubernetes YAML