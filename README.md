# signalflag-controller

The Helm chart and manifests for running SignalFlag workers in your own Kubernetes cluster.

For each berth you define, the controller creates a namespace with the service accounts and RBAC that SignalFlag workers need. It also runs the service that picks up the berth's work.

This repository holds the chart, a Kustomize base rendered from it, and the install guide. The controller's source isn't here. SignalFlag builds the controller image, and each release copies the generated CRDs and RBAC into this repository.

## Status

In development. The controller image is published as `public.ecr.aws/resim/signalflag-controller`, and the chart installs the version its `appVersion` names. The PoolHandler image is `public.ecr.aws/resim/signalflag-poolhandler`, versioned separately; the chart's default is the version tested with its controller. The chart itself isn't released yet, and the API, `respawn.resim.io/v2alpha1`, may change.

## Install

You need:

- Kubernetes 1.30 or later, with an IAM OIDC provider on EKS.
- Nodes that can reach the internet, to pull the images and reach SignalFlag.
- Two IAM roles for each berth, for its `worker` and `customer` ServiceAccounts. Each trusts the cluster's OIDC provider for `system:serviceaccount:<berth name>:worker` or `:customer`.
- A CNI that enforces NetworkPolicy, if you want the berths' NetworkPolicies enforced. Each berth creates NetworkPolicies that isolate its workload pods, but the cluster ignores them without enforcement. On EKS, the vpc-cni add-on doesn't enforce them by default: set `enableNetworkPolicy` to `"true"` in its configuration.

Install the chart, listing the SignalFlag environments your berths run work for:

```sh
helm install signalflag-controller charts/signalflag-controller \
  --namespace respawn-system --create-namespace --set 'environments={prod}'
```

Then create a berth. Its name is also its namespace's name:

```yaml
apiVersion: respawn.resim.io/v2alpha1
kind: Berth
metadata:
  name: my-berth
spec:
  orgID: example.com
  environment: prod
  poolLabel: my-pool
  identity:
    workerRoleARN: arn:aws:iam::123456789012:role/my-berth-worker
    customerRoleARN: arn:aws:iam::123456789012:role/my-berth-customer
```

A pool label is yours to choose, but labels starting with `signalflag` or `resim` are reserved for SignalFlag's own clusters.

## Run work

A PoolHandler polls SignalFlag for your pool label's work and launches the workers in your berths. Put the credential SignalFlag gives you in a Secret, then turn on the chart's Harbormaster, which deploys the PoolHandler:

```sh
kubectl -n respawn-system create secret generic resim-api-credentials \
  --from-literal=client_id=... --from-literal=client_secret=... --from-literal=token_url=...
helm upgrade signalflag-controller charts/signalflag-controller --namespace respawn-system --reset-then-reuse-values \
  --set harbormaster.enabled=true --set harbormaster.environment=prod --set harbormaster.poolHandler.poolLabel=my-pool \
  --set harbormaster.workerAPIURL=https://workerapi.resim.ai/worker/v1
```

`--reset-then-reuse-values` keeps your settings and takes the new chart's defaults, such as the PoolHandler image. `--reuse-values` keeps the previous chart's defaults too.

## Licence

MIT. See [LICENSE](LICENSE).
