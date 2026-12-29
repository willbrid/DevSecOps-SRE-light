# DaemonSets

> Un **DaemonSet** garantit qu'une copie d'un Pod tourne sur **chaque nœud** (ou un sous-ensemble). Contrairement aux ReplicaSets/Deployments (nombre de réplicas), il vise la **couverture des nœuds** : un Pod par nœud.

### Comportements clés

- Quand un **nouveau nœud** rejoint le cluster, le controller y planifie automatiquement le Pod du DaemonSet.
- Quand un **nœud est retiré**, le Pod du DaemonSet sur ce nœud est **supprimé**.
- On peut cibler **tous** les nœuds ou un **sous-ensemble** via selectors, node affinity ou tolerations.

### Cas d'usage courants

- **Monitoring/métriques par nœud** : Prometheus node-exporter, agents Datadog.
- **Collecte de logs** : Fluentd, Fluent Bit.
- **Agents réseau / plugins CNI** : Calico, Cilium.
- **kube-proxy** (souvent déployé en DaemonSet).

| Cas | Pourquoi un DaemonSet |
| --- | --------------------- |
| Agents logs/monitoring node-local | Un Pod par nœud → collecte sur **tous** les nœuds |
| Agents réseau/CNI | Le réseau exige un agent **sur chaque nœud** |
| Composants type kube-proxy | Services système devant tourner **partout** |
| Singletons par nœud | Garantit la **couverture** plutôt qu'un nombre de réplicas |

### Structure du manifeste

Même structure que les autres controllers (`apiVersion`, `kind`, `metadata`, `spec` + `spec.template`). En `apps/v1`, un **`spec.selector`** correspondant aux labels du template est **requis**.

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: monitoring-daemon
spec:
  selector:
    matchLabels:
      app: monitoring-agent
  template:
    metadata:
      labels:
        app: monitoring-agent
    spec:
      containers:
      - name: monitoring-agent
        image: monitoring-agent:latest
```

> `spec.selector.matchLabels` doit **correspondre** aux labels de `spec.template.metadata.labels`, sinon l'API **rejette** le DaemonSet (même règle que ReplicaSet/Deployment).

#### Créer et gérer

```bash
kubectl apply -f daemonset.yaml
kubectl get daemonsets        # ou : kubectl get ds
kubectl describe daemonset monitoring-daemon
```

Sortie `get ds` — colonnes **DESIRED / CURRENT / READY / UP-TO-DATE / AVAILABLE** (DESIRED = nombre de nœuds éligibles, pas un nombre fixe choisi).

```bash
kubectl create deployment monitoring-daemon --image=monitoring-agent:latest --dry-run=client -o yaml > manifest.yaml
```

Ensuite on transforme le manifest en un manifest daemonset :
- remplacer le kind **Deployment** par **DaemonSet**
- supprimer les champs **replicas**, **strategy** ainsi que tout bloc d’état (champ **status**) généré par la simulation (« dry-run ») du déploiement.
- se rassurer que **spec.selector.matchLabels** correspond à **spec.template.metadata.labels**

#### Scheduling : évolution historique

- **Avant v1.12** : le controller créait les Pods avec **`nodeName` fixé** → liés directement aux nœuds, **contournant le scheduler**.
- **Depuis v1.12** : il crée les Pods **sans `nodeName`** et s'appuie sur le **kube-scheduler**, via des contraintes de **node affinity** + **tolerations**. Avantage : le scheduler prend en compte les **conditions des nœuds, les taints** et autres contraintes, comme pour les autres workloads.

### Mises à jour par rapport à la documentation officielle

- **Tolerations automatiques** : le controller ajoute d'office aux Pods de DaemonSet des tolerations pour les taints de nœud (`node.kubernetes.io/not-ready`, `unreachable`, `disk-pressure`, `memory-pressure`, `pid-pressure`, `unschedulable`, plus `network-unavailable` pour les Pods en `hostNetwork`) → ses Pods tournent aussi sur des nœuds *cordonnés* ou sous pression. La toleration du taint **`node-role.kubernetes.io/control-plane:NoSchedule` n'est pas ajoutée** : il faut la déclarer dans le template pour couvrir les nœuds control-plane (kube-proxy déclare la sienne dans son manifeste). Point clé souvent testé.
- **Stratégies de mise à jour** : `spec.updateStrategy` accepte **`RollingUpdate`** (défaut, avec `maxUnavailable` et, plus récemment, `maxSurge`) et **`OnDelete`** (les Pods ne sont remplacés que lorsqu'on les supprime manuellement). Équivalent du rollout des Deployments, adapté au « un par nœud ».
- **Cibler un sous-ensemble = `spec.template.spec.nodeSelector` / nodeAffinity** : par ex. `nodeSelector: {gpu: "true"}` pour ne déployer l'agent que sur les nœuds GPU. Sans sélecteur, le DaemonSet vise **tous** les nœuds éligibles.
- **Pas de `replicas`** : un DaemonSet n'a **pas** de champ `replicas` — le nombre de Pods = nombre de nœuds éligibles, géré automatiquement. Erreur classique de débutant.
- **`revisionHistoryLimit`** existe aussi (comme pour les Deployments) pour conserver l'historique des ControllerRevisions et permettre `kubectl rollout undo daemonset/<nom>`.

### À retenir

- **DaemonSet = un Pod par nœud** (couverture), là où Deployment/ReplicaSet gèrent un **nombre** de réplicas. **Pas de champ `replicas`.**
- Idéal pour les **agents node-local** : monitoring, logs, CNI, kube-proxy.
- **Auto-scaling par les nœuds** : +1 nœud → +1 Pod ; −1 nœud → −1 Pod.
- **Règle d'or** : `selector` = labels du template (sinon rejet par l'API).
- **Depuis v1.12**, les Pods passent par le **scheduler** (node affinity + tolerations), plus de `nodeName` codé en dur.
- **Nouveautés vs leçon** : **tolerations auto** (nœuds sous pression ou *cordonnés*), mais toleration control-plane **à déclarer soi-même** ; `updateStrategy` **RollingUpdate** (maxUnavailable/maxSurge) **ou OnDelete** ; cibler un sous-ensemble via `nodeSelector`/affinity ; `rollout undo` possible ; kube-proxy parfois **remplacé** (Cilium) sur clusters récents.

### Liens utiles

- Concepts Kubernetes (accueil) : https://kubernetes.io/docs/concepts
- DaemonSet (doc officielle) : https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/
- Projet Calico : https://projectcalico.docs.tigera.io/
