# Architecture d'un cluster Kubernetes

> Vue d'ensemble de l'architecture d'un cluster Kubernetes : rôles et composants des nœuds *master* (plan de contrôle) et *worker* (nœuds de travail) dans la gestion des applications conteneurisées.

Kubernetes simplifie le **déploiement, la mise à l'échelle et la gestion** des applications conteneurisées grâce à l'automatisation.

Analogie utile pour comprendre : imaginez deux types de navires.
- Les **cargos** = les *worker nodes* (nœuds de travail) qui transportent les conteneurs.
- Les **navires de contrôle** = les *master nodes* (nœuds maîtres) qui surveillent et gèrent les cargos.

Un cluster est constitué de **nœuds** (physiques ou virtuels, sur site ou dans le cloud) qui hébergent les applications conteneurisées.

### Composants du nœud maître (Master Node)

Le nœud maître contient les composants du **plan de contrôle** (*control plane*) qui gèrent l'ensemble du cluster : suivi de tous les nœuds, décision de l'emplacement d'exécution des applications, surveillance continue. C'est le **centre de commandement central**.

Composants clés :

- **ETCD Cluster** : magasin de données clé-valeur, **hautement disponible**, qui stocke la configuration et l'état de tout le cluster. Il utilise un format clé-valeur simple et un mécanisme de **quorum** pour garantir un stockage fiable et cohérent des données.
- **Kube Scheduler** (planificateur) : comparable aux **grues portuaires**, il détermine sur quel nœud placer chaque nouveau **Pod** sans nœud assigné. Il tient compte des **ressources demandées** (*requests*) et de la capacité encore disponible des nœuds, et de contraintes spécifiques comme les **taints, tolerations ou règles d'affinité de nœud** (*node affinity*).
- **Controllers** (contrôleurs) : tels le personnel du bureau portuaire, ils garantissent que l'**état réel** du cluster converge vers l'**état désiré** : nombre voulu de Pods, cycle de vie des nœuds, etc.
- **Kube API Server** : **hub central** de communication et de gestion du cluster.

> Le *replication controller* et les autres contrôleurs veillent à ce que le nombre voulu de Pods tourne et réagissent aux pannes de nœuds.

### Composants du nœud de travail (Worker Node)

Les *worker nodes* (comparables aux cargos) sont responsables de **l'exécution des applications conteneurisées**. Chaque nœud est piloté par le **Kubelet**, son « capitaine ».

- **Kubelet** : gère le **cycle de vie des conteneurs** sur un nœud individuel. Il surveille auprès du Kube API Server les Pods assignés à son nœud, s'assure que leurs conteneurs tournent et sont sains, et rapporte régulièrement l'état du nœud.
- **Kube Proxy** : configure les **règles réseau** sur les nœuds pour implémenter les **Services** (ex. : un serveur web qui joint une base de données via son Service, quel que soit le nœud où elle tourne). La connectivité réseau **entre Pods** est fournie par le **plugin réseau (CNI)**.
- **Container runtime** : exécute réellement les conteneurs (containerd, CRI-O…).

> Les composants du plan de contrôle peuvent tourner **en conteneurs** (cas de kubeadm, via des *static pods*) ou comme **services système**. Tout nœud qui exécute des Pods — y compris un nœud du plan de contrôle monté avec kubeadm — nécessite un **container runtime** compatible **CRI** (containerd, CRI-O, ou Docker Engine via **cri-dockerd**).

### Résumé de l'architecture

| Catégorie de composant | Composants clés | Description |
| ---------------------- | --------------- | ----------- |
| **Master Node** | etcd, Kube Scheduler, Controllers, Kube API Server | Contrôle et gestion centralisés de l'ensemble du cluster. |
| **Worker Node** | Kubelet, Kube Proxy, container runtime | Exécution des Pods et règles réseau des Services. |

La **séparation claire** et la **coordination** entre nœuds maîtres et nœuds de travail sont fondamentales dans la capacité de Kubernetes à automatiser et rationaliser l'orchestration des conteneurs.

### Mises à jour par rapport à la documentation officielle

- **Terminologie** : la documentation officielle ne parle plus de *master node* mais de **nœud du plan de contrôle** (*control plane node*). Le label (v1.24) puis le taint (v1.25) `node-role.kubernetes.io/master` ont été **supprimés** de kubeadm au profit de `node-role.kubernetes.io/control-plane`.
- **Docker n'est plus un runtime direct** : depuis la v1.24 (suppression du *dockershim*), le kubelet ne parle qu'à un runtime **compatible CRI** (containerd, CRI-O). Docker Engine reste utilisable uniquement via l'adaptateur externe **cri-dockerd**.
- **cloud-controller-manager** : composant optionnel du plan de contrôle (absent de la leçon) qui contient la logique propre au fournisseur cloud (nœuds, routes, load balancers).
- **Kube Proxy est optionnel** : certains plugins réseau (CNI) le remplacent entièrement (ex. Cilium en mode *kube-proxy replacement*).
- **ReplicationController** : toujours présent dans l'API, mais la documentation recommande les **Deployments** (qui pilotent des ReplicaSets) ; c'est le contrôleur ReplicaSet qui fait aujourd'hui l'essentiel de ce travail.
- **Les nœuds du plan de contrôle exécutent aussi un kubelet** : avec kubeadm, les composants du plan de contrôle tournent comme *static pods* lancés par le kubelet.
- **Versions** : la dernière version mineure est la **v1.38** (16 décembre 2026). Kubernetes maintient les **3 dernières versions mineures** (1.36, 1.37, 1.38).

### Points essentiels à retenir pour l'apprentissage

- **etcd** = source de vérité de l'état du cluster (clé-valeur + quorum).
- **Scheduler** = *où* placer un pod (ressources, taints/tolerations, affinité).
- **Controllers** = maintien de l'état désiré (réplication, cycle de vie des nœuds).
- **API Server** = point d'entrée unique de toute communication du cluster.
- **Kubelet** = agent sur chaque nœud qui fait exécuter les conteneurs des Pods par le container runtime.
- **Kube Proxy** = règles réseau des **Services** (le réseau entre Pods relève du plugin CNI).
- Un **container runtime** compatible CRI (containerd, CRI-O, ou Docker Engine via cri-dockerd) est requis sur **tous** les nœuds qui exécutent des Pods.

### Liens utiles:

- Guide KodeKloud : https://github.com/kodekloudhub/certified-kubernetes-administrator-course