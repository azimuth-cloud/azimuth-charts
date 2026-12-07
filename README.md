# Azimuth charts

These Helm charts package Kubernetes applications for use with Azimuth.
If you use the Azimuth portal, your site administrator chooses which applications appear in your tenancy.

| Application | What it provides |
| --- | --- |
| [Argo CD](./argocd-azimuth/) | Deploy applications from Git repositories. |
| [BinderHub](./binderhub-azimuth/) | Build and launch a notebook environment from a repository. |
| [DaskHub](./daskhub-azimuth/) | Run Dask workloads from Jupyter notebooks. |
| [JupyterHub](./jupyterhub-azimuth/) | Give each user a notebook server. |
| [Kubeflow](./kubeflow-azimuth/) | Run machine learning workflows using the upstream Kubeflow manifests packaged as Helm charts. |
| [Inference Runtime](./azimuth-inference/values.yaml) | Serve models with llama.cpp. |
| [Slinky](./slinky-azimuth/) | Run a Slurm cluster with the Azimuth Apps Operator. |

Cluster administrators can also use the [patch-cves chart](./patch-cves/) to apply mitigations to cluster nodes.

## Finding a chart version

```sh
helm repo add azimuth-charts https://azimuth-cloud.github.io/azimuth-charts
helm repo update azimuth-charts
helm search repo azimuth-charts --versions
```

For a chart built on an upstream application, check its `Chart.yaml` for the upstream dependency version and its `values.yaml` for the settings Azimuth supplies.
For example, [JupyterHub's values](./jupyterhub-azimuth/values.yaml) define the notebook profiles users can choose from.

## Changing a chart

The portal supplies notebook CPU, memory and storage settings through the JupyterHub form.
Pass the corresponding values when linting the chart locally:

```sh
helm dependency build jupyterhub-azimuth
helm lint jupyterhub-azimuth \
  --set jupyterhub.singleuser.cpu.limit=1 \
  --set-string jupyterhub.singleuser.memory.limit=2G \
  --set-string jupyterhub.singleuser.storage.capacity=10Gi
```

For Kubeflow, [build the chart from the Kustomize manifests](./kubeflow-azimuth/README.md#rebuilding-the-chart) first.
The [publish workflow](./.github/workflows/publish-charts.yaml) packages the charts on pushes to `main` and on tags.
The [PR integration tests](./.github/workflows/test-pr.yaml) use OpenStack credentials to provision Azimuth and test selected applications.
