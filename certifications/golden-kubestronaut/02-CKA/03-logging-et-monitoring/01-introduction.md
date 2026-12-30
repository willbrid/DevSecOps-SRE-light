# Introduction

> Vue d'ensemble des stratégies d'observabilité Kubernetes : surveiller les composants et les nœuds, collecter et centraliser les logs, visualiser les métriques, et configurer des alertes.

On commence par le **monitoring du control-plane et des nœuds**, puis les **métriques applicatives** et leur visualisation. Ensuite les **fondamentaux du logging** : debug rapide au niveau Pod avec `kubectl logs`, accès aux logs des nœuds et du kubelet, et options d'**agrégation cluster-wide**. Enfin, les architectures de logging centralisé, les dashboards et les règles d'alerte.

### Objectifs

- **Monitoring des composants** : API server, scheduler, controller-manager, etcd, kubelets, santé/ressources des nœuds.
- **Monitoring applicatif** : exposer et scraper des métriques, `metrics-server`, **Prometheus** (collecte), **Grafana** (visualisation).
- **Fondamentaux du logging** : `kubectl logs` pour le debug, logs des nœuds et du kubelet, collecteurs cluster-level.
- **Agrégation centralisée** : Fluentd / Fluent Bit, Logstash, **EFK** (Elasticsearch/Kibana), ou **Loki** en alternative.
- **Alerting & dashboards** : Alertmanager, règles d'alerte, dashboards Grafana.

### Domaines et outils

| Domaine | Couvre | Outils / commandes |
| ------- | ------ | ------------------ |
| Monitoring cluster & nœuds | Santé du control-plane, métriques kubelet/nœud, etcd | Prometheus, `metrics-server`, node-exporter |
| Métriques applicatives | Instrumentation et scraping | Librairies client Prometheus, endpoints `/metrics` |
| Collecte & agrégation de logs | Logs Pod/nœud, stockage centralisé | `kubectl logs`, Fluentd, Fluent Bit, Logstash |
| Stockage & recherche de logs | Indexation, requêtes, visualisation | Elasticsearch, Loki, Kibana, Grafana |
| Alerting & visualisation | Règles, routage de notifications, dashboards | Alertmanager, Grafana, Prometheus Alerting |
| Debug rapide | Dépannage immédiat | `kubectl logs`, `kubectl describe`, `kubectl exec` |

### Commandes de dépannage rapide

```bash
kubectl logs <pod> [-c <container>]        # logs d'un conteneur
kubectl logs -f <pod>                      # suivre en continu
kubectl describe pod <pod>                 # events de la ressource
kubectl exec -it <pod> -- /bin/sh          # shell dans un conteneur
```

> **Métriques vs logs** : les **métriques** pour les tendances et l'alerting, les **logs** pour le debug détaillé et l'investigation. Combiner les deux = observabilité complète.

> Ne pas envoyer de données sensibles/PII vers un backend de logs externe sans **masquage, chiffrement et contrôle d'accès** stricts. Vérifier rétention et politiques d'accès avant d'exporter hors cluster.

### Cas pratiques

- Déployer `metrics-server` et valider avec `kubectl top`.
- Installer Prometheus + Grafana, créer un dashboard CPU/mémoire.
- Instrumenter une app avec un endpoint `/metrics` et la faire scraper par Prometheus.
- Debugger un Pod en échec avec `kubectl logs`, puis router les logs vers Fluent Bit et les voir dans Kibana/Grafana.
- Configurer Alertmanager (ex. pression mémoire d'un nœud, `CrashLoopBackOff`) et tester le routage.

### Mises à jour par rapport à la documentation officielle

- **`kubectl top` dépend de `metrics-server`** : sans lui (ou un autre fournisseur de la Metrics API), `kubectl top nodes/pods` échoue avec `Metrics API not available`. `metrics-server` sert les métriques **temps réel** (CPU/mémoire) via l'API `metrics.k8s.io` ; il n'est **pas** un système de stockage historique (c'est le rôle de Prometheus).
- **Deux « piles » de métriques distinctes** : la **Metrics API** (`metrics.k8s.io`, `custom.metrics.k8s.io`, `external.metrics.k8s.io`) alimente `kubectl top` et l'**autoscaling** (HPA/VPA) ; Prometheus est une solution de monitoring séparée pour les tableaux de bord et l'alerting. Ne pas confondre `metrics-server` et Prometheus.
- **D'où viennent les logs** : `kubectl logs` lit les logs du conteneur **via le kubelet**, qui les récupère auprès du **container runtime (CRI)** — depuis la suppression de dockershim, il n'y a plus de dépendance à Docker pour cela.
- **Logs des composants du control-plane** : avec kubeadm, API server/scheduler/controller-manager/etcd tournent en **static Pods** → leurs logs se lisent avec `kubectl logs -n kube-system <pod>` ; en secours (API server HS), via `crictl logs` ou `journalctl -u kubelet` sur le nœud.
- **Récupérer les logs d'un nœud** : fonctionnalité **Node log query** (`kubectl get --raw "/api/v1/nodes/<node>/proxy/logs/..."`, et l'option `kubelet` associée) permet d'interroger les logs systemd/fichiers d'un nœud à distance — utile quand on n'a pas d'accès SSH.
- **Installation moderne de Prometheus** : plutôt qu'un déploiement manuel, on utilise généralement le **Prometheus Operator** / le chart **kube-prometheus-stack** (Prometheus + Alertmanager + Grafana + exporters préconfigurés). Les `ServiceMonitor`/`PodMonitor` déclarent les cibles à scraper de façon déclarative.
- **Pile de logs EFK → souvent remplacée par Loki** : Loki (indexation par labels, pas du contenu) est plus léger qu'Elasticsearch et s'intègre nativement à Grafana ; Fluent Bit est le collecteur léger le plus courant aujourd'hui (Fluentd reste pour des pipelines plus riches).

### À retenir

- **Observabilité = métriques + logs (+ traces)** : métriques pour tendance/alerting, logs pour le debug.
- **`kubectl logs` / `describe` / `exec`** = trio de debug immédiat d'un Pod.
- **`metrics-server`** (Metrics API, temps réel, requis par `kubectl top` et l'HPA) ≠ **Prometheus** (stockage historique, dashboards, alerting).
- **Chaîne de logs** : conteneur → kubelet (via CRI) → `kubectl logs` ; agrégation cluster-wide via **Fluent Bit/Fluentd** → **Loki** ou **Elasticsearch** → **Grafana/Kibana**.
- **Alerting** via **Alertmanager** (routage des notifications) couplé aux règles Prometheus.
- **Sécurité** : masquer/chiffrer les logs sensibles avant tout export hors cluster.
- **Pratique moderne** : installer via **kube-prometheus-stack** (Operator, `ServiceMonitor`) ; interroger les logs de nœud via **Node log query** quand SSH n'est pas disponible.

### Liens utiles

- Concepts Kubernetes (accueil) : https://kubernetes.io/docs/concepts
- Logging / Observabilité (doc officielle) : https://kubernetes.io/docs/concepts/cluster-administration/logging/
- Metrics Server : https://github.com/kubernetes-sigs/metrics-server
- Prometheus : https://prometheus.io/ — Grafana : https://grafana.com/
- Fluentd : https://www.fluentd.org/ — Fluent Bit : https://fluentbit.io/
- Elasticsearch : https://www.elastic.co/ — Kibana : https://www.elastic.co/kibana/
- Loki : https://grafana.com/oss/loki/
- Alertmanager : https://prometheus.io/docs/alerting/latest/alertmanager/
