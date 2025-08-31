# Learn Apache httpd on Containers and Kubernetes (Minikube)

This hands-on guide walks you through running Apache httpd in a container, then deploying and customizing it on Kubernetes using Minikube.

You can copy/paste the commands as you go. Sample manifests live under `k8s/` in this repo.

## Prerequisites

- Minikube installed and a running cluster: `minikube start`
- `kubectl` configured to talk to your Minikube: `kubectl get nodes`
- Docker or another local container runtime (Minikube provides one)
- `curl` (or a browser) for testing

Notes:
- All manifests assume the `default` namespace. If you prefer a dedicated namespace: `kubectl create ns web && kubectl config set-context --current --namespace=web`.
- The examples use the official `httpd:2.4` image.

---

## Part 1 — Run httpd in a local container (CaaS basics)

1) Pull the image:

```
docker pull httpd:2.4
```

2) Run it locally binding host port 8080 → container 80:

```
docker run --rm -p 8080:80 --name httpd-demo httpd:2.4
```

3) Test in another terminal:

```
curl -sI http://localhost:8080 | head -n1
```

4) Stop the container when done: Ctrl+C (or `docker stop httpd-demo`).

Key takeaways:
- Containers are ephemeral processes with isolated filesystems.
- httpd serves from `/usr/local/apache2/htdocs` by default in this image.

---

## Part 2 — Deploy httpd on Kubernetes (Minikube)

Files:
- `k8s/01-httpd-deployment.yaml` — A simple Deployment.
- `k8s/02-httpd-service.yaml` — A ClusterIP Service.

1) Apply the Deployment and Service:

```
kubectl apply -f k8s/01-httpd-deployment.yaml
kubectl apply -f k8s/02-httpd-service.yaml
```

2) Wait for the pod to become Ready:

```
kubectl get pods -w
```

3) Access the Service (two common options):

- Port-forward:

```
kubectl port-forward svc/httpd 8080:80
```

Open http://localhost:8080

- Or let Minikube open a URL for you:

```
minikube service httpd --url
```

4) Check logs and health:

```
kubectl logs deploy/httpd
kubectl describe deploy/httpd
kubectl get endpoints httpd -o wide
```

5) Scale up:

```
kubectl scale deploy/httpd --replicas=3
kubectl get pods -o wide
```

---

## Part 3 — Customize content via ConfigMap (no custom image)

Files:
- `k8s/03-httpd-configmap.yaml` — Provides a custom `index.html`.
- `k8s/04-httpd-deployment-with-configmap.yaml` — Mounts the content into httpd.

1) Create the ConfigMap and replacement Deployment:

```
kubectl apply -f k8s/03-httpd-configmap.yaml
kubectl apply -f k8s/04-httpd-deployment-with-configmap.yaml
```

This deployment mounts the `index.html` into `/usr/local/apache2/htdocs/index.html` using a subPath volume mount.

2) Verify the updated page:

```
kubectl rollout status deploy/httpd
kubectl port-forward svc/httpd 8080:80
curl -s http://localhost:8080 | head -n5
```

Tip: You can update the `index.html` in the ConfigMap and redeploy to see changes propagate.

---

## Part 4 — Optional: Ingress with host routing

File:
- `k8s/05-httpd-ingress.yaml` — Routes `http://httpd.localtest.me/` to the `httpd` service.

1) Enable Minikube’s ingress addon:

```
minikube addons enable ingress
```

2) Apply the Ingress:

```
kubectl apply -f k8s/05-httpd-ingress.yaml
```

3) Test via a friendly hostname:

```
curl -sI http://httpd.localtest.me/ | head -n1
```

Note: `*.localtest.me` resolves to `127.0.0.1` automatically, so you don’t need to edit `/etc/hosts`.

If your Minikube uses a non-local IP, either run `minikube tunnel` in another terminal (for LoadBalancer/Ingress) or curl the Minikube IP directly: `curl -H 'Host: httpd.localtest.me' http://$(minikube ip)/`.

---

## Part 5 — Rollouts, updates, and debugging

- Update image version:

```
kubectl set image deploy/httpd httpd=httpd:2.4-alpine
kubectl rollout status deploy/httpd
kubectl rollout history deploy/httpd
```

- Roll back if needed:

```
kubectl rollout undo deploy/httpd
```

- Tail logs across pods:

```
kubectl logs -l app=httpd -f --max-log-requests 10
```

- Exec into a pod for inspection:

```
kubectl exec -it deploy/httpd -- sh
```

---

## Part 6 — Cleanup

Remove all example resources:

```
kubectl delete -f k8s/05-httpd-ingress.yaml --ignore-not-found
kubectl delete -f k8s/04-httpd-deployment-with-configmap.yaml --ignore-not-found
kubectl delete -f k8s/03-httpd-configmap.yaml --ignore-not-found
kubectl delete -f k8s/02-httpd-service.yaml --ignore-not-found
kubectl delete -f k8s/01-httpd-deployment.yaml --ignore-not-found
```

Stop Minikube if you want:

```
minikube stop
```

---

## Appendix — What you learned

- How to run httpd in a container locally.
- How to deploy httpd on Kubernetes with a Deployment and Service.
- How to customize content using a ConfigMap without building a custom image.
- How to expose httpd via Ingress on Minikube.
- How to perform rollouts, scaling, and basic debugging.

Next ideas:
- Mount a full `httpd.conf` via ConfigMap to enable modules (e.g., proxy, status) and try a reverse proxy route.
- Build a custom image with your own config and static assets.
- Add liveness/readiness probes for deeper health checks.

