# Forecastle Deployment

Umbrella Helm chart that packages and configures [Forecastle](https://github.com/stakater/Forecastle), the
Steadforce application dashboard, and exposes it through Istio or, on clusters with the Gateway API, through an
`HTTPRoute`.

> [!IMPORTANT]
> Never install the content of this repository on our clusters manually. Deployment is fully managed by Argo CD.

## Overview

- Pulls in the `forecastle` chart from the [Stakater chart repository](https://stakater.github.io/stakater-charts)
  as a dependency. The pinned version is set in `Chart.yaml` and `Chart.lock`; the archive is not committed, see Setup.
- Configures Forecastle with the `STEADFORCE APPS` title and header colors, discovers apps through the
  `ForecastleApp` CRD, and selects ingresses from any namespace.
- Has no `Namespace` object: the Argo CD Application creates the release namespace (`CreateNamespace=true`) and sets
  `istio-injection: enabled` and `name` on it (`managedNamespaceMetadata` in the Application of steadops-app-of-apps).
  A cluster whose namespace is still tracked by Argo CD as a resource of this chart has it pruned once, when the object
  leaves the manifests, and the Application recreates it (a short interruption of the dashboard).
- Routes `applications.<domain>` through the `applications-acme` Istio `VirtualService` to the `forecastle`
  Service on port `80`, with an HSTS response header. The `VirtualService` is rendered only when the
  `networking.istio.io/v1beta1/VirtualService` API is available. The `applications-acme-gateway` it references in
  the ingress gateway namespace is not part of this chart.
- On clusters with the Gateway API (`gateway.networking.k8s.io/v1/HTTPRoute`), such as `sf-k8s06-dev`, the
  `forecastle` `HTTPRoute` serves the same `applications.<domain>` host through the `gateway` Gateway in
  `envoy-gateway-system`, which holds the wildcard certificate. It is attached to the `https` listener only: requests
to `http://` get the 301 redirect to https that `envoy-gateway-deployment` serves for every host. It is rendered only
when that API is available.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/), for running Helm and helm-unittest in containers.

All commands run from the repository root.

## Repository Layout

| File / Directory | Purpose |
| --- | --- |
| `Chart.yaml` | Declares the `forecastle` chart dependency of this umbrella chart. |
| `Chart.lock` | Pins the resolved dependency version. |
| `charts/` | Archive of the `forecastle` dependency from `helm dependency build`, git-ignored. |
| `values.yaml` | Default ACME domain, Istio ingress gateway namespace, and `applications` subdomain. |
| `values-subchart-overrides.yaml` | Overrides for the `forecastle` dependency: dashboard config and resources. |
| `values-local.yaml` | Zero CPU and memory requests and zero CPU limit for the local cluster. |
| `values-development.yaml`, `values-production.yaml` | ACME domains of `sf-k8s01-dev` and `sf-k8s01-prod`. |
| `values-sf-k8s03-dev.yaml`, `values-sf-k8s04-dev.yaml`, `values-sf-k8s05-dev.yaml` | ACME domains of `sf-k8s03-dev`, `sf-k8s04-dev`, and `sf-k8s05-dev`, each layered on top of `values-development.yaml`. |
| `values-sf-k8s06-dev.yaml` | ACME domain of `sf-k8s06-dev`, and the applications its dashboard lists by hand (`customApps`). |
| `helm-config.yaml` | Environments that the hydration pipeline renders to the branches `environments/<cluster>`. |
| `templates/` | The release `Namespace`, the `applications-acme` `VirtualService` and the `forecastle` `HTTPRoute`. |
| `tests/` | Helm unittest suites, with git-ignored snapshots. |
| `renovate.json` | Renovate configuration for this repository. |
| `.github/workflows/` | CI workflows for unit tests, secret scanning and hydration. |

> [!NOTE]
> `values-subchart-overrides.yaml` is kept separate from the environment value files so that unit tests can catch
> incompatible changes in the values of the subchart on their own. This split is necessary because Helm does not
> allow switching off `values.yaml`.

## Environments

Argo CD renders the chart for each cluster. Its value files are configured outside this repository, except for
`sf-k8s06-dev`, which loads the manifests the hydration pipeline renders (see Hydration). The unit tests use these
combinations, and so does the rendering example below, except for `sf-k8s06-dev` (it has the Gateway API, not Istio):

| Cluster | Value Files |
| --- | --- |
| `local` | `values-subchart-overrides.yaml`, `values-local.yaml` |
| `sf-k8s01-dev` | `values-subchart-overrides.yaml`, `values-development.yaml` |
| `sf-k8s01-prod` | `values-subchart-overrides.yaml`, `values-production.yaml` |
| `sf-k8s03-dev` | `values-subchart-overrides.yaml`, `values-development.yaml`, `values-sf-k8s03-dev.yaml` |
| `sf-k8s04-dev` | `values-subchart-overrides.yaml`, `values-development.yaml`, `values-sf-k8s04-dev.yaml` |
| `sf-k8s05-dev` | `values-subchart-overrides.yaml`, `values-development.yaml`, `values-sf-k8s05-dev.yaml` |
| `sf-k8s06-dev` | `values-subchart-overrides.yaml`, `values-development.yaml`, `values-sf-k8s06-dev.yaml` |

The dashboard discovers apps through Ingresses and `ForecastleApp` resources. `sf-k8s06-dev` has neither, its
applications are behind `HTTPRoute`s, so `values-sf-k8s06-dev.yaml` lists them in `customApps`: add an entry there when
a new application with a web interface comes to that cluster, with the `icon` the application serves itself (its favicon
or logo), so that the browser doesn't load it from a third party.

## Hydration

`helm-config.yaml` lists the hydration targets: `local`, `sf-k8s01-dev`, `sf-k8s01-prod`, `sf-k8s03-dev`,
`sf-k8s04-dev`, `sf-k8s05-dev` and `sf-k8s06-dev`. A push to `main` runs `.github/workflows/helm-hydration.yaml`, which
renders each environment with its value files and the listed APIs (`helm template --include-crds`), and opens a pull
request into `environments/<cluster>`. Merging such a pull request only updates the branch. **A cluster deploys from the
branch only when its Argo CD Application points at `environments/<cluster>`** (`path: hydrated-manifests`,
`directory.recurse`); that is configured outside this repository, in the app-of-apps of the cluster. A cluster whose
Application still renders this chart (a Helm source with the `prod` tag or `main`) keeps doing so, whatever the branch
holds. A new cluster that should load hydrated manifests needs an entry in `helm-config.yaml`, with
`gateway.networking.k8s.io/v1/HTTPRoute` in `apis` if it has the Gateway API and
`networking.istio.io/v1beta1/VirtualService` if it has Istio.

To switch a cluster from the chart to its branch: merge the first hydration pull request after reviewing the diff, check
that the hydrated objects equal what Argo CD renders from the chart (render the chart with the live parameters, value
files and API versions of the cluster and the Helm of Argo CD, and compare per object kind and name; the pipeline's CRD
annotations `ServerSideApply=true` and sync-wave `-1` are the expected difference), then change the Application of the
cluster. Do this one cluster at a time.

The value files of an environment are the ones Argo CD used before the move, in the same order: the overrides of the
subchart, the file of the stage (`values-local.yaml`, `values-development.yaml`, `values-production.yaml`) and the file
of the cluster, where one exists.

The pipeline renders with the same Helm as Argo CD (`helm-version` in `.github/workflows/helm-hydration.yaml`, 4.3.2 for
argocd v3.6.2), so the hydrated manifests equal what Argo CD rendered before the move. Change the version together with
Argo CD: Helm 3 and Helm 4 render some values differently (a null value, for example, is written as `null` by Helm 4
and left out by Helm 3).

## Rendering

Render the manifests of every cluster into the git-ignored `_render_output/<cluster>/` folder:

```sh
 docker run \
   -e HOME=/tmp \
   --entrypoint sh \
   --rm \
   -u $(id -u) \
   -v "$(pwd):/apps" \
   -w /apps \
   alpine/helm -c '
     for cluster in \
       local=values-local.yaml \
       sf-k8s01-dev=values-development.yaml \
       sf-k8s01-prod=values-production.yaml \
       sf-k8s03-dev=values-development.yaml,values-sf-k8s03-dev.yaml \
       sf-k8s04-dev=values-development.yaml,values-sf-k8s04-dev.yaml \
       sf-k8s05-dev=values-development.yaml,values-sf-k8s05-dev.yaml; do
       helm template \
         -a networking.istio.io/v1beta1/VirtualService \
         -f "values-subchart-overrides.yaml,${cluster#*=}" \
         --include-crds \
         -n forecastle \
         --output-dir "_render_output/${cluster%%=*}" \
         --skip-tests \
         forecastle \
         .
     done
   '
```

To render `sf-k8s06-dev` the same way, use `-a gateway.networking.k8s.io/v1/HTTPRoute` instead, with
`values-development.yaml,values-sf-k8s06-dev.yaml`.

`-a networking.istio.io/v1beta1/VirtualService` makes the `VirtualService` render, as it does on clusters with
Istio installed.

## Setup

The dependency archive in `charts/` is git-ignored. Install it from `Chart.lock` after cloning and after every pull that
changes `Chart.lock`; rendering and testing need it. Argo CD and the pipelines do the same (`helm dependency build`), so
the rendered manifests depend on the commit only. `helm dependency build` needs the dependency repository registered, so
the commands derive it from `Chart.yaml` the way the pipeline does.

Workbench:

```sh
 yq 'explode(.) | .dependencies[] | select(.repository == "http*") | .name + " " + .repository' Chart.yaml |
   while read -r name repo; do helm repo add --force-update "$name" "$repo"; done
 helm dependency build .
```

Containerized:

```sh
 docker run \
   -e HOME=/tmp \
   --rm \
   -u $(id -u) \
   -v "$(pwd):/apps" \
   -w /apps \
   --entrypoint sh \
   alpine/helm -c 'helm repo add --force-update forecastle https://stakater.github.io/stakater-charts && helm dependency build .'
```

## Testing

Install the dependency archive first (see Setup), then run the unit tests:

```sh
 docker run \
   -e HELM_CACHE_HOME=/tmp/helm/.config \
   --rm \
   -u $(id -u) \
   -v "$(pwd):/apps" \
   -w /apps \
   helmunittest/helm-unittest \
   .
```

> [!TIP]
> Add `-t JUnit -o test-output.xml` after `helmunittest/helm-unittest` to also write a JUnit report, as the pipeline
> does. Without `-t`, helm-unittest writes the report in XUnit format. `test-output.xml` is git-ignored.

## Continuous Integration

Both workflows call reusable workflows from
[`steadforce/steadops-workflows`](https://github.com/steadforce/steadops-workflows), pinned to `v4.2.0`.

- `helm-unittest.yaml` runs on every push. It installs the dependency pinned in `Chart.lock`, runs the Helm
  unittest suite including subchart tests, publishes a JUnit test report, and runs `helm lint`.
- `trufflehog.yaml` scans the commits of pushes and pull requests to `main`, and runs on demand, for leaked
  secrets.

### Microsoft Teams Notifications

On branches starting with `renovate/`, the unittest workflow posts its result to Microsoft Teams:

| Result | Repository Secret |
| --- | --- |
| Success | `STEADOPS_HELM_RENOVATION_MS_TEAMS_WEBHOOK` |
| Failure | `STEADOPS_HELM_RENOVATION_ERROR_MS_TEAMS_WEBHOOK`, a separate error channel |

Both secrets are optional and hold a Microsoft Teams Workflows webhook URL. When the error webhook is not set,
failures go to `STEADOPS_HELM_RENOVATION_MS_TEAMS_WEBHOOK` instead. Without either secret, no notification is sent.

## Dependency Updates

Renovate opens pull requests for dependency updates, based on `config:recommended` with a dependency dashboard.
Only updates of GitHub Actions (major, minor and patch) are automerged, with a squash merge once the checks passed;
everything else, such as the `forecastle` chart, waits for a review. The `forecastle` chart gets one pull request for
each minor and each major version (`separateMultipleMinor`, `separateMultipleMajor`), not one for the newest only, so
that a version can be reviewed and rolled out on its own. Renovate changes `Chart.yaml` and `Chart.lock`; the archive is
not committed.

When changing the dependency version in `Chart.yaml` by hand, update the lock file, then commit `Chart.yaml` and
`Chart.lock` together:

```sh
 docker run \
   -e HOME=/tmp \
   --rm \
   -u $(id -u) \
   -v "$(pwd):/apps" \
   -w /apps \
   alpine/helm dependency update .
```

See the [Helm docs](https://helm.sh/docs/topics/charts/#chart-dependencies) for details on chart dependencies.
