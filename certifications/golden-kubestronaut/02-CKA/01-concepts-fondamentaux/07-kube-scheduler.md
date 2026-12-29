# Kube Scheduler

> Rôle du Kube Scheduler dans le **placement des pods** : sur quel nœud un pod doit être exécuté. Le scheduler **décide** ; c'est le **Kubelet** qui **crée réellement** le pod sur le nœud choisi.

### Vue d'ensemble du processus

La responsabilité première du scheduler est d'**assigner les pods aux nœuds** selon une série de critères, en s'assurant que le nœud retenu dispose de **ressources suffisantes** et respecte les **exigences** du pod (ex. nœuds dédiés à certaines applications, capacités variables).

Quand plusieurs pods et nœuds sont en jeu, le scheduler évalue chaque pod via un **processus en deux phases : filtrage puis classement**.

#### 1. Phase de filtrage (Filtering)

Le scheduler **élimine les nœuds** qui ne satisfont pas les exigences du pod : **CPU ou mémoire** insuffisants par rapport aux *requests*, taints non tolérés, `nodeSelector` ou affinité non satisfaits, etc.

→ Il ne reste que les **nœuds candidats** capables d'accueillir le pod.

#### 2. Phase de classement (Ranking)

Parmi les nœuds restants, le scheduler fait appel à des **plugins de scoring** qui attribuent chacun un **score de 0 à 100** à chaque nœud (scores pondérés puis additionnés), puis choisit le meilleur (au hasard en cas d'égalité).

Exemple : si placer le pod sur un nœud y laisse **6 CPU libres** (4 de plus qu'un nœud alternatif), ce nœud obtient un **score plus élevé** et est sélectionné.

> Le scheduler est **hautement personnalisable** : on peut développer son **propre scheduler** si nécessaire. Pour des configurations avancées (limites de ressources, **taints & tolerations**, **node selectors**, règles d'**affinity**), voir la documentation Kubernetes.

### Installation et exécution

Télécharger le binaire depuis la page des releases, l'extraire, puis le lancer comme **service** en pointant vers son fichier de configuration :

```bash
wget https://dl.k8s.io/v1.37.4/bin/linux/amd64/kube-scheduler

# File: kube-scheduler.service
ExecStart=/usr/local/bin/kube-scheduler \
  --bind-address=127.0.0.1 \
  --authentication-kubeconfig=/etc/kubernetes/scheduler.conf \
  --authorization-kubeconfig=/etc/kubernetes/scheduler.conf \
  --leader-elect=true \
  --config=/etc/kubernetes/config/kube-scheduler.yaml \
  --v=2
```

**Avec kubeadm** : le scheduler est déployé comme **pod** dans le namespace `kube-system` sur le nœud maître. On inspecte sa configuration via le manifeste :
```bash
cat /etc/kubernetes/manifests/kube-scheduler.yaml
```

Vérifier le processus et ses options effectives :
```bash
ps -aux | grep kube-scheduler
# ex : kube-scheduler --kubeconfig=/etc/kubernetes/scheduler.conf --leader-elect=true
```

| Option | Signification |
| ------ | ------------- |
| `--bind-address=127.0.0.1` | Adresse d'écoute du **port sécurisé** (`10259` par défaut) pour les endpoints HTTPS (métriques, santé). Ici limité à la **loopback** (accès local uniquement). Remplace l'ancien `--address` (supprimé). |
| `--authentication-kubeconfig=/etc/kubernetes/scheduler.conf` | Kubeconfig utilisé pour **déléguer l'authentification** des requêtes entrantes à l'API Server (protège le port sécurisé, ex. `/metrics`). |
| `--authorization-kubeconfig=/etc/kubernetes/scheduler.conf` | Kubeconfig utilisé pour **déléguer l'autorisation** des requêtes entrantes à l'API Server (via SubjectAccessReview). |
| `--kubeconfig=/etc/kubernetes/scheduler.conf` | Kubeconfig indiquant comment le scheduler **se connecte à l'API Server** (cas de kubeadm). Flag déprécié et **ignoré si `--config` est fourni** : le chemin se définit alors dans le champ `clientConnection.kubeconfig` du fichier. |
| `--leader-elect=true` | Active l'**élection de leader** : en HA multi-masters, une seule instance de scheduler est active à la fois. |
| `--config=/etc/kubernetes/config/kube-scheduler.yaml` | Fichier de configuration **KubeSchedulerConfiguration** (profils de scheduling, plugins, plugins d'extension…). C'est la **méthode moderne** de configuration, préférée aux flags individuels. |
| `--v=2` | **Niveau de verbosité** des logs. |

### Mises à jour par rapport à la documentation officielle

- **Fin des « fonctions de priorité » notées de 0 à 10** : l'ancienne API *Policy* (prédicats et priorités) a été **supprimée** (v1.23). Le scheduler repose sur le **Scheduling Framework** : des **plugins** branchés sur des points d'extension (`PreFilter`, `Filter`, `PostFilter`, `PreScore`, `Score`, `Reserve`, `Permit`, `Bind`…). Chaque plugin de score renvoie une note de **0 à 100** (`MaxNodeScore`).
- **Vocabulaire officiel** : la documentation parle de **Filtering** et de **Scoring** (le « Ranking » de la leçon).
- **Stratégie de score par défaut** : le plugin `NodeResourcesFit` utilise la stratégie **`LeastAllocated`** (favorise les nœuds les moins chargés, comme dans l'exemple des 6 CPU libres) ; `MostAllocated` et `RequestedToCapacityRatio` sont configurables.
- **`KubeSchedulerConfiguration`** : l'API stable est **`kubescheduler.config.k8s.io/v1`** (les versions `v1beta2`/`v1beta3` ont été supprimées). Plusieurs **profils** (`schedulerName`) peuvent tourner dans un même processus, souvent à la place d'un second scheduler.
- **Scheduling gates** (GA en v1.30) : `spec.schedulingGates` permet de bloquer la planification d'un pod tant que des conditions externes ne sont pas remplies.
- **Workload-aware scheduling** (planification groupée d'un ensemble de pods) : **bêta depuis la v1.37**, **désactivée par défaut** (feature gate `GenericWorkload`).
- **Version des binaires** : les exemples utilisent la **v1.37.4**. La branche 1.37 est maintenue jusqu'au 28 octobre 2027 ; les versions supportées sont listées sur https://kubernetes.io/releases/.

### À retenir

- **Scheduler = décision, Kubelet = exécution** : le scheduler choisit le nœud, il ne crée jamais le pod lui-même.
- **Deux phases** à mémoriser :
  1. **Filtering** → écarte les nœuds inadaptés (ressources insuffisantes, taints, affinité…).
  2. **Ranking** (*Scoring*) → note les nœuds restants (0 à 100 par plugin) et retient le meilleur.
- Le **ranking** favorise typiquement le nœud qui laisse le plus de **ressources libres** après placement.
- Les critères avancés de placement relèvent d'autres mécanismes à approfondir : **taints/tolerations, node selectors, node affinity, resource requests/limits**.
- Kubernetes autorise des **schedulers personnalisés** (multi-schedulers).
- **Inspection** selon le setup : **pod** (`/etc/kubernetes/manifests/kube-scheduler.yaml`, kubeadm) ou **service** + `ps -aux | grep kube-scheduler`.

### Liens utiles

- Documentation Kubernetes : https://kubernetes.io/docs/
- Page de téléchargement des releases Kubernetes : https://kubernetes.io/releases/download/, https://dl.k8s.io/
- Référence des flags kube-scheduler : https://kubernetes.io/docs/reference/command-line-tools-reference/kube-scheduler/
- Configuration du scheduler (KubeSchedulerConfiguration) : https://kubernetes.io/docs/reference/scheduling/config/
