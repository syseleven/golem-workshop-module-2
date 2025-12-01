# Ingress Controller: traefik

**This installation is required only once per cluster.**

[ArtifactHub - traefik](https://artifacthub.io/packages/helm/traefik/traefik)

* Install traefik ingress controller

### Add traefik Helm Repo and update Cache

```shell
helm repo add traefik https://traefik.github.io/charts
helm repo update
```

### Install traefik Controller with provided values.yaml, particular version

* Helm commands can be lengthy and confusing, so let's do a drill down:

Example syntax:
```shell
helm upgrade --install -f <VALUES-FILE> --create-namespace --namespace <NAMESPACE> <RELEASE> <REPOSITORY>/<CHART> --version=<VERSION>
```

Now let's install it:
```shell
helm upgrade --install -f values.yaml --create-namespace --namespace traefik traefik traefik/traefik --version=37.4.0
```

### Check if traefik is up and running

```shell
kubectl --namespace traefik get services -o wide -w traefik
```

### Verify

* determine the EXTERNAL-IP of traefik loadbalancer service

  ```shell
  kubectl -n traefik get svc
  ```

* Visit the default backend
  * Browse http://EXTERNAL-IP or
  * `curl http://<EXTERNAL-IP>`

* Expected result:

  `404 page not found`

---

## Conclusion

* You have now installed traefik as an ingress controller in your cluster
* it is a central entrypoint reachable from the internet through one public IP address
* it receives traffic and can forward requests to multiple endpoints
