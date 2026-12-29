# Multiple Schedulers

> Faire tourner **plusieurs schedulers** dans un cluster : chacun avec un `schedulerName` unique, les Pods choisissant le leur, avec déploiement, RBAC, leader election (HA) et troubleshooting.

## Pourquoi plusieurs schedulers ?

Kubernetes inclut un scheduler par défaut (`default-scheduler`) qui place les Pods en respectant taints/tolerations, node affinity, etc. Pour une **logique de placement spécialisée** (scoring custom, validation supplémentaire, algorithme différent), on peut lancer un ou plusieurs schedulers additionnels, chacun avec un **nom unique**. Un Pod demande un scheduler précis via le champ **`schedulerName`**.

### Comment un Pod choisit son scheduler

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
  - name: nginx
    image: nginx
  schedulerName: my-scheduler
```

> Si `schedulerName` est omis, c'est le **`default-scheduler`** qui prend le Pod.

### Configuration minimale d'un scheduler

Chaque process de scheduler a besoin d'une config avec un `schedulerName` unique :

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
- schedulerName: my-scheduler
```

### Options de déploiement

| Option | Quand | Notes |
| ------ | ----- | ----- |
| **Pod unique** | Tests / setups simples | Rapide ; **pas HA** sauf plusieurs replicas + leader election |
| **Deployment** | Production / HA | Scheduler packagé en image, ServiceAccount + RBAC, leader election |
| **Binaire custom** | Scheduling spécialisé | Son propre binaire, ou kube-scheduler avec plugins/config custom |

### Exécuter en Pod autonome

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-scheduler
  namespace: kube-system
spec:
  containers:
  - name: kube-scheduler
    image: registry.k8s.io/kube-scheduler:v1.22.0
    command:
      - kube-scheduler
      - --kubeconfig=/etc/kubernetes/scheduler.conf
      - --config=/etc/kubernetes/my-scheduler-config.yaml
    volumeMounts:
      - name: config-volume
        mountPath: /etc/kubernetes
  volumes:
    - name: config-volume
      configMap:
        name: my-scheduler-config
```

> Créer le `ConfigMap` et le kubeconfig **avant** d'appliquer le Pod.

### Leader election (haute disponibilité)

Avec plusieurs replicas d'un même scheduler, activer la **leader election** pour qu'**une seule** instance décide à la fois :

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
- schedulerName: my-scheduler
leaderElection:
  leaderElect: true
  resourceNamespace: kube-system
  resourceName: lock-object-my-scheduler
```

- Un seul replica → `leaderElect: false` possible.
- Plusieurs replicas → **toujours** activer la leader election, avec un **`resourceName` unique** par déploiement (sinon les verrous se télescopent).

### Exécuter en Deployment (production)

Étapes : packager le binaire en image → push vers un registre → **ServiceAccount + ClusterRoleBinding** → config via **ConfigMap** montée → **leader election** pour la HA.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-scheduler
  namespace: kube-system
spec:
  replicas: 1
  selector:
    matchLabels:
      component: scheduler
      tier: control-plane
  template:
    metadata:
      labels:
        component: scheduler
        tier: control-plane
    spec:
      serviceAccountName: my-scheduler
      containers:
      - name: kube-second-scheduler
        image: gcr.io/my-gcp-project/my-kube-scheduler:1.0
        command:
          - /usr/local/bin/kube-scheduler
          - --config=/etc/kubernetes/my-scheduler/my-scheduler-config.yaml
        livenessProbe:
          httpGet:
            path: /healthz
            port: 10259
            scheme: HTTPS
          initialDelaySeconds: 15
        readinessProbe:
          httpGet:
            path: /healthz
            port: 10259
            scheme: HTTPS
        volumeMounts:
        - name: config-volume
          mountPath: /etc/kubernetes/my-scheduler
      volumes:
      - name: config-volume
        configMap:
          name: my-scheduler-config
```

**RBAC essentiel** :
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-scheduler
  namespace: kube-system
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: my-scheduler-as-kube-scheduler
subjects:
- kind: ServiceAccount
  name: my-scheduler
  namespace: kube-system
roleRef:
  kind: ClusterRole
  name: system:kube-scheduler
  apiGroup: rbac.authorization.k8s.io
```

### Appliquer, vérifier, diagnostiquer

```bash
kubectl apply -f my-scheduler-resources.yaml
kubectl get pods -n kube-system

# Le Pod reste Pending ?
kubectl describe pod nginx          # section Events

# Quel scheduler a placé le Pod ?
kubectl get events -o wide          # colonne SOURCE = nom du scheduler

# Logs du scheduler
kubectl logs my-scheduler -n kube-system
```
La colonne **SOURCE** de l'event `Scheduled` montre quel scheduler a assigné le Pod.

**Troubleshooting** : Pod bloqué en `Pending` → `describe pod` + events ; vérifier la santé du scheduler (probes) et ses flags `--config`/`--kubeconfig` ; vérifier le **RBAC** (ServiceAccount avec `system:kube-scheduler`) ; `resourceName` **uniques** si plusieurs schedulers distincts.

### Mises à jour par rapport à la documentation officielle

