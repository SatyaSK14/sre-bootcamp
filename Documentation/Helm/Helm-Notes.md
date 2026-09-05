# Helm Notes

## 1. What is Helm?

Helm is a package manager and templating tool for Kubernetes.

It helps us create reusable Kubernetes configurations instead of maintaining separate YAML files for every environment.

### Without Helm

We might have:

- deployment-dev.yaml
- deployment-prod.yaml
- service-dev.yaml
- service-prod.yaml

This creates duplication and makes configuration management harder.

### With Helm

We can maintain:

hello-sre/
├── Chart.yaml
├── values.yaml
├── values/
│   ├── dev.yaml
│   └── prod.yaml
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    └── configmap.yaml

The same templates can generate different Kubernetes manifests depending on the supplied values.

---

## 2. Helm Mental Model

The most important Helm flow is:

values.yaml
     │
     ▼
Helm Templates
     │
     ▼
Rendered Kubernetes YAML
     │
     ▼
Kubernetes API
     │
     ▼
Kubernetes Resources

For example:

values.yaml:

replicaCount: 2

Template:

spec:
  replicas: {{ .Values.replicaCount }}

Rendered result:

spec:
  replicas: 2

### Important

values.yaml does NOT directly modify Kubernetes.

It is input to Helm.

A change becomes effective only when Helm renders/applies the chart, for example:

helm upgrade hello-sre .

---

## 3. Helm Chart Structure

A chart can be created using:

helm create hello-sre

Typical structure:

hello-sre/
├── .helmignore
├── Chart.yaml
├── values.yaml
├── charts/
└── templates/
    ├── deployment.yaml
    ├── hpa.yaml
    ├── ingress.yaml
    ├── service.yaml
    ├── serviceaccount.yaml
    ├── _helpers.tpl
    ├── NOTES.txt
    └── tests/

Our chart additionally contains:

templates/
└── configmap.yaml

values/
├── dev.yaml
└── prod.yaml

### Important files

#### Chart.yaml

Contains chart metadata such as:

- Chart name
- Chart version
- Application version
- Chart API version

#### values.yaml

Contains default configuration values.

Example:

replicaCount: 2

image:
  repository: nginx
  tag: "1.27"

resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 250m
    memory: 256Mi

#### templates/

Contains Kubernetes YAML templates.

Helm processes these templates and evaluates expressions such as:

{{ .Values.replicaCount }}

#### charts/

Contains dependent Helm charts.

#### _helpers.tpl

Contains reusable Helm template helpers.

Example:

{{ include "hello-sre.fullname" . }}

This allows resource names to be generated consistently.

---

## 4. Helm Values

Values provide configuration to templates.

Example:

replicaCount: 2

env:
  APP_NAME: "HELLO-SRE-DEV"
  LOG_LEVEL: "INFO"
  REGION: "IN"
  FEATURE_FLAG: "true"

A template can consume them using:

{{ .Values.replicaCount }}

or:

{{ .Values.env.APP_NAME }}

The general relationship is:

Values
   │
   ▼
Templates
   │
   ▼
Rendered Kubernetes YAML

---

## 5. Environment-Specific Values

Instead of modifying the base values.yaml for every environment, maintain environment-specific files.

Example:

values/
├── dev.yaml
└── prod.yaml

### dev.yaml

replicaCount: 2

image:
  repository: nginx
  pullPolicy: IfNotPresent
  tag: "1.27"

env:
  APP_NAME: "HELLO-SRE-DEV"

### prod.yaml

replicaCount: 4

image:
  repository: nginx
  pullPolicy: IfNotPresent
  tag: "1.27"

env:
  APP_NAME: "HELLO-SRE-PROD"

Render development configuration:

helm template hello-sre . -f values/dev.yaml

Render production configuration:

helm template hello-sre . -f values/prod.yaml

The environment-specific file overrides corresponding values from the base configuration.

### Mental model

values.yaml
     +
dev.yaml
     │
     ▼
Helm
     │
     ▼
