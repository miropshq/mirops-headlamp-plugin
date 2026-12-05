# Security Policy

mirops-headlamp-plugin runs inside Headlamp: it shows the live Cluster Mirror and, when upgrade analysis is on, the analyses. We take its security seriously and appreciate responsible disclosure.

## Supported versions

Security fixes land on the latest release, published to Headlamp's plugin catalog through Artifact Hub.

| Version | Supported |
| --- | --- |
| latest release | ✅ |
| older releases | ❌ (please upgrade) |

## Reporting a vulnerability

**Please do not open a public issue for security vulnerabilities.**

Report privately through either channel:

- **GitHub private vulnerability reporting** — *Security → Report a vulnerability* on the repository.
  This opens a private advisory visible only to the maintainers.
- **Email** — [security@mirops.com](mailto:security@mirops.com).

Please include a description of the issue and its impact, steps to reproduce, and the affected plugin version(s), the Headlamp version, and how Headlamp is deployed (desktop or in-cluster).

### What to expect

- **Acknowledgement** within a few business days.
- An assessment and, if confirmed, a fix timeline shared with you.
- Credit in the advisory once a fix is released, unless you prefer to remain anonymous.

## Scope & hardening notes

- **No credentials of its own.** It works with the viewer's Headlamp session: it reads the Mirops
  resources (ClusterMirror, UpgradeAnalysis) through the Kubernetes API, and fetches reports from the
  operator's report service through the API server's service proxy. A viewer sees only what their own
  RBAC allows, and the plugin creates or changes Mirops resources only when the viewer does.
- **Reports are sensitive.** What the plugin shows — workloads, namespaces, volumes, nodes and
  versions — is the cluster's inventory. Secure access to Headlamp accordingly.

Thank you for helping keep Mirops and its users safe.
