# Contributing to mirops-headlamp-plugin

Thanks for your interest in the Mirops Headlamp plugin — the React/TypeScript UI that shows the live Cluster Mirror inside [Headlamp](https://headlamp.dev): namespace risk, what's at risk and what depends on it, the dependency graph, and opt-in upgrade analyses. Contributions of all kinds are welcome: bug reports, features, and docs.

By participating you agree to abide by our [Code of Conduct](CODE_OF_CONDUCT.md).

## The ecosystem

Mirops keeps a live mirror of your Kubernetes cluster — every workload, Service, volume and add-on, what
depends on what, and what is broken right now — so you know what a failure or a change would break
before it happens. It's a few repositories that work together:

| Repo | What it is |
| --- | --- |
| **mirops** | The operator. Keeps the live **ClusterMirror** — the cluster's dependency graph and what's at risk right now — and publishes it as a report; runs upgrade analysis when it's turned on. |
| **mirops-cli** | `mirops scan` — checks a change, a namespace's state or a Kubernetes upgrade against those reports, in CI. |
| **mirops-action** | The GitHub Action that installs the CLI and runs `mirops scan` in a workflow. |
| **mirops-headlamp-plugin** (this repo) | The Headlamp plugin that shows the mirror and the upgrade analyses. |
| **helm-charts** | The Helm chart that installs the operator. |
| **mirops-compat** | The community add-on ↔ Kubernetes compatibility matrix that upgrade analysis checks add-ons against. |

The mirror, risk and verdicts are computed by the **operator**; this repo only shows what the report carries.

## Getting started

Prerequisites: Node.js (see `package.json`) and npm, and a cluster running the operator.

```bash
npm install
npm start                    # run the plugin against a local Headlamp
npm run tsc                  # typecheck (tsc --noEmit)
npm run lint                 # eslint — fails on any warning
npx prettier --check src/    # formatting (npm run format fixes it)
npm run build                # production bundle
```

## Making a change

1. **Fork** and branch from **`main`** (`feat/…`, `fix/…`, `docs/…`).
2. Keep the change focused. The report's shape is in `src/types.ts` — match the operator's report;
   don't invent fields it doesn't emit.
3. Run `npm run tsc && npm run lint && npx prettier --check src/ && npm run build` — CI runs the same.
4. Open a PR **against `main`** with a Conventional Commits title.

### Commit & PR conventions

PR titles follow **[Conventional Commits](https://www.conventionalcommits.org/)**. Pull requests are
squash-merged, so the title becomes the commit on `main`:

```
feat: …      # a new feature
fix: …       # a bug fix
docs: …      # documentation only
ci: …        # CI and release workflows
refactor: …  # no behavior change
test: …      # tests only
chore: …     # tooling, dependencies
```

`feat` cuts a minor release, `fix` (and `perf`) a patch; `docs`, `ci`, `refactor`, `test` and `chore`
cut none. A breaking change adds a `!` (`feat!: …`) or a `BREAKING CHANGE:` footer.

## How releases work

Every change goes **branch → `main`**, squash-merged. On each merge, semantic-release reads the commit
and publishes the next `vX.Y.Z`: the GitHub Release with the plugin tarball, the image on
`ghcr.io/miropshq/mirops-headlamp-plugin`, and the Artifact Hub metadata (on the `artifacthub` branch)
that lists the version in Headlamp's plugin catalog.

## Reporting bugs & requesting features

Open an issue with what you expected, what happened, the plugin, Headlamp and operator versions, and a screenshot for UI issues. For security issues, **do not** open a public issue — see [SECURITY.md](SECURITY.md).

## License

By contributing, you agree that your contributions are licensed under the project's
[Apache License 2.0](LICENSE).
