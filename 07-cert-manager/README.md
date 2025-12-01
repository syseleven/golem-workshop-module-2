# cert-manager

**This installation is required only once per cluster.**

[ArtifactHub - cert-manager](https://artifacthub.io/packages/helm/cert-manager/cert-manager)

### Install and configure cert-manager

```shell
helm repo add jetstack https://charts.jetstack.io
```

```shell
helm repo update
```

```shell
kubectl create namespace cert-manager
```

```shell
helm upgrade --install cert-manager jetstack/cert-manager --namespace cert-manager --version v1.18.2 --set crds.enabled=true
```

## Configuration for route53

* Add AWS cert-manager Secret Key to `credentials-secret.yaml`
* Add AWS cert-manager Access Key to `clusterissuer.yaml`

* Create ClusterIssuer

```shell
kubectl apply -f credentials-secret.yaml
kubectl apply -f clusterissuer.yaml
```

* Create wildcard certificate and be a little patient...

```shell
kubectl apply -f certificate.yaml
```

## Enable default certificate

* If you have chosen traefik as an ingress-controller, apply the traefik default `tlsstore.yaml`.
