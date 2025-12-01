# Deployment with Ingress and TLS

## Preparation

* Before you begin with the actual exercise please make sure to follow these steps to work in your own environment:

  ```shell
  kubectl create namespace <YOURNAME>
  kubectl config set-context --current --namespace="${YOURNAME}"
  ```

* Clone this repository to your working station and change into the directory for this exercise

---

## Exercise

Deploy a web application that makes use of external-dns, cert-manager and ingress-controller.

* Edit hostnames in `web-application/deployment/ingress.yaml`

* Deploy application

  ```shell
  kubectl apply -f web-application/deployment/web-application.yaml
  ```

* Deploy Ingress

  ```shell
  kubectl apply -f web-application/deployment/ingress.yaml
  ```

## Verify

* Watch the logs of external-dns, cert-manager and ingress-controller

  ```shell
  kubectl -n external-dns logs -f deployments/external-dns
  
  kubectl -n cert-manager logs -f deployments/cert-manager
  
  kubectl -n traefik logs -f deployments/traefik
  ```

## Conclusion

* the web application in your personal namespace is now fully integrated into cert-manager, external-dns and ingress-controller
* you can control certificate, dns entries and http routes completely through k8s resources
