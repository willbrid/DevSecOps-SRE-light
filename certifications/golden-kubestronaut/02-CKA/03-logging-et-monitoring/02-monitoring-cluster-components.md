# Monitoring des composants du cluster

> Surveiller un cluster Kubernetes : quoi observer, comment les métriques sont collectées, et déployer/utiliser le **Metrics Server** pour des métriques **temps réel**.

### Quoi surveiller

- **Nœuds** : santé, CPU, mémoire, réseau, disque.
- **Pods** : nombre et performance par Pod (CPU/mémoire).
- **Cluster** : nombre de nœuds, Pods, namespaces, controllers.
- **Signaux d'autoscaling** : métriques utilisées par **HPA** et **VPA**.

**Objectifs d'une solution de monitoring** : collecter les métriques (nœuds/Pods), les stocker (court et/ou long terme), offrir requêtes, visualisation, alerting et historique.

### Options populaires

- **Métriques légères** : **Metrics Server** (pour `kubectl top` et l'autoscaling).
- **Séries temporelles** : **Prometheus + Grafana** (stockage long terme, visualisation).
- **Logs + métriques** : **Elastic Stack** (ELK/EFK).
- **Managé/commercial** : Datadog, Dynatrace, etc.

### Historique : Heapster → Metrics Server

Heapster assurait historiquement la collecte des métriques. Il est **déprécié** et remplacé par le **Metrics Server**, solution **en mémoire** plus légère pour les métriques de base et les signaux d'autoscaling.

### Metrics Server

- En général **un** Metrics Server par cluster.
- Il **scrape** les métriques des **kubelets**, les agrège et les garde **en mémoire**.
- **Pas de persistance** : aucune série temporelle sur disque/base.
- Pour l'historique, l'analyse de tendance ou l'alerting avancé → **Prometheus** (+ stockage) ou un service managé.

> Le Metrics Server fournit des métriques **temps réel légères** pour `kubectl top` et l'**HPA**. Ce n'est **pas** une base de séries temporelles.

### Comment les métriques sont collectées

1. Chaque nœud exécute le **kubelet**, qui embarque les fonctions **cAdvisor**.
2. **cAdvisor** mesure l'usage ressources des conteneurs du nœud.
3. Le kubelet expose ces métriques via ses endpoints **metrics/summary**.
4. Le **Metrics Server** interroge l'API du kubelet sur tous les nœuds, puis sert les données via l'API **`metrics.k8s.io`** (pour `kubectl` et l'HPA).

### Déployer le Metrics Server

Minikube :
```bash
minikube addons enable metrics-server
```

Manifests upstream :
```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

Une fois démarré et après un premier scrape, l'API `metrics.k8s.io` répond et `kubectl top` renvoie les métriques courantes.

### Visualiser avec `kubectl top`

```bash
kubectl top node     # CPU(cores)/CPU% / MEMORY(bytes)/MEMORY% par nœud
kubectl top pod      # consommation par Pod
```

| Portée | Commande | Usage |
| ------ | -------- | ----- |
| Nœuds | `kubectl top node` | CPU/mémoire des nœuds |
| Pods | `kubectl top pod` | Ressources par Pod |
| Autoscaling | HPA lit `metrics.k8s.io` | Décisions de scaling |
| Long terme | Prometheus + Grafana | Historique et visualisation |

### Mises à jour par rapport à la documentation officielle

- **Installation du Metrics Server** : la méthode actuelle est d'appliquer le manifeste de release (`components.yaml` ci-dessus) ou le chart Helm officiel ; l'ancien chemin `deploy/1.8+/` du dépôt n'existe plus.
- **Flag fréquent en lab/dev** : si les kubelets utilisent des certificats auto-signés, le Metrics Server reste en échec tant qu'on n'ajoute pas `--kubelet-insecure-tls` (et souvent `--kubelet-preferred-address-types=InternalIP`) à son déploiement. Point de dépannage classique quand `kubectl top` renvoie une erreur TLS.
- **Metrics Server = API agrégée** : il s'enregistre comme **APIService** `v1beta1.metrics.k8s.io` auprès de l'API server (aggregation layer). D'où les ClusterRoleBindings `auth-delegator`/`auth-reader` créés — nécessaires pour l'authentification déléguée.
- **`kubectl top` a des options utiles** : `kubectl top pod --containers` (par conteneur), `-n <ns>` / `-A`, `--sort-by=cpu|memory`. À connaître pour l'examen.
- **Métriques custom/externes pour l'HPA** : au-delà de CPU/mémoire (via Metrics Server), l'HPA v2 peut scaler sur des **custom metrics** (`custom.metrics.k8s.io`) ou **external metrics** (`external.metrics.k8s.io`), typiquement servies par l'**adapter Prometheus** — Metrics Server ne couvre que les métriques ressources.
- **cAdvisor** : toujours intégré au kubelet ; ses métriques détaillées par conteneur sont aussi exposées sur `/metrics/cadvisor` du kubelet et scrapées directement par Prometheus (indépendamment du Metrics Server).
- **Pile Prometheus moderne** : pour le long terme, l'usage courant est le chart **kube-prometheus-stack** (Prometheus Operator + Grafana + Alertmanager + exporters), plutôt qu'un déploiement manuel.

### À retenir

- **Metrics Server = métriques temps réel en mémoire** → `kubectl top` et **HPA** ; **jamais** d'historique (ça, c'est Prometheus).
- **Chaîne de collecte** : conteneurs → **cAdvisor** (dans le kubelet) → endpoints du kubelet → **Metrics Server** → API **`metrics.k8s.io`**.
- **Heapster est mort**, remplacé par Metrics Server.
- `kubectl top node` / `kubectl top pod` (options `--containers`, `-A`, `--sort-by`) pour l'inspection rapide.
- **Dépannage clé** : certificats kubelet auto-signés → ajouter `--kubelet-insecure-tls` ; vérifier l'APIService `v1beta1.metrics.k8s.io`.
- **Pour aller plus loin** : Prometheus + Grafana (historique, alerting), métriques **custom/external** pour l'HPA via l'adapter Prometheus ; en prod, **kube-prometheus-stack**.

### Liens utiles

- Concepts Kubernetes (accueil) : https://kubernetes.io/docs/concepts
- Metrics Server (dépôt officiel) : https://github.com/kubernetes-sigs/metrics-server
- Resource Metrics Pipeline (doc) : https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/
- Outils de monitoring des ressources : https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-usage-monitoring/
- HPA (walkthrough) : https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/