Dev Kubernetes manifests

For production:

values.yaml
     +
prod.yaml
     │
     ▼
Helm
     │
     ▼
Production Kubernetes manifests

---

## 6. helm template

helm template renders the chart locally.

Example:

helm template hello-sre .

It generates Kubernetes YAML but does NOT install or modify anything in the cluster.

This is useful for:

- Validating templates
- Reviewing generated manifests
- Debugging values
- Understanding Helm output
- CI validation
- Detecting configuration mistakes before deployment

Example:

helm template hello-sre . -f values/dev.yaml

A useful SRE habit is to inspect the rendered output before applying a significant change.

---

## 7. helm install

helm install creates a Helm release in Kubernetes.

Example:

helm install hello-sre .

Mental model:

Helm Chart
    │
    ▼
Render templates
    │
    ▼
Send resources to Kubernetes
    │
    ▼
Helm release created

Here:

hello-sre

is the Helm release name.

The release name is not necessarily the same thing as the chart name.

---

## 8. Helm Release

A release is an installed instance of a Helm chart.

Example:

Chart:     hello-sre
Release:   hello-sre
Namespace: default

The same chart can be installed multiple times with different release names.

For example:

helm install hello-sre-dev .
helm install hello-sre-prod .

These are separate releases.

Useful commands:

helm list
helm status hello-sre
helm history hello-sre

---

## 9. Helm Upgrade

When the chart or configuration changes, use:

helm upgrade hello-sre .

For example, suppose the first deployment has:

Revision 1
APP_NAME=HELLO-SRE-DEV

After changing the configuration and running an upgrade:

Revision 2
APP_NAME=HELLO-SRE-V2

Helm tracks these revisions.

Check them using:

helm history hello-sre

### Important distinction

Changing a local Helm file:

values.yaml

does not change the running workload.

The change must go through the deployment workflow:

Edit values
    ↓
helm template / validation
    ↓
helm upgrade
    ↓
Kubernetes
    ↓
Verify actual state

---

## 10. Helm Rollback

Helm maintains release history, which allows a previous revision to be restored.

Example:

helm history hello-sre

Suppose we have:

REVISION
1
2
3

If revision 3 introduces a problem, we can roll back:

helm rollback hello-sre 2

The important mental model is:

Helm Release
     │
     ├── Revision 1
     ├── Revision 2
     └── Revision 3

Rollback returns the release to a previous Helm revision.

### Important

A Helm rollback is not a substitute for understanding the failure.

In production, after rollback we should still:

- Verify Kubernetes resources
- Verify application health
- Check logs
- Check metrics
- Understand why the deployment failed

---

## 11. ConfigMap with Helm

We created a ConfigMap using a Helm template.

Example concept:

apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ include "hello-sre.fullname" . }}
data:
  {{- range $key, $value := .Values.env }}
  {{ $key }}: {{ $value | quote }}
  {{- end }}

The range loop iterates over the environment configuration.

For example:

env:
  APP_NAME: "HELLO-SRE-DEV"
  LOG_LEVEL: "INFO"
  REGION: "IN"
  FEATURE_FLAG: "true"

Helm generates corresponding ConfigMap entries.

This makes the template reusable instead of hard-coding every individual variable.

---

## 12. Using ConfigMap in a Pod

The Deployment can consume the ConfigMap using:

envFrom:
  - configMapRef:
      name: {{ include "hello-sre.fullname" . }}

The resulting relationship is:

values.yaml
     │
     ▼
Helm template
     │
     ▼
ConfigMap
     │
     ▼
Pod environment variables

This separates application configuration from the Deployment template.

---

## 13. ConfigMap vs Secret

### ConfigMap

Used for non-sensitive configuration.

Examples:

- APP_NAME
- LOG_LEVEL
- REGION
- FEATURE_FLAG

### Secret

Used for sensitive configuration.

Examples:

- Passwords
- API keys
- Tokens
- Credentials

Sensitive values should not be stored in ordinary ConfigMaps.

