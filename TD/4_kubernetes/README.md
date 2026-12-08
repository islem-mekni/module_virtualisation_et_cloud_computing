                                      TD4 – Kubernetes
#1. Connexion et namespace
bash
kubectl version --client
kubectl get namespace
kubectl create namespace islem
kubectl config set-context --current --namespace=islem

#2. Pod

pod.yaml

yaml
apiVersion: v1
kind: Pod
metadata:
  name: kuard
spec:
  containers:
  - image: europe-west1-docker.pkg.dev/polytech-dijon/polytech-dijon/kuard:blue
    name: kuard
    ports:
    - containerPort: 8080
      name: http
      protocol: TCP
bash
kubectl apply -f pod.yaml
kubectl port-forward kuard 8080:8080

Kuard est accessible sur http://localhost:8080 (« Serving on 10.1.1.105 », l'IP du pod).

Schéma 1 : port-forward vers le Pod

Navigateur (Windows) → localhost:8080 → kubectl port-forward (WSL)
   → tunnel HTTPS → API Server (cluster GKE) → kubelet du nœud
   → Pod "kuard" (10.1.1.105) → conteneur :8080
#3. ReplicaSet

replicaset.yaml

yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: kuard-rs
  labels:
    app: frontend
    soft: nginx
spec:
  replicas: 1
  selector:
    matchLabels:
      app: frontend
      soft: nginx
  template:
    metadata:
      labels:
        app: frontend
        soft: nginx
    spec:
      containers:
      - image: europe-west1-docker.pkg.dev/polytech-dijon/polytech-dijon/kuard:blue
        name: kuard
        ports:
        - name: http
          containerPort: 8080
          protocol: TCP

Que pouvez-vous observer ? Après kubectl delete pod kuard-rs-gbcwh (IP 10.1.1.108), le ReplicaSet recrée immédiatement un nouveau pod kuard-rs-7kz5w (IP 10.1.1.111). Il maintient en permanence le nombre de pods demandé (replicas: 1). Le nouveau pod a un nom et une IP différents : les pods sont jetables. Le pod kuard créé sans ReplicaSet n'est pas concerné.

#4. Service
bash
kubectl expose replicaset kuard-rs
kubectl scale replicaset kuard-rs --replicas 3
kubectl port-forward svc/kuard-rs 8080:8080

Le Service fournit une IP virtuelle (ClusterIP) et un nom DNS stables. Il sélectionne les pods par leurs labels (app=frontend, soft=nginx), donc le nombre de pods et leurs redémarrages n'ont pas d'importance pour les clients.

Schéma 2 : port-forward vers le Service

Navigateur → localhost:8080 → kubectl port-forward svc/kuard-rs
   → l'API résout le Service et choisit UN pod (ici 10.1.1.111)
   → tunnel → kubelet → Pod kuard-rs-7kz5w :8080

Service kuard-rs (ClusterIP stable)
   ├── Pod 10.1.1.111
   ├── Pod 10.1.1.x
   └── Pod 10.1.1.y

Remarque : port-forward vers un Service se connecte à un seul pod, il ne répartit pas la charge (« Client addr: 127.0.0.1 » dans kuard). La répartition se fait seulement pour le trafic interne au cluster.

#5. Liveness Probe

pod-liveness.yaml : même pod, avec :

yaml
    livenessProbe:
      httpGet:
        path: /healthy
        port: 8080
      initialDelaySeconds: 5
      timeoutSeconds: 1
      periodSeconds: 10
      failureThreshold: 3

Que se passe-t-il ? Le kubelet appelle /healthy toutes les 10 s. En passant la sonde en « Fail », kuard répond 500. Un échec isolé est toléré : après 3 échecs consécutifs, le kubelet tue et redémarre le conteneur (RESTARTS passe de 0 à 1). Le pod garde son nom et son IP, seul le conteneur redémarre. L'historique de la sonde dans kuard repart à l'ID 1, et le port-forward est coupé (lost connection to pod).

#6. Requests & Limits

pod-resources.yaml : pod avec liveness probe, plus :

yaml
    resources:
      requests:
        cpu: "50m"
        memory: "128Mi"
      limits:
        cpu: "50m"
        memory: "128Mi"

Quelle est la QoS ?

bash
kubectl get pod kuard-liveness -o jsonpath='{.status.qosClass}'
# Guaranteed

La QoS est Guaranteed, car requests = limits pour le CPU et la mémoire. L'information est dans le champ status.qosClass.

Dépassement de la mémoire En allouant 500 MiB (limite : 128Mi), le conteneur est tué par le noyau puis redémarré :

Last State:     Terminated
  Reason:       OOMKilled
  Exit Code:    137

Dans kuard, la page ne répond plus, puis l'application revient avec 0 B de mémoire utilisée. Contrairement au CPU, qui est seulement ralenti (throttling), un dépassement de mémoire provoque l'arrêt du conteneur.








#7. Déploiement du frontend du TD3

L'image du frontend (nginx + index.html) n'avait pas été poussée au TD3. Elle a été reconstruite puis envoyée sur Artifact Registry.

Dockerfile

dockerfile
FROM nginx:latest
COPY index.html /usr/share/nginx/html/
EXPOSE 80
bash
docker build . -t mon-frontend
gcloud auth configure-docker europe-west1-docker.pkg.dev
docker tag mon-frontend europe-west1-docker.pkg.dev/polytech-dijon/polytech-dijon/frontend-2026:islem-mekni
docker push europe-west1-docker.pkg.dev/polytech-dijon/polytech-dijon/frontend-2026:islem-mekni

frontend.yaml : un Deployment de 2 réplicas et un Service

yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  labels:
    app: frontend-td3
spec:
  replicas: 2
  selector:
    matchLabels:
      app: frontend-td3
  template:
    metadata:
      labels:
        app: frontend-td3
    spec:
      containers:
      - name: frontend
        image: europe-west1-docker.pkg.dev/polytech-dijon/polytech-dijon/frontend-2026:islem-mekni
        ports:
        - name: http
          containerPort: 80
          protocol: TCP
---
apiVersion: v1
kind: Service
metadata:
  name: frontend
spec:
  selector:
    app: frontend-td3
  ports:
  - port: 80
    targetPort: 80
bash
kubectl apply -f frontend.yaml
kubectl get deployment,pod,svc
kubectl port-forward svc/frontend 8080:80

Résultat : les 2 pods frontend-7fc88b46df-* sont en Running derrière le Service frontend (ClusterIP 10.2.2.67, port 80). La page est accessible sur http://localhost:8080. Le port-forward vise le port 80, celui de nginx, et non 8080 comme pour kuard.

Le cluster peut télécharger l'image parce qu'elle est stockée dans un registre accessible. Une image construite seulement en local ne suffirait pas.