- **Flags insecure retirés du scheduler** : les flags `--port` et `--address` du kube-scheduler **n'ont plus d'effet et ont été supprimés en v1.24** ; les sondes liveness/readiness doivent utiliser **HTTPS** et le port par défaut est **10259** (l'ancien port insecure 10251 a été retiré). D'où l'absence de `--address=127.0.0.1` et les probes sur `10259/HTTPS`.
- **Registre d'images** : les images du projet se tirent depuis **`registry.k8s.io`** (l'ancien `k8s.gcr.io` est gelé). Utiliser `registry.k8s.io/kube-scheduler:<version>`.
- **Profils multiples dans un seul binaire** : un même kube-scheduler peut exposer **plusieurs `schedulerName`** via plusieurs entrées sous `profiles:` dans la `KubeSchedulerConfiguration` — souvent plus simple que lancer un second process.
- **Extension par plugins (scheduling framework)** : la façon moderne de personnaliser le scheduling est d'écrire des **plugins** (points d'extension `PreFilter`, `Filter`, `Score`, `Bind`…) compilés dans kube-scheduler, plutôt qu'un scheduler entièrement maison. Les **scheduler extenders** (webhooks) subsistent mais sont l'ancienne approche.
- **Verrou de leader election** : le type de verrou par défaut est **`leases`** (objets `coordination.k8s.io/Lease`) ; le `resourceName` crée le Lease dans `resourceNamespace`.
- **`version: second`** dans les labels est un simple label libre sans effet fonctionnel ; seul **`schedulerName`** relie le Pod au scheduler.

### Exemple complet

```yaml
# ============================================================
#  Lab — Second scheduler (my-scheduler)
#  Image par défaut relevée dans l'environnement : registry.k8s.io/kube-scheduler:v1.35.0
#  NB : le ServiceAccount et le ClusterRoleBinding sont déjà fournis par
#       l'environnement du lab (Question 3). Ils sont inclus ici pour que
#       le manifeste soit autonome ; kubectl apply est idempotent s'ils existent.
# ============================================================
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-scheduler
  namespace: kube-system
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: my-scheduler-as-kube-scheduler
subjects:
  - kind: ServiceAccount
    name: my-scheduler
    namespace: kube-system
roleRef:
  kind: ClusterRole
  name: system:kube-scheduler
  apiGroup: rbac.authorization.k8s.io
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-scheduler-config
  namespace: kube-system
data:
  my-scheduler-config.yaml: |
    apiVersion: kubescheduler.config.k8s.io/v1
    kind: KubeSchedulerConfiguration
    profiles:
      - schedulerName: my-scheduler
    leaderElection:
      leaderElect: false
---
apiVersion: v1
kind: Pod
metadata:
  name: my-scheduler
  namespace: kube-system
  labels:
    run: my-scheduler
spec:
  serviceAccountName: my-scheduler
  hostNetwork: false
  hostPID: false
  containers:
    - name: kube-second-scheduler
      image: registry.k8s.io/kube-scheduler:v1.35.0
      command:
        - /usr/local/bin/kube-scheduler
        - --config=/etc/kubernetes/my-scheduler/my-scheduler-config.yaml
      resources:
        requests:
          cpu: "0.1"
      livenessProbe:
        httpGet:
          path: /healthz
          port: 10259
          scheme: HTTPS
        initialDelaySeconds: 15
      readinessProbe:
        httpGet:
          path: /healthz
          port: 10259
          scheme: HTTPS
      securityContext:
        privileged: false
      volumeMounts:
        - name: config-volume
          mountPath: /etc/kubernetes/my-scheduler
  volumes:
    - name: config-volume
      configMap:
        name: my-scheduler-config
```

```yaml
---
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  schedulerName: my-scheduler
  containers:
    - name: nginx
      image: nginx
```

Appliquer et vérifier :

```bash
kubectl apply -f my-scheduler-lab.yaml
kubectl get pods -n kube-system          # my-scheduler doit être Running
kubectl get pods -w                      # nginx : ContainerCreating → Running
```

### À retenir

- **Plusieurs schedulers = plusieurs `schedulerName` uniques** ; un Pod en choisit un via `spec.schedulerName` (sinon `default-scheduler`).
- Config via **`KubeSchedulerConfiguration`** (champ `profiles[].schedulerName`) ; un même binaire peut porter **plusieurs profils**.
- **Déploiement** : Pod (test) vs **Deployment + ServiceAccount + ClusterRoleBinding `system:kube-scheduler`** (prod).
- **HA** : `leaderElect: true` + **`resourceName` unique** par scheduler (verrou de type Lease).
- **Vérifier** : `kubectl get events -o wide` (colonne SOURCE), `describe pod`, logs du scheduler.
- **Points modernes** : flags `--address`/`--port` **supprimés** (port **10259/HTTPS**) ; images via **`registry.k8s.io`** ; personnalisation via **plugins du scheduling framework**.

### Liens utiles

- Concepts Kubernetes (accueil) : https://kubernetes.io/docs/concepts
- Scheduling & Eviction : https://kubernetes.io/docs/concepts/scheduling-eviction/
- Configurer plusieurs schedulers : https://kubernetes.io/docs/tasks/extend-kubernetes/configure-multiple-schedulers/
- Configuration du kube-scheduler : https://kubernetes.io/docs/reference/config-api/kube-scheduler-config/v1/
- Scheduling Framework (plugins) : https://kubernetes.io/docs/concepts/scheduling-eviction/scheduling-framework/
- RBAC : https://kubernetes.io/docs/reference/access-authn-authz/rbac/