Kubernetes Secrets should also not automatically be treated as a complete production secret-management solution. Production environments may require stronger controls such as external secret managers, access controls, encryption at rest, rotation and auditing.

---

## 14. Resource Requests and Limits

Our chart includes:

resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 250m
    memory: 256Mi

### Requests

Requests represent the resources Kubernetes should reserve for scheduling purposes.

### Limits

Limits represent the maximum resource usage allowed by the container for the configured resource.

These values influence:

- Scheduling
- QoS classification
- Resource contention
- Node utilization
- Eviction behavior
- Application stability

For production workloads, requests and limits should be based on observed workload behavior rather than arbitrary numbers.

---

## 15. Helm Template Functions

Helm templates provide functions that can manipulate values.

Examples from our chart include:

{{ quote .Values.env.APP_NAME }}

and:

{{ include "hello-sre.fullname" . }}

The pipe operator can pass the output of one expression into another function:

{{ .Values.env.APP_NAME | quote }}

Mental model:

Get value
   ↓
Pass it to quote
   ↓
Generate valid YAML string

---

## 16. range in Helm Templates

We used:

{{- range $key, $value := .Values.env }}
{{ $key }}: {{ $value | quote }}
{{- end }}

If:

env:
  APP_NAME: "HELLO-SRE-DEV"
  LOG_LEVEL: "INFO"
  REGION: "IN"

then Helm iterates over each key/value pair.

Mental model:

.Values.env
     │
     ├── APP_NAME → HELLO-SRE-DEV
     ├── LOG_LEVEL → INFO
     └── REGION → IN
            │
            ▼
        range loop
            │
            ▼
      ConfigMap entries

This is useful when the number of configuration entries may change.

---

## 17. helm lint

Used to validate a Helm chart:

helm lint .

It can identify problems such as:

- Invalid chart structure
- Template problems
- Configuration issues
- Common chart errors

A good workflow is to run lint before packaging or deploying a chart.

---

## 18. helm package

Packages the chart into a versioned archive:

helm package .

Example:

hello-sre-0.1.0.tgz

The package can be distributed through a Helm repository or artifact repository.

Generated package files such as:

*.tgz

are generally not committed to the source repository unless there is a deliberate reason to do so.

We therefore added:

*.tgz

to .gitignore.

---

## 19. Recommended Helm Workflow

A practical development workflow:

Change values/templates
        │
        ▼
helm lint
        │
        ▼
helm template
        │
        ▼
Review generated YAML
        │
        ▼
helm upgrade
        │
        ▼
kubectl verification
        │
        ▼
Application health verification

For a new release:

helm lint .
helm template hello-sre . -f values/dev.yaml
helm install hello-sre .

For an existing release:

helm lint .
helm template hello-sre . -f values/dev.yaml
helm upgrade hello-sre .
helm history hello-sre

Then verify:

kubectl get pods
kubectl get deployments
kubectl get services
kubectl get configmaps

---

## 20. Helm vs Kubernetes

### Helm is not Kubernetes

Helm is a tool for:

- Packaging
- Templating
- Installing
- Upgrading
- Rolling back
- Managing Kubernetes applications

Kubernetes is responsible for:

- Scheduling
- Reconciliation
- Maintaining desired state
- Running workloads
- Networking
- Storage
- Health management

### Mental model

Helm
  │
  │ Generates/applies
  ▼
Kubernetes Resources
  │
  ▼
Kubernetes Controllers
  │
  │ Reconcile
  ▼
Actual Cluster State

Helm does not replace Kubernetes controllers.

---

## 21. Desired State and Reconciliation

Suppose Helm generates:

spec:
  replicas: 4

Helm applies this desired configuration to Kubernetes.

Kubernetes controllers then work continuously to make the actual state match the desired state.

Therefore:

Helm
  ↓
Defines/applies desired configuration

Kubernetes
  ↓
Continuously reconciles actual state

This distinction is important for SRE interviews and troubleshooting.

---

## 22. Helm Does Not Guarantee Application Health

A successful command:

helm upgrade hello-sre .

does not automatically mean the application is healthy.

Deployment success and application health are different things.

After deployment, verify:

kubectl get pods
kubectl get deployment
kubectl describe pod <pod>
kubectl logs <pod>

Also verify application-level health where applicable.

### SRE mental model

Deployment successful
        ≠
Application healthy

---

## 23. Common Mistakes

### Mistake 1: Editing values.yaml and expecting Kubernetes to change

Incorrect:

Edit values.yaml
      ↓
Running Pod automatically changes

Correct:

Edit values.yaml
      ↓
Helm render/upgrade
      ↓
Kubernetes updated
      ↓
Verify

---

### Mistake 2: Treating Helm as a replacement for Kubernetes

Helm does not replace:

- Deployments
- Services
- ConfigMaps
- Controllers
- Kubernetes scheduling
- Kubernetes networking
- Kubernetes storage

Helm manages/templates Kubernetes resources.

---

### Mistake 3: Putting secrets in ConfigMaps

Do not store passwords, tokens or other sensitive credentials in ordinary ConfigMaps.

---

### Mistake 4: Assuming successful deployment means successful application

Always verify the resulting Kubernetes and application state.

---

### Mistake 5: Not inspecting rendered manifests

A template can be syntactically valid but still produce an incorrect Kubernetes configuration.

Use:

helm template hello-sre .

to inspect what Helm will actually generate.

---

## 24. Production Perspective

In a production environment, Helm is usually part of a larger software delivery pipeline:

Developer
   │
   ▼
Git
   │
   ▼
CI
   │
   ├── Helm lint
   ├── Helm template
   └── Tests
   │
   ▼
Artifact / Deployment Pipeline
   │
   ▼
Helm
   │
   ▼
Kubernetes
   │
   ▼
Monitoring
   │
   ▼
SRE

The SRE responsibility is not simply:

"Did Helm deploy?"

The more important question is:

"Did the desired change reach the environment safely, and is the resulting system healthy?"

---

## 25. Key Takeaways

The most important concepts from this module:

1. Helm is a package manager and templating tool for Kubernetes.
2. values.yaml provides configuration to Helm templates.
3. Templates define reusable Kubernetes manifests.
4. helm template renders manifests without modifying the cluster.
5. helm install creates a Helm release.
6. helm upgrade applies a new release configuration.
7. Helm tracks release revisions.
8. helm rollback restores a previous Helm revision.
9. ConfigMaps are appropriate for non-sensitive configuration.
10. Secrets are intended for sensitive configuration.
11. Environment-specific values allow the same chart to be reused across environments.
12. helm lint validates the chart.
13. helm package creates a distributable chart archive.
14. Helm manages Kubernetes resources; it does not replace Kubernetes.
15. A successful Helm deployment does not automatically mean the application is healthy.
16. Always inspect and verify the actual Kubernetes state after deployment.

---

## 26. Commands to Remember

### Helm

helm create <chart>
helm lint .
helm template <release> .
helm install <release> .
helm upgrade <release> .
helm history <release>
helm rollback <release> <revision>
helm package .
helm list
helm status <release>
helm uninstall <release>

### Kubernetes Verification

kubectl get pods
kubectl get deployments
kubectl get services
kubectl get configmaps
kubectl describe pod <pod>
kubectl logs <pod>
kubectl exec -it <pod> -- <command>

---

## 27. Sprint 1 Practical Outcome

By the end of this module, we created and deployed a Helm-based Kubernetes application locally.

The chart supports:

- Multiple replicas
- Configurable container image
- Resource requests and limits
- ConfigMap-based environment configuration
- Environment-specific values
- Helm upgrades
- Helm rollback
- Helm linting
- Helm packaging

The application was deployed to a local Minikube cluster and verified using kubectl.

The most important practical lesson was:

Configuration should be treated as code, changes should be rendered and validated before deployment, and the resulting Kubernetes state must always be verified after deployment.